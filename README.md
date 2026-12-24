# FC26 开档球探台 · 签人决策对比

> 《EA Sports FC 26》经理模式（Career Mode）开档选人、对比、补强的一站式网页工具。
> 纯静态页面，无后端、无构建、打开即用，已适配桌面与手机。

**在线体验**

- WorkBuddy 托管：<https://fc26-scout.app.workbuddy.host/?sharecode=VVH6UMSRM5>
- GitHub Pages：<https://willy0912.github.io/fc26-scout/>

![首页：球员列表与筛选](docs/preview_home.png)

---

## 这个工具能做什么

### 1. 球员库与筛选

- 收录 **18,405 名球员**的开档快照（2025-09-19，FC26 开档日），覆盖五大联赛、次级联赛与自由身球员。
- 每个球员包含：位置与细分位置、开档 OVR / 潜力 POT / 成长空间、身价、周薪、解约金、合同到期年份、年龄、惯用脚、身高体重、六维属性与全部细项属性、PlayStyles（徽章）、球员角色（Roles）。
- 支持按位置、联赛、国籍、年龄、OVR、POT、成长空间、身价、周薪、解约金、签人指数、球员角色/等级、口碑榜来源等几十个维度组合筛选和排序。
- **球队搜索**：搜索框支持英文队名、中文队名与常用简称（如 皇马 / 银河战舰 / 曼城 / 巴萨 / 拜仁 / 国米 / 上海海港 / 申花），直接筛出该队全部球员；英格兰四级联赛 92 队全部收录中文名，也支持按联赛中文名搜索（英超 / 英冠 / 英甲 / 英乙 / 西甲 / 德甲 / 意甲 / 法甲 / 葡超 / 荷甲 / 土超 / 美职联等）。「阵容诊断」里的球队下拉同样带搜索框，按联赛分组展示，输入球队名或联赛名即时过滤并切换球队。
- 内置快捷方案：**高潜力妖人**（≤21 岁 · 成长≥10）、**性价比捡漏**（成长≥6 · 身价≤30M）、**即战力**（OVR≥82）、**低薪即签**（周薪≤30K · OVR≥72）。

### 2. 多球员对比与深度对比

- 对比篮最多放 6 名球员，一键生成并排对比表：开档能力、成长曲线、位置适配、身价/周薪/合同、签人指数。
- 「深度对比」用雷达图对比六维与关键属性，并给出优劣差异提示。

### 3. 阵容诊断 & 补强推荐

- 载入你当前的球队阵容（或从示例球队开始），工具会按位置均衡、能力结构、年龄结构与合同风险给出诊断。
- 结合开档库给出可执行的补强目标，以及球员之间的**相似球员**推荐，方便找替代方案或平价版本。

### 4. 社区口碑榜

- 汇总 10 份公开社区榜单/推荐名单，映射到库内 **153 名球员**，标注上榜次数与来源。
- 可按榜单类别、来源筛选，与库内数值、身价直接交叉对照，快速识别「社区公认好用但数值不显眼」的球员。

### 5. 论坛原帖（小黑盒 · 百度贴吧 · Reddit）

- 抓取三个来源的真实玩家讨论：**80 个精选帖 / 2,357 条评论**（小黑盒 31 帖、百度贴吧 17 帖、Reddit r/FifaCareers 与 r/EASportsFC 32 帖），其中选人/妖人/开档相关 68 帖。
- 支持按来源、相关性筛选，按热度或回复数排序，关键词搜索帖子与评论，展开全文与整串评论。
- 自动识别帖子与评论中提到的球员，并跳转到库内对应球员资料卡；同时汇总「讨论中被点名最多的球员」。
- 汇总文档见 [docs/community_forum_digest.md](docs/community_forum_digest.md)，包含各来源热帖表、评论区点名球员、开档技巧与 Reddit 口碑对照。

![论坛原帖页](docs/preview_forum.png)

### 6. 移动端适配

- 390px 宽度下单列卡片、筛选控件自动换行、无横向溢出；手机浏览器可直接使用。

---

## 数据说明

| 数据 | 来源与口径 | 规模 |
| --- | --- | --- |
| 球员开档库 | SoFIFA FC26 开档日快照（2025-09-19，update 4），字段与开档一致 | 18,405 人 × 38 项 |
| PlayStyles | EA FC26 徽章全量数据 | 覆盖库内球员 |
| 球员角色（Roles） | 社区整理，仅覆盖部分球员，页面已标注 | 26 种角色 / 123 人 |
| 社区口碑榜 | 10 份公开推荐榜单/名单手工映射 | 153 人 |
| 论坛原帖 | 小黑盒、百度贴吧、Reddit（经 Redlib 前端）公开帖与评论 | 80 帖 / 2,357 条评论 |

几点说明：

- 开档数据为 2025-09-19 快照，EA 后续更新或赛季推进后部分数值会变化，这是开档工具的正常口径。
- 身价、周薪均为开档默认值，单位见页面标注；不同存档会因联赛、球队、谈判浮动。
- 女足球员不在当前男足开档库内，帖子里提到的女足球员不会命中资料卡。
- 论坛内容为玩家个人观点，仅供参考；「被点名最多」不等于强度定论。

---

## 本地运行

仓库是纯静态文件，不需要安装依赖、不需要联网。

```bash
git clone https://github.com/willy0912/fc26-scout.git
cd fc26-scout
# 方式一：直接双击打开 index.html
# 方式二：起一个本地静态服务
python -m http.server 8080
# 然后访问 http://localhost:8080
```

目录结构：

```
fc26-scout/
├─ index.html                      # 全部界面、样式与交互逻辑（单文件）
├─ data/
│  ├─ fc26_data.js                 # 18,405 人开档库 + PlayStyles + Roles + 口碑榜
│  └─ community_forum_posts.js     # 三源论坛精选帖与评论、球员提及索引
├─ docs/
│  ├─ preview_home.png
│  ├─ preview_forum.png
│  └─ community_forum_digest.md    # 社区讨论汇总文档
└─ README.md
```

技术栈：原生 HTML + CSS + JavaScript，无框架、无第三方依赖、无后端。
论坛搜索/筛选、对比篮、阵容诊断都在浏览器本地完成，数据文件由 `window.FC26_DATA` 与 `window.FC26_FORUM` 注入。

---

## 更新数据

抓取与构建脚本不包含在本仓库（依赖本机 Chrome 会话与反爬处理），如需更新：

- 开档库更新：等待新的 SoFIFA 快照后重新导出 `data/fc26_data.js`（字段结构保持不变即可直接替换）。
- 论坛原帖更新：重新抓取小黑盒、百度贴吧、Reddit 后按现有结构生成 `data/community_forum_posts.js`。

替换 `data/` 下对应文件、刷新页面即可，无需改动 `index.html`。

---

## 已知限制

- 球员角色仅 123 人有数据，其余显示「未收录」。
- 部分论坛提到的球员因译名、转生或已退役/换届无法命中库内的名字（如 Gonzalo Plata、Gilberto Moya 等）会以未匹配状态显示。
- 帖子图片内容无法文本化，只保留文字与评论。
- 本工具不接入游戏进程，不会修改存档，也不提供任何联机功能。

---

## 免责声明

本项目为第三方爱好者工具，与 Electronic Arts、EA SPORTS、SoFIFA、小黑盒、百度贴吧、Reddit 均无关联。所有球员名称、俱乐部名称与相关商标归各自权利人所有。数据与社区内容仅用于学习交流和个人游戏参考，请勿用于商业用途。

## English

A static, mobile-friendly scouting workbench for EA Sports FC 26 Career Mode: compare 18,405 players from the opening-day snapshot, diagnose your squad and get signing suggestions, browse community reputation lists, and read real player discussions from Xiaoheihe, Baidu Tieba and Reddit (80 posts / 2,357 comments) with player mentions linked back to the database. Pure HTML/CSS/JS, no build step, no backend. Not affiliated with EA.
