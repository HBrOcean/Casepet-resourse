# 完整合集：全部 72 个角色

Casepet 素材资源库（`HBrOcean/Casepet-resourse`）**全量合集**。本 Release 不包含任何新的内容提交，
仅把 main 上已有的全部角色汇集成可直接下载的完整合集，tag `v1.5.1` 指向数据快照提交 `78ee4c5`。

## 数据快照

| 项 | 值 |
| --- | --- |
| 提交 | `78ee4c51f53f9124a8708e9b56d813029b07a035` |
| 对应版本 | `v1.5.0`（Batch 7，第七批） |
| 本 Release tag | `v1.5.1`（annotated，指向同一提交） |
| 说明 | 无新增/修改提交，仅打包发布；`characters/` 下素材与 `manifest.json`、`README.md` 与 v1.5.0 完全一致 |

## 规模

| 项 | 数值 |
| --- | --- |
| 角色数 | **72** |
| 皮肤总数 | **263** 套 |
| 素材文件数 | **12,816**（`manifest.json` 的 `files` 记录）+ 72 个 `character.json` = 12,888 |
| 素材总体积 | **3,225,689,687 字节**（约 3.004 GiB，含 `character.json` 为 3,226,734,177 字节） |
| Casepet 模型条目 | 649（`casepet_models`） |
| 合集 zip 合计 | 2,256,955,155 字节（2,152.4 MiB），解压后 3,247,398,640 字节 |

## 为什么拆成 3 卷

GitHub 单个 Release 附件上限为 **2 GiB**，而完整合集解压后约 3.0 GiB（打包后也超过 2 GiB），
因此**按角色分组拆成 3 个互相独立、各自自包含的 zip**（而不是把一个大 zip 切段）。
每卷都带完整的 `manifest.json` 与 `README.md`，三卷的 `characters/<slug>/` 目录互不重叠，
**不需要任何合并/拼接操作**——把三卷解压到同一目录即得到完整合集。

## 附件清单

| 附件 | 角色数 | 皮肤数 | 文件数 | 下载大小 | 解压后 |
| --- | --- | --- | --- | --- | --- |
| `casepet-resourse-full-v1.5.1-vol1-of3.zip` | 24 | 87 | 4,313 | 735,084,074 B（701.0 MiB） | 1,079,944,455 B（1,029.9 MiB） |
| `casepet-resourse-full-v1.5.1-vol2-of3.zip` | 24 | 87 | 4,152 | 756,987,648 B（721.9 MiB） | 1,083,409,006 B（1,033.2 MiB） |
| `casepet-resourse-full-v1.5.1-vol3-of3.zip` | 24 | 89 | 4,432 | 764,883,433 B（729.4 MiB） | 1,084,045,179 B（1,033.8 MiB） |
| **合计** | **72** | **263** | **12,897** | **2,256,955,155 B（2,152.4 MiB）** | **3,247,398,640 B（3,097.0 MiB）** |

每个 zip 内部结构：

```
manifest.json                 # 全库清单（72 角色，三卷各一份，内容相同）
README.md                     # 全库说明与角色总表
VOLUME-<n>-README.txt         # 本卷说明（卷号、所属角色、用法）
characters/<slug>/...         # 本卷角色素材，含 character.json
```

## 各卷内容

### casepet-resourse-full-v1.5.1-vol1-of3.zip（24 角色 / 87 皮肤 / 701.0 MiB）

`characters/` 下的目录：

```
a_knight/  (未锈铠 / A Knight, id=3007, 4 皮肤)
brimley/  (宽檐帽 / Brimley, id=3106, 3 皮肤)
click/  (喀嚓喀嚓 / Click, id=3049, 2 皮肤)
cornerstone/  (奠基石 / Cornerstone, id=3140, 3 皮肤)
dikke/  (帕米埃 / Dikke, id=3022, 3 皮肤)
druvis_iii/  (槲寄生 / Druvis III, id=3003, 5 皮肤)
fatutu/  (图图石子 / Fatutu, id=3109, 4 皮肤)
hedone/  (赫多涅 / Hedone, id=3156, 3 皮肤)
hissabeth/  (冷周六 / Hissabeth, id=3116, 4 皮肤)
igor/  (伊戈尔 / Igor, id=3092, 3 皮肤)
isolde/  (伊索尔德 / Isolde, id=3081, 4 皮肤)
jessica/  (洁西卡 / Jessica, id=3056, 4 皮肤)
marsha/  (玛尔纱 / Marsha, id=3127, 4 皮肤)
medicine_pocket/  (兔毛手袋 / Medicine Pocket, id=3047, 4 皮肤)
moldir/  (莫莉德尔 / Moldir, id=3121, 4 皮肤)
ms._stranger/  (无名者 / Ms. Stranger, id=3147, 3 皮肤)
narcissus/  (纳西索斯 / Narcissus, id=3157, 3 皮肤)
nautika/  (诺谛卡 / Nautika, id=3120, 3 皮肤)
schneider/  (斯奈德 / Schneider, id=3029, 2 皮肤)
semmelweis/  (塞梅尔维斯 / Semmelweis, id=3088, 4 皮肤)
sonetto/  (十四行诗 / Sonetto, id=3023, 6 皮肤)
sotheby/  (苏芙比 / Sotheby, id=3009, 4 皮肤)
the_twins/  (双生舞伶 / The Twins, id=3149, 3 皮肤)
voyager/  (远旅 / Voyager, id=3048, 5 皮肤)
```

### casepet-resourse-full-v1.5.1-vol2-of3.zip（24 角色 / 87 皮肤 / 721.9 MiB）

`characters/` 下的目录：

```
37/  (37 / 37, id=3066, 5 皮肤)
aleph/  (阿莱夫 / Aleph, id=3113, 4 皮肤)
an-an_lee/  (泥鯭的士 / An-an Lee, id=3039, 4 皮肤)
beryl/  (贝丽尔 / Beryl, id=3134, 3 皮肤)
brume/  (灰调蓝 / Brume, id=3135, 3 皮肤)
coppélia/  (珐琅眼 / Coppélia, id=3144, 4 皮肤)
enigma/  (哑谜 / Enigma, id=3143, 3 皮肤)
jiu_niangzi/  (曲娘 / Jiu Niangzi, id=3083, 3 皮肤)
kaalaa_baunaa/  (伽菈波那 / Kaalaa Baunaa, id=3070, 4 皮肤)
kiperina/  (库珀花环 / Kiperina, id=3117, 5 皮肤)
lucy/  (露西 / Lucy, id=3086, 3 皮肤)
madam_z/  (Z女士 / Z, id=5012, 1 皮肤)
marcus/  (马库斯 / Marcus, id=3065, 4 皮肤)
matilda/  (玛蒂尔达 / Matilda, id=3041, 4 皮肤)
mesmer_jr/  (小梅斯梅尔 / Mesmer Jr., id=3057, 3 皮肤)
nora/  (诺拉 / NORA, id=3151, 2 皮肤)
regulus/  (星锑 / Regulus, id=3025, 5 皮肤)
spathodea/  (可燃点 / Spathodea, id=3073, 4 皮肤)
tennant/  (坦南特 / Tennant, id=3043, 4 皮肤)
tuesday/  (蓝手帕 / Tuesday, id=3098, 4 皮肤)
ulrich/  (乌尔里希 / Ulrich, id=3107, 3 皮肤)
willow/  (笃笃骨 / Willow, id=3104, 4 皮肤)
windsong/  (北方哨歌 / Windsong, id=3077, 5 皮肤)
x/  (X / X, id=3010, 3 皮肤)
```

### casepet-resourse-full-v1.5.1-vol3-of3.zip（24 角色 / 89 皮肤 / 729.4 MiB）

`characters/` 下的目录：

```
6/  (6 / 6, id=3079, 5 皮肤)
anjo_nala/  (天使娜娜 / Anjo Nala, id=3100, 3 皮肤)
apple/  (APPLe先生 / APPLe, id=3028, 4 皮肤)
barcarola/  (芭卡洛儿 / Barcarola, id=3108, 3 皮肤)
bkornblume/  (柏林以东 / Bkornblume, id=3020, 3 皮肤)
charon/  (卡戎 / Charon, id=3128, 3 皮肤)
cheng_heguang/  (程和光 / Cheng Heguang, id=3137, 3 皮肤)
corvus/  (告死鸟 / Corvus, id=3132, 3 皮肤)
eternity/  (温妮弗雷德 / Eternity, id=3051, 4 皮肤)
everecho/  (回声谣 / Everecho, id=3145, 3 皮肤)
flutterpage/  (纸信圈儿 / Flutterpage, id=3105, 4 皮肤)
j/  (J / J, id=3094, 3 皮肤)
kakania/  (卡卡尼亚 / Kakania, id=3080, 5 皮肤)
liang_yue/  (梁月 / Liang Yue, id=3110, 3 皮肤)
lilya/  (红弩箭 / Lilya, id=3004, 4 皮肤)
lorentz_butterfly/  (洛伦兹蝴蝶 / Lorentz Butterfly, id=3139, 4 皮肤)
melania/  (梅兰妮 / Melania, id=3062, 4 皮肤)
mercuria/  (环状水星 / Mercuria, id=3095, 4 皮肤)
pavia/  (狼群 / Pavia, id=3015, 3 皮肤)
recoleta/  (虚构集 / Recoleta, id=3114, 4 皮肤)
rubuska/  (野树莓 / Rubuska, id=3125, 4 皮肤)
sentinel/  (玛丽安娜 / Sentinel, id=3126, 4 皮肤)
tooth_fairy/  (牙仙 / Tooth Fairy, id=3053, 5 皮肤)
vila/  (维拉 / Vila, id=3087, 4 皮肤)
```

## sha256 校验值

```
1cf043183cb962007d02f78940e1dbca650683992ebeb5b8bbfaaccef12e3a7b  casepet-resourse-full-v1.5.1-vol1-of3.zip
f4c3449c8813abcd08bb97de5054dbdc2ad2409cb3ff75f43214717adcfabf65  casepet-resourse-full-v1.5.1-vol2-of3.zip
096dfadd28310510299e821009f345585b3fa3797f289cdd2e17dae3c51b3934  casepet-resourse-full-v1.5.1-vol3-of3.zip
```

下载后校验：

```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
# Windows PowerShell
Get-FileHash .\casepet-resourse-full-v1.5.1-vol1-of3.zip -Algorithm SHA256
```

## 解压与使用

三个 zip 是**独立分卷**，不是切段文件，无需 `cat`/`7z x -t split` 之类的合并操作：

```bash
mkdir casepet-full && cd casepet-full
unzip /path/to/casepet-resourse-full-v1.5.1-vol1-of3.zip
unzip /path/to/casepet-resourse-full-v1.5.1-vol2-of3.zip
unzip /path/to/casepet-resourse-full-v1.5.1-vol3-of3.zip
# 解压后目录结构：
#   casepet-full/characters/<72 个角色>/
#   casepet-full/manifest.json
#   casepet-full/README.md
```

- 三卷都含同名 `manifest.json` / `README.md`（内容一致），解压时会提示是否覆盖，选择覆盖或跳过均可。
- 也可以只解压其中一卷，直接把需要的 `characters/<slug>/` 复制到 Casepet 的模型导入目录。
- 可用 `manifest.json` 的 `files` 数组逐文件核对 sha256 与字节数（每条含 `path`/`sha256`/`bytes`）。

## 逐角色小包

需要单个角色时，仍可使用历史 Release 中的逐角色压缩包：

- **v1.5.0**（第七批）提供 10 个角色的逐角色 zip 与 1 个本批整合包：igor、ulrich、corvus、brume、cornerstone、everecho、ms._stranger、hedone、narcissus、dikke。
- **v1.3.0 / v1.4.0** 的 Release 正文中记录了对应批次的角色变更与在线导入方式，但这两个 Release **本身未上传打包附件**，其角色素材请从本合集中获取（旧版逐角色打包并不存在于这两个 Release 的附件列表中）。

完整历史：v1.0.0 至 v1.4.0 的 Release 均未附打包文件，v1.5.0 起才开始附带 zip 附件。

## 版权与来源

素材来自 `uttu.merui.net` 的角色资料页，版权归原游戏及其权利人所有，本仓库仅作 Casepet 桌宠的资源整理与在线导入用途，请勿用于商业用途。
详细来源、许可声明与逐角色条目见仓库内 `README.md` 与 `manifest.json`。

