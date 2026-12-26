# Power Electronics Lab

电源测试工具与开关电源仿真实验归档仓库，按子目录分别整理不同项目与实验记录。

## 目录结构

- dc-dc-power-ate-framework/：DC-DC 电源自动测试框架（基于 Python / PyVISA / SCPI 的测试脚本与报告工具）
- flyback-24v-rcd-snubber-sim/：24W（12V/2A）反激变换器 RCD 吸收电路 LTspice 仿真与关断尖峰对比记录
- flyback-36w-rcd-ltspice/: 36W (12V/3A) 反激变换器峰值电流模式 LTspice 仿真、双角点日志与 RCD 并联降额记录

## 使用说明

进入对应子目录查看各自说明文档与工程文件：
- 自动测试框架说明见 dc-dc-power-ate-framework/README.md
- 反激 RCD 仿真说明与波形对比见 flyback-24v-rcd-snubber-sim/README.md
- 36W 反激 RCD 仿真与双角点记录见 flyback-36w-rcd-ltspice/README.md