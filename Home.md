<a name="1"></a>
# 1 概述

PLPlayerKit 是一个适用于 iOS 的 HLS 及 RTMP 播放 SDK，可高度定制化和二次开发。特色是支持 RTMP 协议下 H.264 编码 FLV 封装的多媒体流的播放，针对与用户体验密切相关的首开缓冲时间进行了优化，另外还根据移动网络的多变性以及直播场景对播放实时性的需求提供了跳帧机制。

<a name="1.1"></a>
## 1.1 功能以及版本

| 功能 | 描述 |版本|
|---|---|---|
| 支持 RTMP 协议直播播放 | 保证秒级实时性 | v1.1.0 |
| 提供 H.264 视频解码 | 多种 profile level 支持 | v1.1.0 |
| 提供 AAC、MP3 等多种音频解码 | 适配更多音频编码 | v1.1.0 |
| 支持双声道音频 | 更好的听觉体验 | v1.1.0 |
| 支持首屏秒开 | 更好的播放体验 | v1.1.0 |
| 支持弱网情况下跳帧机制 | 更好地满足直播场景的实时性需求  |v1.1.0 |
| 提供 HeaderDoc 文档 | 开发中使用 Quick Help 及时阅读文档 | v1.1.0 |
| 支持 ARM7, ARM64 指令集 | 为最新设备优化 | v1.1.0 |
| 支持模拟器运行 | 不影响模拟器快速调试 | v1.1.2 |

<a name="1.2"></a>
## 1.2 特性

- RTMP 直播流播放
- HTTP-FLV 直播流播放
- HLS 播放
- 高可定制
- 音频播放
- RTMP 直播首屏秒开支持
- RTMP 直播累积延迟消除技术

<a name="2"></a>
# 2 阅读对象

本文档为技术文档，需要阅读者：
  - 具有基本的 iOS 开发能力
  - 准备接入七牛云直播

<a name="3"></a>
# 3 开发准备

<a name="3.1"></a>
## 3.1 设备以及系统

- iPhone 4s 及以上设备
- iOS 7

<a name="3.2"></a>
## 3.2 前置条件

- 已经注册七牛帐号
- 通过[官网](https://portal.qiniu.com)申请并已开通直播权限 

<a name="3.3"></a>
## 3.3 版本升级需知

<a name="3.3.1"></a>
### 3.3.1 符号重复引起的崩溃
- PLPlayerKit 从 v2.1.3 开始使用 ffmpeg 。
- 会与其它同样使用 ffmpeg 的音视频 SDK 产生符号重复。某些情况下 Xcode Build 时，不会提示符号重复。但程序运行时，会出现崩溃。
- 在 Build Settings => Other Linker Flags 中添加 -all_load 先项，将使 Xcode Build 时，提示符号重复。 根据提示可以发现与哪个 SDK 有符号冲突。

<a name="3.3.2"></a>
### 3.3.2 打印级别
- PLPLayerKit 从 v2.2.1 开始提供 SDK 日志级别设置。
- 通过 PLPlayerOption 中 PLPlayerOptionKeyLogLevel 选项设置。分为 kPLLogWarning， kPLLogInfo， kPLLogVerbose 三个级别，默认为 kPLLogWarning。
- APP 发布时使用 KPLLogWarning 减少打印。

提交 SDK 问题时，请使用 kPLLogInfo ，记录日志，提供给 SDK 开发人员分析定位问题。

<a name="3.3.3"></a>
### 3.3.3 DNS 解析 
- PLPLayerKit 从 v2.2.1 开始使用 HappyDNS 做 DNS 解析。
- 如果你期望自己配置 dns 解析的规则，可以通过传递自己定义的 dns manager 来做 dns 查询。 通过 PLPlayerOption 中 PLPlayerOptionKeyDNSManager 选项设置。
- 如果你对 dns 解析部分不清楚，建议使用默认规则。