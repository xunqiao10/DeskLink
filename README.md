# DeskLink Releases

qiaoxun · **DeskLink** 高帧率远程控制软件官方安装包与在线更新源（本仓库仅用于发布安装包与更新清单，不包含源码）。

## 最新版本

- **版本** `v1.4.0`
- **安装包** 在右侧 [Releases](https://github.com/xunqiao10/DeskLink/releases/latest) 下载 `DeskLink-Setup-v1.4.0.exe`
- **SHA-256** `6e3a32b5933d110293989af1a903197456bb99c8a8a5d80284c180040fac08fd`

## v1.4.0 Rust 核心迁移

普通桌面键鼠输入已接入 Rust SendInput。新客户端自动协商 Rust DXGI 桌面采集、D3D11 缩放与 NV12 转换、Media Foundation 硬件 H.264 编码，通过加密 WebRTC 会话发送，并在主控使用 GPU 解码生成视频轨道。支持画质与帧率切换、关键帧请求、丢帧恢复和媒体故障回退。

安装包为 113,624,460 字节，约 108.36 MiB。主控与被控端均升级到本版后可协商 Rust 视频。旧客户端使用兼容视频链路。音频、WebRTC、信令、文件与安全桌面服务继续使用现有实现。

## 在线自动更新

`v1.2.1` 起已默认内置官方更新源地址，`v1.2.5` 起内置多镜像并发竞速与断点自动切换（`gh-proxy.org` / `v6.gh-proxy` / `EdgeOne` / `CDN` / `HK` / `gh-proxy.com` / `ghproxy.net` + `jsDelivr` 兜底），`v1.2.9` 完善锁屏指针与键盘焦点，`v1.3.0` 加入 Windows x64 Rust 核心影子会话与诊断，`v1.4.0` 接入 Rust 键鼠和实时 GPU H.264 视频，支持会话内故障回退。无需手动配置即可自动检测与高速下载更新。

`https://github.com/xunqiao10/DeskLink`

亦支持直接使用 `latest.json` 清单：https://raw.githubusercontent.com/xunqiao10/DeskLink/main/latest.json。

## 锁屏远控与权限

在被控电脑安装 `v1.4.0`，保留勾选“安装锁屏远控服务”并完成 Windows 管理员授权。便携版可在主界面“锁屏远控”旁点击“启用”。服务就绪后，普通权限与管理员权限客户端均可使用锁屏通道。控制模式转发键鼠，观看模式显示画面，文件模式使用文件通道。

锁屏服务运行在 LocalSystem，会在已登录会话的 Windows 安全桌面采集画面。修复后会识别当前线程已经位于目标桌面，避免重复切换造成 Win32 错误 170。锁屏画面约 8 FPS，解锁后切回普通桌面高帧率采集。

本版本通过 41 项 JavaScript/Windows 回归和 9 项 Rust 单元测试，安装后完整冒烟与真实 Rust 视频回环测试通过。本机 NVIDIA 硬件验证包括画质切换、丢失整帧恢复、媒体进程崩溃回退、模拟锁屏切换和旧客户端兼容。

前序版本已在真实 Windows 锁屏状态验证可见指针、PIN 数字输入与密码登录框字母输入。v1.4.0 的跨两台电脑实际锁屏、息屏及 Intel/AMD 驱动场景继续参与后续现场验证。

使用 Windows 账户密码时，在锁屏的“登录选项”中选择钥匙图标。使用 Windows Hello PIN 时选择数字键盘图标。
