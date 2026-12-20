<div align="center">

# Awesome Microduck & DuckBuddy 🦆

**开源双足机器鸭生态资源清单——项目、强化学习训练栈、社区策略库、硬件复刻与板上工具。**

<p>
  <b>简体中文</b> | <a href="README.md">English</a>
</p>

<p>
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-CC_BY_4.0-lightgrey.svg" alt="License: CC BY 4.0"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
  <a href="https://github.com/vicfei/awesome-microduck/stargazers"><img src="https://img.shields.io/github/stars/vicfei/awesome-microduck.svg?style=social" alt="Stars"></a>
</p>

<img src="https://github.com/Animan-AI/DuckBuddy/raw/main/docs/media/demo.gif" width="420" alt="Microduck 行走演示（来自 DuckBuddy 仓库）">

* 上图等素材来自 [DuckBuddy](https://github.com/Animan-AI/DuckBuddy) 仓库

</div>

> 维护者拥有一只 HD-1910 实机 🦤——清单中的筛选要点与安全提示来自真实上手验证，不是搬运。
>
> Microduck 是 [Pollen Robotics](https://github.com/pollen-robotics) 的开源双足机器鸭（Apache-2.0）；[DuckBuddy](https://github.com/Animan-AI/DuckBuddy) 是其社区衍生项目（飞特舵机 + 香橙派主控，双机型）。本清单为个人整理，与官方项目无关；信息以各仓库当前版本为准。

## 🧭 按需求快速入口

| 我想… | 去 |
|---|---|
| 拥有一只 | [DuckBuddy README](https://github.com/Animan-AI/DuckBuddy)：BOM / r16 镜像 / 组装教程 / 项目主页 |
| 让它学新动作 | [microduck_rl](https://github.com/pollen-robotics/microduck_rl) 训练栈 + DuckBuddy `training/` 双机型训练包 |
| 直接用现成动作 | 社区策略库 [microduck.20231114.xyz](https://microduck.20231114.xyz/) |
| 理解控制原理 | DuckBuddy 源码：robotd 50 Hz 控制环 + ONNX 策略推理（Rust）+ lifed 生命层（Python） |

## 🏗️ 项目家族

| 项目 | 是什么 | 备注 |
|---|---|---|
| [Animan-AI/DuckBuddy](https://github.com/Animan-AI/DuckBuddy) | 双机型（飞特 HL-2915 3S / HD-1910 2S）完整开源系统：Rust 守护进程 + Python 生命层 + 网页控制台 + 双机型训练包 | 香橙派 Zero 3W（A733，3 TOPS NPU）；r16 镜像一键烧录 |
| [pollen-robotics/microduck](https://github.com/pollen-robotics/microduck) | 上游原版：Radxa Zero 3W（RK3566）+ Dynamixel XL330 | DuckBuddy 的软件基座，Rust 守护进程由此继承 |
| [pollen-robotics/microduck_rl](https://github.com/pollen-robotics/microduck_rl) | 官方训练栈：mjlab（MuJoCo Warp GPU 并行仿真）+ rsl_rl PPO + BAM 电机辨识 | Linux + NVIDIA GPU |
| [Rhoban/bam](https://github.com/Rhoban/bam) | 执行器动力学辨识框架（电压-力矩-摩擦模型），sim2real 的关键一环 | DuckBuddy 用它实测辨识了 HL-2915 |
| [LuwuDynamics/xgoduck_rl](https://github.com/LuwuDynamics/xgoduck_rl) | 陆吾动力的鸭 RL 仓库 | DuckBuddy 采用其 HD-1910 BAM M6 参数（Apache-2.0，已署名） |

## 🎮 策略生态 · [microduck.20231114.xyz](https://microduck.20231114.xyz/)

社区策略库（非官方；实际文件托管在 Hugging Face，站点做索引与分类，**不审查内容**）：

- **策略目录**：1500+ 现成 RL 策略（一次性动作 / 步态 / 原地循环 / 坐站）
- **任务板 `/tasks`**：460 个待训任务，每条配一行式训练命令
- **动作库 `/motions`**：真人动捕 → 鸭动作重定向
- **机器可读 API**：`/api/catalogue`、`/api/policy/<slug>/install.json`

**HD-1910 用户装策略前「三查」**（实机验证的经验）：

1. `servos` 字段 = `hd1910`（`xl330` 的策略动作幅度与 2S 机型不匹配）
2. `problems` 字段为空、obs 维度 = 61
3. 许可证可接受（多数为 apache-2.0，个别含 NC 条款）

**安全须知**：ONNX 会直接进入 50 Hz 控制环——装陌生策略前先看 manifest，把鸭固定在托架上，首次运行全程有人。`i.sh` 一键脚本先读一遍再跑。

## 🎓 训练自己的动作

- 环境参照 [microduck_rl](https://github.com/pollen-robotics/microduck_rl) README：Linux + NVIDIA GPU + CUDA 虚拟环境
- DuckBuddy 仓库 `training/`：双机型 BAM 参数、MJCF 模型、r16 全部 10 个动作的任务 ID 与成品 ONNX（`training/README.md` 有完整对照表）
- **零基础入门**：DuckBuddy 仓库自带的 HD-1910 课堂训练包（约 10 MB，CPU 可跑，含 PPO 教学实现、预训练权重与图文教程，见 `site/downloads/`）
- 训练完的部署四步：`sim_walk.py` 仿真核验 → ONNX 拷到板上 `~/robot/policies/` → 改 `duck.toml` 对应槽位 → **托稳/卸力后** `systemctl --user restart robotd-dev`，平地扶护验证

## 🔩 硬件与复刻须知

- 3D 打印工程（Bambu `.3mf`，PETG+TPU）与物料清单见 DuckBuddy 仓库 `hardware/print/` 与项目主页 BOM 页
- **HAT 与 PDB/IMU 两块 PCB 的设计文件不随仓库发布**，需联系维护者获取（进群方式见其 README 与 Issues）——这是纯自助复刻的唯一外部依赖
- 飞特舵机出厂 1M 波特率，而香橙派 UART7 实际只有 500k：新舵机改 ID / 波特率需要飞特 USB 调试板（CH343）
- 电池：HD-1910 用 2S（满充 8.40 V），HL-2915 用 3S；robotd 开机自动识别电池节数，与配置不符拒绝上电
- 舵机总线**禁止热插拔**；动任何线先断电池

## 🛠️ 板上工具（DuckBuddy 仓库 `tools/`）

| 工具 | 用途 |
|---|---|
| `bringup` 装机工作台 | 电脑上开的网页四件套：舵机配置向导 / 关节映射 / 零位标定 / 整机六项体检 |
| `joint_align` | MuJoCo 模型对照实机读数的关节映射与零位标定 |
| `duck-mcp` | MCP 服务器：把鸭子接进 AI 工具链——8 个带热/电闸门的 tool（看、点头、摇头、发声、休息…） |
| `robotctl` / `duckctl` | 板上 CLI / 笔记本侧 CLI（后者走蓝牙） |

## 🤝 安全与礼仪

- 网页控制台（`:8088`）**无鉴权**：仅在可信局域网使用，不要暴露到公网或访客网络
- 对上游贡献前先读其 `CONTRIBUTING.md`；英文文档翻译是 DuckBuddy 官方列出的待办方向
- 社区交流以微信群为主（二维码在官方 README，过期可在 Issues 提醒更新）

## ✍️ 贡献本清单

欢迎 PR / Issue 补充资源，格式见 [CONTRIBUTING.md](CONTRIBUTING.md)。机器可读版本见 [`data/resources.json`](data/resources.json)。

## 📄 授权与致谢

- 本清单文本以 [CC-BY-4.0](LICENSE.md) 授权
- 各链接内容版权归原作者 / 组织所有
- 感谢 Pollen Robotics、DuckBuddy（Animan-AI）、Rhoban、Luwu Dynamics 与社区策略库维护者的开源工作
