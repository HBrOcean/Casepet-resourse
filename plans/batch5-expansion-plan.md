# Casepet 素材资源库 · 第五批扩充方案（20 角色）

> 适用仓库：`HBrOcean/Casepet-resourse`（本地 `/workspace/Casepet-resourse-2sko9n3u`），基线分支 `main` @ `9543bd1`。
> 盘点快照：2026-12-22，`uttu.merui.net`（Astro 站点，数据内嵌于 `/profiles/`、`/garments/` 页面脚本）。
> 配套数据：`plans/batch5-candidates.json`（20 角色 × 86 皮肤，含每个皮肤的可用性探测结果，供抓取脚本直接消费）。
> 两个 `plans/*` 文件仅为规划工件，**不进入本次提交**。

---

## 0. 结论摘要（可直接执行）

| 项 | 结果 |
| --- | --- |
| 基线角色目录 | 22 个，`characters/` 树哈希 `7fd18a5f872897aec58c58e7581b04e7c2695642`，2526 文件 / 623,899,480 B |
| 站点可盘点角色 | 143 个（`/profiles/` 内嵌总表），扣除已收录 22 个后余 **122 个** |
| 其中具备可用模型 | 87 个有 Live2D、36 个有全身 Spine，其余仅 Q 版/尤提姆 Spine |
| 本批入选 | **20 个角色 / 86 个皮肤**，86 个皮肤**全部**具备 Live2D + moc3 + Q 版 Spine |
| 本批额外模型 | 尤提姆 Spine 38 个、全身 Spine 1 个（`300401`）、`live2dbg` 展示背景 46 个 |
| 预计新增体量 | 约 3,400–3,800 文件 / 约 0.65–0.95 GiB（按既有 22 角色「每皮肤 ≈39 文件 / 8.0 MiB」外推） |
| 交付方式 | 4 个抓取批次 → 1 次提交 → 1 次发布（tag `v1.3.0`） |

**若执行过程中出现不可修复的缺件，用第 4 节的顺延池替换；替换后仍不足 20 个，则在 README 与 Release notes 中标注实际数量，不使用占位或残缺素材。**

---

## 1. 现状核对（本方案的事实基础）

### 1.1 当前 main 的 22 个角色目录（排除清单）

`a_knight, apple, bkornblume, brimley, charon, cheng_heguang, click, druvis_iii, enigma, j, lucy, madam_z, mesmer_jr, nora, pavia, regulus, schneider, sonetto, sotheby, the_twins, windsong, x`

即：十四行诗、星锑、APPLe、X、柏林以东、苏芙比、槲寄生、斯奈德、程和光、卡戎、狼群、喀嚓喀嚓、未锈铠、宽檐帽、J、Z女士、北方哨歌、哑谜、小梅斯梅尔、露西、双生舞伶、诺拉 —— 与任务书一致。

### 1.2 目录内结构与命名规范（实测）

```
characters/<角色slug>/
├── character.json                    # slug/id/name_zh/name_en/source_page/skins/file_count/bytes/category_counts/files
├── signature/<角色ID>_<角色slug>.webp
├── images/{illustration,illustration-l2d,portrait,skin-card,avatar,chibi,udimo,background}/<皮肤ID>_<皮肤slug>.webp
└── models/{live2d,chibi,spine,udimo}/<资源ID>/   # 内部文件名与相对路径保持站点原样
```

- 角色 slug：站点 `/profiles/{slug}/` 的 slug（`Name` 去 HTML 标签 → 小写 → 空白转 `_`），如 `sonetto`、`druvis_iii`、`an-an_lee`。
- 皮肤 slug：英文皮肤名 → 小写 → 删除撇号/引号 → 非字母数字转 `-`，如 `the-queens-game`、`visitors-from-utopia`。
- 图片类别与 CDN 路径的映射见 README「一、2」；模型 CDN 路径见「一、3」。
- `manifest.json` 的 `files[]` 逐文件记录 `path/character/skin/category/role/source_url/source_page/bytes/sha256/width/height`，`casepet_models[]` 记录可直接并入 casepet 的 `folder/id/name/kind`。

### 1.3 旧目录基线（用于第 8 节零变更核对）

提交：`9543bd1ef0eedea1b5c7adae46830564d0c3b594`；`characters/` 树：`7fd18a5f872897aec58c58e7581b04e7c2695642`。

| 目录 | tree sha | 目录 | tree sha |
| --- | --- | --- | --- |
| a_knight | `044b84c0b371ccba74179f90d4246070e7f02f97` | mesmer_jr | `da8b7387c8ec29199eff43647239309915c3e1d2` |
| apple | `b3da501f6d9470774cce59b9d11ff612fc8336f8` | nora | `279e0d27e0dd203ab97de64959191c4027e8cf20` |
| bkornblume | `6aadf33e1e655eb2b73e35f3bc4bd9d06cc8be4e` | pavia | `ed56016d098f066ff629137b7bd986b105c7707b` |
| brimley | `03f170d8d099b9645b3f6f53beb50792409f7868` | regulus | `8e04037ac4f87c5b1e6c0f0565692831c39fa6dc` |
| charon | `3bbe0a1e7d3db9239d89d58379d706e0b57d0346` | schneider | `f9ed2ea0502a6ab4661a919b0ed267f96449b23e` |
| cheng_heguang | `57a14b3fd41006100dff99fa9ffe94eac78fac34` | sonetto | `ba5fbbbfca42553681e2e5be4e9e1b519be60639` |
| click | `da6794d01838f20d30553f155e934849ecad93a7` | sotheby | `d063c23dbaf1c20f9a9c7e7a4a192ba72fc3f2fe` |
| druvis_iii | `4786efff34f0594cd0c97616326dcb9c7968e478` | the_twins | `c5fc1a1c880e4874b1e674726d4387de54e319f3` |
| enigma | `6e9d46530f05139378bf699abca4a596f8e68010` | windsong | `effc1b981c87754b1986764406ad2331f870ef6c` |
| j | `e1ee0071c83800be066765f021734e7a7fcc70d2` | x | `cdcd12369c79f94530afd51d1e94d9d9df9a9597` |
| lucy | `457be1c841dba01b0773d72b5a5e97c826db43ca` | madam_z | `8331a56180d4460e5db7faa8786b012afef0c567` |

---

## 2. 站点盘点结果与筛选方法

### 2.1 盘点方法（已实测可复现，无需浏览器）

站点为客户端渲染，但总表内嵌在页面 `<script>` 中，可直接解析：

| 数据 | 页面 | 解析锚点 | 结果 |
| --- | --- | --- | --- |
| 角色总表（ID、中英名、稀有度、版本、皮肤列表） | `https://uttu.merui.net/profiles/` | `const V=[{ID:` 起、按括号配对截取后 `eval` | 143 个角色 |
| 皮肤总表（皮肤 ID、中英名、`category`、slug） | `https://uttu.merui.net/garments/` | `const R=[{profile:` 起，同上 | 443 条皮肤记录 |
| 模型可用性 | `model.merui.net` | `HEAD /{l2d|chibi|spine|udimo}/{id}/{id}.{ext}` | 122 个候选逐皮肤探测 |
| 图片可用性 | `assets.merui.net` | `HEAD /{类别}/{id}.webp` | 见第 3 节逐角色结果 |

> 站点无 sitemap（`/sitemap.xml` 404），角色 slug 由 `Name` 规则生成（实测 `/profiles/tooth_fairy/`、`/profiles/37/`、`/profiles/6/` 均 200）。

### 2.2 可用性现状（122 个候选）

- 87 个角色至少 1 个皮肤有 Live2D；36 个角色有全身 Spine；其余仅有 Q 版 / 尤提姆 Spine。
- 存在**「皮肤数 = Live2D 数 = Q 版数」的完整角色 86 个**（5 皮肤 6 个、4 皮肤 27 个、3 皮肤 36 个、2 皮肤 17 个），本批的 20 个从中选取（6 个 5 皮肤 + 14 个 4 皮肤）。

### 2.3 筛选规则（确定性，可复核）

1. 排除：已在 `characters/` 的 22 个 slug / ID（第 1.1 节）。
2. 硬门槛：`/profiles/{slug}/` 返回 200；每个登记皮肤的 `/l2d/{皮肤ID}/{皮肤ID}.model3.json` 与 `.moc3`、`/chibi/{皮肤ID}/{皮肤ID}.skel` 均 200；`signature/{角色ID}.webp` 200。
3. 排序：皮肤数降序 → 知名度/版本代表性（人工收敛，避免整批都是同一版本段）→ 类型多样性（含 1 个带全身 Spine 的角色）。
4. 同分顺延：见第 4 节顺延池，按序替换，不改变「must 全部通过」的门槛。

> 若后续站点改版导致解析失败，改由浏览器工作师按上述第 2、3 条逐角色盘点（角色页存在性 → 皮肤表 → 逐个资源 ID 访问 `model.merui.net` 与 `assets.merui.net`），把结果写回 `plans/batch5-candidates.json` 同结构后再进入第 6 节。

---

## 3. 候选角色清单（20 个，含可用性证据）

探测口径：`L2D` = `model3.json` 与 `moc3` 均 200；`Q版` = `chibi/{id}.skel` 200；`Spine` = `spine/{id}.skel` 200；`尤提姆` = `udimo/{id}.skel` 200；`背景` = `characterskin/live2dbg/{id}.webp` 200；`图` = 7 类图片中「最少一个皮肤」的命中数（7 类 = 立绘 / L2D 立绘 / 半身像 / 皮肤卡 / 头像 / Q 版图 / 尤提姆图）。

| 中文名 | 英文名 | ID | 目录 slug | 皮肤 | L2D | Q版 | Spine | 尤提姆 | 背景 | 图 | 角色页 / 签名 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 37 | 37 | 3066 | `37` | 5 | 5 | 5 | 0 | 2 | 3 | 6/7 | 200 / 200 |
| 6 | 6 | 3079 | `6` | 5 | 5 | 5 | 0 | 3 | 3 | 6/7 | 200 / 200 |
| 牙仙 | Tooth Fairy | 3053 | `tooth_fairy` | 5 | 5 | 5 | 0 | 3 | 3 | 6/7 | 200 / 200 |
| 远旅 | Voyager | 3048 | `voyager` | 5 | 5 | 5 | 0 | 2 | 3 | 6/7 | 200 / 200 |
| 卡卡尼亚 | Kakania | 3080 | `kakania` | 5 | 5 | 5 | 0 | 2 | 3 | 6/7 | 200 / 200 |
| 库珀花环 | Kiperina | 3117 | `kiperina` | 5 | 5 | 5 | 0 | 2 | 3 | 6/7 | 200 / 200 |
| 红弩箭 | Lilya | 3004 | `lilya` | 4 | 4 | 4 | **1** | 2 | 2 | 6/7 | 200 / 200 |
| 泥鯭的士 | An-an Lee | 3039 | `an-an_lee` | 4 | 4 | 4 | 0 | 1 | 2 | 6/7 | 200 / 200 |
| 玛蒂尔达 | Matilda | 3041 | `matilda` | 4 | 4 | 4 | 0 | 1 | 2 | 6/7 | 200 / 200 |
| 坦南特 | Tennant | 3043 | `tennant` | 4 | 4 | 4 | 0 | 1 | 2 | 6/7 | 200 / 200 |
| 兔毛手袋 | Medicine Pocket | 3047 | `medicine_pocket` | 4 | 4 | 4 | 0 | 1 | 2 | 6/7 | 200 / 200 |
| 温妮弗雷德 | Eternity | 3051 | `eternity` | 4 | 4 | 4 | 0 | 1 | 2 | 6/7 | 200 / 200 |
| 洁西卡 | Jessica | 3056 | `jessica` | 4 | 4 | 4 | 0 | 2 | 2 | 6/7 | 200 / 200 |
| 梅兰妮 | Melania | 3062 | `melania` | 4 | 4 | 4 | 0 | 1 | 2 | 6/7 | 200 / 200 |
| 马库斯 | Marcus | 3065 | `marcus` | 4 | 4 | 4 | 0 | 3 | 2 | 6/7 | 200 / 200 |
| 可燃点 | Spathodea | 3073 | `spathodea` | 4 | 4 | 4 | 0 | 2 | 2 | 6/7 | 200 / 200 |
| 伊索尔德 | Isolde | 3081 | `isolde` | 4 | 4 | 4 | 0 | 3 | 2 | 6/7 | 200 / 200 |
| 维拉 | Vila | 3087 | `vila` | 4 | 4 | 4 | 0 | 3 | 2 | 6/7 | 200 / 200 |
| 塞梅尔维斯 | Semmelweis | 3088 | `semmelweis` | 4 | 4 | 4 | 0 | 1 | 2 | 6/7 | 200 / 200 |
| 环状水星 | Mercuria | 3095 | `mercuria` | 4 | 4 | 4 | 0 | 2 | 2 | 6/7 | 200 / 200 |
| **合计** | | | | **86** | **86** | **86** | **1** | **38** | **46** | | |

判断依据：
- 20 个角色**每个皮肤**都有完整 Live2D（`model3.json` Version=3、`moc3` 首 4 字节 `MOC3`、第 5 字节版本号 3；抽样 `306601` 的 33 个引用文件全部存在）。
- 20 个角色**每个皮肤**都有 Q 版 Spine，桌宠可在 Live2D / Q 版间切换。
- 图片最少命中 6/7，缺的固定是 `images/udimo`（站点未提供尤提姆立绘），不属于残缺：该类别本就按皮肤可选。
- 全身 Spine 仅 `300401` 一个，作为「本批唯一全身 Spine」记录的客观现状。

### 3.1 逐角色皮肤明细（抓取时的唯一事实源，亦见 `plans/batch5-candidates.json`）

> 格式：`皮肤ID | 中文名 | 英文名 | category | 皮肤slug`

**37（3066，`37`）**
- `306601 | 默认 | Default | default | default`
- `306602 | 一位质数 | A Prime Number | insight | a-prime-number`
- `306603 | 快乐的捕鸟人 | Happy Bird Catcher | basic | happy-bird-catcher`
- `306604 | 泉眼深处 | Down in the Grotto | unique | down-in-the-grotto`
- `306605 | 完美的流体 | A Gift of Nourishment | roar_jukebox | a-gift-of-nourishment`

**6（3079，`6`）**
- `307901 | 默认 | Default | default | default`
- `307902 | 完备者 | The Perfect Number | insight | the-perfect-number`
- `307903 | 何时何地 | Time and Location | basic | time-and-location`
- `307904 | 于火中得见 | By the Razed Polis | advanced | by-the-razed-polis`
- `307905 | 孤独赞美诗 | A Hymn to Seclusion | advanced | a-hymn-to-seclusion`

**牙仙 Tooth Fairy（3053，`tooth_fairy`）**
- `305301 | 默认 | Default | default | default`
- `305302 | “甜美的梦” | "Sweet Dream" | insight | sweet-dream`
- `305303 | 贝果核 | Ace Through the Bagel | basic | ace-through-the-bagel`
- `305304 | 妖精蹈足于晨 | Fairies Dancing at Dawn | advanced | fairies-dancing-at-dawn`
- `305305 | 彩衣曲 | The Woven Legend | unique | the-woven-legend`

**远旅 Voyager（3048，`voyager`）**
- `304801 | 默认 | Default | default | default`
- `304802 | 少言的信 | A Wordless Letter | insight | a-wordless-letter`
- `304803 | 再一次上路 | New Journey | basic | new-journey`
- `304804 | 群星齐唱时 | Choir of the Stars | roar_jukebox | choir-of-the-stars`
- `304805 | 当宇宙潮涌 | With the Surge of the Cosmic Tide | advanced | with-the-surge-of-the-cosmic-tide`

**卡卡尼亚 Kakania（3080，`kakania`）**
- `308001 | 默认 | Default | default | default`
- `308002 | 映像之映像 | Reflections Within Reflections | insight | reflections-within-reflections`
- `308003 | 心曲沙龙 | Seminars on Serenity | advanced | seminars-on-serenity`
- `308004 | 时代病陪护 | Guardian of the Broken | roar_jukebox | guardian-of-the-broken`
- `308005 | 镜中上校 | The Gourmet Counselor | basic | the-gourmet-counselor`

**库珀花环 Kiperina（3117，`kiperina`）**
- `311701 | 默认 | Default | default | default`
- `311702 | 弹珠匣 | A Box of Marbles | insight | a-box-of-marbles`
- `311703 | 宇宙之壳 | The Universe in the Rook's Shell | basic | the-universe-in-the-rooks-shell`
- `311704 | 玻璃乌托邦 | A Utopia in Painted Glass | advanced | a-utopia-in-painted-glass`
- `311705 | 牧于晚星 | Star Shepherdess | roar_jukebox | star-shepherdess`

**红弩箭 Lilya（3004，`lilya`）**
- `300401 | 默认 | Default | default | default`
- `300402 | 巴伦支海女巫 | Barents Sea Witch | insight | barents-sea-witch`
- `300403 | 几何技艺 | The Art of Destreza | basic | the-art-of-destreza`
- `300404 | 永不迟到的公正 | Justice Cannot Be Delayed | advanced | justice-cannot-be-delayed`

**泥鯭的士 An-an Lee（3039，`an-an_lee`）**
- `303901 | 默认 | Default | default | default`
- `303902 | HK鬼见愁 | Ghost Predator of HK | insight | ghost-predator-of-hk`
- `303903 | 松云之间 | Between Clouds and Pine Trees | basic | between-clouds-and-pine-trees`
- `303904 | 共生花 | Symbiotic Lee-ly | basic | symbiotic-lee-ly`

**玛蒂尔达 Matilda（3041，`matilda`）**
- `304101 | 默认 | Default | default | default`
- `304102 | 首席淑女 | Chef de Madame | insight | chef-de-madame`
- `304103 | 天才假日 | The Genius's Holiday | roar_jukebox | the-geniuss-holiday`
- `304104 | 尝鲜调查员 | The Great Taste Investigator | free | the-great-taste-investigator`

**坦南特 Tennant（3043，`tennant`）**
- `304301 | 默认 | Default | default | default`
- `304302 | 库里南绅士 | Gent Cullinan | insight | gent-cullinan`
- `304303 | 德里漫步 | Roaming in Delhi | basic | roaming-in-delhi`
- `304304 | 鉴赏家之战 | Dueling Connoisseurs | roar_jukebox | dueling-connoisseurs`

**兔毛手袋 Medicine Pocket（3047，`medicine_pocket`）**
- `304701 | 默认 | Default | default | default`
- `304702 | 内有恶犬 | Beware of Dog | insight | beware-of-dog`
- `304703 | 宇宙写真者 | The Cosmos Photographer | basic | the-cosmos-photographer`
- `304704 | 永生苦短 | Forever Is Too Short | roar_jukebox | forever-is-too-short`

**温妮弗雷德 Eternity（3051，`eternity`）**
- `305101 | 默认 | Default | default | default`
- `305102 | 永夜的淑女 | Lady of the Evernight | insight | lady-of-the-evernight`
- `305103 | 极地远望 | A Visit to the Arctic | basic | a-visit-to-the-arctic`
- `305104 | 以黄金哺育 | The Golden Nurturer | roar_jukebox | the-golden-nurturer`

**洁西卡 Jessica（3056，`jessica`）**
- `305601 | 默认 | Default | default | default`
- `305602 | 捉迷藏 | Hide and Seek | insight | hide-and-seek`
- `305603 | 午后曳航 | Voyage from Your Bed | advanced | voyage-from-your-bed`
- `305604 | 乐园之声 | The Sound of Paradise | roar_jukebox | the-sound-of-paradise`

**梅兰妮 Melania（3062，`melania`）**
- `306201 | 默认 | Default | default | default`
- `306202 | 拉米雷斯风格 | The Ramirez Style | insight | the-ramirez-style`
- `306203 | 夜晚如此祥和 | A Peaceful Night | basic | a-peaceful-night`
- `306204 | 红与白 | Red and White | roar_jukebox | red-and-white`

**马库斯 Marcus（3065，`marcus`）**
- `306501 | 默认 | Default | default | default`
- `306502 | 风儿吹回那日 | A Returning Wind | insight | a-returning-wind`
- `306503 | 白沙与风 | On the White Sand | advanced | on-the-white-sand`
- `306504 | 致冥府的门扉 | To the Gates of the Underworld | advanced | to-the-gates-of-the-underworld`

**可燃点 Spathodea（3073，`spathodea`）**
- `307301 | 默认 | Default | default | default`
- `307302 | 雀儿、火焰、花 | Sparrow, Hummingbird, Flower | insight | sparrow-hummingbird-flower`
- `307303 | 胜利冲刺 | Onwards, To Victory! | advanced | onwards-to-victory`
- `307304 | 火芙蕖 | Fire Lotus | basic | fire-lotus`

**伊索尔德 Isolde（3081，`isolde`）**
- `308101 | 默认 | Default | default | default`
- `308102 | 多重唱 | Polyphony | insight | polyphony`
- `308103 | 爵士春秋 | And All That Jazz | advanced | and-all-that-jazz`
- `308104 | 若向死振翅 | The Last Fluttering Beat | advanced | the-last-fluttering-beat`

**维拉 Vila（3087，`vila`）**
- `308701 | 默认 | Default | default | default`
- `308702 | 向理想，向生活 | Towards the Ideal Life | insight | towards-the-ideal-life`
- `308703 | 远眺色彩 | By the Painted City | advanced | by-the-painted-city`
- `308704 | 酒色之海的女儿 | Daughter of the Wine-Dark Sea | advanced | daughter-of-the-wine-dark-sea`

**塞梅尔维斯 Semmelweis（3088，`semmelweis`）**
- `308801 | 默认 | Default | default | default`
- `308802 | 镜 | The Mirror | insight | the-mirror`
- `308803 | 叩门礼仪 | A Knock on the Door | basic | a-knock-on-the-door`
- `308804 | 心之盈亏 | The Wax and Wane of the Heart | roar_jukebox | the-wax-and-wane-of-the-heart`

**环状水星 Mercuria（3095，`mercuria`）**
- `309501 | 默认 | Default | default | default`
- `309502 | 宇宙屏息时 | The Universe Holds Its Breath | insight | the-universe-holds-its-breath`
- `309503 | 午夜曼波 | Midnight Mistmancer | roar_jukebox | midnight-mistmancer`
- `309504 | 惊魂夜颂歌 | The Nightmare's Carol | advanced | the-nightmares-carol`

---

## 4. 顺延池（同门槛，按序替换）

均为「L2D 覆盖 = 皮肤数」的完整角色，避免临时降级标准：

`阿莱夫 Aleph（3113）`、`虚构集 Recoleta（3114）`、`冷周六 Hissabeth（3116）`、`莫莉德尔 Moldir（3121）`、`野树莓 Rubuska（3125）`、`玛丽安娜 Sentinel（3126）`、`玛尔纱 Marsha（3127）`、`珐琅眼 Coppélia（3144）`、`洛伦兹蝴蝶 Lorentz Butterfly（3139）`、`纸信圈儿 Flutterpage（3105）`、`笃笃骨 Willow（3104）`、`图图石子 Fatutu（3109）`

替换时保持批次内角色数与总体「20 个」不变，并把被替换原因写入第 9 节「未获取的素材与原因」。

---

## 5. 目录命名与文件结构规范（本批必须逐字遵守）

### 5.1 角色目录

- 目录名 = 站点 slug：`characters/<slug>/`。本批 20 个见第 3 节。
- **数字 slug 例外**：`37`、`6` 直接使用站点原值（`characters/37/`、`characters/6/`），与 `source_page` 完全一致；在 README「四、命名规则」补一条说明，避免后续误判为资源 ID。
- 全部小写 ASCII；`an-an_lee` 保留站点连字符+下划线组合，不改造。

### 5.2 文件结构

```
characters/<slug>/
├── character.json
├── signature/<角色ID>_<slug>.webp
├── images/illustration/<皮肤ID>_<皮肤slug>.webp
├── images/illustration-l2d/<皮肤ID>_<皮肤slug>.webp
├── images/portrait/<皮肤ID>_<皮肤slug>.webp
├── images/skin-card/<皮肤ID>_<皮肤slug>.webp
├── images/avatar/<皮肤ID>_<皮肤slug>.webp
├── images/chibi/<皮肤ID>_<皮肤slug>.webp
├── images/udimo/<皮肤ID>_<皮肤slug>.webp          # 有则收，404 不建空目录
├── images/background/<皮肤ID>_<皮肤slug>.webp     # characterskin/live2dbg，有则收
├── models/live2d/<皮肤ID>/                        # {id}.model3.json / .moc3 / textures/ / motions/ / expressions/
├── models/chibi/<皮肤ID>/                         # {id}.skel / .atlas / 贴图
├── models/spine/<皮肤ID>/                         # 仅 300401
└── models/udimo/<皮肤ID>/                         # 38 个
```

### 5.3 不做的改造（与第 2–4 批一致）

- 保持站点原始字节：不裁剪、不转码、不改模型内部相对路径与文件名。
- 不抓 `/npcs/`、`data_pic`、`storybg`、画廊、语音。
- 不收录站点试装/沙盒额外 ID（`data-l2d-extra-ids` 一类），沿用第三、四批先例。
- 未登记但 CDN 存在的皮肤 ID（如既有 `302305`）：仅当「有模型 + 至少 1 类图片」时收为 `unlisted`，否则不收；本批 20 角色默认不做额外 ID 扩扫，若执行中发现再按先例补录并在 README 七登记。

---

## 6. 分批抓取计划（4 批，1 次提交）

**分支**：`git switch -c feat/batch5-20chars origin/main`（不要在当前 `trae/agent-*` 分支或 detached HEAD 上作业）。

| 批次 | 角色 | 皮肤数 | 主要工作 |
| --- | --- | --- | --- |
| B1 | 37、6、牙仙、远旅、卡卡尼亚 | 25 | 建目录、抓图片/签名、抓 live2d+chibi+udimo，生成 character.json |
| B2 | 库珀花环、红弩箭、泥鯭的士、玛蒂尔达、坦南特 | 21 | 同上；红弩箭额外抓 `spine/300401` |
| B3 | 兔毛手袋、温妮弗雷德、洁西卡、梅兰妮、马库斯 | 20 | 同上 |
| B4 | 可燃点、伊索尔德、维拉、塞梅尔维斯、环状水星 | 20 | 同上；结束后合并 manifest / README |

执行要点：

1. 每批从 `plans/batch5-candidates.json` 读取角色与皮肤；对每个皮肤按第 5 节路径抓取。
2. 请求节流：并发 ≤ 8，单 URL 超时 25s，**每个 URL 至少 3 次重试**；仅当 3 次均 404 才判定缺失（实测存在单次误报 404：`304301` 的 `model3.json`、`304703` 的图片）。
3. 每批结束先跑第 7 节校验，通过后再做一次 WIP 提交（仅本地，便于中断恢复）：
   `git add characters/<本批slug> && git commit -m "wip(batch5): <本批>"`
4. 四批全部通过后合并为**一次提交**：
   ```bash
   git reset --soft origin/main      # 保留工作区与索引，丢弃 4 个 WIP 提交
   git add characters manifest.json README.md
   git commit -m "feat(batch5): add 20 characters (37, 6, Tooth Fairy, Voyager, Kakania, Kiperina, Lilya, An-an Lee, Matilda, Tennant, Medicine Pocket, Eternity, Jessica, Melania, Marcus, Spathodea, Isolde, Vila, Semmelweis, Mercuria)"
   ```
5. 发布：`git tag -a v1.3.0 -m "Batch 5: 20 characters"`（当前最新 tag 为 `v1.2.0`），推送分支与 tag 后创建 Release，正文用第 10 节模板。

---

## 7. 素材完整性检查标准

每个角色、每个皮肤逐项断言，任一失败即该角色不合格（不得入库、由顺延池替换）：

**A. Live2D**
1. `{id}.model3.json` 可解析为 JSON，`Version ∈ {3,4}`（实测本批全部为 3）。
2. `FileReferences.Moc` 指向的 `.moc3` 存在、非 0 字节、首 4 字节为 `MOC3`、第 5 字节为 Cubism 版本（记录 3 或 4）。
3. `FileReferences.Textures[]` 全部存在、为合法 WebP（`RIFF....WEBP`）。
4. `FileReferences.Motions{}` 与 `Expressions[]` 引用的 `motion3.json` / `exp3.json` 全部存在且可解析。
5. 模型目录内文件数与引用数一致，无 0 字节文件。

**B. Spine（Q 版 / 全身 / 尤提姆同理）**
1. `{id}.skel` 存在、非 0 字节（二进制或以 `{` 开头的 JSON）。
2. `{id}.atlas` 存在；解析其中所有贴图页文件名，逐一确认同目录文件存在且非 0 字节。
3. atlas 中的 `size:` 与贴图实际像素一致（可选增强，抽检即可）。

**C. 图片**
1. 每个 WebP 可解码，宽高 > 0；记录 `width/height/bytes/sha256`。
2. 同角色内图片 sha256 去重结果必须为 0 重复。
3. 不得出现 HTML 错误页落盘（检查文件头不是 `<!DOCTYPE`/`<html`）。

**D. 清单一致性**
1. `character.json.files` 与磁盘实际文件集合完全相等（不含 `character.json` 自身，沿用既有约定）。
2. `category_counts` 各项之和 = `file_count`；`bytes` = 实测总字节。
3. `manifest.json.files` 为全部角色 `files` 的并集，路径唯一。
4. `casepet_models[]` 只为通过 A/B 校验的目录生成：`live2d/{id}` → `{id}`/`live2d`；`chibi/{id}` → `{id}-q`/`spine`；`spine/{id}` → `{id}-spine`/`spine`；`udimo/{id}` → `{id}-uttu`/`spine`。

**E. 全局**
1. 新 slug 与旧 22 个无重复；新资源 ID 与旧库无重叠。
2. 每个角色至少 1 个 Live2D 与 1 个 Q 版目录，否则退回顺延池。
3. 缺失项逐条写入「README 七」与 Release notes，不使用占位图。

---

## 8. 旧 22 个角色零变更的核对方法

**原则**：只新增 `characters/<新slug>/`，对 `manifest.json` 只做「追加 + totals/description/generated_at 更新」，对 `README.md` 只做追加与合计数字更新。

```bash
# 0) 记录基线（已在第 1.3 节给出，可重算）
git rev-parse origin/main                      # 9543bd1...
git rev-parse origin/main:characters           # 7fd18a5f...

# 1) 22 个旧目录逐目录树哈希比对：必须全部相等
OLD="a_knight apple bkornblume brimley charon cheng_heguang click druvis_iii enigma j lucy madam_z mesmer_jr nora pavia regulus schneider sonetto sotheby the_twins windsong x"
for d in $OLD; do
  a=$(git rev-parse origin/main:characters/$d); b=$(git rev-parse HEAD:characters/$d)
  [ "$a" = "$b" ] || echo "CHANGED: $d $a -> $b"
done
# 输出为空即通过

# 2) 工作区 diff 必须只涉及新目录与两个根文件
git diff --name-only origin/main | grep -v -E '^(characters/('"$(echo $OLD | tr ' ' '|')"')/|manifest\.json$|README\.md$)' 
# 输出为空即通过

# 3) manifest.json 旧条目逐字段比对（排除 generated_at/description/totals）
python3 - <<'PY'
import json, subprocess
old = json.loads(subprocess.check_output(['git','show','origin/main:manifest.json']))
new = json.load(open('manifest.json'))
old_slugs = {c['slug'] for c in old['characters']}
om = {c['slug']: c for c in old['characters']}
nm = {c['slug']: c for c in new['characters']}
assert all(nm[s] == om[s] for s in old_slugs), 'character 条目被改动'
of = {f['path']: f for f in old['files']}
nf = {f['path']: f for f in new['files']}
assert all(nf[p] == of[p] for p in of), 'files 条目被改动'
assert all(x in nf.values() for x in [of[p] for p in of]), '旧文件条目丢失'
print('manifest 旧条目零变更 OK；新增文件', len(nf) - len(of), '新增角色', len(nm) - len(om))
PY

# 4) README 只允许新增：删除行数必须为 0（合计行修改除外，人工复核该行）
git diff --numstat origin/main -- README.md
```

判定：1、2、3 全部空/通过；4 的删除行仅允许「头部合计行 / 角色总数」两类数字行。任一项不通过即回退重做。

---

## 9. README 更新要点（逐节清单）

1. **头部第 2–4 行**：`已收录二十二名角色` → `已收录四十二名角色`。
2. **顶部清单表**：追加 20 行（角色/英文名/ID/皮肤数/文件数/体积，按第 3 节顺序）；合计行更新为 `42 角色 / 159 皮肤 / <实测文件数> / <实测体积>`。
3. **二、目录结构**：在树中补 20 行角色目录注释（含 `37`、`6` 的数字 slug 说明；标注 `lilya` 含 `models/spine/300401`）。
4. **三、角色与皮肤清单**：新增 20 个 `### 中文名 English（ID）` 小节，每节一张皮肤表（皮肤ID/中文名/英文名/类别/可获取素材），格式与既有 22 节完全一致。
5. **三、模型汇总**：追加 20 行（Live2D / Q 版 / 全身 Spine / 尤提姆 Spine 的数量与 ID 列表）。
6. **四、命名规则**：新增两条——① 纯数字 slug（`37`、`6`）直接沿用站点值；② 皮肤英文名含撇号/引号时删除后转 kebab-case（先例 `the-queens-game`、`the-geniuss-holiday`）。
7. **五、与 casepet 对接**：注明「本批 86 个皮肤全部提供 Live2D，均可直接在线导入 `https://model.merui.net/l2d/{id}/{id}.model3.json`」；全身 Spine 仅 `300401`，需复制 `models/spine/300401`。
8. **六、已做的处理**：新增第五批统计行（20 角色 / 86 皮肤 / 实测文件数 / 实测体积 / 逐引用校验通过数 / 0 缺失），并写明「未裁剪、未转码、保持站点原始字节」。
9. **七、未获取的素材与原因**：新增第五批缺失明细，至少包含：
   - `images/udimo` 缺失 **48 项**（86 皮肤中仅 38 个有尤提姆立绘）；
   - `characterskin/live2dbg` 缺失 **40 项**（仅 46 个有展示背景，且 20 个默认皮肤全部没有）；
   - 全身 Spine 缺失 **85 项**（仅 `300401` 提供）；
   - 逐条列出个别缺 2 类的皮肤（如 `304703` 仅缺尤提姆图，若实测另有缺项按实测补列）；
   - 若有角色因缺件被替换，记录被替换者与顺延者。
10. **文末版权段**：不改；如新增素材来源页说明，追加在「八、版权与使用说明」第 3 条。

---

## 10. Release notes 要点（`v1.3.0`）

```markdown
## v1.3.0 — 第五批：新增 20 名角色（86 套皮肤）

### 新增角色（20）
37、6、牙仙、远旅、卡卡尼亚、库珀花环、红弩箭、泥鯭的士、玛蒂尔达、坦南特、
兔毛手袋、温妮弗雷德、洁西卡、梅兰妮、马库斯、可燃点、伊索尔德、维拉、塞梅尔维斯、环状水星

### 素材规模
- 角色：42（原 22 + 20）；皮肤：159（原 73 + 86）
- 文件：<实测>；体积：<实测>
- Live2D 86 / Q 版 Spine 86 / 全身 Spine 1（300401）/ 尤提姆 Spine 38 / 展示背景 46

### 可直接在线导入的模型
86 个皮肤全部提供 Live2D，形如 https://model.merui.net/l2d/{皮肤ID}/{皮肤ID}.model3.json
可直接在 casepet 中按模型 ID 导入；全身 Spine 仅 300401，需复制 models/spine/300401。

### 站点缺失项（已如实标注，未使用占位素材）
- images/udimo：48 项 404（仅 38 个皮肤提供尤提姆立绘）
- characterskin/live2dbg：40 项 404（20 个默认皮肤均无）
- spine（全身）：85 项 404（仅 300401）
- <逐条补充其它实测缺失>

### 旧目录
原 22 个角色目录零变更（逐目录 tree sha 比对通过），manifest 旧条目逐字段一致。

### 版权
素材版权归《重返未来：1999》权利方所有，仅供个人学习交流，禁止商用与再分发。
```

---

## 11. 风险与回退

| 风险 | 表现 | 应对 |
| --- | --- | --- |
| 源站限速/抖动 | 单请求 1.3–4.3s，偶发假 404（已实测 `304301`、`304703`） | 并发 ≤8、每 URL 3 次重试、404 二次确认；`-1` 结果不入库 |
| 站点改版 | `/profiles/`、`/garments/` 内嵌数据锚点变化 | 脚本解析失败即中止，转浏览器工作师按第 2.3 节规则盘点，回写 `batch5-candidates.json` |
| 素材临时缺失 | 某皮肤缺 Live2D/贴图 | 用第 4 节顺延池替换；仍不足则 README/Release 标注实际数量，不降标准 |
| 体量增长 | 新增约 0.7–1.0 GiB，仓库总量约 1.3–1.6 GiB | 分批抓取、不引入 LFS（与既有做法一致）；单文件均 <10 MiB，无 GitHub 单文件上限风险 |
| moc3 版本差异 | 出现版本 4 | 照收并记录版本号；casepet 支持 Cubism 3/4 |
| 站点数据自相矛盾 | 皮肤名/类别与资源 ID 错位（先例 `300703`/`300731`） | 以 `/profiles` + `/garments` 登记为准，额外资源 ID 按 `unlisted` 记录并写入 README 七 |
| 误改旧目录 | 重命名、重编码、批量格式化 | 第 8 节 4 道核对；`README` 删除行 >0 或旧 tree sha 变化即回退 |
| 中断 | 抓取进程退出 | 每批 WIP 提交；重跑按「文件已存在且校验通过则跳过」幂等处理 |

**回退方式**
1. 未推送：`git reset --hard origin/main`（本地分支），删除 `characters/` 下本批新增目录与两个规划工件。
2. 已推送单提交：`git revert <commit>`，删除 `v1.3.0` tag 与 Release（`git push --delete origin v1.3.0`）。
3. 单角色问题：仅删除该角色目录并从 `manifest.json.files` / `characters` / `casepet_models` 移除对应条目，重跑第 7、8 节校验后 amend 提交。

---

## 12. 执行验收清单

- [ ] 分支 `feat/batch5-20chars` 基于 `origin/main`（`9543bd1`），非 detached HEAD
- [ ] 20 个目录、86 个皮肤目录齐全，路径与第 5 节逐字一致
- [ ] 第 7 节 A–E 全部通过，缺失项清单与 README 七一致
- [ ] `manifest.json` 旧条目零变更，totals/description/generated_at 已更新
- [ ] README 十处更新完成，删除行仅限合计/总数
- [ ] 第 8 节 4 道核对全部通过
- [ ] 单一提交 + 单一 tag `v1.3.0` + Release 正文含缺失项与版权声明
