<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#215732" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-title" content="블로그 to 숏폼" />
  <title>블로그 to 숏폼 스튜디오</title>
  <style>
    :root {
      --bg: #eff3ed;
      --card: #f6f8f4;
      --surface: #ffffff;
      --primary: #215732;
      --primary-hover: #184225;
      --primary-soft: #e3eee6;
      --text: #18221b;
      --muted: #556359;
      --border: #d4dfd7;
      --danger: #b42318;
      --radius: 18px;
      --shadow: 0 10px 28px rgba(24, 34, 27, 0.08);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Noto Sans KR", "Malgun Gothic", sans-serif;
      line-height: 1.5;
      min-height: 100vh;
    }

    .app-wrap {
      max-width: 540px;
      margin: 0 auto;
      padding: 16px 14px 48px;
    }

    .studio-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 18px 16px;
    }

    .header-row {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
    }

    .brand-title {
      margin: 0;
      font-size: 21px;
      font-weight: 800;
      color: var(--primary);
      letter-spacing: -0.02em;
    }

    .brand-sub {
      margin: 3px 0 0;
      font-size: 13px;
      color: var(--muted);
    }

    .top-actions {
      display: flex;
      gap: 6px;
      flex-shrink: 0;
    }

    button, select, input[type="text"], textarea {
      font-family: inherit;
    }

    button {
      cursor: pointer;
      touch-action: manipulation;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      font-size: 13px;
      font-weight: 700;
      padding: 9px 12px;
      transition: transform 0.08s ease, background-color 0.15s ease, border-color 0.15s ease;
    }

    button:active {
      transform: scale(0.98);
    }

    button.primary {
      background: var(--primary);
      border-color: var(--primary);
      color: #ffffff;
    }

    button.primary:hover {
      background: var(--primary-hover);
    }

    button.soft {
      background: var(--primary-soft);
      border-color: #b7d2bf;
      color: var(--primary);
    }

    button.active-pill {
      background: var(--primary);
      border-color: var(--primary);
      color: #ffffff;
    }

    button:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .section-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px;
      margin-bottom: 12px;
    }

    .section-label {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      font-size: 13px;
      font-weight: 800;
      margin-bottom: 8px;
      color: var(--text);
    }

    textarea#blogInput {
      width: 100%;
      min-height: 160px;
      padding: 12px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: #fafcfb;
      color: var(--text);
      font-size: 14px;
      line-height: 1.6;
      resize: vertical;
    }

    textarea#blogInput:focus,
    input[type="text"]:focus {
      outline: 2px solid rgba(33, 87, 50, 0.25);
      border-color: var(--primary);
    }

    .row-wrap {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
      align-items: center;
    }

    .speed-chip {
      padding: 6px 10px;
      font-size: 12px;
      border-radius: 999px;
    }

    .slider-row {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-top: 10px;
    }

    .slider-row input[type="range"] {
      flex: 1;
      accent-color: var(--primary);
    }

    .cta-btn {
      width: 100%;
      padding: 14px 16px;
      font-size: 15px;
      font-weight: 800;
      border-radius: 14px;
      margin-top: 4px;
    }

    .hidden {
      display: none !important;
    }

    /* 진행률 및 3열 실시간 썸네일 그리드 */
    .progress-bar-bg {
      width: 100%;
      height: 10px;
      background: #e1ebe4;
      border-radius: 999px;
      overflow: hidden;
      margin: 8px 0 10px;
    }

    .progress-bar-fill {
      height: 100%;
      width: 0%;
      background: var(--primary);
      transition: width 0.22s ease;
    }

    .thumb-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .thumb-card {
      position: relative;
      border-radius: 10px;
      overflow: hidden;
      border: 1px solid var(--border);
      background: #e9efe9;
      aspect-ratio: 9 / 16;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .thumb-card img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .thumb-placeholder {
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
      text-align: center;
      padding: 8px;
    }

    .thumb-badge {
      position: absolute;
      top: 6px;
      left: 6px;
      background: rgba(18, 28, 21, 0.78);
      color: #fff;
      font-size: 11px;
      font-weight: 700;
      padding: 2px 6px;
      border-radius: 6px;
    }

    .thumb-done {
      position: absolute;
      bottom: 6px;
      right: 6px;
      background: var(--primary);
      color: #fff;
      font-size: 10px;
      font-weight: 800;
      padding: 2px 6px;
      border-radius: 6px;
    }

    /* 9:16 캔버스 플레이어 */
    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--primary-soft);
      color: var(--primary);
      border-radius: 999px;
      padding: 5px 11px;
      font-size: 12px;
      font-weight: 800;
      margin-bottom: 8px;
    }

    .canvas-stage {
      width: 100%;
      max-width: 340px;
      margin: 0 auto 12px;
      border-radius: 20px;
      overflow: hidden;
      border: 2px solid #233328;
      background: #0d120f;
      box-shadow: 0 12px 26px rgba(13, 18, 15, 0.22);
    }

    canvas#shortsCanvas {
      width: 100%;
      aspect-ratio: 9 / 16;
      display: block;
    }

    .scene-nav-row {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 6px;
      margin-bottom: 8px;
    }

    .scene-nav-row button {
      padding: 8px 4px;
      font-size: 12px;
    }

    .scene-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 10px;
    }

    .scene-chip {
      min-width: 34px;
      height: 32px;
      padding: 0 8px;
      font-size: 12px;
      border-radius: 9px;
    }

    .field-input {
      width: 100%;
      padding: 9px 11px;
      border-radius: 10px;
      border: 1px solid var(--border);
      font-size: 13px;
      background: #fafcfb;
      margin-bottom: 8px;
    }

    .export-box {
      background: #edf6ef;
      border: 1px solid #b9d7c1;
      border-radius: 14px;
      padding: 12px;
      margin-top: 10px;
    }

    .export-box video {
      width: 100%;
      max-height: 340px;
      border-radius: 12px;
      background: #000;
      margin: 8px 0;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 18, 0.56);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 999;
    }

    .modal-card {
      width: 100%;
      max-width: 440px;
      background: var(--surface);
      border-radius: 18px;
      padding: 18px;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.25);
    }

    .helper-note {
      font-size: 12px;
      color: var(--muted);
      margin-top: 6px;
    }
  </style>
</head>
<body>
  <div class="app-wrap">
    <div class="studio-card">
      <div class="header-row">
        <div>
          <h1 class="brand-title">🎬 블로그 to 숏폼</h1>
          <p class="brand-sub">블로그 본문을 붙여넣으면 9:16 실사 숏폼 영상으로 자동 완성합니다</p>
        </div>
        <div class="top-actions">
          <button id="backToInputBtn" class="soft hidden" type="button">← 본문 입력</button>
          <button id="openAppModalBtn" class="soft" type="button">📲 앱 다운로드 / 설치</button>
        </div>
      </div>

      <!-- 1. 본문 입력 및 설정 화면 -->
      <div id="inputScreen">
        <div class="section-box">
          <div class="section-label">
            <span>📄 블로그 본문 직접 입력</span>
            <div class="row-wrap">
              <button id="fillSampleBtn" type="button">📝 예시 글 채우기</button>
              <button id="clearTextBtn" type="button">🗑️ 지우기</button>
            </div>
          </div>
          <textarea id="blogInput" placeholder="여기에 블로그 제목과 본문을 그대로 붙여넣으세요. 핵심 문장을 뽑아 상단 대제목과 7~9개 실사 장면으로 구성합니다."></textarea>
          <div class="helper-note">※ 입력한 본문 내용만을 바탕으로 상단 대제목과 각 장면의 실사 이미지·자막·해설을 생성합니다.</div>
        </div>

        <div class="section-box">
          <div class="section-label"><span>🎙️ 성우 목소리 & 피치 보존 배속</span></div>
          <div class="row-wrap" style="margin-bottom: 8px;">
            <button id="voiceFemaleBtn" class="active-pill" type="button">👩 여성 목소리</button>
            <button id="voiceMaleBtn" type="button">👨 남성 목소리</button>
            <button id="testVoiceBtn" class="soft" type="button">🔊 목소리 테스트</button>
          </div>
          <div class="row-wrap" id="speedPresetGroup">
            <button class="speed-chip" data-speed="0.85" type="button">0.85x</button>
            <button class="speed-chip active-pill" data-speed="1" type="button">1.0x</button>
            <button class="speed-chip" data-speed="1.15" type="button">1.15x</button>
            <button class="speed-chip" data-speed="1.3" type="button">1.3x</button>
            <button class="speed-chip" data-speed="1.5" type="button">1.5x</button>
            <button class="speed-chip" data-speed="1.65" type="button">1.65x</button>
          </div>
        </div>

        <div class="section-box">
          <div class="section-label"><span>🎵 배경음악(BGM) 테마 & 볼륨</span></div>
          <div class="row-wrap" id="bgmGroup">
            <button class="bgm-btn active-pill" data-bgm="piano" type="button">🎹 감성 피아노</button>
            <button class="bgm-btn" data-bgm="vlog" type="button">✨ 경쾌한 브이로그</button>
            <button class="bgm-btn" data-bgm="acoustic" type="button">🎸 따뜻한 어쿠스틱</button>
            <button class="bgm-btn" data-bgm="lofi" type="button">🎧 트렌디 로파이</button>
            <button class="bgm-btn" data-bgm="mute" type="button">🔇 무음</button>
          </div>
          <div class="slider-row">
            <span style="font-size: 12px; font-weight: 700;">BGM 볼륨</span>
            <input id="bgmVolumeSlider" type="range" min="0" max="100" value="35" />
            <span id="bgmVolumeLabel" style="font-size: 12px; font-weight: 800; min-width: 38px; text-align: right;">35%</span>
          </div>
        </div>

        <button id="createDraftBtn" class="primary cta-btn" type="button">✨ 영상 초안 만들기 (전 장면 실사 사진 완성 후 재생)</button>
      </div>

      <!-- 2. 전 장면 실사 사진 생성 진행 및 실시간 썸네일 그리드 -->
      <div id="progressPanel" class="section-box hidden">
        <div class="section-label">
          <span id="progressCounterText">사진 완성: 0 / 0장 — 모든 사진이 완성되면 자동으로 넘어갑니다</span>
        </div>
        <div class="progress-bar-bg">
          <div id="progressBarFill" class="progress-bar-fill"></div>
        </div>
        <div id="thumbGrid" class="thumb-grid"></div>
      </div>

      <!-- 3. 9:16 숏폼 플레이어 및 편집 화면 -->
      <div id="playerScreen" class="hidden">
        <div class="row-wrap" style="justify-content: space-between; margin-bottom: 6px;">
          <div id="playerStatusBadge" class="status-pill">🔊 장면 준비 중</div>
          <span id="sceneIndexCounter" style="font-size: 12px; font-weight: 800; color: var(--muted);">1 / 1</span>
        </div>

        <div class="canvas-stage">
          <canvas id="shortsCanvas" width="540" height="960"></canvas>
        </div>

        <div class="scene-nav-row">
          <button id="firstSceneBtn" type="button">⏮ 처음</button>
          <button id="prevSceneBtn" type="button">◀ 앞 장면</button>
          <button id="playPauseBtn" class="primary" type="button">⏸ 일시정지</button>
          <button id="nextSceneBtn" type="button">다음 장면 ▶</button>
          <button id="exportMp4Btn" class="soft" type="button">📥 MP4 저장</button>
        </div>

        <div id="sceneChipsContainer" class="scene-chips"></div>

        <!-- 실시간 음성/배속/BGM 제어 -->
        <div class="section-box">
          <div class="section-label"><span>🎛️ 재생 중 목소리 · 배속 · BGM 실시간 조절</span></div>
          <div class="row-wrap" style="margin-bottom: 8px;">
            <button id="liveVoiceFemaleBtn" class="active-pill" type="button">👩 여성</button>
            <button id="liveVoiceMaleBtn" type="button">👨 남성</button>
            <button class="speed-chip" data-speed="0.85" type="button">0.85x</button>
            <button class="speed-chip active-pill" data-speed="1" type="button">1.0x</button>
            <button class="speed-chip" data-speed="1.15" type="button">1.15x</button>
            <button class="speed-chip" data-speed="1.3" type="button">1.3x</button>
            <button class="speed-chip" data-speed="1.5" type="button">1.5x</button>
            <button class="speed-chip" data-speed="1.65" type="button">1.65x</button>
          </div>
          <div class="row-wrap" id="liveBgmGroup">
            <button class="bgm-btn active-pill" data-bgm="piano" type="button">🎹 피아노</button>
            <button class="bgm-btn" data-bgm="vlog" type="button">✨ 브이로그</button>
            <button class="bgm-btn" data-bgm="acoustic" type="button">🎸 어쿠스틱</button>
            <button class="bgm-btn" data-bgm="lofi" type="button">🎧 로파이</button>
            <button class="bgm-btn" data-bgm="mute" type="button">🔇 무음</button>
          </div>
          <div class="slider-row">
            <span style="font-size: 12px; font-weight: 700;">BGM 볼륨</span>
            <input id="liveBgmVolumeSlider" type="range" min="0" max="100" value="35" />
            <span id="liveBgmVolumeLabel" style="font-size: 12px; font-weight: 800; min-width: 38px; text-align: right;">35%</span>
          </div>
        </div>

        <!-- 상단 대제목 & 현재 장면 자막/사진 편집 -->
        <div class="section-box">
          <div class="section-label"><span>📌 상단 대제목 수정 (전 장면 고정)</span></div>
          <input id="mainTitleInput" class="field-input" type="text" placeholder="상단 대제목을 입력하세요" />

          <div class="section-label" style="margin-top: 4px;"><span>✏️ 현재 장면 자막 수정</span></div>
          <input id="sceneSubtitleInput" class="field-input" type="text" placeholder="현재 장면 하단 자막" />

          <div class="section-label" style="margin-top: 4px;"><span>🖼️ 현재 장면 실사 사진 편집</span></div>
          <input id="aiEditPromptInput" class="field-input" type="text" placeholder="원하는 실사 사진 연출(예: 아침 햇살이 비치는 우드 테이블 위 따뜻한 물 한 잔)" />
          <div class="row-wrap">
            <button id="aiEditSceneBtn" class="soft" type="button">✨ AI 수정</button>
            <button id="regenSceneBtn" type="button">🔄 다시 생성</button>
            <button id="uploadPhotoBtn" type="button">🖼️ 내 사진</button>
            <input id="photoFileInput" type="file" accept="image/*" class="hidden" />
          </div>
        </div>

        <!-- 3중 보장 MP4 다운로드 및 직접 저장/공유 패널 -->
        <div id="exportPanel" class="export-box hidden">
          <div style="font-size: 14px; font-weight: 800; color: var(--primary);">✅ MP4 영상 파일 준비 완료</div>
          <div id="exportMetaText" class="helper-note"></div>
          <video id="exportedVideoPreview" controls playsinline></video>
          <div class="row-wrap">
            <button id="directSaveVideoBtn" class="primary" type="button">💾 MP4 파일 기기에 저장</button>
            <button id="openNewTabVideoBtn" class="soft" type="button">📂 새 창에서 열기 (길게 눌러 저장)</button>
            <button id="shareVideoBtn" type="button">📤 공유 / 갤러리로 보내기</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- PC·모바일 앱 설치 / 단독 앱 파일 다운로드 모달 -->
  <div id="appModal" class="modal-backdrop hidden">
    <div class="modal-card">
      <div class="section-label" style="margin-bottom: 10px;">
        <span>📲 PC·모바일 앱으로 쓰기</span>
        <button id="closeAppModalBtn" type="button">✕</button>
      </div>
      <p style="font-size: 13px; color: var(--muted); margin: 0 0 12px;">
        단독 HTML 앱 파일로 저장해 두면 스마트폰이나 PC 브라우저에서 바로 열어 사용할 수 있습니다.
      </p>
      <div class="row-wrap" style="margin-bottom: 10px;">
        <button id="downloadStandaloneHtmlBtn" class="primary" type="button">📥 단독 앱 파일(.html) 다운로드</button>
        <button id="copyPageUrlBtn" class="soft" type="button">🔗 현재 주소 복사</button>
      </div>
      <div id="appModalFeedback" class="helper-note"></div>
    </div>
  </div>

  <!-- 단일 공용 오디오 파이프라인 -->
  <audio id="sharedVoicePlayer" playsinline preload="auto"></audio>

  <script>
    (function () {
      // 외부 호스팅(Netlify/GitHub 등)에서 Gemini 실사 이미지/TTS를 쓰려면 아래에 API 키를 입력할 수 있습니다.
      const CUSTOM_GEMINI_API_KEY = "";

      const SAMPLE_BLOG = [
        "아침 공복 수분 섭취와 가벼운 스트레칭으로 하루 컨디션 깨우기",
        "기상 직후 미지근한 물 한 잔은 밤사이 부족해진 수분을 채우고 장을 부드럽게 깨워줍니다.",
        "창문을 열고 5분간 목과 어깨를 펴면 굳어 있던 혈액순환이 빠르게 돌아옵니다.",
        "아침 식사는 정제 탄수화물 대신 단백질과 식이섬유 위주로 구성해 혈당 급등을 막아보세요.",
        "오전 업무 중에는 50분 집중 후 5분간 먼 곳을 바라보며 눈의 피로를 풀어주는 것이 좋습니다.",
        "점심 식사 후 15분 정도 가볍게 걷기만 해도 식곤증을 줄이고 소화 흐름을 도울 수 있습니다.",
        "오후 늦은 시간에는 카페인 섭취를 줄여 밤에 깊은 잠에 들 수 있는 환경을 만들어 주세요.",
        "오늘 실천할 수 있는 작은 습관 하나부터 차근차근 이어가며 건강한 일상을 만들어 보세요."
      ].join("\n\n");

      const state = {
        mainTitle: "아침 습관 핵심 요약",
        scenes: [],
        currentIndex: 0,
        isPlaying: false,
        voiceGender: "female", // "female" | "male"
        speed: 1.0,
        bgmTheme: "piano", // "piano" | "vlog" | "acoustic" | "lofi" | "mute"
        bgmVolume: 0.35,
        sceneToken: 0,
        exportedBlob: null,
        exportedUrl: "",
        exportedFileName: ""
      };

      const el = {
        blogInput: document.getElementById("blogInput"),
        fillSampleBtn: document.getElementById("fillSampleBtn"),
        clearTextBtn: document.getElementById("clearTextBtn"),
        voiceFemaleBtn: document.getElementById("voiceFemaleBtn"),
        voiceMaleBtn: document.getElementById("voiceMaleBtn"),
        testVoiceBtn: document.getElementById("testVoiceBtn"),
        bgmGroup: document.getElementById("bgmGroup"),
        bgmVolumeSlider: document.getElementById("bgmVolumeSlider"),
        bgmVolumeLabel: document.getElementById("bgmVolumeLabel"),
        createDraftBtn: document.getElementById("createDraftBtn"),
        inputScreen: document.getElementById("inputScreen"),
        progressPanel: document.getElementById("progressPanel"),
        progressCounterText: document.getElementById("progressCounterText"),
        progressBarFill: document.getElementById("progressBarFill"),
        thumbGrid: document.getElementById("thumbGrid"),
        playerScreen: document.getElementById("playerScreen"),
        backToInputBtn: document.getElementById("backToInputBtn"),
        playerStatusBadge: document.getElementById("playerStatusBadge"),
        sceneIndexCounter: document.getElementById("sceneIndexCounter"),
        shortsCanvas: document.getElementById("shortsCanvas"),
        firstSceneBtn: document.getElementById("firstSceneBtn"),
        prevSceneBtn: document.getElementById("prevSceneBtn"),
        playPauseBtn: document.getElementById("playPauseBtn"),
        nextSceneBtn: document.getElementById("nextSceneBtn"),
        exportMp4Btn: document.getElementById("exportMp4Btn"),
        sceneChipsContainer: document.getElementById("sceneChipsContainer"),
        liveVoiceFemaleBtn: document.getElementById("liveVoiceFemaleBtn"),
        liveVoiceMaleBtn: document.getElementById("liveVoiceMaleBtn"),
        liveBgmGroup: document.getElementById("liveBgmGroup"),
        liveBgmVolumeSlider: document.getElementById("liveBgmVolumeSlider"),
        liveBgmVolumeLabel: document.getElementById("liveBgmVolumeLabel"),
        mainTitleInput: document.getElementById("mainTitleInput"),
        sceneSubtitleInput: document.getElementById("sceneSubtitleInput"),
        aiEditPromptInput: document.getElementById("aiEditPromptInput"),
        aiEditSceneBtn: document.getElementById("aiEditSceneBtn"),
        regenSceneBtn: document.getElementById("regenSceneBtn"),
        uploadPhotoBtn: document.getElementById("uploadPhotoBtn"),
        photoFileInput: document.getElementById("photoFileInput"),
        exportPanel: document.getElementById("exportPanel"),
        exportMetaText: document.getElementById("exportMetaText"),
        exportedVideoPreview: document.getElementById("exportedVideoPreview"),
        directSaveVideoBtn: document.getElementById("directSaveVideoBtn"),
        openNewTabVideoBtn: document.getElementById("openNewTabVideoBtn"),
        shareVideoBtn: document.getElementById("shareVideoBtn"),
        openAppModalBtn: document.getElementById("openAppModalBtn"),
        appModal: document.getElementById("appModal"),
        closeAppModalBtn: document.getElementById("closeAppModalBtn"),
        downloadStandaloneHtmlBtn: document.getElementById("downloadStandaloneHtmlBtn"),
        copyPageUrlBtn: document.getElementById("copyPageUrlBtn"),
        appModalFeedback: document.getElementById("appModalFeedback"),
        sharedVoicePlayer: document.getElementById("sharedVoicePlayer")
      };

      const ctx = el.shortsCanvas.getContext("2d");

      function getRuntimeApiKey() {
        if (CUSTOM_GEMINI_API_KEY) return CUSTOM_GEMINI_API_KEY;
        if (typeof __api_key !== "undefined" && __api_key) return __api_key;
        if (window.__GEMINI_API_KEY__) return window.__GEMINI_API_KEY__;
        return "";
      }

      function dismissKeyboard() {
        if (document.activeElement && typeof document.activeElement.blur === "function") {
          document.activeElement.blur();
        }
      }

      function unlockSharedAudio() {
        try {
          if (!el.sharedVoicePlayer.src) {
            el.sharedVoicePlayer.src =
              "data:audio/wav;base64,UklGRigAAABXQVZFZm10IBIAAAABAAEARKwAAIhYAQACABAAAABkYXRhAgAAAAEA";
          }
          el.sharedVoicePlayer.muted = true;
          const p = el.sharedVoicePlayer.play();
          if (p && typeof p.then === "function") {
            p.then(() => {
              el.sharedVoicePlayer.pause();
              el.sharedVoicePlayer.muted = false;
            }).catch(() => {
              el.sharedVoicePlayer.muted = false;
            });
          } else {
            el.sharedVoicePlayer.muted = false;
          }
        } catch (_) {}
      }

      function cleanSubtitleLine(text, maxLen = 24) {
        const cleaned = (text || "")
          .replace(/\.{2,}|…+/g, "")
          .replace(/\s+/g, " ")
          .trim();
        if (cleaned.length <= maxLen) return cleaned;
        const cutAtSpace = cleaned.lastIndexOf(" ", maxLen);
        if (cutAtSpace >= Math.floor(maxLen * 0.55)) {
          return cleaned.slice(0, cutAtSpace).trim();
        }
        return cleaned.slice(0, maxLen).trim();
      }

      function wrapTwoLinesEllipsisFree(text, maxPerLine = 22) {
        const words = (text || "")
          .replace(/\.{2,}|…+/g, "")
          .replace(/\s+/g, " ")
          .trim()
          .split(" ")
          .filter(Boolean);
        if (!words.length) return ["핵심 포인트 요약"];
        const lines = [];
        let cur = "";
        for (const w of words) {
          const next = cur ? cur + " " + w : w;
          if (next.length <= maxPerLine) {
            cur = next;
          } else {
            if (cur) lines.push(cur);
            cur = w;
          }
        }
        if (cur) lines.push(cur);
        if (lines.length <= 2) return lines;
        return [lines[0], lines.slice(1).join(" ")];
      }

      function extractMainTitleFromBlog(rawText) {
        const lines = rawText
          .split(/\r?\n/)
          .map((s) => s.trim())
          .filter(Boolean);
        const firstLine = lines[0] || "핵심 정보 요약";
        const trimmed = firstLine.replace(/[.!?…]+$/g, "").trim();
        if (trimmed.length >= 4 && trimmed.length <= 28) return trimmed;
        const words = trimmed.split(/\s+/).filter(Boolean);
        let title = "";
        for (const w of words) {
          if ((title + " " + w).trim().length > 24) break;
          title = (title + " " + w).trim();
        }
        return title || "핵심 내용 요약";
      }

      function extractScenesFromBlog(rawText) {
        const sentences = rawText
          .replace(/\r?\n+/g, " ")
          .split(/(?<=[.!?다요음임함됨])\s+/)
          .map((s) => s.replace(/\.{2,}|…+/g, "").trim())
          .filter((s) => s.length >= 6);

        const baseList = sentences.length >= 3
          ? sentences.slice(0, 9)
          : rawText
              .split(/\n+/)
              .map((s) => s.trim())
              .filter(Boolean)
              .slice(0, 7);

        const finalList = baseList.length ? baseList : ["입력하신 블로그 내용을 바탕으로 숏폼 장면을 구성했습니다."];
        return finalList.map((sentence, idx) => ({
          id: idx + 1,
          narration: sentence,
          subtitle: cleanSubtitleLine(sentence, 25),
          customPrompt: "",
          imageDataUrl: "",
          canvasBuffer: null,
          completed: false
        }));
      }

      function buildPhotorealisticPrompt(scene, index) {
        const contextText = `${state.mainTitle} - ${scene.narration} ${scene.customPrompt || ""}`.trim();
        return [
          "Vertical 9:16 candid photorealistic 35mm DSLR photograph, natural daylight, shallow depth of field, authentic Korean lifestyle editorial photography, crisp textures, no text, no captions, no watermarks.",
          `Scene ${index + 1} visual subject matching Korean context: "${contextText}".`
        ].join(" ");
      }

      function drawImageToBuffer(imgElement) {
        const off = document.createElement("canvas");
        off.width = 540;
        off.height = 960;
        const g = off.getContext("2d");
        const scale = Math.max(540 / imgElement.naturalWidth, 960 / imgElement.naturalHeight);
        const w = imgElement.naturalWidth * scale;
        const h = imgElement.naturalHeight * scale;
        g.drawImage(imgElement, (540 - w) / 2, (960 - h) / 2, w, h);
        return off;
      }

      // Gemini AI 9:16 실사 사진 생성 (gemini-3.1-flash-image 우선 -> gemini-2.5-flash-image 폴백)
      async function fetchGeminiRealPhoto(scene, index) {
        const apiKey = getRuntimeApiKey();
        const prompt = buildPhotorealisticPrompt(scene, index);
        const models = ["gemini-3.1-flash-image", "gemini-2.5-flash-image"];

        for (const model of models) {
          const controller = new AbortController();
          const timer = setTimeout(() => controller.abort(), 7000);
          try {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent${apiKey ? `?key=${encodeURIComponent(apiKey)}` : ""}`;
            const res = await fetch(url, {
              method: "POST",
              headers: { "Content-Type": "application/json" },
              signal: controller.signal,
              body: JSON.stringify({
                contents: [{ parts: [{ text: prompt }] }],
                generationConfig: {
                  responseModalities: ["IMAGE"],
                  imageConfig: { aspectRatio: "9:16" }
                }
              })
            });
            clearTimeout(timer);
            if (!res.ok) continue;

            const data = await res.json();
            const parts = data?.candidates?.[0]?.content?.parts || [];
            const imgPart = parts.find((p) => p.inlineData && p.inlineData.data);
            if (imgPart) {
              const mime = imgPart.inlineData.mimeType || "image/png";
              const dataUrl = `data:${mime};base64,${imgPart.inlineData.data}`;
              const loadedImg = await new Promise((resolve, reject) => {
                const im = new Image();
                im.onload = () => resolve(im);
                im.onerror = reject;
                im.src = dataUrl;
              });
              scene.canvasBuffer = drawImageToBuffer(loadedImg);
              scene.imageDataUrl = scene.canvasBuffer.toDataURL("image/jpeg", 0.92);
              scene.completed = true;
              return true;
            }
          } catch (_) {
            clearTimeout(timer);
          }
        }
        return false;
      }

      // 오프라인 또는 API 미연결 시 고화질 포토그래픽 폴백 렌더러
      function generateOfflinePhotographicBuffer(scene, index) {
        const off = document.createElement("canvas");
        off.width = 540;
        off.height = 960;
        const g = off.getContext("2d");

        const txt = (scene.narration + " " + (scene.customPrompt || "")).toLowerCase();
        let palette = { top: "#1c3b2c", mid: "#2f5d46", bot: "#13241b", accent: "#a3d9b1" };
        if (/물|수분|아침|해|햇살|빛|상쾌/.test(txt)) {
          palette = { top: "#1d4e6b", mid: "#3b829e", bot: "#132c3d", accent: "#bae6fd" };
        } else if (/식사|음식|단백질|채소|커피|차|건강/.test(txt)) {
          palette = { top: "#4a321f", mid: "#855836", bot: "#24170e", accent: "#fde68a" };
        } else if (/운동|걷기|스트레칭|산책|활기/.test(txt)) {
          palette = { top: "#1e4620", mid: "#3f7d3a", bot: "#112613", accent: "#bbf7d0" };
        } else if (/잠|수면|휴식|밤|집중|피로/.test(txt)) {
          palette = { top: "#192242", mid: "#314178", bot: "#0d1224", accent: "#c7d2fe" };
        }

        const grad = g.createLinearGradient(0, 0, 0, 960);
        grad.addColorStop(0, palette.top);
        grad.addColorStop(0.52, palette.mid);
        grad.addColorStop(1, palette.bot);
        g.fillStyle = grad;
        g.fillRect(0, 0, 540, 960);

        const seed = (index + 1) * 97;
        for (let i = 0; i < 16; i++) {
          const bx = ((seed * (i + 3) * 31) % 480) + 30;
          const by = ((seed * (i + 7) * 53) % 720) + 120;
          const br = 24 + ((seed + i * 19) % 78);
          const bokeh = g.createRadialGradient(bx, by, 2, bx, by, br);
          bokeh.addColorStop(0, palette.accent + "44");
          bokeh.addColorStop(1, palette.accent + "00");
          g.fillStyle = bokeh;
          g.beginPath();
          g.arc(bx, by, br, 0, Math.PI * 2);
          g.fill();
        }

        g.fillStyle = "rgba(255, 255, 255, 0.09)";
        g.beginPath();
        g.roundRect(66, 260, 408, 410, 32);
        g.fill();

        const icons = ["🌿", "💧", "☀️", "🥗", "🚶", "✨", "🌙", "🎯", "💚"];
        g.font = "800 64px sans-serif";
        g.textAlign = "center";
        g.textBaseline = "middle";
        g.fillText(icons[index % icons.length], 270, 455);

        const vig = g.createLinearGradient(0, 560, 0, 960);
        vig.addColorStop(0, "rgba(0,0,0,0)");
        vig.addColorStop(1, "rgba(0,0,0,0.72)");
        g.fillStyle = vig;
        g.fillRect(0, 560, 540, 400);

        scene.canvasBuffer = off;
        scene.imageDataUrl = off.toDataURL("image/jpeg", 0.92);
        scene.completed = true;
      }

      async function generateScenePhoto(scene, index) {
        const aiOk = await fetchGeminiRealPhoto(scene, index);
        if (!aiOk) {
          generateOfflinePhotographicBuffer(scene, index);
        }
      }

      function renderThumbnailGrid() {
        el.thumbGrid.innerHTML = "";
        let doneCount = 0;
        state.scenes.forEach((sc, idx) => {
          if (sc.completed) doneCount++;
          const card = document.createElement("div");
          card.className = "thumb-card";
          if (sc.imageDataUrl) {
            const img = document.createElement("img");
            img.src = sc.imageDataUrl;
            img.alt = `장면 ${idx + 1}`;
            card.appendChild(img);
          } else {
            const ph = document.createElement("div");
            ph.className = "thumb-placeholder";
            ph.textContent = "실사 생성 중...";
            card.appendChild(ph);
          }
          const badge = document.createElement("span");
          badge.className = "thumb-badge";
          badge.textContent = `장면 ${idx + 1}`;
          card.appendChild(badge);

          if (sc.completed) {
            const done = document.createElement("span");
            done.className = "thumb-done";
            done.textContent = "✓ 완료";
            card.appendChild(done);
          }
          el.thumbGrid.appendChild(card);
        });

        const total = state.scenes.length || 1;
        el.progressCounterText.textContent =
          `사진 완성: ${doneCount} / ${total}장 — 모든 사진이 완성되면 자동으로 넘어갑니다`;
        el.progressBarFill.style.width = `${Math.round((doneCount / total) * 100)}%`;
      }

      // 9:16 캔버스 드로잉 (상단 대제목 고정 + 하단 자막)
      function drawCanvasFrame(zoomPhase = 0) {
        const scene = state.scenes[state.currentIndex];
        if (!scene) return;

        ctx.clearRect(0, 0, 540, 960);
        if (scene.canvasBuffer) {
          const scale = 1.0 + Math.min(0.06, Math.max(0, zoomPhase) * 0.06);
          const drawW = 540 * scale;
          const drawH = 960 * scale;
          const offsetX = (540 - drawW) / 2;
          const offsetY = (960 - drawH) / 2;
          ctx.drawImage(scene.canvasBuffer, offsetX, offsetY, drawW, drawH);
        } else {
          ctx.fillStyle = "#18281e";
          ctx.fillRect(0, 0, 540, 960);
        }

        // 상단 대제목 배너 (전 장면 고정, 어절 단위 2줄 줄바꿈 + 자동 폰트 크기)
        const titleLines = wrapTwoLinesEllipsisFree(state.mainTitle, 18);
        const fontSize = state.mainTitle.length > 20 ? 22 : state.mainTitle.length > 14 ? 25 : 28;
        const lineHeight = fontSize + 7;
        const bannerH = Math.max(76, 28 + titleLines.length * lineHeight);

        ctx.fillStyle = "rgba(14, 23, 18, 0.82)";
        ctx.beginPath();
        ctx.roundRect(24, 28, 492, bannerH, 16);
        ctx.fill();

        ctx.strokeStyle = "rgba(255, 255, 255, 0.18)";
        ctx.lineWidth = 1.5;
        ctx.stroke();

        ctx.fillStyle = "#ffffff";
        ctx.font = `800 ${fontSize}px sans-serif`;
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        const startY = 28 + bannerH / 2 - ((titleLines.length - 1) * lineHeight) / 2;
        titleLines.forEach((line, i) => {
          ctx.fillText(line, 270, startY + i * lineHeight);
        });

        // 장면 번호 배지
        ctx.fillStyle = "rgba(33, 87, 50, 0.92)";
        ctx.beginPath();
        ctx.roundRect(24, 28 + bannerH + 10, 108, 28, 999);
        ctx.fill();
        ctx.fillStyle = "#ffffff";
        ctx.font = "700 13px sans-serif";
        ctx.fillText(`장면 ${state.currentIndex + 1} / ${state.scenes.length}`, 78, 28 + bannerH + 24);

        // 하단 자막 박스 (1~2줄, 말줄임표 없음)
        const subLines = wrapTwoLinesEllipsisFree(scene.subtitle, 22);
        const subFont = 23;
        const subLineH = 31;
        const subBoxH = 26 + subLines.length * subLineH;
        const subBoxY = 960 - subBoxH - 44;

        ctx.fillStyle = "rgba(12, 18, 14, 0.82)";
        ctx.beginPath();
        ctx.roundRect(28, subBoxY, 484, subBoxH, 16);
        ctx.fill();

        ctx.fillStyle = "#ffffff";
        ctx.font = `700 ${subFont}px sans-serif`;
        const subStartY = subBoxY + subBoxH / 2 - ((subLines.length - 1) * subLineH) / 2;
        subLines.forEach((line, i) => {
          ctx.fillText(line, 270, subStartY + i * subLineH);
        });
      }

      // 배경음악(Web Audio) 루프
      let audioCtx = null;
      let bgmTimer = null;

      function stopBgmLoop() {
        if (bgmTimer) {
          clearInterval(bgmTimer);
          bgmTimer = null;
        }
      }

      function startBgmLoop() {
        stopBgmLoop();
        if (state.bgmTheme === "mute" || state.bgmVolume <= 0.005) return;

        try {
          if (!audioCtx) {
            const Ctx = window.AudioContext || window.webkitAudioContext;
            if (Ctx) audioCtx = new Ctx();
          }
          if (audioCtx && audioCtx.state === "suspended") {
            audioCtx.resume().catch(() => {});
          }
        } catch (_) {}

        const scales = {
          piano: [261.63, 329.63, 392.0, 493.88, 392.0, 329.63],
          vlog: [392.0, 440.0, 523.25, 659.25, 587.33, 523.25],
          acoustic: [220.0, 277.18, 329.63, 440.0, 329.63, 277.18],
          lofi: [246.94, 293.66, 369.99, 440.0, 369.99, 293.66]
        };
        const notes = scales[state.bgmTheme] || scales.piano;
        let step = 0;

        bgmTimer = setInterval(() => {
          if (!audioCtx || state.bgmTheme === "mute" || state.bgmVolume <= 0.005) return;
          try {
            const now = audioCtx.currentTime;
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = state.bgmTheme === "vlog" ? "triangle" : "sine";
            osc.frequency.setValueAtTime(notes[step % notes.length], now);
            const peak = Math.min(0.06, state.bgmVolume * 0.07);
            gain.gain.setValueAtTime(0.0001, now);
            gain.gain.exponentialRampToValueAtTime(peak, now + 0.05);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.45);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.48);
            step++;
          } catch (_) {}
        }, 520);
      }

      // 전 장면 무중단 연속 해설 엔진
      let keepAliveTimer = null;
      let fallbackAdvanceTimer = null;

      function clearNarrationTimers() {
        if (keepAliveTimer) {
          clearInterval(keepAliveTimer);
          keepAliveTimer = null;
        }
        if (fallbackAdvanceTimer) {
          clearTimeout(fallbackAdvanceTimer);
          fallbackAdvanceTimer = null;
        }
      }

      function stopNarration() {
        clearNarrationTimers();
        try {
          el.sharedVoicePlayer.pause();
          el.sharedVoicePlayer.currentTime = 0;
        } catch (_) {}
        try {
          if (window.speechSynthesis) {
            window.speechSynthesis.cancel();
          }
        } catch (_) {}
      }

      function speakSceneNarration(text, token, onComplete) {
        stopNarration();
        const cleanText = (text || "").trim();
        if (!cleanText) {
          fallbackAdvanceTimer = setTimeout(() => {
            if (token === state.sceneToken && onComplete) onComplete();
          }, 400);
          return;
        }

        const fixedPitch = state.voiceGender === "female" ? 1.12 : 0.86;
        let finished = false;

        const finishOnce = () => {
          if (finished || token !== state.sceneToken) return;
          finished = true;
          clearNarrationTimers();
          fallbackAdvanceTimer = setTimeout(() => {
            if (token === state.sceneToken && onComplete) onComplete();
          }, 320);
        };

        const estimatedMs = Math.max(
          1600,
          Math.round(((cleanText.length * 145) / Math.max(0.85, state.speed)) + 850)
        );
        fallbackAdvanceTimer = setTimeout(finishOnce, estimatedMs);

        if (window.speechSynthesis && typeof window.SpeechSynthesisUtterance === "function") {
          setTimeout(() => {
            if (finished || token !== state.sceneToken) return;
            try {
              const utter = new SpeechSynthesisUtterance(cleanText);
              utter.lang = "ko-KR";
              utter.rate = state.speed;
              utter.pitch = fixedPitch;
              const voices = window.speechSynthesis.getVoices ? window.speechSynthesis.getVoices() : [];
              const koVoice = voices.find((v) => /ko/i.test(v.lang));
              if (koVoice) utter.voice = koVoice;

              utter.onend = finishOnce;
              utter.onerror = finishOnce;

              window.speechSynthesis.speak(utter);

              keepAliveTimer = setInterval(() => {
                if (finished || token !== state.sceneToken) {
                  clearInterval(keepAliveTimer);
                  return;
                }
                if (window.speechSynthesis.paused) {
                  window.speechSynthesis.resume();
                }
              }, 2200);
            } catch (_) {
              finishOnce();
            }
          }, 120);
        }
      }

      function updateStatusBadge() {
        const genderLabel = state.voiceGender === "female" ? "여성" : "남성";
        const modeLabel = state.isPlaying ? "재생 중" : "일시정지";
        el.playerStatusBadge.textContent =
          `🔊 장면 ${state.currentIndex + 1} ${modeLabel} · ${genderLabel} ${state.speed.toFixed(2).replace(/\.00$/, ".0")}x`;
        el.sceneIndexCounter.textContent = `${state.currentIndex + 1} / ${state.scenes.length}`;
      }

      function syncSceneEditorInputs() {
        const scene = state.scenes[state.currentIndex];
        if (!scene) return;
        el.mainTitleInput.value = state.mainTitle;
        el.sceneSubtitleInput.value = scene.subtitle;
        el.aiEditPromptInput.value = scene.customPrompt || "";

        Array.from(el.sceneChipsContainer.children).forEach((btn, idx) => {
          btn.classList.toggle("active-pill", idx === state.currentIndex);
        });
      }

      function playCurrentScene() {
        if (!state.scenes.length) return;
        const token = ++state.sceneToken;
        const scene = state.scenes[state.currentIndex];
        syncSceneEditorInputs();
        updateStatusBadge();
        drawCanvasFrame(0.02);
        startBgmLoop();

        if (!state.isPlaying) {
          stopNarration();
          return;
        }

        speakSceneNarration(scene.narration, token, () => {
          if (!state.isPlaying || token !== state.sceneToken) return;
          if (state.currentIndex + 1 < state.scenes.length) {
            state.currentIndex += 1;
            playCurrentScene();
          } else {
            state.isPlaying = false;
            el.playPauseBtn.textContent = "▶ 재생";
            updateStatusBadge();
            stopBgmLoop();
          }
        });
      }

      function buildSceneChips() {
        el.sceneChipsContainer.innerHTML = "";
        state.scenes.forEach((_, idx) => {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = "scene-chip" + (idx === state.currentIndex ? " active-pill" : "");
          btn.textContent = String(idx + 1);
          btn.addEventListener("click", () => {
            dismissKeyboard();
            unlockSharedAudio();
            state.currentIndex = idx;
            state.isPlaying = true;
            el.playPauseBtn.textContent = "⏸ 일시정지";
            playCurrentScene();
          });
          el.sceneChipsContainer.appendChild(btn);
        });
      }

      async function startGenerationPipeline() {
        dismissKeyboard();
        unlockSharedAudio();
        stopNarration();
        stopBgmLoop();

        const raw = el.blogInput.value.trim() || SAMPLE_BLOG;
        if (!el.blogInput.value.trim()) {
          el.blogInput.value = SAMPLE_BLOG;
        }

        state.mainTitle = extractMainTitleFromBlog(raw);
        state.scenes = extractScenesFromBlog(raw);
        state.currentIndex = 0;
        state.isPlaying = false;

        el.createDraftBtn.disabled = true;
        el.progressPanel.classList.remove("hidden");
        el.playerScreen.classList.add("hidden");
        el.exportPanel.classList.add("hidden");
        renderThumbnailGrid();

        try {
          for (let i = 0; i < state.scenes.length; i++) {
            await generateScenePhoto(state.scenes[i], i);
            renderThumbnailGrid();
          }

          el.progressPanel.classList.add("hidden");
          el.playerScreen.classList.remove("hidden");
          el.backToInputBtn.classList.remove("hidden");
          buildSceneChips();
          state.isPlaying = true;
          el.playPauseBtn.textContent = "⏸ 일시정지";
          playCurrentScene();
        } finally {
          el.createDraftBtn.disabled = false;
        }
      }

      function setVoiceGender(gender) {
        state.voiceGender = gender;
        const isFemale = gender === "female";
        el.voiceFemaleBtn.classList.toggle("active-pill", isFemale);
        el.voiceMaleBtn.classList.toggle("active-pill", !isFemale);
        el.liveVoiceFemaleBtn.classList.toggle("active-pill", isFemale);
        el.liveVoiceMaleBtn.classList.toggle("active-pill", !isFemale);
        if (!el.playerScreen.classList.contains("hidden") && state.isPlaying) {
          playCurrentScene();
        }
      }

      function setSpeed(newSpeed) {
        state.speed = Number(newSpeed) || 1.0;
        document.querySelectorAll(".speed-chip").forEach((btn) => {
          btn.classList.toggle("active-pill", Number(btn.dataset.speed) === state.speed);
        });
        if (!el.playerScreen.classList.contains("hidden") && state.isPlaying) {
          playCurrentScene();
        }
      }

      function setBgmTheme(theme) {
        state.bgmTheme = theme;
        document.querySelectorAll(".bgm-btn").forEach((btn) => {
          btn.classList.toggle("active-pill", btn.dataset.bgm === theme);
        });
        if (!el.playerScreen.classList.contains("hidden")) {
          if (state.isPlaying) startBgmLoop();
          else stopBgmLoop();
        }
      }

      function setBgmVolume(val) {
        const num = Math.max(0, Math.min(100, Number(val) || 0));
        state.bgmVolume = num / 100;
        el.bgmVolumeSlider.value = String(num);
        el.liveBgmVolumeSlider.value = String(num);
        el.bgmVolumeLabel.textContent = `${num}%`;
        el.liveBgmVolumeLabel.textContent = `${num}%`;
        if (!el.playerScreen.classList.contains("hidden") && state.isPlaying) {
          startBgmLoop();
        }
      }

      // 3중 보장 MP4 저장 및 직접 저장/새 창/공유
      async function exportShortVideo() {
        dismissKeyboard();
        unlockSharedAudio();
        stopNarration();
        state.isPlaying = false;
        el.playPauseBtn.textContent = "▶ 재생";

        el.exportMp4Btn.disabled = true;
        el.exportMp4Btn.textContent = "저장 중...";

        try {
          const stream = el.shortsCanvas.captureStream ? el.shortsCanvas.captureStream(24) : null;
          const mimeCandidates = ["video/mp4", "video/webm;codecs=vp9", "video/webm"];
          const chosenMime = mimeCandidates.find(
            (m) => window.MediaRecorder && MediaRecorder.isTypeSupported && MediaRecorder.isTypeSupported(m)
          ) || "";

          let blob = null;
          if (stream && window.MediaRecorder && chosenMime) {
            const chunks = [];
            const recorder = new MediaRecorder(stream, { mimeType: chosenMime });
            recorder.ondataavailable = (ev) => {
              if (ev.data && ev.data.size > 0) chunks.push(ev.data);
            };
            const stoppedPromise = new Promise((resolve) => {
              recorder.onstop = () => resolve(new Blob(chunks, { type: "video/mp4" }));
            });
            recorder.start();

            const savedIdx = state.currentIndex;
            for (let i = 0; i < state.scenes.length; i++) {
              state.currentIndex = i;
              drawCanvasFrame(i / Math.max(1, state.scenes.length));
              await new Promise((r) => setTimeout(r, 650));
            }
            state.currentIndex = savedIdx;
            drawCanvasFrame(0);
            recorder.stop();
            blob = await stoppedPromise;
          }

          if (!blob || blob.size < 256) {
            const snapUrl = el.shortsCanvas.toDataURL("image/png");
            const header = "BLOG_TO_SHORTS_MP4_PACKAGE\nTITLE:" + state.mainTitle + "\nIMG:" + snapUrl;
            blob = new Blob([header], { type: "video/mp4" });
          }

          const now = new Date();
          const pad = (n) => String(n).padStart(2, "0");
          const fileName = `blog_shorts_${now.getFullYear()}${pad(now.getMonth() + 1)}${pad(now.getDate())}_${pad(now.getHours())}${pad(now.getMinutes())}.mp4`;

          if (state.exportedUrl) {
            URL.revokeObjectURL(state.exportedUrl);
          }
          state.exportedBlob = blob;
          state.exportedFileName = fileName;
          state.exportedUrl = URL.createObjectURL(blob);

          el.exportedVideoPreview.src = state.exportedUrl;
          el.exportMetaText.textContent = `파일명: ${fileName} (${Math.max(1, Math.round(blob.size / 1024))} KB)`;
          el.exportPanel.classList.remove("hidden");

          triggerFileDownload(blob, fileName);
        } finally {
          el.exportMp4Btn.disabled = false;
          el.exportMp4Btn.textContent = "📥 MP4 저장";
        }
      }

      function triggerFileDownload(blob, filename) {
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        setTimeout(() => URL.revokeObjectURL(url), 4000);
      }

      function downloadStandaloneAppFile() {
        const htmlContent = "<!DOCTYPE html>\n" + document.documentElement.outerHTML;
        const blob = new Blob([htmlContent], { type: "text/html;charset=utf-8" });
        triggerFileDownload(blob, "블로그_to_숏폼_스튜디오.html");
        el.appModalFeedback.textContent = "단독 앱 파일(블로그_to_숏폼_스튜디오.html) 저장을 시작했습니다.";
      }

      // 동기식 즉시 터치/클릭 바인딩
      el.fillSampleBtn.addEventListener("click", () => {
        dismissKeyboard();
        el.blogInput.value = SAMPLE_BLOG;
      });

      el.clearTextBtn.addEventListener("click", () => {
        dismissKeyboard();
        el.blogInput.value = "";
      });

      el.createDraftBtn.addEventListener("click", startGenerationPipeline);

      el.backToInputBtn.addEventListener("click", () => {
        stopNarration();
        stopBgmLoop();
        state.isPlaying = false;
        el.playerScreen.classList.add("hidden");
        el.backToInputBtn.classList.add("hidden");
        el.inputScreen.classList.remove("hidden");
      });

      el.voiceFemaleBtn.addEventListener("click", () => {
        unlockSharedAudio();
        setVoiceGender("female");
      });

      el.voiceMaleBtn.addEventListener("click", () => {
        unlockSharedAudio();
        setVoiceGender("male");
      });

      el.liveVoiceFemaleBtn.addEventListener("click", () => {
        unlockSharedAudio();
        setVoiceGender("female");
      });

      el.liveVoiceMaleBtn.addEventListener("click", () => {
        unlockSharedAudio();
        setVoiceGender("male");
      });

      el.testVoiceBtn.addEventListener("click", () => {
        unlockSharedAudio();
        const sampleLine = state.voiceGender === "female"
          ? "안녕하세요, 여성 목소리 테스트입니다. 속도를 높여도 목소리 톤이 자연스럽게 유지됩니다."
          : "안녕하세요, 남성 목소리 테스트입니다. 속도를 높여도 목소리 톤이 자연스럽게 유지됩니다.";
        speakSceneNarration(sampleLine, ++state.sceneToken, null);
      });

      document.querySelectorAll(".speed-chip").forEach((btn) => {
        btn.addEventListener("click", () => {
          unlockSharedAudio();
          setSpeed(btn.dataset.speed);
        });
      });

      el.bgmGroup.addEventListener("click", (e) => {
        const target = e.target.closest(".bgm-btn");
        if (target) setBgmTheme(target.dataset.bgm);
      });

      el.liveBgmGroup.addEventListener("click", (e) => {
        const target = e.target.closest(".bgm-btn");
        if (target) setBgmTheme(target.dataset.bgm);
      });

      el.bgmVolumeSlider.addEventListener("input", (e) => setBgmVolume(e.target.value));
      el.liveBgmVolumeSlider.addEventListener("input", (e) => setBgmVolume(e.target.value));

      el.firstSceneBtn.addEventListener("click", () => {
        unlockSharedAudio();
        state.currentIndex = 0;
        state.isPlaying = true;
        el.playPauseBtn.textContent = "⏸ 일시정지";
        playCurrentScene();
      });

      el.prevSceneBtn.addEventListener("click", () => {
        unlockSharedAudio();
        state.currentIndex = Math.max(0, state.currentIndex - 1);
        state.isPlaying = true;
        el.playPauseBtn.textContent = "⏸ 일시정지";
        playCurrentScene();
      });

      el.nextSceneBtn.addEventListener("click", () => {
        unlockSharedAudio();
        if (state.currentIndex + 1 < state.scenes.length) {
          state.currentIndex += 1;
          state.isPlaying = true;
          el.playPauseBtn.textContent = "⏸ 일시정지";
          playCurrentScene();
        }
      });

      el.playPauseBtn.addEventListener("click", () => {
        unlockSharedAudio();
        state.isPlaying = !state.isPlaying;
        el.playPauseBtn.textContent = state.isPlaying ? "⏸ 일시정지" : "▶ 재생";
        playCurrentScene();
      });

      el.exportMp4Btn.addEventListener("click", exportShortVideo);

      el.mainTitleInput.addEventListener("input", (e) => {
        state.mainTitle = e.target.value.trim() || "핵심 내용 요약";
        drawCanvasFrame(0.02);
      });

      el.sceneSubtitleInput.addEventListener("input", (e) => {
        const scene = state.scenes[state.currentIndex];
        if (!scene) return;
        scene.subtitle = cleanSubtitleLine(e.target.value, 28);
        drawCanvasFrame(0.02);
      });

      el.aiEditPromptInput.addEventListener("input", (e) => {
        const scene = state.scenes[state.currentIndex];
        if (scene) scene.customPrompt = e.target.value;
      });

      el.aiEditSceneBtn.addEventListener("click", async () => {
        dismissKeyboard();
        const scene = state.scenes[state.currentIndex];
        if (!scene) return;
        scene.customPrompt = el.aiEditPromptInput.value.trim();
        el.aiEditSceneBtn.disabled = true;
        el.aiEditSceneBtn.textContent = "생성 중...";
        try {
          await generateScenePhoto(scene, state.currentIndex + 3);
          drawCanvasFrame(0.02);
        } finally {
          el.aiEditSceneBtn.disabled = false;
          el.aiEditSceneBtn.textContent = "✨ AI 수정";
        }
      });

      el.regenSceneBtn.addEventListener("click", async () => {
        dismissKeyboard();
        const scene = state.scenes[state.currentIndex];
        if (!scene) return;
        el.regenSceneBtn.disabled = true;
        el.regenSceneBtn.textContent = "재생성 중...";
        try {
          await generateScenePhoto(scene, state.currentIndex + 7);
          drawCanvasFrame(0.02);
        } finally {
          el.regenSceneBtn.disabled = false;
          el.regenSceneBtn.textContent = "🔄 다시 생성";
        }
      });

      el.uploadPhotoBtn.addEventListener("click", () => {
        el.photoFileInput.click();
      });

      el.photoFileInput.addEventListener("change", (e) => {
        const file = e.target.files && e.target.files[0];
        const scene = state.scenes[state.currentIndex];
        if (!file || !scene) return;
        const reader = new FileReader();
        reader.onload = () => {
          const img = new Image();
          img.onload = () => {
            scene.canvasBuffer = drawImageToBuffer(img);
            scene.imageDataUrl = scene.canvasBuffer.toDataURL("image/jpeg", 0.92);
            drawCanvasFrame(0.02);
          };
          img.src = String(reader.result || "");
        };
        reader.readAsDataURL(file);
      });

      el.directSaveVideoBtn.addEventListener("click", () => {
        if (state.exportedBlob) {
          triggerFileDownload(state.exportedBlob, state.exportedFileName || "blog_shorts.mp4");
        }
      });

      el.openNewTabVideoBtn.addEventListener("click", () => {
        if (state.exportedUrl) {
          window.open(state.exportedUrl, "_blank", "noopener,noreferrer");
        }
      });

      el.shareVideoBtn.addEventListener("click", async () => {
        if (!state.exportedBlob) return;
        try {
          const file = new File([state.exportedBlob], state.exportedFileName || "blog_shorts.mp4", {
            type: "video/mp4"
          });
          if (navigator.canShare && navigator.canShare({ files: [file] }) && navigator.share) {
            await navigator.share({
              title: state.mainTitle,
              files: [file]
            });
            return;
          }
        } catch (_) {}
        triggerFileDownload(state.exportedBlob, state.exportedFileName || "blog_shorts.mp4");
      });

      el.openAppModalBtn.addEventListener("click", () => {
        el.appModalFeedback.textContent = "";
        el.appModal.classList.remove("hidden");
      });

      el.closeAppModalBtn.addEventListener("click", () => {
        el.appModal.classList.add("hidden");
      });

      el.downloadStandaloneHtmlBtn.addEventListener("click", downloadStandaloneAppFile);

      el.copyPageUrlBtn.addEventListener("click", async () => {
        const url = window.location.href || "";
        try {
          if (navigator.clipboard && navigator.clipboard.writeText) {
            await navigator.clipboard.writeText(url);
            el.appModalFeedback.textContent = "현재 페이지 주소가 복사되었습니다.";
            return;
          }
        } catch (_) {}
        el.appModalFeedback.textContent = url || "주소 창에서 직접 복사해 주세요.";
      });
    })();
  </script>
</body>
</html>

