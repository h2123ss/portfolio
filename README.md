# 个人作品展示站 · 使用说明

一套纯静态页面，零成本上线。全站只有 4 个文件，不需要服务器、不需要数据库、不需要框架。

```
index.html   页面骨架（不用改）
style.css    样式（想换配色改开头 :root 里的变量）
app.js       渲染逻辑（不用改）
works.js     ★ 所有内容都在这里改
```

---

## 一、改内容（只改 works.js）

用记事本 / VS Code 打开 `works.js`，改完保存，刷新页面即可。

| 要改的东西 | 在 works.js 里的位置 |
|---|---|
| 名字、定位、自我介绍 | `CONFIG.name / tagline / intro` |
| 首屏三个数字 | `CONFIG.stats` |
| 邮箱、电话、微信 | `CONFIG.email / phone / wechat` |
| 微信二维码 | 把图片放进文件夹，填 `CONFIG.wechatQr: "./qr.png"` |
| 能力标签、设备清单 | `CONFIG.skills / gear` |
| 期望岗位 | `CONFIG.jobTarget` |
| 到岗时间 | `CONFIG.availability` |
| 简历 PDF 链接 | `CONFIG.resume`，填了首屏会出现「下载简历」按钮 |
| 工作经历 | `CONFIG.experience` |
| 作品条目 | 底部 `WORKS` 数组 |

**加一条作品**：复制任意一个 `{ ... }` 块，改里面的字段即可。删掉不需要的。

**封面图**：把图片放进同一文件夹（如 `./cover1.jpg`），填到 `poster`。留空会自动生成渐变色块，不会破版。

---

## 二、视频怎么放（关键）

`WORKS` 里每条作品，视频三选一：

| 写法 | 效果 | 成本 |
|---|---|---|
| `bilibili: "BV1xx411c7mD"` | 嵌入 B 站播放器 | **免费，不占带宽** |
| `video: "./xxx.mp4"` | 播放自己的 mp4 | 需要对象存储 |
| 两个都留空 | 显示「视频待上传」占位 | — |

**选 B 站嵌入就完全免费**：把视频传到自己 B 站账号（公开或仅自己可见都行，公开才能嵌入播放），复制 BV 号填进去。

`preview` 字段填 8–15 秒的静音小片，鼠标悬停时卡片会自动播放，质感提升明显。用这条命令生成：

```bash
ffmpeg -i 原片.mp4 -t 12 -an -vf "scale=1280:-2" -b:v 2M preview.mp4
```

### 大文件原片怎么处理（重要）

**展示和交付要分开：网站上只放压缩版，原片走网盘。**

甲方在网站上只判断「你拍得好不好、剪得顺不顺」，不会在网页里看 4K 母版。把几 GB 的原片塞进网站，只会让页面卡死、流量爆掉。

| 用途 | 放哪里 | 大小 |
|---|---|---|
| 网站播放 | 压缩到 1080p，传 R2 / 嵌 B 站 | 每 3 分钟约 100–150MB |
| 甲方要原片 | 百度网盘 / 阿里云盘，填到 `download` 字段 | 原文件，不占网站额度 |

压缩命令（CRF 21，肉眼基本看不出差别）：

```bash
# 横屏
ffmpeg -i 原片.mp4 -c:v libx264 -crf 21 -preset slow -vf "scale=-2:1080" -c:a aac -b:a 128k -movflags +faststart 输出.mp4

# 竖屏
ffmpeg -i 原片.mp4 -c:v libx264 -crf 21 -preset slow -vf "scale=1080:-2" -c:a aac -b:a 128k -movflags +faststart 输出.mp4
```

> `-movflags +faststart` 千万别省。没有它，浏览器必须把整个文件下完才开始播；有它才能边下边播。
> 压缩后单条控制在 300MB 以内，R2 的 10GB 免费额度大约能放 60–80 条 3 分钟作品。

---

## 三、免费上线（3 选 1）

| 方案 | 难度 | 地址形式 | 说明 |
|---|---|---|---|
| **Netlify Drop**（最推荐） | 最低 | `xxx.netlify.app` | 打开 app.netlify.com/drop，把整个文件夹拖进去，10 秒出链接 |
| **Cloudflare Pages** | 低 | `xxx.pages.dev` | 流量无限，国内访问相对稳，支持直接上传文件夹 |
| Vercel | 中 | `xxx.vercel.app` | 需要 GitHub 账号，国内访问不稳定 |

### Netlify Drop 步骤
1. 打开 https://app.netlify.com/drop （注册免费账号）
2. 把 `2026-11-24-17-34-21` 整个文件夹拖进虚线框
3. 得到 `https://随机名.netlify.app`，点 Site settings → Change site name 改成 `你的名字.netlify.app`
4. 这个链接就可以直接发给甲方 / 写进简历

### Cloudflare Pages 步骤
1. 注册 cloudflare.com → 左侧 Workers & Pages → Create → Pages → **Upload assets**
2. 项目名填 `你的名字`，拖入文件夹，Deploy
3. 得到 `你的名字.pages.dev`

> 两个都不需要备案，因为不是国内服务器。免费额度：Netlify 100GB/月流量，Cloudflare 无限流量 —— 一个作品站根本用不完。

---

## 四、在线可视化后台（配一次，约 40 分钟）

配好之后：手机或电脑打开 `你的网站/admin` → 登录 → 像填表格一样改作品和文案 → 点 Publish → 网站 1 分钟内自动更新。

不用绑银行卡，不用装软件，全程网页操作。

### 前提：站点要改成 Git 部署

Netlify Drop 拖拽上传的站点**没有**登录和后台功能，必须改成从 GitHub 导入。好处是以后内容改动自动生效，不用再手动拖文件夹。

### 第 1 步：把文件放到 GitHub

1. 注册 [github.com](https://github.com)
2. 右上角 **+** → **New repository** → 名称填 `works` → 选 **Public** → Create
3. 进仓库 → **Add file** → **Upload files**
4. 把本项目**所有文件和文件夹**拖进去（`admin`、`data` 两个目录必须包含）
5. 点 **Commit changes**

### 第 2 步：用 Netlify 导入仓库

1. Netlify → **Add new site** → **Import an existing project** → GitHub
2. 选 `works` 仓库
3. Build command 留空，Publish directory 填 `./` → **Deploy**

### 第 3 步：开启登录

1. 站点 → **Site configuration** → **Identity** → **Enable Identity**
2. Identity → **Services** → **Git Gateway** → **Enable Git Gateway**
3. Identity → **Invite users** → 填你的邮箱 → 发送
4. 邮箱里点 **Accept the invite** → 设置密码

### 第 4 步：进后台

打开 `https://你的站点.netlify.app/admin`，用刚设的密码登录。

### 后台能改什么

| 板块 | 可改内容 |
|---|---|
| **站点信息** | 姓名、英文名、定位、状态、城市、自我介绍、首屏三个数字、期望岗位、到岗时间、简历 PDF、工作经历、能力标签、设备清单、联系方式、微信二维码 |
| **作品** | 标题、客户、角色、年份、分类、封面图、B 站 BV 号、视频地址、预览小片、网盘链接、项目说明、竖屏开关 |

改完点 **Publish**，Netlify 会自动重新部署，30–60 秒后网站就变了。

### 三个限制

| 限制 | 说明 |
|---|---|
| 视频不能直接上传 | Git 仓库不适合存大文件。视频先传 B 站，把 BV 号填进去 |
| 封面图可以直接传 | 上传后存到 `uploads/` 目录，自动引用 |
| 部署要等半分钟 | 点 Publish 后不是即时生效，等一下刷新 |

### 如果不想配这套

`works.js` 仍然有效，改完把文件夹拖回 Netlify 覆盖即可。
`cloudflare/` 目录里是另一套能直接拖视频上传的后台（需要绑卡开 R2），暂时不用管它。

---

## 五、发给甲方前的检查

- [ ] 手机上打开一遍，视频能点开播放
- [ ] 每条作品的「角色」写清楚（摄影 / 剪辑 / 调色分开写）
- [ ] 邮箱链接点得通
- [ ] 链接发到微信里，缩略图和标题正常
- [ ] 把链接写进简历、微信签名、B站主页

---

## 六、常见问题

**Q：B 站嵌入的播放器上有 B 站 logo，会不会显得不专业？**
会有一点。介意的话把 mp4 传到 Cloudflare R2（10GB 存储 + 下载流量免费，需绑卡但额度内不扣费），用 `video` 字段播放，画面完全干净。

**Q：能不能用自己的域名？**
可以，但域名要钱（60–80 元/年）。用免费二级域名对甲方完全够用，先跑起来再说。

**Q：以后加作品要重新部署吗？**
配了可视化后台就不用，在站点 `/admin` 里改完点 Publish 即可。没配后台的话，改完 works.js 重新拖一次文件夹覆盖，1 分钟。
