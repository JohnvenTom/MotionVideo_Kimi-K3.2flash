# MAKE IT MOVE. — 15s Motion Design Showreel

> 一部 15 秒的高密度动态设计作品集短片：用一颗贯穿全片的朱红圆点，把动力学字体、3D 液态铬、真实流体模拟、粒子形态变换、包豪斯几何、光学扭曲与三维文字走廊串成一条连续的视觉因果链。

### English Summary

**MAKE IT MOVE.** is a 15-second motion design showreel built with HyperFrames, Three.js and custom WebGL shaders. One vermilion circle (`#FF3B00`) travels through six two-second bars locked to a 120 BPM grid and returns as the typographic period in the closing lockup `MAKE IT MOVE.`, followed by a dead-still two-second poster hold.

The piece combines kinetic typography, motivated bridge-frame transitions, PBR chrome and clearcoat lacquer with a custom PMREM softbox studio, a precomputed 2D Navier–Stokes fluid solver rendered inside a letter stencil, 24,000 GPU particles advected by a divergence-free ABC flow field, Bauhaus geometric choreography with RGB split and binary difference compositing, and a continuous 3D camera flight through extruded `MOTION` letterforms — finished with ray-traced chrome on the final period.

- Format: 1920×1080, 30 fps, exactly 15.000 s (450 frames)
- Stack: HyperFrames `0.10.70`, Three.js `r160` (vendored), GSAP `3.14.2` (vendored), raw WebGL1 shaders
- Sound: 24 placed foley sound-effect clips from HyperFrames' bundled library, transient-aligned to on-screen hits (−14.0 LUFS integrated, −1.0 dBTP true peak)
- Creative docs: [BRIEF.md](./BRIEF.md) · [SPEC.md](./SPEC.md) (numeric shot spec) · [REVIEW.md](./REVIEW.md) (review log & measured MP4 metrics)

---

## 成片观看

<!-- 把下面链接中的 VIDEO_URL_HERE 替换为你的 GitHub Release 附件链接或 GitHub user-attachments 链接 -->
**[点击观看完整成片 MAKE IT MOVE.](VIDEO_URL_HERE)**

- 本地成片路径：`renders/MAKE_IT_MOVE_showreel.mp4`（约 27 MB，已加入 `.gitignore`，不随源码仓库上传）。
- 把成片传上 GitHub 的两种快捷方式：
  - **GitHub Release（推荐，稳定且文件列表干净）**：在本仓库创建 Release 并上传 MP4，然后把附件链接粘贴到上方。若本机装有 `gh` CLI，可直接运行：
    ```bash
    git push -u origin main
    gh release create v1.0.0 renders/MAKE_IT_MOVE_showreel.mp4 --title "MAKE IT MOVE. — Showreel 2026" --notes "15s motion design showreel (1920x1080, 30fps)"
    ```
    创建后把该 Release 页面或 MP4 附件地址替换到 `VIDEO_URL_HERE`。
  - **GitHub 网页内嵌播放器链接**：在本仓库的 README 网页编辑框或任意 Issue 里直接拖入 MP4，GitHub 会生成 `https://github.com/user-attachments/assets/...` 链接，把它替换到 `VIDEO_URL_HERE` 后，访客在 README 首页就能直接在线播放。

## 作品规格

| 项目 | 数值 |
| --- | --- |
| 时长 / 帧数 | 15.000 s / 450 帧 |
| 分辨率 / 帧率 | 1920 × 1080（16:9）/ 30 fps |
| 节奏网格 | 120 BPM（1 拍 = 0.5 s = 15 帧；1 小节 = 2.0 s = 60 帧） |
| 视频编码 | H.264 `yuv420p`（`--quality delivery`） |
| 音频编码 / 响度 | AAC 48 kHz 立体声；实测 −14.0 LUFS 集成响度，−1.0 dBTP 真峰值，0 削波 |
| 主色板 | 骨白 `#F2EFE8`、墨黑 `#111113`、朱红 `#FF3B00`、钴蓝 `#1F48FF` |
| 字体 | Archivo Black 400（`ReelDisplay`）、Inter 400/700/900（`ReelSans`），静态 `.woff2` 随仓库本地打包 |

## 七场镜头与转场链

每一场占一个小节（最后一场 3 秒），全部场景在 `index.html` 中首尾相接挂在同一条时间线轨道（`data-track-index="1"`），不用交叉叠化，而是靠**共享桥接帧（Bridge Frame）+ 几何虹膜遮罩**实现无缝过渡：

| 时间 | 场景文件 | 核心画面与技术 | 交给下一场的方式 |
| --- | --- | --- | --- |
| 0.00–2.00s | `compositions/s1-type.html` | `MAKE` 横向三切片错位/剪切 → 朱红圆膨胀色泛成 `IT` → 斜切墨黑版上的 `MOVE.` 与朱红句号 | 镜头推入句号内部，圆点放大填满全屏纯朱红 |
| 2.00–4.00s | `compositions/s2-chrome.html` | Three.js 液态铬三叶结 + 朱红清漆球 + 自制 HDR 柔光箱 PMREM 反射 + 顶点法向波动；环形文字与 `MATTER` | 雕塑冲向镜头并放大掠过画框，钴蓝圆盘从中心扩满画面 |
| 4.00–6.00s | `compositions/s3-fluid.html` | 预计算 128×72 Navier–Stokes 稳定流体（半拉格朗日平流 + 18 次 Jacobi 压力迭代 + 涡量约束），在 `FLOW` 字母遮罩内做水墨大理石纹与表面高光 | 螺旋 UV 扭曲加钴蓝虹膜内收，把流体与字拧成 `(960,540)` 处半径 12px 的骨白圆核 |
| 6.00–8.00s | `compositions/s4-particles.html` | 24,000 颗 WebGL 颜料粒子在解析无散度 ABC 流场中翻涌，收敛成像素采样的 `ENERGY` 字云（含景深散焦）后坍缩 | 粒子打包成半径 270px 纯朱红实心圆盘（与下一场起始圆盘像素重合） |
| 8.00–10.00s | `compositions/s5-geometry.html` | 起始圆盘裂成四个四分之一圆；`RHYTHM` 条纹遮罩揭示、快门反转到墨黑底、RGB 分色扫描带、`difference` 反色方块、CSS 3D 嵌套方框隧道 | 方框隧道飞出镜头，朱红底铺满全屏纯 `#FF3B00` |
| 10.00–12.00s | `compositions/s6-corridor.html` | 自定义多边形 `M O T I O N` 挤压倒角字母纪念碑，连续 S 形镜头穿越两个 `O` 字内孔；HalfFloat 离屏目标 + 径向动态模糊/色散后处理 | 镜头冲入走廊尽头铬环朱红圆盘，叠加纯 CSS 朱红虹膜桥接 |
| 12.00–15.00s | `compositions/s7-finale.html` | 朱红虹膜开启海报；解析光线追踪铬球沿抛物线落下并在 12.50s 压扁成 `MOVE` 的平面句号，三环冲击波扩散 | 13.00–15.00s 全版海报 100% 静止停留整整 2 秒 |

## 核心实现要点

- **确定性与可寻址时间轴**：每个子场景只注册一条 `paused` GSAP 时间轴驱动一个 `{ t }` 时钟对象，所有 DOM/SVG/WebGL 画面都由纯函数 `renderAt(t)` 计算得出。不使用 `Date.now()`、`Math.random()`、`requestAnimationFrame` 循环或状态累积，支持 HyperFrames 任意顺序逐帧 seek。
- **真实流体模拟而非噪声贴图**：流体在加载时一次性用 CPU 预求解（先预跑 60 步建立湍流，再记录 122 帧 RGBA 状态纹理，打包染料与速度分量，约 4.4 MB 内存），渲染时按时间上传相邻两帧在 GPU 中插值，配合 `FLOW` 字形的 1920×1080 遮罩纹理与四邻域描边。
- **3D 影棚材质与相机避障**：自定义 PMREM 环境由多块 HDR 自发光柔光板组成；S6 镜头路径点放在普通字母异侧、`O` 字孔正中心，用分段 `smoothstep` 插值出既不穿模又能穿洞的 S 形穿梭轨迹。
- **精确的转场像素衔接**：转场首尾使用 CSS/SVG 纯色桥接层（不经过 WebGL 色调映射偏移），配合静态噪点颗粒层。实测成片六个切点中有四个首尾相邻帧像素平均差为 `0.00/255`（详见 `REVIEW.md`）。
- **音效瞬态测量对齐**：音效全部来自 HyperFrames 本地自带真实音效库，先测量源文件的瞬态起点、峰值时刻与静音段，再用 `data-media-start` 把主瞬态放在画面命中点后一帧（`+33 ms`）；`riser` 只截取其有效发声段使峰值落在 `12.50s`。

## 本地运行、预览与渲染

### 环境要求

- **Node.js 22.19+**
- **FFmpeg 与 FFprobe**（用于编码与媒体探测）：本仓库不包含这两个二进制文件。macOS 用 `brew install ffmpeg`，Windows 可用 `winget install --id Gyan.FFmpeg -e` 或下载便携版加入 `PATH`，也可设置环境变量 `HYPERFRAMES_FFMPEG_PATH` 与 `HYPERFRAMES_FFPROBE_PATH` 指向可执行文件。
- **Chrome**：渲染器优先使用 HyperFrames 固定的 `chrome-headless-shell`，首次运行可执行 `npx hyperframes@0.10.70 browser ensure` 自动下载（也可直接用本机 Chrome）。
- Three.js、GSAP、字体和音效均已放在 `assets/` 下随仓库分发，**画面和字体渲染本身不依赖外网 CDN**。

### 常用命令

`package.json` 中的脚本固定使用 `hyperframes@0.10.70`：

```bash
# 1. 安装渲染所需的固定 Chrome headless shell（首次建议执行）
npx hyperframes@0.10.70 browser ensure

# 2. 启动 Studio 交互预览（带可编辑时间线与属性面板）
npm run dev

# 3. 运行完整检查（lint、运行时、布局、动效、对比度、声音审计）
npm run check

# 4. 渲染交付质量 MP4（输出到已被 gitignore 的 renders/）
npx hyperframes@0.10.70 render --quality delivery --workers 1 --fps 30 -o renders/MAKE_IT_MOVE_showreel.mp4
```

内存较紧张或笔记本上渲染时建议保留 `--workers 1`（每个 worker 会启动一个独立 Chrome 页面）。

### 自定义文案与颜色

- **改文案**：文案通过变量绑定在各场景里。修改对应 `compositions/*.html` 顶部 `<html data-composition-variables='...'>` 中的 `"default"` 值，或在 Studio 的 Variables 面板中改当前场景变量：
  - S1：`word1`（`MAKE`）、`word2`（`IT`）、`word3`（`MOVE`）
  - S2：`matter`（`MATTER`）、`orbit-copy`（环形文字）
  - S3：`fluid-word`（`FLOW`，遮罩宽度会按字形自动适配）、`fluid-sub`（副标题）
  - S4：`particle-word`（`ENERGY`，粒子目标点会重新按新词像素采样）
  - S5：`rhythm-word`（`RHYTHM`）
  - S7：`line1`（`MAKE IT`）、`line2`（`MOVE`）、`subline`（`MOTION DESIGN · SHOWREEL 2026`；句号始终排在 `line2` 末尾）
- **改颜色**：为了保证桥接帧与着色器输出精确一致，颜色写在各场景 CSS 与 GLSL 常数里（`#F2EFE8`、`#111113`、`#FF3B00`、`#1F48FF`）。换主题色时在这些文件里全局替换对应 hex 即可，完整色板角色说明见 `SPEC.md`。

## 目录结构

```text
.
├── index.html                  # 主合成：声明根变量、挂载 7 个场景、24 条音效与全局颗粒层
├── compositions/               # 7 个独立场景子合成（HTML + CSS + 脚本自包含）
│   ├── s1-type.html            # 动力学字体开场
│   ├── s2-chrome.html          # 3D 液态铬雕塑
│   ├── s3-fluid.html           # Navier–Stokes 流体与字母镂空
│   ├── s4-particles.html       # 24k 粒子流场与字形聚合
│   ├── s5-geometry.html        # 包豪斯几何、RGB 扫描与方框隧道
│   ├── s6-corridor.html        # 3D 挤压字母走廊与相机穿越
│   └── s7-finale.html          # 铬球落地成句号与片尾海报定格
├── assets/
│   ├── vendor/                 # 本地 three.min.js (r160) 与 gsap.min.js (3.14.2)
│   ├── fonts/                  # Archivo Black 与 Inter 静态 woff2
│   └── sfx/                    # 随项目使用的 7 个音效文件及 manifest.json
├── hyperframes.json            # HyperFrames 项目配置
├── hyperframes.lock.json       # 注册表组件安装锁文件
├── package.json                # 固定 hyperframes@0.10.70 的运行脚本
├── BRIEF.md                    # 创意需求与自主决策记录
├── SPEC.md                     # 数值化导演分镜规范与 BANNED 清单
├── REVIEW.md                   # 视觉审查记录、修复项与 MP4 实测报告
└── .gitignore                  # 忽略本地缓存、渲染产物、依赖与环境文件
```

## 哪些文件不会上传（`.gitignore` 说明）

为了让仓库保持轻量、干净，以下内容只保留在本地，不会进入 Git 暂存与远端仓库：

- `.hyperframes/`、`.thumbnails/`、`.waveform-cache/`：HyperFrames 生成的快照、检查报告、缩略图与音频波形缓存（本地约 170 MB），删除后软件会按需重新生成。
- `renders/`：本地渲染出的 MP4 等产物。请通过 GitHub Release 或外链分发。
- `node_modules/`、`*.log`、`.env` / `.env.*`（保留 `.env.example`）、系统与编辑器临时文件（`.DS_Store`、`Thumbs.db`、`.idea/`、`.vscode/`）。

> 注意：以上忽略规则只影响**未被 Git 跟踪**的新文件。如果你之前已经把 `renders/` 或缓存文件 `git add` 或提交过，需要先用 `git rm --cached -r <路径>` 把它们从索引中移除。
