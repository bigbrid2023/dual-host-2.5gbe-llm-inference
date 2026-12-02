# 消费级双机 2.5GbE 网线直连大模型推理：Linux ROCm 7.1 优化总结与 GitHub 实战指南

> **日期**：2026-12-02（Asia/Shanghai）  
> **硬件拓扑**：
> - **主机 224（Head / Front，Windows 11）**：i9-13900KF / 128 GB DDR4-3200 / 双 AMD RX 7900 XTX 24 GB（PCIe Gen4 x16 主卡 + OCuLink Gen4 x4 副卡，驱动 26.11.1）
> - **从机 112（Tail / Part，Fedora 44 + ROCm 7.1 / 对照基线 Windows 11）**：Ryzen AI Max+ 395 / Radeon 8060S（`gfx1151`，256 GB/s LPDDR5X）/ BIOS **96.00 GiB 专用 UMA 显存 + 30.97 GiB 系统内存**
> - **互联介质**：一根普通六类网线直连双端主板 Realtek 2.5GbE 网口（`10.77.0.1/24` ↔ `10.77.0.2/24`，无交换机，RTT `< 1 ms`）
> - **覆盖引擎与模型**：
>   1. **DeepSeek V4.1 Flash**（IQ2_XXS + DSpark Q8_0，256K，Maya v1.1.88 原生 TCP 层池）
>   2. **GLM-5.3-Flash**（Maya-S24 IQ2_XXS_S，512K / 1M + Vision + 双机真并行流水线 MTP + Slot 持久化）
>   3. **HY4-Flash SQ-128**（256K Q8 KV + DFly2 + Vision M-RoPE + HIP Graph，Strata 隧道版）

---

## 一、本次 112 Linux（ROCm 7.1）升级优化总览

本次工作将三套双机推理引擎的 112 从机端从 Windows 全面迁移至 **Fedora 44 + ROCm 7.1 原生 `gfx1151` 编译**，完成了切层扫描调优、底层内核/驱动排障、Linux `systemd` 开机自启与 Model Hub 统一接入，**零污染 224 单机定版目录**。

### 核心收益速览
1. **彻底摆脱 Windows 95.65 GiB Commit 上限与 WDDM 显存驱逐**：112 Linux 侧 96.00 GiB 专用显存全额可用，三套模型 112 侧专家 **100% 静态常驻显存**（0 RAM 溢出 / 0 SSD IO），显存余量高达 `18 ~ 26 GiB`。
2. **GLM-5.3-Flash 长文本 Prefill 暴涨至 `509.9 tok/s`（+19.6%）**：通过为 ROCm 7.1 (`hipBLASLt 100100`) 原生标定 GEMM 算子（单算子提速 **3.04×**）并消除 `MAYA_GLM_CKPT_EVERY=16384` 的强制流水线排空，32K 冷 Prefill 从昨日 112-Win 的 `426.4 tok/s (80.0 s)` 飙升至 **`509.9 tok/s (67.07 s)`**，4K 冷 Prefill 达 **`283.0 tok/s`（+14.0%）**，跨重启 32K 会话秒恢复 **`1.772 s`**。
3. **DeepSeek V4.1 Flash 长上下文 Decode 全面超越 112-Win**：`K=22` 下 EN/ZH 128-tok 提至 **`33.9 / 30.8 tok/s`**（峰 `34.3 / 32.2`），12K/32K/254K 长文 Decode 全面提升至 **`26.3~30.0 / 28.0~29.8 / 26.0 tok/s`**（较 112-Win **`+11% ~ +24.5%`**），254K 满载冷读稳居 **`2,267.7 tok/s`**。
4. **HY4-Flash SQ-128 跨机延迟骤降 -23.4%，多模态与对话破线**：112 Linux 原生 `strata-hy4-tail`（POSIX 移植 + HIP Graph）单轮 Tail RTT 从 `71.5 ms` 降至 **`54.7~67.6 ms`**，网络协议开销砍半；**Vision+DFly2** 跃升至 **`20.14 tok/s`**（+9.3%），**Chat K=7** 达 **`20.86 tok/s`**（`cut=14`，+3.0%）。
5. **生产级无人值守闭环**：112 Linux 已部署 `dualhost-112-init.service`（开机 GPU 锁频 2900 MHz + 2.5GbE 速率巡检 + 关 EEE/PM + 无桌面登录自动挂载模型盘）、`dualhost-node-monitor.service`（`:8765` 实时上报显存/温度/功耗）及全系统休眠 `mask`，并无缝接入 224 侧 Model Hub（`:8080`）一键启停与零残留清理。

---

## 二、单机 vs 双机（112-Win vs 112-Linux）全量对比测试结果

> 统一测试口径：`temperature=0, top_k=1, seed=42, reasoning_effort=none`，`cache_n=0` 纯冷输入。

### 1. DeepSeek V4.1 Flash（256K 上下文，完整 6 专家）

| 验收指标 | 224 单机定版（双 7900 XTX） | 双机 224+112(Win) `K=22` | **双机 224+112(Linux) `K=22`** | Linux 较单机 / 较 Win 变化 |
|---|---:|---:|---:|---|
| **EN 128-tok Decode (中位数 / 峰)** | 20.3~26.7 (28.2) | 32.8 (33.0) | **33.9 (34.3) tok/s** 🏆 | **+27%~+67% / +3.4%** |
| **ZH 128-tok Decode (中位数 / 峰)** | 27.4~28.2 (29.2) | 29.1 (30.8) | **30.8 (32.2) tok/s** 🏆 | **+9%~+12% / +5.8%** |
| **12K 冷 Prefill / 12K 后 Decode** | 851.2 / 19.2 | 938.5 / 24.1 | **956.0~963.1 / 26.3~30.0** 🏆 | **PF +13% / Dec +37%~+56%** |
| **32K 冷 Prefill / 32K 后 Decode** | 1,178.3 / 19.3 | 1,700.6 / 24.0 | **1,688~1,721 / 28.0~29.8** 🏆 | **PF +46% / Dec +45%~+54%** |
| **254K 满载冷 Prefill / 首轮 Decode** | 1,353.2 / 16.6 | 2,302.0 / 23.4 | **2,267.7 (112s) / 26.0** 🏆 | **PF +68% / Dec +57% (+11% vs Win)** |
| **158K 真实复杂 DSH 会话冷 PF / Dec** | — | 1,240~1,326 / 首轮 17.6 | **1,255.1 / 首轮 20.2 → 27.5** | **PF 持平 / 首轮 Dec +14.8%** |
| **224 最低 Commit 余量** | 6.47 GiB（紧张） | 55.42 GiB | **54.91 GiB** | **8.5× 更充裕** |

### 2. GLM-5.3-Flash（512K & 1M + Vision + 双机流水线 MTP）

| 验收指标 | 224 单机定版（双 7900 XTX） | 双机 224+112(Win) `cut=28` | **双机 224+112(Linux) `cut=28`** | Linux 较单机 / 较 Win 变化 |
|---|---:|---:|---:|---|
| **32K 冷 Prefill（33,985 tok）** | 407.6 tok/s (92.2s) | 426.4 tok/s (80.0s) | **509.9 tok/s (67.07s)** 🏆 | **+25.1% / +19.6%** |
| **4K 冷 Prefill（512K / 1M）** | 263.5 | 248.3 / 251.3 | **283.0 / 279.1 tok/s** 🏆 | **+7.4% / +14.0%** |
| **512K EN / ZH / 4K+256 Decode** | 24.7 / 25.9 / 19.6 | 36.7 / 37.1 / 30.5 | **33.7 (峰36.5) / 36.2 / 27.7 (cut26: 29.2)** | **较单机 +36%~+49%**（注1） |
| **1M EN / ZH / 4K+256 Decode** | 21.1 / 21.5 / 17.7 | 34.9 / 36.9 / 30.3 | **35.4 (峰35.8) / 36.1 (峰36.9) / 25.5** | **EN +68% (+1.4% vs Win)** |
| **32K 重启后 Slot 秒恢复** | 需冷重读 ~92 s | 1.619 s | **1.772 s**（`AMBER-9183` 精准）✅ | **~50× 加速** |

> *注1：今日实测时 224 亮屏主卡（`CUDA1`）被 Windows 桌面常驻占用 1.43 GB，为死守 16.6 GB WDDM 悬崖线将 `MAYA_GLM_RESERVE_LATER_MB` 提高至 `10240`，略微减少了 224 专家槽位；112 Linux Tail 自身单步仅 `19.3 ms/tok`（51.8 tok/s），关闭 224 桌面硬件加速后放回预留可重回 37–39+ tok/s。*

### 3. HY4-Flash SQ-128（256K Q8 KV + DFly2 + Vision M-RoPE）

| 验收指标 | 224 单机基线（双 7900 XTX） | 双机 224+112(Win) `cut=16` | **双机 224+112(Linux) `cut=16/14`** | Linux 较单机 / 较 Win 变化 |
|---|---:|---:|---:|---|
| **256K Q8 + Vision + DFly2** | 10.48 tok/s | 18.42 tok/s | **20.14 tok/s** 🏆 | **1.92× (+92%) / +9.3%** |
| **256K Q8 DFly2 Chat (`K=7, DM=1.1`)** | 14.13 (8K) | 20.25 tok/s | **20.86 (`cut=14`) / 19.97 (`cut=16`)** 🏆 | **1.48× / +3.0%** |
| **256K Q8 DFly2 Code (`K=7, DM=1.1`)** | 14.28 tok/s | 36.03 tok/s | **31.17 tok/s**（`acc=2.366`） | **2.18×**；112 Tail RTT **-23.4%**，协议开销 **-43%** |
| **256K Q8 4K Prefill (`ids-4k.txt`)** | — | 244.6 ppts | **239.5 (`cut=16`) / 244.5 ppts (`cut=18`)** | 持平（受限于 112 手写 `skgemm` 内核） |

---

## 三、GitHub 实战分享指南：消费级双机 2.5GbE 直连大模型推理避坑与调优要点

> 本节可直接整理为 GitHub README / 技术博客，适用于 **“独显台式机（Windows/Linux）+ 大显存统一内存迷你主机（如 Strix Halo / AI Max+ 395 / Mac Studio）”** 零成本网线直连跑 100B–600B 级 MoE 大模型的开发者。

### 1. 架构选型铁律：为什么 2.5GbE 网线直连必须用「层边界隧道（Layer-Boundary Tunnel）」？
- ❌ **不要用 Tensor Parallel / NetExperts / llama.cpp RPC 跑 2.5GbE**：
  - 2.5GbE 满速带宽仅 **~290 MB/s**；
  - 传统 NetExperts 每层回传完整激活/专家权重（~1 GiB fp32），网络开销高达 **18.4 ms/tok**；`llama.cpp RPC` 懒加载权重同样受限于 ~220 MB/s，实测吞吐崩塌。
- ✅ **正确方案：原生层边界 TCP 隧道（Layer Split）**：
  - 两台机器**各自从本地 NVMe 加载分配到的连续层段**（例如主机跑前 `[0, cut)` 层，从机跑后 `[cut, N)` 层 + `lm_head` + 投机草稿头）；
  - 每生成一个 token，跨机网线只需传输 **8 KB ~ 64 KB 的隐藏层残差帧**（开启 `TCP_NODELAY` + 4–8 MB `SO_SNDBUF/RCVBUF`），实测纯网络延迟仅 **`0.18 ~ 0.50 ms/tok`**，2.5GbE 完全够用，无需昂贵的 10GbE/RDMA！

### 2. 异构双机「切层拆分（Cut-Layer）」三大黄金法则
很多人直觉认为：“从机有 96 GB / 128 GB 大显存，应该把尽量多的层塞给从机，减少主机显存压力”。**实测证明这是一个典型误区！**

1. **法则一（串行锁步引擎，如 DS V4.1 / HY4）：按「内存带宽比」切，而不是按「显存容量比」切**
   - 7900 XTX 显存带宽 ~960 GB/s，Strix Halo 8060S 带宽 ~256 GB/s（差约 3 倍，单层耗时差 ~2.4 倍）。
   - 在串行锁步模式下，总耗时 $T_{\text{round}} = T_{\text{Host}}(K) + T_{\text{Tail}}(N-K)$。我们实测把 DS V4.1 从 `K=22` 降到 `K=16`（96G 显存完全装下 9,600 专家），结果速度从 **`33.9 tok/s` 暴跌至 `25.5 tok/s`**——因为每把 1 层从快卡挪到慢卡，净增 `+1.8 ms/轮`！
   - **正确做法**：优先让高带宽独显吃满其安全显存线内的层数，把剩余放不下的后半段 + 巨大 `lm_head` + 投机模型（DSpark / MTP）交给大显存从机 100% 显存驻留，同时注意**不要切在跨层 KV 共享源（如 `kv_source_layer_ids=20`）之前**，避免额外跨机传 KV。
2. **法则二（跨机真并行流水线引擎，如 GLM-5.3 MTP）：按「50/50 计算时间平衡」切**
   - 当引擎支持双机异步流水线（例如从机计算第 $t$ 个 token + 全词表草稿的同时，主机并行投机算第 $t+1$ 个 token，如 `TUNNEL_OP_PIPE_STEP`），总延迟变为 $\max(T_{\text{Host}}, T_{\text{Tail}})$！
   - 此时应扫描 `cut` 找到 **$T_{\text{Host}} \approx T_{\text{Tail}}$ 的 50/50 黄金平衡点**（本例中为 `cut=28`：224 跑 28 层 + 112 跑 17 层，单 8192-chunk Prefill 两端同为 ~11s，Decode 两端同为 ~19–22 ms，吞吐直接翻倍！）。
3. **法则三（长文本 Prefill 加速三板斧）**：
   - **跨机异步 Chunk 流水线**：主机推完 chunk $c$ 给从机后立刻算 chunk $c+1$，把两机 Prefill 时间重叠起来；
   - **消除隐藏的中间 Checkpoint 排空**：很多推理引擎默认每 16K token 做一次 Prompt Cache Checkpoint（例如 `MAYA_GLM_CKPT_EVERY=16384`），每次都会强制排空跨机流水线白白损失 10–20 秒！关掉它（设为 `0`）+ 配合双端本地 NVMe Slot 持久化，我们直接让 32K 冷 Prefill 从 `404` 飙到 **`509.9 tok/s`**；
   - **针对目标 ROCm 版本原生标定 GEMM（`hipBLASLt`）**：ROCm 不同小版本（如 Win 100401 vs Linux 100100）的 `hipBLASLt` 索引不通用，版本不匹配会静默退回慢速 `hipBLASEx`！花 15 秒在本机跑一次 `tune_hipblaslt` 生成匹配当前 runtime 版本号的表，实测单算子最高提速 **3.04×**。

### 3. Windows 与 Linux 网线直连必踩的 7 个隐蔽大坑（及一键解法）

| # | 平台 | 踩坑现象 | 真正根因 | 彻底解法 |
|---|---|---|---|---|
| **1** | **Linux (`r8169`)** | 空闲几分钟后直连网口掉到 `100 Mb/s`，或跑大 Prompt 突然报 `send failed (10054)` 断连 | Linux Realtek 2.5GbE 驱动默认开启 **EEE 节能以太网** + **PCIe Runtime PM**，空闲/突载会触发 10 秒 PHY 闪断或降速协商 | `ethtool --set-eee <nic> eee off` + `echo on > /sys/class/net/<nic>/device/power/control` + 速率不为 `2500` 时 `ethtool -r <nic>`，写入 `systemd` 开机自启 |
| **2** | **Linux (AMD APU)** | Linux 下推理速度比 Windows 还慢 30%~40% | Linux `amdgpu` 默认 `power_dpm_force_performance_level = auto`，8060S 频率被压在 `1754 MHz / 63W` | 写入 `echo high > /sys/class/drm/card*/device/power_dpm_force_performance_level`，锁定 **2900 MHz** 满血频点 |
| **3** | **Linux (BIOS 96G UMA)** | 96 GiB 专用显存只分配了 6 GB 专家池，狂读 SSD 掉到 5 tok/s | 引擎将 `integrated=1` 误判为无独立显存的统一内存平台（如 DGX Spark），按 `/proc/meminfo` 剩余系统 RAM（24G）扣 16G 预留 | 为 BIOS 专用显存划分独立开关（跳过 `MemAvailable` 截断），直接按 `hipMemGetInfo` 96 GiB 分配 |
| **4** | **Linux (无头/重启)** | 112 重启后未登录桌面，模型盘找不到、15 分钟后整机睡死失联 | GNOME `udisks2` 仅在 GUI 登录后挂载 `/run/media/...`，且 Fedora Workstation 默认 15 分钟自动挂起 | ① `systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target` 彻底封死休眠；② 在 `systemd` oneshot 中按 UUID 自动 `mount -t ntfs3` 挂载模型盘；③ 遥测服务 `node_monitor.py` 绑定 `0.0.0.0:8765` 并设为 `Restart=always` |
| **5** | **Windows (亮屏主卡)** | 同一张 7900 XTX 24G，Prefill 突然暴跌 26 倍（4K 从 3s 变 75s） | Windows 11 WDDM 存在 **~16.6 GiB 单卡驱逐悬崖**，且亮屏主卡的 **DWM 桌面常驻占用 1.4~1.8 GB 不会体现在 `hipMemGetInfo` 中**；叠加 Prefill 临时 scratch 越线后权重被静默逐出到共享内存（走 PCIe 读） | 亮屏主卡预留必须覆盖 `24 - 16.6 + DWM(1.5G) + scratch`（实测设 `RESERVE >= 9~10 GB` 或关闭桌面浏览器硬件加速），严守实际总占用 `< 16.6 GiB` |
| **6** | **Windows + Linux SSH** | SSH 走局域网 Wi-Fi 偶发超时、`nohup ... &` 挂死 SSH 通道 | Wi-Fi 省电/路由波动 + `nohup` 未脱离标准句柄导致 SSH 等待子进程退出 | ① `~/.ssh/config` 直接指向直连网口 `10.77.0.2`（`< 1 ms` 永不掉线）；② 远端拉起后台进程一律用 `setsid -f <cmd> >log 2>&1 </dev/null`，SSH 毫秒级返回 |
| **7** | **AMD 消费级卡间 P2P** | 疑惑双 7900 XTX 能否像专业卡一样直通不走内存 | **Linux ROCm 开源驱动原生不封锁消费级 PCIe P2P**（关 ACS + 开 ReBAR 即可直通）；**Windows WDDM 闭源驱动不开放消费级 P2P**，必须经 Pinned RAM 中转 | 层切分（Layer Split）每 token 仅传 8–64 KB，Pinned RAM 中转仅耗时 ~0.03 ms 几乎零损耗；只有 TP=2 张量并行才吃卡间带宽（且受 OCuLink x4 物理上限约束） |

### 4. 一句话总结：什么时候值得把从机从 Windows 换成 Linux？
- **如果从机是 128 GB 统一内存 APU（如 AI Max+ 395 / 8060S）**：**强烈推荐切 Linux + ROCm**。它彻底解除了 Windows Commit / WDDM 显存墙（96 GiB 专用显存全额稳定驻留），网络协议栈延迟更低，配合 `hipBLASLt` 原生标定与 `systemd` 无人值守服务，可以当作一台**静默、免维护的 96 GB 显存算力盒子**，通过一根网线直接给 Windows 主力机扩容！
