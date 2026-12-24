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
- 自动识别帖子与评论中提到的球员，并汇总「讨论中被点名最多的球员」；点球员名直接进入其球员主页。
- 汇总文档见 [docs/community_forum_digest.md](docs/community_forum_digest.md)，包含各来源热帖表、评论区点名球员、开档技巧与 Reddit 口碑对照。

![论坛原帖页](docs/preview_forum.png)

### 6. 球员主页与头像

- 点击任意球员姓名（球员名单、移动端卡片、社区口碑榜、论坛球员标签、深度对比、阵容补强推荐、相似球员）都会打开 **球员主页**：大头像、俱乐部/联赛/国籍/年龄/身高体重、12 项核心数据、六维雷达、位置适配评分、34 项详细属性、PlayStyles、球员角色与加速类型、开档后评分与角色变动、口碑来源、论坛讨论、相似球员。
- 主页里可一键加入对比篮、在名单中定位，或点相似球员直接切换主页；支持 `#p<球员ID>` 直链打开（如 `#p277643`）。
- **头像**：全库 18,405 人均有头像地址，主源为 FUTBIN CDN（160px），备源为 FIFA Index（64px / 128px），缺图时回退为姓名首字母；口碑榜、论坛、阵容推荐里也带迷你头像。口碑榜 153 人 + 论坛提及 + OVR/POT 头部共 443 名重点球员的头像已本地缓存到 `data/avatars/`，离线也能显示。

![球员主页](docs/preview_profile.png)

### 7. 无效输入提醒（弹窗「你输入了一个滚木」）

- 输入明显不合理的数据时，页面底部会滑出一个带滚木图标的提醒弹窗 **「你输入了一个滚木」**，副文案说明具体问题和已恢复的值：
  - 数字框越界 / 不是整数 / 负数 / 非数字（如 OVR 填 150、身价填 12.5、周薪填 -5、预算填 -3），失焦或回车时校验，自动退回上一次有效值（没有则回到「不限」），并让输入框抖动标红；
  - 年龄区间冲突（最小年龄 > 最大年龄），提示冲突区间并把刚改的那一项退回；
  - 搜索框只有标点/符号（如 `!!!`）、关键词超过 40 字符；
  - 「阵容诊断」的球队搜索离开输入框仍没有匹配球队时，提示未找到该队并建议中文名 / 英文名 / 联赛名。
- 彩蛋：在任意搜索框输入 `滚木`（或 `gunmu`、`the log`），会弹出金色版「你输入了一个滚木」——🪵 2 费 · 复仇滚木：对地面目标造成范围伤害，不参与筛选球员。
- 自动消失（约 2.8–3.4 秒），不阻挡点击，支持 `prefers-reduced-motion` 关闭动画。

### 8. 移动端适配

- 390px 宽度下单列卡片、筛选控件自动换行、无横向溢出；手机浏览器可直接使用。

---

## 数据说明

| 数据 | 来源与口径 | 规模 |
| --- | --- | --- |
| 球员开档库 | SoFIFA FC26 开档日快照（2025-09-19，update 4），字段与开档一致 | 18,405 人 × 38 项 |
| 球员头像 | FUTBIN / FIFA Index 公开球员图；443 名重点球员已缓存到  | 全库覆盖，缺图回退首字母 |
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
│  ├─ fc26_data.js                 # 18,405 人开档库 + PlayStyles + Roles + 口碑榜（file:// 离线时直接加载）
│  ├─ fc26_data.gz                 # 同上内容的纯 JSON gzip 压缩包（9.0MB → 2.4MB，网页线上加载用）
│  ├─ community_forum_posts.js     # 三源论坛精选帖与评论、球员提及索引
│  ├─ community_forum_posts.gz     # 同上内容的纯 JSON gzip 压缩包（0.31MB → 0.15MB）
│  └─ avatars/                     # 443 名重点球员的本地头像缓存（PNG）
├─ docs/
│  ├─ preview_home.png
│  ├─ preview_forum.png
│  └─ community_forum_digest.md    # 社区讨论汇总文档
└─ README.md
```

**加载优化**：线上（http/https）通过 `fetch` 并行下载两份 `.gz`，用浏览器内置 `DecompressionStream` 解压后 `JSON.parse`，并用 Cache Storage 缓存压缩包（二次打开直接读本地缓存，不再下载）；首屏加载期间显示「正在加载 18,405 名球员的数据…」遮罩与实时下载进度（已下载 MB / 总 MB），下载卡住超过 30 秒没有新数据会自动中止并回退原始脚本。不支持 `DecompressionStream`、离线双击（`file://`）或 `.gz` 缺失时，自动回退为加载原始 `.js` 文件，功能完全一致。

技术栈：原生 HTML + CSS + JavaScript，无框架、无第三方依赖、无后端。
论坛搜索/筛选、对比篮、阵容诊断都在浏览器本地完成，数据文件由 `window.FC26_DATA` 与 `window.FC26_FORUM` 注入。

---

## 更新数据

抓取与构建脚本不包含在本仓库（依赖本机 Chrome 会话与反爬处理），如需更新：

- 开档库更新：等待新的 SoFIFA 快照后重新导出 `data/fc26_data.js`（字段结构保持不变即可直接替换）。
- 论坛原帖更新：重新抓取小黑盒、百度贴吧、Reddit 后按现有结构生成 `data/community_forum_posts.js`。

替换 `data/` 下对应文件后，需要把新的 JSON 内容重新压成 `.gz`，并把 `index.html` 里加载器脚本中的版本号 `V='2026-12-24a'` 改一下（让浏览器丢弃旧缓存），再刷新页面即可。生成命令示例：

```bash
node -e "const fs=require('fs'),z=require('zlib');const f=(src,p,out)=>{let t=fs.readFileSync(src,'utf8').trim().slice(p.length).replace(/;$/,'');JSON.parse(t);fs.writeFileSync(out,z.gzipSync(Buffer.from(t),{level:9}))};f('data/fc26_data.js','window.FC26_DATA=','data/fc26_data.gz');f('data/community_forum_posts.js','window.FC26_FORUM=','data/community_forum_posts.gz')"
```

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
