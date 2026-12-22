<p align="center">
  <img src="assets/hero-cover.jpg" alt="老子开麦｜道德经深读局" width="100%">
</p>

<h1 align="center">老子开麦｜道德经深读局</h1>

<p align="center">
  <strong>在最快的深圳，慢读最老的《道德经》。</strong><br>
  不造神 · 不演戏 · 只聊真实两难
</p>

<p align="center">
  <a href="https://strongqiang100.github.io/laozi-open-mic/"><strong>在线官网（GitHub Pages 预览）</strong></a> ·
  <a href="01-philosophy/six-entry-points.md">六大核心入口</a> ·
  <a href="01-philosophy/tao-and-ai-era.md">《道德经》×《AI 社会学》</a> ·
  <a href="02-episodes/ep01-competition.md">节目档案</a> ·
  <a href="COMMUNITY.md">线下共读</a>
</p>

---

这个仓库同时承担两件事：

1. **极简单页品牌官网（`index.html`）**：零服务器成本、手机微信秒开，直接适配 **Cloudflare Pages** 与 **GitHub Pages**（预留域名：`laozitalk.com`）。
2. **开源思辨思想库（`01-philosophy/`、`02-episodes/`）**：用结构化文档沉淀《道德经》在现代商业、职场与 AI 时代的实战转译，并且**每个观点都写明适用边界（什么情况下不成立）**。

## 六大核心入口

不是按“第一章、第二章”讲古书，而是按眼前的真问题切入：

| 入口 | 现代痛点 | 原典锚点 | 一句话追问 | 完整拆解 |
| :---: | :--- | :--- | :--- | :--- |
| **不争** | 职场内耗与存量博弈 | 夫唯不争，故天下莫能与之争 | 在深圳讲“不争”，是不内卷还是认输？ | [查看详情](01-philosophy/six-entry-points.md#不争) |
| **知止** | 周期变慢与停损边界 | 知足不辱，知止不殆 | 业务还能冲的时候，什么时候踩刹车？ | [查看详情](01-philosophy/six-entry-points.md#知止) |
| **反** | 顺风拐点与逆风转机 | 反者道之动，弱者道之用 | 昨天还是风口，为什么一转眼成包袱？ | [查看详情](01-philosophy/six-entry-points.md#反) |
| **静** | AI 时代的焦虑与定力 | 致虚极，守静笃 | 信息流永不间断，人靠什么不被推着走？ | [查看详情](01-philosophy/tao-and-ai-era.md) |
| **水** | 顺势弹性与不硬碰硬 | 上善若水，处众人之所恶 | 面对强硬规则与对手，只能硬顶还是妥协？ | [查看详情](01-philosophy/six-entry-points.md#水) |
| **道** | 穿透噪声的底层规律 | 人法地，地法天，天法道，道法自然 | 方法论换个环境就失灵，问题出在哪？ | [查看详情](01-philosophy/six-entry-points.md#道) |

## 与《AI 社会学》的关系

本项目与开源研究项目 [**strongqiang100/ai-sociology**](https://github.com/strongqiang100/ai-sociology) 互为表里：

- 《AI 社会学》拆解 AI 如何改变工作、焦虑与社会协作结构；
- 《老子开麦》讨论人在速度越来越快的周期里，如何做决定、守边界、留住肉身经验与真交锋。

完整思考见 [01-philosophy/tao-and-ai-era.md](01-philosophy/tao-and-ai-era.md)。

## 去哪里收看与参与

我们不做“全网求关注”式硬推。一次深度对谈，按四个平台的心智自然分发：

| 平台 | 定位 | 内容形态 |
| :--- | :--- | :--- |
| **微信视频号** | 第一变现与私域主阵地 | 6–12 分钟精华思辨版 + 3 分钟深度口播，适合转发给合伙人朋友 |
| **B站** | 思想护城河 | 30–50 分钟完整版圆桌对谈 + 16:9 横版品牌片 |
| **抖音** | 公域放大器 | 1.5–3 分钟高张力交锋切片 + 5–15 分钟中长深度视频 |
| **小红书** | 深圳同城与图文阵地 | 高光切片、金句图文卡片、深圳线下共读与流动嘉宾席预告 |

想参加深圳线下小圆桌共读，见 [COMMUNITY.md](COMMUNITY.md)。

---

## 仓库目录

```text
laozi-open-mic/
├── index.html                        # 单页品牌官网（零依赖，直接部署 Cloudflare Pages / GitHub Pages）
├── README.md                         # 仓库门面与维护指南
├── COMMUNITY.md                      # 100 位深圳同行者线下共读与流动嘉宾席规则
├── assets/
│   ├── hero-cover.jpg                # 16:9 电影级品牌片封面
│   └── avatar.jpg                    # 品牌头像
├── 01-philosophy/
│   ├── six-entry-points.md           # 道、水、不争、知止、反、静（含适用边界）
│   └── tao-and-ai-era.md             # 《道德经》×《AI 社会学》
└── 02-episodes/
    └── ep01-competition.md           # EP01 议题档案与已定版概念片目录
```

## 30 秒更新官网指南（无需写代码环境）

以后想嵌入 B站 视频、挂上四端主页链接或添加微信视频号二维码，只需在 GitHub 网页直接操作：

1. 打开仓库根目录的 `index.html`，点击右上角铅笔图标 **Edit**。
2. 找到 `<script>` 开头的 `SITE_CONFIG` 区域：
   - **嵌入 B站 视频**：把 `bilibili.bvid` 改成你的 BV 号（如 `"BV1xx411c7mD"`），网页会自动切换为 B站 `<iframe>` 播放器并生成「去 B站 看 1080P 完整版」按钮。
   - **挂上账号主页链接**：把 `platforms` 里对应平台的 `url` 填入真实主页链接（保留 `https://`）。
   - **添加微信视频号二维码**：把二维码图片上传到 `assets/wechat-channels-qr.png`，再把 `wechat-channels` 的 `qrImage` 改为 `"assets/wechat-channels-qr.png"`。
3. 点击 **Commit changes**，关联了 Cloudflare Pages 后几十秒内自动重新上线。

## Cloudflare Pages 免费上线步骤

1. 登录 Cloudflare 后台，进入 **Workers & Pages → Create → Pages → Connect to Git**。
2. 授权并选中 `strongqiang100/laozi-open-mic`。
3. 构建设置保持零配置：**Framework preset** 选 `None`，**Build command** 与 **Output directory** 留空。
4. 点击 **Save and Deploy**，约 20–30 秒即可获得免费 HTTPS 地址 `https://laozi-open-mic.pages.dev`。
5. 未来购买 `laozitalk.com` 后，在项目的 **Custom domains** 中一键绑定，无需改代码或搬迁文件。
