# DeskLink Releases

qiaoxun · **DeskLink** 高帧率远程控制软件官方安装包与在线更新源（本仓库仅用于发布安装包与更新清单，不包含源码）。

## 最新版本

- **版本** `v1.3.0`
- **安装包** 在右侧 [Releases](https://github.com/xunqiao10/DeskLink/releases/latest) 下载 `DeskLink-Setup-v1.3.0.exe`
- **SHA-256** `82b3e2cdef1ab03dceaa95cf5e8a98415c2019cb57ef4e450298dfe816aeb96e`

## v1.3.0 Rust 核心迁移

新增 Windows x64 独立 Rust 核心进程，以版本化契约影子同步会话状态并检查诊断差异。跨进程 D3D11 共享纹理完成合成画面展示验证。现有 WebRTC、系统输入和锁屏通道继续运行原有后端，Rust 迁移按阶段推进。

## 在线自动更新

`v1.2.1` 起已默认内置官方更新源地址，`v1.2.5` 起内置多镜像并发竞速与断点自动切换（`gh-proxy.org` / `v6.gh-proxy` / `EdgeOne` / `CDN` / `HK` / `gh-proxy.com` / `ghproxy.net` + `jsDelivr` 兜底），`v1.2.9` 完善锁屏指针与键盘焦点，`v1.3.0` 加入 Windows x64 Rust 核心影子会话、故障恢复、诊断和 D3D11 共享纹理验证。当前真实视频、键鼠、文件传输与安全桌面仍由现有后端执行。无需手动配置即可自动检测与高速下载更新。

`https://github.com/xunqiao10/DeskLink`

亦支持直接使用 `latest.json` 清单：https://raw.githubusercontent.com/xunqiao10/DeskLink/main/latest.json。

## 锁屏远控与权限

在被控电脑安装 `v1.3.0`，保留勾选“安装锁屏远控服务”并完成 Windows 管理员授权。便携版可在主界面“锁屏远控”旁点击“启用”。服务就绪后，普通权限与管理员权限客户端均可使用锁屏通道。控制模式转发键鼠，观看模式显示画面，文件模式使用文件通道。

锁屏服务运行在 LocalSystem，会在已登录会话的 Windows 安全桌面采集画面。修复后会识别当前线程已经位于目标桌面，避免重复切换造成 Win32 错误 170。锁屏画面约 8 FPS，解锁后切回普通桌面高帧率采集。

锁屏与输入回归测试共十二项。本版本共二十七项回归测试和完整冒烟测试通过。已在真实 Windows 锁屏状态验证可见指针、PIN 数字输入、密码登录框的字母输入、1920×1200 H.264 视频接收和控制连接。

使用 Windows 账户密码时，在锁屏的“登录选项”中选择钥匙图标。使用 Windows Hello PIN 时选择数字键盘图标。
