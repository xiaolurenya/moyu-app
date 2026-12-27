# 开口学 Android APP

手机安装 APK 后，输入 NAS 的 IP/域名+端口即可连接。麦克风走 APP 原生录音模块，无需 HTTPS；学习界面为网页（连接自家 NAS），不是纯原生界面，NAS 更新学习内容不用重装 APP。

- 最新版：**v4.4**（对应服务端 v1.5.0，APP 与服务端版本号独立）
- 下载（Gitee，国内直达）：[kaikouxue-v4.4.apk](https://gitee.com/lurenjiatv/kaikouxue/releases/download/v4.4/kaikouxue-v4.4.apk)
- 镜像（GitHub Release）：[kaikouxue-v4.4.apk](https://github.com/xiaolurenya/moyu-app/releases/download/v4.4/kaikouxue-v4.4.apk)（[Release 说明](https://github.com/xiaolurenya/moyu-app/releases/tag/v4.4)）
- SHA-256：`a574da1135286b434cf79e1fbdd39cb3596e9af15b47244c58dc5047180ea043`
- 自动更新：APP 启动时会检查 version.json，发现新版本提示下载（指向 Gitee）
- 登录默认 https + 443 端口，填域名即可；连 NAS 局域网填 http + 18090（或 https + 18443）
- 权限仅 INTERNET + RECORD_AUDIO；与旧版同一签名，可覆盖安装

联系作者 QQ 435675554
