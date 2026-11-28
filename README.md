# 小智 ESP32-S3 CAM 开发板资料与固件

手上这块 ESP32-S3 CAM 开发板的配套资料整理。

原厂给的是一个 2.2 GB 的压缩包，解开来一万五千多个文件，绝大部分是编译产物、乐鑫依赖组件、烧录工具和演示视频，原样扔进 Git 既推不上去也没法用。这里做了取舍：源码剔掉构建产物只留有效部分，固件和文档按用途分开放。

## 目录

`firmware/xiaozhi-esp32-2.5.2` —— 小智 AI 语音助手固件源码，2.5.2 版，带 CAM 板级支持。板级配置在 main/boards 下，面包板 DIY 版对应 bread-compact-wifi-s3cam。

`releases/cam-2.0inch` —— 扩展板套餐，2.0 寸屏 240×320。

`releases/breadboard-1.54inch` —— 面包板 DIY 版，1.54 寸屏 240×240。

`hardware` —— 扩展板尺寸图、引脚图、接线图、原理图 PDF。

`docs` —— 配网说明、烧录步骤、二次开发参数选择。

## 固件变体怎么挑

文件名里几个字段分别对应不同的硬件批次：240x320 和 240x240 是屏分辨率，3660 与 3660N 是屏幕型号，226 和 252 是驱动 IC，DL 与 NODL 是显示方向。

刷错不会损坏硬件，表现为黑屏或者画面上下翻转，换一个再刷就行。屏幕上不显示内容时先确认是不是刷了 NODL 而板子需要 DL。

## 编译

进入 `firmware/xiaozhi-esp32-2.5.2`，依次执行：

`idf.py set-target esp32s3`

`idf.py menuconfig`，在板型列表里选 bread-compact-wifi-s3cam 或对应的 CAM 板

`idf.py build flash monitor`

源码里没有带 build 和 managed_components，第一次编译时 idf.py 会自动拉取依赖组件，大概 700 MB，属于正常现象。之后编译就快了。

## 来源

固件源码基于开源项目 [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)，MIT 许可。CAM 板级的适配和这几个固件由开发板厂商提供。

这个仓库是资料归档，也是我自己在这块板子上调试时的参照，不是原创项目。

## 没放上来的

演示视频、套件安装视频、烧录工具包、原厂完整资料包都留在本地，这些体积大且没有版本管理价值。
