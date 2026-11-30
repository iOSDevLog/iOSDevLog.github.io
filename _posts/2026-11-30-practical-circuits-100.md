---
layout: post
title: "实用电路 100 例"
author: iosdevlog
date: 2026-11-30 00:00:00 +0800
category: [Hardware]
tags: [电路, 硬件, 电源, EMC, 模拟电路, 数字电路, 接口]
---

这是一份实用电路参考，收录 100 个常见电路，分为电源与稳压、防护与 EMC、模拟信号、数字与时钟、接口与互连、驱动与传感。

> 以下参数是典型起始参考，不是实测数据或物料清单。设计时以器件手册为准。

## 电源与稳压

### 1. 低压差线性稳压器（LDO）

![低压差线性稳压器（LDO）原理图](/assets/images/circuits-100/svg/01-ldo.svg)

![低压差线性稳压器（LDO）工作示意](/assets/images/circuits-100/gif/01-ldo.gif)

**作用：** 把较高直流电压线性降至较低、较干净的电压。

**用途：** 模拟、传感器、MCU 核与摄像头模组等低噪声电源。

**典型值：** 输入 5V、输出 3.3V；Cin 1–10µF，Cout 2.2–22µF。常见例子 AMS1117-3.3（压差较大，仅作拓扑）。

**注意：** 压差越大发热越大，P=(Vin−Vout)×I。输出电容须满足手册 ESR 要求；PSRR 随频率下降，高频仍靠电容和布局。

### 2. 降压开关稳压器（Buck）

![降压开关稳压器（Buck）原理图](/assets/images/circuits-100/svg/02-buck.svg)

![降压开关稳压器（Buck）工作示意](/assets/images/circuits-100/gif/02-buck.gif)

**作用：** 以开关方式把较高直流电压高效降到较低电压。

**用途：** 12V/5V 转 3.3V/1.8V 大电流轨道，SoC 核电与 DDR。

**典型值：** 12V→3.3V，L 2.2–10µH，fsw 500kHz–2MHz，Cin/Cout 10–47µF 陶瓷。

**注意：** SW 节点要短、回流要好；电感饱和电流留余量。异步续流二极管阴极接 SW、阳极接 GND；反馈分压靠近 FB。

### 3. 升压开关稳压器（Boost）

![升压开关稳压器（Boost）原理图](/assets/images/circuits-100/svg/03-boost.svg)

![升压开关稳压器（Boost）工作示意](/assets/images/circuits-100/gif/03-boost.gif)

**作用：** 把较低直流电压升到较高电压。

**用途：** 单节锂电升 5V、LED 串、USB OTG 供电。

**典型值：** 3.7V→5V，L 2.2–10µH，肖特基 SS34 一类，Cout 22µF 以上。

**注意：** 输出侧二极管和电容承受脉冲电流。关断时负载仍可能经电感+二极管看到 Vin。要核算电感饱和和启动电流。

### 4. 升降压稳压器（Buck-Boost）

![升降压稳压器（Buck-Boost）原理图](/assets/images/circuits-100/svg/04-buck-boost.svg)

![升降压稳压器（Buck-Boost）工作示意](/assets/images/circuits-100/gif/04-buck-boost.gif)

**作用：** 输入可高于或低于输出时仍保持稳定输出。

**用途：** 锂电 3.0–4.2V 稳 3.3V，或较宽输入范围的板级供电。

**典型值：** Vin 2.5–5.5V，Vout 3.3V，L 1–2.2µH。常见例子 TPS63020 类拓扑。

**注意：** 单电感四开关 IC 比分立倒相更常用。注意 SW 振铃与布局；效率通常低于纯 Buck。

### 5. DCDC 后接 LDO 级联

![DCDC 后接 LDO 级联原理图](/assets/images/circuits-100/svg/05-dcdc-ldo.svg)

![DCDC 后接 LDO 级联工作示意](/assets/images/circuits-100/gif/05-dcdc-ldo.gif)

**作用：** 先高效降压再线性滤波，兼顾效率与噪声。

**用途：** 摄像头模拟/PLL、RF、音频 AVDD。

**典型值：** 12V→5V Buck，再 5V→2.8V/1.8V LDO；每级 Cin/Cout 按手册。

**注意：** LDO 压差留 0.3–1V 才有实用 PSRR。两级都要去耦；DCDC 开关频率要避开敏感频段。

### 6. LC / π 型 EMI 滤波

![LC / π 型 EMI 滤波原理图](/assets/images/circuits-100/svg/06-lc-pi-emi.svg)

![LC / π 型 EMI 滤波工作示意](/assets/images/circuits-100/gif/06-lc-pi-emi.gif)

**作用：** 抑制电源线上的传导骚扰和高频噪声。

**用途：** DCDC 输入、USB VBUS、摄像头模组电源入口。

**典型值：** L 1–10µH 或磁珠，C 1–10µF + 100nF。

**注意：** 电容要靠近端口；电感不要饱和。π 型两颗电容一个靠源、一个靠负载。注意 LC 谐振，必要时加阻尼。

### 7. RC 后级滤波

![RC 后级滤波原理图](/assets/images/circuits-100/svg/07-rc-post-filter.svg)

![RC 后级滤波工作示意](/assets/images/circuits-100/gif/07-rc-post-filter.gif)

**作用：** 对已稳压轨道做简单低通，去掉残余纹波。

**用途：** ADC 参考、麦克风偏置、轻载模拟电源。

**典型值：** R 10–100Ω，C 1–10µF，截止约几百 Hz 到数 kHz。

**注意：** R 上有压降和热噪声，只适合小电流。C 越大截止越低，但启动变慢。

### 8. 电源监控 / 上电复位（POR）

![电源监控 / 上电复位（POR）原理图](/assets/images/circuits-100/svg/08-por.svg)

![电源监控 / 上电复位（POR）工作示意](/assets/images/circuits-100/gif/08-por.gif)

**作用：** 电压未达到阈值时保持复位，达到后延迟释放。

**用途：** MCU、SoC、FPGA 的 nRESET 管理。

**典型值：** 上拉 10k，延迟电容 100nF–1µF。常见例子 APX803、TPS3808。

**注意：** 阈值要匹配内核与 I/O 最低工作电压。开漏输出需上拉；最短复位脉宽用手册电容或芯片延迟保证。

### 9. 软启动 / 浪涌限制

![软启动 / 浪涌限制原理图](/assets/images/circuits-100/svg/09-soft-start.svg)

![软启动 / 浪涌限制工作示意](/assets/images/circuits-100/gif/09-soft-start.gif)

**作用：** 限制上电时输入电容的充电电流。

**用途：** 热插拔、USB 插拔、大电容负载上电。

**典型值：** P-MOS + 栅极 100k 上拉与 100nF 软起；或 NTC 5–10Ω（冷态）。

**注意：** MOS 工作在线性区会发热，要算 SOA。RC 决定电流峰值。NTC 热态电阻低，短时断电再上电保护变弱。

### 10. 负载开关（PMOS）

![负载开关（PMOS）原理图](/assets/images/circuits-100/svg/10-load-switch.svg)

![负载开关（PMOS）工作示意](/assets/images/circuits-100/gif/10-load-switch.gif)

**作用：** 用 GPIO 控制一路电源的通断。

**用途：** 外设下电、USB VBUS 分配、模组电源域。

**典型值：** 栅极 100k 到 VIN，下拉 N-MOS/GPIO；可选 100nF 软起。

**注意：** 源极接输入、漏极接输出。关断时体二极管仍可能反向供电。高压轨常用 N-MOS 下拉栅极，逻辑高电平须接近 VIN 才能靠关断。

### 11. 理想二极管 / 电源或接（OR-ing）

![理想二极管 / 电源或接（OR-ing）原理图](/assets/images/circuits-100/svg/11-ideal-diode.svg)

![理想二极管 / 电源或接（OR-ing）工作示意](/assets/images/circuits-100/gif/11-ideal-diode.gif)

**作用：** 多路电源自动切换且压降远小于普通二极管。

**用途：** USB 与电池、主电与备份、双 Type-C 进电。

**典型值：** 肖特基 SS34；或理想二极管控制器 + N-MOS（常见例子 LM66100、LTC4359 类）。

**注意：** 肖特基或接简单但发热和压降较大。理想二极管要注意反向阻断与快速关断，防止倒灌。

### 12. 分流电阻电流检测

![分流电阻电流检测原理图](/assets/images/circuits-100/svg/12-shunt-sense.svg)

![分流电阻电流检测工作示意](/assets/images/circuits-100/gif/12-shunt-sense.gif)

**作用：** 用小电阻把电流变成电压再放大。

**用途：** 电源限流、电池电量、USB 电流监控。

**典型值：** Rs 10–50mΩ，INA180/INA199 一类，增益 20–50V/V。

**注意：** 高边检测能发现负载对地短路。注意电阻功率与温漂；开尔文接到放大器，走线不要引入大环路。

### 13. USB 5V 输入通路

![USB 5V 输入通路原理图](/assets/images/circuits-100/svg/13-usb-5v-input.svg)

![USB 5V 输入通路工作示意](/assets/images/circuits-100/gif/13-usb-5v-input.gif)

**作用：** 从 VBUS 引入 5V，并做过流、ESD 与滤波。

**用途：** USB 供电设备、UVC 摄像头、调试口供电。

**典型值：** PPTC 500mA–1.5A，TVS SMBJ5.0A 或 USBLC6-2，磁珠 + 10µF/100nF。

**注意：** VBUS 先防护再进稳压。热插拔浪涌要限制。屏蔽壳与信号地按 ESD/EMI 策略连接。

### 14. 锂离子电池线性充电

![锂离子电池线性充电原理图](/assets/images/circuits-100/svg/14-li-ion-charger.svg)

![锂离子电池线性充电工作示意](/assets/images/circuits-100/gif/14-li-ion-charger.gif)

**作用：** 对单节锂电做预充、恒流、恒压和截止。

**用途：** 手持设备、带电池的摄像头或记录仪。

**典型值：** Vreg 4.2V，Ichg 由 PROG 电阻设定，如 500mA。常见例子 TP4056 类（仅作拓扑参考）。

**注意：** 线性充电发热=(Vbus−Vbat)×I。4.2V 精度影响寿命。温控与 NTC 不要省；充电口要有 ESD。

### 15. 欠压锁定（UVLO）

![欠压锁定（UVLO）原理图](/assets/images/circuits-100/svg/15-uvlo.svg)

![欠压锁定（UVLO）工作示意](/assets/images/circuits-100/gif/15-uvlo.gif)

**作用：** 输入过低时关断后级，电压恢复后再允许工作。

**用途：** 车载 12V、电池供电系统，避免 MCU 在低压下乱跑。

**典型值：** 分压 100k/20k 量级，迟滞数百 mV，EN 门槛约 1.2V（视芯片）。

**注意：** 阈值要有迟滞，防止临界振荡。分压电阻功耗与精度折中；可接 DCDC 的 EN 脚。

### 16. 电荷泵（电压倍压）

![电荷泵（电压倍压）原理图](/assets/images/circuits-100/svg/16-charge-pump.svg)

![电荷泵（电压倍压）工作示意](/assets/images/circuits-100/gif/16-charge-pump.gif)

**作用：** 用电容和二极管（或开关）产生更高或反相电压。

**用途：** 运放供电、MOS 栅极驱动、低电流偏置。

**典型值：** Cfly 100nF–1µF，Cout 1–10µF；或 7660 类电荷泵 IC。

**注意：** 只能提供较小电流，输出阻抗高。电容 ESR 影响纹波；注意开关频率与噪声。

### 17. ADC 电压轨采样分压

![ADC 电压轨采样分压原理图](/assets/images/circuits-100/svg/17-adc-divider.svg)

![ADC 电压轨采样分压工作示意](/assets/images/circuits-100/gif/17-adc-divider.gif)

**作用：** 把电源电压缩放到 ADC 量程内。

**用途：** 监测 12V/5V/电池电压。

**典型值：** 12V 用 10k+2.2k 到 3.3V ADC，C 10–100nF 到地。

**注意：** 分压比留余量。加电容降低噪声并形成源阻抗。电阻太大则漏电流误差大，太小则耗电。

### 18. 晶体管恒流源

![晶体管恒流源原理图](/assets/images/circuits-100/svg/18-current-source.svg)

![晶体管恒流源工作示意](/assets/images/circuits-100/gif/18-current-source.gif)

**作用：** 在一定电压范围内提供近似恒定的电流。

**用途：** LED 偏置、给齐纳提供偏置、简单传感器激励。

**典型值：** I ≈ 0.7V/Rset，如 Rset 330Ω 约 2mA。

**注意：** 简单 Vbe/R 方案温漂大。精度要求高时用运放+基准（见 Howland 电路）。

## 防护与 EMC

### 19. TVS / ESD 防护

![TVS / ESD 防护原理图](/assets/images/circuits-100/svg/19-tvs-esd.svg)

![TVS / ESD 防护工作示意](/assets/images/circuits-100/gif/19-tvs-esd.gif)

**作用：** 把端口上的静电或浪涌钳位到安全电压。

**用途：** USB、按键、对外连接器、电源入口。

**典型值：** 5V 信号用 5V 级 ESD（USBLC6、PESD5V0 类）；电源用 SMBJ 系列。

**注意：** 工作电压要高于信号最大正常电压。器件越靠近连接器越好，地要低电感。ESD 与浪涌 TVS 的能量等级不同，不要混用。

### 20. 反接保护（二极管或 P-MOS）

![反接保护（二极管或 P-MOS）原理图](/assets/images/circuits-100/svg/20-reverse-protect.svg)

![反接保护（二极管或 P-MOS）工作示意](/assets/images/circuits-100/gif/20-reverse-protect.gif)

**作用：** 电源极性接反时不损坏后级。

**用途：** 电池盒、直流插座、车载配件。

**典型值：** 肖特基 1N5819/SS34；或 P-MOS + 栅极 10V 齐纳 + 10k。

**注意：** 串联二极管简单但压降和发热明显。P-MOS 源极接输入、栅极经电阻接地；12V 以上常加齐纳钳位 Vgs。

### 21. 自恢复保险丝 / 熔断器

![自恢复保险丝 / 熔断器原理图](/assets/images/circuits-100/svg/21-ptc-fuse.svg)

![自恢复保险丝 / 熔断器工作示意](/assets/images/circuits-100/gif/21-ptc-fuse.gif)

**作用：** 过流时断开或增阻，保护电源和走线。

**用途：** USB 输入、对外 5V、电机驱动供电。

**典型值：** PPTC 保持电流按工作电流 1.5 倍以上选，如 500mA/1A。

**注意：** PPTC 动作慢、自身有电阻压降，短路大电流仍要靠上游限制。一次性保险丝要考虑 I²t 和更换。

### 22. 磁珠 + 电容滤波

![磁珠 + 电容滤波原理图](/assets/images/circuits-100/svg/22-bead-cap.svg)

![磁珠 + 电容滤波工作示意](/assets/images/circuits-100/gif/22-bead-cap.gif)

**作用：** 在高频段抑制数字或开关噪声。

**用途：** 模组电源引脚、USB、时钟芯片、摄像头 AVDD。

**典型值：** 600Ω@100MHz / 0.5–2A 磁珠，后接 100nF + 1µF。

**注意：** 磁珠只在目标频段呈现高阻抗，直流有电阻，大电流会饱和失效。后面必须有到地的高频电容。

### 23. 共模电感（CMC）

![共模电感（CMC）原理图](/assets/images/circuits-100/svg/23-cmc.svg)

![共模电感（CMC）工作示意](/assets/images/circuits-100/gif/23-cmc.gif)

**作用：** 抑制双线上的共模噪声，差模信号尽量通过。

**用途：** USB D+/D−、CAN、以太网、开关电源输入。

**典型值：** USB 用 90Ω 线对共模电感；CAN 用 100µH 级 CMC。

**注意：** 按阻抗和电流选型。差模漏感可辅助滤波，但过大影响高速眼图。贴近连接器放置。

### 24. 感性负载续流二极管

![感性负载续流二极管原理图](/assets/images/circuits-100/svg/24-freewheel-diode.svg)

![感性负载续流二极管工作示意](/assets/images/circuits-100/gif/24-freewheel-diode.gif)

**作用：** 开关关断时为电感电流提供回路，保护开关管。

**用途：** 继电器、电磁阀、电机绕组、蜂鸣器。

**典型值：** 小继电器 1N4148；较大线圈 SS14/1N5819。

**注意：** 二极管就近并在线圈两端，阴极接电源正。快恢复或肖特基更合适；要泄放更快可用 TVS，但电压更高。

### 25. USB D+/D− ESD 防护

![USB D+/D− ESD 防护原理图](/assets/images/circuits-100/svg/25-usb-dp-esd.svg)

![USB D+/D− ESD 防护工作示意](/assets/images/circuits-100/gif/25-usb-dp-esd.gif)

**作用：** 保护 USB 数据引脚免受插拔静电损坏。

**用途：** UVC 摄像头、USB-UART、任何对外 USB 口。

**典型值：** USBLC6-2SC6、PESD5V0C1BS 类，结电容数 pF 级。

**注意：** 必须用低电容 ESD 器件，常见放在连接器与 22Ω 电阻之间。D+/D− 等长、不开太大环。

### 26. 热插拔浪涌抑制（NTC）

![热插拔浪涌抑制（NTC）原理图](/assets/images/circuits-100/svg/26-ntc-inrush.svg)

![热插拔浪涌抑制（NTC）工作示意](/assets/images/circuits-100/gif/26-ntc-inrush.gif)

**作用：** 限制插上电源瞬间对输入电容充电的浪涌。

**用途：** USB 热插拔、背板热插、车载 ACC 上电。

**典型值：** NTC 5–10Ω 冷态，后接大电容；或串联小 R + MOSFET 旁路。

**注意：** NTC 只有冷态才限流，热态电阻低，短时再插保护变弱。更可靠的场合用有源热插拔或软启动 MOS。

### 27. 过压钳位 / 晶闸管撬杠

![过压钳位 / 晶闸管撬杠原理图](/assets/images/circuits-100/svg/27-crowbar.svg)

![过压钳位 / 晶闸管撬杠工作示意](/assets/images/circuits-100/gif/27-crowbar.gif)

**作用：** 电压超过阈值时把电源强行钳位或短路，迫使前级限流或熔断。

**用途：** 可调电源输出保护、易被过压损坏的板级防护。

**典型值：** 比较器或 TL431 触发晶闸管，上游 PPTC/保险丝；或 TVS 软钳位。

**注意：** 撬杠必须配保险丝或限流，否则会烧板。普通齐纳只能吸收有限能量，不能替代撬杠。

### 28. 车载 12V 抛负载 TVS

![车载 12V 抛负载 TVS原理图](/assets/images/circuits-100/svg/28-load-dump-tvs.svg)

![车载 12V 抛负载 TVS工作示意](/assets/images/circuits-100/gif/28-load-dump-tvs.gif)

**作用：** 吸收汽车发电机抛负载等高能量瞬态。

**用途：** 车机、CarPlay/Android Auto 配件、12V 供电模组。

**典型值：** SM8S24A、SMBJ24A 等按等级选（常见例子）；工作电压覆盖 16–24V 以上。

**注意：** ISO 7637 / ISO 16750 抛负载能量很大，要用负荷卸载额定的 TVS，不是普通 ESD。其后接宽输入 DCDC。

### 29. GPIO 串联电阻 + 钳位

![GPIO 串联电阻 + 钳位原理图](/assets/images/circuits-100/svg/29-gpio-clamp.svg)

![GPIO 串联电阻 + 钳位工作示意](/assets/images/circuits-100/gif/29-gpio-clamp.gif)

**作用：** 限制灌电流并把过压钳到电源轨。

**用途：** 对外开关量、UART、按键、连接器上的 GPIO。

**典型值：** 22–330Ω 串联，BAT54S 或 PESD 到 3.3V 与地。

**注意：** 电阻既限流也与引脚电容构成边沿变缓。不要让灌电流经芯片 ESD 二极管抬高电源，必要时用外部钳位。

### 30. 安规 Y 电容 / 机壳地与信号地

![安规 Y 电容 / 机壳地与信号地原理图](/assets/images/circuits-100/svg/30-y-cap.svg)

![安规 Y 电容 / 机壳地与信号地工作示意](/assets/images/circuits-100/gif/30-y-cap.gif)

**作用：** 在机壳（保护地）与信号地之间提供高频回流，同时限制漏电流。

**用途：** 金属壳设备、摄像头模组、带屏蔽电缆的系统。

**典型值：** Y2 电容 1–4.7nF，可选 1MΩ 并联。

**注意：** Y 电容必须是安规额定。容量过大会增加漏电流；有时用 1MΩ 并联泄放。这不是把保护地和信号地随便短接。

## 模拟信号

### 31. 电压跟随器

![电压跟随器原理图](/assets/images/circuits-100/svg/31-voltage-follower.svg)

![电压跟随器工作示意](/assets/images/circuits-100/gif/31-voltage-follower.gif)

**作用：** 单位增益缓冲，提高输入阻抗、降低输出阻抗。

**用途：** ADC 缓冲、传感器隔离、分压后的驱动。

**典型值：** Riso 22–100Ω，电源去耦 100nF。

**注意：** 选单位增益稳定的运放。容性负载可能振荡，可在输出加隔离电阻。

### 32. 同相放大器

![同相放大器原理图](/assets/images/circuits-100/svg/32-noninverting-amp.svg)

![同相放大器工作示意](/assets/images/circuits-100/gif/32-noninverting-amp.gif)

**作用：** 按 1+Rf/Rg 放大且不反相。

**用途：** 传感器调理、小信号放大。

**典型值：** Rg 10k，Rf 39k，增益约 4.9。

**注意：** 注意输入共模范围。增益过大时要看带宽和噪声；电阻取 1k–100k 量级以平衡噪声与电流。

### 33. 反相放大器

![反相放大器原理图](/assets/images/circuits-100/svg/33-inverting-amp.svg)

![反相放大器工作示意](/assets/images/circuits-100/gif/33-inverting-amp.gif)

**作用：** 按 −Rf/Rin 放大并反相，虚地为共模点。

**用途：** 求和、反相、电平变换。

**典型值：** Rin 10k，Rf 100k，增益 −10。

**注意：** 输入阻抗≈Rin。同相端要有匹配电阻到参考；单电源时虚地要偏置。

### 34. 仪表放大器

![仪表放大器原理图](/assets/images/circuits-100/svg/34-inst-amp.svg)

![仪表放大器工作示意](/assets/images/circuits-100/gif/34-inst-amp.gif)

**作用：** 高共模抑制地放大差分小信号。

**用途：** 电桥、分流器、工业差分传感器。

**典型值：** 增益电阻按手册，如 G=50–100。常见例子 INA828、AD623。

**注意：** 三运放或专用 INA。参考端要低阻抗；输入要有保护与偏置回路。

### 35. 带迟滞的比较器

![带迟滞的比较器原理图](/assets/images/circuits-100/svg/35-hysteresis-comp.svg)

![带迟滞的比较器工作示意](/assets/images/circuits-100/gif/35-hysteresis-comp.gif)

**作用：** 输入越过阈值时翻转，迟滞防止抖动。

**用途：** 过压/欠压检测、方波整形、过零比较。

**典型值：** 上拉 4.7k，正反馈 100k，分压 10k，迟滞数十 mV。

**注意：** 用比较器而非普通运放。开漏型要上拉；迟滞宽度按噪声和分辨率折中。

### 36. 施密特触发器

![施密特触发器原理图](/assets/images/circuits-100/svg/36-schmitt.svg)

![施密特触发器工作示意](/assets/images/circuits-100/gif/36-schmitt.gif)

**作用：** 输入按双阈值整形为干净高低电平。

**用途：** 慢沿信号、RC 振荡、按键去抖后级。

**典型值：** 74HC14，电源 3.3V 去耦 100nF。

**注意：** 门电路施密特阈值随电源变化。74HC14 常见；也可由比较器构成。

### 37. RC 低通滤波器

![RC 低通滤波器原理图](/assets/images/circuits-100/svg/37-rc-lpf.svg)

![RC 低通滤波器工作示意](/assets/images/circuits-100/gif/37-rc-lpf.gif)

**作用：** 衰减高于截止频率的成分。

**用途：** ADC 抗混叠、PWM 平滑、电源后级。

**典型值：** R 1k，C 100nF，fc≈1.6kHz。

**注意：** 一阶 −20dB/dec。源和负载阻抗会改变截止频率；运放缓冲可隔离负载。

### 38. RC 高通滤波器

![RC 高通滤波器原理图](/assets/images/circuits-100/svg/38-rc-hpf.svg)

![RC 高通滤波器工作示意](/assets/images/circuits-100/gif/38-rc-hpf.gif)

**作用：** 衰减低于截止频率的成分，隔离直流。

**用途：** 交流耦合、去直流、音频输入。

**典型值：** C 1µF，R 10k，fc≈16Hz。

**注意：** 后面要有偏置通路，否则运放输入会浮空。

### 39. 萨伦-基有源低通

![萨伦-基有源低通原理图](/assets/images/circuits-100/svg/39-sallen-key.svg)

![萨伦-基有源低通工作示意](/assets/images/circuits-100/gif/39-sallen-key.gif)

**作用：** 二阶低通，用运放得到更好的滚降。

**用途：** 音频、测量通道抗混叠。

**典型值：** R 10k/10k，C 10nF/10nF 附近，fc 约数 kHz，按系数微调。

**注意：** 运放带宽要远高于 fc。Q 值过高易振；单位增益型最常用。

### 40. 峰值检波器

![峰值检波器原理图](/assets/images/circuits-100/svg/40-peak-detector.svg)

![峰值检波器工作示意](/assets/images/circuits-100/gif/40-peak-detector.gif)

**作用：** 抓住并保持输入波形的峰值。

**用途：** 幅度检测、包络、浪涌监测。

**典型值：** 1N4148 或肖特基，C 10-100nF，Rbleed 100k-1M。

**注意：** 二极管压降可用精密整流或运放补偿。保持电容漏电决定掉落速度；要有复位或泄放电阻。

### 41. 精密整流器

![精密整流器原理图](/assets/images/circuits-100/svg/41-precision-rectifier.svg)

![精密整流器工作示意](/assets/images/circuits-100/gif/41-precision-rectifier.gif)

**作用：** 几乎无二极管压降的绝对值或半波整流。

**用途：** 小信号交流测量、有效值前级。

**典型值：** 1N4148，R 10k，运放 GBW 视信号频率选择。

**注意：** 运放转换速率和恢复要跟上频率。反馈环路在二极管开关时易振，注意补偿。

### 42. 积分器

![积分器原理图](/assets/images/circuits-100/svg/42-integrator.svg)

![积分器工作示意](/assets/images/circuits-100/gif/42-integrator.gif)

**作用：** 输出与输入对时间的积分成正比。

**用途：** 斜波发生、电荷积累、环路滤波。

**典型值：** R 10k，C 10nF，Rdc 1M。

**注意：** 实际要加并联电阻限制直流增益，否则失调会饱和。输入串联 R 决定时间常数。

### 43. 豪兰（Howland）电流源

![豪兰（Howland）电流源原理图](/assets/images/circuits-100/svg/43-howland.svg)

![豪兰（Howland）电流源工作示意](/assets/images/circuits-100/gif/43-howland.gif)

**作用：** 用运放把电压变成可驱动接地负载的电流。

**用途：** 激励电桥、给传感器注入电流。

**典型值：** R 10k 匹配，I = Vin/Rset。

**注意：** 四只电阻匹配决定输出阻抗。负载含容时可能不稳定。

### 44. 惠斯通电桥

![惠斯通电桥原理图](/assets/images/circuits-100/svg/44-wheatstone.svg)

![惠斯通电桥工作示意](/assets/images/circuits-100/gif/44-wheatstone.gif)

**作用：** 把电阻变化变成差分电压。

**用途：** 应变、压力、铂电阻、某些气体传感器。

**典型值：** 桥臂 350Ω 或 1k，激励 3.3V/5V。

**注意：** 激励要稳定。后续用仪表放大器；长线注意共模和 EMC。

### 45. NTC 分压测温

![NTC 分压测温原理图](/assets/images/circuits-100/svg/45-ntc-temp.svg)

![NTC 分压测温工作示意](/assets/images/circuits-100/gif/45-ntc-temp.gif)

**作用：** 热敏电阻与固定电阻分压，供 ADC 计算温度。

**用途：** 电池、MOS、镜头、环境温度。

**典型值：** NTC 10k@25C，Rref 10k，上拉到 3.3V，并联 100nF。

**注意：** 分压电阻靠近 NTC 中点以提高分辨率。查表或 Steinhart-Hart；注意自热。

### 46. 跨阻放大器（光电二极管）

![跨阻放大器（光电二极管）原理图](/assets/images/circuits-100/svg/46-tia.svg)

![跨阻放大器（光电二极管）工作示意](/assets/images/circuits-100/gif/46-tia.gif)

**作用：** 把光电流转换成电压。

**用途：** 光检测、简易通信、亮度传感。

**典型值：** Rf 100k-1M，Cf 0.5-2pF 或靠寄生，电源去耦。

**注意：** Rf 与 Cf 决定增益和带宽，防振。光电二极管偏置（光伏或光导）要明确；屏蔽与短走线。

### 47. 555 无稳态振荡

![555 无稳态振荡原理图](/assets/images/circuits-100/svg/47-555-astable.svg)

![555 无稳态振荡工作示意](/assets/images/circuits-100/gif/47-555-astable.gif)

**作用：** 产生方波，频率由 R 和 C 决定。

**用途：** 简单时钟、闪灯、蜂鸣器驱动、备用振荡。

**典型值：** RA 10k，RB 10k，C 100nF，约数 kHz。常见例子 NE555 / LMC555。

**注意：** 555 电流尖峰大，要就近去耦。CMOS 版更省电；占空比受充放电路径限制。

### 48. 模拟开关前端

![模拟开关前端原理图](/assets/images/circuits-100/svg/48-analog-mux.svg)

![模拟开关前端工作示意](/assets/images/circuits-100/gif/48-analog-mux.gif)

**作用：** 多路模拟信号分时进入 ADC 或运放。

**用途：** 多通道采样、传感器轮询。

**典型值：** 74HC4051 / DG408 类，电源 3.3V，控制口可加 100Ω。

**注意：** 导通电阻和电荷注入影响精度。切换后要给建立时间；信号范围不能超过 VDD。

### 49. 采样保持

![采样保持原理图](/assets/images/circuits-100/svg/49-sample-hold.svg)

![采样保持工作示意](/assets/images/circuits-100/gif/49-sample-hold.gif)

**作用：** 在保持阶段冻结模拟电压。

**用途：** 多通道同步采样、ADC 前级。

**典型值：** C 1nF C0G 或薄膜，开关 4066 或专用 S/H。

**注意：** 保持电容要低漏电。开关电荷注入造成台阶；运放偏流会倾斜。

### 50. 麦克风前置放大

![麦克风前置放大原理图](/assets/images/circuits-100/svg/50-mic-preamp.svg)

![麦克风前置放大工作示意](/assets/images/circuits-100/gif/50-mic-preamp.gif)

**作用：** 把驻极体或 MEMS 微弱信号放大到线路/ADC 电平。

**用途：** 对讲、记录仪、带拾音的设备。

**典型值：** 偏置 2.2k 到 3.3V，Cin 100nF-1µF，增益 20-40dB。

**注意：** 驻极体需要偏置电阻。单电源要虚地；注意增益、带宽和 PSRR，走线远离开关电源。

## 数字与时钟

### 51. RC 上电复位

![RC 上电复位原理图](/assets/images/circuits-100/svg/51-rc-por.svg)

![RC 上电复位工作示意](/assets/images/circuits-100/gif/51-rc-por.gif)

**作用：** 上电时用 RC 延迟把复位脚拉一段时间。

**用途：** 简单 MCU 复位，或作监督芯片的补充。

**典型值：** R 10k，C 100nF，上拉到 VCC，低有效复位。

**注意：** 阈值和时间随电源上升速度变化，不可靠场合请用专用 POR。可加二极管快速放电。

### 52. 皮尔斯晶体振荡

![皮尔斯晶体振荡原理图](/assets/images/circuits-100/svg/52-pierce-xtal.svg)

![皮尔斯晶体振荡工作示意](/assets/images/circuits-100/gif/52-pierce-xtal.gif)

**作用：** MCU 或时钟芯片与晶体、负载电容组成稳定时钟。

**用途：** MCU 主钟、USB 全速/高速所需精确时钟、RTC。

**典型值：** 12MHz / 12pF 晶体，CL1/CL2 18pF 左右，可选 1M 反馈、Rs 0-100Ω。

**注意：** CL 要匹配晶体负载电容（含寄生）。走线短、远离高速沿；USB 通常要 10-50ppm 量级。

### 53. RC 振荡器

![RC 振荡器原理图](/assets/images/circuits-100/svg/53-rc-osc.svg)

![RC 振荡器工作示意](/assets/images/circuits-100/gif/53-rc-osc.gif)

**作用：** 用电阻电容产生不十分精确的时钟。

**用途：** 低精度时序、施密特振荡、不需要晶体的场合。

**典型值：** R 10k，C 100pF-10nF，74HC14 或 MCU 内部 RC。

**注意：** 温度和电源影响大，不适合 USB 设备时钟或精确波特率。

### 54. 按键去抖（RC + 施密特）

![按键去抖（RC + 施密特）原理图](/assets/images/circuits-100/svg/54-debounce.svg)

![按键去抖（RC + 施密特）工作示意](/assets/images/circuits-100/gif/54-debounce.gif)

**作用：** 滤掉机械按键的抖动。

**用途：** 复位键、用户按键、拨码。

**典型值：** R 10k 上拉，C 100nF，再进 74HC14。

**注意：** 软件去抖也可，硬件适合复位或中断脚。注意上拉或下拉方向。

### 55. I2C 上拉 / 开漏

![I2C 上拉 / 开漏原理图](/assets/images/circuits-100/svg/55-i2c-pullup.svg)

![I2C 上拉 / 开漏工作示意](/assets/images/circuits-100/gif/55-i2c-pullup.gif)

**作用：** 给 SCL/SDA 提供高电平，器件只能把总线拉低。

**用途：** 所有 I2C 器件互连。

**典型值：** 3.3V 下 2.2k-4.7k；100kHz 可用 4.7k-10k。

**注意：** 上拉太弱则边沿慢，太强则灌电流不够。1MHz 要更强上拉和良好布线；总线电容是关键。

### 56. MOSFET 双向电平转换

![MOSFET 双向电平转换原理图](/assets/images/circuits-100/svg/56-mosfet-level-shift.svg)

![MOSFET 双向电平转换工作示意](/assets/images/circuits-100/gif/56-mosfet-level-shift.gif)

**作用：** 开漏总线在两个电压域之间双向转换。

**用途：** 3.3V MCU 与 5V I2C、1.8V 与 3.3V 传感器。

**典型值：** 2N7002 / BSS138，两侧 4.7k 或 10k。

**注意：** 栅极必须接低压侧。两侧都要上拉；不适合强推挽高速信号。

### 57. 单向电平转换

![单向电平转换原理图](/assets/images/circuits-100/svg/57-unidirectional-level.svg)

![单向电平转换工作示意](/assets/images/circuits-100/gif/57-unidirectional-level.gif)

**作用：** 把一边的推挽信号变到另一电压域。

**用途：** UART、SPI、复位、使能脚。

**典型值：** 降压 2.2k+3.3k，或 74LVC1T45 / TXS0102（若开漏）。

**注意：** 方向固定。降压可用电阻分压或 MOSFET，升压需缓冲或专用芯片；SPI 时钟注意边沿和阈值。

### 58. 开集电极 / 开漏驱动

![开集电极 / 开漏驱动原理图](/assets/images/circuits-100/svg/58-open-drain.svg)

![开集电极 / 开漏驱动工作示意](/assets/images/circuits-100/gif/58-open-drain.gif)

**作用：** 用晶体管把信号拉到地，高电平由外上拉或负载供电决定。

**用途：** LED、继电器预驱、线与、不同电压指示。

**典型值：** N-MOS 2N7002，上拉 1k-10k，栅极串联 100Ω-1k。

**注意：** 不要忘记续流或限流。集电极电压不得超过 Vceo；多设备线与时注意速度。

### 59. 推挽栅极驱动

![推挽栅极驱动原理图](/assets/images/circuits-100/svg/59-totem-pole-drive.svg)

![推挽栅极驱动工作示意](/assets/images/circuits-100/gif/59-totem-pole-drive.gif)

**作用：** 提供充放电电流以快速开关功率 MOS。

**用途：** Buck 同步管、电机半桥、大功率 LED 开关。

**典型值：** Rg 4.7-22Ω，推挽对 2N3904/3906 或专用驱动器。

**注意：** 栅极电阻抑制振铃。有时要分开充放电路径；注意米勒平台和自举（高边）。

### 60. 看门狗喂狗

![看门狗喂狗原理图](/assets/images/circuits-100/svg/60-watchdog.svg)

![看门狗喂狗工作示意](/assets/images/circuits-100/gif/60-watchdog.gif)

**作用：** 周期性触发看门狗，程序跑飞则复位。

**用途：** 长期运行的嵌入式系统。

**典型值：** WDI 经 100Ω 到 MCU，超时 1-2s。常见例子外部 WDT 或 MCU 内部 WDG。

**注意：** 不要只在中断里喂狗。硬件看门狗比软件可靠；窗口看门狗还要防止喂得过勤。

### 61. GPIO 驱动 LED

![GPIO 驱动 LED原理图](/assets/images/circuits-100/svg/61-gpio-led.svg)

![GPIO 驱动 LED工作示意](/assets/images/circuits-100/gif/61-gpio-led.gif)

**作用：** 用电阻限制电流点亮指示灯。

**用途：** 电源指示、状态灯、简单人机界面。

**典型值：** 3.3V + 红光 Vf 约 1.8V，R 1k，约 1.5mA。

**注意：** 计算 I=(Vio-Vf)/R。灌电流或拉电流不要超过引脚限额，多灯用晶体管。

### 62. 74xx 缓冲 / 收发器

![74xx 缓冲 / 收发器原理图](/assets/images/circuits-100/svg/62-bus-transceiver.svg)

![74xx 缓冲 / 收发器工作示意](/assets/images/circuits-100/gif/62-bus-transceiver.gif)

**作用：** 增强驱动、隔离总线或双向转接。

**用途：** 数据总线、长线、电平匹配（LVC 系列）。

**典型值：** 74LVC245 / 74HC125，0.1µF 去耦。

**注意：** 注意方向和使能时序。未用输入不能悬空；去耦靠近 VCC。

### 63. 移位寄存器

![移位寄存器原理图](/assets/images/circuits-100/svg/63-shift-register.svg)

![移位寄存器工作示意](/assets/images/circuits-100/gif/63-shift-register.gif)

**作用：** 用少量 GPIO 扩展出并行输出或并行输入。

**用途：** 数码管、大量 LED、面板指示。

**典型值：** 74HC595，SER/SRCLK/RCLK，输出可经电阻驱 LED。

**注意：** 注意移位时钟和锁存时序。级联要考虑建立时间；多灯同时亮时注意电源浪涌。

### 64. SWD / JTAG 上拉与复位

![SWD / JTAG 上拉与复位原理图](/assets/images/circuits-100/svg/64-swd-jtag.svg)

![SWD / JTAG 上拉与复位工作示意](/assets/images/circuits-100/gif/64-swd-jtag.gif)

**作用：** 调试口的偏置和复位，保证调试器可靠连接。

**用途：** 生产烧录、在线调试。

**典型值：** 10k 上拉或下拉，NRST 100nF，线路可选 22Ω。

**注意：** SWDIO 通常上拉，SWCLK 常下拉或按芯片手册。NRST 上拉加小电容；对外测试点注意 ESD。

### 65. 时钟扇出与串联端接

![时钟扇出与串联端接原理图](/assets/images/circuits-100/svg/65-clock-series-term.svg)

![时钟扇出与串联端接工作示意](/assets/images/circuits-100/gif/65-clock-series-term.gif)

**作用：** 减小反射，把时钟干净地送到一个或多个负载。

**用途：** SoC 到外设时钟、晶振缓冲后的 PCB 走线。

**典型值：** 22-33Ω 源端串联；或 74LVC1G17 扇出后再分别端接。

**注意：** 源端串联电阻靠近驱动器，阻值约 Z0 减去驱动器阻抗。多负载用专用扇出缓冲，不要随便星形长线。

## 接口与互连

### 66. UART TTL 互连

![UART TTL 互连原理图](/assets/images/circuits-100/svg/66-uart-ttl.svg)

![UART TTL 互连工作示意](/assets/images/circuits-100/gif/66-uart-ttl.gif)

**作用：** 异步串口按 TTL/CMOS 电平直接相连。

**用途：** MCU 调试、模组、USB-UART 中 MCU 一侧。

**典型值：** 3.3V，22-100Ω 串联，GND 必须共接。

**注意：** TX/RX 交叉，必须共地。电压域不同要电平转换；可加串联电阻和 ESD。

### 67. USB-UART 转接（CDC）

![USB-UART 转接（CDC）原理图](/assets/images/circuits-100/svg/67-usb-uart.svg)

![USB-UART 转接（CDC）工作示意](/assets/images/circuits-100/gif/67-usb-uart.gif)

**作用：** 把 USB 转成 MCU 可用的 UART，电脑侧呈现为虚拟串口。

**用途：** 调试控制台、固件下载、配置口。

**典型值：** 常见例子 CH340N / CP2102，VBUS 去耦 10µF+100nF，D+ D- 可串 22Ω。

**注意：** 按芯片手册接晶振或内部时钟。D+/D- 走差分并加 ESD；TX/RX 与 MCU 交叉。

### 68. RS-232 收发器

![RS-232 收发器原理图](/assets/images/circuits-100/svg/68-rs232.svg)

![RS-232 收发器工作示意](/assets/images/circuits-100/gif/68-rs232.gif)

**作用：** 在 TTL 与正负 12V 级 RS-232 电平之间转换。

**用途：** 工控、旧设备、调试控制台。

**典型值：** MAX3232，4 颗 0.1µF 电荷泵电容，VCC 3.3V。

**注意：** 电荷泵电容按手册。电缆很长时注意 ESD 和浪涌；不要与 TTL 直接互插。

### 69. RS-485 收发（终端与失效保护）

![RS-485 收发（终端与失效保护）原理图](/assets/images/circuits-100/svg/69-rs485.svg)

![RS-485 收发（终端与失效保护）工作示意](/assets/images/circuits-100/gif/69-rs485.gif)

**作用：** 差分半双工远距离串行总线。

**用途：** 工控总线、多机通信、云台或灯光控制。

**典型值：** 120Ω 终端，4.7k-10k 失效保护。常见例子 MAX485 / SN65HVD72。

**注意：** A/B 终端 120Ω 只放在总线两端。失效保护：A 上拉、B 下拉。DE/RE 控制收发；加 TVS。

### 70. I2C EEPROM 接法

![I2C EEPROM 接法原理图](/assets/images/circuits-100/svg/70-i2c-eeprom.svg)

![I2C EEPROM 接法工作示意](/assets/images/circuits-100/gif/70-i2c-eeprom.gif)

**作用：** 非易失存储，挂在 I2C 总线上。

**用途：** 配置、校准、序列号、EDID 一类数据。

**典型值：** 24C02/24C64，4.7k 上拉，100nF 去耦。

**注意：** 地址脚 A0-A2 接死。WP 要有确定电平；上拉共享；写周期时不要掉电。

### 71. SPI Flash 接法

![SPI Flash 接法原理图](/assets/images/circuits-100/svg/71-spi-flash.svg)

![SPI Flash 接法工作示意](/assets/images/circuits-100/gif/71-spi-flash.gif)

**作用：** 高速非易失存储，用于固件、资源、文件系统。

**用途：** MCU 外部 Flash、启动介质。

**典型值：** W25Q16/W25Q64，3.3V，100nF+1µF，WP/HOLD 10k 上拉。

**注意：** CLK/MOSI/MISO/CS 尽量短。WP、HOLD 上拉；CLK 可串 22Ω；去耦靠近 VCC。

### 72. USB 2.0 设备口

![USB 2.0 设备口原理图](/assets/images/circuits-100/svg/72-usb2-device.svg)

![USB 2.0 设备口工作示意](/assets/images/circuits-100/gif/72-usb2-device.gif)

**作用：** 设备侧 USB 连接：供电、差分数据、枚举上拉与 ESD。

**用途：** UVC 摄像头、CDC 设备、自定义 USB 外设。

**典型值：** 22Ω ×2，ESD USBLC6-2，VBUS PPTC+TVS+10µF，D+ 上拉 1.5k。

**注意：** 全速 D+ 接 1.5k 到 3.3V（很多 PHY 内部已做）。系列 22Ω；ESD 靠近插座；高速时钟精度要够。

### 73. USB-C CC Rp/Rd

![USB-C CC Rp/Rd原理图](/assets/images/circuits-100/svg/73-usbc-cc.svg)

![USB-C CC Rp/Rd工作示意](/assets/images/circuits-100/gif/73-usbc-cc.gif)

**作用：** 通过 CC 脚声明角色和默认电流，完成插入检测。

**用途：** Type-C 设备（UFP）或主机（DFP）供电与识别。

**典型值：** Rd 5.1k（UFP）；Rp 56k（默认 USB2.0 电流）、22k（1.5A）、10k（3A）。

**注意：** UFP 用 Rd 5.1k 到地。DFP 用 Rp 到 3.3V/5V，阻值表示电流能力。双 CC 都要处理旋转；不要只接一边。

### 74. CAN 收发器与终端

![CAN 收发器与终端原理图](/assets/images/circuits-100/svg/74-can.svg)

![CAN 收发器与终端工作示意](/assets/images/circuits-100/gif/74-can.gif)

**作用：** 把控制器的 TXD/RXD 变成 CANH/CANL 差分总线。

**用途：** 汽车、CarPlay 相关车身网络、工业 CAN。

**典型值：** TJA1051 / SN65HVD230，120Ω，PESD1CAN 类，5V 或 3.3V。

**注意：** 终端 120Ω 在总线两端。可用 60+60 分压终端并电容到地；加 TVS 与可选 CMC。

### 75. LIN 收发器

![LIN 收发器原理图](/assets/images/circuits-100/svg/75-lin.svg)

![LIN 收发器工作示意](/assets/images/circuits-100/gif/75-lin.gif)

**作用：** 单总线车载串行接口，主节点提供上拉。

**用途：** 车身控制、简单执行器、方向盘按键一类。

**典型值：** TJA1020 类，主 1k，TVS 24V 级，VS 与 12V 输入防护一起考虑。

**注意：** 主节点 1k 上拉到 VS，从节点通常 30k。LIN 脚加 TVS；波特率常用 19.2kbps。

### 76. I2S 与音频编解码

![I2S 与音频编解码原理图](/assets/images/circuits-100/svg/76-i2s-codec.svg)

![I2S 与音频编解码工作示意](/assets/images/circuits-100/gif/76-i2s-codec.gif)

**作用：** 数字音频进出 codec。

**用途：** 对讲、提示音、记录。

**典型值：** 常见例子 WM8960 / ES8311，MCLK 12.288MHz 一类，去耦按手册。

**注意：** MCLK/BCLK/LRCK/SD 尽量短并参照地。主从角色要一致；模拟与数字地在一点汇；codec 模拟电源要干净。

### 77. 1-Wire 总线

![1-Wire 总线原理图](/assets/images/circuits-100/svg/77-one-wire.svg)

![1-Wire 总线工作示意](/assets/images/circuits-100/gif/77-one-wire.gif)

**作用：** 单线（加地）半双工，上拉开漏通信。

**用途：** DS18B20 温度、认证芯片。

**典型值：** 4.7k 上拉到 3.3V/5V。常见例子 DS18B20。

**注意：** 寄生供电时可能需要强上拉。电缆电容限制长度和器件数；时序对上拉电阻敏感。

### 78. microSD 接口

![microSD 接口原理图](/assets/images/circuits-100/svg/78-microsd.svg)

![microSD 接口工作示意](/assets/images/circuits-100/gif/78-microsd.gif)

**作用：** 把 SD 卡接到 MCU/SoC 的 SDIO 或 SPI。

**用途：** 录像、日志、固件。

**典型值：** 10k 上拉（视模式），10µF+100nF，CLK 串 22Ω。

**注意：** VDD 去耦靠近卡座。CMD/D/CLK 串 22-33Ω；注意 3.3V 与 1.8V 切换（UHS）；加 ESD。

### 79. 以太网网络变压器（10/100）

![以太网网络变压器（10/100）原理图](/assets/images/circuits-100/svg/79-ethernet-magnetics.svg)

![以太网网络变压器（10/100）工作示意](/assets/images/circuits-100/gif/79-ethernet-magnetics.gif)

**作用：** 隔离并耦合 PHY 与 RJ45，抑制共模。

**用途：** 有线网口。CDC ECM 等协议最终也常落到 10/100 口，本图给出磁件接法。

**典型值：** 1:1 磁件，中心抽头 49.9Ω+100nF 到地（视 PHY），Bob Smith 75Ω + 2kV 电容。

**注意：** 中心抽头偏置按 PHY。Bob Smith 终端 75Ω 加高压电容到机壳；差分等长；不要破坏隔离。

### 80. RMII / 以太网 PHY 与 MAC

![RMII / 以太网 PHY 与 MAC原理图](/assets/images/circuits-100/svg/80-rmii.svg)

![RMII / 以太网 PHY 与 MAC工作示意](/assets/images/circuits-100/gif/80-rmii.gif)

**作用：** MAC 与 PHY 之间的时钟和数据连接。

**用途：** SoC 上网口。

**典型值：** 50MHz，MDIO 1.5k-4.7k 上拉，复位 RC 或 GPIO。

**注意：** REF_CLK 50MHz 走线要短或按源端端接。MDC/MDIO 上拉；复位释放时序；模拟电源去耦。

### 81. PWM 舵机驱动

![PWM 舵机驱动原理图](/assets/images/circuits-100/svg/81-pwm-servo.svg)

![PWM 舵机驱动工作示意](/assets/images/circuits-100/gif/81-pwm-servo.gif)

**作用：** 用 50Hz 左右 PWM 脉宽控制舵机角度。

**用途：** 云台、简单执行机构。

**典型值：** 50Hz，1.5ms 中位，信号串 100-330Ω。

**注意：** 舵机电源与 MCU 地共地，但电源要能供启动电流。信号 3.3V 通常可用；脉宽约 1-2ms。

### 82. MOSFET 半桥

![MOSFET 半桥原理图](/assets/images/circuits-100/svg/82-half-bridge.svg)

![MOSFET 半桥工作示意](/assets/images/circuits-100/gif/82-half-bridge.gif)

**作用：** 在两个开关之间产生对地的驱动电压，可做电机或同步整流的一臂。

**用途：** 直流电机单向/制动、同步 Buck 一臂、逆变器一桥臂。

**典型值：** N-MOS 乘 2，自举二极管 + 100nF，死区按手册，Rg 4.7-22Ω。

**注意：** 死区防止直通。高边需要自举或隔离驱动；续流路径与布局关键。

### 83. H 桥电机驱动

![H 桥电机驱动原理图](/assets/images/circuits-100/svg/83-h-bridge.svg)

![H 桥电机驱动工作示意](/assets/images/circuits-100/gif/83-h-bridge.gif)

**作用：** 四开关实现直流电机正反转和制动。

**用途：** 小型直流电机、云台、滑台。

**典型值：** 常见例子 DRV8833 / TB6612，或四个 MOSFET。

**注意：** 禁止上下直通。可加 TVS 或电容吸收；电机电源与逻辑电源分开去耦。

### 84. USB 高速 PHY 外围

![USB 高速 PHY 外围原理图](/assets/images/circuits-100/svg/84-usb-hs-phy.svg)

![USB 高速 PHY 外围工作示意](/assets/images/circuits-100/gif/84-usb-hs-phy.gif)

**作用：** 高速 USB 设备 PHY 的电源、晶体、差分和 ESD 接法。CDC ECM 等协议在此物理层之上。

**用途：** UVC 高带宽摄像头、USB 网卡、高速外设。

**典型值：** 晶体 12/24MHz + 负载电容，USBLC6-2，AVDD 磁珠+电容。

**注意：** 时钟精度和抖动关键（常见 12/24/26MHz，ppm 要满足 PHY）。AVDD/DVDD 分开去耦；DP/DM 等长并加低电容 ESD。

### 85. CVBS 模拟视频输入

![CVBS 模拟视频输入原理图](/assets/images/circuits-100/svg/85-cvbs.svg)

![CVBS 模拟视频输入工作示意](/assets/images/circuits-100/gif/85-cvbs.gif)

**作用：** 75Ω 端接并交流耦合单端视频。

**用途：** 模拟摄像头、测试监视、CVBS 解码芯片输入。

**典型值：** 75Ω 端接，100nF 耦合（若需要），ESD 低电容器件。

**注意：** 端接 75Ω 要靠近输入。钳位或交流耦合按解码器；加低电容 ESD，远离数字噪声。

## 驱动与传感

### 86. LED 恒流驱动

![LED 恒流驱动原理图](/assets/images/circuits-100/svg/86-led-cc.svg)

![LED 恒流驱动工作示意](/assets/images/circuits-100/gif/86-led-cc.gif)

**作用：** 以恒定电流点亮 LED，亮度稳定。

**用途：** 指示灯串、红外补光、简单照明。

**典型值：** 线性：NMOS + 检流 1Ω + 运放设 20-100mA；或专用 LED 驱动。

**注意：** 线性恒流发热大。开关恒流要注意电感电流和 EMI；核算 LED 正向压降余量。

### 87. MOSFET PWM 调光

![MOSFET PWM 调光原理图](/assets/images/circuits-100/svg/87-pwm-dim.svg)

![MOSFET PWM 调光工作示意](/assets/images/circuits-100/gif/87-pwm-dim.gif)

**作用：** 用 PWM 开关 LED 电流以调节平均亮度。

**用途：** 背光、补光灯、状态灯大电流。

**典型值：** N-MOS 低边，栅极 100Ω，PWM 1kHz，LED 串加限流或恒流源。

**注意：** 频率通常 100Hz 到数 kHz 以避闪烁。MOS 靠近 LED，续流路径要完整。

### 88. 继电器 + 续流

![继电器 + 续流原理图](/assets/images/circuits-100/svg/88-relay.svg)

![继电器 + 续流工作示意](/assets/images/circuits-100/gif/88-relay.gif)

**作用：** 用低电压 GPIO（经晶体管）控制机械继电器触点。

**用途：** 交流负载、隔离开关、汽车负载。

**典型值：** 线圈 5V/12V，驱动 2N7002/SS8050，1N4148 续流，栅极电阻 1k。

**注意：** 线圈必须并联续流二极管。触点按交流/直流容量选，直流熄弧更难。

### 89. 电磁阀 / 螺线管驱动

![电磁阀 / 螺线管驱动原理图](/assets/images/circuits-100/svg/89-solenoid.svg)

![电磁阀 / 螺线管驱动工作示意](/assets/images/circuits-100/gif/89-solenoid.gif)

**作用：** 给线圈通断电流以产生机械动作。

**用途：** 锁、阀、推杆。

**典型值：** 低边 N-MOS，续流肖特基或 UF4007，可选并联 TVS。

**注意：** 与继电器同样要续流。电流大时用 MOS 并注意发热和供电跌落；快速关断用 TVS 提高电压。

### 90. 压电蜂鸣器驱动

![压电蜂鸣器驱动原理图](/assets/images/circuits-100/svg/90-piezo-buzzer.svg)

![压电蜂鸣器驱动工作示意](/assets/images/circuits-100/gif/90-piezo-buzzer.gif)

**作用：** 用方波驱动压电片发声。

**用途：** 提示音、报警。

**典型值：** 2kHz 方波，推挽或 N-MOS + 100Ω，可选并联电阻泄放。

**注意：** 压电呈容性，驱动器要能充放电。有源蜂鸣器只需直流通断；可加推挽提高音量。

### 91. 直流风扇与转速反馈

![直流风扇与转速反馈原理图](/assets/images/circuits-100/svg/91-dc-fan.svg)

![直流风扇与转速反馈工作示意](/assets/images/circuits-100/gif/91-dc-fan.gif)

**作用：** 给风扇供电或调速，并读取 FG 或 PWM 反馈。

**用途：** 散热风扇、设备温控。

**典型值：** 12V 供电，100nF+电解，FG 上拉 10k 到 3.3V，PWM 10kHz 级。

**注意：** 电源加去耦和 TVS。FG 开集电极需上拉；PWM 调速线电平按风扇手册（常见 3.3/5V）。

### 92. 步进电机（双极）驱动

![步进电机（双极）驱动原理图](/assets/images/circuits-100/svg/92-stepper.svg)

![步进电机（双极）驱动工作示意](/assets/images/circuits-100/gif/92-stepper.gif)

**作用：** 两相线圈按序通电使电机步进。

**用途：** 云台、调焦、精密位移。

**典型值：** 常见例子 A4988 / DRV8825，Vs 12V，Vref 设定电流。

**注意：** 实际多用步进驱动芯片做电流斩波。续流和电流设定电阻关键；与 MCU 用 STEP/DIR 连接。

### 93. 霍尔传感器接法

![霍尔传感器接法原理图](/assets/images/circuits-100/svg/93-hall.svg)

![霍尔传感器接法工作示意](/assets/images/circuits-100/gif/93-hall.gif)

**作用：** 检测磁场或磁钢位置，输出数字或模拟信号。

**用途：** 盖子检测、转速、无刷换向。

**典型值：** 49E 模拟或 3144 / AH180 数字，100nF 去耦，开漏 10k 上拉。

**注意：** 数字霍尔常开漏，要上拉。靠近磁钢、远离强干扰；电源去耦。

### 94. 热释电（PIR）探头

![热释电（PIR）探头原理图](/assets/images/circuits-100/svg/94-pir.svg)

![热释电（PIR）探头工作示意](/assets/images/circuits-100/gif/94-pir.gif)

**作用：** 检测人体红外变化，输出报警电平。

**用途：** 人体感应灯、安防。

**典型值：** 模块 VCC 3.3/5V，100nF，OUT 到 GPIO，可选 10k 下拉。

**注意：** 模块常已含放大器。本身怕风和热源；电源要干净；输出可能是 3.3V 逻辑。

### 95. 检流放大器 + 分流器

![检流放大器 + 分流器原理图](/assets/images/circuits-100/svg/95-current-amp.svg)

![检流放大器 + 分流器工作示意](/assets/images/circuits-100/gif/95-current-amp.gif)

**作用：** 把分流器微伏到毫伏级压差放大到 ADC 范围。

**用途：** 精确电流监测、过流比较。

**典型值：** 5mΩ-50mΩ，INA180 增益 20，3.3V 供电，输出 RC 100Ω+1nF。

**注意：** 开尔文取样。增益与最大电流使输出不饱和；注意共模电压是否在放大器范围内。

### 96. 窗口电压监测

![窗口电压监测原理图](/assets/images/circuits-100/svg/96-window-monitor.svg)

![窗口电压监测工作示意](/assets/images/circuits-100/gif/96-window-monitor.gif)

**作用：** 电压落在上下限之外时告警或复位。

**用途：** 电池窗口、电源合格检测。

**典型值：** 分压到两个阈值，上拉 10k。常见例子双比较器或窗口监督 IC。

**注意：** 两个比较器或专用窗口监督芯片。要有迟滞；输出线与可开漏。

### 97. 温湿度数字传感器

![温湿度数字传感器原理图](/assets/images/circuits-100/svg/97-th-sensor.svg)

![温湿度数字传感器工作示意](/assets/images/circuits-100/gif/97-th-sensor.gif)

**作用：** I2C（或单总线）读取温度和湿度。

**用途：** 环境监测、镜头防雾、机箱温湿度。

**典型值：** 常见例子 SHT30 / AHT20，4.7k 上拉，100nF 去耦。

**注意：** 传感器附近不要有发热大器件。壳体开孔；I2C 上拉和地址脚；测量时注意自热。

### 98. 加速度计 I2C 接法

![加速度计 I2C 接法原理图](/assets/images/circuits-100/svg/98-accel-i2c.svg)

![加速度计 I2C 接法工作示意](/assets/images/circuits-100/gif/98-accel-i2c.gif)

**作用：** 读取三轴加速度，用于姿态或振动。

**用途：** 跌落检测、防抖、姿态粗测。

**典型值：** 常见例子 MPU6050 / LIS3DH，3.3V，100nF，4.7k 上拉，可选 INT 到 GPIO。

**注意：** 去耦靠近芯片。INT 脚按需要接；量程和滤波在寄存器里设；安装方向要定义好。

### 99. 光耦隔离

![光耦隔离原理图](/assets/images/circuits-100/svg/99-optocoupler.svg)

![光耦隔离工作示意](/assets/images/circuits-100/gif/99-optocoupler.gif)

**作用：** 用光把两边信号隔离，切断地环路。

**用途：** 开关量输入、隔离 UART 预驱、继电器反馈、强电检测。

**典型值：** PC817 直流，输入 1k 限流；高速用 6N137，输出 4.7k 上拉。

**注意：** 注意 CTR 和速度。输入要限流；输出开集电极要上拉；隔离距离和隔离电源配套。

### 100. 隔离电源模块接法

![隔离电源模块接法原理图](/assets/images/circuits-100/svg/100-isolated-dcdc.svg)

![隔离电源模块接法工作示意](/assets/images/circuits-100/gif/100-isolated-dcdc.gif)

**作用：** 为隔离侧提供独立电源，并处理好隔离电容和返回路径。

**用途：** 隔离 CAN/RS-485、光耦后级、工业接口。

**典型值：** 常见例子 5V-5V 1W 模块，Cin 10µF，Cout 10µF，可选 100pF-1nF 高压 Y 电容跨地。

**注意：** 原副边地不要在别处短路。可加 Y 电容跨隔离屏障改善 EMI（注意隔离耐压）；输入输出都要去耦。
