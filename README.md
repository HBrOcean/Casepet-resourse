# Casepet-resourse

[Casepet](https://github.com/Fletus-cry/Casepet) 的配套角色素材资源库，素材取自游戏资料站
[uttu.merui.net](https://uttu.merui.net)，已收录二十二名角色：

| 角色 | 英文名 | 角色 ID | 皮肤数 | 文件数 | 体积 |
| --- | --- | --- | --- | --- | --- |
| 十四行诗 | Sonetto | 3023 | 6 | 233 | 48.1 MiB |
| 星锑 | Regulus | 3025 | 5 | 124 | 40.5 MiB |
| APPLe先生 | APPLe | 3028 | 4 | 54 | 8.0 MiB |
| X | X | 3010 | 3 | 137 | 34.6 MiB |
| 柏林以东 | Bkornblume | 3020 | 3 | 42 | 11.9 MiB |
| 苏芙比 | Sotheby | 3009 | 4 | 170 | 34.0 MiB |
| 槲寄生 | Druvis III | 3003 | 5 | 198 | 39.5 MiB |
| 斯奈德 | Schneider | 3029 | 2 | 17 | 3.8 MiB |
| 程和光 | Cheng Heguang | 3137 | 3 | 163 | 33.9 MiB |
| 卡戎 | Charon | 3128 | 3 | 96 | 28.1 MiB |
| 狼群 | Pavia | 3015 | 3 | 42 | 13.0 MiB |
| 喀嚓喀嚓 | Click | 3049 | 2 | 80 | 11.5 MiB |
| 未锈铠 | A Knight | 3007 | 4 | 80 | 29.2 MiB |
| 宽檐帽 | Brimley | 3106 | 3 | 76 | 18.9 MiB |
| J | J | 3094 | 3 | 145 | 30.8 MiB |
| Z女士 | Z | 5012 | 1 | 39 | 8.1 MiB |
| 北方哨歌 | Windsong | 3077 | 5 | 244 | 54.2 MiB |
| 哑谜 | Enigma | 3143 | 3 | 132 | 37.8 MiB |
| 小梅斯梅尔 | Mesmer Jr. | 3057 | 3 | 42 | 8.9 MiB |
| 露西 | Lucy | 3086 | 3 | 255 | 45.3 MiB |
| 双生舞伶 | The Twins | 3149 | 3 | 106 | 41.7 MiB |
| 诺拉 | NORA | 3151 | 2 | 29 | 12.9 MiB |
| **合计** | | | **73** | **2504** | **594.8 MiB** |

> 「喀嚓喀嚓」（Click / 3049）为站点中文名；任务书写作「咔嚓咔嚓」系同字异写，本库以站点为准。

> 「Z女士」（`madam_z`，角色 ID 5012）为站点 `/npcs/` 中的 NPC（站点名 `Z`，别名「张之之」），无 `/profiles/` 页面、无 `/garments/` 皮肤登记；其 `501201` 为按资源 ID 记录的伪默认皮肤。

> 素材版权归《重返未来：1999》权利方所有，仅供个人学习交流，**不得商用**。详见文末「版权与使用说明」。

---

## 一、素材来源与获取方式

### 1. 站点结构

| 页面 | 用途 |
| --- | --- |
| `https://uttu.merui.net/profiles/` | 角色总览（内嵌全部角色基础数据） |
| `https://uttu.merui.net/profiles/{slug}/` | 角色详情：立绘、头像、皮肤、尤提姆、签名 |
| `https://uttu.merui.net/garments/` | 皮肤（服装）总览，内嵌皮肤 ID / 中英日韩名称 / 分类 |
| `https://uttu.merui.net/live2d-sandbox/` | 模型沙盒，内嵌可用 Live2D / Spine / Q 版 / 尤提姆模型目录 |

### 2. 图片直链规则

图片托管在 `https://assets.merui.net/{类别}/{资源ID}.webp`，本库用到的类别：

| 类别路径 | 含义 | 本库目录 |
| --- | --- | --- |
| `headicon_img` | 全身立绘（透明背景） | `images/illustration/` |
| `headicon_img_l2d` | Live2D 渲染立绘 | `images/illustration-l2d/` |
| `headicon_middle` | 半身像 | `images/portrait/` |
| `headskinicon_small` | 皮肤卡面图（带背景） | `images/skin-card/` |
| `headicon_small` | 圆形头像 | `images/avatar/` |
| `chibi` | Q 版立绘 | `images/chibi/` |
| `udimo` | 尤提姆（宠物）立绘 | `images/udimo/` |
| `characterskin/live2dbg` | 皮肤 Live2D 展示背景 | `images/background/` |
| `signature` | 角色签名（按角色 ID，非皮肤 ID） | `signature/` |

### 3. 模型直链规则

模型托管在 `https://model.merui.net/`，共四种：

| 路径 | 类型 | 文件 |
| --- | --- | --- |
| `/l2d/{id}/{id}.model3.json` | Live2D（Cubism 4） | `model3.json` + `moc3` + `textures/` + `motions/` + `expressions/` |
| `/chibi/{id}/{id}.skel` | Q 版 Spine | `.skel` + `.atlas` + 贴图 |
| `/spine/{id}/{id}.skel` | 全身 Spine 立绘 | `.skel` + `.atlas` + 贴图 |
| `/udimo/{id}/{id}.skel` | 尤提姆 Spine | `.skel` + `.atlas` + 贴图 |

`{id}` 为 6 位资源 ID，规则为「4 位角色 ID + 2 位皮肤序号」，例如十四行诗默认皮肤 `302301`、皮肤「巡礼颂」`302303`。

站点 `robots.txt` 对普通抓取为 `Allow: /`（`Content-Signal: search=yes, ai-train=no, use=reference`），本库仅作素材整理与引用，未做批量全站抓取。

---

## 二、目录结构

```
casepet-resourse/
├── README.md
├── manifest.json                  # 逐文件清单（角色/皮肤/类别/来源/尺寸/sha256）
└── characters/
    ├── sonetto/                   # 十四行诗 Sonetto
    │   ├── character.json         # 角色元数据、皮肤表、文件列表
    │   ├── signature/
    │   │   └── 3023_sonetto.webp
    │   ├── images/
    │   │   ├── illustration/      # 302301_default.webp …
    │   │   ├── illustration-l2d/
    │   │   ├── portrait/
    │   │   ├── skin-card/
    │   │   ├── avatar/
    │   │   ├── chibi/
    │   │   ├── udimo/
    │   │   └── background/
    │   └── models/
    │       ├── live2d/302301/     # 302301.model3.json + moc3 + textures/…
    │       ├── chibi/302301/      # 302301.skel + atlas + webp
    │       ├── spine/302301/
    │       └── udimo/302301/
    ├── regulus/                   # 星锑 Regulus
    ├── apple/                     # APPLe先生 APPLe
    ├── x/                         # X
    ├── bkornblume/                # 柏林以东 Bkornblume
    ├── sotheby/                   # 苏芙比 Sotheby
    ├── druvis_iii/                # 槲寄生 Druvis III
    ├── schneider/                 # 斯奈德 Schneider
    ├── cheng_heguang/             # 程和光 Cheng Heguang
    ├── charon/                    # 卡戎 Charon
    ├── pavia/                     # 狼群 Pavia（无 Live2D）
    ├── click/                     # 喀嚓喀嚓 Click
    ├── a_knight/                  # 未锈铠 A Knight
    ├── brimley/                   # 宽檐帽 Brimley
    ├── j/                         # J
    ├── madam_z/                   # Z女士 Z（NPC）
    ├── windsong/                  # 北方哨歌 Windsong
    ├── enigma/                    # 哑谜 Enigma
    ├── mesmer_jr/                 # 小梅斯梅尔 Mesmer Jr.（无 Live2D）
    ├── lucy/                      # 露西 Lucy
    ├── the_twins/                 # 双生舞伶 The Twins
    └── nora/                      # 诺拉 NORA（无 Live2D）
```

模型目录内保持站点原始文件名（`{id}.model3.json`、`{id}.moc3`、`textures/…`），目录名即资源 ID，
可直接被 casepet 识别，详见「四、与 casepet 对接」。

---

## 三、角色与皮肤清单

### 十四行诗 Sonetto（3023）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 302301 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 302302 | 洞悉 | Insight Garment | insight | 仅圆形头像（站点未提供其它图） |
| 302303 | 巡礼颂 | Parade Anthem | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |
| 302304 | 重叠的词句 | Emotion in Tranquility | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |
| 302305 | 未登记皮肤 | Unlisted Skin | 站点未登记 | 立绘 / L2D 立绘 / Q 版图 / Live2D 模型 / Q 版模型 |
| 302306 | 诗的礼赞 | In Praise of Poetry | free | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |

### 星锑 Regulus（3025）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 302501 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 |
| 302502 | 灼热闪耀之星 | A Flaring Star | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 |
| 302503 | 狂热分子 | The Fierce Fan | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 |
| 302504 | 启航！向明日 | Take Off! to the Future | unique | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 背景 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 302507 | 最强音 | The Greatest Chord | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |

### APPLe先生 APPLe（3028）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 302801 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 302802 | 博学而多汁 | Erudite and Juicy | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Q 版模型 / Spine 模型 |
| 302803 | 胡士托的回声 | Echoing to Woodstock | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Q 版模型 / Spine 模型 |
| 302804 | 智慧尽头 | The Fruit of Wisdom | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Q 版模型 / Spine 模型 |

### X（3010）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 301001 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 301002 | “无用”的天才 | Genius of Useless Inventions | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |
| 301003 | 沉默的呼吸 | Breathing in Silence | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |

### 柏林以东 Bkornblume（3020）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 302001 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 302002 | 不合时宜者 | The Misfit | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Q 版模型 / Spine 模型 |
| 302003 | 铅红的真相 | Truth Behind the Deep Red | roar_jukebox | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Q 版模型 / Spine 模型 |

### 苏芙比 Sotheby（3009）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 300901 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 300902 | 另一侧的世界 | World on the Other Side | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |
| 300903 | 帷幔深处 | Deep in the Curtains | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |
| 300904 | 红线缘 | The Red Thread of Fate | advanced | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 背景 / Live2D 模型 / Q 版模型 / 尤提姆模型 |

### 槲寄生 Druvis III（3003）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 300301 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 300302 | 熟识橡树之人 | The Druid | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图×2（300302、300303）/ Live2D 模型（300303）/ Q 版模型×2 |
| 300305 | 闹蛾儿 | Lady With Nao'E | advanced | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 背景 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 300306 | 荆棘环绕处 | Shrouded in Thorns | roar_jukebox | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |
| 300304 | 未登记皮肤 | Unlisted Skin | unlisted | Q 版图 / Q 版模型 |

### 斯奈德 Schneider（3029）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 302901 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 302902 | N/A | Insight Garment | insight | 无（仅站点登记，CDN 图片与模型全部 404） |

### 程和光 Cheng Heguang（3137）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 313701 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 313702 | 檐外鹭 | Breaking Free from a Burning Cage | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |
| 313703 | 第三秒 | The Third Second | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |

### 卡戎 Charon（3128）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 312801 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 312802 | 沉默与悲鸣 | Wailing Silence | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |
| 312803 | 亡者的恩赐 | Gift of the Dead | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |

### 狼群 Pavia（3015）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 301501 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 301502 | 我亲爱的好朋友们 | My Dear Good Friends | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Q 版模型 / Spine 模型 |
| 301503 | 狼之跃 | The Leap of a Wolf | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Q 版模型 / Spine 模型 |

### 喀嚓喀嚓 Click（3049）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 304901 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 304902 | 绝妙的角度 | The Best Angle | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |

### 未锈铠 A Knight（3007）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 300701 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 300702 | 加百列圣勋 | Order of St. Gabriel | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Q 版模型 / Spine 模型 |
| 300703 | 策马行山河 | Galloping Across Time | advanced | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 背景 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 300731 | 魂灵长青 | The Evergreen Soul | roar_jukebox | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |

### 宽檐帽 Brimley（3106）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 310601 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 310602 | 午后密密缝 | Sunset Sartor | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |
| 310604 | 思维驾驶者 | THOUGHT Ranger | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |

### J（3094）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 309401 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 309402 | 极速前线 | Top Speed Rider | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |
| 309403 | 野嗥 | The Lone Wolf's Howl | advanced | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 背景 / Live2D 模型 / Q 版模型 / 尤提姆模型 |

### Z女士 Z（5012，NPC）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 501201 | 默认 | Default | default | L2D 立绘 / 头像 / 签名 / Live2D 模型 / Spine 模型 |

### 北方哨歌 Windsong（3077）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 307701 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 307702 | 于此丈量 | Measuring the World | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |
| 307703 | 凿玉记 | Records from the Jade Hunt | free | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |
| 307704 | 魇与夜 | The Nightmare's Trespasser | advanced | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 背景 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 307705 | 银色等高线 | Silver Isoheight | roar_jukebox | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Live2D 模型 / Q 版模型 |

### 哑谜 Enigma（3143）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 314301 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 314302 | 填空题 | Cloze Testing | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |
| 314303 | 泅与问 | To Fathom the Depths | advanced | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 背景 / Live2D 模型 / Q 版模型 / 尤提姆模型 |

### 小梅斯梅尔 Mesmer Jr.（3057）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 305701 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 305702 | 工具理性主义者 | The Instrumentalist & Rationalist | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Q 版模型 / Spine 模型 |
| 305703 | 休假日 | A Day to Rest | basic | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 背景 / Q 版模型 / Spine 模型 |

### 露西 Lucy（3086）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 308601 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 308602 | 一个机器人的诞生 | A Robot Is Born | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |
| 308603 | 生如行棋 | The Queen's Game | unique | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 背景 / Live2D 模型 / Q 版模型 / 尤提姆模型 |

### 双生舞伶 The Twins（3149）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 314901 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Live2D 模型 / Q 版模型 / 尤提姆模型 |
| 314902 | 异托邦来客 | Visitors from "Utopia" | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Live2D 模型 / Q 版模型 |
| 314903 | 可编程挽歌 | Programmed Eulogy | advanced | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 背景 / Live2D 模型 / Q 版模型 / 尤提姆模型 |

### 诺拉 NORA（3151）

| 皮肤 ID | 中文名 | 英文名 | 类别 | 可获取素材 |
| --- | --- | --- | --- | --- |
| 315101 | 默认 | Default | default | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / 尤提姆图 / 签名 / Q 版模型 / Spine 模型 / 尤提姆模型 |
| 315102 | 缱绻的心巢 | Nest of Love | insight | 立绘 / L2D 立绘 / 半身像 / 头像 / 皮肤卡 / Q 版图 / Q 版模型 / Spine 模型 |

### 模型汇总

| 角色 | Live2D | Q 版 Spine | 全身 Spine | 尤提姆 Spine |
| --- | --- | --- | --- | --- |
| 十四行诗 | 5（302301/303/304/305/306） | 5 | 1（302301） | 1（302301） |
| 星锑 | 2（302504/302507） | 2 | 0 | 1（302504） |
| APPLe | 0 | 4 | 4 | 1（302801） |
| X | 3（301001/002/003） | 3 | 1（301001） | 1（301001） |
| 柏林以东 | 0 | 3 | 3 | 1（302001） |
| 苏芙比 | 3（300902/003/004） | 4 | 1（300901） | 2（300901/300904） |
| 槲寄生 | 4（300301/303/305/306） | 6 | 1（300301） | 2（300301/300305） |
| 斯奈德 | 0 | 1 | 1（302901） | 1（302901） |
| 程和光 | 3（313701/002/003） | 3 | 0 | 1（313701） |
| 卡戎 | 3（312801/002/003） | 3 | 0 | 1（312801） |
| 狼群 | 0 | 3 | 3（301501/002/003） | 1（301501） |
| 喀嚓喀嚓 | 2（304901/304902） | 2 | 0 | 1（304901） |
| 未锈铠 | 1（300731） | 4 | 3（300701/002/003） | 2（300701/300703） |
| 宽檐帽 | 3（310601/002/604） | 3 | 0 | 1（310601） |
| J | 3（309401/402/403） | 3 | 0 | 2（309401/403） |
| Z女士 | 1（501201） | 0 | 1（501201） | 0 |
| 北方哨歌 | 5（307701/702/703/704/705） | 5 | 0 | 2（307701/704） |
| 哑谜 | 3（314301/302/303） | 3 | 0 | 2（314301/303） |
| 小梅斯梅尔 | 0 | 3 | 3（305701/702/703） | 1（305701） |
| 露西 | 3（308601/602/603） | 3 | 0 | 2（308601/603） |
| 双生舞伶 | 3（314901/902/903） | 3 | 0 | 2（314901/903） |
| 诺拉 | 0 | 2 | 2（315101/102） | 1（315101） |

---

## 四、命名规则

1. 目录名、文件名统一小写 ASCII，不使用空格；皮肤 slug 由英文皮肤名转 kebab-case。
2. 图片：`{皮肤ID}_{皮肤slug}.webp`，例如 `302303_parade-anthem.webp`。
3. 签名：`{角色ID}_{角色slug}.webp`，例如 `3023_sonetto.webp`；例外：Z女士签名为站点按资源 ID `501201` 提供，记为 `501201_madam_z.webp`。
4. 模型：完全保留站点原始命名与内部相对路径（`{id}.model3.json`、`{id}.moc3`、`textures/…`、`motions/…`、`expressions/…`），
   因为 `model3.json` 内部以相对路径引用同名文件，改名会破坏模型。
5. 所有图片统一为 `.webp`（站点原生格式，保留透明通道）。

---

## 五、与 casepet 对接

casepet 以 `resources/default-models/{模型ID}/` 存放模型，并在 `resources/default-models/manifest.json`
中登记 `folder / id / name / kind`。本库结构与之一一对应：

| 本库路径 | 复制到 casepet | manifest 中的 folder | kind |
| --- | --- | --- | --- |
| `characters/<slug>/models/live2d/{id}` | `resources/default-models/{id}/` | `{id}` | `live2d` |
| `characters/<slug>/models/chibi/{id}` | `resources/default-models/{id}-q/` | `{id}-q` | `spine` |
| `characters/<slug>/models/spine/{id}` | `resources/default-models/{id}-spine/` | `{id}-spine` | `spine` |
| `characters/<slug>/models/udimo/{id}` | `resources/default-models/{id}-uttu/` | `{id}-uttu` | `spine` |

`manifest.json` 的 `casepet_models` 字段已按 casepet 的格式生成好上述条目（`casepet_folder`、
`casepet_name`、`kind`、`path`），可直接合并进 casepet 的 `resources/default-models/manifest.json`。

另外，casepet 支持直接输入模型 ID 在线导入（`https://model.merui.net/l2d/{id}/{id}.model3.json`），
例如十四行诗默认皮肤 `302305`（casepet 内置版本）或 `302301`、巡礼颂 `302303`；星锑可用 `302504` / `302507`。
APPLe 在站点只提供 Spine，不能用 Live2D 在线导入，请复制本库的 Spine 目录。

第四批的小梅斯梅尔（3057）、诺拉（3151）只提供 Spine 模型，不能用 Live2D 在线导入，请复制本库的 `models/spine/{id}` 与 `models/chibi/{id}` 目录。
Z女士为 NPC，模型 ID `501201`，同时提供 Live2D 与 Spine 两套；Live2D 可用 `https://model.merui.net/l2d/501201/501201.model3.json` 在线导入。

---

## 六、已做的处理

- **下载**：按角色页与皮肤页收集 ID，再按 CDN 规则逐文件下载；累计 2504 个文件（第一批 411 + 第二批 564 + 第三批 537 + 第四批 992），全部为站点原始字节。
- **去重**：按 sha256 对同角色、同类别图片查重，未发现重复图片（0 个）。
- **裁剪**：仅第一批对 7 张透明背景图片裁掉全透明边缘（立绘 4 张、半身像 3 张），
  原尺寸记录在 `manifest.json` 的 `note` 字段；裁剪后使用无损 WebP 重新编码，不影响画面内容。
  第二批（X / 柏林以东 / 苏芙比 / 槲寄生 / 斯奈德）保持站点原始字节，未裁剪、未转码，便于 sha256 溯源。
  第三批（程和光 / 卡戎 / 狼群 / 喀嚓喀嚓 / 未锈铠 / 宽檐帽，537 个文件）同样保持站点原始字节，未裁剪、未转码。
  第四批（8 角色，992 个文件）保持站点原始字节，未裁剪、未转码。
- **格式统一**：所有图片统一为 WebP，透明通道保留；模型文件保持原生格式（moc3 / skel / atlas / json / webp）。
- **命名统一**：见「四、命名规则」；模型目录统一为 `models/live2d`、`models/chibi`、`models/spine`、`models/udimo`。
- **完整性校验**：脚本核对每个 `model3.json` 引用的 moc3 / 贴图 / 动作 / 表情文件均存在，
  每个 Spine `atlas` 引用的贴图页均存在（累计校验结果 0 缺失）。
  第三批另核 12 个 Live2D 模型的 317 个引用文件与 31 个 Spine 目录的 62 个文件，全部通过，`moc3` 均为 Cubism 版本 3。
  第四批另核 18 个 Live2D 模型的 692 个引用文件、6 个全身 Spine 模型（18 个文件）与其余 Q 版 / 尤提姆 Spine 目录，全部通过，`model3.json` Version 均为 3，`moc3` 均为 Cubism 版本 3。

---

## 七、未获取的素材与原因

| 项目 | 情况 | 原因 |
| --- | --- | --- |
| 十四行诗 302305 的名称 | 标记为「未登记皮肤 / Unlisted Skin」 | 站点 `/garments/`、`/profiles/sonetto/` 均未登记该 ID，但立绘、Q 版与 Live2D 模型在 CDN 存在，故保留资源并标注 |
| 十四行诗 302305 的半身像 / 皮肤卡 / 圆形头像 | 未获取 | `assets.merui.net` 对应路径返回 404 |
| 十四行诗 302302（洞悉）除头像外的图片 | 未获取 | 站点仅提供 `headicon_small`，无立绘、半身像、皮肤卡、Q 版图 |
| APPLe 的 Live2D 模型 | 无 | 站点对 APPLe 只提供 Spine 模型（`/spine/3028xx`），无 `/l2d/3028xx` |
| 星锑 302501/302502/302503 的模型 | 无 | 站点模型目录仅提供 `302504`、`302507` |
| 星锑的全身 Spine 模型 | 无 | `/spine/3025xx` 全部 404 |
| 尤提姆模型（302501、302801 之外） | 无 | 站点仅提供 302301、302504、302801 的尤提姆 Spine；302501 只有尤提姆图片 |
| 静态表情差分图 | 未提供 | 站点不提供表情 PNG，表情以 Live2D `expressions/*.exp3.json` + 对应 `motions` 形式随模型提供，已完整收录 |
| 道具图标（`data_pic`）、剧情背景（`storybg`）、画廊素材、语音 | 未收录 | 属于道具 / 场景 / 全站资源，超出「角色素材」范围，按要求不抓取无关资源 |
| 默认皮肤以外的 `live2dbg` 背景 | 部分缺失 | 站点只为部分皮肤提供展示背景，其余无该资源 |
| 柏林以东、斯奈德的 Live2D 模型 | 无 | `/l2d/3020xx`、`/l2d/3029xx` 全部 404 |
| 苏芙比默认皮肤 300901 的 Live2D | 未获取 | 站点仅提供 chibi / spine / udimo；`300905/300906` 在 `/garments/` 无登记且 CDN 全部 404 |
| 槲寄生洞察皮肤的模型 ID | 300302（皮肤）/ 300303（模型） | 站点 catalog 的 assetId 为 `300303`，图片按皮肤 ID `300302`、模型按资源 ID `300303` 收录，`Q 版 300302` 为额外副本 |
| 槲寄生 300304 | 仅 Q 版图 + Q 版模型 | `/garments/` 未登记，按「未登记皮肤 / Unlisted Skin」收录；`300307` 及以后全部 404 |
| 斯奈德 302902 | 空皮肤（0 文件） | `/garments/` 有登记但名称为 N/A，图片与模型全部 404；站点标记 Version=CBT |
| 尤提姆图 / 模型 | 部分缺失 | 仅 X `301001`、柏林以东 `302001`、苏芙比 `300901/300904`、槲寄生 `300301/300305`、斯奈德 `302901` 存在，其余皮肤 404 |
| 第二批 `live2dbg` 展示背景 | 部分缺失 | 仅 X `301003`、柏林以东 `302003`、苏芙比 `300903/300904`、槲寄生 `300305/300306` 存在 |
| 第二批全身 Spine 模型 | 每个角色仅 1 个 | 仅 X `301001`、柏林以东 `302001-003`、苏芙比 `300901`、槲寄生 `300301`、斯奈德 `302901`，其余皮肤无 `/spine/` 资源 |
| 第三批 `live2dbg` 展示背景 | 12 项 404 | 仅未锈铠 `300703/300731`、狼群 `301503`、宽檐帽 `310604`、卡戎 `312803`、程和光 `313703` 存在，其余 12 个皮肤的 `characterskin/live2dbg/{id}.webp` 均返回 404 |
| 第三批尤提姆图 | 11 项 404 | 仅 300701、300703、301501、304901、310601、312801、313701 提供 `udimo/{id}.webp`，其余 11 个皮肤 404 |
| 未锈铠默认皮肤 300701 的 Live2D | 无 | 站点仅对 `300731`（魂灵长青 / roar_jukebox）提供 `/l2d/`，与 APPLe 只有 Spine 的情况同类 |
| 狼群（3015）全系 Live2D | 无 | `/l2d/3015xx` 全部 404，站点仅提供 chibi / spine / udimo |
| Z女士（NPC，5012） | 仅 1 个伪默认皮肤 `501201`；无立绘、半身像、皮肤卡、Q 版图、尤提姆图、背景，无 Q 版 / 尤提姆模型；无 `/profiles/`、无 `/garments/` 登记 | 站点 `/npcs/` 中为 NPC（站点名 `Z`，别名「张之之」），不参与可玩角色皮肤体系；另不收录差分头像 `501210`–`501213`（无名称、无皮肤语义） |
| 双生舞伶 314902（异托邦来客 / Visitors from "Utopia"） | 已收录 | 按角色页 `data-garments-data` 登记收录；方案核查记录称 `/garments/` 未列出该 ID，但 2026-12-20 快照的 `/garments/` 内嵌皮肤数据中可检索到 314902，二者不一致，此处以角色页登记为准并如实记录差异 |
| 第四批无 Live2D 的角色 | 小梅斯梅尔（3057，3 个皮肤）、诺拉（3151，2 个皮肤）的 `/l2d/` 全部 404 | 站点仅提供 Q 版 / 全身 Spine / 尤提姆 Spine；casepet 只能复制目录（`-spine` / `-q`），不能在线导入 L2D |
| 第四批尤提姆图 | 10 项 404 | 缺 `309402`、`307702`、`307703`、`307705`、`314302`、`305702`、`305703`、`308602`、`314902`、`315102`；其余 12 个皮肤有 `udimo/{id}.webp`（不含 Z女士 501201，见上表 Z 行） |
| 第四批 `live2dbg` 展示背景 | 14 项 404 | 仅 `309403`、`307703`、`307704`、`307705`、`314303`、`305703`、`308603`、`314903` 存在，其余 14 个皮肤（含所有默认皮肤）无背景（不含 Z女士 501201，见上表 Z 行） |
| 第四批站点额外 L2D id | 不收录 | `data-l2d-extra-ids` 出现 `628401`（J）、`624501`（北方哨歌）、`507401`（小梅斯梅尔）、`514901`（露西）、`648001 / 648703`（哑谜），属站点试装 / 沙盒 id，沿用第三批卡戎 `527901` 先例不收录 |

> 未使用任何替代图、占位图或生成素材，缺失项均如实标注。

---

## 八、版权与使用说明

1. 素材原始版权归《重返未来：1999》（Bluepoch）及其权利方所有；本库仅做下载、归类、重命名、裁剪与清单化整理。
2. 本库**仅供个人学习、研究与本地桌宠使用，禁止任何商业用途、二次售卖或公开再分发**。
3. 素材来源页面：`https://uttu.merui.net/profiles/{slug}/`、`https://uttu.merui.net/garments/`、
   `https://uttu.merui.net/live2d-sandbox/`；每个文件的精确来源 URL 记录在 `manifest.json` 中。
4. 本站为第三方资料站，其内容不代表官方授权；如权利方提出异议，应立即删除相关素材。
5. 使用本库造成的任何版权纠纷由使用者自行承担，与本库整理者无关。
6. 第三批新增六角色（程和光 / 卡戎 / 狼群 / 喀嚓喀嚓 / 未锈铠 / 宽檐帽）素材与前两批同源，适用条款不变。
7. 第四批新增八角色（J / Z女士 / 北方哨歌 / 哑谜 / 小梅斯梅尔 / 露西 / 双生舞伶 / 诺拉）素材与前三批同源，适用条款不变。
