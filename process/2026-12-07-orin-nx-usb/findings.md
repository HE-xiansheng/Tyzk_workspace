# 调研记录

## 模块和 USB 模式

主机枚举到 `0955:7323 NVIDIA Corp. APX`。该 ID 对应处于强制恢复模式的 Orin NX 16GB 模块 `P3767-0000`。NVIDIA 参考载板的 USB-C 在系统启用 USB 设备模式后可提供虚拟网卡，默认 Jetson IP 为 `192.168.55.1`。 [NVIDIA 恢复模式说明](https://docs.nvidia.com/jetson/archives/r36.4.4/DeveloperGuide/IN/QuickStart.html#to-determine-whether-the-developer-kit-is-in-force-recovery-mode) · [NVIDIA USB 设备模式说明](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/hardware_layout.html#usb-c-port-mark-4)

## 载板识别

用户照片中的布局与微雪 `JETSON-ORIN-IO-BASE` 标准 DP 版高度吻合。共同特征包括 DC 电源口旁的银色显示口外壳、两组叠层 USB-A、单 RJ45、右侧 USB-C、RJ45 上方的 `J15 POE`、彩色 40 针排针和两个 CSI 接口。厂商的 HDMI 版近照使用形状不同的显示口外壳。当前照片的核心模组遮住了型号及修订号丝印，变体可再用显示口正面外形或采购标签确认。 [微雪载板比较](https://www.waveshare.com/product/ai/boards-kits/jetson-orin-io-base.htm) · [微雪标准版实物图](https://www.waveshare.net/photo/development-board/JETSON-ORIN-IO-BASE/JETSON-ORIN-IO-BASE-4.jpg) · [微雪 HDMI 版实物图](https://www.waveshare.net/photo/development-board/JETSON-ORIN-IO-BASE-H/JETSON-ORIN-IO-BASE-H-2.jpg)

厂商标准版实物图还标出了板上边缘的 `UART TXD`、`UART RXD` 和 `GND`，可用于下一阶段的启动日志诊断。接线前根据型号和修订确认电平与引脚。

## 确认型号后的恢复资料

用户确认实机使用 DP 接口，并提供与微雪标准版一致的参考图。图中丝印为 `Ver4.1`，实机修订号仍以实板标识为准。调试串口位于参考图上沿的横排针，接收日志使用 `UART TXD` 和 `GND`。微雪以 Jetson Linux 36.4.3 及 `jetson-orin-nano-devkit-super` 为 JetPack 6.2 示例，该版本支持用 Ubuntu 20.04 主机准备。NVIDIA 的 `--initrd` 选项可用于启动临时环境检查根文件系统。 [微雪载板说明](https://www.waveshare.net/wiki/JETSON-ORIN-IO-BASE) · [NVIDIA initrd 说明](https://docs.nvidia.com/jetson/archives/r36.4.4/DeveloperGuide/SD/FlashingSupport.html#cloning-rootfs-with-initrd)
