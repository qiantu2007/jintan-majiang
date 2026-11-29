# 金坛麻将

常州金坛地方麻将 · 单机 + 联机。手机浏览器直接玩，可以装到桌面，断网也能打。

**开始玩：** https://qiantu2007.github.io/jintan-majiang/

当前版本 v2.13.0。这个仓库只存放网站的发布产物（压缩后的页面、离线缓存脚本、图标、音乐与语音），供 GitHub Pages 托管。

### 全网各网站嵌入支持 (Cross-Site Embedding)
各网站均可直接通过 `<iframe>` 嵌入正版游戏页面，无需部署服务器即可直接体验：
```html
<iframe src="https://qiantu2007.github.io/jintan-majiang/" width="100%" height="720" frameborder="0" allowfullscreen></iframe>
```

### 源码防盗与云端鉴权机制 (Anti-Theft & Cloud License)
- **代码不可脱离官方服务独立运行**：本仓库代码为生产环境编译打包产物，深度绑定官方云端鉴权微服务（Cloudflare Durable Objects），私自镜像到其他网址运行将触发防盗机制锁定。
- **正版授权验证**：直接抓取、克隆或镜像部署至非授权域名的代码，在发牌与联机时均会触发正版保护锁屏。
- **版权声明**：© 2026 qiantu2007（金坛麻将） 版权所有，保留所有权利。严禁复制、镜像克隆、提取素材或用于任何商业用途（下面列出的第三方内容除外）。

### 第三方内容 (Third-Party Content)
下列内容不归本仓库的版权所有者所有，按各自的授权使用，不受上面「保留所有权利」的限制：
- **书法字体** `font-brush.woff2`、`font-script.woff2`：按游戏用字裁剪自马善政毛笔楷书（Ma Shan Zheng）和志莽行书（Zhi Mang Xing），以 SIL Open Font License 1.1 授权，全文见 [OFL.txt](OFL.txt)。
- **麻将牌面图案**：来自 Wikimedia Commons 上 Shizhao 的中式麻将牌矢量图（作者声明放入公有领域），图案源自 GNU FreeSerif 字体（GPL 授权，附字体例外条款）。
- **首页诗句**：古人原句，属公有领域。

角色配音由 Grok 生成（Created with Grok）。背景音乐、图片等其余素材的出处，见游戏里的「帮助与更新 → 出处」。
