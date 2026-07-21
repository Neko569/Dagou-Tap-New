# 大狗 Tap（DagouTap）

> 仿 [Mikutap](https://github.com/HFI5) 的点击/拖动节奏交互网页：屏幕被划成不可见的若干分区，点或滑过就会触发"狗叫 / 哈基米 / 叮咚鸡"的人声采样，落在节拍上的同时铺满全屏几何特效，背景由 Web Audio 实时合成的鼓组 + 和弦循环驱动。

纯前端项目，无任何构建工具、无 npm 依赖、无后端。直接用浏览器打开 `index.html` 即可运行（首次需要用户手势解锁音频）。

---

## 1. 技术栈

- **HTML + CSS**：单一 [index.html](file:///workspace/index.html)，所有 UI、设置面板、解锁弹窗都在一个文件里。
- **Vanilla JavaScript**：单一 [main.js](file:///workspace/main.js)（约 3200 行），`'use strict'`，无模块化、无打包。
- **Web Audio API**：背景鼓组、贝斯、和弦、节拍调度、WSOLA 延音纹理、动态压缩与滤波全用原生节点合成。
- **Canvas 2D**：全屏特效（`#fx`）与哈基米帝皇精灵图动画（`#dog-animation`）共用 2D 上下文。
- **Pointer Events**：统一处理鼠标 / 触摸 / 触控笔的多指输入。
- **Bilibili Toy SDK**（可选）：`window.toy` 提供云端设置同步与站内导航，仅 Bilibili App 内嵌页面可用。

无 `package.json`、无构建脚本、无外部 JS 库。

---

## 2. 目录结构

```
.
├── index.html              # 页面结构 + 内联 CSS
├── main.js                 # 全部交互逻辑
├── audio-data.js           # 自动生成：9 段 base64 WAV（不要手改）
├── Image/                  # 角色立绘与图集
│   ├── *_close_mouth.png   # 闭嘴立绘（4 套）
│   ├── *_open_mouth.png    # 张嘴立绘（4 套）
│   ├── donghaidihuang_atlas.webp   # 哈基米帝皇 12×9 精灵图（108 帧）
│   ├── donghaidihuang_icon.webp    # 帝皇按钮图标
│   ├── creator-avatar.jpg          # 作者头像
│   └── video.png                   # 开发视频封面
├── audio/                  # 原始 WAV，仅供 tools/ 重建 audio-data.js 使用，运行时不读取
├── docs/
│   └── audio-pitch-harmony.md      # 音高变调与和声设计依据
└── tools/                  # 离线工具，不参与网页运行
    ├── README.md                       # 工具使用说明
    ├── analyze_pitch.py                # YIN 音高检测 + 响度校准
    ├── build_audio_data.mjs            # 从 audio/ 重建 audio-data.js
    ├── build_character_animation.mjs   # 从 PNG 序列生成帝皇图集
    ├── verify_runtime_mapping.mjs      # 校验运行时映射与音高目标
    ├── verify_interaction_queue.mjs     # 校验输入队列与去重逻辑
    ├── verify_toy_cloud_flow.mjs       # 模拟 Toy SDK 验证解锁流程
    └── tmp/                            # 报告与试听音频输出（已 gitignore）
```

运行时只需要：`index.html`、`main.js`、`audio-data.js`、`Image/`。
`audio/` 与 `tools/` 不参与网页运行，发布时可以整体排除。

---

## 3. 核心功能

### 3.1 三套音色 + 角色立绘

| 音色 ID | 角色立绘 | 三个语义音节 |
| --- | --- | --- |
| `dagou` | 大狗 | `da / gou / jiao` |
| `hajimi` | 哈基米（猫蝶） | `ha / ji / mi` |
| `dingdong` | 叮咚鸡 | `dingdongji_ding / dingdongji_dong / dingdongji_ji` |

三套音色都共用同一组 `da / gou / jiao` 语义槽，定义在 [main.js#L40](file:///workspace/main.js#L40) 的 `SFX_SAMPLE_SETS`。立绘对应 `CHARACTER_IMAGE_SETS`（[main.js#L49](file:///workspace/main.js#L49)）。

### 3.2 哈基米帝皇形象（精灵图动画）

选中哈基米后可切换两种形象：

- **原皮**：静态 PNG 闭嘴/张嘴切换。
- **帝皇**（东海帝皇）：9 拍循环、每拍 12 帧、共 108 帧的精灵图集（`Image/donghaidihuang_atlas.webp`），按 Web Audio 时钟取帧，确保画面与节拍严格对齐、不会累积漂移。

图集尺寸常量见 [main.js#L66-L76](file:///workspace/main.js#L66)：

```js
HAJIMI_ATLAS_COLUMNS       = 12
HAJIMI_ATLAS_FRAME_WIDTH   = 360
HAJIMI_ATLAS_FRAME_HEIGHT  = 514
HAJIMI_ANIMATION_BEATS     = 9
HAJIMI_FRAMES_PER_BEAT     = 12
HAJIMI_ANIMATION_FRAME_COUNT = 108
```

帝皇形象与叮咚鸡音色都需要解锁（见 §6）。

### 3.3 三项演奏设置

定义在 [main.js#L18](file:///workspace/main.js#L18)，UI 行在 [index.html#L1374](file:///workspace/index.html#L1374)。

| 设置 | 默认 | 行为 |
| --- | --- | --- |
| `pianoMode` | `false` | 开放一个完整八度 C4–C5 白键；网格变成 8×3（横屏）或 3×8（竖屏）。 |
| `rhythmSnap` | `true` | 节奏吸附：每次输入排到最近的八分音符边界，连续输入间隔 ≥ S8；同音节去重只在此模式生效。关闭则按下立即发声。 |
| `showGrid` | `false` | 在屏幕上叠加可见网格，每格标注音色（钢琴模式下还有音名）。纯视觉，不影响输入。 |

三项都会通过 `toy.setCloudStorage` 持久化到 Bilibili 云端；云端不可用时退化为当前会话内本地切换。

### 3.4 全屏几何特效（12 种）

定义在 [main.js#L1314](file:///workspace/main.js#L1314)：

```
rings  poly  spiral  rays  confetti  zigzag
pop    cross orbit   wave  stars     grid
```

按触发分区索引轮换（`EFFECTS[zoneIndex % 12]`），新特效叠在旧特效之上，旧的逐渐淡出。每个特效在出生时随机生成参数（`BUILD[type]`），渲染时只读这些参数（`DRAW[type]`）以保证帧间一致。

- **进出场**：`FX_IN = 0.55s` 淡入，`FX_OUT = 0.4s` 淡出；同屏最多 6 个实例。
- **调色板**：固定米白底 + 主色黄（约 62%）+ 次色灰（约 28%）+ 极少量点缀色（珊瑚 / 青绿 / 蓝，约 10%）。
- **节拍脉动**：所有特效大小随 `beatP`（`pow(1 - phase, 2.4)`）轻微脉动，颜色不变。
- **原点**：所有特效以屏幕正中心为锚。

### 3.5 长按果冻 + 叫弹跳

- 点击或滑动触发声音时，狗的缩放/旋转由欠阻尼弹簧驱动（`BARK_KICK = 5.2`，`BARK_KICK_MAX = 9`），可过冲，跟手果断。
- 长按第三个音节（`jiao` / `mi` / `dingdongji_ji`）会进入延音纹理模式（见 §4.2），同时狗缓慢变大、滤镜向红色偏移、叠加约 19 Hz 的高频抖动；松手快速回落。

### 3.6 顶部控制条

- **音乐 / 音效静音**：独立的 BGM 总线与 SFX 总线，按钮带斜杠与变红态。
- **设置按钮**：未读红点（八边形 + 珊瑚色）跟随云端 `settingsSeen` 标志，首次打开设置后消失。
- **新用户引导气泡**：跟随红点同生共灭，箭头指向设置按钮，2 秒后自动隐藏。
- 控制条在交互时隐藏，闲置 2 秒后淡入；有红点时只固定显示设置入口。

---

## 4. 音频系统

### 4.1 调度器与背景循环

- `BPM = 128`，`SPB = 60 / BPM ≈ 0.469s`，`S16 = SPB / 4`（调度步长），`S8 = SPB / 2`（输入量化最小单位）。
- 用 `setInterval(scheduler, 25)` 做前瞻调度，`INPUT_LOOKAHEAD = 0.12s`。
- 一个 64 步循环 = 4 小节，和弦走向 **C – G – Am – F**（[main.js#L1223](file:///workspace/main.js#L1223)）。
- 每小节：crash 在第 0 拍、kick 每 4 个 16 分、snare 在第 4 与 12 个 16 分（第 4 小节 14 位有 fill）、hat 每步（力度按 `HAT_VEL[pos % 4]`）、stab 在反拍、bass 在偶数 16 分。
- `MASTER_GAIN = 0.85`，全部音轨通过 `DynamicsCompressor` 与 `BiquadFilter` 后输出。

### 4.2 WSOLA 延音纹理

第三音节 `jiao / mi / dingdongji_ji` 启用延音，配置在 `SUSTAIN_REGIONS`（[main.js#L91](file:///workspace/main.js#L91)）。算法：

1. 取原样本稳定区的单声道分析；
2. 用黄金分割序列 `seed + step * 0.618033988749895` 在目标附近挑候选帧；
3. 用归一化互相关（步长 8 候选、步长 4 比较，带反重复与能量平衡惩罚）找到最佳起点；
4. 升余弦重叠相加生成多通道循环 buffer，首尾做交叉淡入淡出；
5. 记录 `releasePoints`（纹理帧 ↔ 源帧），松手时回到原样本匹配位置的尾段。

延音期间只有 **一个** `activeSustainVoice`，新声会释放旧声。`SUSTAIN_CLAIM_LEAD = 0.008s` 提前声明，`RELEASE_SCHEDULE_LEAD = 0.006s` 提前调度尾段，`EMERGENCY_FADE = 0.018s` 紧急淡出。

按住时支持**实时变调**（`retuneSustainVoice`）：调整 `loopSource.playbackRate`，并用 `rateTimeline` 积分得到正确的循环位置。

### 4.3 音高与响度校准

- 每段原音的源 MIDI 由 `tools/analyze_pitch.py` 用 YIN 检测高能量有声帧得到，记录在 `BARK_SOURCE_MIDI`（[main.js#L1233](file:///workspace/main.js#L1233)）。
- 普通模式按 4 档 A 小调五声音阶映射到目标音（`BARK_TARGET_MIDI`，[main.js#L1253](file:///workspace/main.js#L1253)），通过 `playbackRate = 2^((target-source)/12)` 重采样。
- 哈基米第四档最接近原声；大狗叫与叮咚鸡第三档最接近原声。
- 钢琴模式使用 `PIANO_SCALE`（C4–C5 八个白键）覆盖档位表，详见 [docs/audio-pitch-harmony.md](file:///workspace/docs/audio-pitch-harmony.md)。
- 响度以 `da.wav` 的 20 ms 有声帧 RMS 为基准，每段独立增益在 `SFX_SAMPLE_GAIN`（[main.js#L1267](file:///workspace/main.js#L1267)），叮咚鸡三段增益最高（约 2.4–2.6）以匹配其他音色。

### 4.4 音频数据加载

`audio-data.js` 由 `tools/build_audio_data.mjs` 从 `audio/` 自动生成，结构：

```js
const AUDIO_B64 = {
  da: '...', gou: '...', jiao: '...',
  ha: '...', ji: '...', mi: '...',
  dingdongji_ding: '...', dingdongji_dong: '...', dingdongji_ji: '...',
};
```

运行时 `loadSamples()` 对每段做 `atob → ArrayBuffer → ctx.decodeAudioData`，存入 `buffers[name]`；启用延音的样本会立刻 `buildSustainTexture` 生成循环 buffer。**所有 9 段必须在加载时全部就绪**，缺任何一段会抛 `Missing embedded audio sample: <name>`。

加载被首次 `pointerdown` 解锁，期间遮罩显示"狗 叫 加 载 中 …"。

---

## 5. 解锁机制

仅 `dingdong` 音色与哈基米**帝皇形象**被锁，二者由同一个云端标志控制。

| 云端键 | 含义 | 定义 |
| --- | --- | --- |
| `dagou_sfx_unlocked_v1` | 是否已解锁叮咚鸡 + 帝皇 | [main.js#L164](file:///workspace/main.js#L164) |
| `dagou_settings_seen_v1` | 是否已打开过设置（红点用） | [main.js#L165](file:///workspace/main.js#L165) |
| `dagou_dingdong_new_seen_v1` | 叮咚鸡 NEW 是否已点过 | [main.js#L166](file:///workspace/main.js#L166) |
| `dagou_hajimi_new_seen_v1` | 哈基米 NEW 是否已点过 | [main.js#L167](file:///workspace/main.js#L167) |
| `dagou_piano_mode_v1` / `dagou_rhythm_snap_v1` / `dagou_show_grid_v1` | 三项演奏设置 | [main.js#L168-L170](file:///workspace/main.js#L168) |

**解锁流程**（[main.js#L403](file:///workspace/main.js#L403) 的 `navigateWithToy` + `openFeaturedVideo`）：

1. 点击锁定项 → 弹出确认框"观看开发视频即可同时解锁叮咚鸡和哈基米（帝皇）"。
2. 确认后 `openFeaturedVideo({ optimisticUnlock: true, delayAfterCloudWriteMs: 500 })`：
   - 先乐观地 `sfxUnlocked = true` 并刷新 UI；
   - 通过 `toy.setCloudStorage` 写入 `{ dagou_sfx_unlocked_v1: '1' }`；
   - 等 500 ms 让云端写入落盘；
   - 调 `toy.navigate({ type: 'video', id: FEATURED_BVID })` 跳转站内视频。
3. Toy 环境不可用时退化为 `window.location.assign(FEATURED_VIDEO_URL)` 直跳 B 站。
4. 跳转期间 master gain 临时静音（`sessionStorage` 标志），下次点击恢复。

调试开关：`DEBUG_UNLOCK_SFX`（[main.js#L181](file:///workspace/main.js#L181)），发布前必须为 `false`。

---

## 6. Toy SDK 云端同步

`initializeToyCloudState()` 在启动时探测 `window.toy` 是否提供 `getUserProfile / getCloudStorage / setCloudStorage / navigate` 四项能力（`TOY_REQUIRED_ABILITIES`，[main.js#L173](file:///workspace/main.js#L173)）。

- 通过 `toy.getUserProfile()` 校验返回非空 `nickname` 与 `avatar`。
- 一次 `toy.getCloudStorage(TOY_CLOUD_KEY_LIST)` 读取全部 7 个键。
- 任何一步失败 → `markToyCloudUnavailable()`，设置面板提示"正在读取…"并退化为当前会话本地切换。
- `navigateWithToy(type, id, fallbackUrl, label)` 优先调 `toy.navigate`，失败回退到 `window.location.assign`。

**注意**：Toy SDK 由 [index.html#L9](file:///workspace/index.html#L9) 从 `s1.hdslb.com` 加载，是 Bilibili App 内嵌页面专用。在非 Bilibili 域名（例如独立部署）下 `toy.isSupport` 通常全部返回 `false`，云端设置与解锁流程都会退化为本地模式 —— 不影响玩法，但解锁内容只能通过 `DEBUG_UNLOCK_SFX = true` 才能体验。

---

## 7. 工具链

详见 [tools/README.md](file:///workspace/tools/README.md)。简述：

```bash
# 1. 分析音频音高与响度（Python 3 + NumPy）
python tools/analyze_pitch.py --write-wavs

# 2. 从 audio/ 重建 audio-data.js
node tools/build_audio_data.mjs

# 3. 校验运行时映射、输入队列、Toy 流程
node tools/verify_runtime_mapping.mjs
node tools/verify_interaction_queue.mjs
node tools/verify_toy_cloud_flow.mjs

# 4. 从透明 PNG 序列重建帝皇精灵图（Node.js + FFmpeg）
node tools/build_character_animation.mjs --source-directory <png 序列目录>
```

所有报告、调试数据、临时音频必须放在 `tools/tmp/`（已 gitignore），生产页面不依赖这里的任何文件。

---

## 8. 浏览器支持

- 需要支持 Web Audio、Canvas 2D、Pointer Events、`ResizeObserver`、`matchMedia('(prefers-reduced-motion)')`、`sessionStorage` 的现代浏览器。
- 移动端 Safari / Chrome 推荐；桌面端浏览器也支持鼠标拖动。
- 图片解码需要支持 WebP（帝皇图集为无损带 Alpha 的 WebP）。
- 没有任何 polyfill；不支持上述 API 的浏览器会直接失败。

---

## 9. 部署

项目是纯静态站点，部署时只需把以下文件一起放到任意静态托管：

```
index.html
main.js
audio-data.js
Image/
```

`audio/`、`tools/`、`docs/`、`tools/tmp/` 不需要发布。

### Cloudflare Pages 配置

| 字段 | 推荐值 |
| --- | --- |
| Framework preset | **None** |
| Build command | 留空 |
| Build output directory | `/`（或 `.`） |
| Root directory | 留空（指向仓库根） |

或者用 CLI 直接上传：

```bash
npx wrangler pages deploy . --project-name dagou-tap
```

**注意**：[audio-data.js](file:///workspace/audio-data.js) 是自动生成的，每段 base64 都是一整行（单行最长 ~700 KB）。Cloudflare Pages Dashboard 的直接上传器偶尔对超长单行 JS 解析不稳定，优先用 Git 集成或 `wrangler pages deploy`。

---

## 10. 作者

- 哔哩哔哩：[马克杯MarkCup](https://space.bilibili.com/357762853)（`CREATOR_MID = '357762853'`）
- 开发视频：[BV1kNKU6REBg](https://www.bilibili.com/video/BV1kNKU6REBg/)（同时是解锁视频）
