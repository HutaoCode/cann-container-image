# CANN 容器镜像构建优化分析报告

> 分析对象：`Docker/cann-container-image`（截至当前 main：9.2.5 / 9.3.0-beta.2）
> 问题：单镜像构建约 1 小时；部分任务偶现“静默失败”（流水线显示成功但镜像缺失/内容异常）
> 说明：文中耗时拆解与收益为基于现有 Dockerfile/工作流的估算；2026-12-17 已用 CANN-Daily 日构建 run `49978548046` 的完整日志校准，实测数据与修正结论见第八节。
>
> **实测校准（先说结论）**：该 run 中正常单 job 构建约 **15~21 分钟**，两个异常 arm64 节点上的 job 为 **100~111 分钟**，差异来自 CANN 大包下载带宽（约 0.7~1 MB/s vs 正常 50~150 MB/s），不是 Python 编译或 Dockerfile 逻辑。整批 run 115 分钟是被这两个 job 的 manifest 等待拖长的。因此“1 小时”需要区分“单镜像正常构建 / 异常节点 / 整批串并行”三种口径。

---

## 一、结论摘要

当前 1 小时构建时间**不是单一原因**，而是三类问题叠加：

1. **零缓存**：所有 `docker buildx build` 都没有 `--cache-from/--cache-to`，每次从零构建。
2. **重复劳动**：每个 tag、每个架构都重新 `apt install` + **源码编译 Python**；5 芯片 × 3 Python × 2 架构共 30+ 个组合，重复编译同一份 Python。
3. **公网下载**：CANN 三个 `.run` 包（数 GB）从 `ascend-repo.obs` 直连，devel 基础镜像默认从 `quay.io` 拉取。

静默失败的核心是**缺少校验与门禁**：下载不校验哈希、安装不校验结果、构建后无冒烟测试、工作流存在“空矩阵也成功”和路径写错等缺陷。

优先做 4 件事即可拿到大部分收益：

| 优先级 | 动作 | 预计收益 |
|---|---|---|
| P0 | 增加 BuildKit 注册表缓存（`--cache-from/--cache-to`） | 二次构建 1h → 10~20min（估算） |
| P0 | 预构建并复用 Python 基础镜像（按 OS/架构/Python 版本） | 每次构建省去 15~30min 源码编译 |
| P0 | 下载校验 + 安装后校验 + 镜像冒烟测试 | 消除大部分静默失败 |
| P1 | CANN 包内网镜像源 + devel 基础镜像改 SWR | 下载失败率与耗时显著下降 |
| P1 | 只构建变更的 tag（路径过滤） | 全量流水线总时长下降 50%+ |

---

## 二、现状与耗时瓶颈

### 2.1 构建链路

`cann/<tag>/Dockerfile` 固定三个阶段：

- **Stage 1 `python-installer`**
  - `apt-get update && apt-get install` 约 15 个编译依赖；
  - 从 `repo.huaweicloud.com` 下载 Python 源码；
  - `./configure && make -j $(nproc) && make altinstall` —— **单次 10~25 分钟**级别。
- **Stage 2 `cann-installer`**
  - 再装一套 apt 依赖；
  - `pip install` 一批**未锁版本**的包；
  - `wget` 下载 toolkit / ops / nnal 三个 `.run`（数 GB）；
  - 依次 `--quiet --install` 安装三个包。
- **Stage 3 `official-ubuntu`**
  - 再次 `apt-get install`；
  - `COPY --from` 前两阶段的 Python 与 `/usr/local/Ascend`；
  - 写 `/etc/profile`、`~/.bashrc`、`ENTRYPOINT`。

### 2.2 放大的原因

- **无缓存**：`build_cann.yml` 与 `build_and_push_cann.yml` 的 `docker buildx build` 均无 cache 参数。
- **矩阵放大**：`build_cann.yml` 对 `build_cann_arg.json` 中每个 tag 再 ×2 架构；一次 `cann/**` 变更可能触发 30+ 个并行构建，共用 4 核 self-hosted runner。
- **Python 重复编译**：py3.10/3.11/3.12 各自把同一份编译流程重跑；同版本 Python 在不同芯片镜像里也重复编译。
- **CANN 包重复下载**：toolkit 与 nnal 实际与芯片无关，却按芯片 tag 重复下载。
- **devel 拉取公网**：`ubuntu.devel.Dockerfile.j2` 默认 `CANN_BASE_IMAGE=quay.io/ascend/cann:...`；仅当 workflow 显式传参时才切到 SWR。本地构建或参数遗漏时走公网，慢且易失败。
- **推送串行**：构建完成后 `skopeo copy --all` 依次同步到 SWR→Quay/DockerHub→AscendHub，且部分 job 无 `timeout-minutes`，挂起会拖长整条流水线。

### 2.3 未利用的现成能力

- 仓库已有 `build_cann_arg.json`（tag 清单）与 `tools/template.py`（模板生成），但**没有生成“Python 基础镜像”**，也没有按变更范围裁剪矩阵。
- 使用 `swr.cn-southwest-2` 内网基础镜像的能力已存在（`BASE_IMAGE` 参数），但缺少统一的内部依赖镜像仓库策略。

---

## 三、静默失败根因

“偶现、静默”通常不是构建引擎 bug，而是**失败没有被断言**。逐条对应代码：

### 3.1 工作流层

1. **空矩阵也成功**
   `build_cann.yml` 的 `prepare`：
   ```bash
   MATRIX=$(jq -c '...' build_cann_arg.json)
   echo "matrix=$MATRIX" >> $GITHUB_OUTPUT
   ```
   若 `jq` 失败或结果为空，未做非空校验；后续 `fromJson` 可能得到空矩阵，流水线“成功”但一个镜像都没构建。`batch_build_and_push_cann.yml` 有 `if [ "$MATRIX_JSON" = "[]" ]` 校验，`build_cann.yml` 没有，属于遗漏。

2. **触发路径写错**
   ```yaml
   paths:
     - "build_arg.json"     # 实际文件是 build_cann_arg.json
   ```
   修改构建清单不会触发 CI，容易长期发布“旧清单”产物而无人察觉。

3. **digest 解析兜底可能产出空值**
   ```bash
   digest=$(jq -r '.["containerimage.digest"] // empty' ...)
   if [ -z "$digest" ]; then
     digest=$(jq -r '.["containerimage.name"] // empty' ...)
     digest="${digest#*@}"
   fi
   ```
   两个字段都缺失时 `digest` 为空，`touch "$RUNNER_TEMP/digests/${digest#sha256:}"` 可能变成 `touch <目录>`，报错不明确；若字段是畸形值则会把错误 digest 传下去。

4. **无超时、无重试、日志不归档**
   全部 job 未设置 `timeout-minutes`；网络抖动时 step 长时间挂起或被 runner 回收；失败时 BuildKit 日志未作为 artifact 上传，问题无法复盘。

5. **only-build 不落地产物**
   `build_cann.yml` 使用 `outputs: type=image` 且既不 `--load` 也不 `--push`，构建结束镜像被丢弃，无法做任何内容校验，只能证明 BuildKit 退出码为 0。

6. **`template.py` 的隐式依赖**
   - 使用 `distutils.version.LooseVersion`，Python 3.12 起已移除（PEP 632），在 3.12 runner 上会直接失败；
   - `get_python_download_url` 动态抓取“最新补丁版本”，导致 Dockerfile 生成结果**不可复现**，同一份 arg 在不同时间生成不同镜像内容。

### 3.2 Dockerfile / 安装层

1. **下载不校验**
   ```dockerfile
   wget --quiet --header="Referer: ..." ${CANN_TOOLKIT_URL} -O ~/Ascend-cann-toolkit.run
   ```
   无 `--tries`、`--timeout`、`--waitretry`，也无 sha256 校验；`--quiet` 把关键错误信息也压掉。CDN 返回异常内容时，失败信息很难定位。

2. **安装器“成功”不等于装好**
   三个包均使用 `--quiet --install --install-for-all`，无安装日志、无安装后断言。CANN 安装器在部分依赖缺失/磁盘不足/权限异常时可能返回 0 或只完成部分组件。

3. **Python 依赖未锁版本**
   ```dockerfile
   pip install --no-cache-dir attrs cython numpy decorator sympy ...
   ```
   无版本约束、无 `--require-hashes`、无 `pip check`；上游发版或索引抖动会造成“今天能构建、明天内容不同”，且不报错。

4. **基础镜像未锁 digest**
   `ubuntu:22.04`、`swr.../os/ubuntu:22.04`、`quay.io/ascend/cann:<tag>` 都是可变 tag；上游 tag 漂移会静默改变产物。

5. **devel 依赖公网 GitHub**
   `git clone https://github.com/google/googletest.git` 无重试、无镜像源；网络受限时失败，且失败点分散在 devel job。

6. **无冒烟测试**
   整个仓库没有“构建后运行容器验证”的步骤，因此即使镜像里 CANN 未装好、`set_env.sh` 缺失、Python 不可用，也会被推送到 AscendHub/DockerHub/Quay。

---

## 四、优化方案

### P0-1 启用 BuildKit 注册表缓存

在两个构建工作流的 `docker buildx build` 增加：

```yaml
--cache-from type=registry,ref=swr.cn-southwest-2.myhuaweicloud.com/base_image/ascend-ci/cann:buildcache-${{ inputs.cann_tag }}-${{ matrix.arch }}
--cache-to   type=registry,ref=swr.cn-southwest-2.myhuaweicloud.com/base_image/ascend-ci/cann:buildcache-${{ inputs.cann_tag }}-${{ matrix.arch }},mode=max
```

- `mode=max` 可缓存中间阶段（含 `python-installer`、`cann-installer`），这是本项目最需要的。
- 同时给 `--cache-from` 增加一个跨 tag 的公共缓存 ref（如 `buildcache-shared-${arch}`），提升新 tag 的命中率。
- 注意：`mode=max` 会额外上传缓存层，需给 SWR 设置保留策略，避免无限增长。

### P0-2 预构建 Python 基础镜像（收益最大）

新增 `python-base` 流水线，矩阵 = OS × Python 版本 × 架构，产出内部镜像：

```
swr.cn-southwest-2.myhuaweicloud.com/base_image/ascend-ci/cann-python:<py>-<os><ver>-<arch>
```

Dockerfile 改为：

```dockerfile
ARG PY_BASE_IMAGE=swr.../cann-python:3.12.16-ubuntu22.04-amd64
FROM ${PY_BASE_IMAGE} AS python-installer
# 删除 apt + 下载 + configure/make 全部步骤
```

Stage 3 也可直接 `FROM ${PY_BASE_IMAGE}`，省掉 `COPY --from` 的 Python 层。

- 该镜像只在 Python/OS/架构变化时重建，日常 CANN 发版直接复用。
- 对 3 个 Python 版本 × 2 架构，只需维护 6 个基础镜像，覆盖所有芯片。
- 若不想自建，可评估 `python-build-standalone` 预编译包，进一步去掉源码编译。

### P0-3 下载与安装可验证

1. 所有下载加参数与校验：

```dockerfile
RUN set -eux; \
    wget --tries=5 --timeout=60 --waitretry=10 -O /tmp/toolkit.run "${CANN_TOOLKIT_URL}"; \
    echo "${CANN_TOOLKIT_SHA256}  /tmp/toolkit.run" | sha256sum -c -
```

sha256 放入 `build_cann_arg.json`/模板变量，随 Dockerfile 一起生成。

2. 并行下载三个包，任一失败即失败：

```dockerfile
RUN set -eux; \
    wget ... -O /tmp/toolkit.run & \
    wget ... -O /tmp/ops.run & \
    wget ... -O /tmp/nnal.run & \
    wait
```

3. 安装后断言：

```dockerfile
RUN set -eux; \
    /tmp/toolkit.run --quiet --install --install-for-all; \
    test -f /usr/local/Ascend/ascend-toolkit/set_env.sh; \
    test -d /usr/local/Ascend/ascend-toolkit/latest/opp; \
    test -x /usr/local/Ascend/ascend-toolkit/latest/bin/ascendc
```

4. pip 锁版本并校验：

```dockerfile
RUN pip install --no-cache-dir -r /tmp/requirements.txt && pip check
```

`requirements.txt` 使用 `==` 精确版本，并纳入仓库评审。

### P0-4 增加镜像冒烟测试门禁

在推送前插入一步（`--load` 本地加载后运行）：

```bash
docker run --rm swr.../cann:${tag} bash -lc '
  set -e
  test -f "$ASCEND_HOME_PATH/set_env.sh"
  test -d "$ASCEND_HOME_PATH/opp/built-in"
  python --version
  pip check
  cat "$ASCEND_HOME_PATH/version.info" 2>/dev/null || true
'
```

并校验版本号与 tag 一致（例如 `version.info` 中版本前缀等于 `inputs.cann_tag` 的版本段）。只有冒烟测试通过才进入 `push-image`。

### P1-1 依赖内网化

- 将 toolkit/ops/nnal 的 `.run` 同步到与 runner 同区域的 SWR/OB，构建参数改为内网地址。
- devel 基础镜像默认值改为 SWR 内部地址（与 workflow 传参保持一致），避免本地/漏参时走 `quay.io`。
- googletest 改为内网源码包或预装进 devel 基础镜像。

### P1-2 只构建变更 tag

当前任何 `cann/**` 变更都会构建全矩阵。改为：

1. `prepare` 用 `dorny/paths-filter` 或 `git diff --name-only` 计算变更目录；
2. 只输出与变更目录匹配的 tag 矩阵；
3. `workflow_dispatch` 仍保留全量/指定版本入口。

同时把 `build_arg.json` 修正为 `build_cann_arg.json`，并加入 `tools/**`（模板变更需要重建）。

### P1-3 工作流健壮性

- `prepare` 增加矩阵非空断言，空则 `exit 1`。
- digest 解析后断言 `[[ "$digest" =~ ^sha256:[0-9a-f]{64}$ ]]`。
- 所有 job 增加 `timeout-minutes`（如基础镜像 120、devel 60、同步 30）。
- 失败时用 `actions/upload-artifact` 归档 BuildKit/安装日志。
- 基础镜像全部改为 digest 固定；GitHub Actions 固定到 commit SHA。
- `template.py` 移除 `distutils`，改用 `packaging.version`；Python 补丁版本固定为 arg，不再运行时抓取。
- 增加 `concurrency` 按 tag 维度，避免同 tag 重复构建。

### P2 进一步优化

- 抽出“CANN toolkit 层”镜像（按版本+架构），ops 层按芯片单独构建，进一步共享下载与安装。
- 使用 `buildx bake` 统一管理矩阵与缓存，减少 YAML 重复。
- 发布链路改为“构建一次，多仓库分发”，用 `skopeo copy --all --retry-times` 并行执行，必要时用 SWR 的跨区域复制能力替代逐仓库 copy。
- 在 runner 上预拉基础镜像与常用缓存，减少 pull 时间。

---

## 五、预期收益（估算，需实测）

| 场景 | 现状 | 优化后 |
|---|---|---|
| 首次构建（无缓存） | ~60min | ~40~50min（去掉 Python 编译、并行下载） |
| 同 tag 二次构建 | ~60min | ~10~20min（缓存命中、跳过安装） |
| 新 tag 构建 | ~60min | ~20~30min（复用 Python 基础镜像与公共缓存） |
| 全量矩阵 CI 总时长 | 30+ 组合全量 | 仅变更 tag，下降 50%+ |
| 静默失败 | 依赖人工发现 | 安装断言 + 冒烟测试拦截在推送前 |

---

## 六、落地顺序建议

1. **第 1 步（低风险、立竿见影）**
   - 修正 `build_arg.json` 路径、矩阵非空断言、digest 校验、`timeout-minutes`；
   - 加 `--cache-from/--cache-to`；
   - 加下载 sha256 与安装后断言。
2. **第 2 步（收益最大）**
   - 新增 Python 基础镜像流水线，Dockerfile 切 `FROM`；
   - 加镜像冒烟测试门禁。
3. **第 3 步（工程化）**
   - CANN 包内网镜像与 devel 基础镜像内网化；
   - 变更目录驱动的增量矩阵；
   - `buildx bake` 与日志归档完善。

---

## 七、验证方法

- 用 `docker buildx build --progress=plain` 采集每个 `RUN` 的时间戳，形成耗时基线；
- 对同一 tag 连续构建两次，对比第二次缓存命中率与耗时；
- 故意注入故障（改错校验和、断网、删 `set_env.sh`）验证门禁能否失败；
- 统计 2 周内构建成功率与失败类型，确认静默失败是否归零。

---

## 八、附：优先修改的文件清单

| 文件 | 修改点 |
|---|---|
| `.github/workflows/build_cann.yml` | 路径修正、矩阵非空断言、缓存参数、超时 |
| `.github/workflows/build_and_push_cann.yml` | 缓存参数、digest 校验、冒烟测试、超时、日志归档 |
| `.github/workflows/build_and_push_manylinux.yml` | 同上（manylinux 同步受益） |
| `tools/template.py` | 移除 distutils、固定 Python 补丁版本 |
| `tools/template/ubuntu.Dockerfile.j2` | 使用 Python 基础镜像、下载校验、安装断言、pip 锁版本 |
| `tools/template/openeuler.Dockerfile.j2` | 同上 |
| `tools/template/ubuntu.devel.Dockerfile.j2` | devel 基础镜像内网化、googletest 内网源/预装 |
| `tools/template/openeuler.devel.Dockerfile.j2` | 同上 |
| `build_cann_arg.json` | 增加 sha256、固定 Python 版本字段 |
