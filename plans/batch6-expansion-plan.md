# Casepet 素材资源库 · 第六批扩充方案（20 角色 / 74 套皮肤）

> 适用仓库：`HBrOcean/Casepet-resourse`（本地挂载 `/workspace/Casepet-resourse-g6ijsbrh`），目标分支 `main`。
> 基线：`main` @ `169b116`（`169b116d47c3e036c39bb7bee6b88d4469e51ab7`），`characters/` 树 `2074c7fcc73c8897a3638d6f012790efd288734d`。
> 站点盘点快照：2026-12-24，`uttu.merui.net`（Astro 站点，数据内嵌于 `/profiles/`、`/garments/` 页面脚本）。
> 配套数据：`plans/batch6-candidates.json`（20 角色 × 74 皮肤，逐皮肤含可用素材与 HTTP 证据字段，供抓取脚本直接消费）。
> 两个 `plans/*` 文件仅为**规划工件**，不进入仓库提交。

---

## 0. 结论摘要（可直接执行）

| 项 | 结果 |
| --- | --- |
| 基线角色目录 | **42 个**，`characters/` 树 `2074c7fcc73c8897a3638d6f012790efd288734d`，7120 文件 / 1,730,490,603 B（约 1650.3 MiB） |
| 站点角色总数 | **143 个**（`/profiles/` 内嵌总表 `const V=[{ID:`） |
| 站点与旧库同 ID 的角色 | **41 个**（`madam_z`(5012) 为 NPC，不在站点 `/profiles` 总表内） |
| 排除后候选池 | **102 个**（143 − 41） |
| 候选池中通过硬门槛者 | **67 个**（至少 1 套完整 Live2D + 1 套完整 Q 版） |
| 本批入选 | **20 个角色 / 74 套皮肤**，全部为 6 星角色 |
| 本批模型覆盖 | Live2D **73** 套 / Q 版 chibi **74** 套 / 尤提姆 Spine **45** 套 / 全身 Spine **0** 套 / 展示背景 **34** 套 |
| 预计新增体量 | **4,105 文件 / 1,109,352,768 B（约 1058 MiB）** |
| 交付方式 | 4 个抓取批次（每批 5 角色）→ 合并为 1 次提交 → 1 次发布（建议 tag `v1.4.0`） |

**硬约束达成情况**：20 个角色全部满足「≥1 套完整 Live2D（model3.json + moc3 为 Cubism 3 + 贴图齐全）且 ≥1 套完整 Q 版 chibi（.skel + .atlas + 贴图齐全）」；20 个 slug、20 个角色 ID、74 个皮肤资源 ID 与旧 42 角色 / 7120 文件清单**零重叠**；无占位、无空文件、无残缺素材。

---

## 1. 基线（本方案的事实基础）

### 1.1 main 实际 commit 与树哈希

```
git rev-parse origin/main            -> 169b116d47c3e036c39bb7bee6b88d4469e51ab7
git rev-parse origin/main:characters -> 2074c7fcc73c8897a3638d6f012790efd288734d
git rev-parse origin/main^{tree}     -> 456f9e6fa21f9f0b81ee0d73c793f1a9b4609735
```

当前 `manifest.json` 汇总：42 角色 / 7120 文件 / 1,730,490,603 B / 378 个 `casepet_models` 条目。

### 1.2 排除清单：42 个 slug（含目录 tree sha，用于第 7 节零变更比对）

| 目录 slug | ID | tree sha | 目录 slug | ID | tree sha |
| --- | --- | --- | --- | --- | --- |
| `37` | 3066 | `39626177904df6c0acdd4e622cfa7d2de6e12ca5` | `marcus` | 3065 | `c92a1adf56f81efb5b4ac448f408b2acf720cbe5` |
| `6` | 3079 | `77a3b61c83ec7e897248ece26ebbbb910f6e0cac` | `matilda` | 3041 | `99b630751b1fc84e41210f254cc1ed1a99f5c046` |
| `a_knight` | 3007 | `044b84c0b371ccba74179f90d4246070e7f02f97` | `medicine_pocket` | 3047 | `60560aec4938d99f27e5018790af69fdc60dbb1e` |
| `an-an_lee` | 3039 | `790a604fee2c065938590ab74d05b74dec199444` | `melania` | 3062 | `a68a5d9664d9336923d4d6a614426d4570afe731` |
| `apple` | 3028 | `b3da501f6d9470774cce59b9d11ff612fc8336f8` | `mercuria` | 3095 | `5870eb3161de30619e7cca24287243cf48ec3d20` |
| `bkornblume` | 3020 | `6aadf33e1e655eb2b73e35f3bc4bd9d06cc8be4e` | `mesmer_jr` | 3057 | `da8b7387c8ec29199eff43647239309915c3e1d2` |
| `brimley` | 3106 | `03f170d8d099b9645b3f6f53beb50792409f7868` | `nora` | 3151 | `279e0d27e0dd203ab97de64959191c4027e8cf20` |
| `charon` | 3128 | `3bbe0a1e7d3db9239d89d58379d706e0b57d0346` | `pavia` | 3015 | `ed56016d098f066ff629137b7bd986b105c7707b` |
| `cheng_heguang` | 3137 | `57a14b3fd41006100dff99fa9ffe94eac78fac34` | `regulus` | 3025 | `8e04037ac4f87c5b1e6c0f0565692831c39fa6dc` |
| `click` | 3049 | `da6794d01838f20d30553f155e934849ecad93a7` | `schneider` | 3029 | `f9ed2ea0502a6ab4661a919b0ed267f96449b23e` |
| `druvis_iii` | 3003 | `4786efff34f0594cd0c97616326dcb9c7968e478` | `semmelweis` | 3088 | `e73cd7268a4d7a5ee26cfec7221553f9ebf8215a` |
| `enigma` | 3143 | `6e9d46530f05139378bf699abca4a596f8e68010` | `sonetto` | 3023 | `ba5fbbbfca42553681e2e5be4e9e1b519be60639` |
| `eternity` | 3051 | `039053104e93bc47bcb0dd6d27c106a1f1b210d3` | `sotheby` | 3009 | `d063c23dbaf1c20f9a9c7e7a4a192ba72fc3f2fe` |
| `isolde` | 3081 | `8e9cd46ef2b81bd699ac9015eedeff5ac7c707da` | `spathodea` | 3073 | `0c6450fd48a1b6b4912ec22cff548efb2106cfc6` |
| `j` | 3094 | `e1ee0071c83800be066765f021734e7a7fcc70d2` | `tennant` | 3043 | `4fa59724b0fb4d5b98b823354ef08173f717d92b` |
| `jessica` | 3056 | `a36304e2df90329a70677169aba31eef266cb7d5` | `the_twins` | 3149 | `c5fc1a1c880e4874b1e674726d4387de54e319f3` |
| `kakania` | 3080 | `620e2aad89366e0c92e291354dbcf559b291b2a6` | `tooth_fairy` | 3053 | `fd2e43556b0f2500515bdeffa7e85bcbc9909ba3` |
| `kiperina` | 3117 | `5d30223a5b1ee6dae8efcf96419af69a653652e4` | `vila` | 3087 | `d88ae7250302604b1c49e64ff9fdca3e3e393de6` |
| `lilya` | 3004 | `d34dc26f21d66e5dceac8f515f45f8122a7f01a7` | `voyager` | 3048 | `36b029af96573adfe071d14e0eff18665a00ff68` |
| `lucy` | 3086 | `457be1c841dba01b0773d72b5a5e97c826db43ca` | `windsong` | 3077 | `effc1b981c87754b1986764406ad2331f870ef6c` |
| `madam_z` | 5012 | `8331a56180d4460e5db7faa8786b012afef0c567` | `x` | 3010 | `cdcd12369c79f94530afd51d1e94d9d9df9a9597` |

42 个 slug 逗号清单（便于脚本直接引用）：

```
37, 6, a_knight, an-an_lee, apple, bkornblume, brimley, charon, cheng_heguang, click, druvis_iii, enigma, eternity, isolde, j, jessica, kakania, kiperina, lilya, lucy, madam_z, marcus, matilda, medicine_pocket, melania, mercuria, mesmer_jr, nora, pavia, regulus, schneider, semmelweis, sonetto, sotheby, spathodea, tennant, the_twins, tooth_fairy, vila, voyager, windsong, x
```

### 1.3 站点规模与候选池

- 站点 `/profiles/` 总表共 **143** 个角色，`/garments/` 共 **443** 条皮肤记录。
- 143 个角色中，**41** 个与旧 42 目录同 ID（slug 或 ID 命中），全部排除。`madam_z`(5012) 在仓库中存在，但站点 `/profiles` 总表未登记该 NPC，故不参与本轮候选。
- 排除后候选池 = **102** 个角色。按皮肤数分布：4 皮肤 15 个（其中 `eagle` 无 Live2D 被淘汰，14 个可入选）、3 皮肤 54 个、2 皮肤 32 个、1 皮肤 1 个。
- 对 102 个候选逐皮肤探测 `model.merui.net` 后，**67 个角色至少 1 套完整 Live2D + 1 套完整 Q 版**，构成本批的合格池。

> 站点偶发单次假 404；本方案所有「缺失」判定均经 **3 次请求均 404** 确认。

---

## 2. 候选 20 角色清单

### 2.1 筛选规则（确定性、可复核）

1. **排除**：旧 42 个 slug / 角色 ID（第 1.2 节），以及 `madam_z`。
2. **硬门槛（按角色）**：至少 1 套皮肤满足 `/l2d/{id}/{id}.model3.json` 200 且 `.moc3` 200、贴图全部 200；至少 1 套皮肤满足 `/chibi/{id}/{id}.skel` 200 且 `.atlas` 200、贴图页全部 200。
3. **排序**：皮肤数降序 → 素材丰度（尤提姆 Spine 数、展示背景数、7 类立绘命中数）降序 → 版本分布人工收敛（避免集中于单一段）。
4. **结果**：14 个 4 皮肤角色 + 6 个 3 皮肤角色。20 个角色均为 6 星，版本跨度 1.3–3.7。

### 2.2 20 角色总览

| # | 中文名 | 英文名 | ID | slug | 版本 | 皮肤 | Live2D | chibi | udimo | 背景 | 文件 | MiB |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 纸信圈儿 | Flutterpage | 3105 | `flutterpage` | 2.3 | 4 | 4 | 4 | 3 | 2 | 211 | 61.7 |
| 2 | 阿莱夫 | Aleph | 3113 | `aleph` | 2.6 | 4 | 4 | 4 | 3 | 2 | 169 | 49.3 |
| 3 | 玛丽安娜 | Sentinel | 3126 | `sentinel` | 3.0 | 4 | 4 | 4 | 3 | 2 | 207 | 42.9 |
| 4 | 洛伦兹蝴蝶 | Lorentz Butterfly | 3139 | `lorentz_butterfly` | 3.5 | 4 | 4 | 4 | 3 | 2 | 221 | 49.4 |
| 5 | 珐琅眼 | Coppélia | 3144 | `coppélia` | 3.7 | 4 | 4 | 4 | 3 | 2 | 240 | 65.7 |
| 6 | 蓝手帕 | Tuesday | 3098 | `tuesday` | 2.1 | 4 | 4 | 4 | 2 | 2 | 196 | 44.6 |
| 7 | 笃笃骨 | Willow | 3104 | `willow` | 2.3 | 4 | 4 | 4 | 2 | 2 | 205 | 47.2 |
| 8 | 图图石子 | Fatutu | 3109 | `fatutu` | 2.4 | 4 | 4 | 4 | 2 | 2 | 244 | 61.8 |
| 9 | 虚构集 | Recoleta | 3114 | `recoleta` | 2.6 | 4 | 4 | 4 | 2 | 2 | 221 | 58.0 |
| 10 | 冷周六 | Hissabeth | 3116 | `hissabeth` | 2.7 | 4 | 4 | 4 | 2 | 2 | 223 | 53.5 |
| 11 | 莫莉德尔 | Moldir | 3121 | `moldir` | 2.8 | 4 | 4 | 4 | 2 | 2 | 205 | 53.0 |
| 12 | 野树莓 | Rubuska | 3125 | `rubuska` | 3.1 | 4 | 4 | 4 | 2 | 2 | 246 | 70.2 |
| 13 | 玛尔纱 | Marsha | 3127 | `marsha` | 3.3 | 4 | 4 | 4 | 2 | 2 | 215 | 58.9 |
| 14 | 伽菈波那 | Kaalaa Baunaa | 3070 | `kaalaa_baunaa` | 1.3 | 4 | 3 | 4 | 2 | 2 | 151 | 27.3 |
| 15 | 曲娘 | Jiu Niangzi | 3083 | `jiu_niangzi` | 1.6 | 3 | 3 | 3 | 2 | 1 | 172 | 53.1 |
| 16 | 天使娜娜 | Anjo Nala | 3100 | `anjo_nala` | 2.2 | 3 | 3 | 3 | 2 | 1 | 214 | 53.5 |
| 17 | 芭卡洛儿 | Barcarola | 3108 | `barcarola` | 2.4 | 3 | 3 | 3 | 2 | 1 | 153 | 35.4 |
| 18 | 梁月 | Liang Yue | 3110 | `liang_yue` | 2.5 | 3 | 3 | 3 | 2 | 1 | 181 | 44.7 |
| 19 | 诺谛卡 | Nautika | 3120 | `nautika` | 2.8 | 3 | 3 | 3 | 2 | 1 | 212 | 64.8 |
| 20 | 贝丽尔 | Beryl | 3134 | `beryl` | 3.2 | 3 | 3 | 3 | 2 | 1 | 219 | 62.8 |
| **合计** | | | | | | **74** | **73** | **74** | **45** | **34** | **4,105** | **1058** |

说明：
- 74 套皮肤中 **73 套**有完整 Live2D；唯一例外 `307004`（Kaalaa Baunaa「太阳何时瞑目」）站点未提供 L2D（3×404），但该角色其余 3 套完整，故角色仍满足「≥1 套」硬门槛，缺失如实记录（见第 8 节）。
- **74 套皮肤全部**有完整 Q 版 chibi；**45 套**有尤提姆 Spine；**34 套**有展示背景。
- 全部 20 角色的 `signature/{ID}.webp` 与 `/profiles/{slug}/` 均返回 200。

### 2.3 逐角色皮肤明细（可用素材 + 判定依据）

图例：L2D=完整 Live2D 套件；chibi=完整 Q 版；Spine=全身 Spine；udimo=尤提姆 Spine；背景=`characterskin/live2dbg`；立绘=7 类图片命中数/7。

#### 纸信圈儿 Flutterpage（3105，`flutterpage`，v2.3，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 310501 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 310502 | 啁啾来访日 | Chirpy Morning Ringer | insight | `chirpy-morning-ringer` | 有 | 有 | — | — | — | 6/7 | 3 | 4页 |
| 310503 | 明日的春风 | Gently Comes the Thawing Breeze | advanced | `gently-comes-the-thawing-breeze` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 4页 |
| 310504 | 原子时报晓 | Atomic Alarm | unique | `atomic-alarm` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 2页 |

判定依据：`/profiles/flutterpage/` 与 `signature/3105.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 阿莱夫 Aleph（3113，`aleph`，v2.6，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 311301 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 311302 | 无限议题 | Infinitude | insight | `infinitude` | 有 | 有 | — | — | — | 6/7 | 3 | 13页 |
| 311303 | 意象的欢宴 | A Feast of Imagery | advanced | `a-feast-of-imagery` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 4页 |
| 311304 | 迷走殿堂 | In His Palace | advanced | `in-his-palace` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 2页 |

判定依据：`/profiles/aleph/` 与 `signature/3113.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 玛丽安娜 Sentinel（3126，`sentinel`，v3.0，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 312601 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 312602 | 孽的锁链 | The Shackles of Sin | insight | `the-shackles-of-sin` | 有 | 有 | — | — | — | 6/7 | 3 | 4页 |
| 312603 | 镜廊宣言 | By Reflections Witnessed | advanced | `by-reflections-witnessed` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 5页 |
| 312606 | 称量罪与理 | Weighing Sin and Justice | advanced | `weighing-sin-and-justice` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 2页 |

判定依据：`/profiles/sentinel/` 与 `signature/3126.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 洛伦兹蝴蝶 Lorentz Butterfly（3139，`lorentz_butterfly`，v3.5，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 313901 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 10页 |
| 313902 | 雨、混沌、翅震颤 | Rain, Chaos, and Fluttering | insight | `rain-chaos-and-fluttering` | 有 | 有 | — | — | — | 6/7 | 3 | 12页 |
| 313903 | 致命银弦 | Finale in Silver | advanced | `finale-in-silver` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 2页 |
| 313904 | 我之野兽 | The Beast Within Me | advanced | `the-beast-within-me` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 2页 |

判定依据：`/profiles/lorentz_butterfly/` 与 `signature/3139.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 珐琅眼 Coppélia（3144，`coppélia`，v3.7，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 314401 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 5页 |
| 314402 | 自鸣乐器之歌 | Song of the Self-Playing Instrument | insight | `song-of-the-self-playing-instrument` | 有 | 有 | — | — | — | 6/7 | 3 | 6页 |
| 314403 | 醒时声 | Sounds that Wake Her | unique | `sounds-that-wake-her` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 22页 |
| 314404 | 窗外新世界 | A World Through the Porthole | advanced | `a-world-through-the-porthole` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 2页 |

判定依据：`/profiles/coppélia/` 与 `signature/3144.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 蓝手帕 Tuesday（3098，`tuesday`，v2.1，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 309801 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 309802 | 恐惧女主人 | Miss Horror | insight | `miss-horror` | 有 | 有 | — | — | — | 6/7 | 3 | 6页 |
| 309803 | 玉瓶宝鉴 | Story of the Jade Vase | advanced | `story-of-the-jade-vase` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 5页 |
| 309804 | 冷襁褓 | Cold Cradle | roar_jukebox | `cold-cradle` | 有 | 有 | — | — | 有 | 6/7 | 3 | 6页 |

判定依据：`/profiles/tuesday/` 与 `signature/3098.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 笃笃骨 Willow（3104，`willow`，v2.3，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 310401 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 310402 | 旷然独舞 | Lone Dancer | insight | `lone-dancer` | 有 | 有 | — | — | — | 6/7 | 3 | 4页 |
| 310403 | 第二枚预兆 | The Last Portent | advanced | `the-last-portent` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 5页 |
| 310404 | 裁春衫 | Reborn and Restored | roar_jukebox | `reborn-and-restored` | 有 | 有 | — | — | 有 | 6/7 | 3 | 4页 |

判定依据：`/profiles/willow/` 与 `signature/3104.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 图图石子 Fatutu（3109，`fatutu`，v2.4，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 310901 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 310902 | 消逝的涟漪 | Fading Ripples | insight | `fading-ripples` | 有 | 有 | — | — | — | 6/7 | 3 | 4页 |
| 310903 | 曲线的居所 | Casa of the Curved Lines | basic | `casa-of-the-curved-lines` | 有 | 有 | — | — | 有 | 6/7 | 3 | 9页 |
| 310905 | 故梦罅隙间 | Fragments of An Old Dream | advanced | `fragments-of-an-old-dream` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 8页 |

判定依据：`/profiles/fatutu/` 与 `signature/3109.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 虚构集 Recoleta（3114，`recoleta`，v2.6，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 311401 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 311402 | 卷首语 | Foreword | insight | `foreword` | 有 | 有 | — | — | — | 6/7 | 3 | 5页 |
| 311403 | 拉曼却幻想 | The Knight of La Mancha | advanced | `the-knight-of-la-mancha` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 5页 |
| 311404 | 文字，自始至终 | The Weight of Words | roar_jukebox | `the-weight-of-words` | 有 | 有 | — | — | 有 | 6/7 | 3 | 2页 |

判定依据：`/profiles/recoleta/` 与 `signature/3114.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 冷周六 Hissabeth（3116，`hissabeth`，v2.7，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 311601 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 2页 |
| 311602 | 电子丛林发展史 | Digital Jungle | insight | `digital-jungle` | 有 | 有 | — | — | — | 6/7 | 3 | 5页 |
| 311603 | 群蛇的春祭 | Serpentine Primavera | advanced | `serpentine-primavera` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 26页 |
| 311604 | 巫阳抚彗歌 | Verses to Heaven | roar_jukebox | `verses-to-heaven` | 有 | 有 | — | — | 有 | 6/7 | 3 | 2页 |

判定依据：`/profiles/hissabeth/` 与 `signature/3116.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 莫莉德尔 Moldir（3121，`moldir`，v2.8，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 312101 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 312102 | 永不遗忘的 | Things Never Forgotten | insight | `things-never-forgotten` | 有 | 有 | — | — | — | 6/7 | 3 | 4页 |
| 312103 | 石头城挽歌 | Idyll of the Luberon | advanced | `idyll-of-the-luberon` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 5页 |
| 312104 | 玫瑰午睡时 | Repose Amidst the Roses | roar_jukebox | `repose-amidst-the-roses` | 有 | 有 | — | — | 有 | 6/7 | 3 | 2页 |

判定依据：`/profiles/moldir/` 与 `signature/3121.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 野树莓 Rubuska（3125，`rubuska`，v3.1，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 312501 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 312502 | 魔笛手之梦 | The Piper's Dream | insight | `the-pipers-dream` | 有 | 有 | — | — | — | 6/7 | 3 | 4页 |
| 312503 | 踏影歌 | Song of the Shadow Dancer | advanced | `song-of-the-shadow-dancer` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 4页 |
| 312505 | 直到传奇成真 | The Legend-to-Be | roar_jukebox | `the-legend-to-be` | 有 | 有 | — | — | 有 | 6/7 | 3 | 2页 |

判定依据：`/profiles/rubuska/` 与 `signature/3125.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 玛尔纱 Marsha（3127，`marsha`，v3.3，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 312701 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 312702 | 我曾如此宣誓—— | And This I Swear | insight | `and-this-i-swear` | 有 | 有 | — | — | — | 6/7 | 3 | 7页 |
| 312703 | 不熄的怀抱 | The Ever-Burning Embrace | advanced | `the-ever-burning-embrace` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 2页 |
| 312704 | 告慰尘与惘 | Solace for the Lost | roar_jukebox | `solace-for-the-lost` | 有 | 有 | — | — | 有 | 6/7 | 3 | 2页 |

判定依据：`/profiles/marsha/` 与 `signature/3127.webp` 均 200；4 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 伽菈波那 Kaalaa Baunaa（3070，`kaalaa_baunaa`，v1.3，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 307001 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 1页 |
| 307002 | 仰望者 | The Star Reader | insight | `the-star-reader` | 有 | 有 | — | — | — | 6/7 | 3 | 2页 |
| 307003 | 勾手，起跳，悬停 | Swing, Rise, Suspend | advanced | `swing-rise-suspend` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 1页 |
| 307004 | 太阳何时瞑目 | Till the Sun Falls | basic | `till-the-sun-falls` | — | 有 | — | — | 有 | 6/7 | — | — |

判定依据：`/profiles/kaalaa_baunaa/` 与 `signature/3070.webp` 均 200；3 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；4 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 曲娘 Jiu Niangzi（3083，`jiu_niangzi`，v1.6，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 308301 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 308302 | 天光照衣 | Let There Be a Way Out | insight | `let-there-be-a-way-out` | 有 | 有 | — | — | — | 6/7 | 3 | 4页 |
| 308303 | 壁上桃源 | Blossom Spring Fairy | unique | `blossom-spring-fairy` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 12页 |

判定依据：`/profiles/jiu_niangzi/` 与 `signature/3083.webp` 均 200；3 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；3 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 天使娜娜 Anjo Nala（3100，`anjo_nala`，v2.2，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 310001 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 310002 | 无忧年代 | Carefree Days | insight | `carefree-days` | 有 | 有 | — | — | — | 6/7 | 3 | 4页 |
| 310003 | 恶之果 | Forbidden Fruit | unique | `forbidden-fruit` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 22页 |

判定依据：`/profiles/anjo_nala/` 与 `signature/3100.webp` 均 200；3 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；3 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 芭卡洛儿 Barcarola（3108，`barcarola`，v2.4，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 310801 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 310802 | 海风领奏 | As the Sea Breeze Leads | insight | `as-the-sea-breeze-leads` | 有 | 有 | — | — | — | 6/7 | 3 | 4页 |
| 310803 | 飞越行星带 | Asteroid Allegro | advanced | `asteroid-allegro` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 8页 |

判定依据：`/profiles/barcarola/` 与 `signature/3108.webp` 均 200；3 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；3 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 梁月 Liang Yue（3110，`liang_yue`，v2.5，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 311001 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 311002 | 青瓦之上 | Above the Green Tiles | insight | `above-the-green-tiles` | 有 | 有 | — | — | — | 6/7 | 3 | 7页 |
| 311003 | 照雪明 | The Moon's Reflection | unique | `the-moons-reflection` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 5页 |

判定依据：`/profiles/liang_yue/` 与 `signature/3110.webp` 均 200；3 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；3 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 诺谛卡 Nautika（3120，`nautika`，v2.8，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 312001 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 312002 | “未知”的背面 | Behind the "Unknown" | insight | `behind-the-unknown` | 有 | 有 | — | — | — | 6/7 | 3 | 8页 |
| 312003 | 名以光辉 | From Darkness, Light | unique | `from-darkness-light` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 41页 |

判定依据：`/profiles/nautika/` 与 `signature/3120.webp` 均 200；3 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；3 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

#### 贝丽尔 Beryl（3134，`beryl`，v3.2，6★）

| 皮肤ID | 中文名 | 英文名 | 类别 | 皮肤slug | L2D | chibi | Spine | udimo | 背景 | 立绘 | moc3 | 贴图 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 313401 | 默认 | Default | default | `default` | 有 | 有 | — | 有 | — | 7/7 | 3 | 4页 |
| 313402 | 水上浮光 | The Flowing Stream's Luster | insight | `the-flowing-streams-luster` | 有 | 有 | — | — | — | 6/7 | 3 | 23页 |
| 313403 | 释命运以弦音 | Plucking the Strings of Fate | unique | `plucking-the-strings-of-fate` | 有 | 有 | — | 有 | 有 | 7/7 | 3 | 4页 |

判定依据：`/profiles/beryl/` 与 `signature/3134.webp` 均 200；3 套 L2D 的 `model3.json` 均可解析且 `Version=3`，`moc3` 魔数 `MOC3`、版本 3，贴图/动作/表情逐个 200；3 套 chibi 的 `.skel`/`.atlas` 与贴图页均 200；明细见 `plans/batch6-candidates.json` 对应 `evidence` 字段。

### 2.4 与旧库零重叠证明

- 角色 ID：`3105, 3113, 3126, 3139, 3144, 3098, 3104, 3109, 3114, 3116, 3121, 3125, 3127, 3070, 3083, 3100, 3108, 3110, 3120, 3134` —— 与旧 42 角色 ID 交集为空。
- 皮肤资源 ID：共 74 个（4 位前缀 3070/3083/3098/3100/3104/3105/3108/3109/3110/3113/3114/3116/3120/3121/3125/3126/3127/3134/3139/3144），与 `manifest.json` 全部 204 个数值 ID 交集为空。
- 脚本比对结果：`overlap_with_existing_slug=[]`、`overlap_with_existing_character_id=[]`、`overlap_with_existing_resource_id=[]`（见 JSON `namespace_check`）。

---

## 3. 目录命名与结构

### 3.1 角色目录

- 目录名 = 站点 slug，即 `characters/<slug>/`。本批 20 个见 2.2 表。
- 19 个为纯 ASCII 小写（下划线分词，如 `lorentz_butterfly`、`kaalaa_baunaa`）。
- **非 ASCII 例外 1 个**：`coppélia`（珐琅眼）。站点 `/profiles/copp%C3%A9lia/` 为唯一有效 slug（`/profiles/coppelia/` 实测 404）；目录沿用站点原值 `characters/coppélia/`，`source_page` 写 URL 编码形式。
  - **决策点**：若执行/打包链路对非 ASCII 路径有兼容顾虑，可改用 ASCII 转录 `coppelia`，但须在 README 记录「`coppelia` → 站点 `coppélia`」映射，并保持 `source_page=https://uttu.merui.net/profiles/copp%C3%A9lia/`；默认按站点原值。
- 无纯数字 slug（区别于第五批 `37`/`6`）。

### 3.2 目录结构（逐字遵守现有约定）

```
characters/<slug>/
├── character.json                    # slug/id/name_zh/name_en/source_page/skins/file_count/bytes/category_counts/files
├── signature/<角色ID>_<slug>.webp
├── images/illustration/<皮肤ID>_<皮肤slug>.webp
├── images/illustration-l2d/<皮肤ID>_<皮肤slug>.webp
├── images/portrait/<皮肤ID>_<皮肤slug>.webp
├── images/skin-card/<皮肤ID>_<皮肤slug>.webp
├── images/avatar/<皮肤ID>_<皮肤slug>.webp
├── images/chibi/<皮肤ID>_<皮肤slug>.webp
├── images/udimo/<皮肤ID>_<皮肤slug>.webp        # 有则收，404 不建空目录
├── images/background/<皮肤ID>_<皮肤slug>.webp   # characterskin/live2dbg，有则收
├── models/live2d/<皮肤ID>/            # {id}.model3.json / {id}.moc3 / textures/ / motions/ / expressions/
├── models/chibi/<皮肤ID>/             # {id}.skel / {id}.atlas / 贴图
├── models/udimo/<皮肤ID>/             # 45 套
└── models/spine/<皮肤ID>/             # 本批 0 套（不建空目录）
```

### 3.3 皮肤子目录命名

- 皮肤目录名 = 6 位资源 ID（`{id}`）；模型内部文件名与相对路径保持站点原样，不改名。
- 图片文件名 = `{皮肤ID}_{皮肤slug}.webp`。
- 皮肤 slug 规则：英文皮肤名 → 小写 → 删除撇号/引号 → 非字母数字转 `-` → 去首尾 `-`。例如：
  - `Default` → `default`
  - `"Sweet Dream"` → `sweet-dream`
  - `The Piper's Dream` → `the-pipers-dream`
  - `Behind the "Unknown"` → `behind-the-unknown`
  - `The Moon's Reflection` → `the-moons-reflection`

### 3.4 不做的事（与前五批一致）

- 不裁剪、不转码、不改模型内部相对路径与文件名（保持站点原始字节）。
- 不抓 `/npcs/`、`data_pic`、`storybg`、画廊、语音；不收沙盒试装额外 ID。
- 未在 `/profiles` 登记的皮肤 ID 默认不做扩扫；如执行中发现「有模型 + ≥1 类图片」，按 `unlisted` 先例补录并在 README 七登记。

---

## 4. 分批抓取计划（4 批 × 5 角色 → 1 次提交）

**分支**：`git switch -c feat/batch6-20chars origin/main`（不要在当前 `trae/agent-*` 分支或 detached HEAD 上作业）。

| 批次 | 角色（slug） | 皮肤 | 预计文件 | 预计体积 |
| --- | --- | --- | --- | --- |
| B1 | flutterpage, aleph, sentinel, lorentz_butterfly, coppélia | 20 | 1,048 | 269 MiB |
| B2 | tuesday, willow, fatutu, recoleta, hissabeth | 20 | 1,089 | 265.2 MiB |
| B3 | moldir, rubuska, marsha, kaalaa_baunaa, jiu_niangzi | 19 | 989 | 262.6 MiB |
| B4 | anjo_nala, barcarola, liang_yue, nautika, beryl | 15 | 979 | 261.2 MiB |
| **合计** | 20 角色 | **74** | **4,105** | **1058 MiB** |

**抓取顺序**：按批次 B1→B4 串行；每批内按 2.2 表顺序逐角色、皮肤按 ID 升序。

**执行要点**：
1. 每批从 `plans/batch6-candidates.json` 读取角色与皮肤；按第 3 节路径抓取。
2. 请求节流：并发 ≤ 8，单 URL 超时 25s；**每个 URL 至少 3 次重试**，仅当 3 次均 404 才判定缺失。
3. 每批结束先跑第 5 节校验，通过后做一次 WIP 提交（仅本地，便于中断恢复）：`git add characters/<本批slug> && git commit -m "wip(batch6): <本批>"`。
4. 四批全部通过后合并为**一次提交**：

```bash
git reset --soft origin/main            # 保留工作区与索引，丢弃 4 个 WIP 提交
git add characters manifest.json README.md
git commit -m "feat(batch6): add 20 characters / 74 skins"
```

5. 发布：`git tag -a v1.4.0 -m "Batch 6: 20 characters"`（当前最新为 `v1.3.0`），推送分支与 tag 后创建 Release，正文用第 6 节模板。

---

## 5. 素材完整性检查标准（A–E）

每个角色、每个皮肤逐项断言，任一失败即该角色不合格（不得入库，由第 7 节顺延池替换）：

**A. 文件完整性**
1. 目录内无 0 字节文件；`character.json.files` 与磁盘实际文件集合完全相等（不含 `character.json` 自身）。
2. 每个 WebP 可解码、宽高 > 0；记录 `width/height/bytes/sha256`；同角色内图片 sha256 去重结果为 0 重复。
3. **无 HTML 误落盘**：任何 `.json/.webp/.skel/.atlas/.moc3` 文件头不得为 `<!DOCTYPE`/`<html`（404 错误页常被误存）。

**B. model3 引用**
1. `{id}.model3.json` 可解析为 JSON，`Version ∈ {3,4}`（本批实测全部为 3）。
2. `FileReferences.Moc` 指向的 `.moc3` 存在。
3. `FileReferences.Textures[]` 全部存在且为合法 WebP（`RIFF....WEBP`）。
4. `FileReferences.Motions{}` 与 `Expressions[]` 引用的 `motion3.json` / `exp3.json` 全部存在且可解析。
5. 模型目录内文件数与引用数一致。

**C. moc3 版本**
1. `.moc3` 首 4 字节为 `MOC3`。
2. 第 5 字节（偏移 4）为 Cubism 版本号，必须 ∈ {3,4}。本批 73 套全部为 **3**。

**D. Spine / Q 版 / 尤提姆 贴图**
1. `{id}.skel` 存在、非 0 字节（二进制或以 `{` 开头的 JSON）。
2. `{id}.atlas` 存在；解析其中所有贴图页文件名，逐一确认同目录文件存在且非 0 字节。
3. atlas 中 `size:` 与贴图实际像素一致（抽检）。

**E. manifest / 目录一致性 / 无重复路径**
1. `category_counts` 各项之和 = `file_count`；`bytes` = 实测总字节。
2. `manifest.json.files` 为全部角色 `files` 的并集，**路径唯一**；`characters[]` 与磁盘目录一一对应。
3. `casepet_models[]` 只为通过 A–D 的目录生成：`live2d/{id}`→`{id}`/`live2d`；`chibi/{id}`→`{id}-q`/`spine`；`spine/{id}`→`{id}-spine`/`spine`；`udimo/{id}`→`{id}-uttu`/`spine`。
4. 新 slug / 新资源 ID 与旧 42 无重复；每个角色至少 1 个 Live2D 与 1 个 Q 版目录。
5. 缺失项逐条写入「README 七」与 Release notes，不使用占位图。

---

## 6. README 与 Release notes 更新位置

### 6.1 README.md（十处）
1. **头部第 2–4 行**：`已收录四十二名角色` → `已收录六十二名角色`。
2. **顶部清单表**：追加 20 行（角色/英文名/ID/皮肤数/文件数/体积）；合计行更新为 `62 角色 / 233 皮肤 / 11225 文件 / 2,839,843,371 B（约 2708.3 MiB）`。
3. **二、目录结构**：补 20 行角色目录注释（标注 `coppélia` 非 ASCII slug；本批无 `models/spine`）。
4. **三、角色与皮肤清单**：新增 20 个 `### 中文名 English（ID）` 小节，各一张皮肤表（皮肤ID/中文名/英文名/类别/可获取素材），格式与既有 42 节一致。
5. **三、模型汇总**：追加 20 行（Live2D / Q 版 / 全身 Spine / 尤提姆 Spine 的数量与 ID 列表）。
6. **四、命名规则**：新增两条——① 非 ASCII slug（`coppélia`）沿用站点原值并以 URL 编码写入 `source_page`；② 皮肤英文名含撇号/引号时删除后转 kebab-case（先例 `the-pipers-dream`、`behind-the-unknown`）。
7. **五、与 casepet 对接**：注明「本批 73 套皮肤提供 Live2D，可在线导入 `https://model.merui.net/l2d/{id}/{id}.model3.json`；`307004` 无 L2D，仅作 Q 版/立绘收录」。
8. **六、已做的处理**：新增第六批统计行（20 角色 / 74 皮肤 / 4105 文件 / 1,109,352,768 B / 73 L2D / 74 chibi / 45 udimo / 34 背景），并写明「未裁剪、未转码、保持站点原始字节」。
9. **七、未获取的素材与原因**：新增第六批缺失明细（见第 8 节，逐类列数量与代表 ID）。
10. **文末版权段**：不改；如需补来源页说明，追加在「八、版权与使用说明」第 3 条。

### 6.2 Release notes（`v1.4.0`）模板

```markdown
## v1.4.0 — 第六批：新增 20 名角色（74 套皮肤）

### 新增角色（20）
纸信圈儿、阿莱夫、玛丽安娜、洛伦兹蝴蝶、珐琅眼、蓝手帕、笃笃骨、图图石子、虚构集、
冷周六、莫莉德尔、野树莓、玛尔纱、伽菈波那、曲娘、天使娜娜、芭卡洛儿、梁月、诺谛卡、贝丽尔

### 素材规模
- 角色：62（原 42 + 20）；皮肤：233（原 159 + 74）
- 文件：4,105；体积：1,109,352,768 B（约 1058 MiB）
- Live2D 73 / Q 版 chibi 74 / 尤提姆 Spine 45 / 展示背景 34 / 全身 Spine 0

### 可直接在线导入的模型
73 套皮肤提供 Live2D，形如 https://model.merui.net/l2d/{皮肤ID}/{皮肤ID}.model3.json
可直接在 casepet 中按模型 ID 导入；307004（Kaalaa Baunaa）无 L2D，仅提供 Q 版与立绘。

### 站点缺失项（已如实标注，未使用占位素材）
- Live2D：1 项（307004）
- 全身 Spine：74 项（本批候选池均未提供）
- 尤提姆 Spine 及尤提姆立绘：各 29 项
- characterskin/live2dbg 展示背景：40 项（含全部 20 个默认皮肤）

### 旧目录
原 42 个角色目录零变更（逐目录 tree sha 比对通过），manifest 旧条目逐字段一致。

### 版权
素材版权归《重返未来：1999》权利方所有，仅供个人学习交流，禁止商用与再分发。
```

---

## 7. 风险与回退

| 风险 | 表现 | 应对 |
| --- | --- | --- |
| 源站限速/抖动 | 单请求偶发假 404 | 并发 ≤8、每 URL 3 次重试、404 二次确认；`-1` 结果不入库 |
| 站点改版 | `/profiles/`、`/garments/` 内嵌数据锚点变化 | 脚本解析失败即中止，按附录 B 规则复核后重写 `batch6-candidates.json` |
| 素材临时缺失 | 某皮肤缺 L2D/贴图 | 用下方顺延池替换；仍不足则 README/Release 标注实际数量，不降标准 |
| 体量增长 | 新增约 1058 MiB，仓库总量约 2708 MiB | 分批抓取、不引入 LFS（与既有做法一致）；单文件均 <10 MiB |
| moc3 版本差异 | 出现版本 4 | 照收并记录版本号；casepet 支持 Cubism 3/4 |
| 误改旧目录 | 重命名、重编码、批量格式化 | 下方 4 道零变更核对；README 删除行 >0 或旧 tree sha 变化即回退 |
| 中断 | 抓取进程退出 | 每批 WIP 提交；重跑按「文件已存在且校验通过则跳过」幂等处理 |

**顺延池（同门槛，按序替换）**：

| 序 | 角色 | ID | 完整 L2D | 完整 chibi | 皮肤 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 伊戈尔 Igor | 3092 | 3 | 3 | 3 |  |
| 2 | 乌尔里希 Ulrich | 3107 | 3 | 3 | 3 |  |
| 3 | 告死鸟 Corvus | 3132 | 3 | 3 | 3 |  |
| 4 | 灰调蓝 Brume | 3135 | 3 | 3 | 3 |  |
| 5 | 奠基石 Cornerstone | 3140 | 3 | 3 | 3 |  |
| 6 | 回声谣 Everecho | 3145 | 3 | 3 | 3 |  |
| 7 | 无名者 Ms. Stranger | 3147 | 3 | 3 | 3 |  |
| 8 | 狩勋女巫红弩箭 Huntsworn Lilya | 3155 | 3 | 3 | 3 | 红弩箭换装变体，避免与已收录 lilya(3004) 混淆，暂不选 |
| 9 | 赫多涅 Hedone | 3156 | 3 | 3 | 3 |  |
| 10 | 纳西索斯 Narcissus | 3157 | 3 | 3 | 3 |  |
| 11 | 帕米埃 Dikke | 3022 | 3 | 3 | 3 |  |
| 12 | 讣告人 Necrologist | 3037 | 3 | 3 | 3 |  |

**旧 42 个角色零变更的核对方法**：

```bash
# 1) 42 个旧目录逐目录 tree sha 比对：必须全部相等
OLD="37 6 a_knight an-an_lee apple bkornblume brimley charon cheng_heguang click druvis_iii enigma eternity isolde j jessica kakania kiperina lilya lucy madam_z marcus matilda medicine_pocket melania mercuria mesmer_jr nora pavia regulus schneider semmelweis sonetto sotheby spathodea tennant the_twins tooth_fairy vila voyager windsong x"
for d in $OLD; do
  a=$(git rev-parse origin/main:characters/$d); b=$(git rev-parse HEAD:characters/$d)
  [ "$a" = "$b" ] || echo "CHANGED: $d $a -> $b"
done   # 输出为空即通过

# 2) 工作区 diff 只允许新目录 + manifest.json + README.md
git diff --name-only origin/main | grep -v -E '^(characters/('"$(echo $OLD | tr ' ' '|')"')/|manifest\.json$|README\.md$)'
# 输出为空即通过

# 3) manifest 旧条目逐字段零变更
python3 - <<'PY'
import json, subprocess
old = json.loads(subprocess.check_output(['git','show','origin/main:manifest.json']))
new = json.load(open('manifest.json'))
om = {c['slug']: c for c in old['characters']}; nm = {c['slug']: c for c in new['characters']}
assert all(nm[s] == om[s] for s in om), 'character 条目被改动'
of = {f['path']: f for f in old['files']}; nf = {f['path']: f for f in new['files']}
assert all(nf[p] == of[p] for p in of), 'files 条目被改动'
print('manifest 旧条目零变更 OK；新增文件', len(nf)-len(of), '新增角色', len(nm)-len(om))
PY

# 4) README 删除行只允许合计/总数两类数字行（人工复核）
git diff --numstat origin/main -- README.md
```

**回退方式**：
1. 未推送：`git reset --hard origin/main`，删除 `characters/` 下本批新增目录与两个规划工件。
2. 已推送单提交：`git revert <commit>`，删除 `v1.4.0` tag 与 Release（`git push --delete origin v1.4.0`）。
3. 单角色问题：仅删除该角色目录并从 `manifest.json.files`/`characters`/`casepet_models` 移除对应条目，重跑第 5、7 节校验后 amend 提交。

---

## 8. 站点缺失项按类别统计（本批 20 角色 / 74 套皮肤）

| 类别 | 缺失数 / 74 | 说明 |
| --- | --- | --- |
| Live2D（model3+moc3+贴图） | **1** | `307004`（Kaalaa Baunaa「太阳何时瞑目」，basic）：`model3.json` / `moc3` 均 3×404；该套仍有 chibi + 立绘 |
| Q 版 chibi（skel+atlas+贴图） | **0** | 74/74 齐全 |
| 全身 Spine（`/spine`） | **74** | 本批全部角色均未提供全身 Spine（对 50 个 3/4 皮肤候选共 164 套逐一探测均为 404；对照 `300401` 端点正常，排除 URL 误判） |
| 尤提姆 Spine（`/udimo`） | **29** | 45/74 有；每个角色的 insight 皮肤均缺（20 项），另 9 个 4 皮肤角色的第 4 套（roar_jukebox/basic/advanced）亦缺 |
| `images/udimo` 尤提姆立绘 | **29** | 与尤提姆 Spine 缺失基本一致 |
| `characterskin/live2dbg` 展示背景 | **40** | 34/74 有；**20 个默认皮肤全部没有**，insight 皮肤亦全部没有 |
| `images/illustration` 全身立绘 | **0** | 74/74 齐全 |
| `images/illustration-l2d` | **0** | 74/74 齐全 |
| `images/portrait` 半身像 | **0** | 74/74 齐全 |
| `images/skin-card` 皮肤卡 | **0** | 74/74 齐全 |
| `images/avatar` 头像 | **0** | 74/74 齐全 |
| `images/chibi` Q 版立绘 | **0** | 74/74 齐全 |

> 上表所有 404 均经 **3 次请求**确认；逐皮肤的 `image_http` 与 `missing_confirmed_3x404` 字段见 `plans/batch6-candidates.json`。

---

## 附录 A. 候选池结构（102 个）

| 皮肤数 | 候选数 | 其中通过硬门槛（≥1 完整 L2D+chibi） |
| --- | --- | --- |
| 4 | 15 | 14（`eagle` 无 L2D 被淘汰） |
| 3 | 54 | 36 |
| 2 | 32 | 17 |
| 1 | 1 | 0（`alien_t` 仅 1 皮肤且无 L2D） |
| **合计** | **102** | **67** |

## 附录 B. 可复现探测方法

| 数据 | 页面/端点 | 解析方式 |
| --- | --- | --- |
| 角色总表（143） | `https://uttu.merui.net/profiles/` | 从 `const V=[{ID:` 起按括号配对截取后求值 |
| 皮肤总表（443） | `https://uttu.merui.net/garments/` | 从 `const R=[{profile:` 起同上，取 `garment.id` / `category` / `slug` |
| 模型可用性 | `model.merui.net` | `HEAD /{l2d|chibi|spine|udimo}/{id}/{id}.{model3.json|moc3|skel|atlas}` |
| moc3 版本 | `model.merui.net` | `GET -r 0-63`，校验首 4 字节 `MOC3` 与偏移 4 的版本号 |
| 图片可用性 | `assets.merui.net` | `HEAD /{类别}/{id}.webp` |

## 附录 C. 合并后 manifest 预估

| 项 | 旧（v1.3.0） | 本批新增 | 合并后 |
| --- | --- | --- | --- |
| 角色 | 42 | 20 | **62** |
| 皮肤 | 159 | 74 | **233** |
| 文件 | 7,120 | 4,105 | **11,225** |
| 字节 | 1,730,490,603 | 1,109,352,768 | **2,839,843,371** |
| 约合 | 1650.3 MiB | 1058 MiB | **2708.3 MiB** |
| casepet_models | 378 | 待生成（73 L2D + 74 Q版 + 45 尤提姆 = 192） | 待实测 |

