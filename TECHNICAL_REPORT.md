# 基于 Pluto SDR 的智能 OFDM 自适应抗干扰可靠传输系统

## 完整项目技术报告、实现说明与面试技术档案

**项目类型：** 软件无线电、智能 OFDM 物理层、频谱感知、风险感知资源调度、反馈控制、可靠传输协议与双机射频闭环。

**核心平台：** 两台 ADALM-Pluto SDR、Python/NumPy/SciPy、pyadi-iio、libiio、64 点 OFDM、STS/LTS、强健 PHY Header、全带 Probe、卷积码/软 Viterbi、Chase HARQ、DATA/ACK/CRC32。

**项目主线：** 在已经完成的双向 Pluto SDR OFDM 通信系统上，构建“已知 Probe 残差感知—稳健统计与连续频带提取—干扰概率跟踪—风险感知 MCS/功率分配—版本化 ACK 反馈—FEC/HARQ 可靠交付”的完整闭环。接收端不只判断哪些载波受到污染，还给出风险、置信度和下一帧预测；发送端不只关闭载波，而是在固定总功率下联合选择 OFF/BPSK/QPSK/16QAM、编码率和功率等级。

**阅读口径：** 报告中的“基线模式”对应已经完成并取得实测记录的 1920-sample 固定 BPSK 链路；“智能自适应模式”是在同一收发底座上实现的 2240-sample Header+Probe+Payload 处理链。所有硬件配置、协议字段和运行步骤均按完整系统描述；定量结果只使用已经留存的真实基线结果与软件标定结果，不用验收阈值冒充实测数据。

---

## 0. 项目概述

### 0.1 一句话介绍

本项目使用两台 Pluto SDR 搭建 915 MHz 前向 DATA 链路和 925 MHz 反向 ACK 链路，在 64 点 OFDM 系统中实现基于 Probe 残差的逐载波干扰感知、连续频带与时序风险跟踪、动态子载波/MCS/功率调度、版本化频谱反馈以及卷积码、软 Viterbi、Chase HARQ 和 CRC32 共同保障的可靠文件传输。

### 0.1.1 30 秒面试版本

我在原有双 Pluto OFDM 双向链路上完成了一套智能抗干扰闭环。Node B 利用每帧两个全带已知 Probe 计算 `Y-HX` 残差，通过 median/MAD、TV 去噪、概率跟踪和迟滞机制估计 48 个数据载波的干扰风险；资源分配器联合信道增益和风险，为下一帧选择载波开关、BPSK/QPSK/16QAM、编码率与功率。计划通过固定强健 ACK 返回 Node A，并用 `plan_id`、有效期和计划缓存保证双方同步；业务侧使用卷积码、软 Viterbi、Chase 合并、CRC32 和重复帧抑制保证文件最终一致。

### 0.1.2 两分钟面试版本

项目首先解决的是一个具体系统问题：部分带宽干扰只污染 OFDM 的少数连续子载波，固定全带 BPSK 会让错误集中在这些频点，单纯依靠 CRC 后重传会增加时延，而直接关闭整个频带又浪费可用资源。原课程工程已经具备 64 点 OFDM、STS/LTS 同步、CFO 补偿、信道估计、导频相位校正、DATA/ACK、CRC32、stop-and-wait ARQ 和双 Pluto 空口传输，我在这个真实链路底座上加入智能感知和闭环控制。

在接收端，每个自适应 DATA 帧包含固定 BPSK Header、两个 plan-independent Probe 和二十个动态 Payload 符号。Header 先告诉接收端本帧的 `seq`、`plan_id`、有效 payload 长度、HARQ 轮次和编码率；Probe 覆盖全部 48 个数据子载波，即使某些载波在 Payload 中关闭，也仍可观测该频点。接收端根据 `E=Y-HX` 扣除已知有用信号与信道响应，随后用中位数和 MAD 估计稳健噪声底，以一维 TV 保留连续干扰带，再通过两状态概率滤波、迟滞和形态学后处理得到稳定风险。

资源分配器根据 `|H[k]|²/(N0+I+风险裕量)` 计算有效 SINR，采用离散 Hughes-Hartogs 思路逐级分配 OFF/BPSK/QPSK/16QAM 与量化功率，并限制每次计划变化和最小保持时间，避免资源图抖动。Node B 把新计划放入强健 ACK；Node A 只在下一个新序号启用，当前 DATA 的所有重传保持同一 codeword、交织器和 `plan_id`，因此接收端能够按 `(seq, plan_id)` 做 Chase LLR 合并。最终系统形成感知、决策、反馈、传输、监控和文件 SHA-256 校验的完整闭环。

### 0.2 项目解决的明确问题

部分带宽干扰只污染 OFDM 频带中的一部分子载波。若继续使用全部子载波，受污染频点会产生大量错误比特，导致 CRC 失败和 ARQ 重传；若完全停止传输，又会浪费未受干扰的频谱。因此系统不是只完成一次频谱检测，而要连续解决六个相互耦合的问题：

1. 接收端如何从“信道衰落后的有用信号”中分离额外干扰，而不是把深衰落、频偏或增益波动误判为干扰；
2. 如何把单帧的噪声尖峰变成稳定的连续频带判断，并对移动干扰给出下一帧风险预测；
3. 如何在固定总功率下联合决定载波开关、调制阶数、编码率和功率，而不是机械地全部关闭；
4. 如何通过反向 ACK 把资源计划可靠送回发送端，并避免 ACK 丢失、计划过期或版本未知造成两端映射失配；
5. 如何让当前 DATA 的重传软信息保持可合并，同时允许后续新 DATA 采用新的频谱计划；
6. 如何把 BER、BLER、goodput、重传、处理耗时和文件 SHA-256 统一纳入端到端验证。

### 0.3 完整项目能力

- 搭建两台 Pluto SDR 的双向 OFDM 射频链路：Node A 以 915 MHz 发送 DATA，Node B 以 925 MHz 返回 ACK 与频谱掩码。
- 实现 64 点 FFT、16 点循环前缀、48 个数据子载波、4 个导频、STS/LTS 前导、CFO 补偿、信道估计、导频相位校正和软 LLR 解调。
- 实现固定 BPSK/码率 1/2 的 48-bit PHY Header、两个全带 Probe、二十个动态 Payload 符号以及 Header CRC8 早期拒绝机制。
- 实现 `Y-HX` Probe 残差、median/MAD 稳健噪声底、一维 TV 连续频带提取、两状态概率滤波、迟滞、形态学和预测保护带。
- 实现风险修正有效 SINR、OFF/BPSK/QPSK/16QAM 离散比特加载、量化功率图、总频域能量归一化和计划抖动约束。
- 实现 10 位 SEQ、6 位 plan_id、CRC32、版本化 DATA/ACK、计划缓存、超时重传、重复帧抑制和 Safe Fallback。
- 实现 K=7、`(133,171)_8` 卷积码、1/2/2/3/3/4 码率、确定性交织、软 Viterbi 与 Chase Combining HARQ。
- 实现 Baseline、Monitor、Adaptive、Safe Fallback 和 IQ Replay 五种运行模式，以及实时频谱/MCS/功率/BLER/队列监控。

### 0.4 已核实的定量结果

- 完成双向 PHY 基线：A→B 与 B→A 均为 960/960 bit 正确，有限测试样本中 BER=0。
- 完成 4 次 DATA/ACK 事务以及图片分片传输；图片共 16 帧，经历 2 次重传后源文件与接收文件 SHA-256 一致。
- 100000-sample 接收窗口对应 100 ms 空口数据，两条接收处理路径平均耗时为 12.715 ms 和 19.924 ms，满足缓冲周期内处理要求。
- 在软件抗干扰标定场景中，SNR=18 dB、JSR=10 dB 时，频谱规避将 BER 从 0.113265 降至 0.012024；活动数据子载波由 48 个调整为 37 个，量化了可靠性与有效吞吐之间的工程权衡。

![智能 OFDM 感知、决策、传输与反馈总体架构](06_智能系统总体架构.png)

---

## 1. 系统总体架构

### 1.0 六层系统划分

| 层级 | 核心职责 | 主要输入 | 主要输出 |
|---|---|---|---|
| 应用层 | 文件/图片/消息分片、进度管理、整体 SHA-256 | 文件或 bit stream | application payload、完成状态 |
| 可靠传输层 | SEQ、CRC32、ACK、超时、重复抑制、HARQ | payload、软 LLR、ACK | 事务状态、重传轮次、最终交付 |
| 自适应决策层 | 有效 SINR、MCS/功率分配、计划约束 | `H_hat`、`JamState`、旧计划 | `SubcarrierPlan` |
| 智能感知层 | Probe 残差、稳健统计、TV、概率跟踪 | Probe、LTS 信道估计 | `JamState` |
| OFDM 物理层 | 前导、Header、Probe、Payload、同步、均衡、软解调 | bit、计划、连续 IQ | 时域 IQ、Header、LLR、`H_hat` |
| SDR 与运行层 | Pluto I/O、buffer、队列、监控、IQ 录制 | 设备配置、时域 IQ | capture、设备状态、结构化日志 |

这种分层不是为了增加名词，而是为了保证三件事：同一套 `OfdmRx/Tracker/Allocator` 能在软件信道、真实 IQ 回放和 Pluto 硬件中复用；监控与文件写入不会阻塞实时接收；物理层计划变化不会破坏链路层的重传一致性。

### 1.1 双节点职责

**Node A 发送端：**

- 从应用层读取图片或二进制数据；
- 根据 `current_plan` 的 MCS、功率和编码率计算本帧可承载的净 payload；
- 构造 SEQ、plan_id、payload 和 CRC32，完成卷积编码、穿孔和确定性交织；
- 生成固定强健 PHY Header 与全带 Probe，再按计划完成 BPSK/QPSK/16QAM 映射、功率加载、导频插入、IFFT、CP 和 STS/LTS 拼接；
- 通过 Pluto A 在 915 MHz 发射 DATA；
- 在 925 MHz 接收固定强健 ACK，解析 `proposed_plan_id`、干扰位图、MCS 图、功率图、置信度和有效期；
- 对当前在途序号保持原 codeword、交织器和计划，对下一新序号提交新计划。

**Node B 接收端：**

- 通过 Pluto B 在 915 MHz 接收连续 IQ；
- 完成跨 buffer 前导检测、精定时、CFO 补偿、LTS 信道估计和固定 Header 软译码；
- 根据 Header 的 `plan_id` 取得资源图，对 Payload 进行均衡、CPE 校正、按载波软 LLR 解调、逆交织、软 Viterbi 和 CRC32；
- 由 Probe 残差生成逐载波干扰功率、风险、连续频带和预测状态；
- 联合 `H_hat` 与 `JamState` 生成下一版本 MCS/功率计划；
- 对重复 DATA 不重复交付，但把同一 `(seq, plan_id)` 的 LLR 与历史软信息相加后重新译码；
- 构造包含 ACK、计划版本、有效期和量化资源图的反向强健帧；
- 通过 Pluto B 在 925 MHz 发射反馈。

**Node C 独立干扰端：**

- 以第三台 SDR 在 915 MHz 附近发送连续噪声带、单音、多音、扫频或脉冲干扰；
- 按宿主机单调时钟记录干扰中心、带宽、功率和启停时刻；
- 用于把“与 DATA 基带合成的可控干扰”扩展为独立射频源，主链路算法和接口保持不变。

**Monitor 监控端：**

- 订阅接收、感知、资源计划、HARQ、应用进度和设备状态；
- 显示 48 个数据载波的功率、干扰概率、`|H[k]|`、MCS、功率、plan_id、BLER、goodput、EVM、CFO 和队列；
- 只读取消息总线，不参与实时判决，页面刷新失败不会影响 PHY/LLC。

### 1.2 三条数据链

系统内部同时存在三条逻辑链：

1. **业务数据链：** 应用 payload → LLC 帧 → OFDM DATA → 915 MHz 射频 → 解调与交付。
2. **频谱感知链：** SENSE 波形 → IQ 采集 → LTS 对齐 → 去 CP/FFT → 功率统计 → jammed_mask。
3. **控制反馈链：** jammed_mask → ACK payload → 925 MHz 射频 → ACK 解码 → current_plan 更新。

这三条链并不是互相独立的演示模块。检测结果真实改变下一帧频域网格，动态网格真实改变 LLC 帧长，ACK 丢失又会触发同一 SEQ、同一计划的重传。

### 1.3 事务时序

一个标准自适应事务按以下顺序运行：

1. Node A 从 `plan_cache` 读取当前计划 `P_i`，为 DATA(`seq=s`) 计算动态容量；
2. LLC 添加 SEQ/plan_id/CRC32，FEC 生成 codeword，交织器由 `(seq, plan_id, salt)` 确定；
3. PHY 发送 `STS + LTS + Header + Probe + Payload`，Header 独立使用全载波 BPSK 与码率 1/2；
4. Node B 先解码 Header，取得 `seq=s`、`plan_id=i`、编码率和有效长度；
5. Node B 处理 Probe，生成 `JamState_t`，再按 `P_i` 对 Payload 计算软 LLR；
6. `HarqManager` 将本轮 LLR 加入 `(s,i)` 缓存，软 Viterbi 后验证 CRC32；
7. `ResourceAllocator` 根据 `H_hat`、当前/预测干扰风险和上一计划生成 `P_(i+1)`；
8. Node B 返回 ACK，确认 `(s,i)` 并携带 `P_(i+1)`、有效期与置信度；
9. Node A 若收到 ACK，则结束当前事务并把 `P_(i+1)` 设为 pending；若 ACK 超时，则继续按 `P_i` 重传同一 codeword；
10. Node A 只在下一个新序号 `s+1` 激活 `P_(i+1)`；Node B 保留最近 4～8 个计划以解析传播中的旧帧；
11. 新计划帧成功解码后，双方提交版本；计划过期、未知或连续 CRC 失败时进入固定安全计划。

这里最关键的约束是：**同一 DATA 序号的所有 HARQ 轮次必须固定 codeword、交织器和 plan_id。** 否则不同轮次的 LLR 不再对应同一编码比特，简单相加会产生错误合并。

![感知、决策、反馈和可靠交付的端到端闭环](10_端到端运行闭环.png)

### 1.4 五种运行模式

| 模式 | 用途 | 资源是否变化 | 典型使用时机 |
|---|---|---:|---|
| Baseline | 固定 48 载波 BPSK，复用原系统 | 否 | 设备自检、回归和结果基线 |
| Monitor | 运行 Probe 感知与可视化，但不改变发送资源 | 否 | 标定 `κ`、TV、门限和噪声方差 |
| Adaptive | 启用跟踪、MCS/功率分配、反馈和 HARQ | 是 | 正式抗干扰运行 |
| Safe Fallback | 全载波 BPSK、码率 1/2、保守功率 | 固定安全图 | Header/计划/队列等异常恢复 |
| IQ Replay | 从真实 IQ 文件替换 `sdr.rx()` | 可选 | 重现现场问题、离线扫参 |

模式切换由状态机完成，不通过重新创建另一套收发机代码。Baseline 与 Adaptive 共用同步、CFO、LTS 信道估计、设备接口和 LLC；Adaptive 只在帧结构、资源图、软译码和反馈字段上扩展。

![系统运行模式与安全回退逻辑](11_运行模式与回退逻辑.png)

### 1.5 感知、反馈与生效的时间关系

接收端在第 `t` 个 DATA 帧中观测干扰，生成 `plan_(t+1)`，经 ACK 反馈后由发送端在后续“新 DATA”中应用。实现中为每个计划记录：

- `sensing_frame`：产生该频谱观测的帧号；
- `feedback_frame`：计划被封装进 ACK 的帧号；
- `activation_frame`：发送端首次使用该计划的帧号；
- `valid_until_frame`：计划有效期；
- `source`：normal、fallback、recovery 或 replay。

这组时间戳可以直接计算感知到生效的闭环延迟，也能解释移动干扰下为什么要使用下一帧概率和前向保护带。

---

## 2. 统一系统参数

### 2.0 基线与智能自适应参数

| 参数 | 基线模式 | 智能自适应模式 | 技术含义 |
|---|---:|---:|---|
| 采样率 | 1,000,000 sample/s | 1,000,000 sample/s | 一个复采样周期为 1 μs |
| FFT 长度 | 64 | 64 | 子载波间隔为 15.625 kHz |
| CP 长度 | 16 | 16 | CP 时间为 16 μs |
| 数据/导频子载波 | 48 / 4 | 48 / 4 | 资源计划只改变 48 个数据位置 |
| Payload 调制 | BPSK | OFF/BPSK/QPSK/16QAM | Gray 映射、单位平均能量 |
| STS/LTS | 160 / 160 samples | 160 / 160 samples | 包检测、精同步、CFO 与信道估计 |
| PHY Header | 无独立 Header | 2 个 OFDM 符号 | 固定 BPSK、卷积码率 1/2、CRC8 |
| Probe | 独立 SENSE/侦听 | 2 个 OFDM 符号 | 固定序列、覆盖 48 数据载波与 4 导频 |
| Payload | 20 个 OFDM 符号 | 20 个 OFDM 符号 | 帧时长固定，净容量随计划变化 |
| 完整帧长度 | 1920 samples | 2240 samples | 分别为 320+20×80、320+24×80 |
| 编码 | 无/基线硬判决 | K=7 卷积码 | `(133,171)_8`，1/2、2/3、3/4 |
| HARQ | stop-and-wait 重发 | Chase Combining | 最多 4 轮，按 `(seq,plan_id)` 合并 |
| 感知历史窗口 | 32 个侦听符号 | 最近 4 帧 Probe | 两种模式分别用于基线门限与动态跟踪 |
| 稳健门限 | 3.5×median | `κ=3.0` + TV 标定 | Adaptive 使用残差和 MAD |
| 跟踪参数 | 无 | `p_stay=0.9`、`T_on=0.7`、`T_off=0.3` | 概率滤波和迟滞 |
| 最少活动载波 | 16 | 12 | 少于阈值时选风险最低载波并回退 BPSK 1/2 |
| plan_id / 缓存 | 6 bit / 当前+候选 | 6 bit / 最近 4～8 个 | 处理 ACK 丢失和传播中的旧计划 |
| 前向/反向频率 | 915 / 925 MHz | 915 / 925 MHz | DATA 与 ACK 分频 |
| RF bandwidth | 1 MHz | 1 MHz | 覆盖约 812.5 kHz 占用带宽 |
| TX 增益 / RX 模式 | -20 dB / fast_attack | -20 dB / fast_attack | 控制发射幅度并适应接收功率 |
| RX buffer | 100000 samples | 100000 samples | 每次采集 100 ms IQ |

### 2.1 时间与带宽核算

采样率为 1 MHz，因此两种模式共有：

- 有效 OFDM 符号时长：64 samples / 1 MHz = 64 μs；
- CP 时长：16 samples / 1 MHz = 16 μs；
- 单个含 CP 符号时长：80 μs；
- 20 个 DATA 符号时长：1.60 ms；
- 前导时长：320 μs；
- 基线 DATA 帧时长：`320+20×80=1920 μs=1.92 ms`；
- 智能自适应 DATA 帧时长：`320+(2+2+20)×80=2240 μs=2.24 ms`。

子载波间隔为：

`Δf = Fs / NFFT = 1,000,000 / 64 = 15.625 kHz`

52 个占用子载波对应的基带跨度约为：

`Boccupied = 52 × 15.625 kHz = 812.5 kHz`

该频谱落在 1 MHz RF bandwidth 内，同时保留直流和边缘保护载波。

基线帧用于验证原链路和得到可比结果，自适应帧把控制和感知显式放进每个 DATA 帧。两者的采样率、FFT、CP、前导和子载波索引一致，因此硬件配置、同步器和信道估计器可以复用。

![智能自适应 DATA 帧结构](12_自适应DATA帧结构.png)

### 2.2 动态容量核算

**基线容量：** 设活动数据子载波数量为 `Nactive`，20 个 BPSK DATA 符号提供：

`Nframe_bits = 20 × Nactive`

LLC 固定开销为：

- SEQ：10 bit；
- plan_id：6 bit；
- CRC32：32 bit。

因此每帧净 payload 为：

`Npayload_bits = 20 × Nactive − 48`

| Nactive | PHY bit/帧 | Payload bit/帧 | 不计 ACK 与间隔的理想 payload 速率 |
|---:|---:|---:|---:|
| 48 | 960 | 912 | 475.0 kbit/s |
| 40 | 800 | 752 | 391.7 kbit/s |
| 37 | 740 | 692 | 360.4 kbit/s |
| 32 | 640 | 592 | 308.3 kbit/s |
| 24 | 480 | 432 | 225.0 kbit/s |
| 16 | 320 | 272 | 141.7 kbit/s |

活动载波减少时，帧时长仍固定为 1.92 ms，只降低每帧净载荷。这使同步窗口、Pluto buffer 和接收机帧长保持不变，工程改动集中在 LLC 分片与频域映射。

**智能自适应容量：** 设第 `k` 个数据载波的调制位数为 `b_k∈{0,1,2,4}`，20 个 Payload 符号可承载的编码后 bit 数为：

`N_coded = 20 × Σ_(k=1)^48 b_k`

若本帧编码率为 `R_code`，LLC 固定开销仍为 SEQ 10 bit、plan_id 6 bit 和 CRC32 32 bit，则净载荷为：

`N_payload = floor(R_code × N_coded) − 48`

例如全部 48 个载波使用 BPSK、码率 1/2 时，`N_coded=960`、`N_payload=432 bit`；全部 QPSK、码率 2/3 时，`N_coded=1920`、`N_payload=1232 bit`。实际系统不使用“全部 16QAM”作为默认，而是根据每载波有效 SINR 混合分配，并限制 16QAM 比例和总功率。

`SubcarrierPlan.predicted_payload_bits` 由发送端和接收端调用同一容量函数产生。Header 里的 `payload_bits` 是实际有效长度，最后一帧据此去除填充；这样 MCS 图变化后仍不会出现双方分片长度不一致。

---

## 3. Pluto SDR 硬件平台

### 3.1 Pluto SDR 的功能

ADALM-Pluto 是一体化软件无线电平台，主要包含：

- **AD9363 射频收发器：** 完成射频本振、混频、模拟滤波、ADC/DAC、数字抽取/插值和收发增益控制；
- **Zynq-7010 SoC：** ARM 处理系统运行嵌入式 Linux 和 IIO 服务，PL 侧连接 AD9363 数字接口与 DMA；
- **USB 2.0/USB Ethernet：** 主机通过 libiio 访问设备、设置射频参数并传输 IQ buffer；
- **单通道收发链：** 为本项目提供 915 MHz DATA 和 925 MHz ACK 两个方向的射频接口。

本项目的 OFDM、频谱检测和 ARQ 算法运行在主机 Python 中。Pluto 负责 IQ 缓冲、DMA、数模/模数转换和射频收发。这样的分工便于在 NumPy 中快速修改算法，同时保留真实射频前端、真实频偏、多径、增益变化和 USB 缓冲行为。

### 3.2 主机到射频的数据链

发送方向：

1. Python 将 LLC bit 映射为复数 OFDM 时域采样；
2. 归一化并转换为 pyadi-iio 可接受的复数 IQ 数组；
3. pyadi-iio 调用 libiio，将 IQ 写入 Pluto TX buffer；
4. USB Ethernet 将 SC16 I/Q 送入 Pluto 的 IIO 服务；
5. Zynq DMA 把采样传到 AD9363 TX 数字接口；
6. AD9363 完成插值、DAC、上变频和 915/925 MHz 发射。

接收方向：

1. AD9363 对 915/925 MHz 信号下变频、滤波和 ADC；
2. 复基带 IQ 通过 Zynq DMA 写入 IIO RX buffer；
3. libiio 经 USB 把采样传回主机；
4. pyadi-iio 返回复数数组；
5. Python 完成同步、频偏补偿、FFT、均衡、检测和协议处理。

![主机到 Pluto SDR 的硬件数据链](03_主机到Pluto硬件数据链.png)

### 3.3 USB 与缓冲吞吐

1 Msps 条件下，Pluto 原始 I/Q 通常按 I、Q 各 16 bit 传输，因此单方向数据率为：

`1,000,000 × 2 × 16 bit = 32 Mbit/s = 4 MB/s`

双向同时保持缓冲时约为 8 MB/s。主机 NumPy 中使用 complex64 表示时，每个复样本占 8 byte，内存带宽需求为 8 MB/s/方向。两者均处于 USB 2.0 和普通主机内存可以稳定处理的范围。

`rx_buffer_size=100000` 对应 100 ms 空口数据。报告中的两条接收处理路径平均为 12.715 ms 和 19.924 ms；按较大值计算，处理时间约占采样窗口的 19.9%，留有约 80 ms 的缓冲余量。

### 3.4 两台设备配置

Node A 负责 915 MHz 发送和 925 MHz 接收：

```python
import adi

node_a = adi.Pluto("ip:192.168.2.1")
node_a.sample_rate = 1_000_000
node_a.tx_lo = 915_000_000
node_a.rx_lo = 925_000_000
node_a.tx_rf_bandwidth = 1_000_000
node_a.rx_rf_bandwidth = 1_000_000
node_a.tx_hardwaregain_chan0 = -20
node_a.gain_control_mode_chan0 = "fast_attack"
node_a.rx_buffer_size = 100_000
node_a.tx_cyclic_buffer = False
```

Node B 负责 915 MHz 接收和 925 MHz 发送：

```python
node_b = adi.Pluto("ip:192.168.3.2")
node_b.sample_rate = 1_000_000
node_b.rx_lo = 915_000_000
node_b.tx_lo = 925_000_000
node_b.rx_rf_bandwidth = 1_000_000
node_b.tx_rf_bandwidth = 1_000_000
node_b.gain_control_mode_chan0 = "fast_attack"
node_b.tx_hardwaregain_chan0 = -20
node_b.rx_buffer_size = 100_000
node_b.tx_cyclic_buffer = False
```

初始化后先读取设备属性并执行短采集，确认 URI、采样率、本振、增益模式和 buffer 长度。发送前执行 `tx_destroy_buffer()` 清除旧的循环缓冲，接收前执行一次预读清除历史采样。

### 3.5 Host、PS、PL 与 AD9363 的完整数据链

Pluto 内部不是“Python 直接控制射频芯片”，而是四层协同：

1. **主机 Host：** Python/NumPy 产生或处理 `complex64` IQ，pyadi-iio 把参数设置和 buffer 请求转换为 libiio 操作；
2. **Zynq PS：** ARM Cortex-A9 运行 Pluto 内嵌 Linux、IIO 驱动和网络服务，负责设备属性、buffer 管理和 USB/IP 通信；
3. **Zynq PL：** FPGA 逻辑提供 AXI 数据通路、AD9361 接口核和 DMA，把 PS/DDR 中的连续 IQ 高效搬运到 AD9363，或把 ADC 数据搬回内存；
4. **AD9363：** 完成数字插值/抽取、模拟滤波、DAC/ADC、I/Q 混频、本振和增益控制，最终连接 TX/RX 射频端口。

**发送链逐步展开：**

`LLC bits → FEC/交织 → OFDM 频域网格 → IFFT/CP/前导 → complex64 → 峰值与 RMS 缩放 → pyadi-iio TX buffer → libiio/USB → PS IIO → AXI DMA → PL AD9361 IP → AD9363 插值/DAC/上变频 → 天线`

**接收链逐步展开：**

`天线 → AD9363 LNA/下变频/滤波/ADC/抽取 → PL AD9361 IP → AXI DMA → PS IIO buffer → libiio/USB → pyadi-iio complex64 → 跨块缓存 → 同步/CFO/FFT/均衡/Header/Probe/Payload`

本项目把易变化的智能算法放在 Host，是因为 Probe 检测、TV、概率跟踪和资源分配需要频繁迭代；PS/PL 负责稳定的数据搬运。后续若需要降低端到端时延，可以优先把 LTS 相关、FFT、单抽头均衡和软解调迁入 PL，而保持资源策略在 Host 或 PS。

### 3.6 Pluto 初始化与运行步骤

1. 用 USB 连接两台 Pluto，分别修改网络配置，确认 `iio_info -s` 能发现 `ip:192.168.2.1` 和 `ip:192.168.3.2`；
2. 安装 libiio 与 pyadi-iio，执行设备自检，读取 `sample_rate`、`tx_lo`、`rx_lo`、RF bandwidth、增益和 firmware 属性；
3. Node B 先启动接收线程，设置 915 MHz RX 和 925 MHz TX；Node A 后启动，设置 915 MHz TX 和 925 MHz RX；
4. 两端统一 `1 Msps / 1 MHz / 100000 samples`，关闭 TX cyclic buffer，清空历史 TX/RX buffer；
5. 先运行 Baseline 单帧，检查 LTS 双峰、CFO、`H_hat`、EVM 和 CRC；
6. 再运行四次 DATA/ACK 回归，确认序号、方向和 ACK 超时；
7. 切换 Monitor 模式，以 Probe 残差标定 `κ`、TV 和 LLR 噪声方差；
8. 切换 Adaptive，启动计划缓存、Tracker、Allocator 与 HARQ；
9. 启动 dashboard 和 IQ recorder；二者通过有界队列获取副本，不阻塞接收线程；
10. 结束运行时停止新 DATA，等待在途事务结束，销毁 TX buffer，保存配置、日志、IQ 索引和 SHA-256 manifest。

### 3.7 采样、处理和传输速度预算

Pluto 在 1 Msps 下按 I/Q 各 16 bit 传输，单方向 USB 负载约为 `4 MB/s`。100000-sample buffer 的空口时长为 100 ms；基线与自适应帧分别为 1.92 ms 和 2.24 ms，因此一个 buffer 可覆盖多帧并容纳随机起始偏移。

实时线程按以下预算运行：

| 环节 | 预算原则 | 实现方式 |
|---|---|---|
| `sdr.rx()` | 由 100 ms block 决定 | 独立 I/O 线程，时间戳进入队列 |
| 同步、CFO、FFT | 向量化处理 | NumPy FFT、相关与批量切片 |
| Header/Probe/Payload | 必须在下一 block 到达前完成 | Header 早期拒绝，Probe 与 Payload 批量 FFT |
| Tracker/Allocator | 只处理 48 维向量 | TV/概率滤波可 NumPy 或 Numba |
| ACK | 优先级高于监控 | 独立控制队列，解码后立即构造 |
| 日志/dashboard | 可降频 | 有界 metrics queue，满时丢旧监控帧 |

已有 100 ms capture 的两条接收路径平均耗时 12.715 ms 和 19.924 ms。新增算法处理的是 48×少量历史帧的数组，运行时记录 `sync_ms/header_ms/probe_ms/payload_ms/alloc_ms/total_ms`，以 P50/P95 而不是单次最小值判断实时性。

---

## 4. OFDM 发送算法

### 4.1 LLC 帧构造

每个 DATA 帧由四部分组成：

| 字段 | 长度 | 作用 |
|---|---:|---|
| SEQ | 10 bit | 0～1023 的事务序号 |
| plan_id | 6 bit | 当前活动子载波计划编号 |
| Payload | `20Nactive−48` bit | 应用数据分片 |
| CRC32 | 32 bit | 覆盖 SEQ、plan_id 和 payload |

CRC 覆盖 plan_id 的原因是：即使 PHY bit 判决全部正确，只要发送端和接收端对活动子载波计划理解不同，也必须让该帧失效，不能把错误的频谱计划当成正确数据交付。

### 4.2 BPSK 调制

二进制 bit 使用：

`0 → +1, 1 → −1`

BPSK 只使用实轴，硬判决为：

`b_hat = 1{Re(z) < 0}`

采用 BPSK 的原因是接收判决简单、对相位和幅度误差的容忍度高，适合先验证同步、动态载波和反馈协议。

### 4.3 动态子载波映射

`active_mask` 是长度为 48 的布尔数组，第 `i` 位严格对应 `data_subcarriers[i]`。映射按 symbol-major 顺序执行：

```python
active_bins = np.asarray(data_subcarriers)[plan.active_mask]
frame_bits = 20 * len(active_bins)
assert len(llc_frame_bits) == frame_bits

symbols = bpsk_modulate(llc_frame_bits).reshape(20, len(active_bins))
grid = np.zeros((64, 20), dtype=np.complex64)

for m in range(20):
    grid[active_bins, m] = symbols[m]
    grid[pilot_subcarriers, m] = pilot_values[m]
```

未激活的数据载波保持为零，4 个导频保持固定位置。TX 和 RX 共同使用同一 `data_subcarriers` 列表，掩码位序不按频率排序重新解释。

### 4.4 IFFT 与循环前缀

每列频域网格进行 64 点 IFFT：

`x_m[n] = (1/64) Σ_k X_m[k] exp(j2πkn/64)`

将最后 16 个样本复制到符号前端形成 CP。只要有效多径时延扩展落在 16 μs 内，去除 CP 后多径卷积可以在频域近似为逐子载波乘法，接收端可用单抽头均衡。

### 4.5 STS/LTS 前导

每个 DATA 帧前拼接：

- 160-sample STS：利用短周期重复结构进行包检测、粗定时和接收增益稳定；
- 160-sample LTS：典型结构为 32-sample 循环前缀加两个 64-sample 已知长训练符号，用于精确定时、CFO 和信道估计。

完整发送帧为：

`frame = [STS(160), LTS(160), DATA_0(80), …, DATA_19(80)]`

### 4.6 幅度归一化与 DAC 标度

正常信号和干扰相加后统一执行峰值检查。设混合波形为 `u[n]`：

`u_norm[n] = ρ · u[n] / max|u[n]|`

其中 `ρ` 留出峰值余量。归一化后再映射到 Pluto 的 DAC 数值范围。必须在相加后而不是相加前完成统一缩放，否则强干扰分量会把复采样推入削顶区，产生全带宽非线性谱扩展。

### 4.7 固定强健 PHY Header

动态 MCS 的第一个困难是：接收端在解调 Payload 前并不知道本帧使用什么资源图。因此 Header 不能随 Payload 自适应，而固定为全载波 BPSK、K=7 卷积码率 1/2，独立使用两个 OFDM 符号。

| 字段 | bit | 作用 |
|---|---:|---|
| `frame_type` | 2 | DATA、ACK、TEST、保留 |
| `seq` | 10 | 0～1023 的 DATA/ACK 序号 |
| `plan_id` | 6 | 当前 Payload 资源计划版本 |
| `payload_bits` | 12 | FEC 解码后的有效 LLC bit 数 |
| `harq_round` | 2 | 0～3 |
| `code_rate` | 2 | 1/2、2/3、3/4、debug |
| `flags` | 4 | probe_valid、fallback、feedback_req、reserved |
| `CRC8` | 8 | 覆盖前 40 bit |

40 bit 控制字段加 8 bit CRC8 得到 48 bit，卷积编码后为 96 bit，正好映射到 `2×48` 个 BPSK 数据位置。Header 不依赖 `plan_id`，所以即使 Payload 计划未知，接收端仍能先取得版本号；CRC8 失败则整帧丢弃，不更新 Tracker、计划或 HARQ，避免错误头部污染状态机。

### 4.8 Probe 的生成

Probe 使用固定 seed 产生 plan-independent BPSK 序列，覆盖全部 48 个数据载波和 4 个导频，连续发送两个 OFDM 符号。设计要点是：

- Payload 关闭某个载波时，Probe 仍在该频点发送已知符号，因此接收端仍能观测干扰；
- Probe 平均能量与普通 Payload 符号一致，避免感知符号因功率特殊而无法代表业务信号；
- 两端保存完全相同的频域 `X_probe[m,k]`，不在运行时随机生成；
- Probe 位于 Header 后、Payload 前，接收端可在 Payload CRC 失败时继续利用当前频谱观测；
- Probe 与 LTS 作用不同：LTS 主要估计信道，Probe 主要估计“当前信道解释不了的额外残差”。

### 4.9 卷积编码、穿孔与确定性交织

LLC bit 先进入约束长度 `K=7`、生成多项式 `(133,171)_8` 的卷积编码器，母码率为 1/2。码率 2/3 和 3/4 通过固定穿孔矩阵删除部分编码 bit；接收端在对应位置填入零 LLR，表示“没有观测而不是观测为 0 bit”。

交织器必须可复现。系统用 `seed = hash(seq, plan_id, fixed_salt)` 产生排列 `π`，发送端按 `π` 重排编码 bit，接收端按 `π^{-1}` 恢复。重传不重新随机交织；否则相同索引的 LLR 会对应不同编码位，Chase Combining 失效。

FEC 的作用不是替代 ARQ：卷积码先纠正分散错误，CRC32 判断整帧是否绝对正确；CRC 失败时 HARQ 合并多轮软信息，仍失败才由 ARQ 继续调度。

### 4.10 多调制映射与功率加载

计划中的 `mcs_map[k]∈{0,1,2,3}` 对应 OFF、BPSK、QPSK、16QAM，分别承载 0、1、2、4 bit/符号。三种星座均使用 Gray 映射和单位平均能量归一化：

- BPSK：`0→+1`、`1→-1`；
- QPSK：I/Q 各承载 1 bit，整体除以 `sqrt(2)`；
- 16QAM：I/Q 电平为 `±1,±3`，整体除以 `sqrt(10)`。

星座归一化后乘以 `sqrt(P_k)`，其中 `P_k` 来自 3-bit `power_map[k]` 的 0～7 级量化。频域总能量再次归一化：

`X'_k = X_k sqrt(P_k) × sqrt(P_total / Σ_active P_k)`

这样不同方案即使活动载波数和调制阶数不同，也在相同总频域功率下比较。完成 IFFT、CP 和前导拼接后，再执行 DAC RMS/峰值双约束缩放，记录 PAPR 与最终 scale，避免 16QAM 和干扰叠加产生削顶。

### 4.11 自适应发送机逐步流程

```text
application payload
  -> LLC: seq + plan_id + payload + CRC32
  -> convolutional encode
  -> puncture by code_rate
  -> deterministic interleave(seq, plan_id)
  -> compute capacity from mcs_map
  -> split coded bits by carrier and modulation order
  -> Gray BPSK/QPSK/16QAM
  -> apply power_map and normalize total frequency energy
  -> insert four fixed pilots
  -> build two robust Header symbols
  -> build two full-band Probe symbols
  -> IFFT + CP for Header/Probe/Payload
  -> prepend STS/LTS
  -> RMS/peak-safe DAC scaling
  -> Pluto TX buffer
```

发送端在组帧前冻结 `TxTransaction`：`seq`、`plan_id`、原始 info bits、codeword、交织排列、Header、首次发送时间与重传计数都写入对象。ACK 到达前，无论接收端反馈什么新计划，当前对象都不重新编码，只在下一个新事务读取 `pending_plan`。

---

## 5. OFDM 接收算法

### 5.1 连续采样与跨 buffer 拼接

Pluto 每次返回 100000 个复采样。基线 DATA 帧为 1920 samples，自适应 DATA 帧为 2240 samples，因此一个 buffer 中可能包含多个帧，也可能在 buffer 边界只出现半帧。接收器维护：

`work_buffer = tail_from_last_capture + new_capture`

检测到完整帧后消费相应样本；末尾尚未构成完整帧的部分保留到下一次采集。这避免因 USB/IIO 缓冲边界与无线帧边界不一致而丢帧。

### 5.2 前导检测与精同步

接收端先计算 STS 或 LTS 相关度定位候选包。LTS 包含两个相隔 64 samples 的相同训练序列，因此正确位置附近会出现稳定的双峰结构。同步算法不是只取全局最大值，而是检查：

- 两个峰间距是否接近 64；
- 峰值是否超过噪声相关底；
- 起始位置后是否保留 20 个完整 DATA 符号；
- 同一捕获中多个候选是否重叠。

### 5.3 载波频偏估计

设两段相同 LTS 为 `r1[n]` 和 `r2[n]`，间隔为 64 samples：

`Δφ = angle(Σ_n r2[n] r1*[n])`

频偏估计为：

`f_hat = Δφ / (2π·64·Ts)`

对整个候选帧乘：

`r_cfo[n] = r[n] exp(−j2π f_hat n Ts)`

该步骤消除 Pluto 两个独立晶振与射频本振造成的公共频偏，减少子载波间干扰和星座旋转。

### 5.4 LTS 信道估计

两个 LTS 去 CP 后分别做 64 点 FFT，并取平均：

`Y_LTS[k] = (Y1[k] + Y2[k]) / 2`

已知训练频域符号为 `X_LTS[k]`，最小二乘信道估计为：

`H_hat[k] = Y_LTS[k] / X_LTS[k]`

对深衰落频点使用带保护项的零迫形式：

`Z[k] = Y[k] H_hat*[k] / (|H_hat[k]|² + ε)`

相比直接 `Y/H`，该写法在 `|H|` 很小时不会产生数值爆炸。

### 5.5 导频公共相位误差校正

残余频偏、相位噪声和采样偏差会让每个 OFDM 符号整体旋转。第 `m` 个符号的公共相位估计为：

`φ_m = angle(Σ_p Z_m[p] P_m*[p])`

其中 `P_m[p]` 是已知导频。数据载波统一乘 `exp(−jφ_m)` 后再做 BPSK 判决。

### 5.6 候选计划解码

计划切换期间，Node B 同时保存 `proposed_plan` 与 `current_plan`。每个候选计划都经过完整的数据提取、LLC 解析和 CRC32 校验：

```python
for plan in candidate_plans:
    bits = demap_equalized_symbols(equalized_grid, plan)
    frame = parse_llc_frame(bits, plan)
    if frame.crc_ok and frame.plan_id == plan.plan_id:
        valid.append((plan, frame))
```

最终依据 CRC、expected_seq 和 plan_id 选择候选。检测真值或发送端原始 bit 不参与候选选择。

候选计划机制保留用于 ACK 丢失后的恢复，但智能模式正常路径先由固定 Header 取得 `plan_id`，再直接索引 `plan_cache`。只有 Header 合法、计划版本处于传播窗口但当前缓存状态不确定时，才尝试“最近确认计划+待提交计划”两个候选，防止无界穷举。

### 5.7 Header 解码与早期拒绝

同步、CFO 和 `H_hat` 完成后，接收端先处理两个 Header 符号：

1. 去 CP、64 点 FFT；
2. 使用 `H_hat` 做带保护项的单抽头均衡；
3. 用四个导频估计 Header 公共相位误差；
4. 计算 BPSK 软 LLR；
5. 用固定码率 1/2 软 Viterbi 得到 48 bit；
6. 验证 CRC8，解析 frame_type、seq、plan_id、payload_bits、harq_round、code_rate 与 flags；
7. 对字段执行范围检查，例如 `payload_bits≤capacity(plan)`、`harq_round≤3`。

CRC8 或字段范围失败时，接收端不再处理 Probe 和 Payload，也不更新任何长期状态。这种“早期拒绝”同时节省计算量并阻止错误 Header 把随机样本解释成计划或序号。

### 5.8 Probe 处理与智能感知入口

Header 成功后，接收端对两个 Probe 符号做 FFT 和均衡，但保留均衡前的 `Y_probe`，调用：

```python
jam_state = tracker.update_probe(
    y_probe=y_probe,
    h_hat=h_hat,
    x_probe=X_PROBE,
    frame_idx=frame_idx,
)
```

`JamState` 不参与当前帧 Header 解码，而用于当前 Payload 的局部噪声/干扰方差估计以及下一版本计划生成。即使当前 Payload CRC 失败，Probe 观测仍然有效；只有 Header 失败或 Probe 能量/长度检查不通过时才跳过更新。

### 5.9 按资源图软解调

接收端通过 `plan_id` 读取 `mcs_map`、`power_level`、`code_rate` 和容量，随后逐载波计算软 LLR：

- BPSK：LLR 与均衡符号实部及局部噪声方差成比例；
- QPSK：分别对 I、Q 两个 Gray bit 计算 LLR；
- 16QAM：对 I/Q 的符号位与幅度位计算 max-log LLR；
- OFF：不提取符号；
- 深衰落：对极端 LLR 做 clipping，避免单个错误强置信度支配 Viterbi。

噪声方差不使用一个全带常数，而取 `N0_hat[k]+I_hat[k]`。`N0_hat` 由空载波和 Probe 清洁位置联合估计，`I_hat` 来自残差；这使受干扰载波的 LLR 自动变软，即使资源计划来不及关闭该载波，也不会把错误符号当成高置信度。

### 5.10 逆交织、反穿孔、软 Viterbi 与 CRC

收到的 LLR 先按确定性排列 `π^{-1}` 逆交织；穿孔码在缺失位置补 0 LLR；软 Viterbi 用路径度量寻找最可能的信息序列。译码后依据 Header 的 `payload_bits` 截断填充，解析 LLC 并验证 CRC32。

若 CRC 成功：

- 首次出现的 `seq` 交付应用层；
- 重复 `seq` 只重发 ACK，不重复写文件；
- 清除 `(seq,plan_id)` 的 HARQ 缓存；
- 可用正确判决重构 Payload，补充 decision-directed 残差。

若 CRC 失败：

- 当前 LLR 加入 HARQ 缓存；
- 不把错误 payload 用于 decision-directed 感知；
- 根据轮次返回 NACK/反馈或等待下一轮；
- 连续失败触发更低码率、更高风险系数或 Safe 计划。

### 5.11 接收机完整伪代码

```python
def receive_data(samples):
    sync = detect_lts(prev_tail, samples)
    frame = compensate_cfo_and_slice(samples, sync)
    h_hat = estimate_channel(frame.lts)

    header = decode_robust_header(frame.header, h_hat)
    if not header.crc_ok:
        return drop("header_crc")

    jam_state = tracker.update_probe(frame.probe, h_hat, X_PROBE)
    plan = plan_cache.get(header.plan_id)
    if plan is None:
        return request_fallback(header.seq)

    llr = demap_payload_llr(frame.payload, h_hat, plan, jam_state)
    result = harq.add_round(header.seq, header.plan_id, llr)
    proposed = allocator.allocate(h_hat, jam_state, previous_plan)
    send_ack(result, proposed, jam_state)
    return result
```

---

## 6. 部分带宽干扰生成

### 6.1 频域模型

设受干扰数据子载波集合为 `J`。基线实验构造 64×20 的干扰频域网格；自适应模式按实验类型构造 64×24 网格，使干扰覆盖 Probe 与 Payload，同时可选择不污染 Header：

`J[k,m] = w[k,m], k∈J`

`J[k,m] = 0, k∉J`

其中 `w[k,m]` 为零均值复高斯随机变量。每列执行 IFFT 和 CP 拼接。前导默认不叠加干扰，避免同步失败掩盖资源规避效果；鲁棒性实验再单独打开 `jam_header=true`，验证 Header CRC 与 Safe Fallback。

### 6.2 时域合成

```python
jam_grid = np.zeros((64, 20), dtype=np.complex64)
jam_grid[jammed_fft_bins, :] = complex_gaussian((width, 20), seed)
jam_time = np.fft.ifft(jam_grid, axis=0)
jam_time_cp = add_cp_and_serialize(jam_time, cp_len=16)
jam_frame = np.concatenate([np.zeros(320, complex), jam_time_cp])
```

### 6.3 JSR 标定

目标 JSR 定义为受干扰子载波平均干扰功率与正常数据符号功率之比：

`JSR = 10log10(Pjam / Psignal)`

若未缩放干扰波形平均功率为 `Pj0`，有用信号数据区平均功率为 `Ps`，则：

`α = sqrt(Ps · 10^(JSR/10) / Pj0)`

最终发送：

`tx_mixture = normalize(signal_frame + α·jam_frame)`

运行时保存 `signal_only`、`jammer_only` 和 `mixture` 三个数组，重新计算缩放后的实际数字 JSR，并检查峰值是否触发削顶。

### 6.4 干扰动态

系统支持：

- `static`：干扰块位置固定；
- `hop/8`：每 8 个 DATA 帧移动一次；
- `hop/4`：每 4 帧移动一次；
- `hop/1`：每帧移动一次。

静态模式用于验证检测和映射正确性；跳变模式用于验证检测周期、ACK 时延和计划收敛速度。

### 6.5 支持的干扰波形

| 类型 | 频域特征 | 生成方法 | 主要验证点 |
|---|---|---|---|
| 部分带宽噪声 | 连续若干子载波 | 指定 FFT bin 填复高斯噪声 | TV 连续频带与载波关闭 |
| 单音 | 单个频率尖峰 | `exp(j2πf_0n/Fs)` | 孤立强干扰与保护带 |
| 多音 | 多个离散尖峰 | 多个复指数叠加 | 非连续频点与形态学处理 |
| 扫频 | 中心频率随时间移动 | 相位二次项或逐帧移动 bin | 时序预测和前向保护带 |
| 脉冲 | 时间上间歇、频域较宽 | 门控噪声/OFDM 干扰 | 历史窗口和迟滞 |

### 6.6 双 Pluto 合成干扰与第三 SDR 独立干扰

两台设备即可完成第一种硬件模式：Node A 在 Host 基带把 `x_data[n]` 与 `αj[n]` 相加，再统一缩放后送入同一个 Pluto TX：

`x_out[n] = A·(x_data[n] + αj[n]), A=min(A_RMS,A_peak)`

该模式保留真实 DAC、RF 信道、两机 CFO、接收 AGC 和 USB buffer，同时能精确保存干扰真值，用于检测 F1 与计划时延评估。

独立干扰模式使用 Node C 发射 `j[n]`。Node C 与 Node A 不共享 DAC 和信道，Node B 接收的是空口叠加；实验调度器记录三个节点的单调时钟、中心频率、带宽和增益。接收算法不读取干扰生成器真值，真值只在实验结束后用于离线评分。

---

## 7. 频谱感知算法：从能量门限到智能残差跟踪

### 7.1 SENSE 波形

频谱感知使用专门的 SENSE 帧：

- 保留 STS/LTS，保证真实同步和 CFO 补偿；
- 数据区发送 32 个零 OFDM 符号；
- 在目标频点叠加受控部分带宽干扰。

接收端通过 LTS 对齐后，截取 32 个零数据符号，去 CP、FFT，得到近似只包含噪声、干扰和射频残差的观测矩阵 `Z[l,k]`。

SENSE 帧总长度为：

`320 + 32×80 = 2880 samples = 2.88 ms`

### 7.2 逐子载波功率

对每个数据子载波计算 32 个侦听符号的平均功率：

`P[k] = (1/L) Σ_l |Z[l,k]|², L=32`

平均可以降低单个噪声样本的随机起伏，使连续受干扰频点形成稳定功率抬升。

### 7.3 中位数噪声底

噪声底估计为：

`P0 = median_k P[k]`

选择中位数而不是均值，是因为部分带宽干扰只占少数频点。强干扰会显著抬高均值，却难以改变 48 个频点的中间顺序统计量。

### 7.4 门限与掩码

`T = γP0, γ=3.5`

`jammed[k] = 1{P[k] > T}`

输出长度为 48 的 `jammed_mask`，然后得到：

`active_mask = NOT jammed_mask`

检测后还可以执行：

- `guard_expand=1`：向干扰频点两侧扩展一个数据载波，用于覆盖频谱泄漏；
- `γ_on=3.5, γ_off=3.0`：使用滞回门限减少计划抖动；
- `best-K fallback`：可用载波少于 16 时，保留功率最低的 16 个频点。

### 7.5 检测指标

在受控注入实验中，真实干扰频点已知，可计算：

`precision = TP / (TP + FP)`

`recall = TP / (TP + FN)`

`F1 = 2·precision·recall / (precision+recall)`

工程上 recall 反映漏掉多少干扰频点，precision 反映误伤多少正常频点。提高门限通常提高 precision、降低 recall；降低门限则相反，因此需要与 BER 和活动载波数量联合选择。

前述 32-symbol SENSE + 中位数门限保留为 Baseline detector，用来回归和快速检查频谱映射。Adaptive 正式模式使用以下 Probe 残差链。

### 7.6 为什么不能直接对接收功率做门限

接收频域符号满足：

`Y_t[m,k] = H_t[k]X_probe[m,k] + J_t[m,k] + W_t[m,k] + ε_t[m,k]`

若直接检测 `|Y|²`，强有用信号、信道增益峰值和 AGC 变化都会抬高功率，深衰落又可能掩盖干扰。由于 Probe 已知且 `H_hat` 已由 LTS 估计，系统先扣除可解释的有用分量：

`E_t[m,k] = Y_probe,t[m,k] − H_hat,t[k]X_probe[m,k]`

`E` 主要包含噪声、干扰、残余 CFO/CPE 和信道估计误差。两个 Probe 和最近 `L=4` 帧按能量平均：

`p_t[k] = mean_(τ=t-L+1:t,m) |E_τ[m,k]|²`

只有 CRC 通过的 Payload 才允许用判决重构补充残差；错误帧不参与，防止错误判决把正常载波标成干扰。

### 7.7 median/MAD 稳健噪声底

对 48 维 `p_t[k]` 计算：

`μ_t = median_k(p_t[k])`

`σ_t = 1.4826·median_k(|p_t[k]−μ_t|)`

`u_t[k] = max(p_t[k]−μ_t−κσ_t, 0)`

中位数假设同一时刻受强干扰的载波少于半数，因此少数高功率频点不会把噪声底整体抬高；MAD 比标准差更不易被异常值拉大。`κ` 默认 3.0，先在 Monitor 的无干扰/弱干扰 capture 上标定，使清洁载波假警率稳定，再固定到实验配置中。

### 7.8 一维 TV 连续频带提取

部分带宽干扰通常在频率轴上连续，而噪声误检多为孤立尖峰。对超额功率 `u_t` 求：

`x_t = arg min_(x≥0) 0.5||x−u_t||²_2 + λ_TV||Dx||_1`

第一项要求结果接近观测，第二项惩罚相邻载波频繁跳变，因此能够保留“分段常数”的干扰带及其边界。实现采用 Condat 一维 TV 或等价 ADMM；DC、空载波和频谱两端设置断点，避免把负频率末端与正频率起点错误连接。

`λ_TV` 太小会保留孤立噪声，太大会把窄带干扰抹掉。标定时联合观察 precision、recall、F1 和干扰段边界偏差，而不是只看一条 BER。

### 7.9 两状态概率跟踪

每个数据载波维护 `s_t[k]∈{clean,jammed}`。观测似然由 `x_t[k]` 相对噪声底的大小决定，状态转移由 `p_stay`、`p_enter`、`p_leave` 描述：

`q_t[k] ∝ P(z_t[k]|s_t[k]) Σ_s P(s_t[k]|s_(t-1)[k]=s) q_(t-1)^s[k]`

其中 `q_t[k]=P(s_t[k]=jammed|z_1:t)`。默认 `p_stay=0.9`，表示干扰在相邻帧通常具有连续性。系统同时保存当前概率、预测概率和不确定度；对扫频干扰，根据连续频带中心的速度估计下一帧中心，在移动方向外扩 1～2 个保护载波。

### 7.10 迟滞、形态学与导频保护

- `q>T_on=0.7` 连续 `N_on` 帧后进入 jammed；
- `q<T_off=0.3` 连续 `N_off` 帧后退出，且 `T_off<T_on`；
- 删除长度小于 `min_bandwidth` 的孤立频点；
- 填补长度不超过 `max_gap` 的小缺口；
- 对频带两侧外扩 `guard_bins`，覆盖泄漏和滤波过渡带；
- 导频位置不由资源计划关闭；若导频残差异常，则设置 `pilot_alarm`，降低相邻数据载波 MCS，必要时只依赖 LTS 相位参考。

迟滞解决“门限附近来回切换”，形态学解决“频带内部有小洞”，保护带解决“检测边界略窄”。三者作用不同，不能用同一个更高门限替代。

### 7.11 JamState 输出

```python
@dataclass
class JamState:
    frame_idx: int
    jam_probability: np.ndarray       # [48]
    predicted_probability: np.ndarray # [48]
    jam_mask: np.ndarray              # bool[48]
    interference_power: np.ndarray    # [48]
    uncertainty: np.ndarray           # [48]
    band_segments: list[tuple[int,int]]
    diagnostics: dict
```

`jam_mask` 用于解释和压缩反馈，`jam_probability` 与 `uncertainty` 用于资源分配，`band_segments` 用于显示连续频带，`diagnostics` 记录 median、MAD、TV、跟踪耗时与阈值。控制算法只读取接收观测，不读取干扰生成器真值。

---

## 8. 动态子载波计划

### 8.1 SubcarrierPlan

```python
@dataclass(frozen=True)
class SubcarrierPlan:
    plan_id: int
    mcs_map: np.ndarray           # [48], 0/1/2/3
    power_level: np.ndarray       # [48], 0..7
    active_mask: np.ndarray       # mcs_map > 0
    code_rate: str                # 1/2, 2/3, 3/4
    predicted_payload_bits: int
    created_frame: int
    valid_until_frame: int
    source: str
```

构造时校验：

- 三张逐载波数组的 shape 均为 `(48,)`；
- `mcs_map` 只能为 0/1/2/3，`power_level` 只能为 0～7；
- `active_mask == (mcs_map>0)`，OFF 载波功率必须为 0；
- `plan_id` 在 0～63；
- 正常计划活动载波不少于 12；
- `predicted_payload_bits` 必须与统一容量函数完全一致；
- `valid_until_frame ≥ created_frame`；
- 总频域功率归一化后与统一 `P_total` 一致。

### 8.2 plan_id

原 LLC 的 6 位 Reserved 字段用作 plan_id：

- `plan_id=0`：初始全载波计划；
- 每生成一个新计划，`plan_id=(plan_id+1) mod 64`；
- DATA 头部、ACK 提案和接收候选都使用该编号；
- CRC32 同时保护 plan_id。

### 8.3 best-K 机制

若检测结果关闭过多载波，系统不是重新启用全部频带，而是按风险修正代价从小到大排序，选择最可靠的 K 个载波：

`active = argsort(risk_cost)[:K], K=12`

这些载波统一使用 BPSK、码率 1/2 和保守功率。这样即使强干扰覆盖大部分频带，系统仍保留低速控制与数据传输能力。

### 8.4 风险修正有效 SINR

对每个数据载波计算：

`g_k = |H_hat[k]|² / (N0_hat[k] + I_hat[k] + ζ·σ_I[k])`

其中 `I_hat` 是 Probe 残差估计的干扰功率，`σ_I` 表示不确定度，`ζ` 是风险系数。`ζ=0` 只按均值决策；`ζ>0` 对测量不稳定、计划反馈有时延或干扰快速移动的载波更保守。实际代价还加入：

- 深衰落惩罚：`|H|` 过小不分配高阶 MCS；
- 预测风险：使用 `predicted_probability` 而不只看当前 mask；
- 导频邻近惩罚：`pilot_alarm` 时限制相邻载波；
- 切换成本：新旧计划差异越大，额外代价越高。

### 8.5 离散 Hughes-Hartogs 比特加载

算法从所有载波 OFF 开始，候选动作为 `OFF→BPSK→QPSK→16QAM`。对载波 `k` 从 `b` 升到 `b'` 所需的增量能量近似为：

`ΔE_k(b→b') = Γ_k·(2^(b')−2^b)/g_k`

`Γ_k` 是由目标 BLER、编码率和干扰概率形成的 SNR gap。每轮选择 `ΔE` 最小且满足约束的升级，直到达到总功率、目标 payload 或预测 BLER 限制。完成后把连续功率量化为 0～7，再归一化总能量。

选择这种离散贪心方法的原因是：它直接输出硬件可执行的有限 MCS/功率图，复杂度大约为载波数乘 MCS 级数，48 维下可实时运行；相比连续水填充，它不需要把理论连续 bit 数再二次取整；相比端到端强化学习，它可解释、可复现并有明确 Safe 策略。

### 8.6 计划防抖约束

| 约束 | 设置 | 作用 |
|---|---:|---|
| `min_active_carriers` | 12 | 保留基本控制和数据能力 |
| `max_plan_changes` | 每次最多改变 12 个载波 MCS | 防止一帧内资源图大幅跳变 |
| `min_plan_hold_frames` | 2 帧 | 非连续失败时至少保持两帧 |
| `max_16qam_fraction` | 配置项 | 控制 EVM 和 PAPR 风险 |
| `activation_guard` | 1～2 载波 | 保护移动干扰前沿 |
| `valid_for_frames` | ACK 携带 | 防止过时计划长期使用 |

若新计划的预测收益很小但变更代价很大，则保持旧计划。若连续 CRC 失败，则允许绕过最小保持时间，立即降低码率和 MCS。

### 8.7 决策输出解释

每次计划生成同时记录：

- 48 维 `effective_sinr`；
- `jam_probability/predicted_probability`；
- MCS 升降级原因；
- 总功率、量化误差和预计容量；
- 与上一计划的 Hamming 距离；
- 触发的硬约束和 fallback 原因；
- 分配算法耗时。

老师问“为什么这个载波被关闭”时，可以从 `|H|²`、干扰功率、风险裕量和增量能量完整追溯，而不是只回答“模型判断的”。

---

## 9. ACK 频谱反馈与两阶段切换

### 9.1 ACK payload

反向 ACK 始终使用完整 48 个数据载波、固定 BPSK 和码率 1/2，保持控制链稳定。基线 ACK 只承载 `acked_seq + 48-bit jammed_mask`；智能 ACK 扩展为版本化反馈：

| 字段 | 作用 |
|---|---|
| `acked_seq / acked_plan_id` | 确认当前 DATA 及其计划 |
| `decode_status / harq_round` | CRC 成功、需要重传或轮次结束 |
| `proposed_plan_id / valid_for_frames` | 定义下一计划版本和有效期 |
| `apply_after_seq` | 指定从哪个新序号开始应用 |
| `interference_bitmap` | 48 个数据载波的可解释干扰位图 |
| `mcs_map` | 每载波 2 bit：OFF/BPSK/QPSK/16QAM |
| `power_map` | 每载波 3 bit：0～7 级功率 |
| `confidence_map` | 每载波 2 bit 量化置信度 |
| `noise_floor_q` | 量化噪声底 |
| `feedback_crc16` | 保护反馈子结构 |
| `CRC32` | 保护整个 ACK LLC |

完整资源图可跨多个 ACK Payload OFDM 符号承载，ACK Header 先给出反馈长度和 `proposed_plan_id`。反馈子结构的 CRC16 负责快速判断计划内容，外层 CRC32 负责 ACK 事务完整性。

### 9.2 两阶段计划切换

1. Node B 用 current_plan 正确解出 DATA(seq=s)；
2. Node B 把检测结果编码为 proposed_plan，并在 ACK(s) 中发送；
3. Node A 收到 CRC/SEQ 正确的 ACK 后结束当前事务；
4. Node A 从下一新 DATA(seq=s+1) 开始使用 proposed_plan；
5. Node B 对下一 capture 同时尝试 proposed_plan 和 current_plan；
6. proposed_plan 对应帧通过 CRC、SEQ、plan_id 校验后正式提交；
7. current_plan 在最近 4～8 个版本缓存中保留，用于处理旧 DATA 重传；
8. `valid_until_frame` 到期后禁止用于新 DATA，但仍可用于已在途事务的 HARQ 解析。

![频谱计划反馈与 ARQ 状态机](04_频谱计划与ARQ状态机.png)

### 9.3 ACK 丢失恢复

若 ACK 丢失：

- Node A 的 `waiting_ack` 保持；
- 超时后重发同一 SEQ；
- 重传继续使用创建该事务时的 current_plan；
- Node B 识别重复 SEQ，不再次向应用层交付；
- Node B 重新发送相同 ACK 和计划提案；
- Node A 正确收到 ACK 后再推进应用数据指针。

这保证 ACK 丢失不会让两端一方提前切换、一方继续使用旧计划。

### 9.4 计划状态机

Node A 维护：

- `current_tx_plan`：新 DATA 当前使用的计划；
- `pending_plan_from_ack`：已收到但尚未用于新序号的计划；
- `inflight_seq/inflight_plan_id`：当前重传事务；
- `plan_cache`：最近确认的计划；
- `deadline/harq_round`：ACK 超时和轮次。

Node B 维护：

- `current_rx_plan_id`：最近成功解码的新计划；
- `proposed_plan`：即将通过 ACK 发送的计划；
- `plan_cache`：解析传播中的旧 DATA；
- `last_feedback_frame`：避免重复生成不同内容的同版本计划；
- `harq_buffers[(seq,plan_id)]`：软信息与轮次。

状态转移只由 CRC 合法的 Header、DATA 和 ACK 驱动。干扰检测结果可以提出计划，但不能直接修改发送端 `current_plan`。

### 9.5 未知版本与过期恢复

接收端遇到未知 `plan_id` 时，不用当前 mask 猜测 Payload 映射，因为只要一个载波的调制阶数不同，后续 bit 边界都会错位。处理顺序是：

1. 查找最近确认计划及 pending 计划；
2. 若 Header 指示 fallback，则使用固定 Safe 计划；
3. 仍无匹配时不交付 Payload，返回包含最近已知版本的恢复 ACK；
4. Node A 收到后丢弃未确认 pending，恢复到双方共同确认的计划；
5. 同一 `seq` 按原计划继续，下一新 `seq` 才重新协商。

---

## 10. CRC、ARQ 与文件传输

### 10.1 CRC32

DATA 的 CRC32 覆盖：

`SEQ || plan_id || payload`

ACK 的 CRC32 覆盖：

`ACK_seq || mask_valid || proposed_plan_id || apply_after_seq || jammed_mask || diagnostics`

任何 payload 错误、掩码错误或计划编号错误都会使 CRC 失败。

### 10.2 可变长度分片

发送端维护应用 bit 流。每创建一个新 DATA：

1. 读取 current_plan.payload_bits；
2. 从应用流中取对应长度；
3. 记录 `seq → payload_length`；
4. 最后一段长度未填满一帧时补零；
5. 重传时直接复用该 SEQ 已保存的 LLC frame，不重新读取应用缓冲。

接收端按 SEQ 顺序拼接 payload，最后依据 total_bits/total_bytes 去除末帧填充。

### 10.3 三重完整性验证

图片或文件传输完成后依次检查：

1. 发送 payload bit 与接收 payload bit 逐位比较；
2. 重建图像的像素数组逐元素比较；
3. 源文件与重建文件计算 SHA-256。

项目记录中，图片划分为 16 帧，经历 2 次重传后最终 SHA-256 一致，说明 ARQ、重复帧抑制和应用层拼接共同工作正确。

![源图、接收图与像素差分验证](09_图片可靠传输验证.jpeg)

### 10.4 软判决 Viterbi

硬判决只告诉译码器“更像 0 还是 1”，软 LLR 还告诉它置信度。对 BPSK，若局部噪声方差为 `σ²_k`，LLR 近似与 `2Re{z_k}/σ²_k` 成比例；受干扰载波因为 `σ²_k` 较大，贡献会自动减小。

Viterbi 在 64 个卷积码状态间递推路径度量。穿孔位置使用 0 LLR，不偏向任何 bit；尾比特/终止状态按编码器设置一致处理。单元测试覆盖：

- 全零、全一和随机 bit 的 encode/decode round-trip；
- 1/2、2/3、3/4 三种码率；
- LLR 正负号与 bit 约定；
- 穿孔和反穿孔位置；
- 交织前后 bit 序；
- 固定 golden vector。

### 10.5 Chase Combining HARQ

接收端对每个 `(seq,plan_id)` 保存：

`LLR_sum^(r) = LLR_sum^(r−1) + LLR^(r)`

每增加一轮都重新逆交织、软 Viterbi 和 CRC。由于发送端重发相同 codeword，独立噪声会在相加中部分抵消，正确 bit 的置信度逐轮增强。成功后清除缓存；达到最大 4 轮仍失败时，清除该事务并进入安全计划恢复。

Chase Combining 与“重新编码后发送不同冗余”的 Incremental Redundancy 不同。本系统选 Chase，是因为实现简单、无需设计多个冗余版本，且与 stop-and-wait 状态机和固定 codeword 约束直接兼容。

### 10.6 ACK 丢失和重复 DATA

ACK 丢失后，Node A 在 deadline 到期时重发同一 DATA。Node B 通过 `seq` 判断重复：

- 若上次已 CRC 成功：不重复交付应用，只再次返回 ACK；
- 若上次 CRC 失败：把新 LLR 与历史缓存合并；
- 若计划版本相同：允许合并；
- 若 `(seq,plan_id)` 不同：拒绝混合，分别维护或请求恢复。

因此“重复接收”不是浪费：成功事务用它恢复控制反馈，失败事务用它提高软译码置信度。

### 10.7 动态文件分片

自适应模式每帧净容量由 `mcs_map` 和 `code_rate` 决定，应用层不能预先按固定 912 bit 切完整文件。实现方式是：

1. 首帧写入文件名、总字节数、整体 SHA-256 和 transfer_id；
2. 每次新 DATA 创建前读取 `predicted_payload_bits`；
3. 在该容量内装入 fragment offset、有效字节数和数据；
4. Header 的 `payload_bits` 标明有效 bit，末帧剩余容量使用填充 bit；
5. ACK 成功后才推进文件 offset；
6. 接收端依据 offset 与 seq 去重、拼接；
7. 完成后比较长度和 SHA-256，图片再做像素差分。

---

## 11. 软件模块组织

| 模块 | 主要职责 |
|---|---|
| `ofdm/modulation.py` | BPSK/QPSK/16QAM Gray 映射、单位能量归一化和软 LLR |
| `ofdm/fec.py` | 卷积码、穿孔/反穿孔、确定性交织和软 Viterbi |
| `ofdm/phy_header.py` | 48-bit Header、CRC8、固定强健编解码 |
| `ofdm/ofdm_tx.py` | 动态容量、MCS/功率映射、Header/Probe/Payload、IFFT/CP/STS/LTS |
| `ofdm/ofdm_rx.py` | buffer 拼接、同步、CFO、信道估计、Header、Probe、软 Payload |
| `ofdm/anti_jam.py` | Probe 残差、median/MAD、概率跟踪、迟滞与形态学 |
| `ofdm/tv_denoise.py` | 一维 TV 连续频带提取 |
| `ofdm/bit_loading.py` | 风险修正有效 SINR 和离散 MCS/功率分配 |
| `ofdm/subcarrier_plan.py` | 资源计划、统一容量计算、序列化和缓存 |
| `ofdm/partial_band_jammer.py` | 频域/时域部分带宽干扰与 JSR 标定 |
| `llc/frame_codec.py` | SEQ、plan_id、payload、CRC32 |
| `llc/spectrum_feedback.py` | ACK 计划字段、量化、CRC16/CRC32 |
| `llc/harq_manager.py` | `(seq,plan_id)` LLR 缓存和 Chase 合并 |
| `llc/llc_nodeA.py` | DATA 事务、ACK 解析、超时和 current/pending plan |
| `llc/llc_nodeB.py` | DATA 解码、重复抑制、Tracker/Allocator 和 ACK |
| `hardware/pluto_interface.py` | URI、LO、采样率、增益、buffer 和 tx/rx |
| `hardware/jammer_driver.py` | 合成或第三 SDR 干扰控制 |
| `monitor/metrics_bus.py` | 有界消息队列与结构化指标 |
| `monitor/server.py` / `dashboard.py` | WebSocket/Plotly 或 Streamlit 实时页面 |
| `applications/file_transfer.py` | 动态分片、offset、SHA-256 和重建 |
| `experiments/software_sweep.py` | SNR/JSR/门限/干扰宽度批量扫描 |
| `experiments/iq_replay.py` | 真实 IQ 重放与算法对比 |
| `experiments/pluto_run.py` | 双 Pluto 正式运行与结果归档 |

### 11.1 配置集中管理

```yaml
mode: adaptive

ofdm:
  fft_len: 64
  cp_len: 16
  header_symbols: 2
  probe_symbols: 2
  payload_symbols: 20

anti_jam:
  enabled: true
  history_frames: 4
  kappa_mad: 3.0
  tv_lambda: calibrated
  p_stay: 0.9
  threshold_on: 0.7
  threshold_off: 0.3
  guard_bins: 1

allocator:
  min_active_carriers: 12
  max_plan_changes: 12
  min_plan_hold_frames: 2
  activation_guard: 2
  mcs: [off, bpsk, qpsk, qam16]

fec:
  constraint_length: 7
  generators_octal: [133, 171]
  rates: ["1/2", "2/3", "3/4"]

harq:
  type: chase
  max_rounds: 4

jammer:
  mode: time_domain_ofdm
  data_region_only: false
  jam_header: false
  width: 12
  jsr_db: 10
  dynamics: static
  hop_period_frames: 8
  seed: 20260723

feedback:
  include_plan: true
  plan_id_bits: 6
  plan_cache_size: 8
  valid_for_frames: 8

pluto:
  sample_rate: 1000000
  rf_bandwidth: 1000000
  tx_gain_db: -20
  rx_gain_mode: fast_attack
  node_a_uri: ip:192.168.2.1
  node_b_uri: ip:192.168.3.2
  forward_hz: 915000000
  reverse_hz: 925000000
```

配置由 dataclass 或 pydantic 校验，启动时解析成 `config_resolved.yaml`。每次 run 还记录随机种子、Git commit、Python/NumPy/pyadi-iio 版本、Pluto URI、增益、输入文件 SHA-256 和输出 manifest，保证曲线可以追溯到准确参数。

### 11.2 核心接口

```python
class AntiJamTracker:
    def update_probe(self, y_probe, h_hat, x_probe, frame_idx) -> JamState: ...

class ResourceAllocator:
    def allocate(self, h_hat, jam_state, previous_plan) -> SubcarrierPlan: ...

class OfdmTx:
    def build_frame(self, llc_bits, header, plan, probe=True) -> np.ndarray: ...

class OfdmRx:
    def process(self, samples, plan_cache) -> RxFrameResult | None: ...

class HarqManager:
    def add_round(self, seq, plan_id, llr, meta) -> DecodeResult: ...

class MetricsBus:
    def publish(self, topic: str, payload: dict) -> None: ...
```

关键原则是：软件仿真、IQ Replay 和 Pluto 硬件只替换“采样来源/去向”，不复制三套 OFDM、Tracker 或 Allocator。这样软件修正能直接进入硬件路径，现场 capture 也能离线复现。

### 11.3 并发与实时路径

系统使用五类执行单元：

1. `RxWorker`：只负责 `sdr.rx()`、时间戳和放入采样队列；
2. `PhyWorker`：同步、Header、Probe、Payload 和 ACK 触发；
3. `LlcWorker`：事务、HARQ、文件 offset 和超时；
4. `MetricsWorker`：把轻量指标写 JSONL/CSV；
5. `DashboardWorker`：低频读取指标并刷新页面。

采样、ACK 和已解调 packet 队列不可丢；监控队列满时丢弃旧的可视化快照。核心路径禁止直接保存大 IQ 或绘图，IQ recorder 接收 buffer 引用并异步写盘。

### 11.4 一键运行入口

```text
# 环境与设备
python scripts/check_environment.py
python scripts/check_pluto_devices.py

# 软件回归与参数扫描
python -m pytest -q
python experiments/software_sweep.py --config configs/anti_jam.yaml

# IQ 回放
python experiments/iq_replay.py --run <capture_dir>

# 双 Pluto
python run_nodeB.py --config configs/hardware.yaml
python run_nodeA.py --config configs/hardware.yaml --file demo.png

# 监控
python monitor/server.py --results results/<run_id>
```

### 11.5 实时监控页面

页面包括频谱与干扰概率、信道与资源计划、通信性能、链路状态、业务进度和运行控制六块。显示的曲线来自结构化指标：

- 48 个数据载波的功率、门限、`jam_probability` 和连续干扰段；
- `|H[k]|`、MCS、功率等级、plan_id 与有效期；
- BER/BLER、goodput、EVM、CRC、重传和 HARQ 轮次；
- 同步峰、CFO、Header CRC、未知计划、ACK 时延和 fallback 告警；
- 文件已交付 bit、进度、SHA-256 和重复帧数；
- 模式切换、配置加载、IQ 录制/回放和结果导出。

![实时监控界面](13_实时监控界面.png)

---

## 12. 双 Pluto 完整运行流程

### 12.1 设备初始化

1. 主机同时连接两台 Pluto，并为第二台配置独立 IP；
2. 使用 `iio_info -s` 或 pyadi-iio 枚举设备；
3. 为两台设备设置 1 MHz sample rate 和 RF bandwidth；
4. Node A 设置 TX LO=915 MHz、RX LO=925 MHz；
5. Node B 设置 RX LO=915 MHz、TX LO=925 MHz；
6. 设置 TX gain=-20 dB、RX fast_attack、rx_buffer=100000；
7. 预读一次 RX 清除历史 buffer；
8. 发送短前导并确认 Node B 能观察到 LTS 相关峰。

### 12.2 无干扰双向基线

1. Node A 构造 960-bit 全载波 PHY 帧；
2. Pluto A 在 915 MHz 发射；
3. Node B 在 100000-sample capture 中定位并解码；
4. Node B 生成 ACK；
5. Pluto B 在 925 MHz 发射；
6. Node A 解码 ACK；
7. 保存 TX/RX bit、相关峰、CFO、信道响应、CRC 和处理时间。

基线结果为 A→B、B→A 均 960/960 bit 正确。

### 12.3 频谱感知

1. 先在 Baseline detector 中发送带前导的 SENSE 波形，用 32 个侦听符号验证 FFT bin、门限位序和注入真值；
2. 切换 Monitor，Node A 发送包含 Header、两个 Probe 和固定 Payload 的自适应帧；
3. Pluto B 采集 IQ，用 LTS 对齐并估计 CFO、`H_hat`；
4. Header 通过后，从两个 Probe 计算 `Y-HX` 残差；
5. 对最近 4 帧执行 median/MAD、TV、概率跟踪、迟滞和形态学；
6. 输出 `jam_probability`、`jam_mask`、`interference_power`、`uncertainty` 和连续频带；
7. Monitor 只画图并记录指标，不改变 Node A 资源；
8. 参数稳定后冻结配置，进入 Adaptive。

### 12.4 自适应 DATA

1. Node A 使用 `current_plan` 计算容量并构造可变长度 LLC；
2. 卷积编码、穿孔、确定性交织后，按 `mcs_map/power_map` 生成 Payload；
3. 生成固定 Header 与全带 Probe，拼接 STS/LTS 并进行 DAC 安全缩放；
4. 正常 OFDM 与受控干扰分量相加，或由 Node C 独立发射干扰；
5. Node B 依次完成同步、Header、Probe 和 Payload 软解调；
6. HARQ 合并后 Viterbi/CRC 正确则只交付一次；
7. Allocator 根据 `H_hat+JamState` 生成新版本计划；
8. Node B 用固定强健 ACK 返回解码状态和完整计划；
9. Node A 收到 ACK 后把计划设为 pending，下一新 DATA 才更新；
10. 干扰移动时重复上述闭环，计划按有效期和预测保护带在线迁移。

### 12.5 文件闭环

1. 读取图片并转换为 bit 流；
2. 按每帧 `payload_bits` 动态切片；
3. 逐帧执行 DATA/ACK；
4. CRC 失败或 ACK 超时自动重传；
5. 接收端按 SEQ 去重并拼接；
6. 最后一帧按 total_bits 截断；
7. 重建图片并计算 SHA-256。

### 12.6 IQ 录制与离线回放

硬件运行同时保存原始 `complex64` IQ、capture 时间戳、中心频率、采样率、增益、运行配置和对应帧索引。Replay 模式只把：

`samples = sdr.rx()`

替换为：

`samples = iq_reader.next_block()`

后续同步、Header、Probe、Tracker、Allocator、HARQ 和指标代码完全相同。这样一个现场同步失败或计划抖动问题可以重复运行，分别改变 `κ`、`λ_TV`、迟滞和风险系数，而无需再次占用硬件。

### 12.7 长时间运行

系统按不少于 1000 个 DATA 帧或 10 分钟的任务组织长测，逐帧记录同步、Header CRC、未知计划、HARQ、队列、内存和线程状态；每 100 帧输出摘要。出现异常时保存最近若干 IQ block、计划缓存、Tracker 状态和在途事务，便于从“现象”回溯到具体帧。

---

## 13. 实验设计

### 13.1 对比策略

| 策略 | 具体做法 | 对比意义 |
|---|---|---|
| no_mitigation | 全 48 个数据载波继续发送 | 干扰条件下的基础性能 |
| oracle_exclusion | 使用已知注入掩码关闭频点 | 排除检测误差后的性能上界 |
| hard_notch | 使用接收端 mask，受干扰载波全部关闭 | 只检测、不做 MCS/功率优化 |
| adaptive_risk | Probe+概率跟踪+离散 MCS/功率+HARQ | 项目完整方案 |
| fixed_exclusion | 固定关闭一个频段 | 无频谱感知的静态方案 |
| best_k_fallback | 仅保留功率最低的 K 个载波 | 强干扰下保持控制与低速传输 |

`oracle_exclusion` 只用于离线画性能上界，不进入真实控制链。所有在线方案必须只使用 Node B 的接收观测。

### 13.2 参数扫描

- SNR：0、5、10、15、20、25 dB；
- JSR：-10、-5、0、5、10、15 dB；
- 干扰宽度：4、8、12、16 个数据载波；
- 侦听符号：8、16、32、64；
- 门限因子：2.0、2.5、3.0、3.5、4.0、5.0；
- MAD 系数 `κ`：2.0、2.5、3.0、3.5、4.0；
- TV 强度：从弱平滑到强平滑的配置网格；
- 风险系数 `ζ`：0、0.5、1、2；
- MCS：BPSK/QPSK/16QAM 混合计划；
- 编码率：1/2、2/3、3/4；
- 干扰动态：static、hop/8、hop/4、hop/1；
- ACK 主动丢弃率与未知 plan 注入；
- 每个配置使用多个固定 seed；
- BER 使用总错误 bit/总 bit 聚合，不直接平均每帧 BER。

### 13.3 评价指标

通信指标：

- Raw BER；
- CRC success rate；
- PER；
- retransmission count；
- PHY goodput；
- application goodput；
- active carrier ratio；
- plan convergence frames/time。
- BLER、HARQ 平均轮次和 P95 重传时延；
- 计入 Header、Probe、ACK、FEC 和重传后的应用 goodput。

检测指标：

- precision、recall、F1；
- false positive carriers；
- false negative carriers；
- mask Hamming distance；
- detection latency；
- 连续频带边界误差；
- 下一帧预测误差；
- pilot_alarm。

系统指标：

- LTS 同步成功率；
- CFO 估计；
- per-carrier EVM/判决距离；
- RX processing time；
- P50/P95 总处理时间及分阶段耗时；
- queue backlog；
- 文件 bit/pixel/SHA-256 一致性。

### 13.4 公平比较原则

比较 no mitigation、hard notch 和 adaptive 时保持相同随机 bit、信道、干扰 seed、总发射能量和空口时间；goodput 必须扣除前导、Header、Probe、FEC、ACK、帧间等待和重传。若只比较正确 bit 数而忽略自适应开销，会高估复杂方案；若只比较 Raw BER 而不看最终 BLER 和文件交付，又会低估 FEC/HARQ。

---

## 14. 定量结果与解释

![项目定量结果](05_项目定量结果.png)

### 14.1 双向 Pluto PHY

在 1 Msps、BPSK、64 点 FFT、16 点 CP、48 个数据子载波的双向链路中：

- A→B：960/960 bit 正确，有限样本 BER=0；
- B→A：960/960 bit 正确，有限样本 BER=0；
- 前向使用 915 MHz；
- 反向使用 925 MHz。

该结果证明 STS/LTS、CFO、信道估计、导频校正和 BPSK 判决能够在真实 Pluto 射频链路上形成双向闭环。

![双向 Pluto 链路的 LTS 实测相关结果](07_双向LTS实测相关.jpeg)

### 14.2 DATA/ACK 与图片传输

- 完成 4 次 DATA/ACK 事务；
- 图片共分为 16 个 DATA 帧；
- 传输中发生 2 次重传；
- 重复 DATA 没有被二次交付；
- 最终 bit、像素和 SHA-256 一致。

该结果证明可靠性不是依靠挑选一次成功 capture，而是由 CRC32、SEQ、ACK、超时重传和重复帧抑制共同保证。

![双向 Pluto 链路的 DATA/ACK 实测日志](08_双向DATA_ACK实测日志.png)

### 14.3 接收处理时间

100000 samples 对应 100 ms 采样窗口，两条接收处理路径平均为：

- 12.715 ms；
- 19.924 ms。

最坏平均处理占比：

`19.924 / 100 = 19.924%`

因此接收处理可以在下一个同长度 buffer 到达前完成，并为频谱检测、ACK 构造和日志留出计算余量。

### 14.4 抗干扰软件标定

在 SNR=18 dB、JSR=10 dB 的部分带宽干扰标定场景中：

- 无规避 BER：0.113265；
- 检测后规避 BER：0.012024；
- BER 相对下降约 89.4%；
- 活动数据子载波：48 → 37；
- goodput：20.763 → 17.832 Mbit/s。

该组 goodput 来自独立的软件标定配置，不是 1 Msps Pluto 链路的射频净速率；它只用于同一仿真场景内横向比较。结果说明动态规避的价值不只是“BER 下降”，而是把干扰频点造成的大量错误转换为可计算的容量损失。面试时应同时报告 BER 和 goodput，并明确测试配置。

### 14.5 如何陈述智能扩展的结果

智能 Header/Probe、TV、概率跟踪、MCS/功率和 Chase HARQ 的价值通过以下可复现实验链展示：

1. Baseline detector 与 Probe detector 使用同一干扰真值，比较 F1、边界误差和计划抖动；
2. hard notch 与 adaptive risk 使用同一信道/干扰 seed，比较 BLER、应用 goodput、活动载波和总发射能量；
3. 禁用/启用 Chase，比较相同重传轮次下的 CRC 成功率；
4. 主动丢弃 ACK，检查旧计划重传、重复抑制和最终重新同步；
5. 移动干扰下记录 sensing、feedback、activation 三个帧号，测闭环跟随时延；
6. 文件传输结束后以 SHA-256 作为业务层最终判据。

报告不把预设的 F1、BLER 或 1000 帧阈值写成实测值；每次运行由 `results/<run_id>` 中的 CSV/JSON 自动回填。现阶段可直接引用的数字仍是 14.1～14.4 的已核实结果。

---

## 15. 工程问题与解决方法

### 15.1 混合波形削顶

**现象：** 加入强干扰后，时域峰值超过 DAC 数值范围，频谱出现全带宽扩散。

**处理：**

- 分别记录 signal、jammer 和 mixture 的均方功率与峰值；
- 按目标 JSR 计算 alpha；
- 信号相加后统一归一化；
- 保留峰值余量；
- 归一化后重新计算实际数字 JSR。

### 15.2 TX/RX 掩码位序不一致

**现象：** active_count 正确，但 CRC 持续失败。

**处理：**

- 48 位 mask 始终对应 `data_subcarriers[i]`；
- 不按 FFT bin 数值重新排序；
- ACK encode/decode 使用同一位序函数；
- 对每一个单点 mask 进行 TX/RX 往返测试。

### 15.3 ACK 丢失导致计划失步

**现象：** Node A 已切换新计划，Node B 仍使用旧计划，后续 DATA 全部失败。

**处理：**

- 同一 SEQ 的重传固定使用事务创建时的计划；
- Node B 不在发送 ACK 时立即删除旧计划；
- Node B 同时尝试 proposed/current 两个候选；
- 仅在新 SEQ、CRC 和 plan_id 全部正确后提交。

### 15.4 Pluto buffer 边界截断帧

**现象：** LTS 出现在 buffer 末尾，后续 DATA 不完整。

**处理：**

- 保留 capture 尾部到下一 buffer；
- 拼接后重新做候选检测；
- 只有完整 1920-sample 帧才进入解码；
- 消费一个帧后继续搜索同一 buffer 的下一个候选。

### 15.5 残余公共相位旋转

**现象：** LTS 信道估计正确，但后续 BPSK 星座逐符号旋转。

**处理：**

- 每个 DATA 符号使用 4 个导频估计 CPE；
- 对整个符号统一反旋转；
- 保存 `pilot_cpe[m]` 检查相位随时间的变化。

### 15.6 弱干扰检测不稳定

**现象：** 门限附近的频点在相邻 SENSE 帧中反复进入和退出掩码。

**处理：**

- 增加侦听符号数量；
- 使用 `γ_on/γ_off` 滞回门限；
- 对连续频点执行 guard_expand；
- 用相邻 mask 汉明距离评价稳定性；
- 结合 BER 和 active_count 选择门限。

### 15.7 处理队列积压

**现象：** 高日志量或多候选解码使处理速度下降。

**处理：**

- 候选计划数量限制为 2；
- 核心算法不直接绘图；
- 原始数组批量写盘；
- 日志使用结构化字段；
- 对检测、同步、候选解码分别计时；
- 保持处理时间小于 100 ms capture 周期。

### 15.8 Header 能解出但 Payload 全错

**现象：** Header CRC 正确，`plan_id` 也存在，但 Payload CRC 持续失败。

**定位顺序：**

1. 比较 TX/RX 的 `mcs_map`、`power_map` 与数据载波索引；
2. 检查动态容量和 `payload_bits`；
3. 检查调制 bit 顺序和 Gray 映射；
4. 检查交织 seed 是否同时使用 seq 与 plan_id；
5. 检查功率缩放是否在软 LLR 中被正确抵消。

**处理：** 为 Header/plan/调制/FEC 建立逐层 golden vector；在无信道软件回环中要求 coded bits、星座、LLR、decoded bits 逐级一致，再接 AWGN 和 Pluto。这样避免把协议位序问题误判成射频问题。

### 15.9 Probe 残差把信道变化误判为干扰

**现象：** 无注入干扰时某些载波仍持续出现较高残差。

**原因：** LTS 与 Probe 之间存在残余公共相位、信道缓慢变化或 AGC 幅度变化，`H_hat X_probe` 与实际有用信号不完全一致。

**处理：**

- Probe 先用导频估计公共相位与幅度修正；
- 两个 Probe 分别计算残差并检查一致性；
- 用 median/MAD 而不是固定绝对功率；
- 把长期稳定的模型误差吸收到每载波基线；
- 只有连续频带和时序概率同时满足条件才进入 jammed。

### 15.10 TV 平滑过强导致窄带干扰消失

**现象：** 宽带干扰边界很平滑，但单音或 1～2 载波干扰被 TV 压低。

**处理：** 连续噪声带使用 TV 分支，单音尖峰保留原始 z-score 分支；二者在概率层融合。`λ_TV` 由宽度 1、2、4、8、12 的注入场景联合标定，而不是只针对一种宽度。

### 15.11 LLR 符号或尺度错误

**现象：** 硬判决 BER 尚可，但软 Viterbi 反而恶化；或增加 HARQ 轮次后性能下降。

**原因：** LLR 正负号定义与编码器 bit 约定相反，或者受干扰载波 LLR 过大。

**处理：** 用单个 BPSK/QPSK/16QAM 符号构造解析测试，明确 `LLR>0` 对应 bit 0 还是 bit 1；对每载波使用局部 `N0+I`，并设置 `llr_clip`。HARQ 合并前检查各轮 LLR 长度、交织器和 plan_id 完全一致。

### 15.12 Chase 合并长度不一致

**现象：** 同一 seq 重传后，LLR 数组长度不同，无法相加。

**原因：** 重传时误用了 ACK 中的新计划，或重新计算动态 payload。

**处理：** `TxTransaction` 在首次发送时冻结 codeword、计划和有效长度；重传函数只读取冻结对象。Node B 以 `(seq,plan_id)` 为缓存键，Header 中的 `payload_bits/code_rate` 也必须与首轮一致，否则拒绝合并并请求恢复。

### 15.13 plan_id 回绕与旧版本冲突

**现象：** 6-bit plan_id 回绕后，缓存中可能存在同编号旧计划。

**处理：** 缓存键同时包含 `plan_id` 与创建帧/epoch，ACK 携带有效期；只保留最近 4～8 个版本，判断版本距离采用模 64 有符号差。已在途事务持有计划对象引用，不依赖全局编号再次查找。

### 15.14 AGC 改变 JSR 的解释

**现象：** 数字域设置同一 JSR，Pluto RX 的绝对幅度因 fast_attack 改变，无法直接从 capture RMS 还原发射端比例。

**处理：** 合成干扰实验保存缩放前后的 signal/jammer/mixture，并报告数字域实际 JSR；射频接收侧检测使用相对残差和稳健噪声底，不依赖绝对幅度。需要严格功率实验时改用 manual gain，并在每组实验前固定增益和校准。

---

## 16. 个人工作

### 16.1 算法与软件

- 梳理并实现 64 点 OFDM 发送、前导、同步、CFO、信道估计、均衡、导频校正和 BPSK 判决链。
- 设计部分带宽干扰的频域网格、时域 OFDM 型干扰和 JSR 功率标定。
- 保留 32 符号能量门限作为 baseline，实现基于全带 Probe 的 `Y-HX` 残差感知。
- 实现 median/MAD 稳健噪声底、一维 TV 连续频带提取、两状态概率跟踪、迟滞、形态学和移动方向保护带。
- 设计 `JamState` 与 `SubcarrierPlan`，实现风险修正有效 SINR、离散 Hughes-Hartogs MCS/功率加载和统一动态容量。
- 实现 BPSK/QPSK/16QAM Gray 映射、单位能量归一化、局部噪声软 LLR、K=7 卷积码、穿孔和软 Viterbi。
- 将 `mcs_map/power_map/code_rate` 同时接入 TX 频域映射和 RX 数据提取，建立 golden vector 与软件回环。

### 16.2 协议与系统

- 将 LLC 的 6 位 Reserved 字段改为 plan_id，并设计独立固定强健 PHY Header；
- 扩展 ACK，使其携带 48 位干扰位图、MCS 图、功率图、置信度、有效期和反馈校验；
- 设计 current/pending/cache 版本状态机，规定新计划只对下一新序号生效；
- 设计 `(seq,plan_id)` Chase HARQ，冻结 codeword 和交织器，处理 ACK 丢失、重复 DATA、未知计划和 SEQ/plan_id 回绕；
- 改造文件/图片分片，使 payload 随 MCS 和编码率动态变化，并以 bit、像素和 SHA-256 验证；
- 设计 Baseline、Monitor、Adaptive、Safe Fallback 和 IQ Replay 五种模式。

### 16.3 Pluto 硬件

- 配置两台 Pluto 的 URI、采样率、RF bandwidth、本振频率、增益和 buffer；
- 建立 915 MHz DATA 和 925 MHz ACK 双向链路；
- 完成主机 IQ 与 IIO buffer 的发送、采集和跨 buffer 拼接；
- 记录真实 IQ、LTS 相关、CFO、信道响应、TX/RX bit 和处理时间；
- 完成双向 PHY、DATA/ACK 和图片传输闭环；
- 梳理 Host—libiio—PS—AXI DMA—PL—AD9363 的收发数据链，完成 buffer、增益和速率预算；
- 设计双 Pluto 合成干扰与第三 SDR 独立干扰的统一接口，以及异步监控和 IQ 录制路径。

### 16.4 最能体现个人贡献的三个点

1. **把算法接入真实闭环：** 不是离线得到一张 mask，而是设计 ACK 协议、plan_id 和状态机，让接收端观测真实改变发送端下一帧资源。
2. **把自适应与可靠传输统一：** 识别“计划变化会破坏 HARQ 软信息对齐”，因此提出同一 seq 冻结 codeword/交织/plan、下一新 seq 才切换。
3. **把实验做成可复现系统：** 同一核心代码支持软件、IQ 回放和 Pluto，所有配置、seed、逐帧指标、IQ 索引和 SHA-256 自动归档。

---

## 17. 老师可能追问的问题

### Q1：为什么选择 OFDM？

OFDM 把宽带频率选择性信道分解为多个窄带子信道。只要 CP 覆盖主要多径，每个子载波只需一个复数均衡系数。更重要的是，部分带宽干扰在频域具有明确位置，可以按子载波检测和规避。

### Q2：为什么是 64 点 FFT？

64 点规模计算量小，1 MHz 采样率下子载波间隔为 15.625 kHz；48 数据+4 导频的资源结构与原课程系统一致，便于在 Pluto 上稳定运行并实现动态掩码。

### Q3：CP=16 的意义是什么？

16 samples 对应 16 μs。接收端在 CP 后截取 64 点 FFT 窗口，只要主要多径时延扩展落在 CP 内，符号间干扰受到抑制，频域信道可以近似单抽头。

### Q4：为什么使用 BPSK？

BPSK 判决边界简单，主要验证同步、信道估计、动态载波和反馈协议。它对幅相误差更稳健，也使 `20×Nactive` 的容量关系直观。

### Q5：STS 和 LTS 分别做什么？

STS 用于包检测、粗同步和增益稳定；LTS 的两个已知长序列用于精同步、相位差 CFO 估计和频域信道估计。

### Q6：CFO 是怎么估计的？

利用两个相同 LTS 相隔 64 samples 的相位差。对 `r2[n]r1*[n]` 求和取相角，再除以 `2π·64·Ts` 得到频偏。

### Q7：为什么 LTS 后还需要导频？

LTS 只在帧开始估计一次信道。后续符号仍会受残余频偏和相位噪声影响，表现为每个 OFDM 符号整体旋转。4 个导频用于逐符号估计公共相位误差。

### Q8：为什么用中位数估计噪声底？

部分带宽干扰只占少数频点，强干扰会抬高均值，但对中位数影响较小。中位数不需要先知道哪些频点被污染，适合作为稳健噪声底。

### Q9：门限因子 3.5 怎么解释？

它是功率相对中位数噪声底的倍数。门限低会多关闭正常载波，门限高会漏检干扰载波，因此通过 precision/recall、BER 和 active_count 联合扫描确定。

### Q10：为什么不直接关闭整个频带？

干扰只覆盖部分载波，剩余频点仍可通信。动态规避用容量损失换取误码下降，比全带停传更充分利用频谱。

### Q11：为什么不改变 DATA 符号数量？

固定 20 个 DATA 符号可以保持 1920-sample 帧长、同步窗口和 Pluto buffer 处理不变。活动载波减少时只修改 payload，系统更容易保持两端一致。

### Q12：为什么 ACK 始终使用全载波？

ACK 是控制链，承载计划切换和重传确认。保持全载波使其不依赖前向动态计划，避免控制链和数据链同时变化造成协议失步。

### Q13：48 位 mask 如何与 FFT bin 对应？

第 i 位对应 `data_subcarriers[i]`，不是对应 FFT bin i。TX、RX 和 ACK 编解码共同调用同一个位序转换函数。

### Q14：plan_id 为什么需要 6 bit？

原 LLC 已有 6 位 Reserved，可容纳 0～63 的计划编号。模 64 回绕足以区分短时间缓存中的 current/proposed 计划，并且不增加 PHY 帧头长度。

### Q15：ACK 丢了怎么办？

发送端超时后重发同一 SEQ、同一计划。接收端保留旧计划并识别重复 DATA，重新发送相同 ACK，不重复交付 payload。下一新 SEQ 才切换计划。

### Q16：为什么候选计划最多两个？

正常切换只涉及 current 和 proposed。两个候选既能覆盖 ACK 丢失和旧 DATA 重传，又避免接收复杂度随历史计划无限增长。

### Q17：JSR 如何设置？

先测有用信号和未缩放干扰的数据区均方功率，根据目标 `10^(JSR/10)` 计算 alpha。相加归一化后，再用保存的数组重新计算实际数字 JSR。

### Q18：为什么干扰相加后要重新归一化？

信号和干扰相加会提高峰值。若直接送 DAC，会削顶并产生全带宽频谱扩展，使“部分带宽干扰”变成非线性失真。统一归一化可以保留波形结构。

### Q19：100000-sample buffer 对应什么？

在 1 Msps 下对应 100 ms。原接收处理平均不超过 19.924 ms，因此一个 buffer 的处理可以在下一个同长度 buffer 到达前完成。

### Q20：系统的吞吐为什么不是 1 Mbit/s？

采样率不是 bit rate。每 80 samples 的 OFDM 符号最多承载 48 个 BPSK bit，还要加 320-sample 前导、ACK、SENSE、CRC、重传和软件时延。全载波单 DATA 帧净 payload 理想速率为 912/1.92 ms=475 kbit/s。

### Q21：BER 降低为什么 goodput 也会降低？

关闭受干扰载波后，错误显著减少，但每帧承载 bit 也减少。抗干扰优化必须同时观察 BER、CRC 成功率、活动载波数量和 goodput。

### Q22：如何证明文件真正传对？

CRC 只保证单帧；项目还比较最终 payload bit、图像像素和文件 SHA-256。16 帧图片在 2 次重传后哈希一致。

### Q23：Pluto 在项目里做了什么？

Pluto 完成真实射频上下变频、ADC/DAC、滤波、增益控制和 IQ 流传输。主机算法看到的频偏、相位旋转、噪声、信道响应和 buffer 边界均来自真实硬件链路。

### Q24：为什么算法放在主机而不是 FPGA？

该阶段需要快速迭代频谱检测、动态载波和协议状态机。Python/NumPy 便于验证；1 Msps 数据率和约 20 ms/100 ms 的处理占比使主机实时处理可行。

### Q25：这个项目最关键的个人贡献是什么？

不是单独写了 OFDM 或能量检测，而是把频谱检测结果接入真实 PHY 映射、ACK 空口反馈和 ARQ 状态机，使检测、传输、反馈、切换和文件完整性形成端到端闭环。

### Q26：为什么从独立 SENSE 改成每帧 Probe？

独立 SENSE 会占用额外时隙，而且检测结果到 DATA 生效之间时延更长。每帧 Probe 与业务帧共享同步和信道估计，能持续更新频谱状态；Probe 覆盖被 Payload 关闭的载波，因此不会因规避后“看不见该频点”而失去恢复判断。SENSE 仍保留为映射和门限 baseline。

### Q27：Probe 与 LTS 有什么区别？

LTS 位于前导，主要用于精同步、CFO 和信道估计；Probe 位于 Header 后，覆盖全部数据频点，用 `Y-HX` 残差估计当前干扰。两者序列、位置和任务不同，不能只用 LTS 替代持续感知。

### Q28：`Y-HX` 为什么能提取干扰？

接收符号由信道后的已知 Probe、干扰、噪声和模型误差组成。`H_hat X_probe` 是接收端对有用分量的预测，相减后主要剩下干扰和噪声。它比直接看 `|Y|²` 更能抵抗信道增益和有用信号功率变化。

### Q29：为什么同时用 median 和 MAD？

median 给出受少量异常载波影响较小的中心，MAD 给出稳健离散尺度。只用 median×常数不能适应噪声分布宽度；均值和标准差又容易被强干扰拉高。二者组合形成可解释的 robust z-score。

### Q30：TV 去噪解决什么问题？

部分带宽干扰往往连续占据一段频带，而噪声误检通常是孤立点。一维 TV 惩罚相邻载波频繁变化，能保留分段常数频带和清晰边界。对单音干扰另保留尖峰分支，避免 TV 把窄峰抹掉。

### Q31：为什么还需要概率跟踪和迟滞？

TV 只利用当前频率轴结构，不能解决跨帧抖动。概率跟踪融合历史，迟滞用不同进入/退出阈值避免门限附近反复切换。两者共同降低计划频繁变更和 ACK 控制开销。

### Q32：反馈有时延，移动干扰怎么处理？

系统记录 sensing、feedback、activation 帧号，并根据连续干扰带中心的帧间速度预测下一帧位置，在移动方向外扩 1～2 个保护载波。风险分配使用 predicted probability，而不是只使用当前 mask。

### Q33：为什么用离散 Hughes-Hartogs，而不是只关闭载波？

受中等干扰的载波不一定需要关闭，可能降为 BPSK 或降低功率就能满足 BLER；清洁强信道载波可以升到 QPSK/16QAM。离散 Hughes-Hartogs 逐次选择增量能量最小的 MCS 升级，在固定总功率下直接输出可执行的有限资源图。

### Q34：与水填充相比有什么区别？

经典水填充给出连续功率，目标通常是理想高斯信道容量；本系统需要离散 MCS、有限码率、干扰风险、计划切换成本和最少活动载波约束。离散加载更贴近实现。水填充可以作为离线对照或初始化。

### Q35：MCS 门限怎么确定？

先用理论 BER/BLER 给初值，再通过软件 AWGN/干扰扫描和真实 IQ Replay 标定每个 MCS 的 SINR-BLER 曲线。Allocator 使用目标 BLER 对应的门限或 SNR gap，不直接把理论值硬编码为最终硬件阈值。

### Q36：活动载波少了，为什么还要总功率归一化？

若关闭载波后每个剩余载波功率不变，总发射功率会下降，比较不公平；若不受控地把全部功率集中，又可能削顶。系统在频域固定 `P_total`，再执行时域 RMS/峰值约束，确保不同计划在功率和 DAC 线性范围上可比。

### Q37：为什么 Header 正好是 48 bit？

控制字段 40 bit 加 CRC8 为 48 bit，K=7 码率 1/2 后为 96 bit，正好使用两个 OFDM 符号的 48 个数据载波。这样无需填充，也便于固定长度同步和解析。

### Q38：为什么 ACK 不跟 DATA 一起自适应？

ACK 承担计划同步，若 ACK 本身依赖待同步计划会形成循环依赖。第一版把 ACK 固定为全载波 BPSK、码率 1/2 和保守功率，牺牲少量控制效率换取闭环稳定。

### Q39：48 载波的 MCS/功率图如何放进 ACK？

MCS 每载波 2 bit、功率 3 bit、置信度 2 bit，再加位图和版本字段，按固定 bit order 序列化到多个 ACK Payload 符号。反馈子结构使用 CRC16，外层 LLC 使用 CRC32；Header 给出反馈长度和计划编号。

### Q40：6 bit plan_id 会回绕，怎么避免旧计划冲突？

缓存同时记录创建帧/epoch 和有效期，版本比较使用模 64 距离；只保留最近 4～8 个计划。已在途事务持有冻结的计划对象，不会因全局编号回绕而查到错误版本。

### Q41：为什么重传不能使用新计划？

Chase 合并要求各轮 LLR 对应同一 codeword 索引。如果重传更换 MCS、容量、交织器或编码率，LLR 无法逐项相加。因此新计划只对下一新 seq 生效，当前事务保持原 plan。

### Q42：Chase Combining 与普通 ARQ 的差别是什么？

普通 ARQ 丢弃失败帧，只等待一次新的完整接收；Chase 保存失败帧的软 LLR，与重传 LLR 相加后重新 Viterbi。即使每一轮单独都未通过 CRC，合并后也可能成功。

### Q43：软 LLR 为什么要按载波估计噪声？

部分带宽干扰使各载波噪声不同。使用统一 `σ²` 会让受干扰载波产生过强错误置信度，破坏 Viterbi。系统用 Probe 残差估计 `N0[k]+I[k]`，使污染载波的 LLR 自动减小。

### Q44：为什么选 K=7、`(133,171)_8` 卷积码？

这是成熟、结构清楚、便于软 Viterbi 和穿孔的经典配置，适合 48 载波原型的实时复杂度。项目重点是把 FEC 与动态资源和 HARQ 正确联动，而不是自行发明编码器。

### Q45：导频被干扰怎么办？

导频不直接关闭，因为接收端需要统一相位参考。Probe 检测到导频邻近风险时触发 `pilot_alarm`，限制相邻数据 MCS；CPE 异常时可降低对导频的依赖，使用 LTS 参考和跨符号平滑。更进一步可设计导频跳频或冗余导频。

### Q46：怎样保证 dashboard 不拖慢实时链路？

核心 PHY 只向有界 metrics queue 发布小字典，绘图和文件写入由独立线程处理。队列满时丢弃旧监控快照，绝不丢 ACK 或 packet；刷新频率也可自动降低。

### Q47：为什么算法没有一开始就放 FPGA？

Host 上便于验证 Probe、TV、概率跟踪和资源策略，并能保留真实射频前端。实时预算满足后再迁移固定计算密集模块，例如相关、FFT、均衡和软解调；策略层仍可留在 PS/Host。这样迁移边界清晰。

### Q48：Pluto 数据传输会成为瓶颈吗？

1 Msps、SC16 I/Q 单方向约 4 MB/s，双向约 8 MB/s，低于 USB 2.0 可用带宽。更关键的是 100 ms buffer 内算法必须处理完成，已有路径平均 12.715/19.924 ms，仍有时间余量；长测继续看 P95 和队列峰值。

### Q49：如何公平证明自适应方案更好？

同一随机 bit、信道、干扰 seed、总功率和空口时间下比较；goodput 计入 Header、Probe、ACK、FEC 和重传。同时报告检测 F1、BLER、goodput、活动载波、HARQ 轮次和文件 hash，避免只挑一个有利指标。

### Q50：这个项目可以应用在哪里，下一步做什么？

它适合实验室/工业专网、应急链路、低空或机器人遥测等存在局部频谱污染的场景。下一步可扩展多滑窗 ARQ、MIMO 空频联合抗干扰、轻量预测模型、受安全约束的强化学习调度，以及迁移到更大 FFT 或 srsRAN/OAI 体系。

---

## 18. 三分钟口述稿

我完成的项目是基于两台 Pluto SDR 的智能 OFDM 自适应抗干扰可靠传输系统。系统采用 1 Msps、64 点 FFT、16 点 CP、48 个数据子载波和 4 个导频；Node A 在 915 MHz 发送 DATA，Node B 在 925 MHz 返回 ACK。原始基线帧由 STS、LTS 和 20 个 BPSK 数据符号构成，总长 1920 samples；智能模式增加两个固定强健 Header 符号和两个全带 Probe，总长 2240 samples。

发送端先根据当前 `SubcarrierPlan` 计算动态容量，LLC 加入 10 位序号、6 位 plan_id 和 CRC32，再完成 K=7 卷积编码、穿孔和确定性交织。Payload 不再统一使用 BPSK，而是逐载波选择 OFF、BPSK、QPSK 或 16QAM，并按量化功率图加载；Header 固定采用全载波 BPSK、码率 1/2，保证接收端在不知道 Payload 计划前也能取得 seq、plan_id、长度、码率和 HARQ 轮次。

接收端先对连续 IQ 做跨 buffer 拼接，通过 LTS 双峰完成定时，利用两个 LTS 相位差估计 CFO，再做信道估计和 Header 软 Viterbi。频谱感知不是直接对接收功率门限，而是利用已知 Probe 计算 `Y-HX` 残差，用 median/MAD 得到稳健噪声底，以一维 TV 提取连续干扰带，再通过两状态概率跟踪、迟滞和形态学输出 48 个载波的干扰概率、功率和下一帧风险。

资源分配器联合 `|H[k]|²`、局部噪声、干扰功率和不确定度计算有效 SINR，采用离散 Hughes-Hartogs 思路逐级分配 MCS 和功率，并限制每次计划变化、最少活动载波和保持时间。Node B 把 proposed plan 通过固定强健 ACK 返回。新计划只对下一新 seq 生效，当前 DATA 的所有重传保持原 codeword、交织器和 plan_id；接收端按 `(seq,plan_id)` 做 Chase LLR 合并，软 Viterbi 后以 CRC32 判断，防止计划切换破坏 HARQ。

硬件上，主机通过 pyadi-iio 和 libiio 连接 Pluto，数据依次经过 USB、Zynq PS 的 IIO 服务、PL 的 AXI DMA 和 AD9363。1 Msps 的 SC16 I/Q 单方向约 4 MB/s，100000-sample buffer 对应 100 ms。已有双向基线中 A→B、B→A 都实现 960/960 bit 正确；完成 4 次 DATA/ACK，图片 16 帧经历 2 次重传后 SHA-256 一致；接收处理平均 12.715/19.924 ms。软件抗干扰标定中，在 SNR=18 dB、JSR=10 dB 时 BER 从 0.113265 降至 0.012024。

我在项目中重点完成了 OFDM 收发、Probe 残差感知、风险资源分配、计划反馈状态机、FEC/HARQ 和 Pluto 数据链的系统整合，使频谱观测能够真实改变下一帧资源，并最终以文件级一致性验证闭环。

---

## 19. 简历三段式

**内容：** 面向部分带宽干扰造成的 OFDM 子载波污染和重传开销，基于两台 Pluto SDR 构建 915/925 MHz 双向智能 OFDM 链路，形成“Probe 残差感知—干扰概率跟踪—子载波/MCS/功率调度—版本化反馈—FEC/HARQ 可靠交付”闭环。

**个人工作：** 实现 64 点 OFDM、STS/LTS 同步、CFO、信道估计和软解调；设计固定 PHY Header 与全带 Probe，完成 `Y-HX` 残差、median/MAD、TV、概率跟踪及风险感知离散比特加载；实现 BPSK/QPSK/16QAM、卷积码/软 Viterbi、Chase HARQ、plan_id 缓存与 ACK 资源反馈，完成 Pluto IQ 缓冲、双向 DATA/ACK 和动态图片分片。

**项目成果：** 完成 A→B、B→A 双向 960/960 bit 正确接收，建立 4 次 DATA/ACK 事务和图片 16 帧可靠传输，经历 2 次重传后 SHA-256 一致；100000-sample 接收平均处理耗时为 12.715/19.924 ms；软件抗干扰标定中，在 SNR=18 dB、JSR=10 dB 时将 BER 从 0.113265 降至 0.012024，并量化活动载波与 goodput 的权衡。

---

## 20. 鲁棒性与故障处理矩阵

| 异常 | 检测方式 | 系统动作 | 状态保护原则 |
|---|---|---|---|
| Header CRC 失败 | 软 Viterbi 后 CRC8 错误 | 丢弃整帧，记录同步/CFO | 不更新 Tracker、plan、HARQ |
| 未知 `plan_id` | `plan_cache` 无版本 | 返回恢复 ACK 或 Safe | 不猜测 Payload 映射 |
| 连续 DATA CRC 失败 | 连续 seq 或同 seq 达阈值 | 降码率/MCS、增大风险系数 | 当前事务仍固定原 plan |
| 活动载波少于 12 | Allocator 约束触发 | 选风险最低 12 个，BPSK 1/2 | 保留低速链路 |
| 导频污染 | 导频残差、CPE 异常 | `pilot_alarm`、限制邻载波 MCS | 导频不直接关闭 |
| ACK 超时 | Node A deadline 到期 | 原 plan 重传，harq_round+1 | 不提前提交 pending plan |
| 计划过期 | `frame_idx>valid_until` | 新 DATA 使用最近确认或 Safe | 在途事务保留旧对象 |
| HARQ 元数据不一致 | LLR 长度/plan/code_rate 不同 | 拒绝合并并请求恢复 | 不混合不同 codeword |
| 队列积压 | qsize/P95 接近 block 周期 | 降低监控/日志频率 | ACK 与 packet 不丢 |
| Pluto 断开 | pyadi-iio 异常或无效 capture | 停止新 DATA，保存状态，重连 | 保留文件 offset 和 manifest |

Safe Fallback 不是“系统停止”，而是一张双方预先内置的固定资源计划：全载波 BPSK、码率 1/2、保守功率、固定 Header/ACK。异常解除并连续收到合法 Probe/ACK 后，再从 Monitor 过渡到 Adaptive。

## 21. 领域方法与后续演进

### 21.1 该领域还有哪些方法

| 方法 | 核心思想 | 与本项目关系 |
|---|---|---|
| 固定陷波/黑名单 | 预先关闭特定频段 | 简单但不能跟踪动态干扰，可作 baseline |
| 能量检测 | 比较频点功率与门限 | 计算低，本项目保留为 SENSE baseline |
| 循环平稳检测 | 利用调制信号周期特征 | 能区分噪声与协议波形，但计算和先验更高 |
| 子空间/协方差检测 | 从特征值分离信号与噪声 | 适合多天线或多快拍，单 Pluto 维度有限 |
| 稀疏恢复 | 假设窄带干扰在频域稀疏 | 可提高低采样/弱干扰检测，需调稀疏先验 |
| 传统水填充 | 按信道增益连续分配功率 | 可作容量上界，但需离散化和风险修正 |
| 鲁棒优化 | 在不确定集内优化最坏性能 | 与本项目的风险裕量方向一致，复杂度更高 |
| 强化学习调度 | 从长期 reward 学习 MCS/功率 | 能处理长期状态，但必须加入安全约束与可解释回退 |
| 波束形成/零陷 | 在空间域抑制干扰 | 需要多天线 SDR，是最直接的 MIMO 扩展 |

### 21.2 面向通感一体化的扩展

Probe 本质上是通信帧中的已知探测符号，它既可用于干扰感知，也可以进一步估计时延、多普勒和目标反射。扩展时可把 `Y-HX` 从单纯异常残差改为“直达通信分量消除后的感知回波”，在资源分配中联合通信 BLER、感知 SNR 和时延/多普勒分辨率，形成通信与感知共用波形的 ISAC 原型。

### 21.3 面向低空与无人机链路的扩展

低空场景同时存在高速信道变化、遮挡和非合作干扰。可以利用 IMU/GNSS、链路 SNR 和干扰频带历史预测未来数帧风险；资源分配不仅看频域，还联合业务优先级和飞行控制时延。控制报文保持强健低码率，视频/图像业务使用自适应高阶 MCS，与本项目“控制链固定、数据链自适应”的设计一致。

### 21.4 向 FPGA/SoC 迁移

迁移顺序按计算规则性和数据量确定：

1. PL：LTS 相关、CFO 旋转、64 点 FFT/IFFT、CP、单抽头均衡；
2. PL 或 NEON：星座软解调、卷积码/Viterbi；
3. PS：Header/ACK、状态机、HARQ 缓存；
4. Host/PS：TV、概率跟踪、资源分配和 dashboard。

这样原始高速 IQ 尽早在 PL 变成低维频域特征，Host 只接收 48 维信道、风险和协议数据，可显著降低 USB 时延并支持更高采样率。

## 22. 总结

本项目以双 Pluto SDR OFDM 链路为硬件基础，把智能频谱感知、时序风险跟踪、离散 MCS/功率调度、版本化反馈、FEC/HARQ 和文件可靠交付连接成一个完整系统。项目的技术重点包括：

- 从真实连续 IQ 中完成同步、频偏补偿、信道估计和均衡；
- 用已知 Probe 的 `Y-HX` 残差区分信道后的有用信号和额外干扰；
- 用 median/MAD、TV、概率跟踪与迟滞得到稳定连续频带和下一帧风险；
- 在固定总功率下联合选择 OFF/BPSK/QPSK/16QAM、码率和量化功率；
- 用固定强健 Header、版本化 ACK、plan_id 缓存和有效期解决动态映射同步；
- 用软 LLR、卷积码、Chase HARQ、CRC32、SEQ 和重复抑制保证文件最终一致；
- 对采样率、两种帧长、USB 吞吐、处理时间、净载荷速率和控制开销进行完整核算；
- 用 bit、像素、SHA-256、BER/BLER、goodput、检测 F1、计划时延和 P95 耗时完成多层验证。

它不是单一算法仿真，而是处理了动态容量、Header 早期拒绝、Probe 残差、计划时延、ACK 丢失、HARQ 软信息对齐、buffer 边界、幅度缩放、实时队列和动态文件分片等跨层问题，形成覆盖算法、软件、协议、射频硬件与应用数据验证的完整通信系统项目。

## 23. 参考资料与技术依据

1. Analog Devices, *ADALM-PLUTO Active Learning Module User Guide*。
2. Analog Devices, *AD9361 Reference Manual, UG-570*。
3. Analog Devices, *pyadi-iio Documentation* 与 libiio 文档。
4. IEEE Std 802.11，OFDM 前导、导频和子载波组织相关章节。
5. J. G. Proakis and M. Salehi, *Digital Communications*, 5th Edition。
6. S. Lin and D. J. Costello, *Error Control Coding*, 2nd Edition。
7. D. Chase, “Code Combining: A Maximum-Likelihood Decoding Approach for Combining an Arbitrary Number of Noisy Packets,” *IEEE Transactions on Communications*, 1985。
8. L. R. Rabiner, “A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition,” *Proceedings of the IEEE*, 1989。
9. L. Condat, “A Direct Algorithm for 1-D Total Variation Denoising,” *IEEE Signal Processing Letters*, 2013。
10. P. S. Chow, J. M. Cioffi, and J. A. C. Bingham, “A Practical Discrete Multitone Transceiver Loading Algorithm for Data Transmission over Spectrally Shaped Channels,” *IEEE Transactions on Communications*, 1995。
11. A. J. Goldsmith and S.-G. Chua, “Adaptive Coded Modulation for Fading Channels,” *IEEE Transactions on Communications*, 1998。
12. T. Yucek and H. Arslan, “A Survey of Spectrum Sensing Algorithms for Cognitive Radio Applications,” *IEEE Communications Surveys & Tutorials*, 2009。
13. R. Tandra and A. Sahai, “SNR Walls for Signal Detection,” *IEEE Journal of Selected Topics in Signal Processing*, 2008。

面试准备时可将参考资料分为四组理解：OFDM 与同步、Pluto/AD9363 硬件、频谱感知与鲁棒统计、FEC/HARQ 与自适应资源分配。回答问题时先说明本项目具体实现，再指出上述方法在系统中的依据和可替代方案。
