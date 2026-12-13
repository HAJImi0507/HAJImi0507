<img src="./assets/bench.png" width="100%" alt="HAJImi0507 · 嵌入式系统与 AI Agent，一只三花猫趴在示波器上">

我在做帮人调板子的 AI 工具。遇到故障时，**下一步测哪里？为什么测？测完能排除什么？**

### <img src="./assets/board.png" width="24" alt=""> [Board Agent](https://github.com/HAJImi0507/jlceda-board-agent) · 首板故障诊断

新板子上电异常时，Board Agent 会对照嘉立创 EDA 工程、实测波形和固件配置，逐项核对焊盘、走线和信号。诊断报告会标明哪些判断已有证据，哪些还要补测。

> 在 TPS54331 电源排查示例里，第一轮缺少使能引脚（EN）的电压读数，助手建议先测这个点。补上读数后，它把排查范围缩小到了使能支路。

[快速上手](https://github.com/HAJImi0507/jlceda-board-agent/blob/main/docs/USER_GUIDE.md#一快速启动1-分钟跑起来)　·　[离线复现电源排查案例 →](https://github.com/HAJImi0507/jlceda-board-agent/blob/main/docs/USER_GUIDE.md#案例-atps54331-供电使能排查)
