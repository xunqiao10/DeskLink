# DeskLink Releases

qiaoxun · **DeskLink** 高帧率远程控制软件官方安装包与在线更新源（本仓库仅用于发布安装包与更新清单，不包含源码）。

## 最新版本

- **版本**：`v1.2.5`
- **安装包**：在右侧 [Releases](https://github.com/xunqiao10/DeskLink/releases/latest) 下载 `DeskLink-Setup-v1.2.5.exe`
- **SHA-256**：`9eec2af238e2f9ef98831fc651aabca4d02f25aacd58753058d500b8c807aad3`

## 在线自动更新

`v1.2.1` 起已默认内置官方更新源地址，`v1.2.5` 起内置多镜像并发竞速与断点自动切换（`gh-proxy.org` / `v6.gh-proxy` / `EdgeOne` / `CDN` / `HK` / `gh-proxy.com` / `ghproxy.net` + `jsDelivr` 兜底），无需手动配置即可自动检测与高速下载更新：

```text
https://github.com/xunqiao10/DeskLink
```

亦支持直接使用 `latest.json` 清单：`https://raw.githubusercontent.com/xunqiao10/DeskLink/main/latest.json`。