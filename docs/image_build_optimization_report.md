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
2. **重复劳动**：每个 tag、每个架构都重新 `apt install` + **源码编译 Python**；`build_cann_arg.json` 当前 30 个 tag，×2 架构即 60 个构建组合，会重复编译同一份 Python。
3. **公网下载**：CANN 三个 `.run` 包（数 GB）从 `ascend-repo.obs` / `ascend-cann-open.obs` 直连，devel 基础镜像默认从 `quay.io` 拉取。
4. **异常 runner 节点带宽**：日志实测两个 arm64 节点下载 4.28 GB 的 CANN 包只有约 0.7~1 MB/s，单 job 被拖到 100+ 分钟；这是本次“卡住”的直接原因，也是“1 小时”口径偏差的主要来源。
5. **静默性**：`wget --quiet` 无进度、无超时、无重试日志，BuildKit 只在文件下载完成后输出一行，导致慢节点表现为“卡死”；同时无 `timeout-minutes`，坏节点可拖住整批。

静默失败的核心是**缺少校验与门禁**：下载不校验哈希、安装不校验结果、构建后无冒烟测试、工作流存在“空矩阵也成功”和路径写错等缺陷。

优先做以下事项即可拿到大部分收益（已按日志校准）：

| 优先级 | 动作 | 预计收益 |
|---|---|---|
| P0 | 异常 runner 节点治理 + 下载限速/超时快速失败 | 避免单 job 100+ 分钟拖住整批；坏节点 5 分钟内暴露 |
| P0 | 增加 BuildKit 注册表缓存（`--cache-from/--cache-to`） | 冷节点/新 tag 复用层，减少 Python/apt 重复工作（估算 15~30min → 数分钟） |
| P0 | 预构建并复用 Python 基础镜像（按 OS/架构/Python 版本） | 冷缓存时省去源码编译；新 tag/新节点收益最大 |
| P0 | 下载校验 + 安装后校验 + 镜像冒烟测试 | 消除大部分静默失败 |
| P1 | CANN 包内网镜像源（同区域 SWR/OBS）+ devel 基础镜像改 SWR | 下载失败率与耗时显著下降（实测正常 25~60s，异常 87~97min） |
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

### 2.3 实测耗时基线（CANN-Daily run `49978548046`）

该 run 共 26 个 job，整体 `success`，04:48:11 → 06:43:19，总耗时 115 分钟。正常 job 与异常 job 对比如下：

| Job（arm64） | Runner | Job 总时长 | CANN 三包下载 | 下载速率 |
|---|---|---|---|---|
| a3-openeuler24.03-py3.12 | `...-runner-4h7h2` | **111.5min** | 约 **97min** | 0.65~0.87 MB/s |
| 910b-ubuntu22.04-py3.12 | `...-runner-lmkfd` | **101.2min** | 约 **87min** | 0.73~0.99 MB/s |
| a3-ubuntu22.04-py3.12 | `...-runner-gmc2h` | 16.2min | 46.1s | 正常 |
| 950-ubuntu22.04-py3.12 | `...-runner-lqhsm` | 18.1min | 38.1s | 正常 |
| a3-openeuler24.03-py3.12 (amd64) | `...-runner-sfs8l` | 17.2min | 60.7s | 正常 |

正常 job 的阶段耗时（以 950-ubuntu arm64 为例）：apt 15.5s、CANN 下载 38.1s、pip 5.5s、toolkit 安装 135.5s、ops 安装 230.8s、nnal 安装 25.1s、环境变量/复制 74s、**export layers 419s**、push 73s，合计约 18 分钟。异常 job 中下载占 build step 的约 88%，安装与导出时间与正常 job 基本相同。

说明：
- 自托管 runner 本地已有 BuildKit 层缓存，日志中 `python-installer` 的 apt/源码编译步骤多为 `CACHED`；因此本次慢的根因不是 Python 编译，而是网络。冷 runner/新 Python 补丁版本仍会重新编译，P0-2 的预构建基础镜像仍有价值。
- `export layers` 单 job 约 6~7 分钟，是多 GB 镜像不可忽略的固定成本，后续可通过减少层数/选择合适的压缩与推送方式优化，但需先验证 SWR 支持情况。

### 2.4 未利用的现成能力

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

| 场景 | 实测/现状 | 优化后 |
|---|---|---|
| 正常单 job（当前缓存命中） | **15~21min** | ~10~15min（缓存 + 并行下载 + 减少 export 成本） |
| 异常节点单 job | **100~111min** | fail-fast，换节点后回到 15~21min |
| 首次构建（冷缓存） | 估算 ~40~60min | ~25~40min（去掉 Python 编译、并行下载） |
| 同 tag 二次构建 | 取决于 runner 本地缓存 | ~10~20min（注册表缓存 + 跳过安装） |
| 全量矩阵 CI 总时长 | `build_cann.yml` 30 个 tag × 2 架构；本次日构建 8 个 tag 共 115min | 仅变更 tag + 节点治理，显著下降 |
| 静默失败 | 依赖人工发现 | 安装断言 + 冒烟测试拦截在推送前 |

---

## 六、落地顺序建议

1. **第 0 步（针对本次卡住，最先做）**
   - 下载改为带超时/重试/最低速率阈值，慢节点快速失败；
   - build job 增加 `timeout-minutes`；
   - 隔离 `...-runner-4h7h2`、`...-runner-lmkfd`，排查节点出口带宽/QoS；
   - 将 CANN 包放到与 runner 同区域的 SWR/OBS。
2. **第 1 步（低风险、立竿见影）**
   - 修正 `build_arg.json` 路径、矩阵非空断言、digest 校验；
   - 加 `--cache-from/--cache-to`；
   - 加下载 sha256 与安装后断言。
3. **第 2 步（收益最大）**
   - 新增 Python 基础镜像流水线，Dockerfile 切 `FROM`；
   - 加镜像冒烟测试门禁。
4. **第 3 步（工程化）**
   - CANN 包内网镜像与 devel 基础镜像内网化；
   - 变更目录驱动的增量矩阵；
   - `buildx bake` 与日志归档完善。

---

## 七、验证方法

- 用 `docker buildx build --progress=plain` 采集每个 `RUN` 的时间戳，形成耗时基线；
- 对同一 tag 连续构建两次，对比第二次缓存命中率与耗时；
- **按 job 统计 `BuildKit #N DONE <elapsed>` 和下载 `elapsed`，并按 runner 名字分组**：正常 15~21min、CANN 下载 25~60s；若某 runner 下载超过 5min，直接判定节点异常；
- 用 `curl -I` 获取包大小，按 `size / 下载区间` 计算 MB/s，建立每个 runner 的带宽基线；
- 故意注入故障（改错校验和、限速到 1MB/s、断网、删 `set_env.sh`）验证门禁能否快速失败；
- 统计 2 周内构建成功率、异常节点分布与失败类型，确认静默失败是否归零。

---

## 八、日志实测校准（2026-12-17）

### 8.1 日志来源与范围

- run：`https://github.com/Ascend/cann-container-image/actions/runs/49978548046`
- 分支：`CANN-Daily`，commit `8240308`
- 工作流：`batch_build_and_push_cann_test.yml` → `build_and_push_cann_test.yml`
- 日志：`logs_135085891152`（26 个 job 的完整日志）
- 说明：该工作流使用 `cann_test_version/Dockerfile.*.cann.test`，与 main 的 `cann/<tag>/Dockerfile` 结构同源，但下载地址、包版本和 workflow 参数不同；结论对两套模板均适用，行号/变量名需分别对应。

### 8.2 实测根因链

1. 两个 arm64 job 的 `Build and push by digest` 分别耗时 110.3 分钟、100.2 分钟。
2. 进入 BuildKit 后，前面 apt/pip/Python 层多数 `CACHED`，真正耗时的是 CANN 包下载步骤（不同日志中编号为 `#11` 或 `#12`）。
3. 三个包的大小与下载累计 `elapsed`：

| 包 | 大小 | runner-4h7h2 | runner-lmkfd | 正常 runner |
|---|---|---|---|---|
| toolkit | 1.34 GB | 2057.9s | 1827.8s | 9~31s |
| ops | 2.51 GB | 5340.1s | 4794.4s | 22~56s |
| nnal | 0.44 GB | 5847.4s | 5238.1s | 3~5s |
| **合计** | **4.28 GB** | **约 97min** | **约 87min** | **25~60s** |

4. 按包大小/耗时计算，两个异常节点速率约 **0.65~0.99 MB/s**；正常节点约 **50~150 MB/s**，相差约 100 倍。
5. 两个异常节点为 `linux-aarch64-cpu-4-cn12-001-97qk2-runner-4h7h2` 和 `...-runner-lmkfd`；同一前缀下其他 arm64 runner 同时段下载正常，说明不是 OBS 全局故障，而是**个别 runner 节点到 OBS 的出口带宽/路由/QoS 异常**。
6. 安装阶段（toolkit/ops/nnal）在异常节点上仍为 129s/158s/20s，与正常节点的 135s/231s/25s 同一量级，进一步排除 Dockerfile 逻辑和磁盘问题。

### 8.3 为什么表现为“一直卡着不动”

- 下载命令为 `wget --quiet`，没有 `--timeout`、`--tries`、`--progress`；只有每个文件下载完成后才输出一行 `downloaded ...`。
- 异常节点上三次下载之间的日志空白约 34 分钟、55 分钟、8 分钟；BuildKit 界面没有任何进度，看起来像卡死。
- 每个 tag 的 `manifest` job 需要等待 amd64 + arm64 两个 digest；两个 arm64 job 不结束，对应 manifest 和最后的 `Trigger image sync` 就完全不动。整批 run 因此从正常的 20 分钟左右被拖到 115 分钟。
- workflow 没有 `timeout-minutes`，坏节点最坏可挂到 GitHub 默认 360 分钟，期间还会占住 `batch-cann-test` 并发组。

### 8.4 对原报告结论的修正

1. **“单镜像构建约 1 小时”不是所有 job 的常态**：本次实测正常 job 15~21 分钟；异常节点 100~111 分钟；整批 115 分钟。后续基线应分别记录“正常单 job / 冷缓存 / 异常节点 / 整批”四种口径。
2. **Python 源码编译不是本次慢的主因**：runner 本地 BuildKit 缓存已命中 `python-installer` 层；但冷 runner、新 Python 补丁版本、未命中缓存的 tag 仍会触发编译，P0-2 仍值得做。
3. **网络是本次第一优先级**：P0 增加“节点带宽治理 + 下载 fail-fast”，其收益比单纯的 registry cache 更直接；两者不冲突。
4. **export/push 是固定成本**：正常 job 中 export layers 约 6~7 分钟、push 约 1~2 分钟，后续优化多 GB 镜像时需要单独度量。

### 8.5 针对本次问题的补充建议

1. **下载快速失败**：把 `fetch_pkg` 的 `wget --quiet` 改为带阈值的下载，例如：
   ```bash
   curl -fL --retry 3 --connect-timeout 30 \
        --speed-limit 5000000 --speed-time 60 \
        -o "$2" "$url"
   # 注意：--speed-limit 只接受纯数字字节/秒，写 5M 会直接报参数错误
   ```
   或 `wget --timeout=60 --tries=3 --waitretry=10 --progress=dot:giga`。带宽低于阈值持续 60s 即失败，让 job 换 runner 重跑，而不是等 100 分钟。
2. **增加 `timeout-minutes`**：build job 建议 45 分钟（正常 15~21 分钟，留 2 倍余量）；manifest/sync 30 分钟。
3. **增加下载前带宽探测**：先拉 toolkit 的前 10~20MB，低于 5MB/s 直接 `exit 1`，避免进入 4.3GB 全量下载。
4. **同区域镜像源**：把 CANN 包同步到 cn-north-12 的 SWR/OBS，避免 cn-north-12 runner 跨区域访问 cn-north-4 OBS；或把 4.3GB 包预置成基础镜像/缓存层。
5. **节点隔离与监控**：对 `4h7h2`、`lmkfd` 两个节点查出口带宽、QoS、同节点任务；复现后先隔离，避免继续拖住 batch。
6. **保留进度日志**：失败时上传 BuildKit/安装日志 artifact；至少让下载步骤输出进度和重试信息，便于下次 5 分钟内定位。

## 九、附：优先修改的文件清单

| 文件 | 修改点 |
|---|---|
| `.github/workflows/build_cann.yml` | 路径修正、矩阵非空断言、缓存参数、超时 |
| `.github/workflows/build_and_push_cann.yml` | 缓存参数、digest 校验、冒烟测试、超时、日志归档 |
| `.github/workflows/build_and_push_manylinux.yml` | 同上（manylinux 同步受益） |
| `.github/workflows/build_and_push_cann_test.yml`（CANN-Daily） | 下载超时/最低速率、`timeout-minutes`、digest/双架构校验、日志归档 |
| `cann_test_version/Dockerfile.ubuntu.cann.test` / `Dockerfile.openeuler.cann.test`（CANN-Daily） | `fetch_pkg` 增加超时/重试/速率阈值；下载前带宽探测；安装后断言 |
| runner 配置（仓库外） | 排查/隔离 `...-4h7h2`、`...-lmkfd`，监控出口带宽与 QoS |
| `tools/template.py` | 移除 distutils、固定 Python 补丁版本 |
| `tools/template/ubuntu.Dockerfile.j2` | 使用 Python 基础镜像、下载校验、安装断言、pip 锁版本 |
| `tools/template/openeuler.Dockerfile.j2` | 同上 |
| `tools/template/ubuntu.devel.Dockerfile.j2` | devel 基础镜像内网化、googletest 内网源/预装 |
| `tools/template/openeuler.devel.Dockerfile.j2` | 同上 |
| `build_cann_arg.json` | 增加 sha256、固定 Python 版本字段 |

## 十、改造实测结果（CANN-Daily，分支 `cann-daily-failfast`）

改造内容：

- `fetch_pkg` 改为 curl：连接超时 30s、重试 3 次、低于 5MB/s 持续 60s 失败；
- build job `timeout-minutes: 45`，manifest `30`；
- BuildKit registry cache：`buildcache-shared-<arch>-<soc>-<os>`，`mode=max`；
- apt 加 `Retries=3` 与 30s 超时；yum 先 `clean all` + `makecache --setopt=metadata_expire=0` 强制刷新，再带 `timeout=60`/`retries=3` 更新，3 次仍失败则 `exit 1` 明确报错（已移除早期的 `disablerepo=update` 绕过）；
- 基础镜像 metadata 预热（3 次重试，失败则前置 `exit 1`，不再静默继续）；
- `docker login` 改 `--password-stdin`。

### 10.1 9.1.0-20260731131545

| 场景 | 结果 |
|---|---|
| a3/ubuntu 首次构建 | 20 分 20 秒（amd64 14m06s、arm64 18m17s） |
| a3/ubuntu 同 tag 重跑 | 3 分 08 秒，16/16 层 `CACHED`，export layers 0s |
| `all` 冷启动 | 23 分钟，16/16 成功 |
| `all` 全命中 | **3 分 36 秒**，16/16 成功，单 job 38~45 秒 |

### 10.2 9.3.0-20261110170400（新版本日构建场景）

| 场景 | 结果 |
|---|---|
| `all` 首跑 | 31 分钟，14/16 成功（2 个 job 因 SWR 基础镜像 metadata 超时失败，与代码无关） |
| 加预热步骤后重跑 | 20 分钟，16/16 成功，全部 `base image metadata OK` |
| 缓存命中 | 公共层 6 层命中（python/apt/pip），版本相关层重建 |

### 10.3 去取巧后的复测（run 50752897234，2026-12-21）

在移除 `disablerepo=update`、把预热改为硬失败后的同版本（9.1.0-20260731131545）全矩阵复测：

| 项 | 结果 |
|---|---|
| 整批墙钟 | 07:38:15 → 08:01:29，**23 分钟** |
| 构建 job | 16/16 成功，无 `exit code ≠0`、无 `failed to build` |
| ubuntu 8 个 job | **41s ~ 1m26s**，16/16 层 `CACHED`（registry cache 全命中） |
| openeuler 8 个 job | amd64 15m51s~17m12s、arm64 18m09s~20m55s；因上一提交改了 yum 段导致层失效，属全量重建 |
| 预热 | 首次即 `base image metadata OK`，未触发重试 |
| yum | `makecache` 约 17s 输出 `Metadata cache created.`，**无 checksum 报错、无重试、未触发硬失败** |
| CANN 三包下载（a3/arm64） | toolkit 11.35s、ops 46.24s、nnal ~8.5s，合计约 55s |

**实测确认**：openEuler 24.03 基础镜像的源实际解析为 **`openEuler-24.03-LTS-SP4`**（`repo.openeuler.openatom.cn` → 302 → `dl-cdn.openeuler.openatom.cn`）。之前 `repomd.xml` checksum mismatch 是 squid 代理缓存过期所致，`metadata_expire=0` 强制刷新后不再复现。

**同代码重跑（Re-run all jobs，同一提交 `1e467f3a`）**：08:47:59 → 08:52:03，整批 **4 分钟**，16/16 成功，**全部 16 个 job 均 16/16 层 `CACHED`**；openeuler 47s~1m43s、ubuntu 45s~1m32s。说明 openeuler 路径在代码未变时同样能全命中 registry cache。

注：以上均为正常网络路径，未做限速/断网故障注入，因此 `--speed-limit` 快速失败与 `timeout-minutes` 的故障路径仍未实测。

### 10.4 结论口径

- **日构建（新版本）**：单 job 15~20 分钟，整批 20~31 分钟，稳定在 30 分钟目标内；
- **同代码重跑（ubuntu + openeuler）**：整批约 4 分钟，单 job 45s~1m43s，16/16 层 `CACHED`；
- 共享 cache ref 按 `arch-soc-os` 维度，跨版本会被新版本覆盖，因此旧版本无法再全命中，这是预期行为；
- 优化前整批基线为 115 分钟（含两个异常 arm64 节点）。
