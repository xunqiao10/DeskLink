# DeskLink Releases

qiaoxun · **DeskLink** 高帧率远程控制软件官方安装包与在线更新源（本仓库仅用于发布安装包与更新清单，不包含源码）。

## 最新版本

- **版本** `v1.2.7`
- **安装包**：在右侧 [Releases](https://github.com/xunqiao10/DeskLink/releases/latest) 下载 `DeskLink-Setup-v1.2.7.exe`
- **SHA-256**：`5829e53137bd5b41057401dcf5f55148f5a7c0e4a2f1d075ae49ae8cfcce0ce6`

## 在线自动更新

`v1.2.1` 起已默认内置官方更新源地址，`v1.2.5` 起内置多镜像并发竞速与断点自动切换（`gh-proxy.org` / `v6.gh-proxy` / `EdgeOne` / `CDN` / `HK` / `gh-proxy.com` / `ghproxy.net` + `jsDelivr` 兜底），`v1.2.7` 新增锁屏远控服务与安全桌面代理，并修复管理员提权流程。无需手动配置即可自动检测与高速下载更新：

```text
https://github.com/xunqiao10/DeskLink
```

亦支持直接使用 `latest.json` 清单：https://raw.githubusercontent.com/xunqiao10/DeskLink/main/latest.json。

## 锁屏远控与权限

在被控电脑安装 v1.2.7，保留勾选“安装锁屏远控服务”并完成 Windows 管理员授权。便携版可在主界面“锁屏远控”旁点击“启用”。服务就绪后，普通权限与管理员权限客户端均可使用锁屏通道。控制模式转发键鼠，观看模式显示画面，文件模式使用文件通道。

锁屏服务用于已经登录且 DeskLink 正在运行的会话。锁屏画面采用约 8 FPS 采集，解锁后切回普通桌面高帧率采集。八项回归测试、服务运行检查和模拟锁屏画面 WebRTC 编解码测试已通过，真实 Winlogon 画面与密码解锁仍需在目标电脑现场验证。
