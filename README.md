<img src="./assets/bench.png" width="100%" alt="HAJImi0507 · 嵌入式系统与 AI Agent，一只三花猫趴在示波器上">

我在做帮人调板子的 AI 工具。遇到故障时，**下一步测哪里？为什么测？测完能排除什么？**

### <img src="./assets/board.png" width="24" alt=""> [Board Agent](https://github.com/HAJImi0507/jlceda-board-agent) · 首板故障诊断

新板子上电异常时，Board Agent 会对照嘉立创 EDA 工程、实测波形和固件配置，逐项核对焊盘、走线和信号。诊断报告会标明哪些判断已有证据，哪些还要补测。

[打开操作手册 →](https://github.com/HAJImi0507/jlceda-board-agent/blob/main/docs/USER_GUIDE.md)

### <img src="./assets/sensor.png" width="24" alt=""> [STM32 I²C 联调助手](https://github.com/HAJImi0507/stm32-i2c-debug-agent)

STM32 读不到 BME280，是地址写错了，还是总线没有应答？联调助手会对照网表、C 固件和串口读数来排查。手边没有开发板，也可以用四组模拟串口记录回放诊断过程。

[试试无硬件回放 →](https://github.com/HAJImi0507/stm32-i2c-debug-agent#无硬件回放)
