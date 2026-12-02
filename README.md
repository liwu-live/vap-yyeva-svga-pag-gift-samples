# VAP / YYEVA / AlphaPlayer / SVGA / PAG 直播语聊礼物特效五格式测试样本

**Live & Voice Room Transparent Gift Animation Test Samples (VAP · YYEVA · AlphaPlayer · SVGA · PAG)**

> 本仓库免费提供同一款直播/语聊房礼物特效（**鲜花礼盒 / Flower Gift Box · `GFT-000031` · `v002`**）的**五格式透明动效标准测试包**，供 Android / iOS / Web / Flutter 客户端研发、语聊房源码搭建商与软件外包团队快速验证**透明通道渲染、首帧加载、内存占用、帧率稳定性与音画同步**。

<p align="center">
  <img src="preview/flower-gift-box.png" alt="Flower Gift Box Cover" width="260" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="preview/flower-gift-box.gif" alt="Flower Gift Box Voice Room Animation Preview" width="210" />
</p>

---

## 1. 测试样本参数（Sample Specs）

以下参数均对本仓库实际交付文件执行二进制解析与解码实测得出：

| 项目 | 实测参数 |
| --- | --- |
| 样本名称 | 鲜花礼盒（Flower Gift Box · `GFT-000031` · `v002` 测试版，画面含 `Liwu.Live` 测试水印） |
| 逻辑显示画布 | `750 × 1624 px`（竖屏全屏礼物规格） |
| 帧率 / 帧数 / 时长 | **VAP / YYEVA / AlphaPlayer / PAG**：`30 fps` / `110 帧` / `3.67–3.71 s`（VAP 有声容器 `3.71 s`，YYEVA & AlphaPlayer 有声容器 `3.69 s`）<br>**SVGA**：`15 fps` / `55 帧` / `3.67 s`（由 30 fps 源序列隔帧 step=2 导出） |
| 音频轨道 | **VAP / YYEVA / AlphaPlayer**：有声（`AAC-LC 44.1 kHz` 立体声）<br>**SVGA**：有声（内嵌 1 条独立音效）<br>**PAG**：静音（无音轨，不应用于验证 PAG 音频能力） |
| MP4 编码画幅与 Alpha 通道方向 | **VAP**：`1136 × 1632`（H.264 Main），**左彩右上半幅灰**（`rgbFrame: [0,0,750,1624]`、`aFrame: [754,0,375,812]`，内嵌原生 `vapc` box）<br>**YYEVA**：`1500 × 1624`（H.264 High），**左彩右灰**（`rgbFrame: [0,0,750,1624]`、`alphaFrame: [750,0,750,1624]`，内嵌 `yyeffectmp4json`）<br>**AlphaPlayer**：`1500 × 1624`（H.264 High），**左灰右彩**（左半 Alpha 遮罩、右半 RGB，直接匹配字节开源 `AlphaPlayer` Android `frag.sh` / iOS `bd_shaders.metal` 默认着色器） |
| 适用场景 | 语聊房 / 直播间 / 社交 App 全屏送礼特效接入与五格式体积/性能横向选型 |

---

## 2. 五格式实测体积与选型对比

同一套视觉动效按各播放器规范导出后的实测文件体积（十进制 MB，`1 MB = 1,000,000 B`，括号内附 MiB 对照）：

| 格式 | 样本目录与文件 | 实测体积 | 实际编码 / 帧率 / 音轨 | 封装与透明实现原理 | 客户端 SDK / 参考 |
| --- | --- | --- | --- | --- | --- |
| **VAP**（腾讯） | `samples/vap/flower-gift-box-vap.mp4` + `vapc.json` | **1.24 MB**（1.18 MiB） | `1136 × 1632` · 30 fps / 110 帧 · 3.71 s · 有声 | MP4 双通道（左彩右上半幅灰）+ 内嵌原生 `vapc` box 与配套 `vapc.json` | [Tencent/vap](https://github.com/Tencent/vap) |
| **YYEVA**（YY） | `samples/yyeva/flower-gift-box-yyeva.mp4` | **0.68 MB**（0.65 MiB） | `1500 × 1624` · 30 fps / 110 帧 · 3.69 s · 有声 | MP4 双通道（**左彩右灰**）+ `moov/udta/meta` 写入 `yyeffectmp4json` 压缩 Base64 元数据（`isEffect: 0` 纯透明模式） | [yylive/YYEVA](https://github.com/yylive/YYEVA) |
| **AlphaPlayer**（字节） | `samples/alphaplayer/flower-gift-box-alphaplayer.mp4` + `config.json` | **0.68 MB**（0.65 MiB） | `1500 × 1624` · 30 fps / 110 帧 · 3.69 s · 有声 | MP4 双通道（**左灰右彩**分屏）+ 外置标准 `config.json` | [bytedance/AlphaPlayer](https://github.com/bytedance/AlphaPlayer) |
| **SVGA** | `samples/svga/flower-gift-box.svga` | **9.98 MB**（9.52 MiB） | SVGA `2.1.0` · `750 × 1624` · 15 fps / 55 帧 · 3.67 s · 有声 | 位图帧序列打包容器（局部主体水印，透明背景无水印污染），历史语聊源码默认内置率最高 | [svga/SVGAPlayer-Web](https://github.com/svga/SVGAPlayer-Web) |
| **PAG**（腾讯） | `samples/pag/flower-gift-box.pag` | **6.22 MB**（5.93 MiB） | `750 × 1624` · 30 fps / 110 帧 · 3.67 s · 静音 | 私有高效动画容器，还原度高且支持端上动态文本/图片替换 | [Tencent/libpag](https://github.com/Tencent/libpag) |

> 注：以上为同款 `GFT-000031 v002` 样本的原始单文件体积（非压缩包体积）。不同动效复杂度、编码码率与是否包含 3D 粒子都会影响最终体积，建议在目标中低端真机上直接实测。

---

## 3. VAP / YYEVA / AlphaPlayer 核心差异速查

三者底层同属 **MP4 双通道透明视频（RGB 画面 + 灰度 Alpha 遮罩拼接）**，因此**纯透明基础礼物**在对齐通道方向后往往存在跨播放器兼容空间（如若自定义 AlphaPlayer 使用“左彩右灰”，也可直接复用 `samples/yyeva/flower-gift-box-yyeva.mp4` 的视频轨）；但在工程落地与动态融合场景中，三者存在明确协议差异：

| 对比项 | 腾讯 VAP | YY YYEVA | 字节开源 AlphaPlayer |
| --- | --- | --- | --- |
| **元数据存放方式** | 原生端读 MP4 内部 `vapc` box；Web 端配独立 `vapc.json` | JSON 经 zlib 压缩 + Base64 写入 MP4 `moov/udta/meta` Metadata，通过 `yyeffectmp4json[[...]]yyeffectmp4json` 标记定位 | 外置独立 `config.json`；开源版 Android `frag.sh` 与 iOS `bd_shaders.metal` 默认按**左灰右彩**半幅切分 |
| **本仓库样本通道方向** | 左彩（`750×1624`）+ 右上半幅灰（`375×812`） | **左彩右灰**（各 `750×1624`，`rgbFrame`/`alphaFrame` 写入元数据） | **左灰右彩**（各 `750×1624`，开箱直跑官方 Android/iOS Demo） |
| **动态融合字段协议** | `src[].srcTag` + `mFrame` / `frame`（支持图片与文字动态融合） | `effect[].effectTag` + `outputFrame` / `renderFrame`（支持头像/昵称/图文替换） | 开源版主打基础透明视频播放 |
| **工程复用边界** | **涉及动态换头像/昵称/铭牌时，三者元数据协议互不通用，必须按目标播放器重新导出，不能仅靠改文件名或替换 JSON 混用。** | 同左 | 同左 |

---

## 4. 免费下载测试包（Download）

- **GitHub Releases（推荐，按格式独立打包）**：前往本仓库右侧 [Releases](../../releases) 免登录下载单格式 zip（`vap` / `yyeva` / `alphaplayer` / `svga` / `pag`）或五格式合集包（`flower-gift-box-all-5-formats.zip`）。
- **国内镜像说明**：Gitee 同名公开镜像仓库同步完成后，将在此处补充国内直达下载链接。
- **完整性校验**：下载或克隆后可在仓库根目录执行下方命令核对 5 个核心样本文件的 SHA-256（清单见 [SHA256SUMS.txt](SHA256SUMS.txt)）：

```bash
shasum -a 256 -c SHA256SUMS.txt
```

---

## 5. 客户端联调常见避坑（FAQ）

1. **为什么普通播放器双击打开 VAP / YYEVA / AlphaPlayer 的 MP4 是分屏黑白/彩色画面？**  
   这是透明视频（Alpha Channel MP4）的标准编码方式——一部分区域存 RGB 色彩，另一部分存灰度透明遮罩，**必须经由对应客户端播放器 SDK 解码合成才会显示透明背景**；普通系统播放器看到分屏属于完全正常现象。本仓库三份 MP4 的实测通道方向如下：
   - `flower-gift-box-vap.mp4`（`1136 × 1632`）：**左彩 + 右上半幅灰**（`rgbFrame: [0,0,750,1624]`、`aFrame: [754,0,375,812]`）
   - `flower-gift-box-yyeva.mp4`（`1500 × 1624`）：**左彩右灰**（`rgbFrame: [0,0,750,1624]`、`alphaFrame: [750,0,750,1624]`，已内嵌 `yyeffectmp4json`）
   - `flower-gift-box-alphaplayer.mp4`（`1500 × 1624`）：**左灰右彩**（左半 `[0,0,750,1624]` 为 Alpha 遮罩，右半 `[750,0,750,1624]` 为 RGB）
2. **现有语聊源码选 SVGA 还是 VAP / YYEVA / AlphaPlayer？**  
   - 源码已内置 SVGA 且追求最快冷启动上线：可直接用 SVGA，但需关注复杂 3D 大礼物的文件体积与低端机内存峰值；
   - 需要高频上新大礼物并控制 CDN 流量与包体积：建议优先评估 **VAP / YYEVA / AlphaPlayer**——以本样本为例，MP4 双通道方案仅 `0.68–1.24 MB`，相比 SVGA 的 `9.98 MB` 体积缩小约 8–14 倍。
3. **测试重点建议**  
   建议直接拿计划覆盖的**中低端 Android 机型**与主流 iOS 机型实测：首帧出图耗时、连续播放 5 次后的内存回收、音画同步以及透明边缘是否有黑边或闪烁（注意本包 `PAG` 为静音版，测试音频同步请用 VAP / YYEVA / AlphaPlayer / SVGA）。

---

## 6. 现成商用礼物库与开服基础包（Commercial Gift Assets）

如果你的语聊房 / 直播 / 虚拟社交产品或外包项目需要**直接可商用的现货无水印礼物库**：

- **新建 APP 开服礼物基础包**：一次配齐开服所需全梯度现成礼物（破冰日常 / 互动升温 / 高能排面 / 大 R 压轴），支持有声 **SVGA + VAP 双格式**（或按需适配 YYEVA / AlphaPlayer / PAG）整包交付、商用授权清晰、**支持企业公对公与开具发票** → [查看新建 APP 礼物基础包](https://liwu.live/starter-pack/)
- **现货商用礼物商城在线预览**：按分类、档位与海外主题自由选款 → [访问 LIWU.LIVE 礼物商城](https://liwu.live/)

---

## 7. 使用授权说明（License）

本仓库中的测试文件仅授权用于**客户端播放器接入验证、格式选型与性能测试**，不得二次转售、重新打包分发或直接用于线上正式商业运营。完整条款见 [LICENSE](LICENSE)。
