# 36W（12V/3A）全电压输入反激电源 RCD 钳位仿真验证

继 `flyback-24v-rcd-snubber-sim` 之后的进阶反激实验目录，基于峰值电流模式控制（OB2263 行为级架构，无 `SRFLOP` 锁存替代实现），完成 `85–265 VAC` 宽压双角点扫描与 650V MOSFET 应力降额验证。

- **拓扑与规格：** 反激（Flyback），输出 `12V / 3A`（`36W`），开关频率 `65 kHz`，输入采用 `.step param Vin list 120 375` 覆盖全电压整流母线
- **变压器参数：** EE25 磁芯基线，`Lp = 680 uH`、`Ls = 15 uH`、`Llk = 8.5 uH`（三明治绕法典型漏感），耦合系数 `K1 = 0.999`
- **开关管与钳位网络：** 650V 级 MOSFET，`Rgate = 27 ohm`，`Rclamp = 22 kohm`（实物采用 3 颗 `68k / 2512` 并联降额），`Cclamp = 2.2 nF / 1 kV`
- **次级滤波与负载：** CLC 二级滤波（`470 uF` + `10 uH` + `220 uF`），满载 `Rload = 4 ohm`

## 双角点仿真结果（`2026-12-26 21:03:31`）

| 测量项 | Step 1：`Vin = 120V` | Step 2：`Vin = 375V` |
| :--- | :--- | :--- |
| `Vds_Max`（开关节点峰值） | `311.96 V` | `569.44 V` |
| `Vclamp_Avg`（钳位平均压差） | `156.17 V` | `152.34 V` |
| `P_Rclamp_Avg`（RCD 电阻平均功耗） | `1.12 W` | `1.07 W` |
| `Vout_Avg`（输出平均电压） | `11.92 V` | `11.92 V` |
| `Vout_Ripple`（输出峰峰值纹波） | `10.45 mV` | `2.49 mV` |
| `Ilp_Max`（原边峰值电流） | `1.50 A` | `1.66 A` |

## 目录说明

- `sim/Draft2_clean.net`：清理冗余 `33k` 行后的最终基线网表
- `logs/Draft2_step_120_375.log`：双角点 `.meas` 测量日志
- `notes/rcd_derating_bom.md`：RCD 并联降额选型、PCB 布局与仿真排障记录
- `assets/`：关键波形与日志截图