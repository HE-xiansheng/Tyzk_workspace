# 调研记录

## 模块和 USB 模式

主机枚举到 `0955:7323 NVIDIA Corp. APX`。该 ID 对应处于强制恢复模式的 Orin NX 16GB 模块 `P3767-0000`。NVIDIA 参考载板的 USB-C 在系统启用 USB 设备模式后可提供虚拟网卡，默认 Jetson IP 为 `192.168.55.1`。 [NVIDIA 恢复模式说明](https://docs.nvidia.com/jetson/archives/r36.4.4/DeveloperGuide/IN/QuickStart.html#to-determine-whether-the-developer-kit-is-in-force-recovery-mode) · [NVIDIA USB 设备模式说明](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/hardware_layout.html#usb-c-port-mark-4)

## 载板识别

用户照片中的布局与微雪 `JETSON-ORIN-IO-BASE` 标准 DP 版高度吻合。共同特征包括 DC 电源口旁的银色显示口外壳、两组叠层 USB-A、单 RJ45、右侧 USB-C、RJ45 上方的 `J15 POE`、彩色 40 针排针和两个 CSI 接口。厂商的 HDMI 版近照使用形状不同的显示口外壳。当前照片的核心模组遮住了型号及修订号丝印，变体可再用显示口正面外形或采购标签确认。 [微雪载板比较](https://www.waveshare.com/product/ai/boards-kits/jetson-orin-io-base.htm) · [微雪标准版实物图](https://www.waveshare.net/photo/development-board/JETSON-ORIN-IO-BASE/JETSON-ORIN-IO-BASE-4.jpg) · [微雪 HDMI 版实物图](https://www.waveshare.net/photo/development-board/JETSON-ORIN-IO-BASE-H/JETSON-ORIN-IO-BASE-H-2.jpg)

厂商标准版实物图还标出了板上边缘的 `UART TXD`、`UART RXD` 和 `GND`，可用于下一阶段的启动日志诊断。接线前根据型号和修订确认电平与引脚。
