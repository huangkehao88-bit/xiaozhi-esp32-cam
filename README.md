# 小智 ESP32-S3 CAM 开发板

![扩展板](./hardware/board-overview.jpg)

一块带摄像头的 ESP32-S3 AI 语音开发板，2.0 寸屏，跑小智。这个仓库是它的完整资料归档：源码、固件、原理图、接线图、烧录与配网文档，都按用途整理好了。

## 小智是什么

小智（xiaozhi-esp32）是虾哥开源的一个 ESP32 语音交互项目。设备端做离线语音唤醒和音频处理，把语音送到云端大模型（Qwen、DeepSeek 等），拿回语音回答和屏幕表情；再通过 MCP 协议反过来控制现实里的东西——灯、电机、GPIO、智能家居。

它的定位是一个"语音入口"，重点不在识别率，而在于把大模型的能力落到一块几十块钱的板子上。

![通过 MCP 控制万物](./firmware/xiaozhi-esp32-2.5.2/docs/mcp-based-graph.jpg)

## 上游已经实现的功能

- 离线语音唤醒，唤醒词可以自己定
- 两种通信方式：WebSocket，以及 MQTT + UDP
- Opus 音频流，支持流式"识别—大模型—合成"，也支持 Realtime 端到端语音模型
- 声纹识别，能分辨当前说话的是谁
- LCD / OLED 表情与情绪呈现，38 种界面语言
- 摄像头视觉输入（这块板就是带这个的）
- 电量显示与电源管理
- 设备端 MCP：音量、灯光、电机、GPIO
- 云端 MCP：智能家居、电脑桌面操作、知识搜索
- 自定义唤醒词、字体、表情、聊天背景
- 支持 ESP32 全系列，包括 C3、C5、C6、S3、P4

## 这块板

![尺寸图](./hardware/board-dimensions.png)

ESP32-S3 主控，板载摄像头，2.0 寸 IPS 屏（240×320，ST7789 驱动）。板上有 CH341 串口芯片，所以要先装驱动才能烧录。原理图在 [schematic-esp32s3-cam-v2.pdf](./hardware/schematic-esp32s3-cam-v2.pdf)。

面包板 DIY 版本的引脚和接线：

![引脚图](./hardware/pinout-breadboard.png)

![接线图一](./hardware/wiring-breadboard-1.jpg)

![接线图二](./hardware/wiring-breadboard-2.jpg)

## 仓库内容

`firmware/xiaozhi-esp32-2.5.2` —— 固件源码，2.5.2 版，带 CAM 板级支持。板级适配在 main/boards 下，面包板 DIY 版对应 bread-compact-wifi-s3cam。上游的中文文档也在里面，README_zh.md 是完整的功能与开发说明，docs 目录有自定义开发板、MCP 协议、MQTT+UDP、WebSocket 几份文档。

`releases/cam-2.0inch` —— 扩展板套餐的七个固件，2.0 寸屏。

`releases/breadboard-1.54inch` —— 面包板 DIY 版的四个固件，1.54 寸屏。

`hardware` —— 尺寸图、实物图、原理图、引脚图、接线图。

`docs` —— 配网说明、烧录步骤、二次开发参数、烧录接口说明。

`media` —— 三个视频：聊天演示、套件安装、烧录操作。

## 烧录

先装 CH341 驱动（资料包里的 CH341SER.EXE），再用乐鑫的 flash_download_tool 烧 bin 文件。

板子上有两个 Type-C 接口，都能烧，只是软件里选的串口不一样：

![两个接口](./docs/flash-interface.png)

烧录软件里的参数按这样设：

![烧录画面](./docs/flash-steps.png)

烧完第一次开机要配网，步骤在 [wifi-setup.docx](./docs/wifi-setup.docx)。配网时板子会开热点，手机连上去填 Wi-Fi 密码就行。

## 固件怎么挑

文件名里几个字段对应硬件批次：240x320 和 240x240 是屏分辨率，3660 与 3660N 是屏幕型号，226 和 252 是驱动 IC，DL 与 NODL 是显示方向。

扩展板用 cam-2.0inch 里那七个，面包板 DIY 版用 breadboard-1.54inch 里那四个。刷错不会烧坏板子，表现是黑屏或者画面倒过来，换一个再刷就行。

## 编译源码

进 `firmware/xiaozhi-esp32-2.5.2` 目录：

`idf.py set-target esp32s3`

`idf.py menuconfig`，板型选 bread-compact-wifi-s3cam 或对应的 CAM 板

`idf.py build flash monitor`

源码里没有带 build 和 managed_components，第一次编译 idf.py 会自己拉乐鑫依赖，大概 700 MB，等几分钟，之后有缓存就快了。厂商调好的 sdkconfig 和 dependencies.lock 都随仓库带上了，直接编译出来的固件功能和出厂一致。

上游目前要求 ESP-IDF v6.0.1 及以上，不再支持 5.x。

## 视频

`media/demo-chat.mp4` 是这块板实际聊天的效果，带摄像头画面。

`media/assembly.mp4` 是套件怎么装。

`media/flashing-guide.mp4` 是从零烧录的完整操作。

## 来源与许可

固件源码基于开源项目 [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)，MIT 许可，版权归原作者虾哥。CAM 板级的适配代码和这几个固件由开发板厂商提供。硬件资料同样来自厂商。

这个仓库做的是归档和整理——把 2.2 GB 的原始资料包拆开、去掉构建产物和安装程序、按用途重新组织，方便自己以后查，也方便拿到同一块板的人直接上手。不是我写的项目。

原厂资料包里的烧录工具、CH341 驱动、完整 440 MB 源码压缩包都留在本地没有上传，它们在 GitHub 上没有版本管理价值，需要时可以直接用原包。
