# DeskLink Releases

qiaoxun · **DeskLink** 高帧率远程控制软件官方安装包与在线更新源（本仓库仅用于发布安装包与更新清单，不包含源码）。

## 最新版本

- **版本** `v1.2.9`
- **安装包** 在右侧 [Releases](https://github.com/xunqiao10/DeskLink/releases/latest) 下载 `DeskLink-Setup-v1.2.9.exe`
- **SHA-256** `84f04d50320ee9eb8d4686d6f4a81d633a16baebf94f7c450f71e99b54a2737d`

## 在线自动更新

`v1.2.1` 起已默认内置官方更新源地址，`v1.2.5` 起内置多镜像并发竞速与断点自动切换（`gh-proxy.org` / `v6.gh-proxy` / `EdgeOne` / `CDN` / `HK` / `gh-proxy.com` / `ghproxy.net` + `jsDelivr` 兜底），`v1.2.9` 完善 Windows 锁屏远控指针显示与键盘焦点恢复。无需手动配置即可自动检测与高速下载更新。

`https://github.com/xunqiao10/DeskLink`

亦支持直接使用 `latest.json` 清单：https://raw.githubusercontent.com/xunqiao10/DeskLink/main/latest.json。

## 锁屏远控与权限

在被控电脑安装 `v1.2.9`，保留勾选“安装锁屏远控服务”并完成 Windows 管理员授权。便携版可在主界面“锁屏远控”旁点击“启用”。服务就绪后，普通权限与管理员权限客户端均可使用锁屏通道。控制模式转发键鼠，观看模式显示画面，文件模式使用文件通道。

锁屏服务运行在 LocalSystem，会在已登录会话的 Windows 安全桌面采集画面。修复后会识别当前线程已经位于目标桌面，避免重复切换造成 Win32 错误 170。锁屏画面约 8 FPS，解锁后切回普通桌面高帧率采集。

十二项回归测试和完整冒烟测试通过。已在真实 Windows 锁屏状态验证可见指针、PIN 数字输入、密码登录框的字母输入、1920×1200 H.264 视频接收和控制连接。

使用 Windows 账户密码时，在锁屏的“登录选项”中选择钥匙图标。使用 Windows Hello PIN 时选择数字键盘图标。
