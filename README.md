# DeskLink Releases

qiaoxun · **DeskLink** Windows 高帧率远程控制软件官方安装包与在线更新源。

## Windows x64 最新版

[下载 DeskLink v1.6.0 安装包](https://github.com/xunqiao10/DeskLink/releases/download/v1.6.0/DeskLink-Setup-v1.6.0.exe) · [发布记录](https://github.com/xunqiao10/DeskLink/releases/latest)

安装包共 80,228,650 字节，约 76.51 MiB，比 v1.5.0 缩小 2.61%。Rust 分块 LZMS 打包和 NTFS XPRESS8K 压缩已接入安装流程。升级时清理历史调试文件和未使用语言包。独立安装测试的磁盘实际占用约 142.60 MiB，逻辑大小约 248.54 MiB。

SHA-256 为 `afc2cb3770abb8a56d16961085bdb4f3820c2b33596a9bc6360b884a4dbc12ff`。

## 远程画面中的文件拖放

两端均升级到 v1.6.0，并打开设置中的“文字、图片与文件剪贴板同步”。

- 从远端拖出时，在远程资源管理器选中文件，按住左键拖至远控窗口边缘，再拖到本机目标文件夹后松开。
- 向远端拖入时，将本机文件拖到远程画面中的桌面或已打开文件夹。传输期间保持远端目标窗口。
- Rust 原生 OLE 层提供 FileGroupDescriptorW 和 FileContents。Windows 请求内容时经会话文件通道下载，校验内容后交给目标程序。文件接收与拖动进程绑定到当前控制会话。
- 支持未锁屏控制会话中的普通本地文件，每批最多 64 个。文件夹和网络路径的拖放尚待实现。
- Ctrl+C 和 Ctrl+V 文件复制及双栏文件面板继续可用。收到的文件可在“文件 → 打开接收目录”中找到。

## Win+L 与锁屏远控

远控窗口处于前台且“捕获系统快捷键”开启时，Win+L 转为被控端锁定命令。此功能需要本机安装新版锁屏远控服务并完成管理员授权。

Windows 在应用前处理 Win+L，因此服务会在控制窗口聚焦期间临时接管当前用户的 DisableLockWorkstation 策略。窗口失焦、断线、客户端退出和一秒心跳超时均会恢复原值。服务重新启动也会检查并恢复未完成的记录。真实 Win+L、超时和断线恢复已在本机测试。

在被控电脑安装时保留“安装锁屏远控服务”。服务运行在 LocalSystem，向已登录会话的安全桌面提供画面与输入。锁屏画面约 8 FPS，解锁后恢复普通桌面高帧率链路。使用账户密码时，在 Windows“登录选项”中选择钥匙图标。普通权限客户端可使用已安装服务。

## 视频与鼠标反馈

v1.6.0 将本地编码信用与远端确认解耦，发送队列设置上限，不完整帧及时请求恢复。

在额外延迟视频确认 100 ms 的本机 WebRTC 回环中，2560×1600 渲染由 16.5 提升至 58.1 FPS，帧间隔 P95 由 93.4 降至 20.1 ms。会话窗口经 WebRTC、Rust 到 Windows 光标的 40 个本机样本，P50 约 1.3 ms，P95 约 2.3 ms。上述测量覆盖本机回环。两台电脑的端到端延迟仍需结合实际网络测量。

普通桌面使用 Rust SendInput、DXGI 采集、D3D11 转换与 Media Foundation 硬件 H.264。接收端使用 WebCodecs。旧能力客户端和媒体故障有兼容回退。嵌套远控支持 Unicode、中文、表情与输入法提交，也可使用“操作 → 输入文字…”。该编辑框显示明文。

## 在线更新

默认更新源为 GitHub 仓库。更新支持镜像切换、断点续传及安装包 SHA-256 校验。[latest.json](https://raw.githubusercontent.com/xunqiao10/DeskLink/main/latest.json)

## 验证范围

54 项 JavaScript/Windows 回归与 11 项 Rust 测试通过，另有真实 Windows OLE 双向拖放、嵌套输入、Win+L、策略恢复、GPU 编码、视频重配、丢帧恢复、媒体故障回退和隔离安装验证。跨两台电脑的资源管理器操作、具体第三方远控组合与其他显卡驱动仍需现场验证。

安装包、运行内存与延迟的 100 倍改善目标尚未达到。当前保留 Electron UI 与现有功能，实测改进以上述数据为准。
