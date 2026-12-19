<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>my2026 - あなたの1年を構成する365コマ</title>
  <style>
    :root {
      --bg: #0d0e12;
      --card: #161821;
      --border: #2a2e3d;
      --accent: #ff2e63;
      --accent-hover: #ff4777;
      --cyan: #08d9d6;
      --text: #f1f3f5;
      --muted: #8b92a5;
    }
    * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body {
      margin: 0; padding: 14px; background: var(--bg); color: var(--text);
      display: flex; flex-direction: column; align-items: center; min-height: 100vh;
    }
    .container { width: 100%; max-width: 720px; }
    header { text-align: center; margin-bottom: 18px; }
    header h1 { margin: 0; font-size: 32px; letter-spacing: 3px; font-weight: 800; }
    header h1 span { color: var(--accent); }
    header p { margin: 6px 0 0; color: var(--muted); font-size: 13px; }

    .card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 14px; padding: 16px; margin-bottom: 14px;
    }
    .card-title { font-size: 13px; font-weight: 700; color: var(--cyan); margin-bottom: 12px; text-transform: uppercase; letter-spacing: 0.5px; display: flex; justify-content: space-between; align-items: center; }

    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    @media (max-width: 600px) { .grid-2 { grid-template-columns: 1fr; } }

    .upload-box {
      border: 2px dashed var(--border); border-radius: 12px; padding: 24px 14px;
      text-align: center; transition: 0.2s; background: #11131a; cursor: pointer;
    }
    .upload-box:hover, .upload-box.dragover { border-color: var(--accent); background: #181a24; }
    .upload-box label { display: block; font-weight: 700; margin-bottom: 8px; cursor: pointer; font-size: 15px; }
    .upload-box input[type="file"] { display: none; }
    .upload-sub { font-size: 12px; color: var(--muted); }

    .meta-bar {
      display: flex; justify-content: space-between; align-items: center;
      margin-top: 12px; font-size: 12px; color: var(--muted);
    }
    .btn-ghost {
      background: transparent; border: 1px solid var(--border); color: var(--muted);
      padding: 5px 10px; border-radius: 6px; font-size: 11px; cursor: pointer;
    }
    .btn-ghost:hover { border-color: var(--accent); color: var(--text); }

    .thumb-grid {
      display: grid; grid-template-columns: repeat(auto-fill, minmax(46px, 1fr));
      gap: 4px; margin-top: 12px; max-height: 160px; overflow-y: auto;
      padding: 4px; background: #0d0e12; border-radius: 8px; border: 1px solid var(--border);
    }
    .thumb-item {
      aspect-ratio: 1; border-radius: 4px; overflow: hidden; background: #1c1f2b;
    }
    .thumb-item img { width: 100%; height: 100%; object-fit: cover; display: block; }

    .control-row { margin-bottom: 12px; }
    .control-row label { display: flex; justify-content: space-between; font-size: 12px; margin-bottom: 6px; color: #d0d5e2; }
    select, input[type="file"].audio-input {
      width: 100%; padding: 10px; border-radius: 8px; background: #11131a;
      color: var(--text); border: 1px solid var(--border); font-size: 13px;
    }

    .btn-primary {
      width: 100%; padding: 15px; border: none; border-radius: 12px;
      background: var(--accent); color: white; font-size: 15px; font-weight: 700;
      cursor: pointer; transition: 0.2s; letter-spacing: 0.5px;
    }
    .btn-primary:hover:not(:disabled) { background: var(--accent-hover); }
    .btn-primary:disabled { opacity: 0.45; cursor: not-allowed; }

    .preview-area {
      display: flex; flex-direction: column; align-items: center; gap: 12px;
    }
    canvas {
      max-width: 100%; max-height: 360px; background: #000;
      border-radius: 10px; border: 1px solid var(--border);
    }
    video#resultVideo {
      width: 100%; max-height: 400px; border-radius: 10px; background: #000; display: none;
    }
    .download-btn {
      display: none; width: 100%; padding: 14px; text-align: center;
      background: var(--cyan); color: #000; font-weight: 700; border-radius: 10px;
      text-decoration: none; font-size: 14px;
    }
    .status { font-size: 12px; color: var(--cyan); text-align: center; min-height: 18px; }
    .warn { font-size: 11px; color: #ffb86c; margin-top: 8px; text-align: center; }
    .progress-wrap {
      width: 100%; height: 6px; background: #11131a; border-radius: 99px; overflow: hidden;
      margin-top: 8px; display: none;
    }
    .progress-bar { height: 100%; width: 0%; background: var(--cyan); transition: width 0.1s linear; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>my<span>2026</span></h1>
      <p>あなたの1年を構成する365コマ — 24fps Frame Reel Generator</p>
    </header>

    <!-- Step 1: 365 Images -->
    <div class="card">
      <div class="card-title">
        <span>1. 写真を選ぶ（最大365枚）</span>
        <span id="countBadge">0 / 365 枚</span>
      </div>

      <div class="upload-box" id="dropZone">
        <label for="imageFiles">タップまたはドラッグ＆ドロップで写真を追加</label>
        <div class="upload-sub">複数選択OK・追加アップロードで365枚まで補充可能（超過分は自動でカット）</div>
        <input type="file" id="imageFiles" accept="image/*" multiple />
      </div>

      <div class="meta-bar">
        <span id="durationEstimate">予定尺: 0.00秒 (24fps)</span>
        <button class="btn-ghost" id="clearBtn" type="button">すべてクリア</button>
      </div>

      <div class="thumb-grid" id="thumbGrid" style="display:none;"></div>
      <div class="warn">※365枚すべて選ぶと 24fps で約15.2秒（1コマ = 1/24秒）の映像になります。撮影日時やファイル名順で並べ替え可能です。</div>
    </div>

    <!-- Step 2: Settings -->
    <div class="card">
      <div class="card-title">2. 出力・シーケンス設定</div>

      <div class="grid-2">
        <div class="control-row">
          <label><span>アスペクト比 / 解像度</span></label>
          <select id="aspectMode">
            <option value="9:16-720" selected>縦 9:16 (720×1280) - リール/TikTok</option>
            <option value="1:1-720">正方形 1:1 (720×720) - SNS</option>
            <option value="16:9-720">横 16:9 (1280×720) - YouTube</option>
            <option value="9:16-1080">縦 9:16 (1080×1920) - 高画質/PC向け</option>
            <option value="16:9-1080">横 16:9 (1920×1080) - フルHD/PC向け</option>
          </select>
        </div>
        <div class="control-row">
          <label><span>並び順</span></label>
          <select id="sortMode">
            <option value="filename" selected>ファイル名順（撮影順）</option>
            <option value="added">追加した順</option>
            <option value="random">ランダムシャッフル</option>
          </select>
        </div>
      </div>

      <div class="grid-2">
        <div class="control-row">
          <label><span>フレームレート</span></label>
          <select id="fpsMode">
            <option value="24" selected>24 fps (固定・365コマ = 15.2秒)</option>
          </select>
        </div>
        <div class="control-row">
          <label><span>フィット方式</span></label>
          <select id="fitMode">
            <option value="cover" selected>画面いっぱい（中央トリミング）</option>
            <option value="contain">全体を表示（黒余白あり）</option>
          </select>
        </div>
      </div>

      <div class="control-row" style="margin-bottom:0;">
        <label>
          <span>BGM音声（任意・MP3 / M4A / WAV）</span>
          <span id="audioInfo" style="color:var(--muted);">なし（無音）</span>
        </label>
        <input type="file" id="bgmFile" class="audio-input" accept="audio/*" />
      </div>
    </div>

    <!-- Step 3: Render -->
    <div class="card">
      <div class="card-title">3. 生成 &amp; ダウンロード</div>
      <button class="btn-primary" id="renderBtn" disabled>写真を追加してください</button>
      <div class="progress-wrap" id="progressWrap"><div class="progress-bar" id="progressBar"></div></div>
      <div class="status" id="statusText" style="margin-top:10px;"></div>

      <div class="preview-area" style="margin-top:12px;">
        <canvas id="workCanvas" width="720" height="1280"></canvas>
        <video id="resultVideo" controls playsinline></video>
        <a id="downloadLink" class="download-btn" download="my2026_365frames.mp4">Download Video</a>
      </div>
    </div>
  </div>

  <script>
    const MAX_IMAGES = 365;
    const FPS = 24;

    // 各要素: { file: File, url: string, name: string }
    let imageItems = [];
    let bgmBuffer = null;
    let audioCtx = null;

    const dropZone = document.getElementById('dropZone');
    const imageFilesInput = document.getElementById('imageFiles');
    const clearBtn = document.getElementById('clearBtn');
    const countBadge = document.getElementById('countBadge');
    const durationEstimate = document.getElementById('durationEstimate');
    const thumbGrid = document.getElementById('thumbGrid');
    const bgmFileInput = document.getElementById('bgmFile');
    const audioInfo = document.getElementById('audioInfo');

    const aspectMode = document.getElementById('aspectMode');
    const sortMode = document.getElementById('sortMode');
    const fitMode = document.getElementById('fitMode');

    const renderBtn = document.getElementById('renderBtn');
    const progressWrap = document.getElementById('progressWrap');
    const progressBar = document.getElementById('progressBar');
    const statusText = document.getElementById('statusText');
    const canvas = document.getElementById('workCanvas');
    const ctx = canvas.getContext('2d', { alpha: false });
    const resultVideo = document.getElementById('resultVideo');
    const downloadLink = document.getElementById('downloadLink');

    function getCanvasSize() {
      const val = aspectMode.value;
      if (val === '9:16-720') return { w: 720, h: 1280 };
      if (val === '1:1-720') return { w: 720, h: 720 };
      if (val === '16:9-720') return { w: 1280, h: 720 };
      if (val === '9:16-1080') return { w: 1080, h: 1920 };
      if (val === '16:9-1080') return { w: 1920, h: 1080 };
      return { w: 720, h: 1280 };
    }

    function updateCanvasDimensions() {
      const { w, h } = getCanvasSize();
      canvas.width = w;
      canvas.height = h;
    }

    aspectMode.addEventListener('change', updateCanvasDimensions);
    updateCanvasDimensions();

    function updateUI() {
      const count = imageItems.length;
      countBadge.textContent = `${count} / ${MAX_IMAGES} 枚`;
      const sec = count / FPS;
      durationEstimate.textContent = `予定尺: ${sec.toFixed(2)}秒 (${count} frames @ ${FPS}fps)`;

      if (count > 0) {
        renderBtn.disabled = false;
        renderBtn.textContent = `my2026 を生成する (${count}コマ / ${sec.toFixed(1)}秒)`;
        thumbGrid.style.display = 'grid';
      } else {
        renderBtn.disabled = true;
        renderBtn.textContent = '写真を追加してください';
        thumbGrid.style.display = 'none';
      }

      thumbGrid.innerHTML = '';
      const frag = document.createDocumentFragment();
      imageItems.forEach(item => {
        const div = document.createElement('div');
        div.className = 'thumb-item';
        const img = document.createElement('img');
        img.src = item.url;
        img.loading = 'lazy';
        div.appendChild(img);
        frag.appendChild(div);
      });
      thumbGrid.appendChild(frag);
    }

    function addFiles(fileList) {
      const remaining = MAX_IMAGES - imageItems.length;
      if (remaining <= 0) {
        statusText.textContent = `最大${MAX_IMAGES}枚に達しています。`;
        return;
      }

      const incoming = Array.from(fileList)
        .filter(f => f.type.startsWith('image/'))
        .slice(0, remaining);

      incoming.forEach(file => {
        imageItems.push({
          file,
          url: URL.createObjectURL(file),
          name: file.name
        });
      });

      if (fileList.length > remaining) {
        statusText.textContent = `上限${MAX_IMAGES}枚のため、${incoming.length}枚だけ追加しました。`;
      } else {
        statusText.textContent = '';
      }

      updateUI();
    }

    imageFilesInput.addEventListener('change', (e) => {
      addFiles(e.target.files);
      imageFilesInput.value = '';
    });

    dropZone.addEventListener('click', () => imageFilesInput.click());
    dropZone.addEventListener('dragover', (e) => {
      e.preventDefault();
      dropZone.classList.add('dragover');
    });
    dropZone.addEventListener('dragleave', () => dropZone.classList.remove('dragover'));
    dropZone.addEventListener('drop', (e) => {
      e.preventDefault();
      dropZone.classList.remove('dragover');
      addFiles(e.dataTransfer.files);
    });

    clearBtn.addEventListener('click', () => {
      imageItems.forEach(item => URL.revokeObjectURL(item.url));
      imageItems = [];
      updateUI();
      statusText.textContent = '';
    });

    bgmFileInput.addEventListener('change', async (e) => {
      const file = e.target.files[0];
      if (!file) {
        bgmBuffer = null;
        audioInfo.textContent = 'なし（無音）';
        return;
      }
      audioInfo.textContent = 'デコード中...';
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const arrBuf = await file.arrayBuffer();
        bgmBuffer = await audioCtx.decodeAudioData(arrBuf);
        audioInfo.textContent = `${file.name.slice(0, 18)} (${bgmBuffer.duration.toFixed(1)}s)`;
      } catch (err) {
        bgmBuffer = null;
        audioInfo.textContent = '読み込み失敗（無音になります）';
      }
    });

    function getOrderedItems() {
      const list = [...imageItems];
      const mode = sortMode.value;
      if (mode === 'filename') {
        list.sort((a, b) => a.name.localeCompare(b.name, undefined, { numeric: true, sensitivity: 'base' }));
      } else if (mode === 'random') {
        for (let i = list.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [list[i], list[j]] = [list[j], list[i]];
        }
      }
      return list;
    }

    function loadBitmap(url) {
      return new Promise((resolve, reject) => {
        const img = new Image();
        img.onload = () => resolve(img);
        img.onerror = reject;
        img.src = url;
      });
    }

    function drawFrame(img, fit) {
      const cw = canvas.width;
      const ch = canvas.height;
      const iw = img.naturalWidth || cw;
      const ih = img.naturalHeight || ch;

      ctx.fillStyle = '#000';
      ctx.fillRect(0, 0, cw, ch);

      const scale = fit === 'cover'
        ? Math.max(cw / iw, ch / ih)
        : Math.min(cw / iw, ch / ih);

      const dw = iw * scale;
      const dh = ih * scale;
      const dx = (cw - dw) / 2;
      const dy = (ch - dh) / 2;

      ctx.drawImage(img, dx, dy, dw, dh);
    }

    renderBtn.addEventListener('click', async () => {
      if (imageItems.length === 0) return;

      renderBtn.disabled = true;
      resultVideo.style.display = 'none';
      downloadLink.style.display = 'none';
      canvas.style.display = 'block';
      progressWrap.style.display = 'block';
      progressBar.style.width = '0%';

      updateCanvasDimensions();
      const ordered = getOrderedItems();
      const totalFrames = ordered.length;
      const fit = fitMode.value;

      statusText.textContent = `画像を準備中... (0 / ${totalFrames})`;

      const canvasStream = canvas.captureStream(FPS);
      const combinedStream = new MediaStream(canvasStream.getVideoTracks());

      let audioSource = null;
      if (bgmBuffer && audioCtx) {
        if (audioCtx.state === 'suspended') await audioCtx.resume();
        const dest = audioCtx.createMediaStreamDestination();
        audioSource = audioCtx.createBufferSource();
        audioSource.buffer = bgmBuffer;
        audioSource.connect(dest);
        dest.stream.getAudioTracks().forEach(t => combinedStream.addTrack(t));
      }

      let mimeType = 'video/webm';
      if (MediaRecorder.isTypeSupported('video/mp4;codecs=avc1.42E01E,mp4a.40.2')) {
        mimeType = 'video/mp4;codecs=avc1.42E01E,mp4a.40.2';
      } else if (MediaRecorder.isTypeSupported('video/mp4;codecs=avc1,mp4a.40.2')) {
        mimeType = 'video/mp4;codecs=avc1,mp4a.40.2';
      } else if (MediaRecorder.isTypeSupported('video/mp4')) {
        mimeType = 'video/mp4';
      } else if (MediaRecorder.isTypeSupported('video/webm;codecs=vp8,opus')) {
        mimeType = 'video/webm;codecs=vp8,opus';
      }

      const recorder = new MediaRecorder(combinedStream, {
        mimeType,
        videoBitsPerSecond: 4000000
      });

      const chunks = [];
      recorder.ondataavailable = (e) => {
        if (e.data.size > 0) chunks.push(e.data);
      };

      const recordingDone = new Promise((resolve) => {
        recorder.onstop = () => resolve(new Blob(chunks, { type: mimeType }));
      });

      // 先読み用：1枚目を先に描画してから録画開始
      try {
        const firstImg = await loadBitmap(ordered[0].url);
        drawFrame(firstImg, fit);
      } catch (e) {}

      recorder.start(100);
      if (audioSource) audioSource.start();

      const frameDurationMs = 1000 / FPS;

      // メモリ圧迫を防ぐため、少しずつ先読みしながら描画
      for (let f = 0; f < totalFrames; f++) {
        const frameStartPerf = performance.now();

        if (f > 0) {
          try {
            const img = await loadBitmap(ordered[f].url);
            drawFrame(img, fit);
          } catch (e) {
            ctx.fillStyle = '#000';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
          }
        }

        const pct = Math.round(((f + 1) / totalFrames) * 100);
        progressBar.style.width = `${pct}%`;
        statusText.textContent = `レンダリング中: ${f + 1} / ${totalFrames} コマ (${pct}%)`;

        const elapsed = performance.now() - frameStartPerf;
        if (elapsed < frameDurationMs) {
          await new Promise(r => setTimeout(r, frameDurationMs - elapsed));
        }
      }

      recorder.stop();
      if (audioSource) {
        try { audioSource.stop(); } catch (e) {}
      }

      const blob = await recordingDone;
      const outUrl = URL.createObjectURL(blob);
      const ext = mimeType.includes('mp4') ? 'mp4' : 'webm';

      canvas.style.display = 'none';
      progressWrap.style.display = 'none';
      resultVideo.src = outUrl;
      resultVideo.style.display = 'block';
      downloadLink.href = outUrl;
      downloadLink.download = `my2026_${totalFrames}frames.${ext}`;
      downloadLink.textContent = `Download my2026 (.${ext.toUpperCase()})`;
      downloadLink.style.display = 'block';
      statusText.textContent = `完了！(${totalFrames}コマ / ${(totalFrames / FPS).toFixed(2)}秒 / ${ext.toUpperCase()})`;
      renderBtn.disabled = false;
    });
  </script>
</body>
</html>
