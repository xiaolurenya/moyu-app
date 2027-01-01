# 开口学 · KaiKou

家庭英语学习应用：多版本教材 + 课外词书 + 日常对话，覆盖小学到大学。**全部功能免费，无 VIP、无激活码。** 服务端跑在自家 NAS / 服务器上，手机 APP、电脑、平板浏览器都能用，学习记录保存在自己家里。

- 当前版本：**服务端 v1.5.2 ↔ 手机 APP v4.4**（APP 与服务端版本号独立，v1.5.2 为紧急更正版，APP 无需重装）
- Docker 镜像：`xiaoluya/kaikouxue:1.5.2`（amd64 + arm64）
- 飞牛 fnOS：应用中心搜「开口学」

## 功能

- **学习模式**：学习（看词三档评分）、测验、跟读、默写、综合练习、闯关、跑步听词；四种差异化学习模式，按年级段选词与难度。
- **多版本教材**：人教版（含 2024 新课标）、外研社、北师大、沪教牛津，课本同步，切换即换内容；课外词书 4000 核心词、四六级、考研、雅思、托福、GRE 等全部免费开放，共 15,762 词。
- **日常对话 / 人机对话**：问候、学校、购物、问路、点餐、运动、旅行、电话、节日等场景，中英对照、点句发音；对话可自动结束一轮。
- **分级阅读 + 每日故事**：A–F 级故事，点句朗读、点词查义、整页连播。
- **发音与识别**：微软 Edge Neural 发音（英/美音，缓存后离线）；跟读识别走自家 NAS 本地 whisper.cpp，录音不发第三方（模型约 141MB 首次使用自动下载校验，之后离线）。
- **间隔重复**：认识拉长间隔、模糊小幅增长、忘记当天重现；错题本 / 统计 / 成就徽章 / 番茄钟。
- **多账号**：超级管理员可给家人/朋友开账号，首登强制改密、学习数据互相隔离；**开放注册默认关闭**，可在账号管理里打开。
- **家长控制**：管理员密码、每日学习时长上限；响应式布局，手机竖屏底部标签栏，电脑/平板横屏顶部导航。

## v1.5.2 紧急更正（请勿使用 v1.5.1）

v1.5.1 对话场景英文缩略词（I'm / Let's 等 18 处）撇号未转义，导致前端脚本语法错误、页面无法加载。v1.5.2 已修复，并加入全仓 JS/MJS 语法防回归测试；包含 v1.5.1 全部英文内容修复。已装 v1.5.1 的直接升级到 v1.5.2，账号与学习记录保留，APP v4.4 不变、无需重装。

## v1.5.1 更新说明（英文内容全量修复，已由 v1.5.2 取代）

- 句首大写：听力句库、对话词汇、跟读结果三处小写源头已修，整句显示统一规范化（句首大写、I 大写、补句号）。
- 专有名词大写：China、English、Beijing、Monday、the Earth、Happy New Year 等，默写判分同步要求大写。
- 语法与搭配：修正 a eye、teeth hurts 等硬错，名词单复数与句尾搭配逐条校正。
- 口语地道化：对话与日常对话中式表达改自然说法，如 Come on!、My phone battery is dead.、How is the food?
- 分级阅读 32 篇后半串话逐篇重写；每日故事 5 篇病句整篇重写；词典例句超纲成人句换小学句型。
- 填空题 88 题标点空格修正，131 处多答案接受，判分同步。

已知：填空题约 47 题答案不唯一需改题干，下一版处理。升级保留原有账号与学习记录，数据结构不变。

## 安装（Docker Compose）

```yaml
services:
  kaikouxue:
    image: xiaoluya/kaikouxue:1.5.2
    container_name: kaikouxue
    restart: unless-stopped
    ports:
      - "18090:8080"    # HTTP
      - "18443:18443"   # HTTPS（麦克风/跟读需要，证书首启自签生成）
    volumes:
      - ./data:/data    # 全部数据：账号/学习记录/词表/证书/ASR模型，升级不丢
    environment:
      TZ: Asia/Shanghai
      PORT: "8080"
      HTTPS_PORT: "18443"
      DATA_DIR: /data
      WEB_DIR: /app/web
      WORDLIST_DIR: /data/wordlists
      ECDICT_CSV: /data/ecdict.csv
      PRIVATE_DIR: /data/private
      WEB_DATA_DIR: /data/web-data
      CERT_DIR: /data/cert
      # 首次管理员密码（仅全新安装生效，首登强制改密；升级不覆盖）
      INITIAL_ADMIN_PIN: "请改成你的管理员密码"
```

```bash
docker compose up -d
# 打开 http://<NAS-IP>:18090 ，用上面设的管理员密码登录（首登强制改密）
# 麦克风/跟读走 https://<NAS-IP>:18443（自签证书，浏览器点「高级 → 继续前往」）
```

说明：

- **首次管理员设置**：`INITIAL_ADMIN_PIN` 仅在全新安装、尚无管理员时生效；登录后强制改密。升级已有数据时不会覆盖原密码。
- **多账号**：管理员登录后在「账号管理」里给家人/朋友开账号，对方首登强制改密，数据隔离。
- **开放注册默认关闭**：陌生人不能自助注册；需要时在账号管理里打开。
- 升级：把镜像 tag 改成新版本后 `docker compose pull && docker compose up -d`，`./data` 数据卷保留，账号与学习记录不丢。

## 手机 APP 下载（v4.4）

手机安装 APK 后，输入 NAS 的 IP/域名+端口即可连接。麦克风走 APP 原生录音模块，无需 HTTPS；学习界面为网页（连接自家 NAS），不是纯原生界面，NAS 更新学习内容不用重装 APP。

- 下载（Gitee，国内直达）：[kaikouxue-v4.4.apk](https://gitee.com/lurenjiatv/kaikouxue/releases/download/v4.4/kaikouxue-v4.4.apk)
- 镜像（GitHub Release）：[kaikouxue-v4.4.apk](https://github.com/xiaolurenya/moyu-app/releases/download/v4.4/kaikouxue-v4.4.apk)（[Release 说明](https://github.com/xiaolurenya/moyu-app/releases/tag/v4.4)）
- SHA-256：`a574da1135286b434cf79e1fbdd39cb3596e9af15b47244c58dc5047180ea043`
- 自动更新：APP 启动时会检查 version.json，发现新版本提示下载（指向 Gitee）
- 登录默认 https + 443 端口，填域名即可；连 NAS 局域网填 http + 18090（或 https + 18443）
- 权限仅 INTERNET + RECORD_AUDIO；与旧版同一签名，可覆盖安装

联系作者 QQ 435675554
