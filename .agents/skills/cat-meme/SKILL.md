---
name: cat-meme
description: 基于用户输入的主题，自主且批量生成 500x500 正方形尺寸的猫猫meme哲学视频。
---

# cat-meme

此 Skill（技能）使 AI Agent（智能体）能够使用 HyperFrames 框架自主规划、协调并批量渲染 500x500 正方形尺寸的猫猫meme哲学视频。它会自动读取本地素材定义、生成剧本、请求用户确认、生成背景图、构建 index.html 网页组合，并在独立的输出文件夹中渲染出最终的 MP4 视频。

## When to use (何时使用)

当用户要求根据一个哲学、社会学或自定义的主题（例如“精致主义”、“利他主义”、“躺平主义”）生成猫猫meme视频时，使用此技能。

## Instructions (执行步骤)

### 阶段 1：规划与剧本生成

1. **读取素材定义**：
   - 读取 `./memes/detail.json` 文件，直接获得可用的猫咪 meme 列表、对应的场景用途描述以及预设的实际时长（包含 `id`、`usage` 和 `duration`）。
   - Agent 应当直接使用该文件中声明的 `duration` 作为各个素材的基准时长，避免再运行额外的命令行工具或读取媒体文件。
2. **获取主题与目标路径**：确认用户输入的主题（如“精致主义”）和输出文件夹路径（如 `output/exquisite`）。
3. **规划剧本**：根据用户输入的主题，结合 `detail.json` 中每个 `id` 对应的 `usage` 用途描述，挑选出 4 个最匹配情节和情绪的猫猫素材，设计一个由 4 个场景组成的连贯故事。总时长控制在 20-30 秒之间。
4. **生成剧本 JSON**：将剧本保存至 `<out_dir>/script.json`，结构如下（字幕仅使用中文）。**特别注意**：`bg_prompt` 必须只描述**纯背景/风景**，并且是**二次元/动漫风格**（无人物、无猫咪、无文字）：
   ```json
   [
     {
       "scene": 1,
       "duration": 6,
       "bg_prompt": "A beautiful anime style illustration of a sunset highway, pure background, scenery only, no characters, no text, no animals",
       "cat_id": "cat_driving_a_car",
       "zh_subtitle": "作为一个精致的现代猫咪，生活必须有仪式感！"
     }
     // ... 恰好 4 个场景
   ]
   ```
5. **请求确认**：以清晰的表格形式打印剧本（场景、猫猫Meme ID及其用途、中文字幕、背景图提示词、时长），**暂停并等待**用户确认。在得到用户明确的批准之前，不要进行任何背景图生成或渲染！

---

### 阶段 2：素材生成与视频渲染

用户批准剧本后，执行以下步骤：

1. **创建目录结构**：确保输出文件夹和 `assets/` 子文件夹存在（例如 `output/exquisite/assets/`）。直接引用根目录素材，**不要拷贝任何猫咪素材文件**到输出目录。
2. **生成背景图**：对于每个场景，使用 `generate_image` 工具生成一张 500x500 的背景图，保存为 `bg_<scene_num>.png` 到 `<out_dir>/` 目录中。
   - **提示词规范**：调用 `generate_image` 时必须添加风格限制关键词（如 `anime style, 2D illustration, scenery only, no characters, no text, no animals`），确保背景图**只有背景风景**，无人物、无动物、无猫咪或文字，且为二次元/动漫风格。
   - _回退方案_：如果图像生成工具不可用或调用失败，在 index.html 中使用美观的高级 CSS 渐变色作为背景。
3. **编译 index.html**：在输出文件夹下只生成 `index.html`。参考下方的 **500x500 正方形参考 HTML**。
   - 特别注意：直接引用项目根目录下的素材，视频路径必须使用相对输出文件夹的路径（如引用根目录的素材：`../../memes/<cat_id>/video.webm`）。
   - 字幕仅使用中文。
   - 视频元素必须设置 `muted playsinline`。为了包含声音，必须增加对应的 `<audio>` 标签，其 `src` 直接指向同一个 `video.webm` 文件，并设置独立的 `data-track-index`（如 Track 3，且不能与其它轨道的 index 冲突）。
   - 引入 Google Fonts 避免系统字体缺失导致的排版异常警示。
4. **渲染视频**：在输出文件夹内直接运行 `npx hyperframes render` 进行渲染。
5. **整理输出**：将 `renders/` 目录中生成的 MP4 复制到输出文件夹根目录，重命名为 `video.mp4`。
6. **检查校验**：在输出文件夹内运行 `npx hyperframes lint && npx hyperframes validate` 确保无报错。
7. **交付结果**：告知用户最终视频和剧本的路径。

---

## 500x500 正方形参考 HTML

此模板采用 500x500 正方形分辨率，直接引用根目录下的 WebM 视频及其音频轨进行渲染，支持中文单语字幕和动态自动 GSAP 编译器。

```html
<!doctype html>
<html lang="zh" data-resolution="square">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=500, height=500" />
    <title>猫猫哲学</title>
    <!-- Google Fonts for typography -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;700;900&display=swap" rel="stylesheet">
    <!-- GSAP for timeline and animation -->
    <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>

    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }
      html,
      body {
        margin: 0;
        width: 500px;
        height: 500px;
        overflow: hidden;
        background: #000;
        user-select: none;
        font-family: 'Noto Sans SC', sans-serif;
      }

      #root {
        position: relative;
        width: 500px;
        height: 500px;
        overflow: hidden;
        background: #050508;
      }

      /* Background Slides */
      .bg-slide {
        position: absolute;
        top: 0;
        left: 0;
        width: 500px;
        height: 500px;
        background-size: cover;
        background-position: center;
        filter: brightness(0.75) contrast(1.1);
        z-index: 1;
      }

      /* Vignette & Glowing Borders for Premium Aesthetic */
      .overlay-vignette {
        position: absolute;
        top: 0;
        left: 0;
        width: 500px;
        height: 500px;
        background: radial-gradient(
          circle,
          transparent 40%,
          rgba(0, 0, 0, 0.6) 100%
        );
        pointer-events: none;
        z-index: 5;
      }

      .overlay-glow {
        position: absolute;
        top: 0;
        left: 0;
        width: 500px;
        height: 500px;
        border: 8px solid rgba(255, 255, 255, 0.03);
        box-shadow: inset 0 0 50px rgba(0, 0, 0, 0.8);
        pointer-events: none;
        z-index: 6;
      }

      /* Subtitle Boxes */
      .subtitle-box {
        position: absolute;
        bottom: 35px;
        left: 35px;
        width: 430px;
        padding: 18px 24px;
        background: rgba(10, 10, 15, 0.8);
        backdrop-filter: blur(12px);
        -webkit-backdrop-filter: blur(12px);
        border: 1px solid rgba(255, 255, 255, 0.12);
        border-radius: 16px;
        text-align: center;
        box-shadow: 0 15px 30px rgba(0, 0, 0, 0.5);
        z-index: 10;
        opacity: 0;
      }
      .subtitle-box .zh {
        font-size: 22px;
        font-weight: 700;
        color: #ffffff;
        line-height: 1.4;
        text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
      }

      /* Cat Meme Canvases - centered at 500x500 scale */
      .cat-meme-canvas {
        position: absolute;
        width: 500px;
        height: 500px;
        left: 0;
        top: 0;
        z-index: 3;
        pointer-events: none;
      }

      /* Preloader Overlay */
      #loader {
        position: absolute;
        top: 0;
        left: 0;
        width: 500px;
        height: 500px;
        background: #030305;
        z-index: 9999;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
      }
      #loader .title {
        font-size: 24px;
        color: #ffffff;
        font-weight: 700;
        margin-bottom: 10px;
        letter-spacing: 1px;
      }
      #loader .progress {
        font-size: 20px;
        color: #ff69b4;
        font-weight: 600;
      }
    </style>
  </head>
  <body>
    <!-- Main stage -->
    <div
      id="root"
      data-composition-id="main"
      data-start="0"
      data-duration="24"
      data-width="500"
      data-height="500"
    >
      <!-- Preloader -->
      <div id="loader">
        <div class="title">正在为您加载精致猫咪素材...</div>
        <div class="progress" id="load-progress">0%</div>
      </div>

      <!-- Visual Layers: Vignette & Border Overlay -->
      <div class="overlay-vignette"></div>
      <div class="overlay-glow"></div>

      <!-- Track 0: Background Slides (Cross-fading) -->
      <div
        id="bg-1"
        class="clip bg-slide"
        data-start="0"
        data-duration="6"
        data-track-index="0"
        style="background-image: url('assets/bg_1.png');"
      ></div>
      <div
        id="bg-2"
        class="clip bg-slide"
        data-start="6"
        data-duration="6"
        data-track-index="0"
        style="background-image: url('assets/bg_2.png');"
      ></div>
      <div
        id="bg-3"
        class="clip bg-slide"
        data-start="12"
        data-duration="4"
        data-track-index="0"
        style="background-image: url('assets/bg_3.png');"
      ></div>
      <div
        id="bg-4"
        class="clip bg-slide"
        data-start="16"
        data-duration="8"
        data-track-index="0"
        style="background-image: url('assets/bg_4.png');"
      ></div>

      <!-- Track 1: Cat Meme Overlay Videos (Muted, referencing root directory memes) -->
      <video
        id="video-1"
        class="clip cat-meme-canvas"
        data-start="0"
        data-duration="6"
        data-track-index="1"
        src="../../memes/cat_driving_a_car/video.webm"
        muted
        playsinline
        width="500"
        height="500"
      ></video>
      <video
        id="video-2"
        class="clip cat-meme-canvas"
        data-start="6"
        data-duration="6"
        data-track-index="1"
        src="../../memes/cat_eating_snacks/video.webm"
        muted
        playsinline
        width="500"
        height="500"
      ></video>
      <video
        id="video-3"
        class="clip cat-meme-canvas"
        data-start="12"
        data-duration="4"
        data-track-index="1"
        src="../../memes/crying_banana-like-cat/video.webm"
        muted
        playsinline
        width="500"
        height="500"
      ></video>
      <video
        id="video-4"
        class="clip cat-meme-canvas"
        data-start="16"
        data-duration="8"
        data-track-index="1"
        src="../../memes/cat_shaking_head_with_music/video.webm"
        muted
        playsinline
        width="500"
        height="500"
      ></video>

      <!-- Track 3: Meme Audio Tracks (No class="clip", with unique IDs and data-track-index) -->
      <audio
        id="audio-scene-1"
        src="../../memes/cat_driving_a_car/video.webm"
        data-start="0"
        data-duration="6"
        data-track-index="3"
      ></audio>
      <audio
        id="audio-scene-2"
        src="../../memes/cat_eating_snacks/video.webm"
        data-start="6"
        data-duration="6"
        data-track-index="3"
      ></audio>
      <audio
        id="audio-scene-3"
        src="../../memes/crying_banana-like-cat/video.webm"
        data-start="12"
        data-duration="4"
        data-track-index="3"
      ></audio>
      <audio
        id="audio-scene-4"
        src="../../memes/cat_shaking_head_with_music/video.webm"
        data-start="16"
        data-duration="8"
        data-track-index="3"
      ></audio>

      <!-- Track 2: Subtitles (Chinese only) -->
      <div
        id="sub-1"
        class="clip subtitle-box"
        data-start="0"
        data-duration="6"
        data-track-index="2"
      >
        <div class="zh">作为一个精致的现代猫咪，生活必须有仪式感！</div>
      </div>
      <div
        id="sub-2"
        class="clip subtitle-box"
        data-start="6"
        data-duration="6"
        data-track-index="2"
      >
        <div class="zh">早上必须喝手冲，猫粮只吃进口深海野生吞拿鱼！</div>
      </div>
      <div
        id="sub-3"
        class="clip subtitle-box"
        data-start="12"
        data-duration="4"
        data-track-index="2"
      >
        <div class="zh">直到下个月账单出来……天呐，我直接原地破产！</div>
      </div>
      <div
        id="sub-4"
        class="clip subtitle-box"
        data-start="16"
        data-duration="8"
        data-track-index="2"
      >
        <div class="zh">其实真正的精致，是对生活的热爱，而不是沦为消费主义的奴隶！</div>
      </div>
    </div>

    <script>
      // 1. Preload setup
      const root = document.getElementById("root");
      const bgElements = Array.from(document.querySelectorAll(".bg-slide"));
      const videoElements = Array.from(document.querySelectorAll("video.cat-meme-canvas"));
      
      const totalAssets = bgElements.length + videoElements.length;
      let loadedCount = 0;

      function updateLoadProgress() {
        loadedCount++;
        const percent = Math.floor((loadedCount / totalAssets) * 100);
        const progressEl = document.getElementById("load-progress");
        if (progressEl) {
          progressEl.textContent = `${percent}%`;
        }
        if (loadedCount >= totalAssets) {
          const loader = document.getElementById("loader");
          if (loader) {
            loader.style.display = "none";
          }
        }
      }

      // Preload background images
      bgElements.forEach((bg) => {
        const style = bg.getAttribute("style") || "";
        const match = style.match(/url\(['"]?([^'"]+)['"]?\)/);
        if (match && match[1]) {
          const img = new Image();
          img.src = match[1];
          img.onload = updateLoadProgress;
          img.onerror = updateLoadProgress;
        } else {
          updateLoadProgress();
        }
      });

      // Preload videos
      videoElements.forEach((video) => {
        video.preload = "auto";
        video.oncanplaythrough = updateLoadProgress;
        video.onerror = updateLoadProgress;
        video.load();
      });

      // 2. Dynamic GSAP compiler
      window.__timelines = window.__timelines || {};
      const tl = gsap.timeline({ paused: true });
      window.__timelines["main"] = tl;

      // Helper to calculate finite repeats for yoyo loop animations (to avoid infinite repeat bugs)
      function getRepeatCount(duration, cycleDuration, delay = 0.6) {
        const activeTime = duration - delay;
        return activeTime > 0 ? Math.floor(activeTime / (cycleDuration * 2)) : 0;
      }

      // Animate backgrounds (Ken Burns pan/zoom)
      bgElements.forEach((bg, idx) => {
        const start = parseFloat(bg.getAttribute("data-start")) || 0;
        const duration = parseFloat(bg.getAttribute("data-duration")) || 0;
        if (idx % 2 === 0) {
          tl.fromTo(bg, { scale: 1 }, { scale: 1.15, duration: duration, ease: "none" }, start);
        } else {
          tl.fromTo(bg, { scale: 1.18, x: -30 }, { scale: 1.0, x: 0, duration: duration, ease: "power1.out" }, start);
        }
      });

      // Animate videos (Entrance bounce + loop bob/shake)
      videoElements.forEach((video, idx) => {
        const start = parseFloat(video.getAttribute("data-start")) || 0;
        const duration = parseFloat(video.getAttribute("data-duration")) || 0;
        const catId = video.getAttribute("src") || "";

        // Entrance animation
        const rotationStart = idx % 2 === 0 ? -12 : 12;
        tl.fromTo(video,
          { scale: 0, rotation: rotationStart },
          { scale: 1, rotation: 0, ease: "elastic.out(1, 0.75)", duration: 1.2 },
          start
        );

        // Loop animation (bobbing / distress shake)
        const isDistress = catId.includes("crying") || catId.includes("banana") || catId.includes("angry") || idx === 2;
        if (isDistress) {
          const shakeDuration = 0.04;
          const repeats = getRepeatCount(duration, shakeDuration);
          if (repeats > 0) {
            tl.to(video, {
              x: "+=12",
              yoyo: true,
              repeat: repeats,
              duration: shakeDuration,
              ease: "sine.inOut"
            }, start + 0.6);
          }
        } else {
          const bobDuration = 0.75;
          const repeats = getRepeatCount(duration, bobDuration);
          if (repeats > 0) {
            tl.to(video, {
              y: -22,
              yoyo: true,
              repeat: repeats,
              duration: bobDuration,
              ease: "sine.inOut"
            }, start + 0.6);
          }
        }
      });

      // Animate subtitles
      const subContainers = document.querySelectorAll(".subtitle-box");
      subContainers.forEach((sub) => {
        const start = parseFloat(sub.getAttribute("data-start")) || 0;
        tl.fromTo(sub,
          { opacity: 0, y: 45 },
          { opacity: 1, y: 0, duration: 0.8, ease: "back.out(1.4)" },
          start + 0.3
        );
      });
    </script>
  </body>
</html>
```
