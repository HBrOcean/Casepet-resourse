# 第四批（8 角色）素材接入方案 · v1.2.0

> 适用仓库：`HBrOcean/Casepet-resourse`（main 基线 `edc20f0`）
> 核查日期：2026-12-20（Asia/Shanghai）
> 状态：**只读核查完成，待审批执行**。本方案不抓取、不修改仓库、不发布；文中数字为站点 `Content-Length` 与页面内嵌数据的实测汇总，执行时以落盘复核为准。
> 本方案只新增 **J、Z女士、北方哨歌、哑谜、小梅斯梅尔、露西、双生舞伶、诺拉** 共 8 个角色；不新增其它角色，不修改已有 14 个角色，不修改 `HBrOcean/Casepet`。

---

## 0. 审批摘要

| 项目 | 结论 |
| --- | --- |
| 新增角色 | 8（7 个可玩角色 + 1 个 NPC「Z女士」） |
| 新增皮肤 | 23（22 个站点登记皮肤 + Z女士的 1 个伪默认皮肤 `501201`） |
| 新增素材文件 | **992**（不含 8 个 `character.json`） |
| 新增体积 | **251,325,200 B = 239.68 MiB** |
| 合并后总量 | **22 角色 / 73 皮肤 / 2504 素材文件 / 623,694,685 B = 594.8 MiB** |
| 目录 id | `j`、`madam_z`、`windsong`、`enigma`、`mesmer_jr`、`lucy`、`the_twins`、`nora` |
| 模型类型 | Live2D：J、北方哨歌、露西、双生舞伶、哑谜、Z女士；仅 Spine：小梅斯梅尔、诺拉 |
| 发布约定 | **沿用** v1.0.0 / v1.1.0：新增角色逐个 zip + 1 个全量整合 zip + 1 个 GitHub Release；本批共 **9 个 assets** |
| 批次策略 | 抓取/整理可分 3 批进行，**最终只产生 1 个 main 提交、1 个 tag、1 个 Release** |
| 需要审批的偏差点 | Z女士为 NPC（无 `/profiles/`、无皮肤体系）、`314902` 未被 `/garments/` 列出、站点额外 L2D id 不收录 |

---

## 1. 只读核查：仓库基线与现有约定

### 1.1 基线事实（已核对）

| 项目 | 实测 |
| --- | --- |
| `git rev-parse main` / `v1.1.0` | `edc20f0f3ba6d69400c1906a6c8f684e8cab5b76`（两者相同，tag 为轻量 tag） |
| 远程 | `https://github.com/HBrOcean/Casepet-resourse.git` |
| tracked 文件 | 1528 = `characters/` 1526（1512 素材 + 14 `character.json`）+ `README.md` + `manifest.json` |
| 角色目录 | `a_knight`、`apple`、`bkornblume`、`brimley`、`charon`、`cheng_heguang`、`click`、`druvis_iii`、`pavia`、`regulus`、`schneider`、`sonetto`、`sotheby`、`x` |
| `manifest.json` | 顶层键：`name`、`description`、`generated_at`、`source_site`、`asset_hosts`、`license_notice`、`characters`(14)、`casepet_models`(109)、`totals`、`files`(1512)；2 空格缩进、UTF-8、`ensure_ascii=False` |
| `totals` | `{"characters":14,"files":1512,"bytes":372369485}`（**只有这三个键，没有 skins**） |
| `character.json` | 每角色一份：`slug/id/name_zh/name_en/source_page/skins[]/file_count/bytes/category_counts{}/files[]`；`file_count` 与 `files[]` 均**不含** `character.json` 自身 |
| README | 顶部总数表、`二、目录结构`、`三、角色与皮肤清单`、`模型汇总`、`六、已做的处理`、`七、未获取的素材与原因`、`八、版权` |
| 发行物 | 仓库内**不含 zip**；zip 只放在 GitHub Release assets 中 |

### 1.2 现有结构约定（新增必须对齐）

```
characters/<slug>/
├── character.json
├── signature/{角色ID}_{slug}.webp
├── images/
│   ├── illustration/{皮肤ID}_{皮肤slug}.webp      # headicon_img
│   ├── illustration-l2d/{皮肤ID}_{皮肤slug}.webp  # headicon_img_l2d
│   ├── portrait/{皮肤ID}_{皮肤slug}.webp          # headicon_middle
│   ├── skin-card/{皮肤ID}_{皮肤slug}.webp         # headskinicon_small
│   ├── avatar/{皮肤ID}_{皮肤slug}.webp            # headicon_small
│   ├── chibi/{皮肤ID}_{皮肤slug}.webp             # chibi
│   ├── udimo/{皮肤ID}_{皮肤slug}.webp             # udimo
│   └── background/{皮肤ID}_{皮肤slug}.webp        # characterskin/live2dbg
└── models/
    ├── live2d/{皮肤ID}/    # 保留站点原始文件名与内部相对路径
    ├── chibi/{皮肤ID}/
    ├── spine/{皮肤ID}/
    └── udimo/{皮肤ID}/
```

- 角色目录名 = 站点 slug 的 ASCII 化（小写、空格/标点转下划线，如 `druvis_iii`、`a_knight`、`cheng_heguang`）。
- 皮肤 slug = 英文皮肤名转 kebab-case，**去掉标点**（先例：`Take Off! to the Future` → `take-off-to-the-future`；`Lady With Nao'E` → `lady-with-naoe`）。
- 模型目录与文件**完全保留站点原名**（`{id}.model3.json`、`{id}.moc3`、`textures/…`、`motions/…`、`expressions/…`；Spine 为 `{id}.skel` + `{id}.atlas` + 贴图页）。
- `manifest.files[]` 顺序：按角色批次顺序 → 角色内 `signature` → 逐皮肤（皮肤顺序）按 `illustration, illustration-l2d, portrait, skin-card, avatar, chibi, udimo, background` → 模型按 `live2d-model, chibi-model, spine-model, udimo-model`。
- 图片条目字段：`path/character/skin/skin_name/category/role/source_url/source_page/bytes/sha256/width/height/original_bytes/note`；模型条目无 `width/height`。
- `casepet_models[]` 字段：`character/casepet_folder/casepet_name/kind/path`；命名先例：
  - Live2D：默认 `角色中文 英文`，非默认 `角色中文 英文 · 皮肤中文`，`kind=live2d`，folder=`{皮肤ID}`
  - Q 版：`… · Q版` / `… · Q版（皮肤中文）`，`kind=spine`，folder=`{皮肤ID}-q`
  - 全身 Spine：统一 `… · Spine`，`kind=spine`，folder=`{皮肤ID}-spine`
  - 尤提姆：统一 `… · 尤提姆`，`kind=spine`，folder=`{皮肤ID}-uttu`

### 1.3 发布约定核实（结论：沿用）

| 版本 | Release 标题 | assets | 结构 |
| --- | --- | --- | --- |
| v1.0.0 | 角色素材包 v1.0.0 | `sonetto.zip`、`regulus.zip`、`apple.zip`、`casepet-resourse-v1.0.0.zip` | 每个新角色 1 个 zip + 1 个整合包 |
| v1.1.0 | 角色素材包 v1.1.0 — 新增 11 角色 | 11 个新角色 zip（`x.zip`…`brimley.zip`）+ `casepet-resourse-v1.1.0.zip`，共 12 | 同上，**只打包本批新增角色**，不是全部 14 个 |

已下载 `schneider.zip` 实测：zip 根目录即 `schneider/…`（含 `character.json`、`images/`、`models/`、`signature/`），**不含** README 与 manifest。
v1.1.0 Release 正文实测包含：基线 commit、总量、逐角色表（文件数含 `character.json`、解压后体积、zip 体积）、整合包表（1528 条目）、来源与版权、各资产 SHA-256 表，以及 `unzip -t` 校验说明。

**结论**：v1.2.0 沿用「新增角色逐角色 zip + 全量整合包 + Release」；本批 assets = 8 个角色 zip + `casepet-resourse-v1.2.0.zip` = **9 个**。整合包是 main 全量快照（22 角色），不是仅第四批。

### 1.4 Casepet 仓库

本工作区未挂载 `HBrOcean/Casepet`，只能依据本库 README「五、与 casepet 对接」确认映射关系；本任务**不读取、不修改** Casepet。`casepet_models` 只是本库内的数据字段，不代表向 Casepet 提交。

---

## 2. 站点只读核对结果（8 角色）

### 2.1 核对方法

1. `/profiles/`：解析页面内嵌角色数据，确认 7 个可玩角色的 `ID / Name / LocaleName.zh`。
2. `/profiles/<slug>/`：读取 `data-garments-data`（皮肤 id/中英文名/category）、`data-l2d-extra-ids`。
3. `/garments/`：交叉核对皮肤登记；发现 `314902` 未出现在该页。
4. `/npcs/` + `/npcs/madam_z/`：确认 Z女士为 NPC（`id=5012`，`otherNames=["张之之"]`，`playable=null`）。
5. CDN 只读探测：对每个候选皮肤 ID 逐一 `HEAD` 请求 `assets.merui.net` 的 8 个图片类别与 `model.merui.net` 的 `l2d/chibi/spine/udimo`，共 992 个实际存在的文件全部返回 200；不存在的路径全部为 404。
6. 18 个 Live2D 模型读取 `model3.json` 并展开全部引用（moc3/贴图/动作/表情），再逐一 `HEAD`，**0 缺失**；`moc3` 头均为 `MOC3` 且版本字节为 **3**（Cubism 3，casepet 支持）。

> 站点为动态站点，皮肤/模型清单以 2026-12-20 快照为准。执行时若站点已变化，以执行快照为准并同步修正 totals。

### 2.2 总表

| 角色 | 英文名 | 角色 ID | 目录 id | 站点类型 | 皮肤数 | 素材文件 | 体积 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| J | J | 3094 | `j` | 可玩 | 3 | 145 | 30.8 MiB |
| Z女士 | Z（Madam Z，别名张之之） | 5012 | `madam_z` | **NPC** | 1（伪） | 39 | 8.1 MiB |
| 北方哨歌 | Windsong | 3077 | `windsong` | 可玩 | 5 | 244 | 54.2 MiB |
| 哑谜 | Enigma | 3143 | `enigma` | 可玩 | 3 | 132 | 37.9 MiB |
| 小梅斯梅尔 | Mesmer Jr. | 3057 | `mesmer_jr` | 可玩 | 3 | 42 | 8.9 MiB |
| 露西 | Lucy | 3086 | `lucy` | 可玩 | 3 | 255 | 45.3 MiB |
| 双生舞伶 | The Twins | 3149 | `the_twins` | 可玩 | 3 | 106 | 41.8 MiB |
| 诺拉 | NORA | 3151 | `nora` | 可玩 | 2 | 29 | 12.9 MiB |
| **合计** | | | | | **23** | **992** | **239.68 MiB** |

### 2.3 皮肤清单

> 每角色的「模型 URL 前缀」为 `https://model.merui.net/{l2d|chibi|spine|udimo}/{皮肤ID}/`；图片 URL 规则见 1.2；来源页面为角色页（Z女士为 NPC 页）。

#### J（3094）— 3 皮肤

来源页面：`https://uttu.merui.net/profiles/j/`

| 皮肤 ID | 中文名 | 英文名 | 类别 | 模型类型 | 站点缺失项 |
| --- | --- | --- | --- | --- | --- |
| 309401 | 默认 | Default | default | Live2D + Q版 Spine + 尤提姆 Spine | 无背景 |
| 309402 | 极速前线 | Top Speed Rider | insight | Live2D + Q版 Spine | 无尤提姆图、无背景 |
| 309403 | 野嗥 | The Lone Wolf's Howl | advanced | Live2D + Q版 Spine + 尤提姆 Spine | 无 |

#### Z女士（5012，NPC）— 1 伪皮肤

来源页面：`https://uttu.merui.net/npcs/madam_z/`

| 皮肤 ID | 中文名 | 英文名 | 类别 | 模型类型 | 站点缺失项 |
| --- | --- | --- | --- | --- | --- |
| 501201 | 默认 | Default | default（伪） | Live2D + Spine | 无立绘、半身像、皮肤卡、Q版图、尤提姆图、背景；无 Q版/尤提姆模型；无 `/profiles/`、`/garments/` 登记 |

#### 北方哨歌（3077）— 5 皮肤

来源页面：`https://uttu.merui.net/profiles/windsong/`

| 皮肤 ID | 中文名 | 英文名 | 类别 | 模型类型 | 站点缺失项 |
| --- | --- | --- | --- | --- | --- |
| 307701 | 默认 | Default | default | Live2D + Q版 Spine + 尤提姆 Spine | 无背景 |
| 307702 | 于此丈量 | Measuring the World | insight | Live2D + Q版 Spine | 无尤提姆图、无背景 |
| 307703 | 凿玉记 | Records from the Jade Hunt | free | Live2D + Q版 Spine | 无尤提姆图 |
| 307704 | 魇与夜 | The Nightmare's Trespasser | advanced | Live2D + Q版 Spine + 尤提姆 Spine | 无 |
| 307705 | 银色等高线 | Silver Isoheight | roar_jukebox | Live2D + Q版 Spine | 无尤提姆图 |

#### 哑谜（3143）— 3 皮肤

来源页面：`https://uttu.merui.net/profiles/enigma/`

| 皮肤 ID | 中文名 | 英文名 | 类别 | 模型类型 | 站点缺失项 |
| --- | --- | --- | --- | --- | --- |
| 314301 | 默认 | Default | default | Live2D + Q版 Spine + 尤提姆 Spine | 无背景 |
| 314302 | 填空题 | Cloze Testing | insight | Live2D + Q版 Spine | 无尤提姆图、无背景 |
| 314303 | 泅与问 | To Fathom the Depths | advanced | Live2D + Q版 Spine + 尤提姆 Spine | 无 |

#### 小梅斯梅尔（3057）— 3 皮肤

来源页面：`https://uttu.merui.net/profiles/mesmer_jr./`（站点 slug 末尾带英文句点；本库目录用 `mesmer_jr`）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 模型类型 | 站点缺失项 |
| --- | --- | --- | --- | --- | --- |
| 305701 | 默认 | Default | default | **Spine** + Q版 Spine + 尤提姆 Spine | 无 Live2D 模型、无背景 |
| 305702 | 工具理性主义者 | The Instrumentalist & Rationalist | insight | **Spine** + Q版 Spine | 无 Live2D 模型、无尤提姆图、无背景 |
| 305703 | 休假日 | A Day to Rest | basic | **Spine** + Q版 Spine | 无 Live2D 模型、无尤提姆图 |

#### 露西（3086）— 3 皮肤

来源页面：`https://uttu.merui.net/profiles/lucy/`

| 皮肤 ID | 中文名 | 英文名 | 类别 | 模型类型 | 站点缺失项 |
| --- | --- | --- | --- | --- | --- |
| 308601 | 默认 | Default | default | Live2D + Q版 Spine + 尤提姆 Spine | 无背景 |
| 308602 | 一个机器人的诞生 | A Robot Is Born | insight | Live2D + Q版 Spine | 无尤提姆图、无背景 |
| 308603 | 生如行棋 | The Queen's Game | unique | Live2D + Q版 Spine + 尤提姆 Spine | 无 |

#### 双生舞伶（3149）— 3 皮肤

来源页面：`https://uttu.merui.net/profiles/the_twins/`

| 皮肤 ID | 中文名 | 英文名 | 类别 | 模型类型 | 站点缺失项 |
| --- | --- | --- | --- | --- | --- |
| 314901 | 默认 | Default | default | Live2D + Q版 Spine + 尤提姆 Spine | 无背景 |
| 314902 | 异托邦来客 | Visitors from "Utopia" | insight | Live2D + Q版 Spine | 无尤提姆图、无背景；**`/garments/` 未列出**（仅角色页登记） |
| 314903 | 可编程挽歌 | Programmed Eulogy | advanced | Live2D + Q版 Spine + 尤提姆 Spine | 无 |

#### 诺拉（3151）— 2 皮肤

来源页面：`https://uttu.merui.net/profiles/nora/`

| 皮肤 ID | 中文名 | 英文名 | 类别 | 模型类型 | 站点缺失项 |
| --- | --- | --- | --- | --- | --- |
| 315101 | 默认 | Default | default | **Spine** + Q版 Spine + 尤提姆 Spine | 无 Live2D 模型、无背景 |
| 315102 | 缱绻的心巢 | Nest of Love | insight | **Spine** + Q版 Spine | 无 Live2D 模型、无尤提姆图、无背景 |

### 2.4 站点缺失与异常汇总（如实记录，不补占位）

1. **Z女士是 NPC**：站点角色/NPC 索引中未出现中文名「Z女士」的独立条目；`/profiles/` 无 Z，`/npcs/` 仅有 `slug=madam_z`、`id=5012`、`name="Z"`、`otherNames=["张之之"]`、`playable=null` 的条目，本方案据此对应。无 `/profiles/` 页、无 `/garments/` 皮肤登记；可用资源仅 `501201` 的 L2D 立绘、圆形头像、签名（`signature/501201.webp`）、Live2D 模型、Spine 模型。若任务所指「Z女士」另有页面，请提供链接后重核。
2. **`314902` 未被 `/garments/` 列出**：`/profiles/the_twins/` 的 `data-garments-data` 明确登记为 insight「异托邦来客 / Visitors from "Utopia"」，且 8 类图片与 Live2D/Q版模型齐全；按角色页收录，并在 README 七注明站点页面不一致。
3. **小梅斯梅尔、诺拉无 Live2D**：3+2 个皮肤的 `/l2d/` 全部 404；均有 `/spine/`、Q 版、默认皮肤的尤提姆 Spine。casepet 只能用复制目录方式（`-spine`），不能在线导入 L2D。
4. **尤提姆图缺失 10/22**：缺 `309402、307702、307703、307705、305702、305703、308602、314902、315102、314302`；其余 12 个皮肤有 `udimo/{id}.webp`。
5. **`live2dbg` 展示背景缺失 14/22**：仅 `309403、307703、307704、307705、305703、308603、314903、314303` 有；其余 404。所有默认皮肤均无背景。
6. **Z女士额外头像 `501210–501213`**：NPC 页出现 4 个仅有 `headicon_small` 的差分头像，无名称、无皮肤语义；**不收录**（见 8.2）。
7. **站点额外 L2D id**：`data-l2d-extra-ids` 出现 `628401`（J）、`624501`（北方哨歌）、`507401`（小梅斯梅尔）、`514901`（露西）、`648001`/`648703`（哑谜）。其中 `628401`、`514901` 模型可下载，其余 404。既有先例（卡戎 `527901`）未收录此类 id，本批同样**不收录**，仅在 README 七记录。
8. 除上述已登记缺失外，本方案清单内的预期资源全部 200，无零字节、无 HTML 误存。

---

## 3. 入库设计：目录、命名、manifest、README

### 3.1 新增目录（只新增这 8 个）

```
characters/
├── j/            # J（3094）
├── madam_z/      # Z女士（5012，NPC）
├── windsong/     # 北方哨歌 Windsong（3077）
├── enigma/       # 哑谜 Enigma（3143）
├── mesmer_jr/    # 小梅斯梅尔 Mesmer Jr.（3057）
├── lucy/         # 露西 Lucy（3086）
├── the_twins/    # 双生舞伶 The Twins（3149）
└── nora/         # 诺拉 NORA（3151）
```

每个目录内按 1.2 的固定结构生成；**不得**出现 `tools/`、`scripts/`、`handoff/`、`dist/`、临时文件或 `.DS_Store`。

### 3.2 命名

角色目录：`j`、`madam_z`、`windsong`、`enigma`、`mesmer_jr`、`lucy`、`the_twins`、`nora`。

皮肤图片文件名（`{皮肤ID}_{皮肤slug}`，扩展名 `.webp`）：

| 角色 | 皮肤 slug |
| --- | --- |
| J | `309401_default`、`309402_top-speed-rider`、`309403_the-lone-wolfs-howl` |
| Z女士 | `501201_default` |
| 北方哨歌 | `307701_default`、`307702_measuring-the-world`、`307703_records-from-the-jade-hunt`、`307704_the-nightmares-trespasser`、`307705_silver-isoheight` |
| 哑谜 | `314301_default`、`314302_cloze-testing`、`314303_to-fathom-the-depths` |
| 小梅斯梅尔 | `305701_default`、`305702_the-instrumentalist-rationalist`、`305703_a-day-to-rest` |
| 露西 | `308601_default`、`308602_a-robot-is-born`、`308603_the-queens-game` |
| 双生舞伶 | `314901_default`、`314902_visitors-from-utopia`、`314903_programmed-eulogy` |
| 诺拉 | `315101_default`、`315102_nest-of-love` |

签名：

- 7 个可玩角色：`characters/<slug>/signature/{角色ID}_{slug}.webp`，源 `https://assets.merui.net/signature/{角色ID}.webp`。
- Z女士：源为 `https://assets.merui.net/signature/501201.webp`（站点按资源 ID 提供，`5012.webp` 为 404；实测 476×336 WebP，与既有角色签名尺寸一致；NPC 页未展示签名，属 CDN 直取）。建议命名 `characters/madam_z/signature/501201_madam_z.webp`，并在 `note` 中写明「站点按资源 ID 提供，非角色 ID」（待确认项 A2）。

模型：完全保留站点原始命名与内部相对路径，**禁止改名**。

### 3.3 `character.json`

沿用现有 schema，示例（J，数值为实测）：

```json
{
  "slug": "j",
  "id": "3094",
  "name_zh": "J",
  "name_en": "J",
  "source_page": "https://uttu.merui.net/profiles/j/",
  "skins": [
    {"id": "309401", "slug": "default", "zh": "默认", "en": "Default", "category": "default"},
    {"id": "309402", "slug": "top-speed-rider", "zh": "极速前线", "en": "Top Speed Rider", "category": "insight"},
    {"id": "309403", "slug": "the-lone-wolfs-howl", "zh": "野嗥", "en": "The Lone Wolf's Howl", "category": "advanced"}
  ],
  "file_count": 145,
  "bytes": 32261466,
  "category_counts": {"signature": 1, "illustration": 3, "illustration-l2d": 3, "portrait": 3, "skin-card": 3, "avatar": 3, "chibi": 3, "udimo": 2, "background": 1, "live2d-model": 108, "chibi-model": 9, "spine-model": 0, "udimo-model": 6}
}
```

> 上例仅展示字段与实测数值，`files` 数组从略；实际为 145 条完整相对路径。

- `category_counts` 必须覆盖现有 13 个键（无则为 0），`sum(category_counts)==file_count==len(files)`。
- Z女士的 `source_page` 用 NPC 页；`skins` 只有 `501201/default/default`，并在 README 七注明 NPC 伪皮肤。
- 校验和条目（`manifest.files[]`）按 1.2 的字段与顺序生成；图片需要有 `width/height/original_bytes/note`。

### 3.4 `manifest.json` 增量（只追加，不改旧条目）

1. `generated_at`：改为实际执行时间，格式 `YYYY-MM-DDTHH:MM:SS+08:00`。
2. `description`：在末尾追加
   `；第四批补充 J、Z女士（Z / Madam Z，NPC）、北方哨歌（Windsong）、哑谜（Enigma）、小梅斯梅尔（Mesmer Jr.）、露西（Lucy）、双生舞伶（The Twins）、诺拉（NORA）`。
3. `characters`：追加 8 个对象（顺序同第 0 节），每个含 `slug/id/name_zh/name_en/source_page/skins/file_count/bytes`。
4. `casepet_models`：追加 **58** 条（109 → 167）：
   - J 8（3 Live2D + 3 Q版 + 2 尤提姆）
   - Z女士 2（1 Live2D `501201` + 1 Spine `501201-spine`；无 Q版/尤提姆）
   - 北方哨歌 12（5 + 5 + 2）
   - 哑谜 8（3 + 3 + 2）
   - 小梅斯梅尔 7（3 Spine `-spine` + 3 Q版 + 1 尤提姆）
   - 露西 8（3 + 3 + 2）
   - 双生舞伶 8（3 + 3 + 2）
   - 诺拉 5（2 Spine `-spine` + 2 Q版 + 1 尤提姆）
5. `totals`：改为
   ```json
   {"characters": 22, "files": 2504, "bytes": 623694685}
   ```
   注意：**不新增 `skins` 键**（现有 schema 没有）；皮肤总数只出现在 README 合计行。
6. `files`：追加 992 条，路径前缀只能是 `characters/{8 个新 slug}/`；每条带 `source_url`、`source_page`、`bytes`、`sha256`。其中 `314902` 的 `skin-card` 因 `/garments/` 未登记，`source_page` 记角色页；Z女士全部图片/签名记 NPC 页。
7. 旧 1512 条 `files`、旧 14 个 `characters`、旧 109 条 `casepet_models` **JSON 级完全不变**（由 4.4 的脚本断言）。

### 3.5 `README.md` 更新

| 位置 | 改动 | 类型 |
| --- | --- | --- |
| 第 4 行 | 「已收录十四名角色」→「已收录二十二名角色」 | 改 1 行 |
| 顶部总数表 | 追加 8 行 + 合计改为 `**73** / **2504** / **594.8 MiB**`；表下补一条注：Z女士为 NPC，`501201` 为按资源 ID 记的伪默认皮肤 | 追加 + 改合计 1 行 |
| 「二、目录结构」 | 追加 8 个目录行；`brimley` 的树形符号 `└──` 改为 `├──`（纯排版） | 追加 + 改 1 行 |
| 「三、角色与皮肤清单」 | 在「宽檐帽」之后、`### 模型汇总` 之前追加 8 个角色小节（表头与现有 5 列一致）；Z女士小节标题写「Z女士 Z（5012，NPC）」 | 纯追加 |
| 「模型汇总」 | 追加 8 行：J 3/3/0/2；Z女士 1/0/1/0；北方哨歌 5/5/0/2；哑谜 3/3/0/2；小梅斯梅尔 0/3/3/1；露西 3/3/0/2；双生舞伶 3/3/0/2；诺拉 0/2/2/1 | 纯追加 |
| 「五、与 casepet 对接」 | 追加一段：小梅斯梅尔、诺拉仅 Spine，不能在线导入 L2D；Z女士模型 ID `501201`（L2D+Spine），属 NPC | 纯追加 |
| 「六、已做的处理」 | 「下载」行改为「累计 2504 个文件（第一批 411 + 第二批 564 + 第三批 537 + 第四批 992）」；追加「第四批（8 角色，992 个文件）保持站点原始字节，未裁剪、未转码」；完整性校验追加「第四批另核 18 个 Live2D 模型 … 与 6 个 Spine 模型（18 个文件）…」 | 改 1 行 + 追加 |
| 「七、未获取的素材与原因」 | 追加 2.4 的 7 组缺失/异常条目 | 纯追加 |
| 「八、版权与使用说明」 | 追加第 7 条：第四批新增八角色素材同源，适用条款不变 | 纯追加 |

**明确不改**：既有 14 个角色的皮肤表内容、模型汇总旧行、缺失项旧行、版权旧条款。

### 3.6 总量算式（提交前必须成立）

```
角色：14 + 8 = 22
皮肤：50 + 23 = 73
素材文件：1512 + 992 = 2504
字节：372,369,485 + 251,325,200 = 623,694,685 B (594.80 MiB)
casepet_models：109 + 58 = 167
characters/ 文件：1526 + (992 + 8) = 2526
整合包文件条目：2526 + README + manifest = 2528（不含目录条目）
```

---

## 4. 浏览器工作师：抓取步骤与验收

### 4.1 分支与批次

- 唯一集成分支：`feat/batch4-8chars`（从 `origin/main` `edc20f0` 切出）。
- 抓取分 3 批，每批 1 个本地 commit（**不推 main、不打 tag**）：
  - A：J、北方哨歌、露西（3 角色，644 文件）
  - B：哑谜、双生舞伶、小梅斯梅尔（3 角色，280 文件）
  - C：诺拉、Z女士（2 角色，68 文件）
- 三批完成后统一由浏览器工作师做最终 squash 提交与发布（见 7.3）。

### 4.2 抓取步骤

1. 记录基线：`git rev-parse origin/main` 必须等于 `edc20f0…`；否则暂停并上报。
2. 打开 `/profiles/`，确认 7 个可玩角色 ID 与本方案一致；打开 `/npcs/madam_z/` 确认 Z女士。
3. 逐个打开 `/profiles/<slug>/`，抓取 `data-garments-data` 与 `data-l2d-extra-ids`；对 `314902` 额外记录「`/garments/` 未列出」。
4. 按第 2.3 表逐皮肤、逐类别构造 URL，`HEAD` 预检 200 后再 `GET`；404 直接跳过并登记缺失，**严禁改用其它图片/生成图**。
5. 模型：先取 `model3.json`/`.atlas`，解析引用后逐文件下载；保持目录层级与原始文件名。
6. 每个文件落盘后计算 `sha256`、字节数、图片宽高；写入 `character.json` 与 manifest 片段。
7. 每批结束运行 4.4 的零变更检查，通过后再进入下一批。
8. 全部完成后生成 `batch4-report.json`（角色/皮肤/文件/字节/缺失清单/站点快照 sha256），写入共享盘（不入库），供素材师与检修师使用。

### 4.3 抓取验收标准（全部满足才 PASS）

| # | 标准 | 判定方式 |
| --- | --- | --- |
| 1 | 仅 8 个新目录、23 个皮肤、992 个素材文件 | 目录枚举 + 计数 |
| 2 | 每个预期 URL 返回 200；404 项全部在 README 七登记 | URL 日志逐条比对 |
| 3 | 无零字节、无 HTML/JSON 错误页伪装成 webp | `file`/魔数检查 |
| 4 | 图片为 WebP，宽高 > 0 | 解码检查 |
| 5 | 18 个 L2D 引用 0 缺失，`moc3` 版本 3/4，`model3.json` Version=3 | 引用展开 + 头部字节 |
| 6 | 6 个 Spine 模型（小梅斯梅尔 3、诺拉 2、Z女士 1）的 `.skel`、`.atlas`、atlas 贴图页齐全 | 解析 atlas + HEAD |
| 7 | 每个 `character.json` 的 `file_count==len(files)==sum(category_counts)` | 断言脚本 |
| 8 | 站点缺失项与 2.4 完全一致，无新增 404 | 对比报告 |

### 4.4 「只新增、旧角色零变更」证明（发布门禁）

在集成分支与最终 main 上各跑一次，全部通过才允许打包：

```bash
BASE=edc20f0f3ba6d69400c1906a6c8f684e8cab5b76
NEW='j|madam_z|windsong|enigma|mesmer_jr|lucy|the_twins|nora'

# 1) 变更类型：只允许 A（新增新角色）与 M（README/manifest）
git diff --name-status $BASE HEAD | grep -vE "^(A[[:space:]]+characters/($NEW)/|M[[:space:]]+(README\.md|manifest\.json)$)" \
  && echo "FAIL: 存在越界变更" || echo "PASS: 变更范围正确"

# 2) 禁止删除/重命名
test -z "$(git diff --diff-filter=DR --name-only $BASE HEAD)" && echo "PASS: 无删除/重命名"

# 3) 旧角色目录树逐字节不变（14 个目录全部 exit 0）
for c in sonetto regulus apple x bkornblume sotheby druvis_iii schneider \
         cheng_heguang charon pavia click a_knight brimley; do
  git diff --quiet $BASE HEAD -- characters/$c || echo "FAIL: $c 被修改"
done

# 4) 旧 manifest 子集 JSON 级相等（脚本断言）
python3 verify_manifest.py --base $BASE \
  --expect-files 1512 --expect-chars 14 --expect-casepet 109
# 断言：files[:1512]、characters[:14]、casepet_models[:109] 与基线完全相等；
#       新增项路径前缀只属于 8 个新 slug；totals 数值等于 3.6 的算式。

# 5) 旧文件 blob 级不变（tree hash 对比）
for c in sonetto regulus apple x bkornblume sotheby druvis_iii schneider \
         cheng_heguang charon pavia click a_knight brimley; do
  a=$(git ls-tree -r $BASE -- characters/$c | sha256sum)
  b=$(git ls-tree -r HEAD  -- characters/$c | sha256sum)
  [ "$a" = "$b" ] || echo "FAIL: $c blob 变化"
done
```

补充人工检查：

- `git diff README.md` 的 `-` 行只能是 3.5 表中列出的「改 1 行」项（第 4 行、合计行、`brimley` 树形符号、下载累计行）；其余必须全是 `+`。
- `git status --porcelain` 为空（工作区无临时文件）。
- 未对 `HBrOcean/Casepet` 执行任何写操作（本任务不挂载该仓库）。

---

## 5. 素材师：整理检查清单与判定标准

### 5.1 结构 / 命名

- [ ] 只有 8 个新目录；每个目录含 `character.json`、`signature/`、`images/`、`models/`（Z女士无 chibi/udimo 子目录）。
- [ ] 图片文件名严格为 `{皮肤ID}_{皮肤slug}.webp`，与 3.2 表一致。
- [ ] 目录/文件名只含 `[a-z0-9_./-]`；无空格、无中文、无大小写混用。
- [ ] 模型目录名为皮肤 ID，内部文件名与站点一致；未出现 `model3.json`/`.atlas` 被改名。
- [ ] 无 `__MACOSX`、`.DS_Store`、`*.tmp`、`*.part`、`*.html`。
- [ ] 每角色默认皮肤的立绘（或 L2D 立绘）/头像与角色页目视一致，未串图（Z女士核对 NPC 页）。

### 5.2 完整性与引用

- [ ] 992 个素材文件 + 8 个 `character.json`，逐角色计数与 2.2 表一致。
- [ ] 每个 `model3.json` 的 `Moc/Textures/Motions/Expressions` 引用全部存在（大小写敏感）。
- [ ] 每个 `.atlas` 的贴图页全部存在；`.skel` > 1 KB。
- [ ] `moc3` 魔数 `MOC3`，版本字节 3 或 4；`model3.json` `Version==3`。
- [ ] 18 个 Live2D 模型、6 个 Spine 模型与 2.2 表的模型类型一致（小梅斯梅尔、诺拉不得出现 `models/live2d`）。

### 5.3 元数据 / 校验和

- [ ] 每个文件 `bytes` 与磁盘一致、`sha256` 与 `sha256sum` 一致。
- [ ] `source_url` 与实际下载 URL 一致；`source_page` 按类别取值（角色页 / `/garments/` / `/live2d-sandbox/` / Z女士 NPC 页）。
- [ ] 图片 `width/height` 正确；无占位图（如 1×1、纯色、重复 hash）。
- [ ] 同角色同类别图片 sha256 无重复；若有重复，登记并说明是否站点原样。
- [ ] `manifest.files[]` 顺序符合 1.2；`character.json` 与 manifest 中同一路径的 bytes/sha256 完全一致。

### 5.4 判定阈值

| 判定 | 条件 |
| --- | --- |
| **PASS** | 5.1–5.3 全满足；缺失项 100% 与 2.4 对齐；旧角色零变更脚本通过 |
| **CONDITIONAL PASS** | 仅存在已登记的站点 404（不补图）；且每角色失败文件 ≤ 2 且不影响模型可加载 |
| **FAIL** | 出现未登记 404、模型引用缺失、moc3 版本不支持、占位/替代素材、旧角色变更、命名不符合规范 |

---

## 6. 工程检修师：修复边界与退回触发

### 6.1 可在本角色内修复

| 缺陷 | 允许动作 |
| --- | --- |
| 单文件下载失败/截断（站点仍 200） | 重新下载该文件，更新 bytes/sha256 |
| `character.json` / manifest 字段错误 | 修正 path/source_url/bytes/sha256/width/height/category/role |
| JSON 语法错误、键顺序、缩进 | 修正为 2 空格 UTF-8，保持 schema |
| 文件名/目录名不符规范（非模型内部） | 重命名图片并同步两处清单 |
| 清单顺序错误 | 按 1.2 重排，不改内容 |
| 打包问题（多余目录、`__MACOSX`） | 重新打包并复算 zip sha256 |

### 6.2 不可修复（禁止越界）

- 修改 `model3.json` / `.moc3` / `.atlas` / `.skel` / 贴图内部结构或引用。
- 转码、压缩、裁剪、缩放、补边、AI 修复、用其它皮肤/角色素材替代。
- 臆造皮肤名、缺失项、来源 URL、sha256。
- 删除站点已登记皮肤行来「消除」缺失。
- 修改已有 14 个角色的任何文件或 manifest 旧条目。
- 修改 `HBrOcean/Casepet`。

### 6.3 退回浏览器工作师重取的触发条件（任一即触发）

1. `HEAD` 404 且带重试（3 次、指数退避、间隔 ≥10s）后仍 404。
2. 同一文件连续 2 次下载 sha256 不一致，或 `Content-Length` 与实际字节不符。
3. `model3.json` 引用文件缺失、moc3 非 3/4、atlas 贴图页缺失。
4. 角色页与 `/garments/` 的皮肤 ID/名称冲突，无法用 2.3 表解释。
5. 单角色失败文件 > 2，或失败集中在同一模型。
6. 站点页面内容相对 2026-12-20 快照发生变化（ID/名称/资源路径）。
7. 发现疑似反爬/验证码/限流导致内容不完整。

退回时附带：失败 URL 列表、HTTP 状态、响应头、重试记录、期望 sha256、站点快照时间。

---

## 7. 角色交接与最终提交/发布

### 7.1 推荐交接模型（基于同一特性分支）

**推荐：单集成分支 + 串行写入窗口 + 共享盘小文件交接。**

- 内容（约 239 MiB）只走 git 分支 `feat/batch4-8chars`，避免共享盘容量压力。
- 同一时刻只允许一个角色写分支，顺序：浏览器工作师 → 素材师 → 工程检修师 → 浏览器工作师。
- 若必须并行：按角色开 `feat/batch4-<slug>` 分支，由浏览器工作师串行合入集成分支；**禁止两人同时改 `manifest.json`**。
- 交接报告不提交到 main（v1.1.0 的 `chore(batch3): drop handoff reports from main` 已表明报告不应留在 main）。

共享盘目录（仅放 KB 级报告）：

```
/trae/shared/agv2_e6ea0699a118db5dc8e2ae51397737f984a8bc60/batch4/
├── baseline.json                 # 基线 commit、旧目录 tree hash
├── site-snapshot.sha256          # 角色页/garments/npcs HTML 快照哈希
├── manifest.fragment.<slug>.json # 每角色 manifest 片段（素材师产出）
├── qa-report.<slug>.json         # 检查结果、失败/缺失清单
└── release-notes.md              # 浏览器工作师最终发布正文
```

### 7.2 角色间交接门禁

| 交接 | 交付物 | 通过条件 |
| --- | --- | --- |
| 浏览器 → 素材师 | 分支 commit + 每角色 `manifest.fragment` + 抓取日志 | 4.3 全 PASS |
| 素材师 → 检修师 | `qa-report.<slug>.json`（FAIL/CONDITIONAL 明细） | 5.4 判定非 PASS |
| 检修师 → 浏览器 | 修复 commit + 修复说明（改了什么、未改什么） | 6.1 范围内且复检通过 |
| 素材师/检修师 → 浏览器（终验） | 全量 QA 报告 | 5.4 PASS + 4.4 零变更 PASS |

### 7.3 最终提交（只产生 1 个 main 提交）

由浏览器工作师执行；建议 `git merge --squash` 或 PR squash merge：

```bash
git fetch origin
git checkout main && git pull --ff-only
test "$(git rev-parse HEAD)" = "edc20f0f3ba6d69400c1906a6c8f684e8cab5b76"

git checkout feat/batch4-8chars
# 最后一次全量校验：4.3 + 4.4 + 5.4
git checkout main
git merge --squash feat/batch4-8chars
git commit -m "feat(batch4): add 8 characters (J, Z, Windsong, Enigma, Mesmer Jr., Lucy, The Twins, NORA)"
```

要求：

- 1 个 commit（squash），提交信息沿用 `feat(batch…)` 风格。
- 提交前 `git status --porcelain` 为空；提交后 `git diff --stat origin/main HEAD` 只含 8 个新目录 + README + manifest。
- **不**把 `handoff/`、`dist/`、脚本、报告提交进 main。
- 若 main 有分支保护，改用 PR + Squash and merge；tag 在合并完成后打。

### 7.4 打包

在 main 提交后、干净工作区构建：

```bash
mkdir -p dist
for s in j madam_z windsong enigma mesmer_jr lucy the_twins nora; do
  (cd characters && zip -r -X "../dist/$s.zip" "$s")
done
zip -r -X dist/casepet-resourse-v1.2.0.zip README.md manifest.json characters
cp /trae/shared/agv2_e6ea0699a118db5dc8e2ae51397737f984a8bc60/batch4/release-notes.md dist/release-notes.md
unzip -t dist/*.zip
sha256sum dist/*.zip > dist/SHA256SUMS
```

- 角色 zip 根为 `<slug>/`，含 `character.json`，不含 README/manifest（与 v1.1.0 一致）。
- 整合包顶层为 `README.md`、`manifest.json`、`characters/`。
- 整合包文件条目必须为 **2528**（characters 2526 + 2，不含目录条目），角色包文件数 = 2.2 表 + 1（`character.json`）。
- 打包后再次运行 4.4 脚本，确认打包未改动工作区。

### 7.5 发布

```bash
git tag v1.2.0
git push origin main
git push origin v1.2.0
gh release create v1.2.0 dist/j.zip dist/madam_z.zip dist/windsong.zip dist/enigma.zip \
  dist/mesmer_jr.zip dist/lucy.zip dist/the_twins.zip dist/nora.zip \
  dist/casepet-resourse-v1.2.0.zip \
  --title "角色素材包 v1.2.0 — 新增 8 角色" --notes-file dist/release-notes.md
```

Release 正文必须包含（对齐 v1.1.0）：

1. 基线 commit、总量（22 角色 / 73 皮肤 / 2504 素材文件）。
2. 逐角色表：角色/英文名/角色 ID/皮肤数/文件数（含 `character.json`）/解压后体积/zip 体积。
3. 整合包表：文件条目 2528（不含目录）、体积。
4. 9 个资产的 SHA-256 表。
5. 来源、版权与禁止商用/公开再分发声明。
6. `unzip -t` 与「2528 = 2526 + README + manifest」校验说明。

若 `gh` 无 token 或权限不足：**停止发布**，保留已推送的 main 与 tag，上报待授权；不得改用非约定渠道分发。

### 7.6 发布后验证

- 下载 9 个资产，逐个比对 SHA-256。
- `unzip -l` 角色包文件数 = 表值 + 1；整合包 = 2528。
- 解压整合包，逐字节比对 `characters/` 与 `git archive` 的 main 快照（或 `git ls-tree` 清单）。
- 再次运行 4.4 零变更脚本（对 tag）。
- 确认 Release 无第 10 个多余 asset，main 无发布后新提交。

---

## 8. 风险、站点缺失项与待确认项

### 8.1 风险

| 风险 | 影响 | 缓解 |
| --- | --- | --- |
| Z女士是 NPC，打破「仅可玩角色」惯例 | 目录语义、casepet 识别、README 说明 | 单列「NPC 伪皮肤 501201」，README 七注明；默认执行，待确认 A1 |
| `314902` 不在 `/garments/` | 审核者质疑来源 | 以 `/profiles/the_twins/` 登记为准，README 七注明 |
| 站点在分批期间更新 | ID/文件 sha 漂移 | 固定基线快照；合并前重算 sha；变化项重取并记录 |
| 本批 239.68 MiB / 992 文件 | 仓库体积近翻倍、克隆变慢 | 一次 Release、9 assets；不做中间发布 |
| 小梅斯梅尔、诺拉无 L2D | casepet 在线导入不可用 | README 五注明只能复制 `-spine` 目录 |
| 站点额外 L2D id | 被误收导致范围膨胀 | 明确排除，README 七记录 |
| GitHub 权限/分支保护未知 | 无法直推或建 Release | 执行前确认 token 与保护规则；改用 PR squash |
| 编码/文件名大小写 | Windows 端加载失败 | UTF-8 清单；模型引用大小写敏感校验 |
| zip 元数据污染 | 整合包条目数不符 | `zip -X`，打包后 `unzip -l` 断言 2528 |

### 8.2 站点缺失项（不补占位）

- Z女士：无 `/profiles/`、无 `/garments/`、无立绘/半身像/皮肤卡/Q版图/尤提姆图/背景、无 Q版/尤提姆模型；仅 L2D 立绘、头像、签名、L2D/Spine 模型。
- 小梅斯梅尔 3 个皮肤、诺拉 2 个皮肤：无 Live2D 模型。
- 尤提姆图缺 10 个皮肤（清单见 2.4）。
- `live2dbg` 背景缺 14 个皮肤（清单见 2.4）。
- `314902`：`/garments/` 未列出（角色页有登记）。
- Z女士额外头像 `501210–501213`：不收录。
- 额外 L2D id `628401/624501/507401/514901/648001/648703`：不收录。
- 站点不提供静态表情 PNG；表情随 Live2D `expressions/` + `motions/` 提供。

### 8.3 待确认项（默认值已给出，不阻塞审批）

| 编号 | 事项 | 默认方案 |
| --- | --- | --- |
| A1 | Z女士是否按 NPC 收录、显示名用「Z女士」还是站点名「Z」 | 收录；`name_zh=Z女士`、`name_en=Z`、目录 `madam_z`，README 注明别名张之之；若所指另有页面需先给链接 |
| A2 | Z女士签名文件名与内容 | `501201_madam_z.webp`，`note` 说明站点按资源 ID 提供、NPC 页未展示；实测 476×336，发布前目视复核 |
| A3 | 是否收录 `501210–501213` 差分头像 | 不收录（无名称、无皮肤语义） |
| A4 | 是否收录额外 L2D id | 不收录（沿用卡戎先例） |
| A5 | 版本号与标题 | `v1.2.0` / 「角色素材包 v1.2.0 — 新增 8 角色」 |
| A6 | 提交方式 | squash 为 1 个 main commit；tag 用轻量 tag（与 v1.0.0/v1.1.0 一致） |
| A7 | README 目录树 `brimley` 符号改动 | 允许（仅排版） |
| A8 | GitHub token / 分支保护 | 执行前确认；无权限则停在上报 |

---

## 9. 审批清单

- [ ] 同意只新增 8 个角色（J、Z女士、北方哨歌、哑谜、小梅斯梅尔、露西、双生舞伶、诺拉），不改旧角色与 Casepet。
- [ ] 同意 Z女士按 NPC 伪皮肤 `501201` 收录（A1）。
- [ ] 同意 `314902` 以角色页登记为准收录，并在 README 七注明（2.4-2）。
- [ ] 同意小梅斯梅尔、诺拉仅收录 Spine，不做 L2D 替代。
- [ ] 同意不收录 Z 额外头像与站点额外 L2D id（A3/A4）。
- [ ] 同意 3 批抓取/整理、最终 1 个 squash 提交、1 个 `v1.2.0` tag、1 个 Release（9 assets）。
- [ ] 同意发布前必须通过 4.4 零变更脚本与 5.4 PASS 判定。
- [ ] 确认 GitHub 写权限/分支保护策略（A8）。

---

> 本文件为**未跟踪的规划文档**，不属于资源库 tracked 内容；执行前可移动到仓库外或删除。`git status` 只会显示该未跟踪文件，已有 tracked 文件与提交均未改动。
