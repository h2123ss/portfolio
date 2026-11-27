# 周生辉 · 作品集网站

视频后期 / 编导 / AI 内容生产 的个人作品集。100 条作品，按 9 个分类陈列。

- 线上地址：https://zhoushenghui-portfolio.app.workbuddy.host/?sharecode=3HDEGPM3M4
- 视频存储：腾讯云 COS（约 2.4GB，不在本仓库）
- 仓库：https://github.com/h2123ss/portfolio（私有）

---

## 换电脑后怎么恢复

```bash
git clone https://github.com/h2123ss/portfolio.git
cd portfolio
```

克隆完直接用 WorkBuddy 打开这个目录，就能改、能发布。

**视频不在仓库里**，全在 COS 上，克隆下来照样能播。本仓库只有代码、封面图（images/）和一条站内视频（videos/zhanfang-720p.mp4）。

---

## 改完怎么上线

1. 修改文件
2. 提交：`git add -A && git commit -m "说明改了什么"`
3. 推送：`git push`（或 GitHub Desktop 点 Push origin）
4. 发布：让 WorkBuddy 执行站点发布

**改文件不等于上线**，必须走第 4 步。

---

## 关键文件

| 文件 | 作用 |
|---|---|
| `index.html` | 整站（HTML + CSS + JS 全在一个文件） |
| `works.js` | 100 条作品数据（标题、客户、岗位、视频链接、分类） |
| `data/works.json` | 同上的 JSON 版，网页优先读这个 |
| `images/` | 198 张封面（c001~c107 是原作品，ai-* 是 AI 视频） |
| `videos/` | 仅 1 条站内视频（绽放《步履不停》） |

改作品数据时，`works.js` 和 `data/works.json` **两份都要改**，否则刷新后会被 JSON 覆盖。

---

## 作品数据结构

```js
{
  title: "作品标题",
  client: "客户 / 品牌",
  role: "岗位",
  year: "2025",
  category: "TVC",        // 决定归到哪个分类
  vertical: false,        // 竖版 true / 横版 false
  poster: "./images/c001.jpg",
  video: "https://.../videos/001.mp4",
  desc: "简介",
  featured: 1,            // 有值的会排在首页，数字越小越靠前
}
```

### 首页展示规则

每个分类的首页只显示 **4 条**，由 `featured` 字段决定顺序（1、2、3、4）。

没有 `featured` 的排在后面，点「查看全部 N 条」才能看到。

### 分类展示顺序

在 `index.html` 里搜 `CAT_ORDER`，改这个数组即可：

```js
const CAT_ORDER = ['TVC', '短剧', '采访', 'AI', '人设宣发', '信息流', '教程', '口播', 'Vlog'];
```

---

## 上传新视频的规则

1. 视频压成 720P / H.264 / faststart（用桌面的「视频转码工具」）
2. 传到 COS 的 `videos/` 目录
3. **文件名必须带前缀**，比如 `ai-008.mp4`、`tvc-020.mp4`
4. 绝对不要用 `001.mp4` 这种纯数字——会覆盖已有作品

> 曾经有过一次事故：AI 视频用 001~007 上传，覆盖了 7 条原作品，好在本地有备份才恢复。

---

## 避坑

| 问题 | 原因 |
|---|---|
| 视频点开黑屏 | 编码是 H.265，Chrome 播不了，要转 H.264 |
| 点开等半天才出画面 | 没做 faststart，moov 在文件尾 |
| 改了数据网页没变 | 只改了 works.js，没改 data/works.json |
| 视频 404 | COS 上文件名和链接不一致，或忘了上传 |
| 封面被标签挡住 | 卡片左上角只保留编号，其余标签已移除 |

---

## 技术栈

纯静态，无框架无构建。一个 HTML + 一份 JS 数据 + 一堆图片，可直接打开也能托管。
