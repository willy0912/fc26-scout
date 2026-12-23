# FC26 社区论坛推荐贴 & 评论抓取汇总

抓取日期：2026-12-24（北京时间）
数据文件：`data/community_forum_posts.json`（完整原文）、`community_forum_posts.js`（网页工具「论坛原帖」标签页用）
原始抓取件：`data/scrape_xhh_posts.json`、`data/scrape_tieba_detail_raw.json`、`data/scrape_reddit_posts.json`（Reddit 帖子全文+评论）、`data/scrape_reddit_search_raw.json`（Reddit 搜索原始列表）

> 说明：内容是抓取时刻各帖子页面上的公开文字（正文 + 评论/楼层），含玩家个人主观观点；
> 以图片形式发布的正文/评论无法文本化，只保留 `[图片]` 标记。
> 评论区里中文音译的球员名，括号内为按开档库（18,405 名男足球员）人工核对的英文名与开档 OVR/POT。

---

## 一、抓了什么、怎么抓的

| 来源 | 抓取方式 | 结果 |
|---|---|---|
| **小黑盒**（xiaoheihe.cn，网页版社区） | 站内搜索接口（`general/search/v1`，关键词 22 组：`fc26 妖人 / 推荐 / 小妖 / 经理模式 / 开档 / 潜力 / 青训 / 性价比 / 捡漏 / 转会 / 中锋 …`）+ 帖子详情/评论接口（`bbs/app/link/tree`） | **31 帖 / 886 条评论**；另有 29 个候选帖因接口限流（`show_captcha`）未抓到正文 |
| **百度贴吧 fc26吧** | 吧内搜索（`妖人/推荐/经理模式/开档/小妖/潜力/性价比/青训/培养…` 29 个关键词）+ 翻吧内前 15 页（449 帖）挑选相关帖，再逐帖抓首楼 + 回复楼层 | 扫描 449 帖 + 21 个搜索命中帖 → 保留 **17 个经理模式/选人相关帖**（其余 34 帖存于完整 JSON，未在工具默认视图展示） |
| **Reddit**（r/EASportsFC 的 CAREER 标签 + r/FifaCareers） | 直连 reddit 被本机 IP 封锁（403），改用 Redlib 公共前端（`red.artemislena.eu`，Anubis 工作量证明）由 headless Chrome 驱动；38 组站内搜索（`wonderkid / hidden gems / signings / free agent / regen / youth academy / bargain / budget / must sign / fc26 / fc 26 …`，`sort=top`，时间不限但只保留 2025-09-01 以后）→ 96 帖去重 → 按相关性与热度取 31 帖（+1 条首轮残留）抓正文与整串评论 | **32 帖 / 1401 条评论**（r/FifaCareers 29 · r/EASportsFC 3），其中推荐/妖人相关 **23 帖** |

合计（网页工具「论坛原帖」展示的精选集）：**80 帖 / 2357 条评论**（小黑盒 31 + 贴吧 17 + Reddit 32），其中推荐/妖人/开档相关 **68 帖**；另有贴吧 34 个未精选帖（UT/求助/水帖等）只保留在完整 JSON 里。

技术备注（下次续抓用）：
- 小黑盒：直接 curl 会被 403，但网页版搜索/帖子接口用真实浏览器会话里带 `hkey/nonce/_rnd` 的签名 URL 做模板即可重放；**频率稍高就返回 `status:"show_captcha"`（约 5–10 次请求后触发）**，需冷却 2–5 分钟并放慢到 10 秒/次。
- 贴吧：headless Chrome 会被「百度安全验证」拦截；**有界面的 Chrome** + 首次验证后，在页面上下文里 `fetch()` 站内接口可正常返回；帖子正文接口 `POST /c/f/pb/page_pc` 的 `sign` 参数与参数绑定，伪造会报 `110001 未知错误`，所以帖子正文用「浏览器打开帖子页 + 抓响应」的方式获取。
- Reddit：主站 `www.reddit.com`、`old.reddit.com`、`api.reddit.com` 在本机网络下均 403（headless/有界面 Chrome 都被 "blocked by network security"）；改走 Redlib 实例 `red.artemislena.eu`，headless Chrome 打开页面自动通过 Anubis 计算题后逐页导航抓 HTML（约 5–9 秒/页，偶发连接重置，脚本自动重试 4 次）。
- NGA、贴吧全局搜索（非吧内）在本站网络下仍会被验证码/登录拦截，未纳入。外网其它论坛：Operation Sports（Cloudflare 人机验证，有界面 Chrome 等 35 秒仍未过）、EA Answers HQ、Soccergaming、GameFAQs、FUTBIN、Futwiz、Futhead、Neoseeker 均 403（Cloudflare/Akamai）；FIFPlay 可访问但为新闻/攻略站，不是论坛，未纳入。

---

## 二、小黑盒：高热度/高价值原帖（按回复数排序）

| 帖子 | 日期 | 回复/赞 | 核心内容 |
|---|---|---|---|
| [超好用！经理模式纯观赛滑块推荐！球员不再是智障](https://www.xiaoheihe.cn/app/bbs/link/171353433) | 2025-12-24 | 323 / 481 | 纯观赛党最热帖：跑动频率 99、防线长度 49（"不要超过 49，想提高防守就降低"），难度选终极 + 自定义 + 打开真实性功能；球员会前插、倒三角、偶尔远射，减少互相倒脚不射门。 |
| [回顾FIFA16中的高潜小将，在FC26有谁兑现天赋？又有谁蹉跎岁月？](https://www.xiaoheihe.cn/app/bbs/link/166522643) | 2025-10-13 | 97 / 365 | 长文逐个盘点 FIFA16 的 U20 高潜小将（蒂勒芒斯、奥里吉、阿森西奥、斯特林等）在 FC26 的成长与兑现度；评论区热议"潜力兑现"该怎么衡量。 |
| [fc26补丁推荐](https://www.xiaoheihe.cn/app/bbs/link/195583128) | 2026-10-31 | 91 / 35 | 传奇汉化 + 世界杯/欧洲杯/亚冠真实化大补、经理模式优化、AI 智能化、脸补/赛制/球衣整合包。 |
| [告别倒脚，告别平局，告别系统局，我找到了解决办法！](https://www.xiaoheihe.cn/app/bbs/link/190143072) | 2026-09-07 | 88 / 183 | 观赛战术板：中锋跑位回撤到中场策应、前腰靠后做组织核心不前插、双 B2B 后腰、一侧三后卫另一侧边翼卫、边锋内切、进场后战术选"进攻"；前场三叉戟要速度快 → 大量直塞。 |
| [这经理模式是人啊](https://www.xiaoheihe.cn/app/bbs/link/197567510) | 2026-11-22 | 58 / 25 | 吐槽帖（随机事件/伤病/士气），评论区共鸣多。 |
| [经理模式第二年](https://www.xiaoheihe.cn/app/bbs/link/185286986) | 2026-07-08 | 63 / 18 | 原版无补丁、剩 1 亿预算求补强（正文以阵容图为主）。 |
| [天才青训](https://www.xiaoheihe.cn/app/bbs/link/187776307) | 2026-08-10 | 57 / 14 | 晒刷出的青训天才（图为主）。 |
| [新开档！梅老板下个赛季见](https://www.xiaoheihe.cn/app/bbs/link/167583536) | 2025-10-29 | 37 / 20 | 娱乐向热帖：开档把梅西签到皇马/曼联组"绝代双骄"（评论区：梅西踢一两个赛季就退役）。 |
| [一人说一个新手时期玩经理模式产生的误解](https://www.xiaoheihe.cn/app/bbs/link/181083312) | 2026-05-09 | 43 / 7 | 评论区避坑合集：例如"以为解约金 = 身价 + 解约金"导致功勋队长被 4M 解约金挖走等。 |
| [阿根廷左右后卫双子星](https://www.xiaoheihe.cn/app/bbs/link/185360854) | 2026-07-09 | 36 / 18 | 晒刷出的 14 岁左右边卫双胞胎（7 徽章、左右脚），评论区交流青训刷人/练边卫掉潜力的问题。 |
| [经理模式好用的球员](https://www.xiaoheihe.cn/app/bbs/link/186052920) | 2026-07-18 | 35 / 5 | **评论区点名帖**：巴尔德、胡戈·拉松、埃梅里、乌多吉、马泰·斯梅茨、布阿迪、阿德耶米、尼科·帕斯、埃利奥特·安德森、王钰栋、范德恩、普比尔、伦纳德·卡尔等（详见第四节）。 |
| [fc26经理模式青训攻略公式篇2.2](https://www.xiaoheihe.cn/app/bbs/link/177023161) | 2026-03-12 | 35 / 37 | 青训潜力评级公式（如 `a+b>180` 且能力值 m≥60 才保证"天才"）、何时提首发、如何利用本代动态潜力涨评级；评论区补充：青年发展速度选"快速"、青训比赛不涨评分等。 |
| [xdm有好的女球员推荐吗？](https://www.xiaoheihe.cn/app/bbs/link/187867872) | 2026-08-11 | 33 / 2 | 评论区女足球员点名：吉哈罗（后腰最舒服）、布兰德、皮娜、邦马蒂、摩根、查温加、莱彻、Sawa、Scott 等。 |
| [前几期爱将集合新档](https://www.xiaoheihe.cn/app/bbs/link/189376725) | 2026-08-29 | 28 / 10 | 作者历期"爱将"汇总；评论区：埃梅加（斯特拉斯堡 195cm 高中锋，约 2000 万）、Tzolakis、Fruk、费洛霍尔特（波尔图）、埃梅里、德阿拉斯卡埃塔（免签）、"前堂大然"（伪九）。 |
| [全青训小妖参上](https://www.xiaoheihe.cn/app/bbs/link/178839213) | 2026-04-08 | 28 / 7 | 全青训阵容展示（图为主）。 |
| [大家可以分享下FC26小妖及阵容吗](https://www.xiaoheihe.cn/app/bbs/link/178436824) | 2026-04-02 | 27 / 25 | 冷门小妖求推荐帖，评论区：罗德里戈·莫拉、帕斯、谢什科、阿德耶米、加纳乔、加维、马拉（科隆左边锋"小C罗"）、阿姆斯特朗（埃弗顿，适合后腰）、迪奥（科莫，潜力 90 带搓射）、Endrick（首季租借里昂）、拉门斯（曼联门将）、哈托。 |
| [fc26经理模式到底咋玩啊，求大佬指导](https://www.xiaoheihe.cn/app/bbs/link/170976668) | 2025-12-19 | 34 / 9 | 新手转会/谈薪问答：买人先往下砍约 1/4 再微调、卖人贴着市场价向上加并看"紧张度"；买人要先派球探探查（探查后显示评分与要价）；工资参考队内同位置同能力球员，可"低薪+高奖金"；体力可在开档设置为"始终为满"。 |
| [FC26经理模式薪资](https://www.xiaoheihe.cn/app/bbs/link/198438455) | 2026-12-03 | 22 / 3 | 压薪资经验：先保证队内同角色（关键/重要）没有高薪，再按能力分层给薪；给了一个高薪大牌（如 18 万周薪）后全队要价都会被抬高；奖金给高一点可压低周薪。 |
| [这代经理模式真是依托啊啊](https://www.xiaoheihe.cn/app/bbs/link/176980990) | 2026-03-11 | 20 / 4 | 轮换球员闹上场时间/士气爆炸的吐槽。 |
| [这些转生球员太吓人了吧](https://www.xiaoheihe.cn/app/bbs/link/173296348) | 2026-01-12 | 19 / 7 | 转生/青训假人 18–19 岁就上亿身价；评论提到本代是动态潜力（状态好数据好会继续涨）。 |
| [天才！](https://www.xiaoheihe.cn/app/bbs/link/183621573) | 2026-06-16 | 28 / 12 | 英乙开局、两星青训球探挖到宝（图为主）。 |
| [fc26经理模式里最喜欢的两位爱酱](https://www.xiaoheihe.cn/app/bbs/link/176929849) | 2026-03-10 | 12 / 10 | 两位"爱将"：Fruk（开档冬窗自由身，前锋能射能传，半赛季场均造 1.4 球，也能踢中场）与"小麦"（全场位置都能踢的六边形中场）。 |
| [经理模式](https://www.xiaoheihe.cn/app/bbs/link/186973001) | 2026-07-30 | 33 / 2 | 晒阵容问"为什么赢不了球"，评论指"中场太软"。 |
| [和油门 我的阵容毕业了吗](https://www.xiaoheihe.cn/app/bbs/link/187601102) | 2026-08-08 | 26 / 6 | 4-3-3(4) 毕业阵容点评（亨利、小罗、莫德里奇、德容等）。 |
| [26经理模式的一些经验分享](https://www.xiaoheihe.cn/app/bbs/link/166388881) | 2025-10-11 | 23 / 59 | 纯观赛党：26 防守强度比 25 强很多；战术预设能吃满助教加成；"高位 + 反击"是版本答案，平衡进攻容易便秘；后场反击直塞能打穿 AI。 |
| [太久没玩了经理模式这个怎么填](https://www.xiaoheihe.cn/app/bbs/link/187620066) | 2026-08-08 | 16 / 15 | 回坑求助（青训/阵容界面怎么填）。 |
| [一人来一个经理模式好用的小妖](https://www.xiaoheihe.cn/app/bbs/link/170302109) | 2025-12-09 | 14 / 18 | 评论区接龙：布鲁日 Ordoñez（CB 潜力 87）、拉松、哈托（78 一个半赛季到 90）、乌尊（法兰克福影锋，便宜）、武什科维奇、Nico Paz、伊尔迪兹、Nypan、帕丰迪、科斯图拉斯、迪朗维尔、胡桑诺夫、Bah（本菲卡）。 |
| [求fc26小球队推荐](https://www.xiaoheihe.cn/app/bbs/link/173076260) | 2026-01-08 | 57 / 17 | 小球队开档推荐帖：评论区提到奥尔德姆竞技（英乙）、科莫（意甲）、拉科鲁尼亚（西乙）、朴茨茅斯等；主流意见是"看队服/球场顺眼就选""英超英冠挑最弱的从英乙爬"。 |
| [小妖](https://www.xiaoheihe.cn/app/bbs/link/173627906) | 2026-01-17 | 12 / 15 | 开档买小妖体验（图为主，引用"老麦"的清单）。 |
| [fc26经理模式观赛战术推荐](https://www.xiaoheihe.cn/app/bbs/link/188407365) | 2026-08-18 | 9 / 17 | 4-2-1-3 边锋战术：顺足内锋（努萨/昆达，或吉滕斯+福登）、伪九号凯恩、经典 10 号位法里亚斯、凯塞多 + 基米希（小妖选霍尔特）、两个进攻型边翼卫 Hato + Read。 |

---

## 三、百度贴吧 fc26吧：结论与有价值帖

**结论：fc26吧（关注 1.8W、帖子 29.3W）近期内容以 UT（进化/开包/SBC/周赛）和各类求助（闪退、MOD、手柄、卡顿）为主，经理模式"妖人/推荐"类帖子非常少**。翻了吧内前 15 页 449 个主题帖，能留下的经理模式讨论约 17 个，且回复多在 0–14 条。

值得看的帖：

| 帖子 | 日期 | 回复 | 内容 |
|---|---|---|---|
| [这算毕业了吗(新手)](https://tieba.baidu.com/p/11034217016) | 2026-09-18 | 14 回 | 新手求阵容改进，评论区吐槽"右边后卫实在找不到好用的"。 |
| [末期玩了挺长时间，但是我就没明白那些扭子](https://tieba.baidu.com/p/11007552986) | 2026-09-08 | 11 回 | 边路"扭子"一扭，后防四人同时变傻的机制吐槽。 |
| [这代经理模式如何调整转会费跟薪资预算比例](https://tieba.baidu.com/p/11174572167) | 2026-11-07 | 8 回 | 询问本代是否还有转会费/薪资预算分配滑块。 |
| [ps5平台回坑受伤5-6百万求推荐球员](https://tieba.baidu.com/p/10376518287) | 2026-01-07 | 8 回 | 4231 边前卫、不用女足、无 SBC 卡的买人推荐。 |
| [fc26的经理模式怎么这么难啊](https://tieba.baidu.com/p/11188275712) | 2026-11-11 | 3 回 | 开档莱斯特城，升超卖小妖、3.7 亿违约金签凯恩、第三年薪资泄露被巴黎强挖。 |
| [新人，经理模式求问，球员士气低糜](https://tieba.baidu.com/p/11004296038) | 2026-09-07 | 4 回 | 19 岁 85–90 潜力主力仍闹离队，士气/合同机制问答。 |
| [问一下这个青训小将怎么样](https://tieba.baidu.com/p/11008570722) / [中国籍超级天才横空出世～](https://tieba.baidu.com/p/11142302507) | 2026-09 / 2026-10 | 3 回 / 2 回 | 青训刷人晒图与徽章讨论。 |
| [问一个进攻场景](https://tieba.baidu.com/p/11018417257) | 2026-09-12 | 8 回 | 前腰持球、后腰压迫时的出球选择讨论。 |
| [怎么防人机禁区游龙打乒乓？](https://tieba.baidu.com/p/11099306615) | 2026-10-12 | 4 回 | 最高难度人机禁区游龙防守求助。 |

> 贴吧的"攻略/推荐"内容明显往小黑盒和 B 站迁移了；本次抓到的高价值推荐基本都来自小黑盒。

---

## 四、评论区被点名的球员（按帖子热度归并）

> 名字是玩家原话里的写法；括号内为按开档库核对的英文名与开档 OVR/POT（库内无女足，女足球员标"库外"）。

### 中前场 / 妖人

| 玩家提到 | 库内对应 | 开档 | 评论原话/理由 |
|---|---|---|---|
| 尼科·帕斯 | Nico Paz（科莫） | 79 / 89 | "有身高有盘带"；"从 24 用到 26"；多人推荐 |
| 谢什科 | B. Šeško（曼联） | 80 / 88 | 好用；高中锋 |
| 杜埃 | D. Doué（巴黎） | 85 / 91 | 好用 |
| K77 | K. Kvaratskhelia（巴黎） | 87 / 90 | 好用 |
| 埃梅里 | W. Zaïre-Emery（巴黎） | 80 / 87 | "徽章多、手感也好、还年轻，中场后腰都可以" |
| 胡戈·拉松 | H. Larsson（法兰克福） | 78 / 87 | "模型和技能给得很好"；B 站康指导"爱酱" |
| 马泰·斯梅茨 | M. Smets（亨克） | 76 / 86 | "184cm、7 徽章，初始后卫，改后腰特别强" |
| 布阿迪 | A. Bouaddi（里尔） | 75 / 86 | "加强了，多了两徽章，这版本很强" |
| 阿德耶米 | K. Adeyemi（多特） | 81 / 86 | "这版本很强"；"也算好用" |
| 罗德里戈·莫拉 | Rodrigo Mora（波尔图） | 76 / 89 | "有技能的那个莫拉"；"潜力 90+、徽章多" |
| 迪奥 | A. Diao（科莫） | 76 / 87 | "潜力 90，有三个徽章（主要是有搓射）" |
| Endrick | Endrick（皇马） | 77 / 91 | "潜力 90+，位置多、徽章也多，首季租借里昂" |
| 马拉 | S. El Mala（科隆） | 68 / 84 | "德甲科隆的小妖，左边锋小 C 罗，模型和属性都不错" |
| 乌尊 | C. Uzun（法兰克福） | 74 / 83 | "有盘带有射门，打影锋特好用，开档只要几百万" |
| 伊尔迪兹 | K. Yıldız（尤文） | 79 / 89 | 很多人推荐 |
| Nypan | S. Nypan（米德尔斯堡） | 69 / 86 | "手感好，还便宜" |
| 帕丰迪 / 科斯图拉斯 / 迪朗维尔 / 胡桑诺夫 | S. Pafundi（桑普 68/84）、C. Kostoulas（布莱顿 72/85）、J. Duranville（多特 72/87）、A. Khusanov（曼城 77/85） | — | "一人来一个好用的小妖"接龙 |
| 埃梅加 | E. Emegha（斯特拉斯堡） | 78 / 83 | "年轻高潜力，舍斯科同款 195 模型，两千万左右能拿下" |
| 费洛霍尔特 | V. Froholdt（波尔图） | 71 / 82 | "真我的爱将"；观赛战术帖推荐的后腰小妖"霍尔特" |
| 德阿拉斯卡埃塔 | 库外/免签 | — | "毕竟是免签" |
| 阿姆斯特朗 | 待核（埃弗顿，可后腰/中前卫） | — | "第二个赛季免签，练到 79 被曼联付解约金买走" |
| Ordoñez（布鲁日） | J. Ordoñez（布鲁日） | 75 / 86 | "CB，潜力 87" |
| 拉门斯 | S. Lammens（曼联） | 78 / 87 | 门将，潜力 80+ |
| Tzolakis / Fruk | K. Tzolakis（奥林匹亚科斯 79/86） / T. Fruk（75/80） | — | 爱将提及 |
| 伦纳德·卡尔 | 开档库未收录 | — | "拜仁的伦纳德卡尔，体能贼差，自己看着办" |

### 边后卫 / 中卫 / 后腰（战术帖与评论）

| 玩家提到 | 库内对应 | 开档 | 评论原话/理由 |
|---|---|---|---|
| 巴尔德 | Balde（巴萨） | 83 / 87 | "进攻型左后卫，攻得上去回防及时，同位置第一梯队速度" |
| 乌多吉 | D. Udogie（热刺） | 80 / 84 | "打边翼卫贼好用，进了好多绝杀球" |
| 哈托 | J. Hato（切尔西） | 78 / 89 | "78 分一个半赛季能到 90"；战术帖首发左翼卫 |
| 里德 | G. Read（费耶诺德） | 75 / 88 | 战术帖首发右翼卫 |
| 武什科维奇 | L. Vušković（汉堡） | 72 / 87 | "感觉目前世界足坛潜力最高的中卫" |
| 范德恩 | M. van de Ven（热刺） | 82 / 85 | "速度高还一米九" |
| 普比尔 | Pubill（马竞） | 73 / 82 | 评论区点名 |
| 王钰栋 | Wang Yudong（浙江） | 60 / 75 | "前腰位置速度最快" |

### 女足球员（评论点名；本开档库仅男足，均标库外）

吉哈罗（CDM"目前最舒服"）、布兰德（"又好看又能踢"）、皮娜、邦马蒂、摩根、查温加（"98 的查温加"）、莱彻（荷兰前锋，99 速度进化卡）、Sawa、Scott（后腰）。

### 战术/滑块类共识

- **纯观赛滑块**（323 回帖）：跑动频率 99；防线长度 49 且不要超过 49；难度"终极 + 自定义"并打开真实性功能。
- **观赛战术板**（88 回帖 & 9 回帖）：中锋回撤/伪九、前腰组织、双 B2B 后腰、一侧三后卫 + 另一侧边翼卫、边锋内切、比赛里战术选"进攻"；"高位 + 反击"是版本答案。
- **青训**：动态潜力受能力值与年龄影响；青年发展速度可设"快速"；"天才"评级与 `a+b>180` 及能力值阈值有关（原帖为图片公式表）。

---

### 谈薪 / 签约 / 成长小技巧（小黑盒评论区整理）

- **买人**：先派球探探查，探查报告会给出评分、数据和大概要价；谈判时可以比探查价格再低一点，一般先往下砍约 1/4 再微调，砍太狠直接谈崩。
- **卖人**：贴着市场价往上加点，观察对方"紧张度"再调整，通常能拿到 B 以上评价。
- **谈薪**：参考队内同位置同能力球员的周薪；全队没有 80+ 时球员要价低，一旦签了高薪大牌会把整体要价抬高；"低薪 + 高奖金"更容易压总成本；有玩家用这套把平均 86.5 的首发压到最高 5 万多周薪。
- **其他**：开档设置里可把首发体力设为"始终为满"（降难度）；本代潜力是动态的，年轻球员比赛多、数据好会继续涨；球员士气/上场时间与"角色定位"挂钩，轮换不当会闹离队。

### 新抓到的小黑盒帖补充（除上方表格外）

- 「求fc26小球队推荐」评论区还提到：选队主要看"有没有真实球场/队服好不好看"；低级别联赛到后期假脸多。
- 「fc26经理模式到底咋玩啊」评论区推荐看 B 站 UP 主"shaddy"的 FC 系列交易教学；另有"开个豪门档把所有选项难度调到最低先熟悉操作"的新手建议。

---

## 五、外网论坛：Reddit（r/EASportsFC · r/FifaCareers）

英文社区（主要是 r/FifaCareers）对 FC26 经理模式的讨论重心和国内社区不太一样：**聊机制（动态潜力、青训产出、外租涨分）多于列名单**，但几个点名帖的含金量很高。

### 高热度/高价值帖（按点赞排序节选）

| 帖子 | 日期 | 赞 / 评论 | 内容要点 |
|---|---|---|---|
| [Who is your "must sign" player in a manager career starting as a lower division team?](https://www.reddit.com/r/FifaCareers/comments/1uupga3/who_is_your_must_sign_player_in_a_manager_career/) | 2026-07-12 | 664 / 140 | 低级别开档必签：**Toni Fruk**（自由身，122 赞）霸榜；**Hugo Larsson**（法兰克福，被称 bonkers、能拿金球）；**Rodrigo Mora**（强但体力 59 起步，需练）；**Oscar Højlund**（法兰克福，11 赞）；Gonzalo Plata；Colby Donovan；Michael Noonan；Mladen Jurkas（自由身 17 岁门将 67/83）；Samson Tovide。评论共识： EFL2 很多球员不愿意转会，**先租后买（loan with buy option）**绕着签；葡萄牙联赛"一堆低解约金小妖愿意外租"。 |
| [FC26 favourite hidden gems?](https://www.reddit.com/r/FifaCareers/comments/1shtfqd/fc26_favourite_hidden_gems/) | 2026-04-10 | 270 / 17 | 手感型妖人：**Jayden Addai**（68 起步、Como）、**Conrad Harder**（RB Leipzig，"最 OP 前锋"）、**Zine**（AEK，快速灵活前锋）、**Alfie Devine**、**Gilberto Moya**、Daniel James。 |
| [Who has been your best bargain signing so far?](https://www.reddit.com/r/FifaCareers/comments/1qf4tli/who_has_been_your_best_bargain_signing_so_far/) | 2026-01-17 | 21 / 37 | **墨西哥自由球员**（高赞：低工资、低级别赛区即战力）；**Toni Fruk**、**Gil Mora**；**Jorthy Mokio**（700k 签下）；**Rio Ngumoha**（两三百万）；Thiago Almada；**Endrick**（4000 万以下都是赚）；**Alex Prass**（400 万从霍芬海姆挖来，练成 84 半边中场）；Jeremy Agbonifo。 |
| [Who is your FIFA "hidden gem" that made it to the World Cup?](https://www.reddit.com/r/FifaCareers/comments/1uc6wxt/who_is_your_fifa_hidden_gem_that_made_it_to_the/) | 2026-06-22 | 66 / 53 | **Nestory Irankunda**（高赞）、Elijah Just、**Antonio Nusa**（FIFA23 起就在签）、**Lucas Bergvall**、Liberato Cacace、Gilson Benchimol、Rafael Leão（FIFA19 妖人）。 |
| [The Belgium Pro League is amazing 🇧🇪](https://www.reddit.com/r/FifaCareers/comments/1xmt8tt/the_belgium_pro_league_is_amazing/) | 2026-11-03 | 194 / 15 | 比利时联赛被低估：**Club Brugge** 尤其多好货（Tzolis、**Tresoldi**、Vetlesen、De Cat）；评论区补：葡萄牙联赛、丹麦 Superliga（3F）同理，适合早期淘宝。 |
| [Might be the best pregen I've seen in my life](https://www.reddit.com/r/FifaCareers/comments/1v2uydt/might_be_the_best_pregen_ive_seen_in_my_life/) | 2026-07-21 | 590 / 55 | 第 6 赛季刷到 98 总评 Pedri 转生（pregen）：社区叫它 "pregen/regens"，会随机带离谱高潜力，但 playstyles 经常缺。 |
| [4 years in the career mode and his still 74 overall, meanwhile 18yo regens spawn in at 86](https://www.reddit.com/r/FifaCareers/comments/1wzqw0v/4_years_in_the_career_mode_and_his_still_74/) | 2026-10-07 | 521 / 32 | 成长非线性：不踢比赛不涨；小联赛（MLS）涨得慢；官网后来更新称会调整 regen 过强的问题。 |
| [Player up +9 in 3 months after being sold](https://www.reddit.com/r/FifaCareers/comments/1vzmi8d/player_up_9_in_3_months_after_being_sold/) | 2026-08-27 | 416 / 35 | 卖掉/外租后离队球员反而暴涨（玩家多称"机制/glitch"）：可**外租再立刻召回**刷 +2~6。 |
| [I've played more than 10 hours of Career Mode since yesterday...](https://www.reddit.com/r/FifaCareers/comments/1wkqpgj/ive_played_more_than_10_hours_of_career_mode/) | 2026-09-19 | 419 / 137 | 长评：认为是"最好的一代 Career Mode"（真实性/对手吃牌等），但老 bug 仍在；球员会无预兆要求离队。 |
| [Academy Wonderkid with no playstyles ?](https://www.reddit.com/r/FifaCareers/comments/1ukcttf/academy_wonderkid_with_no_playstyles/) · [Did new FC26 update ruin Youth Academy?](https://www.reddit.com/r/FifaCareers/comments/1pgk91z/did_new_fc26_update_ruin_youth_academy_what_does/) | 2026-07 / 2025-12 | 216 / 20 · 21 / 14 | 青训产出：15 岁 "potential to be something special"（81–94）很常见但常无 playstyle；有玩家用**临时 playstyle glitch**（79→80 前给临时风格）或干脆不看重风格；更新后球探孩子会挂 "not willing to renew contract" 标签（无害），且看不到潜力标签。 |
| [Whats your favorite kind of signing?](https://www.reddit.com/r/FifaCareers/comments/1sw1b24/whats_your_favorite_kind_of_signing/) · [suggest me realistic signings+Rules for my hard Sampdoria save](https://www.reddit.com/r/FifaCareers/comments/1pfks1z/suggest_me_realistic_signingsrules_for_my_hard/) | 2026-04 / 2025-12 | 30 / 10 · 5 / 4 | 玩法向：从降级队捡漏、签 30+ 老将/自由身老将带青训、用"最多 75 总评/只花 70% 预算/周薪 ≤35k"这类自限规则玩真实感。 |

### 评论区点名球员（按开档库核对，FC26 开档 2025-09-19 快照）

| 球员 | 评论里的说法 | 库内开档（OVR/POT · 俱乐部 · 年龄 · 身价） |
|---|---|---|
| T. Fruk | "must sign" 122 赞；自由身、进球机器 | **75/80 · 自由身 · 24 岁 · 身价 0**（工具默认隐藏无身价，勾掉「隐藏无身价/自由身」可见） |
| H. Larsson | 法兰克福双人组；"bonkers"，能拿金球 | **78/87 · Eintracht Frankfurt · 21 岁 · €31.5M** |
| O. Højlund | 法兰克福打包 | **72/83 · Eintracht Frankfurt · 20 岁 · €5.0M** |
| Rodrigo Mora | 强，但起始体力 59，需 box-to-box 发展计划 | **76/89 · Porto（库内 R. Mora）· 19 岁** |
| C. Harder | "game 里最 OP 的前锋" | **74/85 · RB Leipzig · 20 岁 · €9.5M** |
| J. Addai | 68 起步但手感好、高潜 | **67/84 · Como · 19 岁 · €2.6M** |
| J. Mokio | 700k 拿下 | **70/89 · Ajax · 17 岁 · €3.8M** |
| R. Ngumoha | 两三百万，即插即用 | **68/88 · Liverpool · 16 岁 · €3.3M** |
| A. Devine | hidden gem | **70/84 · Preston North End · 20 岁 · €3.8M** |
| A. Prass | 400 万从霍芬海姆挖来练到 84 | **74/77 · Hoffenheim · 24 岁 · €5.5M** |
| J. Agbonifo | 可练到 87、手感好 | **66/78 · FC Basel · 19 岁 · €2.0M** |
| C. Donovan | 低级别签不到时先租后买 | **64/83 · Celtic · 18 岁 · €1.4M** |
| M. Noonan | 低级别可签 | **60/80 · Shamrock Rovers · 16 岁 · €0.7M** |
| N. Irankunda | 世界杯帖子最高赞 | **67/82 · Watford · 19 岁 · €2.4M** |
| A. Nusa | FIFA23 起就在签 | **76/88 · RB Leipzig · 20 岁 · €18.0M** |
| L. Bergvall | hidden gem | **77/87 · Tottenham · 19 岁 · €22.5M** |
| N. Tresoldi | 比利时联赛推荐 | **69/83 · Club Brugge · 20 岁 · €3.4M** |
| C. Tzolis | 已被阿森纳买走（例子） | **80/87 · Club Brugge · 23 岁 · €42.5M** |
| Endrick | 4000 万以下都是赚 | **77/91 · Real Madrid · 18 岁 · €24.5M** |
| Zine | 手感好、速度快 | **72/80 · AEK Athens · 22 岁 · €5.5M** |
| D. James | 边路很快、外脚背射门强 | **76/76 · Leeds United · 27 岁 · €8.0M** |
| L. Cacace | 新西兰边后卫，好手感 | **72/77 · Wrexham · 24 岁 · €3.3M** |
| H. Vetlesen | 练到 90 的中场 | **71/74 · Club Brugge · 25 岁 · €2.2M** |
| Gonzalo Plata / Gilberto Moya / Mladen Jurkas / Gil Mora | 评论区提名 | **库内未匹配到（多为转生/预生成或译名）** |

### 外网社区总结的 FC26 机制/签约技巧（英文评论区）

- **先租后买绕转会限制**：低级别球队签不动的人，用 "loan with buy option" 直接租来用；EFL2 很多球员要等你升到 Championship 才愿意永久转会。
- **免签是第一生产力**：墨西哥自由球员、Toni Fruk 类型自由身是低预算开局最稳补强；卖人/签人还常提到签约前先看 release clause。
- **球员成长 = 上场时间 + 比赛评分 + 基础潜力**：不踢球不涨、小联赛涨得慢；外租后立刻召回、或卖掉后离队会暴涨（社区当机制用）。
- **青训**：潜力 81–94 的"天才"常见但常无 playstyle；15 岁可签、16 岁转正式合同；U18 发展计划选 box-to-box 等方向可以补短板（如 Mora 的体力）。
- **冬窗/赛季中更新**：EA 会调 regen 过强、成长曲线；开档后遇到数值怪不必惊讶。
- 工具类：评论区有人提到用外部潜力计算器 `cmtracker.net` 算潜力，是否使用看个人喜好。

---

## 六、还没抓完 / 可续抓

- 小黑盒仍有 **29 个候选帖** 未抓到正文与评论（如「个人截止赛季蓝结束的性价比阵容推荐」「性价比这一块」「开档就有满徽章小妖」「有没有什么适合培养的小妖」「转会窗所有好球员都不愿意来」等），原因是接口限流 `show_captcha`。冷却几分钟后执行 `node data/scrape_xhh.mjs 60` 可断点续抓（已抓的 31 帖在 `data/scrape_xhh_posts.json` 中会自动跳过；脚本遇连续验证码会自动提前停止，默认 9 秒/请求、验证码冷却 110 秒，可用环境变量 `XHH_SLEEP` / `XHH_COOLDOWN` 调整）。
- 贴吧只覆盖了 fc26吧 最近 15 页（449 帖）；更早的帖或"fifa吧/足球经理吧"等未扫描。
- Reddit 去重 96 帖，筛选出的 31 个候选已全部抓完（加上首轮残留共 32 帖）；其余 65 帖为旧帖、表情包/截图帖或与选人无关，未抓。以后想扩大抓取可改 `data/scrape_reddit.mjs` 的 `SEARCHES` 或放宽 `STRONG/BAD` 过滤后重跑（搜索结果已缓存在 `data/scrape_reddit_search_raw.json`，会直接进入抓帖阶段）。
- 完整原始数据：`data/scrape_xhh_posts.json`（小黑盒 31 帖全文+评论）、`data/scrape_tieba_detail_raw.json`（贴吧 79 帖原始 JSON，含未入选的无关帖）、`data/scrape_reddit_posts.json`（Reddit 32 帖全文+1401 评论）、`data/community_forum_posts.json`（清洗后全量 114 帖 / 2469 条评论）。
