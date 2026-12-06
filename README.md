<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>小小探險家｜AI 六步自主學習循環系統（3輪大滿貫版）</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Chart.js CDN（成長儀表板圖表） -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <!-- Google Fonts：圓體可愛童趣字型 -->
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700;900&family=Zen+Maru+Gothic:wght@500;700;900&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Zen Maru Gothic', 'Noto Sans TC', sans-serif;
      background-color: #FFFDF5;
      background-image:
        radial-gradient(#FDE68A 1.5px, transparent 1.5px),
        radial-gradient(#BFDBFE 1.5px, #FFFDF5 1.5px);
      background-size: 30px 30px;
      background-position: 0 0, 15px 15px;
      color: #1E293B;
    }
    /* Ｑ彈立體按鈕 */
    .kid-btn {
      transition: transform 0.14s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.14s ease, background-color 0.15s ease;
    }
    .kid-btn:hover { transform: translateY(-2px); }
    .kid-btn:active { transform: scale(0.96) translateY(1px); }
    .border-3 { border-width: 3px; }
    .no-hl .hl-term { background-color: transparent !important; padding: 0 !important; font-weight: 500 !important; }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .cute-float { animation: cuteFloat 2.8s ease-in-out infinite; }
    @keyframes cuteFloat {
      0%, 100% { transform: translateY(0) rotate(-3deg); }
      50% { transform: translateY(-5px) rotate(3deg); }
    }
    .svg-hotspot { cursor: pointer; transition: filter 0.16s ease, transform 0.16s ease; }
    .svg-hotspot:hover { filter: drop-shadow(0 5px 10px rgba(245, 158, 11, 0.55)); }

    .pulse-mic { animation: pulseMic 1s infinite; }
    @keyframes pulseMic {
      0%, 100% { box-shadow: 0 0 0 0 rgba(244, 63, 94, 0.7); }
      50% { box-shadow: 0 0 0 12px rgba(244, 63, 94, 0); }
    }
    /* 結業典禮彩帶動畫 */
    .confetti-piece {
      position: fixed;
      width: 11px;
      height: 15px;
      top: -20px;
      z-index: 60;
      pointer-events: none;
      animation: confettiFall 2.9s linear forwards;
    }
    @keyframes confettiFall {
      to { transform: translateY(105vh) rotate(720deg); opacity: 0; }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- ==================== 頂部導覽列與遊戲化 XP 狀態列 ==================== -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b-4 border-amber-300 shadow-sm">
    <div class="max-w-6xl mx-auto px-3 sm:px-5 py-2.5 flex flex-wrap items-center justify-between gap-2.5">
      <!-- 吉祥物與 XP 等級徽章 -->
      <div class="flex items-center gap-2.5">
        <div class="cute-float w-11 h-11 rounded-2xl bg-gradient-to-br from-rose-400 via-orange-400 to-amber-400 text-white flex items-center justify-center text-2xl shadow-md border-2 border-white">
          🦊
        </div>
        <div>
          <div class="flex flex-wrap items-center gap-1.5">
            <h1 class="text-base sm:text-lg font-black text-slate-800 tracking-tight">小小探險家・AI 六步自主學習</h1>
            <span id="header-xp-badge" class="px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-900 border border-amber-300 text-[11px] font-black">⚡ 0 XP｜🌱 見習探險家</span>
          </div>
          <p class="text-[11px] font-bold text-slate-500">六上自然〈發現大地的奧祕〉｜三輪大滿貫制・每輪題目隨機不重複</p>
        </div>
      </div>

      <!-- 主導覽與 4 種 AI 學習模式快速切換 -->
      <nav class="flex flex-wrap items-center gap-1.5 bg-amber-50/90 p-1.5 rounded-2xl border-2 border-amber-200">
        <button onclick="switchMainTab('learn')" id="tab-btn-learn"
          class="kid-btn px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black bg-gradient-to-r from-rose-500 to-orange-400 text-white shadow">
          🎒 六步循環
        </button>

        <!-- 四種 AI 學習模式切換選單 -->
        <div class="relative flex items-center">
          <select id="nav-mode-select" onchange="handleNavModeChange(this.value)"
            aria-label="選擇四種 AI 學習模式"
            class="kid-btn appearance-none cursor-pointer pl-3 pr-7 py-1.5 rounded-xl text-xs font-black bg-sky-100 hover:bg-sky-200 text-sky-900 border-2 border-sky-300 focus:outline-none">
            <option value="M1">📖 模式1：文字精讀＋AI教練</option>
            <option value="M2">🖼️ 模式2：互動圖鑑＋AI導覽</option>
            <option value="M3">🎮 模式3：互動實驗網頁</option>
            <option value="M4">🔬 模式4：實體動手實驗</option>
          </select>
          <span class="pointer-events-none absolute right-2 text-sky-700 text-[10px] font-black">▼</span>
        </div>

        <button onclick="switchMainTab('dashboard')" id="tab-btn-dashboard"
          class="kid-btn px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black text-slate-700 hover:bg-amber-100">
          🏆 成長紀錄
        </button>

        <button onclick="openCloudSettingsModal()"
          class="kid-btn px-2.5 py-1.5 rounded-xl text-xs font-black bg-emerald-100 hover:bg-emerald-200 text-emerald-900 border border-emerald-300"
          title="設定與測試 Google 試算表連線">
          ☁️ 連線
        </button>
      </nav>
    </div>
  </header>

  <!-- ==================== 主系統容器 ==================== -->
  <main class="flex-1 max-w-5xl w-full mx-auto px-3 sm:px-4 py-5">

    <!-- 分頁 1：六步循環探險主畫面 -->
    <section id="view-learn" class="space-y-4 fade-in">
      <div id="step-progress-bar" class="bg-white/95 rounded-3xl border-2 border-amber-200 p-3 sm:p-4 shadow-sm overflow-x-auto"></div>
      <div id="step-content"></div>
    </section>

    <!-- 分頁 2：成長儀表板 -->
    <section id="view-dashboard" class="hidden space-y-5 fade-in">
      <div class="flex flex-wrap items-center justify-between gap-3 bg-gradient-to-r from-rose-50 via-amber-50 to-sky-50 p-5 rounded-3xl border-2 border-rose-200 shadow-sm">
        <div class="flex items-center gap-3">
          <div class="w-12 h-12 rounded-2xl bg-white border-2 border-amber-300 flex items-center justify-center text-2xl shadow-sm">🏆</div>
          <div>
            <h2 class="text-xl font-black text-slate-800">我的自主學習成長手帳</h2>
            <p class="text-xs sm:text-sm font-bold text-rose-600">雲端工作表：AI六步自主學習紀錄｜記錄 3 輪成長軌跡</p>
          </div>
        </div>
        <div class="flex flex-wrap gap-2">
          <button onclick="openCloudSettingsModal()" class="kid-btn px-3.5 py-2 bg-amber-500 text-white rounded-xl text-xs font-black shadow">⚙️ 設定雲端網址</button>
          <button onclick="pullFromGoogleSheets()" class="kid-btn px-3.5 py-2 bg-emerald-500 text-white rounded-xl text-xs font-black shadow">☁️ 同步雲端成績</button>
          <button onclick="exportCSV()" class="kid-btn px-3.5 py-2 bg-sky-500 text-white rounded-xl text-xs font-black shadow">📥 匯出 CSV</button>
        </div>
      </div>

      <div id="dashboard-stats" class="grid grid-cols-2 lg:grid-cols-4 gap-3"></div>

      <div class="bg-white p-5 rounded-3xl border-2 border-sky-200 shadow-sm space-y-3">
        <h3 class="text-base sm:text-lg font-black text-slate-800">📊 歷次探險成績比較（基礎題 vs 變化題 vs 總分）</h3>
        <div class="relative h-64 w-full"><canvas id="modeChart"></canvas></div>
      </div>

      <div class="bg-white p-5 rounded-3xl border-2 border-amber-200 shadow-sm space-y-3">
        <h3 class="text-base sm:text-lg font-black text-slate-800">📋 歷次六步循環紀錄</h3>
        <div id="dashboard-table" class="overflow-x-auto"></div>
      </div>
    </section>
  </main>

  <!-- ==================== 通用彈窗（取代 alert/confirm） ==================== -->
  <div id="modal-overlay" class="hidden fixed inset-0 z-50 bg-slate-900/55 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl border-4 border-amber-300 max-w-2xl w-full max-h-[88vh] overflow-y-auto p-5 sm:p-6 shadow-2xl space-y-4 fade-in">
      <div class="flex items-center justify-between gap-2 border-b-2 border-amber-100 pb-3">
        <h3 id="modal-title" class="text-lg font-black text-slate-800">提示訊息</h3>
        <button onclick="closeModal()" class="w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 font-black text-slate-600">✕</button>
      </div>
      <div id="modal-body" class="space-y-4"></div>
    </div>
  </div>

  <!-- ==================== 浮動 Toast 提示 ==================== -->
  <div id="toast-box" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 pointer-events-none transition-all duration-300 opacity-0 translate-y-4">
    <div id="toast-msg" class="px-5 py-3 rounded-2xl shadow-xl font-black text-sm text-white bg-slate-800"></div>
  </div>

  <!-- ==================== 完整 JavaScript 邏輯 ==================== -->
  <script>
    // =========================================================================
    // 1. 系統常數設定（3輪上限、外部實驗網頁、目標 Google 試算表與工作表名稱）
    // =========================================================================
    const MAX_CYCLES = 3; // 做到第 3 輪完成後中止，進入結業頒獎典禮
    const EXTERNAL_GAME_URL = 'https://smallfishmoney.github.io/ecosystem/5.html';
    const DEFAULT_PADLET_ARCADE_URL = 'https://padlet.com/arcade';
    const TARGET_SPREADSHEET_ID = '1TVCEB7pTeImRIqmklOdjHFRuEN-6Li_LkjmBOXgQ0eE';
    const TARGET_SHEET_NAME = 'AI六步自主學習紀錄';
    const DEFAULT_SHEETS_WEBAPP_URL = 'https://script.google.com/macros/s/AKfycbwsoc92S8EVmv-Rk-vWrcGtjLYuyV61eLblLcpHSu41N5fykb_Pv4ZumYu9G4W4xkDBTA/exec';
    const DEFAULT_GEMINI_API_KEY = 'AQ.Ab8RN6Iy7f68w7-cpI0fgqkzuZ21FgqqBHTtLTRFIDvVsZ08xw';

    const STORAGE_KEYS = {
      RECORDS: 'kid_ai_6step_records_v3',
      SETTINGS: 'kid_ai_6step_settings_v3'
    };

    let settings = loadSettings();
    let records = loadRecords();
    let modeChartInstance = null;
    let toastTimer = null;

    function loadSettings() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.SETTINGS);
        const p = raw ? JSON.parse(raw) : {};
        return {
          studentName: p.studentName || '探險小隊長',
          webappUrl: p.webappUrl || DEFAULT_SHEETS_WEBAPP_URL,
          padletUrl: p.padletUrl || DEFAULT_PADLET_ARCADE_URL,
          xp: Number(p.xp || 0)
        };
      } catch (e) {
        return { studentName: '探險小隊長', webappUrl: DEFAULT_SHEETS_WEBAPP_URL, padletUrl: DEFAULT_PADLET_ARCADE_URL, xp: 0 };
      }
    }

    function saveSettings() {
      try { localStorage.setItem(STORAGE_KEYS.SETTINGS, JSON.stringify(settings)); } catch (e) {}
      updateHeaderXP();
    }

    function loadRecords() {
      try { return JSON.parse(localStorage.getItem(STORAGE_KEYS.RECORDS) || '[]'); } catch (e) { return []; }
    }

    function persistRecords() {
      try { localStorage.setItem(STORAGE_KEYS.RECORDS, JSON.stringify(records)); } catch (e) {}
    }

    // =========================================================================
    // 2. 遊戲化音效（Web Audio API 輕快音效）與 XP 經驗值系統
    // =========================================================================
    function playCheerTone(type = 'xp') {
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        const ctx = new AudioCtx();
        const now = ctx.currentTime;
        const notes = type === 'win' ? [523.25, 659.25, 783.99, 1046.5] : [587.33, 880];
        notes.forEach((freq, i) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(freq, now + i * 0.11);
          gain.gain.setValueAtTime(0.08, now + i * 0.11);
          gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.11 + 0.25);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now + i * 0.11);
          osc.stop(now + i * 0.11 + 0.26);
        });
      } catch (e) {}
    }

    function addXP(points, reason) {
      settings.xp = (settings.xp || 0) + points;
      saveSettings();
      playCheerTone('xp');
      if (reason) showToast(`⚡ +${points} XP！${reason}`, 'success');
    }

    function getRankTitle(xp) {
      if (xp >= 300) return '👑 大地科學大師';
      if (xp >= 180) return '🚀 資深自然探險家';
      if (xp >= 80)  return '🧭 進階探索員';
      return '🌱 見習探險家';
    }

    function updateHeaderXP() {
      const el = document.getElementById('header-xp-badge');
      if (el) el.textContent = `⚡ ${settings.xp} XP｜${getRankTitle(settings.xp)}`;
    }

    // =========================================================================
    // 3. 6 步驟專屬主題視覺與 4 種 AI 學習模式鮮明定義
    // =========================================================================
    const CYCLE_STEPS = [
      { num: 1, title: '目標規劃', question: '我想學什麼？', icon: '🎯', role: '📋 任務簡報室', cardCls: 'bg-amber-50/45 border-amber-400 shadow-[0_8px_0_#FDE68A]' },
      { num: 2, title: '理解拆解', question: '用4種模式探索', icon: '🔍', role: '🧭 多元探索館', cardCls: 'bg-white border-sky-400 shadow-[0_8px_0_#BAE6FD]' },
      { num: 3, title: '主動輸出', question: '蓋書用自己話說', icon: '🗣️', role: '🎙️ 小老師廣播室', cardCls: 'bg-violet-50/45 border-violet-400 shadow-[0_8px_0_#DDD6FE]' },
      { num: 4, title: '練習驗證', question: '隨機是非+選擇', icon: '📝', role: '⚔️ 隨機抽題競技場', cardCls: 'bg-sky-50/45 border-blue-400 shadow-[0_8px_0_#BFDBFE]' },
      { num: 5, title: '錯題診斷', question: '找第一個出錯點', icon: '🕵️', role: '🔎 福爾摩斯偵探社', cardCls: 'bg-orange-50/45 border-orange-400 shadow-[0_8px_0_#FED7AA]' },
      { num: 6, title: '反思調整', question: '自評與結業頒獎', icon: '🌱', role: '🏆 成長頒獎台', cardCls: 'bg-emerald-50/45 border-emerald-400 shadow-[0_8px_0_#A7F3D0]' }
    ];

    const LEARNING_MODES = {
      M1: {
        id: 'M1', name: '📖 模式1：文字精讀＋AI教練', shortName: '📖 文字精讀',
        tag: '紅棕色閱讀書房', color: 'rose',
        diff: '像讀故事書！可切換螢光筆重點，反白不懂的字句直接問 AI 教練。'
      },
      M2: {
        id: 'M2', name: '🖼️ 模式2：互動圖鑑＋AI導覽', shortName: '🖼️ 互動圖鑑',
        tag: '深青色視覺博物館', color: 'teal',
        diff: '4 個單元都有專屬彩色互動 SVG 圖解！點擊圖片熱點放大看原理＋語音導覽。'
      },
      M3: {
        id: 'M3', name: '🎮 模式3：互動實驗網頁（雙遊戲實驗室）', shortName: '🎮 實驗網頁',
        tag: '霓虹紫電玩實驗室', color: 'violet',
        diff: '內嵌並支援全螢幕開啟「1. 網頁遊戲（ecosystem/5.html）」與「2. Padlet Arcade 實驗網頁」，邊玩邊拿 XP！'
      },
      M4: {
        id: 'M4', name: '🔬 模式4：實體動手實驗', shortName: '🔬 實體實驗',
        tag: '翠綠色實驗紀錄單', color: 'emerald',
        diff: '核對真實材料、逐一勾選 1-2-3 實驗步驟進度條，把觀察交給 AI 教授認證！'
      }
    };

    const GOAL_STICKERS = [
      '🌟 抓出 3 個必考重點',
      '🪨 分辨容易搞混的岩石/地形',
      '🧒 能用白話教懂二年級小朋友',
      '🚀 是非＋選擇題挑戰滿分',
      '🕵️ 把錯題徹底訂正破案'
    ];

    // =========================================================================
    // 4. 擴充題庫：完整收錄〈發現大地的奧祕〉是非題＋選擇題（共 80+ 題不重複）
    //    qType: 'tf' (是非題: 0=○ 正確, 1=× 錯誤) | 'mc' (選擇題: 0~3)
    // =========================================================================
    const TOPICS = {
      T1: {
        id: 'T1', weekLabel: '3-1 大地變動與河流', title: 'T1：流水的力量與河道變化', icon: '🏞️',
        summary: '流水具有侵蝕、搬運和堆積三種作用，塑造上游V型谷、中游曲流與鵝卵石、下游三角洲，以及凹岸侵蝕／凸岸堆積。',
        story: `大自然中，風力、流水、地震、火山爆發與人類活動都會改變地表！例如<span class="hl-term bg-amber-100 px-1 rounded font-bold">桃園草漯沙丘是風力堆積</span>，<span class="hl-term bg-sky-100 px-1 rounded font-bold">太魯閣峽谷是流水侵蝕</span>。在河流中：<span class="hl-term bg-rose-100 px-1 rounded font-bold">上游地勢陡峭狹窄、水流湍急，常見V型谷與有稜角巨石</span>；<span class="hl-term bg-emerald-100 px-1 rounded font-bold">中游坡度稍緩、河道變寬，常見圓滑的鵝卵石與曲流</span>；<span class="hl-term bg-amber-100 px-1 rounded font-bold">下游平坦寬廣、水流緩慢，堆積明顯，出海口易形成三角洲</span>。轉彎處因為兩岸水流速度不同，<span class="hl-term bg-rose-100 px-1 rounded font-bold">凹岸水流快、侵蝕強；凸岸水流慢、堆積強</span>！`,
        keyPoints: [
          '流水三大作用：侵蝕、搬運、堆積；陡坡侵蝕較強、溝紋較深、石頭搬較遠',
          '上游：坡陡水急、V型谷、有稜角巨石；中游：圓滑鵝卵石、曲流',
          '下游：平坦寬廣、水流緩慢、堆積細沙，出海口形成三角洲',
          '曲流口訣：「凹岸水流快→侵蝕強；凸岸水流慢→堆積強」'
        ],
        experiment: {
          title: '🧪 陡坡 vs 緩坡流水與彎道實驗',
          materials: ['長條塑膠盒或托盤', '泥沙與大小不同的小石子', '澆花水壺與清水', '書本（墊高製造陡坡/緩坡）'],
          steps: [
            '先墊 1 本書（緩坡）倒水，觀察溝紋深淺與小石頭移動距離。',
            '改墊 3 本書（陡坡）倒等量水，比較陡坡是否溝紋更深、石頭搬得更遠。',
            '挖一條彎曲小河道倒水，觀察外側（凹岸）是否被沖深、內側（凸岸）是否堆積泥沙。'
          ],
          promptChips: ['陡坡的侵蝕力比較強，溝紋更深、小石頭被沖得更遠！', '轉彎外側（凹岸）水流較快，河岸被沖刷侵蝕了！', '低處水流變慢後，細沙都堆積在一起像三角洲！']
        },
        detectiveCase: {
          question: '河流轉彎處，哪一側水流較快、侵蝕作用較強？',
          wrongStudentWork: '我覺得是「凸岸」，因為凸出來會被水撞到！',
          firstErrorHint: '想一想坐車急轉彎時，身體會被甩向「外側（凹進去那邊）」！水流也一樣衝向「凹岸」，所以凹岸水急易侵蝕喔！'
        },
        basicPool: [
          { id: 'T1_B1', qType: 'tf', q: '【是非題】風力可以搬運沙子，並使地表樣貌改變。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '風力、流水、地震、火山都能改變地表', firstErrorHint: '桃園草漯沙丘就是風力搬運堆積沙子改變地表的例子喔！', explain: '風力能搬運與堆積沙子，例如桃園草漯沙丘。' },
          { id: 'T1_B2', qType: 'tf', q: '【是非題】只有自然力量會改變地表，人類活動不會改變地表。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '開採石灰岩、築路開墾都是人類改變地表', firstErrorHint: '想想看人類開採石灰岩形成平臺、蓋水庫，是不是也改變了地表？', explain: '人類活動（如開採石灰岩形成平臺）也會改變地表，故為錯誤。' },
          { id: 'T1_B3', qType: 'tf', q: '【是非題】流水只能侵蝕地表，不能搬運或堆積泥沙。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '流水三作用：侵蝕、搬運、堆積', firstErrorHint: '流水有三大本領：侵蝕、搬運、堆積，缺一不可喔！', explain: '流水同時具有侵蝕、搬運與堆積三種作用。' },
          { id: 'T1_B4', qType: 'tf', q: '【是非題】河流上游的水流通常比下游緩慢。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '上游坡度陡→水流湍急；下游平坦→水流緩慢', firstErrorHint: '滑梯越陡滑越快！上游坡度最陡，水流應該是湍急還是緩慢呢？', explain: '河流上游坡度陡峭，水流比下游湍急得多。' },
          { id: 'T1_B5', qType: 'tf', q: '【是非題】河流上游常形成V型谷。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '上游向下侵蝕強→形成V型谷', firstErrorHint: '上游水流急、向下切蝕力強，所以河谷常呈V字形喔！', explain: '上游坡陡水急、侵蝕明顯，常形成V型谷。' },
          { id: 'T1_B6', qType: 'tf', q: '【是非題】河流下游的水流一定比上游湍急。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '下游地勢平坦寬廣→水流緩慢', firstErrorHint: '下游地勢平坦、河道寬廣，水流速度比上游緩慢許多喔！', explain: '河流下游水流通常較緩慢，不會比上游湍急。' },
          { id: 'T1_B7', qType: 'mc', q: '【選擇題】桃園草漯沙丘主要是受到哪一種力量影響形成？', options: ['風力', '地震', '火山爆發', '人類開採'], ans: 0, method: '沙丘＝風力搬運堆積', firstErrorHint: '沙丘是大量細沙被「風」吹送堆積而成的喔！', explain: '桃園草漯沙丘是風力搬運與堆積沙子形成的。' },
          { id: 'T1_B8', qType: 'mc', q: '【選擇題】太魯閣峽谷主要是由哪一種作用形成？', options: ['風力堆積', '流水侵蝕', '火山噴發', '海浪堆積'], ans: 1, method: '峽谷＝溪水長期向下切割侵蝕', firstErrorHint: '太魯閣有立霧溪日夜切割大理岩壁，屬於「流水侵蝕」！', explain: '太魯閣峽谷是流水長期侵蝕切穿岩層形成的。' },
          { id: 'T1_B9', qType: 'mc', q: '【選擇題】河流上游常見的石塊有什麼特徵？', options: ['圓滑細小', '有稜角的巨大石塊', '完全透明', '只有泥土'], ans: 1, method: '上游石頭剛崩落還沒磨圓→大且有稜角', firstErrorHint: '石頭要滾到中游才會磨成圓滑鵝卵石，上游剛崩落還很大又有稜角喔！', explain: '上游常見有稜角的巨大石塊。' },
          { id: 'T1_B10', qType: 'mc', q: '【選擇題】河流中游常見哪一種石頭？', options: ['巨大尖銳岩塊', '圓滑的鵝卵石', '冰塊', '人工磚塊'], ans: 1, method: '中游滾動碰撞磨圓→鵝卵石', firstErrorHint: '石頭從上游滾到中游，稜角都被磨掉了，會變成什麼石？', explain: '中游石塊經搬運碰撞磨圓，常見圓滑的鵝卵石。' },
          { id: 'T1_B11', qType: 'mc', q: '【選擇題】河流出海口的泥沙堆積可能形成什麼？', options: ['V型谷', '三角洲', '海蝕洞', '火山錐'], ans: 1, method: '出海口水流變慢、泥沙堆積→三角洲', firstErrorHint: 'V型谷在上游，出海口大片泥沙堆積會形成三角形的「三角洲」喔！', explain: '河流出海口水流減緩，泥沙堆積常形成三角洲。' },
          { id: 'T1_B12', qType: 'mc', q: '【選擇題】下列哪一項不是教材列出的地表變動因素？', options: ['風', '流水', '地震', '月亮形狀'], ans: 3, method: '排除法：月亮形狀不會直接改變地表', firstErrorHint: '風、流水、地震都會改變地表，只有「月亮形狀」不是喔！', explain: '月亮形狀不是地表變動因素。' }
        ],
        variantPool: [
          { id: 'T1_V1', qType: 'tf', q: '【是非題】河流中游完全沒有侵蝕作用。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '上中下游都有三作用，只是強弱不同', firstErrorHint: '注意「完全沒有」這四個字！中游只是搬運最明顯，仍然有侵蝕和堆積喔！', explain: '河流各段同時存在侵蝕、搬運、堆積，中游並非完全沒有侵蝕。' },
          { id: 'T1_V2', qType: 'tf', q: '【是非題】凹岸因泥沙堆積而逐漸向河道突出。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '凹岸侵蝕、凸岸堆積', firstErrorHint: '把凹岸和凸岸搞反啦！堆積泥沙向河道突出的是「凸岸」喔！', explain: '凹岸水流快、侵蝕強；堆積泥沙突出的是凸岸。' },
          { id: 'T1_V3', qType: 'tf', q: '【是非題】在土堆坡度實驗中，緩坡容易形成比陡坡更深的溝紋。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '陡坡水流快→侵蝕強→溝紋較深', firstErrorHint: '坡度越陡水流越沖、侵蝕越強，所以是「陡坡」溝紋比較深！', explain: '陡坡流速快、侵蝕強，形成的溝紋比緩坡深。' },
          { id: 'T1_V4', qType: 'tf', q: '【是非題】緩坡上的泥沙通常堆積在較遠處。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '緩坡水流慢→搬運力弱→堆積在較近處', firstErrorHint: '緩坡水流不夠急，泥沙走不遠就停下來，所以堆積在「較近處」喔！', explain: '緩坡水流較慢，泥沙通常堆積在較近處。' },
          { id: 'T1_V5', qType: 'mc', q: '【選擇題】開採石灰岩形成平臺，屬於哪一種改變地表的因素？', options: ['風', '流水', '地震', '人類活動'], ans: 3, method: '開採礦石＝人類活動', firstErrorHint: '「開採」是人類用機具挖山採石的行為喔！', explain: '開採石灰岩形成平臺屬於人類活動改變地表。' },
          { id: 'T1_V6', qType: 'mc', q: '【選擇題】曲流形成的原因主要是什麼？', options: ['兩岸水流速度不同', '河水完全靜止', '風向每天改變', '岩石全部融化'], ans: 0, method: '兩岸流速不同→凹岸侵蝕、凸岸堆積', firstErrorHint: '河道越彎，外側水越快、內側水越慢，就是因為「兩岸水流速度不同」！', explain: '兩岸水流速度不同造成一側侵蝕、一側堆積，形成曲流。' },
          { id: 'T1_V7', qType: 'mc', q: '【選擇題】河流凹岸主要是哪一種作用較強？', options: ['堆積', '侵蝕', '蒸發', '凝固'], ans: 1, method: '口訣：凹岸侵蝕、凸岸堆積', firstErrorHint: '凹岸水流衝擊力強，會把河岸泥土沖走（侵蝕）喔！', explain: '凹岸水流較快，侵蝕作用較強。' },
          { id: 'T1_V8', qType: 'mc', q: '【選擇題】土堆坡度實驗中，陡坡上的小石頭通常被搬運得如何？', options: ['較遠', '較近', '不會移動', '向上移動'], ans: 0, method: '陡坡流速快→搬運力量大→搬得較遠', firstErrorHint: '陡坡水流衝力大，能把小石頭一路沖到比較遠的地方！', explain: '陡坡水流速度較快，小石頭與泥沙通常被搬運得較遠。' },
          { id: 'T1_V9', qType: 'mc', q: '【選擇題】村長想在彎曲河道旁蓋小涼亭，比較適合蓋在凹岸還是凸岸？', options: ['凹岸，水深好看魚', '凸岸，水流較慢以堆積為主較不易掏空', '凹岸，完全沒水流', '兩邊都會立刻消失'], ans: 1, method: '生活應用：避開凹岸侵蝕掏空地基', firstErrorHint: '凹岸容易被急流掏空地基，所以要選水流較慢、較安全的凸岸！', explain: '凸岸水流慢且泥沙堆積，較不易被掏空。' }
        ]
      },

      T2: {
        id: 'T2', weekLabel: '3-1 海岸地形與 3-3 地景保育', title: 'T2：海岸地形與地景保育', icon: '🏖️',
        summary: '海浪拍打形成海蝕地形（蘭嶼情人洞、七美海蝕平臺、象鼻岩）與海積地形（福隆沙灘、金樽陸連島、新浮崙汕），並透過保育區守護地景。',
        story: `臺灣四面環海，海浪日夜拍打塑造出迷人的海岸！<span class="hl-term bg-sky-100 px-1 rounded font-bold">海浪不斷沖蝕岩石形成「海蝕地形」</span>，例如<span class="hl-term bg-amber-100 px-1 rounded font-bold">蘭嶼情人洞、澎湖七美海蝕平臺、瑞芳象鼻岩海蝕拱門</span>；而被侵蝕的泥沙經海水搬運到平緩海岸累積，則形成<span class="hl-term bg-emerald-100 px-1 rounded font-bold">「海積地形」</span>，如<span class="hl-term bg-amber-100 px-1 rounded font-bold">福隆海水浴場沙灘、臺東金樽陸連島、臺南新浮崙汕</span>。澎湖群島的形成更與<span class="hl-term bg-rose-100 px-1 rounded font-bold">火山活動</span>有關！為了守護珍貴地形，臺灣設立了<span class="hl-term bg-violet-100 px-1 rounded font-bold">國家公園、自然保留區與地質公園</span>來推動地景保育。`,
        keyPoints: [
          '海蝕地形（海水侵蝕）：蘭嶼情人洞、澎湖七美海蝕平臺、瑞芳象鼻岩海蝕拱門',
          '海積地形（泥沙搬運堆積）：福隆沙灘、金樽陸連島、臺南新浮崙汕',
          '澎湖群島的形成與火山爆發活動有關',
          '地景保育區包含：國家公園、自然保留區、地質公園，目的是認識、理解並保護環境'
        ],
        experiment: {
          title: '🧪 海岸波浪堆積與防風林擋沙實驗',
          materials: ['淺盤或塑膠盒', '乾細沙與小石塊', '小樹枝或吸管（代表防風林）', '扇子或小板子（製造風浪）'],
          steps: [
            '在淺盤一端堆出小沙灘，先不插防風林，用扇子輕輕搧風觀察飛沙。',
            '在沙灘後方插一排小樹枝當防風林，再用相同力氣搧風比較沙子移動量。',
            '在另一側加水輕推製造小海浪，觀察泥沙如何被海浪帶走與重新堆積。'
          ],
          promptChips: ['插上防風林後，沙子明顯被擋住不容易亂飛！', '海浪不斷拍打會把岩石挖空成海蝕地形，把細沙堆成海積沙灘！', '特殊海岸地形需要設立地質公園和國家公園來保護！']
        },
        detectiveCase: {
          question: '瑞芳象鼻岩海蝕拱門和福隆沙灘分別屬於哪種海岸地形？',
          wrongStudentWork: '象鼻岩是海積地形，因為石頭堆成大象的樣子！',
          firstErrorHint: '看到「海蝕拱門」的洞穴是被海浪長年「挖空侵蝕」出來的，所以是海蝕地形；平緩細沙鋪成的福隆沙灘才是海積地形喔！'
        },
        basicPool: [
          { id: 'T2_B1', qType: 'tf', q: '【是非題】澎湖群島的形成與火山活動有關。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '澎湖玄武岩＝火山活動', firstErrorHint: '澎湖有著名的玄武岩柱，是古代火山岩漿流出冷卻形成的喔！', explain: '澎湖群島的形成與火山活動有關。' },
          { id: 'T2_B2', qType: 'tf', q: '【是非題】海浪長期拍打海岸，可能造成海岸侵蝕。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '海浪拍打岩石→海岸侵蝕', firstErrorHint: '海浪力量非常大，日夜拍打會侵蝕海岸岩石！', explain: '海浪長期拍打會造成海岸侵蝕。' },
          { id: 'T2_B3', qType: 'tf', q: '【是非題】海蝕地形是海水搬運泥沙後堆積形成的。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '海蝕＝侵蝕；海積＝堆積', firstErrorHint: '看字面線索：「海蝕」是侵蝕，「堆積」形成的叫「海積地形」喔！', explain: '海水搬運泥沙堆積形成的是海積地形，非海蝕地形。' },
          { id: 'T2_B4', qType: 'tf', q: '【是非題】蘭嶼情人洞是教材列出的海蝕地形例子。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '海蝕洞（情人洞）＝海蝕地形', firstErrorHint: '岩石被海浪挖出大洞，就是標準的海蝕地形！', explain: '蘭嶼情人洞屬於海蝕地形。' },
          { id: 'T2_B5', qType: 'tf', q: '【是非題】福隆海水浴場沙灘是教材列出的海積地形例子。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '沙灘＝細沙堆積＝海積地形', firstErrorHint: '金色細沙在海邊累積鋪平，就是海積地形喔！', explain: '福隆沙灘是海水堆積細沙形成的海積地形。' },
          { id: 'T2_B6', qType: 'tf', q: '【是非題】澎湖七美海蝕平臺屬於海蝕地形。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '海蝕平臺＝海浪侵蝕岩層平台', firstErrorHint: '題目裡就有「海蝕」兩個字，是被海浪侵蝕而成的海蝕地形！', explain: '澎湖七美海蝕平臺屬於海蝕地形。' },
          { id: 'T2_B7', qType: 'mc', q: '【選擇題】澎湖群島的形成與哪一種地表變動因素有關？', options: ['人類活動', '流水', '火山爆發', '乾旱'], ans: 2, method: '澎湖玄武岩島嶼→火山爆發', firstErrorHint: '澎湖有大量火山噴發冷卻的玄武岩喔！', explain: '澎湖群島的形成與火山爆發有關。' },
          { id: 'T2_B8', qType: 'mc', q: '【選擇題】下列哪一個屬於海蝕地形？', options: ['福隆沙灘', '金樽陸連島', '七美海蝕平臺', '新浮崙汕'], ans: 2, method: '海蝕平臺＝海浪侵蝕岩石形成', firstErrorHint: '沙灘、陸連島、沙洲（汕）都是泥沙堆積的，只有「海蝕平臺」是侵蝕！', explain: '七美海蝕平臺屬於海蝕地形。' },
          { id: 'T2_B9', qType: 'mc', q: '【選擇題】下列哪一個屬於海積地形？', options: ['七美海蝕平臺', '蘭嶼情人洞', '福隆海水浴場沙灘', '象鼻岩海蝕拱門'], ans: 2, method: '沙灘＝細沙堆積', firstErrorHint: '平臺、海蝕洞、拱門都是岩石被海浪侵蝕，沙灘才是堆積喔！', explain: '福隆海水浴場沙灘屬於海積地形。' },
          { id: 'T2_B10', qType: 'mc', q: '【選擇題】蘭嶼情人洞屬於哪一種地形？', options: ['海積地形', '海蝕地形', '火山地形', '河流堆積地形'], ans: 1, method: '海蝕洞＝海蝕地形', firstErrorHint: '岩石被海浪長年挖出洞穴，屬於「海蝕地形」喔！', explain: '蘭嶼情人洞屬於海蝕地形。' }
        ],
        variantPool: [
          { id: 'T2_V1', qType: 'tf', q: '【是非題】金樽陸連島屬於教材列出的海積地形例子。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '泥沙堆積把小島與陸地相連→陸連島（海積）', firstErrorHint: '陸連島是海水把泥沙堆積成沙洲，把外海小島連到岸邊，屬於海積地形！', explain: '金樽陸連島是海水堆積泥沙形成的海積地形。' },
          { id: 'T2_V2', qType: 'tf', q: '【是非題】新北市瑞芳區的象鼻岩海蝕拱門是海積地形。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '海蝕拱門＝海蝕地形', firstErrorHint: '題目裡就有提示「海蝕」拱門，是被海浪侵蝕而成的海蝕地形！', explain: '象鼻岩海蝕拱門是海蝕地形，不是海積地形。' },
          { id: 'T2_V3', qType: 'tf', q: '【是非題】海積地形是侵蝕產生的泥沙經海水搬運、堆積形成的。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '泥沙搬運＋堆積＝海積地形', firstErrorHint: '海積地形的細沙就是海浪把別處侵蝕下來的泥沙搬過來堆積而成的！', explain: '海積地形是侵蝕泥沙經海水搬運、堆積形成的。' },
          { id: 'T2_V4', qType: 'mc', q: '【選擇題】海積地形主要如何形成？', options: ['泥沙搬運並堆積', '岩漿快速冷卻', '地震直接形成', '植物根部穿透岩石'], ans: 0, method: '海積＝侵蝕泥沙經海水搬運、堆積', firstErrorHint: '「積」就是把泥沙搬運過來慢慢堆積起來喔！', explain: '海積地形是泥沙經海水搬運並堆積形成的。' },
          { id: 'T2_V5', qType: 'mc', q: '【選擇題】教材中列出的臺南海積地形是哪一個？', options: ['新浮崙汕', '情人洞', '七美海蝕平臺', '太魯閣峽谷'], ans: 0, method: '「汕」指沙洲→臺南新浮崙汕（海積）', firstErrorHint: '地名裡的「汕」代表海邊泥沙堆積而成的沙洲喔！', explain: '臺南新浮崙汕是教材列出的海積地形。' },
          { id: 'T2_V6', qType: 'mc', q: '【選擇題】臺灣為特殊地形設立哪些保育區域？', options: ['國家公園、自然保留區、地質公園', '遊樂園、百貨公司、停車場', '工廠、港口、機場', '農場、商店、車站'], ans: 0, method: '三大地景保育區', firstErrorHint: '選出跟保護自然與地質有關的三種法定保育區！', explain: '臺灣設立國家公園、自然保留區與地質公園保護特殊地形。' },
          { id: 'T2_V7', qType: 'mc', q: '【選擇題】地景保育希望達成什麼目的？', options: ['認識、理解並保護環境', '增加任意開採', '破壞特殊地形', '讓所有地形變平坦'], ans: 0, method: '保育目的＝認識、理解、保護', firstErrorHint: '地景保育是要讓大家更認識並永續保護大自然的特殊地貌！', explain: '地景保育希望人們認識、理解並保護自然環境。' }
        ]
      },

      T3: {
        id: 'T3', weekLabel: '3-2 岩石、礦物與北投唭哩岸石', title: 'T3：岩石、礦物與北投唭哩岸石', icon: '🪨',
        summary: '岩石分為沉積岩（頁岩、石灰岩、砂岩／北投唭哩岸石）、火成岩（安山岩、玄武岩、花崗岩）、變質岩（大理岩、板岩、花崗片麻岩），由礦物組成。',
        story: `岩石依形成原因分為三大類！第一類<span class="hl-term bg-amber-100 px-1 rounded font-bold">「沉積岩」由碎屑堆積壓縮而成、常有層理</span>，包含黑灰易碎的頁岩、珊瑚貝殼膠結的石灰岩，以及砂粒膠結的砂岩——例如<span class="hl-term bg-orange-100 px-1 rounded font-bold">北投著名的「唭哩岸石（石英砂岩）」</span>就因富含堅硬石英而耐火抗風化！第二類<span class="hl-term bg-rose-100 px-1 rounded font-bold">「火成岩」由岩漿冷卻形成</span>：岩漿流出快速冷卻成玄武岩、地殼內緩慢冷卻成含黑白紅結晶的花崗岩（含黑雲母、石英、長石），還有灰黑帶白結晶的安山岩。第三類<span class="hl-term bg-sky-100 px-1 rounded font-bold">「變質岩」經高溫高壓變質</span>：石灰岩變大理岩、頁岩變板岩、花崗岩變花崗片麻岩！辨別礦物可看顏色、聞氣味（硫黃有特殊氣味）、摸觸感（滑石極光滑），並用<span class="hl-term bg-violet-100 px-1 rounded font-bold">互相刮擦比硬度（石英＞方解石＞滑石）</span>！`,
        keyPoints: [
          '沉積岩（有層理）：頁岩、石灰岩（主要礦物方解石）、砂岩（含北投唭哩岸石）',
          '火成岩（岩漿冷卻）：玄武岩（地表快冷）、花崗岩（地下慢冷，含黑雲母、石英、長石）、安山岩',
          '變質岩（高溫高壓）：石灰岩→大理岩；頁岩/泥岩→板岩；花崗岩→花崗片麻岩',
          '礦物特性：硫黃有氣味、水晶是透明石英、滑石極光滑；互刮比硬度，石英可刮傷方解石與滑石'
        ],
        experiment: {
          title: '🧪 岩石礦物偵探：互刮比硬度＆外觀觸感鑑定',
          materials: ['身邊 2～3 塊不同小石頭', '一元硬幣（銅幣）與指甲', '放大鏡', '白醋數滴（大人陪同）'],
          steps: [
            '用放大鏡觀察顆粒：有層理砂粒（像唭哩岸石）還是有三色結晶（像花崗岩）？',
            '用指甲與一元硬幣互相刻劃，記錄「被刮出凹痕的是比較軟的」。',
            '滴一小滴白醋測試是否冒二氧化碳泡泡（含碳酸鈣／方解石的石灰岩與大理岩會冒泡）。'
          ],
          promptChips: ['互刮時留下刮痕的比較軟，石英硬度比方解石和滑石大！', '北投唭哩岸石是含石英的砂岩，堅硬耐火！', '花崗岩有黑雲母、石英、長石三種礦物結晶！']
        },
        detectiveCase: {
          question: '大理岩是由哪一種岩石受高溫高壓變質而來的？',
          wrongStudentWork: '大理岩是由頁岩變質而來的！',
          firstErrorHint: '頁岩變質會變成「板岩」喔！想想看哪一種含碳酸鈣的沉積岩變質後會變成潔白的大理岩？'
        },
        basicPool: [
          { id: 'T3_B1', qType: 'tf', q: '【是非題】沉積岩是岩漿冷卻凝固形成的。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '岩漿冷卻＝火成岩；碎屑壓縮＝沉積岩', firstErrorHint: '岩漿冷卻凝固形成的是「火成岩」，沉積岩是碎屑堆積壓縮的喔！', explain: '岩漿冷卻形成的是火成岩，沉積岩由碎屑堆積壓縮而成。' },
          { id: 'T3_B2', qType: 'tf', q: '【是非題】沉積岩常具有層層排列的層理。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '沉積岩特徵＝層理', firstErrorHint: '泥沙一層一層堆積起來，就會留下層層排列的「層理」！', explain: '沉積岩常具有層層排列的層理構造。' },
          { id: 'T3_B3', qType: 'tf', q: '【是非題】安山岩、玄武岩和花崗岩都屬於沉積岩。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '安、玄、花＝火成岩', firstErrorHint: '安山岩、玄武岩、花崗岩都是岩漿冷卻的「火成岩」喔！', explain: '安山岩、玄武岩和花崗岩都屬於火成岩。' },
          { id: 'T3_B4', qType: 'tf', q: '【是非題】岩石只能由一種礦物組成。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '岩石可由一種或多種礦物組成', firstErrorHint: '想想花崗岩！它同時含有黑雲母、石英、長石三種礦物喔！', explain: '岩石可以由一種或多種礦物組成。' },
          { id: 'T3_B5', qType: 'tf', q: '【是非題】硫黃具有特殊氣味。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '北投溫泉區常見硫黃→特殊氣味', firstErrorHint: '去北投泡溫泉時聞到的味道，就是硫黃的特殊氣味喔！', explain: '硫黃具有明顯的特殊氣味。' },
          { id: 'T3_B6', qType: 'tf', q: '【是非題】水晶是透明的石英結晶。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '透明石英＝水晶', firstErrorHint: '水晶就是透明無雜質的石英結晶喔！', explain: '水晶是透明的石英結晶。' },
          { id: 'T3_B7', qType: 'tf', q: '【是非題】滑石摸起來非常光滑。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '滑石＝最軟且摸起來光滑', firstErrorHint: '滑石硬度最低（1），摸起來滑滑嫩嫩的！', explain: '滑石摸起來非常光滑。' },
          { id: 'T3_B8', qType: 'mc', q: '【選擇題】下列哪一組全部是沉積岩？', options: ['頁岩、石灰岩、砂岩', '安山岩、玄武岩、花崗岩', '大理岩、板岩、花崗片麻岩', '石英、長石、黑雲母'], ans: 0, method: '沉積岩三兄弟：頁、石、砂', firstErrorHint: '選項B是火成岩、C是變質岩、D是礦物，找泥沙碎屑組成的喔！', explain: '頁岩、石灰岩、砂岩皆為沉積岩。' },
          { id: 'T3_B9', qType: 'mc', q: '【選擇題】下列哪一組全部是火成岩？', options: ['頁岩、砂岩、石灰岩', '安山岩、玄武岩、花崗岩', '大理岩、板岩、頁岩', '方解石、石英、滑石'], ans: 1, method: '火成岩三兄弟：安、玄、花', firstErrorHint: '找由岩漿冷卻凝固形成的那一組！', explain: '安山岩、玄武岩、花崗岩皆為火成岩。' },
          { id: 'T3_B10', qType: 'mc', q: '【選擇題】花崗岩主要含有哪些礦物？', options: ['方解石', '黑雲母、石英、長石', '硫黃、滑石', '石灰和砂'], ans: 1, method: '花崗岩三色斑點＝黑雲母、石英、長石', firstErrorHint: '花崗岩有黑、白、紅三種結晶，對應哪三種礦物呢？', explain: '花崗岩主要由黑雲母、石英和長石組成。' },
          { id: 'T3_B11', qType: 'mc', q: '【選擇題】水晶是什麼的結晶？', options: ['透明的石英', '方解石', '黑雲母', '硫黃'], ans: 0, method: '透明石英結晶＝水晶', firstErrorHint: '水晶其實就是長得非常透明漂亮的「石英」結晶喔！', explain: '水晶是透明的石英結晶。' },
          { id: 'T3_B12', qType: 'mc', q: '【選擇題】哪一種礦物摸起來非常光滑？', options: ['滑石', '硫黃', '石英', '長石'], ans: 0, method: '「滑」石＝摸起來很光滑且很軟', firstErrorHint: '名字裡就有一個「滑」字，常用來做爽身粉喔！', explain: '滑石硬度最低，摸起來非常光滑。' }
        ],
        variantPool: [
          { id: 'T3_V1', qType: 'tf', q: '【是非題】大理岩由頁岩變質而來。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '石灰岩→大理岩；頁岩→板岩', firstErrorHint: '配對錯啦！頁岩變質成「板岩」，大理岩是由「石灰岩」變質的！', explain: '大理岩由石灰岩變質而來，頁岩變質會形成板岩。' },
          { id: 'T3_V2', qType: 'tf', q: '【是非題】滑石的硬度大於石英。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '硬度：石英(7) ＞ 方解石(3) ＞ 滑石(1)', firstErrorHint: '滑石軟到指甲一刮就有痕跡，石英硬到能刮玻璃，誰比較硬呢？', explain: '石英硬度遠大於滑石，石英可在滑石上刮出痕跡。' },
          { id: 'T3_V3', qType: 'tf', q: '【是非題】石英可以在滑石和方解石上刮出痕跡。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '石英硬度大，可刮傷方解石與滑石', firstErrorHint: '硬度大的礦物可以在硬度小的礦物上留下刮痕喔！', explain: '石英硬度大於滑石和方解石，可在兩者上刮出痕跡。' },
          { id: 'T3_V4', qType: 'mc', q: '【選擇題】哪一種沉積岩通常呈黑灰色、具有層狀結構且容易碎？', options: ['砂岩', '石灰岩', '頁岩', '花崗岩'], ans: 2, method: '像書頁一層層且易碎＝頁岩', firstErrorHint: '名字像「書頁」一樣一層一層容易剝落碎裂的是哪一種？', explain: '頁岩呈黑灰色、具層狀結構且容易碎裂。' },
          { id: 'T3_V5', qType: 'mc', q: '【選擇題】玄武岩是如何形成的？', options: ['岩漿在地殼內緩慢冷卻', '岩漿流出後快速冷卻', '砂粒堆積膠結', '石灰岩受高壓變質'], ans: 1, method: '玄武岩＝地表快速冷卻；花崗岩＝地殼內緩慢冷卻', firstErrorHint: '把玄武岩和花崗岩的冷卻速度分清楚！流出地表很快冷掉的是玄武岩！', explain: '玄武岩是岩漿流出地表後快速冷卻凝固形成的。' },
          { id: 'T3_V6', qType: 'mc', q: '【選擇題】板岩可以由哪一種岩石變質而成？', options: ['花崗岩', '頁岩或泥岩', '玄武岩', '石灰岩'], ans: 1, method: '變質配對：頁岩/泥岩 → 板岩', firstErrorHint: '花崗岩變花崗片麻岩、石灰岩變大理岩，那板岩是誰變的？', explain: '板岩由頁岩或泥岩受高溫高壓變質形成。' },
          { id: 'T3_V7', qType: 'mc', q: '【選擇題】教材中石灰岩主要由哪一種礦物組成？', options: ['石英', '長石', '方解石', '黑雲母'], ans: 2, method: '石灰岩主要礦物＝方解石（碳酸鈣）', firstErrorHint: '石灰岩滴稀鹽酸會冒泡，主要成分是「方解石」喔！', explain: '石灰岩主要由方解石組成。' },
          { id: 'T3_V8', qType: 'mc', q: '【選擇題】石英能在滑石和方解石上刮出痕跡，表示什麼？', options: ['石英硬度較大', '石英硬度較小', '三者硬度相同', '無法比較硬度'], ans: 0, method: '互刮比硬度：能刮傷別人的比較硬', firstErrorHint: '被刮出凹痕的比較軟，能刮出痕跡的石英比較硬喔！', explain: '能刮傷其他礦物代表石英的硬度較大。' },
          { id: 'T3_V9', qType: 'mc', q: '【選擇題】北投著名的「唭哩岸石」富含石英砂粒、堅硬耐火，它屬於哪一類岩石？', options: ['沉積岩（石英砂岩）', '火成岩（玄武岩）', '變質岩（大理岩）', '軟軟的滑石'], ans: 0, method: '砂粒膠結＝砂岩（沉積岩）', firstErrorHint: '唭哩岸石摸起來有砂粒感、是「石英砂岩」，屬於沉積岩喔！', explain: '北投唭哩岸石屬於沉積岩中的石英砂岩。' },
          { id: 'T3_V10', qType: 'mc', q: '【選擇題】某岩石由石灰岩受到高溫高壓變質形成，最可能是哪一種？', options: ['大理岩', '安山岩', '砂岩', '玄武岩'], ans: 0, method: '石灰岩＋高溫高壓→大理岩', firstErrorHint: '太魯閣峽谷潔白的大理岩，就是由石灰岩變質而來的喔！', explain: '石灰岩受高溫高壓變質形成大理岩。' }
        ]
      },

      T4: {
        id: 'T4', weekLabel: '3-2 土壤化石與 3-3 地震防災', title: 'T4：土壤、化石與地震防災', icon: '🌱',
        summary: '土壤由岩石風化碎屑與腐植質長時間形成；化石分遺骸、印模、痕跡三類；地震須分辨震源、震央、深度、震度與芮氏規模，落實趴下掩護穩住。',
        story: `肥沃的土壤需要極長時間才能形成，材料包含<span class="hl-term bg-amber-100 px-1 rounded font-bold">岩石風化碎屑</span>與生物腐化分解的<span class="hl-term bg-emerald-100 px-1 rounded font-bold">「腐植質」</span>。過度開發會導致沙漠化、不當施肥破壞酸鹼性，應透過<span class="hl-term bg-emerald-100 px-1 rounded font-bold">坡地植樹造林與環境評估</span>來保護土壤！地層中還藏著<span class="hl-term bg-violet-100 px-1 rounded font-bold">三類化石</span>：琥珀蚊子與骨骼是「遺骸化石」、貝殼印模是「印模化石」、恐龍腳印是「痕跡化石」。臺灣位於地震帶，地震時要牢記：<span class="hl-term bg-rose-100 px-1 rounded font-bold">地底開始斷裂處叫「震源」，正上方地表交點叫「震央」，兩者垂直距離叫「地震深度」；「震度」看地表搖晃程度，「芮氏規模」看釋放能量大小</span>！平時準備緊急避難包與家庭防災卡，地震時立刻「趴下、掩護、穩住」！`,
        keyPoints: [
          '土壤＝岩石風化碎屑＋腐植質；保護方式：坡地植樹造林、開發前環境評估',
          '三大化石：遺骸化石（琥珀蚊子/骨骼）、印模化石（貝殼印模）、痕跡化石（恐龍腳印）',
          '地震名詞：震源（地底斷裂處）、震央（正上方地表）、地震深度（震源到震央垂直距離）',
          '震度＝地表搖晃程度（各地不同）；芮氏規模＝釋放能量大小（同地震只有一個）；保命口訣：趴下、掩護、穩住'
        ],
        experiment: {
          title: '🧪 土壤成分放大鏡觀察＆家庭防災演練',
          materials: ['少量花盆或花園表土', '白紙與放大鏡', '家庭防災卡或逃生路線圖', '緊急避難包檢查表'],
          steps: [
            '把少量表土鋪在白紙上，用放大鏡找出「小砂粒（風化碎屑）」和「黑褐色枯葉（腐植質）」。',
            '拿一顆球代表地底「震源」，在正上方桌面比出「震央」，量一量「地震深度」。',
            '實際演練一次地震保命三步驟：「趴下、掩護、穩住」並確認家中避難包位置！'
          ],
          promptChips: ['我在土壤裡看到了岩石碎屑和黑褐色的腐植質！', '我分清楚了：震度看搖晃程度，芮氏規模看釋放能量大小！', '地震時要先「趴下、掩護、穩住」，不要搭電梯或跑去窗邊！']
        },
        detectiveCase: {
          question: '「震度」和「芮氏規模」代表相同的意思嗎？',
          wrongStudentWork: '一樣啊！都是用來代表地震釋放多少能量！',
          firstErrorHint: '這題超級常考！釋放能量大小是「芮氏規模」；「震度」是指我們站在地表感覺到多搖晃喔！'
        },
        basicPool: [
          { id: 'T4_B1', qType: 'tf', q: '【是非題】土壤只由岩石碎屑組成，沒有生物分解後的物質。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '土壤＝岩石碎屑＋腐植質', firstErrorHint: '少了最重要的「腐植質」（生物遺體腐化分解）喔！', explain: '土壤由岩石風化碎屑與腐植質共同組成。' },
          { id: 'T4_B2', qType: 'tf', q: '【是非題】過度開發和乾旱可能導致土地沙漠化。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '過度開發＋乾旱→沙漠化', firstErrorHint: '植被消失加上乾旱，肥沃土地就會一步步變成沙漠！', explain: '過度開發與乾旱會造成土地沙漠化。' },
          { id: 'T4_B3', qType: 'tf', q: '【是非題】琥珀裡的蚊子是教材列出的遺骸化石例子。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '保存生物本體＝遺骸化石', firstErrorHint: '整隻蚊子身體被保存下來，屬於「遺骸化石」喔！', explain: '琥珀裡的蚊子屬於遺骸化石。' },
          { id: 'T4_B4', qType: 'tf', q: '【是非題】恐龍腳印化石屬於痕跡化石。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '生物活動留下的腳印/爬痕＝痕跡化石', firstErrorHint: '腳印是恐龍走路「活動」留下的痕跡，所以叫痕跡化石！', explain: '恐龍腳印屬於生物活動留下的痕跡化石。' },
          { id: 'T4_B5', qType: 'tf', q: '【是非題】坡地植樹造林有助於保護土壤。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '樹根抓緊泥土→水土保持', firstErrorHint: '大樹深根可以牢牢抓住土壤，防止被大雨沖刷流失！', explain: '坡地植樹造林有助於保護土壤。' },
          { id: 'T4_B6', qType: 'tf', q: '【是非題】震源是地震開始斷裂的地方。', options: ['○ 正確', '× 錯誤'], ans: 0, method: '震源＝地底斷裂發源處', firstErrorHint: '「源」代表源頭，地震開始斷裂的地方就叫震源！', explain: '震源是地底地震開始斷裂的地方。' },
          { id: 'T4_B7', qType: 'mc', q: '【選擇題】土壤形成的材料包含什麼？', options: ['岩石碎屑和腐植質', '塑膠和玻璃', '金屬和水泥', '岩漿和火焰'], ans: 0, method: '土壤兩大原料：岩石碎屑＋腐植質', firstErrorHint: '土壤來自大自然的岩石風化與生物腐化分解喔！', explain: '土壤由岩石風化碎屑與腐植質形成。' },
          { id: 'T4_B8', qType: 'mc', q: '【選擇題】下列哪一項有助於保護土壤？', options: ['坡地植樹造林', '過度開發', '任意排放化學物質', '大量砍伐樹木'], ans: 0, method: '深根抓土＝坡地植樹造林', firstErrorHint: '樹根可以牢牢抓住泥土、減少流失喔！', explain: '坡地植樹造林有助於水土保持與保護土壤。' },
          { id: 'T4_B9', qType: 'mc', q: '【選擇題】貝殼印模屬於哪一類化石？', options: ['遺骸化石', '印模化石', '痕跡化石', '火成岩'], ans: 1, method: '留下形態構造壓印＝印模化石', firstErrorHint: '題目裡就藏著關鍵詞「印模」喔！', explain: '貝殼印模呈現生物形態構造特徵，屬於印模化石。' },
          { id: 'T4_B10', qType: 'mc', q: '【選擇題】下列哪一項是地震時保護自己的正確動作？', options: ['趴下、掩護、穩住', '奔跑、推擠、搭電梯', '站在窗邊觀看', '躲在大型玻璃旁'], ans: 0, method: '防災保命三步驟', firstErrorHint: '地震時千萬別搭電梯或靠近玻璃，要先保護頭頸！', explain: '地震保命正確動作為「趴下、掩護、穩住」。' }
        ],
        variantPool: [
          { id: 'T4_V1', qType: 'tf', q: '【是非題】遺骸化石是生物活動留下的腳印。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '腳印＝痕跡化石；骨骼/琥珀本體＝遺骸化石', firstErrorHint: '腳印是「痕跡化石」，遺骸化石是骨骼或琥珀裡的整隻生物喔！', explain: '腳印屬於痕跡化石，遺骸化石是保存的骨骼或遺體。' },
          { id: 'T4_V2', qType: 'tf', q: '【是非題】震度代表地震釋放的能量大小。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '震度＝地表搖晃程度；芮氏規模＝釋放能量', firstErrorHint: '搞混這兩個最容易失分！「釋放能量大小」是芮氏規模，震度是搖晃程度！', explain: '震度代表地表搖晃程度，芮氏規模才代表釋放的能量大小。' },
          { id: 'T4_V3', qType: 'tf', q: '【是非題】同一個地震的震度和芮氏規模代表完全相同的意思。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '規模只有一個、各地震度不同', firstErrorHint: '一次地震只有一個芮氏規模，但離震央遠近不同，各地「震度」會不一樣喔！', explain: '兩者意義完全不同：規模看能量，震度看地表搖晃。' },
          { id: 'T4_V4', qType: 'tf', q: '【是非題】化學污染不會影響土壤耕種。', options: ['○ 正確', '× 錯誤'], ans: 1, method: '化學污染會毒害土壤與農作物', firstErrorHint: '化學物質滲入土壤會嚴重破壞土質，無法安全耕種！', explain: '化學污染會嚴重破壞土壤並影響耕種，故為錯誤。' },
          { id: 'T4_V5', qType: 'mc', q: '【選擇題】不當施肥可能破壞土壤的哪一項性質？', options: ['酸鹼性', '形狀', '重量', '日照時間'], ans: 0, method: '過量化學肥料→破壞土壤酸鹼性', firstErrorHint: '過多化肥會讓土壤變太酸或太鹼，影響植物生長！', explain: '不當施肥可能破壞土壤的酸鹼性。' },
          { id: 'T4_V6', qType: 'mc', q: '【選擇題】地震開始斷裂的地方稱為什麼？', options: ['震央', '震源', '觀測站', '地表'], ans: 1, method: '地底發源斷裂點＝震源；地表正上方＝震央', firstErrorHint: '「源」代表源頭，地底下開始斷裂的源頭叫做「震源」喔！', explain: '地底開始斷裂的地方稱為震源。' },
          { id: 'T4_V7', qType: 'mc', q: '【選擇題】震源垂直向上與地表的交點稱為什麼？', options: ['震央', '震源', '地震深度', '芮氏規模'], ans: 0, method: '地表正上方交點＝震央', firstErrorHint: '震源在地底下，垂直向上投影到「地表」的那一點叫「震央」！', explain: '震源正上方與地表的交點稱為震央。' },
          { id: 'T4_V8', qType: 'mc', q: '【選擇題】從震源到震央的垂直距離稱為什麼？', options: ['震度', '地震深度', '芮氏規模', '海拔'], ans: 1, method: '地底震源到地表震央的距離＝地震深度', firstErrorHint: '就是震源埋在地底下有多「深」的距離喔！', explain: '震源到震央的垂直距離稱為地震深度。' },
          { id: 'T4_V9', qType: 'mc', q: '【選擇題】地震釋放的能量大小以哪一項表示？', options: ['震度', '芮氏規模', '地震深度', '震央位置'], ans: 1, method: '能量大小＝芮氏規模', firstErrorHint: '記得口訣：「規模看能量，震度看搖晃」！', explain: '地震釋放的能量大小以芮氏規模表示。' }
        ]
      }
    };

    // =========================================================================
    // 5. 六步循環狀態管理（含 3 輪不重複題目追蹤）
    // =========================================================================
    let usedQuestionIds = new Set(); // 跨 3 輪記錄已出題號，確保每輪抽到不同題目
    let session = createFreshSession(1, '');

    function createFreshSession(cycleNumber, carriedPlan) {
      const defaultTopics = ['T1', 'T3', 'T4'];
      return {
        step: 1,
        cycleNumber: cycleNumber,
        carriedPlan: carriedPlan || '',
        topicId: defaultTopics[(cycleNumber - 1) % defaultTopics.length],
        modeId: 'M2',
        goals: [GOAL_STICKERS[0], GOAL_STICKERS[3]],
        planMinutes: 15,
        highlightOn: true,
        aiBreakdownReply: '',
        aiBreakdownType: '',
        // 模式 3（外部互動實驗網頁）任務檢核
        activeWebLabTab: 'game1',
        webLabChecks: [false, false, false],
        webLabNote: '',
        // 模式 4（實體實驗）材料與步驟勾選
        labMatChecks: [false, false, false, false],
        labStepChecks: [false, false, false],
        // 步驟 3 主動輸出
        outputText: '',
        outputAiReply: '',
        outputAiMode: '',
        // 步驟 4 隨機抽題（2 基礎 + 2 變化）
        activeQuestions: null,
        quizAnswers: {},
        quizConf: {},
        quizSubmitted: false,
        basicScore: 0,
        variantScore: 0,
        totalScore: 0,
        // 步驟 5 錯題訂正
        retryAnswers: {},
        retryFixed: {},
        detectiveReplies: {},
        // 步驟 6 反思與存檔
        selfEvalStars: 5,
        difficultyNote: '',
        nextPlan: '',
        savedCurrentCycle: false,
        syncStatus: '',
        startTime: Date.now()
      };
    }

    // 抽題函式：從未出過題庫中隨機抽取 2 基礎 + 2 變化（1 是非題 + 1 選擇題）
    function ensureActiveQuestions() {
      if (session.activeQuestions && session.activeQuestions.topicId === session.topicId) {
        return session.activeQuestions;
      }
      const topic = TOPICS[session.topicId];
      const pickMixedTwo = (pool) => {
        let fresh = pool.filter(q => !usedQuestionIds.has(q.id));
        if (fresh.length < 2) fresh = [...pool];
        const tfs = fresh.filter(q => q.qType === 'tf').sort(() => Math.random() - 0.5);
        const mcs = fresh.filter(q => q.qType === 'mc').sort(() => Math.random() - 0.5);
        const picked = [];
        if (tfs.length) picked.push(tfs[0]);
        if (mcs.length) picked.push(mcs[0]);
        const rest = fresh.filter(q => !picked.includes(q)).sort(() => Math.random() - 0.5);
        while (picked.length < 2 && rest.length) picked.push(rest.shift());
        picked.forEach(q => usedQuestionIds.add(q.id));
        return picked;
      };
      const basic = pickMixedTwo(topic.basicPool);
      const variant = pickMixedTwo(topic.variantPool);
      session.activeQuestions = { topicId: session.topicId, basic, variant, all: [...basic, ...variant] };
      return session.activeQuestions;
    }

    // =========================================================================
    // 6. 導覽與步驟切換
    // =========================================================================
    function switchMainTab(tab) {
      ['learn', 'dashboard'].forEach(id => {
        document.getElementById(`view-${id}`).classList.toggle('hidden', id !== tab);
        const btn = document.getElementById(`tab-btn-${id}`);
        btn.className = id === tab
          ? 'kid-btn px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black bg-gradient-to-r from-rose-500 to-orange-400 text-white shadow'
          : 'kid-btn px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black text-slate-700 hover:bg-amber-100';
      });
      if (tab === 'dashboard') renderDashboard();
    }

    function handleNavModeChange(modeId) {
      if (!LEARNING_MODES[modeId]) return;
      session.modeId = modeId;
      switchMainTab('learn');
      session.step = 2;
      syncNavModeSelect();
      renderProgressBar();
      renderStepContent();
      showToast(`已切換「${LEARNING_MODES[modeId].name}」！`, 'info');
    }

    function syncNavModeSelect() {
      const sel = document.getElementById('nav-mode-select');
      if (sel) sel.value = session.modeId;
    }

    function goToStep(stepNum) {
      session.step = stepNum;
      if (stepNum === 4) ensureActiveQuestions();
      renderProgressBar();
      renderStepContent();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // =========================================================================
    // 7. 語音朗讀 / 語音輸入
    // =========================================================================
    function speakText(text) {
      try {
        if (!('speechSynthesis' in window)) return showToast('瀏覽器不支援語音朗讀', 'warn');
        window.speechSynthesis.cancel();
        const utter = new SpeechSynthesisUtterance(String(text).replace(/<[^>]*>/g, ''));
        utter.lang = 'zh-TW'; utter.rate = 0.96; utter.pitch = 1.06;
        window.speechSynthesis.speak(utter);
        showToast('🔊 朗讀中...', 'info');
      } catch (e) {}
    }

    function startVoiceInput(targetId, btnId) {
      const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!SR) return showToast('裝置不支援麥克風，可直接點下方句子積木喔！', 'warn');
      try {
        const rec = new SR();
        rec.lang = 'zh-TW';
        const btn = document.getElementById(btnId);
        if (btn) btn.classList.add('pulse-mic');
        showToast('🎤 請開始說話...', 'info');
        rec.onresult = (e) => {
          const el = document.getElementById(targetId);
          if (el) {
            el.value = (el.value ? el.value + ' ' : '') + e.results[0][0].transcript;
            el.dispatchEvent(new Event('input'));
          }
          showToast('✅ 語音轉文字成功！', 'success');
        };
        rec.onend = () => { if (btn) btn.classList.remove('pulse-mic'); };
        rec.start();
      } catch (e) {}
    }

    function appendChipText(targetId, text) {
      const el = document.getElementById(targetId);
      if (!el) return;
      el.value = el.value ? `${el.value} ${text}` : text;
      el.dispatchEvent(new Event('input'));
    }

    // =========================================================================
    // 8. 進度條渲染（標示第 X / 3 輪 + 6 步驟專屬顏色）
    // =========================================================================
    function renderProgressBar() {
      const bar = document.getElementById('step-progress-bar');
      const topic = TOPICS[session.topicId];
      const mode = LEARNING_MODES[session.modeId];
      const roundBadgeCls = session.cycleNumber === MAX_CYCLES
        ? 'bg-gradient-to-r from-rose-600 to-amber-500 text-white animate-pulse'
        : 'bg-rose-500 text-white';

      const stepActiveColors = {
        1: 'bg-amber-500 border-amber-600 text-white',
        2: 'bg-sky-500 border-sky-600 text-white',
        3: 'bg-violet-600 border-violet-700 text-white',
        4: 'bg-blue-600 border-blue-700 text-white',
        5: 'bg-orange-500 border-orange-600 text-white',
        6: 'bg-emerald-600 border-emerald-700 text-white'
      };

      bar.innerHTML = `
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3 pb-2 border-b-2 border-amber-100">
          <div class="flex flex-wrap items-center gap-1.5 text-xs font-black">
            <span class="px-3 py-1 rounded-full ${roundBadgeCls}">
              ${session.cycleNumber === MAX_CYCLES ? '🔥 最終決戰：第 3 / 3 輪' : `🔄 第 ${session.cycleNumber} / ${MAX_CYCLES} 輪`}
            </span>
            <span class="px-2.5 py-1 rounded-full bg-amber-100 text-amber-900 border border-amber-300">${topic.icon} ${topic.title}</span>
            <span class="px-2.5 py-1 rounded-full bg-sky-100 text-sky-900 border border-sky-300">${mode.shortName}</span>
          </div>
          <span class="text-xs font-black text-slate-600">🦊 ${escapeHtml(settings.studentName)}</span>
        </div>
        <div class="flex items-center justify-between min-w-[580px] gap-1.5">
          ${CYCLE_STEPS.map(s => {
            const active = session.step === s.num;
            const done = session.step > s.num;
            const cls = active
              ? stepActiveColors[s.num] + ' shadow-md scale-[1.03]'
              : done
                ? 'bg-emerald-50 text-emerald-800 border-emerald-300'
                : 'bg-slate-50 text-slate-500 border-slate-200';
            return `
              <button onclick="goToStep(${s.num})" class="kid-btn flex-1 py-2 px-1.5 rounded-2xl border-2 text-center ${cls}">
                <div class="text-base">${done ? '✅' : s.icon}</div>
                <div class="text-[11px] font-black">步驟${s.num} ${s.title}</div>
                <div class="text-[10px] font-bold opacity-90 hidden sm:block">${s.role}</div>
              </button>
            `;
          }).join('')}
        </div>
      `;
    }

    // =========================================================================
    // 9. 六大步驟主畫面渲染（每步驟視覺與互動機制完全區隔）
    // =========================================================================
    function renderStepContent() {
      const box = document.getElementById('step-content');
      const topic = TOPICS[session.topicId];
      const mode = LEARNING_MODES[session.modeId];
      const stepInfo = CYCLE_STEPS[session.step - 1];

      // -------------------- 步驟 1：目標規劃（琥珀金・任務簡報室） --------------------
      if (session.step === 1) {
        const nicknames = ['探險小隊長', '北投石偵探', '大地博士', '好奇小狐狸'];
        box.innerHTML = `
          <div class="rounded-[2rem] border-4 p-5 sm:p-7 space-y-5 fade-in ${stepInfo.cardCls}">
            ${session.carriedPlan ? `
              <div class="p-4 rounded-2xl bg-emerald-100 border-2 border-emerald-400 flex items-center gap-3">
                <span class="text-3xl">🌱</span>
                <div>
                  <div class="text-xs font-black text-emerald-900">✨ 帶著上一輪計畫前進第 ${session.cycleNumber} / ${MAX_CYCLES} 輪！</div>
                  <div class="text-sm font-black text-slate-800">「${escapeHtml(session.carriedPlan)}」</div>
                </div>
              </div>
            ` : ''}

            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b-2 border-amber-200">
              <div>
                <span class="px-3 py-1 rounded-full bg-amber-500 text-white text-xs font-black">${stepInfo.role}｜步驟 1 / 6</span>
                <h2 class="text-xl sm:text-2xl font-black text-amber-950 mt-1">🎯 任務簡報：選單元＋選 1 種 AI 探索模式！</h2>
              </div>
              <span class="px-3 py-1.5 rounded-2xl bg-white border-2 border-amber-300 text-xs font-black text-amber-900">完成 3 輪就能領大滿貫勳章 🏆</span>
            </div>

            <!-- 探險家姓名 -->
            <div class="p-4 rounded-2xl bg-white border-2 border-amber-200 flex flex-wrap items-center gap-2">
              <span class="text-sm font-black text-slate-800">🦊 探險家姓名：</span>
              <input type="text" id="student-name-input" value="${escapeHtml(settings.studentName)}"
                oninput="settings.studentName = this.value || '探險小隊長'; saveSettings();"
                class="px-3 py-1.5 rounded-xl border-2 border-amber-300 font-black text-sm w-40" />
              ${nicknames.map(n => `
                <button onclick="document.getElementById('student-name-input').value='${n}'; settings.studentName='${n}'; saveSettings(); renderProgressBar();"
                  class="kid-btn px-2.5 py-1 rounded-xl bg-amber-50 hover:bg-amber-100 border border-amber-300 text-xs font-black text-amber-900">${n}</button>
              `).join('')}
            </div>

            <!-- 選擇單元 -->
            <div class="space-y-2">
              <h3 class="text-sm sm:text-base font-black text-amber-950">🌍 1. 選擇本輪挑戰單元（題庫收錄是非＋選擇 80+ 題）：</h3>
              <div class="grid sm:grid-cols-2 gap-3">
                ${Object.values(TOPICS).map(t => {
                  const sel = session.topicId === t.id;
                  return `
                    <button onclick="selectTopic('${t.id}')"
                      class="kid-btn text-left p-4 rounded-2xl border-3 ${sel ? 'bg-amber-100 border-amber-500 ring-2 ring-amber-300 shadow' : 'bg-white border-slate-200 hover:border-amber-300'}">
                      <div class="flex items-center justify-between">
                        <span class="text-2xl">${t.icon}</span>
                        <span class="px-2 py-0.5 rounded-full text-[11px] font-black ${sel ? 'bg-amber-500 text-white' : 'bg-slate-100 text-slate-600'}">${t.weekLabel}</span>
                      </div>
                      <div class="font-black text-sm sm:text-base text-slate-800 mt-1">${t.title}</div>
                      <p class="text-xs text-slate-600 mt-1">${t.summary}</p>
                    </button>
                  `;
                }).join('')}
              </div>
            </div>

            <!-- 鮮明對比：4 種 AI 學習模式大不同 -->
            <div class="space-y-2">
              <h3 class="text-sm sm:text-base font-black text-amber-950">🎨 2. 選擇你的「AI 學習模式」（4 種玩法完全不同！）：</h3>
              <div class="grid sm:grid-cols-2 gap-3">
                ${Object.values(LEARNING_MODES).map(m => {
                  const sel = session.modeId === m.id;
                  const cMap = {
                    rose: sel ? 'bg-rose-500 text-white border-rose-600' : 'bg-rose-50/75 text-rose-950 border-rose-200',
                    teal: sel ? 'bg-teal-600 text-white border-teal-700' : 'bg-teal-50/75 text-teal-950 border-teal-200',
                    violet: sel ? 'bg-violet-600 text-white border-violet-700' : 'bg-violet-50/75 text-violet-950 border-violet-200',
                    emerald: sel ? 'bg-emerald-600 text-white border-emerald-700' : 'bg-emerald-50/75 text-emerald-950 border-emerald-200'
                  };
                  return `
                    <button onclick="session.modeId='${m.id}'; syncNavModeSelect(); renderProgressBar(); renderStepContent();"
                      class="kid-btn text-left p-4 rounded-2xl border-3 ${cMap[m.color]} shadow-sm">
                      <div class="flex items-center justify-between gap-2">
                        <span class="font-black text-sm">${m.name}</span>
                        <span class="px-2 py-0.5 rounded-full text-[10px] font-black ${sel ? 'bg-white/25 text-white' : 'bg-white text-slate-600'}">${m.tag}</span>
                      </div>
                      <p class="text-xs mt-1.5 ${sel ? 'text-white/95' : 'text-slate-600'}">${m.diff}</p>
                    </button>
                  `;
                }).join('')}
              </div>
            </div>

            <!-- 目標貼紙 -->
            <div class="p-4 rounded-2xl bg-white border-2 border-amber-200 space-y-2">
              <div class="text-sm font-black text-slate-800">🏷️ 3. 貼上本輪目標貼紙（可複選）：</div>
              <div class="flex flex-wrap gap-2">
                ${GOAL_STICKERS.map(g => {
                  const on = session.goals.includes(g);
                  return `<button onclick="toggleGoalSticker('${g}')" class="kid-btn px-3 py-1.5 rounded-xl border-2 text-xs font-black ${on ? 'bg-amber-500 text-white border-amber-600' : 'bg-amber-50 text-slate-700 border-amber-200'}">${on ? '✅ ' : '＋ '}${g}</button>`;
                }).join('')}
              </div>
            </div>

            <div class="flex justify-end">
              <button onclick="addXP(10, '完成任務簡報！'); goToStep(2);"
                class="kid-btn px-7 py-3.5 rounded-2xl bg-gradient-to-r from-amber-500 to-orange-500 text-white font-black text-base shadow-lg">
                🚀 出發！進入步驟 2「${mode.shortName}」 →
              </button>
            </div>
          </div>
        `;
        return;
      }

      // -------------------- 步驟 2：理解拆解（隨 4 種模式徹底變裝！） --------------------
      if (session.step === 2) {
        const modeOuterCls = {
          M1: 'bg-rose-50/50 border-rose-400 shadow-[0_8px_0_#FECDD3]',
          M2: 'bg-teal-50/50 border-teal-500 shadow-[0_8px_0_#99F6E4]',
          M3: 'bg-slate-900 text-white border-violet-500 shadow-[0_8px_0_#7C3AED]',
          M4: 'bg-emerald-50/60 border-emerald-500 shadow-[0_8px_0_#A7F3D0]'
        }[mode.id];

        box.innerHTML = `
          <div class="rounded-[2rem] border-4 p-5 sm:p-7 space-y-5 fade-in ${modeOuterCls}">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b-2 ${mode.id === 'M3' ? 'border-violet-700' : 'border-slate-200'}">
              <div>
                <span class="px-3 py-1 rounded-full ${mode.id === 'M3' ? 'bg-violet-600 text-white' : 'bg-sky-600 text-white'} text-xs font-black">
                  步驟 2 / 6｜理解拆解（目前：${mode.tag}）
                </span>
                <h2 class="text-xl sm:text-2xl font-black mt-1 ${mode.id === 'M3' ? 'text-amber-300' : 'text-slate-800'}">
                  ${mode.name}
                </h2>
              </div>
              <div class="flex flex-wrap gap-1.5">
                ${Object.values(LEARNING_MODES).map(m => `
                  <button onclick="session.modeId='${m.id}'; syncNavModeSelect(); renderProgressBar(); renderStepContent();"
                    class="kid-btn px-2.5 py-1.5 rounded-xl text-xs font-black border-2 ${session.modeId === m.id ? 'bg-amber-400 text-slate-900 border-amber-500 shadow' : (mode.id === 'M3' ? 'bg-slate-800 text-slate-200 border-slate-700' : 'bg-white text-slate-600 border-slate-200')}">
                    ${m.shortName}
                  </button>
                `).join('')}
              </div>
            </div>

            <!-- 4 種模式專屬互動工作區 -->
            <div>${renderModeWorkspace(topic, mode)}</div>

            <!-- AI 一鍵拆解小幫手 -->
            <div class="p-4 sm:p-5 rounded-3xl ${mode.id === 'M3' ? 'bg-slate-800 border-2 border-violet-400 text-white' : 'bg-white border-2 border-sky-200 text-slate-800'} space-y-3">
              <div class="flex items-center gap-2">
                <span class="text-2xl">🦊</span>
                <div class="text-sm sm:text-base font-black">AI 拆解小幫手（看不懂立刻按！）</div>
              </div>
              <div class="grid sm:grid-cols-3 gap-2">
                <button onclick="runAiBreakdown('example')" class="kid-btn p-2.5 rounded-xl bg-rose-500 text-white font-black text-xs sm:text-sm">🍎 換個生活例子</button>
                <button onclick="runAiBreakdown('keypoints')" class="kid-btn p-2.5 rounded-xl bg-amber-500 text-white font-black text-xs sm:text-sm">📌 抓 3 個必考重點</button>
                <button onclick="runAiBreakdown('steps')" class="kid-btn p-2.5 rounded-xl bg-sky-500 text-white font-black text-xs sm:text-sm">🪜 拆成 1-2-3 步驟</button>
              </div>
              <div class="flex flex-wrap sm:flex-nowrap gap-2">
                <button id="mic-step2" onclick="startVoiceInput('step2-custom-q', 'mic-step2')"
                  class="kid-btn px-3 py-2 rounded-xl bg-rose-100 text-rose-800 text-xs font-black shrink-0">🎤 語音問</button>
                <input type="text" id="step2-custom-q" onkeydown="if(event.key==='Enter') runAiBreakdown('custom');"
                  placeholder="輸入看不懂的詞，或剛才實驗的發現..."
                  class="flex-1 px-3 py-2 rounded-xl border-2 border-sky-300 bg-white text-slate-800 text-sm font-bold" />
                <button onclick="runAiBreakdown('custom')" class="kid-btn px-4 py-2 rounded-xl bg-violet-600 text-white text-xs font-black shrink-0">問 AI ✨</button>
              </div>
              ${session.aiBreakdownReply ? `
                <div class="p-3.5 rounded-2xl bg-amber-50 border-2 border-amber-300 text-slate-800 space-y-1.5 fade-in">
                  <div class="flex justify-between items-center">
                    <span class="text-xs font-black text-amber-900">🦊 AI 拆解筆記（${session.aiBreakdownType}）：</span>
                    <button onclick="speakText(session.aiBreakdownReply)" class="px-2.5 py-1 rounded-lg bg-white text-amber-900 text-xs font-black border border-amber-300">🔊 朗讀</button>
                  </div>
                  <div class="text-xs sm:text-sm leading-relaxed whitespace-pre-line">${escapeHtml(session.aiBreakdownReply)}</div>
                </div>
              ` : ''}
            </div>

            <div class="flex justify-between items-center pt-1">
              <button onclick="goToStep(1)" class="kid-btn px-4 py-2.5 rounded-xl bg-slate-200 text-slate-800 text-xs font-black">← 回步驟 1</button>
              <button onclick="addXP(15, '完成探索學習！'); goToStep(3);"
                class="kid-btn px-6 py-3 rounded-2xl bg-gradient-to-r from-violet-600 to-indigo-600 text-white font-black text-sm sm:text-base shadow-lg">
                🙈 蓋上教材！進入步驟 3「小老師廣播室」 →
              </button>
            </div>
          </div>
        `;
        return;
      }

      // -------------------- 步驟 3：主動輸出（紫羅蘭・小老師廣播室） --------------------
      if (session.step === 3) {
        const chips = [
          `我記得「${topic.title}」最重要的一點是：${topic.keyPoints[0]}`,
          `另外容易搞混的是：${topic.keyPoints[1]}`,
          `如果我要教二年級小朋友，我會舉生活中的例子來說明！`
        ];
        box.innerHTML = `
          <div class="rounded-[2rem] border-4 p-5 sm:p-7 space-y-5 fade-in ${stepInfo.cardCls}">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b-2 border-violet-200">
              <div>
                <span class="px-3 py-1 rounded-full bg-violet-600 text-white text-xs font-black">${stepInfo.role}｜步驟 3 / 6（教材已隱藏）</span>
                <h2 class="text-xl sm:text-2xl font-black text-violet-950 mt-1">🎙️ 換你當小老師！不看書用自己的話說一次</h2>
              </div>
              <button onclick="goToStep(2)" class="kid-btn px-3 py-1.5 rounded-xl bg-white border-2 border-violet-300 text-xs font-black text-violet-800">👀 偷看一眼教材</button>
            </div>

            <div class="p-4 rounded-2xl bg-violet-900 text-white flex items-center gap-3">
              <span class="text-3xl">📻</span>
              <div class="text-xs sm:text-sm">
                <div class="font-black text-amber-300">ON AIR 錄音室模式啟動中！</div>
                <div class="opacity-90">把剛才學到的重點講給「AI 導師」或「二年級小弟弟」聽，就能獲得 +20 XP！</div>
              </div>
            </div>

            <div class="p-4 rounded-2xl bg-white border-2 border-violet-200 space-y-3">
              <div class="flex justify-between items-center">
                <span class="text-sm font-black text-slate-800">🗣️ 我的白話講解：</span>
                <button id="mic-step3" onclick="startVoiceInput('step3-output-input', 'mic-step3')"
                  class="kid-btn px-3.5 py-1.5 rounded-xl bg-rose-500 text-white text-xs font-black shadow">🎤 按我用說的</button>
              </div>
              <textarea id="step3-output-input" rows="3" oninput="session.outputText=this.value"
                placeholder="試著用自己的話講講看，不用背課本一字不漏喔..."
                class="w-full p-3 rounded-xl border-2 border-violet-200 text-sm font-bold">${escapeHtml(session.outputText)}</textarea>
              <div class="flex flex-wrap gap-1.5">
                ${chips.map(c => `<button onclick="appendChipText('step3-output-input','${c}')" class="kid-btn px-2.5 py-1 rounded-xl bg-violet-50 border border-violet-200 text-xs font-bold text-violet-900">＋ ${c.slice(0,20)}...</button>`).join('')}
              </div>
              <div class="grid sm:grid-cols-2 gap-2.5 pt-1">
                <button onclick="runStep3AiCheck('recall')" class="kid-btn p-3 rounded-xl bg-violet-600 text-white text-xs sm:text-sm font-black shadow">🧠 請 AI 檢核「說對 vs 漏掉」</button>
                <button onclick="runStep3AiCheck('feynman')" class="kid-btn p-3 rounded-xl bg-amber-500 text-white text-xs sm:text-sm font-black shadow">🧒 講給「二年級小朋友」聽</button>
              </div>
            </div>

            ${session.outputAiReply ? `
              <div class="p-4 rounded-2xl bg-white border-3 border-violet-400 space-y-2 fade-in">
                <div class="flex justify-between items-center">
                  <span class="text-xs font-black text-violet-900">${session.outputAiMode === 'feynman' ? '🧒 二年級小朋友聽完發問：' : '🧠 AI 檢核報告：'}</span>
                  <button onclick="speakText(session.outputAiReply)" class="px-2.5 py-1 rounded-lg bg-violet-100 text-violet-900 text-xs font-black">🔊 朗讀</button>
                </div>
                <div class="text-xs sm:text-sm whitespace-pre-line leading-relaxed">${escapeHtml(session.outputAiReply)}</div>
              </div>
            ` : ''}

            <div class="flex justify-between items-center pt-1">
              <button onclick="goToStep(2)" class="kid-btn px-4 py-2.5 rounded-xl bg-slate-200 text-slate-800 text-xs font-black">← 回步驟 2</button>
              <button onclick="goToStep(4)" class="kid-btn px-6 py-3 rounded-2xl bg-gradient-to-r from-blue-600 to-sky-500 text-white font-black text-sm sm:text-base shadow-lg">
                ⚔️ 進入步驟 4「隨機抽題競技場」 →
              </button>
            </div>
          </div>
        `;
        return;
      }

      // -------------------- 步驟 4：練習驗證（天空藍・隨機抽題競技場） --------------------
      if (session.step === 4) {
        const qPack = ensureActiveQuestions();
        box.innerHTML = `
          <div class="rounded-[2rem] border-4 p-5 sm:p-7 space-y-5 fade-in ${stepInfo.cardCls}">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b-2 border-blue-200">
              <div>
                <span class="px-3 py-1 rounded-full bg-blue-600 text-white text-xs font-black">${stepInfo.role}｜步驟 4 / 6（第 ${session.cycleNumber} 輪專屬隨機題）</span>
                <h2 class="text-xl sm:text-2xl font-black text-blue-950 mt-1">⚔️ 基礎題 2 題 ＋ 變化題 2 題（是非＋選擇混合）</h2>
              </div>
              ${!session.quizSubmitted ? `
                <button onclick="rerollQuestions()" class="kid-btn px-3 py-1.5 rounded-xl bg-white border-2 border-blue-300 text-xs font-black text-blue-800">🎲 換一組全新題目</button>
              ` : ''}
            </div>

            <div class="space-y-3">
              <div class="inline-block px-3.5 py-1 rounded-xl bg-emerald-100 text-emerald-900 border border-emerald-300 text-xs font-black">🌱 第一關：基礎題（2 題）</div>
              ${qPack.basic.map((q, idx) => renderQuestionCard(q, idx)).join('')}
            </div>

            <div class="space-y-3">
              <div class="inline-block px-3.5 py-1 rounded-xl bg-violet-100 text-violet-900 border border-violet-300 text-xs font-black">🚀 第二關：變化題（2 題）</div>
              ${qPack.variant.map((q, idx) => renderQuestionCard(q, idx + 2)).join('')}
            </div>

            ${session.quizSubmitted ? `
              <div class="p-5 rounded-3xl bg-white border-3 border-blue-300 space-y-4">
                <div class="grid grid-cols-3 gap-3 text-center">
                  <div class="p-3 rounded-2xl bg-emerald-50 border border-emerald-200"><div class="text-xs font-black text-emerald-700">🌱 基礎題</div><div class="text-2xl font-black text-emerald-600">${session.basicScore} 分</div></div>
                  <div class="p-3 rounded-2xl bg-violet-50 border border-violet-200"><div class="text-xs font-black text-violet-700">🚀 變化題</div><div class="text-2xl font-black text-violet-600">${session.variantScore} 分</div></div>
                  <div class="p-3 rounded-2xl bg-rose-50 border border-rose-200"><div class="text-xs font-black text-rose-600">🌟 總成績</div><div class="text-2xl font-black text-rose-600">${session.totalScore} 分</div></div>
                </div>
                ${buildMetacogSummary(qPack.all, session.quizAnswers, session.quizConf)}
                <div class="flex justify-end">
                  <button onclick="goToStep(5)" class="kid-btn px-6 py-3 rounded-2xl bg-gradient-to-r from-orange-500 to-rose-500 text-white font-black text-sm sm:text-base shadow-lg">
                    🕵️ 前往步驟 5「偵探破案室」 →
                  </button>
                </div>
              </div>
            ` : `
              <div class="flex justify-between items-center pt-1">
                <button onclick="goToStep(3)" class="kid-btn px-4 py-2.5 rounded-xl bg-slate-200 text-slate-800 text-xs font-black">← 回步驟 3</button>
                <button onclick="submitStep4Quiz()" class="kid-btn px-7 py-3.5 rounded-2xl bg-gradient-to-r from-blue-600 to-indigo-600 text-white font-black text-base shadow-lg">
                  ✅ 交卷計分！拿連擊 XP →
                </button>
              </div>
            `}
          </div>
        `;
        return;
      }

      // -------------------- 步驟 5：錯題診斷（活力橘・福爾摩斯偵探社） --------------------
      if (session.step === 5) {
        const qPack = ensureActiveQuestions();
        const wrongList = qPack.all
          .map((q, idx) => ({ q, idx, userAns: session.quizAnswers[idx] }))
          .filter(item => item.userAns !== item.q.ans);

        box.innerHTML = `
          <div class="rounded-[2rem] border-4 p-5 sm:p-7 space-y-5 fade-in ${stepInfo.cardCls}">
            <div class="pb-3 border-b-2 border-orange-200">
              <span class="px-3 py-1 rounded-full bg-orange-500 text-white text-xs font-black">${stepInfo.role}｜步驟 5 / 6</span>
              <h2 class="text-xl sm:text-2xl font-black text-orange-950 mt-1">🕵️ 案件卷宗：找出第一個出錯點、當場破案！</h2>
            </div>

            ${!session.quizSubmitted ? `
              <div class="p-5 rounded-2xl bg-white border-2 border-orange-300 text-center space-y-2">
                <div class="font-black text-orange-900">請先完成步驟 4 的競技場挑戰喔！</div>
                <button onclick="goToStep(4)" class="kid-btn px-5 py-2 rounded-xl bg-orange-500 text-white text-xs font-black">前往步驟 4</button>
              </div>
            ` : wrongList.length === 0 ? `
              <div class="p-6 rounded-3xl bg-white border-3 border-emerald-400 text-center space-y-3">
                <div class="text-4xl">🏆🎉💯</div>
                <h3 class="text-xl font-black text-emerald-800">完美全對！零錯題通關！</h3>
                <div class="p-4 rounded-2xl bg-orange-50 border border-orange-200 text-left text-xs sm:text-sm space-y-1">
                  <div class="font-black text-orange-800">🕵️ 順便幫別的同學破一案：</div>
                  <div><b>題目：</b>${topic.detectiveCase.question}</div>
                  <div class="text-rose-700"><b>常見誤解：</b>「${topic.detectiveCase.wrongStudentWork}」</div>
                  <div class="text-emerald-800 font-bold">💡 破案關鍵：${topic.detectiveCase.firstErrorHint}</div>
                </div>
              </div>
            ` : `
              <div class="space-y-4">
                ${wrongList.map(item => {
                  const fixed = !!session.retryFixed[item.idx];
                  const pickedText = item.userAns !== undefined ? item.q.options[item.userAns] : '未作答';
                  const aiTip = session.detectiveReplies[item.idx];
                  return `
                    <div class="p-4 sm:p-5 rounded-3xl border-3 ${fixed ? 'bg-emerald-50 border-emerald-400' : 'bg-white border-orange-300'} space-y-3">
                      <div class="flex flex-wrap justify-between items-center gap-2">
                        <span class="px-3 py-1 rounded-xl ${fixed ? 'bg-emerald-600' : 'bg-orange-500'} text-white text-xs font-black">
                          ${fixed ? '✅ 已破案過關！' : `📁 錯題卷宗 #${item.idx + 1}`}
                        </span>
                        <button onclick="askAiDetectiveForWrong(${item.idx})" class="kid-btn px-3 py-1 rounded-xl bg-violet-100 text-violet-900 text-xs font-black">🦊 請 AI 偵探給生活線索</button>
                      </div>
                      <div class="font-black text-sm sm:text-base text-slate-800">${item.q.q}</div>
                      <div class="text-xs font-bold text-rose-700">❌ 原本誤選：「${pickedText}」</div>
                      <div class="p-3 rounded-2xl bg-amber-50 border-2 border-amber-300 text-xs sm:text-sm">
                        <span class="font-black text-amber-900">🔎 第一個出錯的地方：</span>${item.q.firstErrorHint}
                      </div>
                      ${aiTip ? `<div class="p-3 rounded-2xl bg-violet-50 border border-violet-200 text-xs sm:text-sm whitespace-pre-line">${escapeHtml(aiTip)}</div>` : ''}
                      <div class="grid sm:grid-cols-2 gap-2 pt-1">
                        ${item.q.options.map((opt, oIdx) => {
                          const label = item.q.qType === 'tf' ? opt : `${['A','B','C','D'][oIdx]}. ${opt}`;
                          const cls = fixed && oIdx === item.q.ans
                            ? 'bg-emerald-500 text-white border-emerald-600'
                            : (session.retryAnswers[item.idx] === oIdx && oIdx !== item.q.ans ? 'bg-rose-100 text-rose-800 border-rose-300' : 'bg-orange-50/50 hover:bg-orange-100 border-orange-200 text-slate-800');
                          return `<button onclick="retryWrongQuestion(${item.idx}, ${oIdx})" class="kid-btn text-left p-3 rounded-xl border-2 text-xs sm:text-sm font-black ${cls}">${label}</button>`;
                        }).join('')}
                      </div>
                      ${fixed ? `<div class="p-2.5 rounded-xl bg-emerald-100 text-emerald-900 text-xs font-black">🎉 解析：${item.q.explain}</div>` : ''}
                    </div>
                  `;
                }).join('')}
              </div>
            `}

            <div class="flex justify-between items-center pt-1">
              <button onclick="goToStep(4)" class="kid-btn px-4 py-2.5 rounded-xl bg-slate-200 text-slate-800 text-xs font-black">← 回步驟 4</button>
              <button onclick="goToStep(6)" class="kid-btn px-6 py-3 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-500 text-white font-black text-sm sm:text-base shadow-lg">
                🏆 進入步驟 6「反思與存檔頒獎」 →
              </button>
            </div>
          </div>
        `;
        return;
      }

      // -------------------- 步驟 6：反思調整（翡翠綠・成長頒獎台＋第3輪中止典禮） --------------------
      if (session.step === 6) {
        const isFinalRound = session.cycleNumber >= MAX_CYCLES;
        const diffChips = ['變化題需要同時看兩個線索，差點搞混！', '是非題的陷阱字眼（如「完全沒有」）要看仔細！', '這次都很順利，沒有卡關！'];
        const planChips = ['下次答題前先圈出關鍵字！', '下次要試試別種 AI 學習模式（例如實驗網頁）！', '下次挑戰另一個單元並拿 100 分！'];

        box.innerHTML = `
          <div class="rounded-[2rem] border-4 p-5 sm:p-7 space-y-5 fade-in ${stepInfo.cardCls}">
            <div class="pb-3 border-b-2 border-emerald-200">
              <span class="px-3 py-1 rounded-full bg-emerald-600 text-white text-xs font-black">${stepInfo.role}｜步驟 6 / 6（第 ${session.cycleNumber} / ${MAX_CYCLES} 輪）</span>
              <h2 class="text-xl sm:text-2xl font-black text-emerald-950 mt-1">🌱 反思調整與雲端試算表存檔</h2>
            </div>

            <div class="grid grid-cols-3 gap-3 text-center">
              <div class="p-3 rounded-2xl bg-white border-2 border-emerald-200"><div class="text-xs font-black text-emerald-700">🌱 基礎題</div><div class="text-2xl font-black text-emerald-600">${session.basicScore} 分</div></div>
              <div class="p-3 rounded-2xl bg-white border-2 border-violet-200"><div class="text-xs font-black text-violet-700">🚀 變化題</div><div class="text-2xl font-black text-violet-600">${session.variantScore} 分</div></div>
              <div class="p-3 rounded-2xl bg-white border-2 border-rose-200"><div class="text-xs font-black text-rose-600">🕵️ 訂正破案</div><div class="text-2xl font-black text-rose-600">${Object.values(session.retryFixed).filter(Boolean).length} 題</div></div>
            </div>

            <div class="p-4 rounded-2xl bg-white border-2 border-amber-200 space-y-2">
              <div class="text-sm font-black text-amber-950">⭐ 1. 成果自評：我給今天的自己幾顆星？</div>
              <div class="flex flex-wrap gap-2">
                ${[1,2,3,4,5].map(st => `
                  <button onclick="session.selfEvalStars=${st}; renderStepContent();"
                    class="kid-btn px-3.5 py-1.5 rounded-xl border-2 text-sm font-black ${session.selfEvalStars >= st ? 'bg-amber-400 text-white border-amber-500' : 'bg-slate-50 text-slate-400 border-slate-200'}">${st} ⭐</button>
                `).join('')}
              </div>
            </div>

            <div class="p-4 rounded-2xl bg-white border-2 border-emerald-200 space-y-3">
              <div class="space-y-1.5">
                <label class="text-sm font-black text-slate-800">🧩 2. 困難記錄：</label>
                <textarea id="step6-diff-input" rows="2" oninput="session.difficultyNote=this.value" placeholder="寫下最容易卡住的地方..."
                  class="w-full p-2.5 rounded-xl border-2 border-emerald-200 text-sm font-bold">${escapeHtml(session.difficultyNote)}</textarea>
                <div class="flex flex-wrap gap-1.5">
                  ${diffChips.map(c => `<button onclick="appendChipText('step6-diff-input','${c}')" class="kid-btn px-2.5 py-1 rounded-lg bg-emerald-50 border border-emerald-200 text-xs font-bold">＋ ${c}</button>`).join('')}
                </div>
              </div>
              <div class="space-y-1.5 pt-2 border-t border-dashed border-emerald-200">
                <label class="text-sm font-black text-emerald-950">🚀 3. 下一次改進計畫（或結業心得）：</label>
                <textarea id="step6-plan-input" rows="2" oninput="session.nextPlan=this.value" placeholder="寫下下次怎麼做得更好..."
                  class="w-full p-2.5 rounded-xl border-2 border-emerald-200 text-sm font-bold">${escapeHtml(session.nextPlan)}</textarea>
                <div class="flex flex-wrap gap-1.5">
                  ${planChips.map(c => `<button onclick="appendChipText('step6-plan-input','${c}')" class="kid-btn px-2.5 py-1 rounded-lg bg-emerald-50 border border-emerald-200 text-xs font-bold">＋ ${c}</button>`).join('')}
                </div>
              </div>
            </div>

            ${session.savedCurrentCycle ? (
              isFinalRound ? `
                <!-- 🏆 第 3 輪結業中止頒獎典禮 -->
                <div class="p-6 rounded-3xl bg-gradient-to-br from-amber-100 via-yellow-50 to-rose-100 border-4 border-amber-400 text-center space-y-3 shadow-xl fade-in">
                  <div class="text-5xl">🏆🎖️🦊🎉</div>
                  <div class="inline-block px-4 py-1 rounded-full bg-amber-500 text-white text-xs font-black">三輪探險大滿貫・任務圓滿中止！</div>
                  <h3 class="text-2xl font-black text-slate-800">恭喜 ${escapeHtml(settings.studentName)} 完成全部 3 輪自主學習！</h3>
                  <p class="text-sm font-bold text-slate-700">目前累計 <span class="text-amber-600 font-black">${settings.xp} XP</span>・獲得稱號：<span class="text-rose-600 font-black">${getRankTitle(settings.xp)}</span></p>
                  <div class="text-xs font-black text-emerald-800 bg-white/80 inline-block px-4 py-1.5 rounded-xl border border-emerald-300">${session.syncStatus}</div>
                  <div class="flex flex-wrap justify-center gap-3 pt-2">
                    <button onclick="switchMainTab('dashboard')" class="kid-btn px-6 py-3 rounded-2xl bg-sky-600 text-white font-black text-sm shadow-lg">🏆 查看我的成長紀錄</button>
                    <button onclick="resetBrandNewAdventure()" class="kid-btn px-5 py-3 rounded-2xl bg-slate-700 text-white font-black text-sm shadow">🔄 休息一下，重新開啟新一局（從第1輪開始）</button>
                  </div>
                </div>
              ` : `
                <!-- 第 1、2 輪完成畫面 -->
                <div class="p-5 rounded-3xl bg-white border-3 border-emerald-400 text-center space-y-3 fade-in">
                  <div class="text-4xl">🎉🦊☁️</div>
                  <div class="text-lg font-black text-slate-800">第 ${session.cycleNumber} / ${MAX_CYCLES} 輪循環完成！</div>
                  <div class="text-xs font-black text-emerald-800">${session.syncStatus}</div>
                  <div class="flex flex-wrap justify-center gap-3 pt-1">
                    <button onclick="startNextCycleWithPlan()" class="kid-btn px-6 py-3 rounded-2xl bg-gradient-to-r from-rose-500 to-orange-500 text-white font-black text-sm sm:text-base shadow-lg">
                      🔄 帶著新計畫開啟第 ${session.cycleNumber + 1} / ${MAX_CYCLES} 輪 →
                    </button>
                    <button onclick="switchMainTab('dashboard')" class="kid-btn px-5 py-3 rounded-2xl bg-sky-500 text-white font-black text-sm shadow">🏆 查看成長紀錄</button>
                  </div>
                </div>
              `
            ) : `
              <div class="flex justify-between items-center pt-1">
                <button onclick="goToStep(5)" class="kid-btn px-4 py-2.5 rounded-xl bg-slate-200 text-slate-800 text-xs font-black">← 回步驟 5</button>
                <button onclick="saveCycleAndSyncSheets()" class="kid-btn px-7 py-3.5 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-600 text-white font-black text-base shadow-xl">
                  ${isFinalRound ? '🏆 完成第 3 輪並上傳雲端領結業勳章！' : '☁️ 完成本輪並寫入雲端試算表！'}
                </button>
              </div>
            `}
          </div>
        `;
      }
    }

    // =========================================================================
    // 10. 步驟 2：4 種 AI 學習模式專屬工作區（視覺與互動截然不同）
    // =========================================================================
    function renderModeWorkspace(topic, mode) {
      // 【模式 1：文字精讀＋AI 教練】
      if (mode.id === 'M1') {
        return `
          <div class="p-4 sm:p-5 rounded-3xl bg-white border-3 border-rose-300 space-y-4 shadow-sm">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span class="px-3 py-1 rounded-full bg-rose-500 text-white text-xs font-black">📖 文字精讀書房（反白句子問 AI）</span>
              <div class="flex flex-wrap gap-1.5">
                <button onclick="session.highlightOn=!session.highlightOn; renderStepContent();" class="kid-btn px-3 py-1.5 rounded-xl bg-amber-100 text-amber-900 text-xs font-black">🖍️ ${session.highlightOn ? '隱藏' : '顯示'}螢光筆重點</button>
                <button onclick="speakText(TOPICS['${topic.id}'].story)" class="kid-btn px-3 py-1.5 rounded-xl bg-rose-100 text-rose-900 text-xs font-black">🔊 朗讀文章</button>
                <button onclick="askSelectedStoryText()" class="kid-btn px-3 py-1.5 rounded-xl bg-violet-600 text-white text-xs font-black shadow">✂️ 反白發問 AI</button>
              </div>
            </div>

            <div class="p-4 sm:p-5 rounded-2xl bg-rose-50/60 border-2 border-rose-200 text-sm sm:text-base leading-loose text-slate-800 ${session.highlightOn ? '' : 'no-hl'}">
              ${topic.story}
            </div>

            <div class="space-y-2">
              <div class="text-xs font-black text-rose-900">📌 本單元必考重點卡片（點喇叭可單句聆聽）：</div>
              <div class="grid sm:grid-cols-2 gap-2">
                ${topic.keyPoints.map((kp, i) => `
                  <div class="p-3 rounded-2xl bg-amber-50/80 border border-amber-200 flex items-start justify-between gap-2 text-xs sm:text-sm font-bold text-slate-800">
                    <span><b class="text-rose-600">重點 ${i + 1}：</b>${kp}</span>
                    <button onclick="speakText(TOPICS['${topic.id}'].keyPoints[${i}])" class="kid-btn px-2 py-1 rounded-lg bg-white border border-amber-300 text-xs shrink-0">🔊</button>
                  </div>
                `).join('')}
              </div>
            </div>
          </div>
        `;
      }

      // 【模式 2：互動圖鑑＋AI 導覽】
      if (mode.id === 'M2') {
        return `
          <div class="p-4 sm:p-5 rounded-3xl bg-white border-3 border-teal-400 space-y-4 shadow-sm">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span class="px-3 py-1 rounded-full bg-teal-600 text-white text-xs font-black">🖼️ 視覺互動博物館（點擊圖卡放大聽導覽）</span>
              <button onclick="speakText(TOPICS['${topic.id}'].summary)" class="kid-btn px-3 py-1.5 rounded-xl bg-teal-100 text-teal-900 text-xs font-black">🔊 導覽本單元總覽</button>
            </div>

            <div class="overflow-x-auto rounded-2xl border-2 border-teal-200 bg-teal-50/30 p-2">
              ${renderTopicInteractiveSVG(topic.id)}
            </div>

            <div id="svg-detail-banner" class="p-4 rounded-2xl bg-teal-50 border-2 border-teal-300 text-xs sm:text-sm">
              <div class="text-teal-900 font-black">👆 請點擊上方彩色圖鑑中的任一區塊！</div>
              <div class="mt-1 text-slate-600">點擊後會立即放大顯示科學原理，並自動為你語音導覽解說喔！</div>
            </div>
          </div>
        `;
      }

      // 【模式 3：互動實驗網頁（內嵌並提供全螢幕開啟 1.網頁遊戲 與 2.Padlet Arcade 實驗網頁）】
      if (mode.id === 'M3') {
        const isGame1 = session.activeWebLabTab !== 'game2';
        const currentUrl = isGame1 ? EXTERNAL_GAME_URL : (settings.padletUrl || DEFAULT_PADLET_ARCADE_URL);
        const currentTitle = isGame1 ? '1. 網頁遊戲（生態系互動實驗）' : '2. Padlet Arcade 實驗網頁';
        const tasks = [
          '我已開啟並操作「1. 網頁遊戲」或「2. Padlet Arcade 實驗網頁」',
          '我觀察到改變條件或關卡互動後，畫面結果跟著產生變化',
          '我能用一句話向 AI 小幫手回報我的實驗發現'
        ];
        const doneCnt = session.webLabChecks.filter(Boolean).length;
        return `
          <div class="p-4 sm:p-5 rounded-3xl bg-slate-800 border-3 border-violet-400 space-y-4">
            <!-- 雙實驗網頁切換列 + 全螢幕新分頁按鈕 -->
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="flex flex-wrap gap-2">
                <button onclick="session.activeWebLabTab='game1'; renderStepContent();"
                  class="kid-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-black border-2 ${isGame1 ? 'bg-amber-400 text-slate-950 border-amber-300 shadow-lg' : 'bg-slate-900 text-violet-200 border-violet-700 hover:border-violet-400'}">
                  🕹️ 1. 網頁遊戲（ecosystem/5.html）
                </button>
                <button onclick="session.activeWebLabTab='game2'; renderStepContent();"
                  class="kid-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-black border-2 ${!isGame1 ? 'bg-pink-500 text-white border-pink-300 shadow-lg' : 'bg-slate-900 text-violet-200 border-violet-700 hover:border-violet-400'}">
                  🎲 2. Padlet Arcade 實驗網頁
                </button>
              </div>
              <a href="${escapeHtml(currentUrl)}" target="_blank" rel="noopener noreferrer"
                class="kid-btn px-4 py-2 rounded-xl bg-gradient-to-r from-amber-400 to-orange-500 text-slate-950 text-xs sm:text-sm font-black shadow-lg">
                🚀 全螢幕新分頁開啟「${isGame1 ? '網頁遊戲' : 'Padlet Arcade'}」 ↗
              </a>
            </div>

            ${!isGame1 ? `
              <!-- Padlet Arcade 網址自訂列（方便老師貼上指定 Padlet Arcade 遊戲連結） -->
              <div class="p-3 rounded-2xl bg-slate-900/90 border border-pink-500/60 flex flex-wrap items-center gap-2">
                <span class="text-xs font-black text-pink-300">🔗 Padlet Arcade 網址：</span>
                <input type="text" id="padlet-url-input" value="${escapeHtml(settings.padletUrl || DEFAULT_PADLET_ARCADE_URL)}"
                  onchange="settings.padletUrl=this.value.trim()||DEFAULT_PADLET_ARCADE_URL; saveSettings(); renderStepContent();"
                  placeholder="貼上 Padlet Arcade 實驗網頁網址..."
                  class="flex-1 min-w-[200px] px-3 py-1.5 rounded-xl bg-white text-slate-900 text-xs font-bold" />
                <button onclick="const v=document.getElementById('padlet-url-input').value.trim(); if(v){settings.padletUrl=v; saveSettings(); showToast('✅ 已更新 Padlet Arcade 網址！','success'); renderStepContent();}"
                  class="kid-btn px-3 py-1.5 rounded-xl bg-pink-500 text-white text-xs font-black">套用網址</button>
              </div>
            ` : ''}

            <!-- 內嵌互動實驗網頁 -->
            <div class="rounded-2xl overflow-hidden border-2 border-violet-500 bg-white">
              <div class="px-3 py-1.5 bg-violet-950 text-violet-200 text-[11px] font-bold flex flex-wrap justify-between items-center gap-2">
                <span>目前內嵌：${currentTitle}（${escapeHtml(currentUrl)}）</span>
                <a href="${escapeHtml(currentUrl)}" target="_blank" rel="noopener noreferrer" class="underline text-amber-300 font-black">若無法顯示請點此全螢幕開啟 ↗</a>
              </div>
              <iframe src="${escapeHtml(currentUrl)}" title="${currentTitle}" class="w-full h-[460px] sm:h-[520px]" allow="fullscreen" allowfullscreen></iframe>
            </div>

            <!-- 實驗任務回報區（賺 XP） -->
            <div class="p-4 rounded-2xl bg-slate-900/90 border-2 border-violet-500/70 space-y-3">
              <div class="flex items-center justify-between">
                <span class="text-sm font-black text-amber-300">🎯 網頁實驗闖關清單（已完成 ${doneCnt} / 3）</span>
                <span class="text-xs font-black text-emerald-400">全部勾選＋回報拿 +30 XP！</span>
              </div>
              <div class="space-y-2">
                ${tasks.map((t, i) => `
                  <label class="flex items-center gap-2.5 p-2.5 rounded-xl bg-slate-800 border border-slate-700 cursor-pointer text-xs sm:text-sm font-bold text-slate-100">
                    <input type="checkbox" ${session.webLabChecks[i] ? 'checked' : ''} onchange="toggleWebLabCheck(${i})" class="w-5 h-5 accent-amber-400" />
                    <span>${t}</span>
                  </label>
                `).join('')}
              </div>
              <div class="flex flex-wrap sm:flex-nowrap gap-2">
                <input type="text" id="weblab-note" value="${escapeHtml(session.webLabNote)}" oninput="session.webLabNote=this.value"
                  placeholder="寫下你在網頁遊戲或 Padlet Arcade 實驗裡發現的規律..."
                  class="flex-1 px-3 py-2 rounded-xl bg-white text-slate-900 text-xs sm:text-sm font-bold" />
                <button onclick="submitWebLabDiscovery()" class="kid-btn px-4 py-2 rounded-xl bg-emerald-500 text-white text-xs sm:text-sm font-black shrink-0">
                  ⚡ 回報發現給 AI (+30 XP)
                </button>
              </div>
            </div>
          </div>
        `;
      }

      // 【模式 4：實體動手實驗（材料勾選單＋步驟打勾進度條＋AI 認證）】
      const exp = topic.experiment;
      const stepDone = session.labStepChecks.filter(Boolean).length;
      const pct = Math.round((stepDone / exp.steps.length) * 100);
      return `
        <div class="p-4 sm:p-5 rounded-3xl bg-white border-3 border-emerald-400 space-y-4 shadow-sm">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <span class="px-3 py-1 rounded-full bg-emerald-600 text-white text-xs font-black">🔬 實體操作實驗紀錄單</span>
              <h3 class="text-base sm:text-lg font-black text-emerald-950 mt-1">${exp.title}</h3>
            </div>
            <button onclick="speakText(TOPICS['${topic.id}'].experiment.steps.join('。'))" class="kid-btn px-3 py-1.5 rounded-xl bg-emerald-100 text-emerald-900 text-xs font-black">🔊 朗讀步驟</button>
          </div>

          <div class="p-3.5 rounded-2xl bg-emerald-50/70 border border-emerald-200 space-y-2">
            <div class="text-xs font-black text-emerald-900">🧰 步驟 A：先勾選準備好的實體材料：</div>
            <div class="grid sm:grid-cols-2 gap-2">
              ${exp.materials.map((m, i) => `
                <label class="flex items-center gap-2 p-2 rounded-xl bg-white border border-emerald-200 cursor-pointer text-xs font-bold">
                  <input type="checkbox" ${session.labMatChecks[i] ? 'checked' : ''} onchange="session.labMatChecks[${i}]=!session.labMatChecks[${i}]; renderStepContent();" class="w-4 h-4 accent-emerald-600" />
                  <span>${m}</span>
                </label>
              `).join('')}
            </div>
          </div>

          <div class="space-y-2">
            <div class="flex justify-between items-center text-xs font-black text-emerald-900">
              <span>🧪 步驟 B：照著動手做，做完一步就打勾！</span>
              <span>進度：${pct}%</span>
            </div>
            <div class="w-full h-3 bg-emerald-100 rounded-full overflow-hidden">
              <div class="h-full bg-emerald-500 transition-all" style="width:${pct}%"></div>
            </div>
            <div class="space-y-2">
              ${exp.steps.map((s, i) => `
                <label class="flex items-start gap-2.5 p-3 rounded-2xl border-2 cursor-pointer text-xs sm:text-sm font-bold ${session.labStepChecks[i] ? 'bg-emerald-50 border-emerald-400 text-emerald-950' : 'bg-slate-50 border-slate-200'}">
                  <input type="checkbox" ${session.labStepChecks[i] ? 'checked' : ''} onchange="toggleLabStep(${i})" class="w-5 h-5 mt-0.5 accent-emerald-600" />
                  <span><b class="text-emerald-700">第 ${i+1} 步：</b>${s}</span>
                </label>
              `).join('')}
            </div>
          </div>

          <div class="p-3.5 rounded-2xl bg-amber-50 border-2 border-amber-200 space-y-2">
            <div class="text-xs font-black text-amber-900">📝 步驟 C：點一下你的實驗觀察，請 AI 教授認證（+20 XP）：</div>
            <div class="flex flex-wrap gap-2">
              ${exp.promptChips.map(chip => `
                <button onclick="document.getElementById('step2-custom-q').value='我的實體實驗發現：${chip}'; addXP(20,'實體實驗回報！'); runAiBreakdown('custom');"
                  class="kid-btn px-3 py-1.5 rounded-xl bg-white hover:bg-emerald-100 border-2 border-emerald-300 text-xs font-black text-emerald-900">
                  ✨ ${chip}
                </button>
              `).join('')}
            </div>
          </div>
        </div>
      `;
    }

    // 4 個單元專屬互動 SVG 圖鑑
    function renderTopicInteractiveSVG(topicId) {
      if (topicId === 'T1') {
        return `
          <svg viewBox="0 0 720 220" class="w-full min-w-[520px] h-auto select-none">
            <rect width="720" height="220" rx="16" fill="#F0F9FF"/>
            <g class="svg-hotspot" onclick="inspectSvgHotspot('🏞️ 河流上游（V型谷）','地勢陡峭、河道狹窄、水流湍急！侵蝕作用最強，河床常見有稜角的巨大石塊與V型谷。')">
              <polygon points="15,190 95,35 200,190" fill="#86EFAC" stroke="#16A34A" stroke-width="3"/>
              <path d="M95,35 L130,130 L175,160" fill="none" stroke="#0284C7" stroke-width="8" stroke-linecap="round"/>
              <text x="105" y="180" text-anchor="middle" fill="#14532D" font-size="14" font-weight="900">① 上游：坡陡水急</text>
              <text x="105" y="200" text-anchor="middle" fill="#0369A1" font-size="11" font-weight="900">👆 點我看V型谷</text>
            </g>
            <g class="svg-hotspot" onclick="inspectSvgHotspot('🌀 河流中游（曲流＋鵝卵石）','坡度稍緩、河道變寬，石頭磨成圓滑的鵝卵石！轉彎處「凹岸水流快→侵蝕強；凸岸水流慢→堆積強」。')">
              <rect x="220" y="25" width="240" height="175" rx="16" fill="#FEF9C3" stroke="#CA8A04" stroke-width="3"/>
              <path d="M240,80 Q320,30 340,105 T440,130" fill="none" stroke="#0EA5E9" stroke-width="20" stroke-linecap="round"/>
              <text x="340" y="52" text-anchor="middle" fill="#DC2626" font-size="12" font-weight="900">凹岸（水急侵蝕）</text>
              <text x="340" y="160" text-anchor="middle" fill="#15803D" font-size="12" font-weight="900">凸岸（水慢堆積）</text>
              <text x="340" y="185" text-anchor="middle" fill="#854D0E" font-size="12" font-weight="900">② 中游：曲流與鵝卵石 👆</text>
            </g>
            <g class="svg-hotspot" onclick="inspectSvgHotspot('🏖️ 河流下游與出海口（三角洲）','地勢平坦、河道寬廣、水流緩慢，堆積作用最明顯，大量細沙泥土在出海口堆積成三角洲！')">
              <rect x="480" y="25" width="220" height="175" rx="16" fill="#E0F2FE" stroke="#0284C7" stroke-width="3"/>
              <polygon points="520,110 660,55 660,165" fill="#FDE68A" stroke="#D97706" stroke-width="2.5"/>
              <text x="590" y="115" text-anchor="middle" fill="#92400E" font-size="15" font-weight="900">三角洲</text>
              <text x="590" y="185" text-anchor="middle" fill="#0C4A6E" font-size="12" font-weight="900">③ 下游：寬廣堆積 👆</text>
            </g>
          </svg>`;
      }
      if (topicId === 'T2') {
        return `
          <svg viewBox="0 0 720 220" class="w-full min-w-[520px] h-auto select-none">
            <rect width="720" height="220" rx="16" fill="#ECFEFF"/>
            <g class="svg-hotspot" onclick="inspectSvgHotspot('🌊 海蝕地形（侵蝕作用）','海浪日夜拍打海岸岩石形成！教材例子：蘭嶼情人洞、澎湖七美海蝕平臺、瑞芳象鼻岩海蝕拱門。')">
              <rect x="20" y="20" width="210" height="180" rx="18" fill="#FEF3C7" stroke="#D97706" stroke-width="3"/>
              <path d="M55,150 L55,70 Q125,40 195,70 L195,150 L160,150 Q125,95 90,150 Z" fill="#B45309"/>
              <text x="125" y="175" text-anchor="middle" fill="#78350F" font-size="14" font-weight="900">海蝕洞／拱門／平臺</text>
              <text x="125" y="193" text-anchor="middle" fill="#EA580C" font-size="11" font-weight="900">👆 點我看海蝕例子</text>
            </g>
            <g class="svg-hotspot" onclick="inspectSvgHotspot('🏖️ 海積地形（堆積作用）','泥沙經海水搬運並堆積而成！教材例子：福隆海水浴場沙灘、臺東金樽陸連島、臺南新浮崙汕。')">
              <rect x="255" y="20" width="210" height="180" rx="18" fill="#FFFBEB" stroke="#0284C7" stroke-width="3"/>
              <path d="M275,145 Q360,95 445,145 Z" fill="#FCD34D" stroke="#D97706" stroke-width="2"/>
              <text x="360" y="175" text-anchor="middle" fill="#0C4A6E" font-size="14" font-weight="900">沙灘／陸連島／沙洲</text>
              <text x="360" y="193" text-anchor="middle" fill="#0284C7" font-size="11" font-weight="900">👆 點我看海積例子</text>
            </g>
            <g class="svg-hotspot" onclick="inspectSvgHotspot('🏞️ 臺灣地景保育區','為保護珍貴特殊地形，臺灣設立「國家公園、自然保留區、地質公園」，讓我們認識、理解並保護環境！')">
              <rect x="490" y="20" width="210" height="180" rx="18" fill="#ECFDF5" stroke="#059669" stroke-width="3"/>
              <text x="595" y="95" text-anchor="middle" font-size="42">🌲🛡️🌊</text>
              <text x="595" y="145" text-anchor="middle" fill="#065F46" font-size="14" font-weight="900">國家公園・地質公園</text>
              <text x="595" y="175" text-anchor="middle" fill="#047857" font-size="11" font-weight="900">👆 點我看保育目的</text>
            </g>
          </svg>`;
      }
      if (topicId === 'T3') {
        return `
          <svg viewBox="0 0 740 230" class="w-full min-w-[540px] h-auto select-none">
            <g class="svg-hotspot" onclick="inspectSvgHotspot('🪨 沉積岩（含北投唭哩岸石）','碎屑堆積壓縮形成、常有層理！包含頁岩（黑灰易碎）、石灰岩（方解石組成）、砂岩（北投唭哩岸石就是堅硬耐火的石英砂岩）！')">
              <rect x="10" y="12" width="175" height="205" rx="18" fill="#FFFBEB" stroke="#F59E0B" stroke-width="3"/>
              <path d="M40,100 Q97,55 155,100 Q155,145 97,150 Q40,145 40,100 Z" fill="#FDBA74" stroke="#B45309" stroke-width="2.5"/>
              <path d="M52,102 Q97,90 142,102" fill="none" stroke="#C2410C" stroke-width="3"/>
              <text x="97" y="178" text-anchor="middle" fill="#78350F" font-size="14" font-weight="900">沉積岩・唭哩岸石</text>
              <text x="97" y="200" text-anchor="middle" fill="#D97706" font-size="11" font-weight="900">👆 頁岩/石灰岩/砂岩</text>
            </g>
            <g class="svg-hotspot" onclick="inspectSvgHotspot('🌋 火成岩（花崗岩/玄武岩/安山岩）','岩漿冷卻凝固形成！玄武岩＝流出地表快冷；花崗岩＝地殼內慢冷（含黑雲母、石英、長石三色結晶）；安山岩＝灰黑帶白結晶。')">
              <rect x="195" y="12" width="175" height="205" rx="18" fill="#FFF1F2" stroke="#F43F5E" stroke-width="3"/>
              <polygon points="282,55 335,90 325,145 240,145 230,90" fill="#E5E7EB" stroke="#475569" stroke-width="2.5"/>
              <circle cx="270" cy="95" r="5" fill="#1E293B"/><circle cx="298" cy="105" r="5" fill="#FB7185"/><circle cx="280" cy="122" r="5" fill="#FFFFFF" stroke="#94A3B8"/>
              <text x="282" y="178" text-anchor="middle" fill="#881337" font-size="14" font-weight="900">火成岩・花崗岩</text>
              <text x="282" y="200" text-anchor="middle" fill="#E11D48" font-size="11" font-weight="900">👆 岩漿冷卻三兄弟</text>
            </g>
            <g class="svg-hotspot" onclick="inspectSvgHotspot('✨ 變質岩（大理岩/板岩/花崗片麻岩）','岩石長期受高溫高壓變質！配對必背：石灰岩→大理岩；頁岩/泥岩→板岩；花崗岩→花崗片麻岩。')">
              <rect x="380" y="12" width="170" height="205" rx="18" fill="#F0F9FF" stroke="#0284C7" stroke-width="3"/>
              <rect x="422" y="60" width="85" height="85" rx="14" fill="#FFFFFF" stroke="#0284C7" stroke-width="2.5"/>
              <path d="M430,95 Q465,115 500,88" fill="none" stroke="#94A3B8" stroke-width="2.5"/>
              <text x="465" y="178" text-anchor="middle" fill="#0C4A6E" font-size="14" font-weight="900">變質岩・大理岩</text>
              <text x="465" y="200" text-anchor="middle" fill="#0284C7" font-size="11" font-weight="900">👆 高溫高壓變身</text>
            </g>
            <g class="svg-hotspot" onclick="inspectSvgHotspot('📏 礦物硬度與特性','互刮比硬度：石英（水晶）最硬，可刮傷方解石與滑石！滑石最軟摸起來很光滑，硫黃有特殊氣味。')">
              <rect x="560" y="12" width="170" height="205" rx="18" fill="#F5F3FF" stroke="#7C3AED" stroke-width="3"/>
              <rect x="580" y="45" width="130" height="28" rx="8" fill="#EDE9FE"/><text x="645" y="64" text-anchor="middle" fill="#4C1D95" font-size="12" font-weight="900">滑石（最軟光滑）</text>
              <rect x="580" y="85" width="130" height="28" rx="8" fill="#DDD6FE"/><text x="645" y="104" text-anchor="middle" fill="#4C1D95" font-size="12" font-weight="900">方解石（石灰岩）</text>
              <rect x="580" y="125" width="130" height="28" rx="8" fill="#7C3AED"/><text x="645" y="144" text-anchor="middle" fill="#FFFFFF" font-size="12" font-weight="900">石英（水晶最硬）</text>
              <text x="645" y="195" text-anchor="middle" fill="#6D28D9" font-size="11" font-weight="900">👆 點我看礦物口訣</text>
            </g>
          </svg>`;
      }
      return `
        <svg viewBox="0 0 720 220" class="w-full min-w-[520px] h-auto select-none">
          <g class="svg-hotspot" onclick="inspectSvgHotspot('🌱 土壤形成與保護','土壤由「岩石風化碎屑」＋「腐植質」經長時間形成！坡地植樹造林與開發前環境評估能保護土壤。')">
            <rect x="15" y="20" width="215" height="180" rx="18" fill="#ECFDF5" stroke="#10B981" stroke-width="3"/>
            <rect x="35" y="85" width="175" height="35" rx="6" fill="#78350F"/><text x="122" y="108" text-anchor="middle" fill="#FEF3C7" font-size="12" font-weight="900">表土（含腐植質）</text>
            <rect x="35" y="125" width="175" height="35" rx="6" fill="#D97706"/><text x="122" y="148" text-anchor="middle" fill="#FFFFFF" font-size="12" font-weight="900">岩石風化碎屑</text>
            <text x="122" y="185" text-anchor="middle" fill="#065F46" font-size="12" font-weight="900">① 土壤形成 👆</text>
          </g>
          <g class="svg-hotspot" onclick="inspectSvgHotspot('🦕 三大化石分類','遺骸化石（琥珀蚊子、骨骼）、印模化石（貝殼印模）、痕跡化石（恐龍腳印）！')">
            <rect x="250" y="20" width="215" height="180" rx="18" fill="#FEF3C7" stroke="#D97706" stroke-width="3"/>
            <text x="357" y="85" text-anchor="middle" font-size="34">🦟 🐚 🐾</text>
            <text x="357" y="125" text-anchor="middle" fill="#78350F" font-size="13" font-weight="900">遺骸・印模・痕跡</text>
            <text x="357" y="185" text-anchor="middle" fill="#B45309" font-size="12" font-weight="900">② 化石三兄弟 👆</text>
          </g>
          <g class="svg-hotspot" onclick="inspectSvgHotspot('🌋 地震構造與防災','震源＝地底斷裂處；震央＝正上方地表；垂直距離＝地震深度。震度看搖晃、芮氏規模看能量！口訣：趴下、掩護、穩住。')">
            <rect x="485" y="20" width="220" height="180" rx="18" fill="#FFF1F2" stroke="#E11D48" stroke-width="3"/>
            <line x1="505" y1="75" x2="685" y2="75" stroke="#16A34A" stroke-width="5"/>
            <circle cx="595" cy="75" r="7" fill="#E11D48"/><text x="640" y="65" fill="#9F1239" font-size="12" font-weight="900">震央(地表)</text>
            <line x1="595" y1="82" x2="595" y2="145" stroke="#E11D48" stroke-width="2" stroke-dasharray="4"/>
            <circle cx="595" cy="145" r="9" fill="#F59E0B" stroke="#B45309" stroke-width="2"/><text x="642" y="150" fill="#B45309" font-size="12" font-weight="900">震源(地底)</text>
            <text x="595" y="185" text-anchor="middle" fill="#881337" font-size="12" font-weight="900">③ 震源/震央/規模 👆</text>
          </g>
        </svg>`;
    }

    function inspectSvgHotspot(title, desc) {
      const b = document.getElementById('svg-detail-banner');
      if (b) b.innerHTML = `<div class="text-teal-900 font-black">${title}</div><div class="mt-1 text-slate-700">${desc}</div>`;
      speakText(title + '。' + desc);
    }

    function toggleWebLabCheck(i) {
      session.webLabChecks[i] = !session.webLabChecks[i];
      renderStepContent();
    }

    function submitWebLabDiscovery() {
      const note = session.webLabNote.trim() || '我完成了互動實驗網頁的操作並觀察到系統變化！';
      addXP(30, '完成互動實驗網頁回報！');
      const inp = document.getElementById('step2-custom-q');
      if (inp) inp.value = `我在互動實驗網頁的發現：${note}`;
      runAiBreakdown('custom');
    }

    function toggleLabStep(i) {
      session.labStepChecks[i] = !session.labStepChecks[i];
      if (session.labStepChecks[i]) addXP(5, `完成實體實驗第 ${i + 1} 步！`);
      renderStepContent();
    }

    // =========================================================================
    // 11. 測驗互動、錯題訂正與 AI 呼叫
    // =========================================================================
    function selectTopic(tId) {
      session.topicId = tId;
      session.activeQuestions = null;
      session.quizAnswers = {};
      session.quizConf = {};
      session.quizSubmitted = false;
      session.retryAnswers = {};
      session.retryFixed = {};
      session.aiBreakdownReply = '';
      renderProgressBar();
      renderStepContent();
    }

    function toggleGoalSticker(g) {
      const idx = session.goals.indexOf(g);
      if (idx >= 0) session.goals.splice(idx, 1); else session.goals.push(g);
      renderStepContent();
    }

    function rerollQuestions() {
      session.activeQuestions = null;
      session.quizAnswers = {};
      session.quizConf = {};
      ensureActiveQuestions();
      showToast('🎲 已換一組全新是非＋選擇題！', 'info');
      renderStepContent();
    }

    function speakQuestion(qIdx) {
      const q = ensureActiveQuestions().all[qIdx];
      if (q) speakText(q.q);
    }

    function renderQuestionCard(q, qIdx) {
      const confOpts = [
        { id: 'high', label: '😎 很有把握', cls: 'bg-emerald-100 text-emerald-900 border-emerald-400' },
        { id: 'mid',  label: '🤔 不太確定', cls: 'bg-amber-100 text-amber-900 border-amber-400' },
        { id: 'guess',label: '🎲 用猜的',   cls: 'bg-rose-100 text-rose-900 border-rose-400' }
      ];
      const chosen = session.quizAnswers[qIdx];
      const conf = session.quizConf[qIdx];
      const locked = session.quizSubmitted;
      return `
        <div class="p-4 rounded-2xl bg-white border-2 border-blue-200 space-y-3 shadow-sm">
          <div class="flex items-start justify-between gap-2">
            <div class="font-black text-sm sm:text-base text-slate-800">${q.q}</div>
            <button onclick="speakQuestion(${qIdx})" class="kid-btn px-2.5 py-1 rounded-lg bg-amber-100 text-amber-900 text-xs font-black shrink-0">🔊</button>
          </div>
          <div class="flex flex-wrap items-center gap-1.5 bg-slate-50 p-2 rounded-xl">
            <span class="text-xs font-black text-slate-500">把握度：</span>
            ${confOpts.map(c => `
              <button onclick="if(!session.quizSubmitted){session.quizConf[${qIdx}]='${c.id}'; renderStepContent();}"
                class="kid-btn px-2.5 py-1 rounded-lg border text-xs font-black ${conf === c.id ? c.cls + ' ring-2 ring-slate-400' : 'bg-white text-slate-500 border-slate-200'}">${c.label}</button>
            `).join('')}
          </div>
          <div class="grid ${q.qType === 'tf' ? 'grid-cols-2' : 'sm:grid-cols-2'} gap-2">
            ${q.options.map((opt, oIdx) => {
              const label = q.qType === 'tf' ? opt : `${['A','B','C','D'][oIdx]}. ${opt}`;
              let cls = chosen === oIdx ? 'bg-blue-600 text-white border-blue-700 shadow' : 'bg-blue-50/40 hover:bg-blue-100 text-slate-800 border-blue-200';
              if (locked) {
                if (oIdx === q.ans) cls = 'bg-emerald-500 text-white border-emerald-600';
                else if (chosen === oIdx && oIdx !== q.ans) cls = 'bg-rose-500 text-white border-rose-600';
              }
              return `<button onclick="if(!session.quizSubmitted){session.quizAnswers[${qIdx}]=${oIdx}; renderStepContent();}"
                class="kid-btn text-left p-3 rounded-xl border-2 text-xs sm:text-sm font-black ${cls}">${label}</button>`;
            }).join('')}
          </div>
        </div>
      `;
    }

    function submitStep4Quiz() {
      const qPack = ensureActiveQuestions();
      for (let i = 0; i < qPack.all.length; i++) {
        if (session.quizAnswers[i] === undefined) return showToast(`第 ${i + 1} 題還沒作答喔！`, 'warn');
        if (!session.quizConf[i]) session.quizConf[i] = 'mid';
      }
      let bOk = 0, vOk = 0;
      qPack.basic.forEach((q, i) => { if (session.quizAnswers[i] === q.ans) bOk++; });
      qPack.variant.forEach((q, i) => { if (session.quizAnswers[i + 2] === q.ans) vOk++; });
      session.basicScore = Math.round((bOk / 2) * 100);
      session.variantScore = Math.round((vOk / 2) * 100);
      session.totalScore = Math.round(((bOk + vOk) / 4) * 100);
      session.quizSubmitted = true;
      const earned = (bOk + vOk) * 15 + (session.totalScore === 100 ? 20 : 0);
      addXP(earned, `測驗得分 ${session.totalScore} 分！`);
      renderStepContent();
    }

    function retryWrongQuestion(qIdx, oIdx) {
      const q = ensureActiveQuestions().all[qIdx];
      session.retryAnswers[qIdx] = oIdx;
      if (oIdx === q.ans) {
        if (!session.retryFixed[qIdx]) addXP(15, '錯題破案訂正成功！');
        session.retryFixed[qIdx] = true;
      } else {
        showToast('再看一次黃色框框的「第一個出錯點」線索！', 'warn');
      }
      renderStepContent();
    }

    function buildMetacogSummary(qs, ansMap, confMap) {
      let hw = [];
      qs.forEach((q, i) => { if ((confMap[i] || 'mid') === 'high' && ansMap[i] !== q.ans) hw.push(i + 1); });
      return hw.length
        ? `<div class="p-3 rounded-xl bg-rose-100 text-rose-900 text-xs font-black">⚠️ 抓到盲點：第 ${hw.join('、')} 題「很有把握卻答錯」，快去步驟 5 破案！</div>`
        : `<div class="p-3 rounded-xl bg-emerald-100 text-emerald-900 text-xs font-black">🌟 很棒！你對自己會不會的判斷非常準確！</div>`;
    }

    function askSelectedStoryText() {
      const sel = window.getSelection ? window.getSelection().toString().trim() : '';
      if (!sel) return showToast('請先反白文章裡的一段字再按喔！', 'warn');
      document.getElementById('step2-custom-q').value = `這句「${sel}」是什麼意思？`;
      runAiBreakdown('custom');
    }

    async function runAiBreakdown(kind) {
      const topic = TOPICS[session.topicId];
      const customVal = document.getElementById('step2-custom-q')?.value.trim() || '';
      const labels = { example: '🍎 生活例子', keypoints: '📌 3 個重點', steps: '🪜 1-2-3 步驟', custom: '✨ 專屬解答' };
      session.aiBreakdownType = labels[kind] || '✨ AI 拆解';
      session.aiBreakdownReply = '⏳ 小狐狸思考中...';
      renderStepContent();
      const prompts = {
        example: `用一個小學生看過的生活例子解釋「${topic.title}」。`,
        keypoints: `把「${topic.title}」整理成 3 個好背的重點。`,
        steps: `把「${topic.title}」拆成 1-2-3 判斷步驟。`,
        custom: customVal || `用最簡單的話解釋「${topic.title}」。`
      };
      const fallbacks = {
        example: () => `🍎【生活例子】\n${topic.summary}\n想像一下日常生活裡的現象，抓住關鍵特徵就不會搞混喔！`,
        keypoints: () => `📌【必考 3 重點】\n1️⃣ ${topic.keyPoints[0]}\n2️⃣ ${topic.keyPoints[1]}\n3️⃣ ${topic.keyPoints[2]}`,
        steps: () => `🪜【1-2-3 判斷步驟】\n1. 先圈題目關鍵字（地形/岩石/地震名詞）\n2. 對照規則：${topic.keyPoints[0]}\n3. 檢查是非題有沒有「只有、完全沒有」的陷阱字！`,
        custom: () => `🦊 小狐狸解答「${customVal || topic.title}」：\n關鍵在：${topic.keyPoints[0]}；另外記得：${topic.keyPoints[1]}！`
      };
      session.aiBreakdownReply = await callGeminiWithFallback('你是國小六年級自然科溫柔導師，用簡潔白話與表情符號回覆。', topic, prompts[kind], fallbacks[kind]);
      renderStepContent();
    }

    async function runStep3AiCheck(mode) {
      if (!session.outputText.trim()) return showToast('請先用說的、打字或點積木喔！', 'warn');
      const topic = TOPICS[session.topicId];
      session.outputAiMode = mode;
      session.outputAiReply = '⏳ 聆聽中...';
      renderStepContent();
      addXP(20, '完成主動輸出！');
      const sys = mode === 'feynman'
        ? '你扮演好奇但完全不懂自然的國小二年級小朋友，先稱讚聽懂的地方，一次只問一個簡單問題。'
        : '你是國小自然老師，把學生回答分成「✅ 說對的」和「🔍 還可以補上的重點（先給小提示）」。';
      session.outputAiReply = await callGeminiWithFallback(sys, topic, session.outputText, () =>
        mode === 'feynman'
          ? `🧒（二年級小弟弟）：「哇～我聽懂一點了！大哥哥／大姊姊，那你可以舉一個臺灣的真實例子讓我更懂『${topic.title}』嗎？」`
          : `✅ 你抓到核心方向了！\n🔍 小提示：別忘了「${topic.keyPoints[1]}」也是必考重點喔！`
      );
      renderStepContent();
    }

    async function askAiDetectiveForWrong(qIdx) {
      const topic = TOPICS[session.topicId];
      const q = ensureActiveQuestions().all[qIdx];
      session.detectiveReplies[qIdx] = '⏳ AI 偵探調查中...';
      renderStepContent();
      session.detectiveReplies[qIdx] = await callGeminiWithFallback(
        '你是錯題偵探老師，只點出第一個出錯點並給一個生活小提示，不直接說破答案。',
        topic,
        `題目：${q.q}\n誤選：${q.options[session.quizAnswers[qIdx]]}`,
        () => `💡 生活線索：${q.firstErrorHint}\n👉 試著用「${q.method}」再選一次！`
      );
      renderStepContent();
    }

    async function callGeminiWithFallback(systemPrompt, topic, userQuery, fallbackFn) {
      try {
        const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${encodeURIComponent(DEFAULT_GEMINI_API_KEY)}`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            contents: [{ parts: [{ text: `單元：${topic.title}\n重點：${topic.keyPoints.join('；')}\n學生輸入：${userQuery}` }] }],
            systemInstruction: { parts: [{ text: systemPrompt }] }
          })
        });
        if (res.ok) {
          const data = await res.json();
          const txt = data?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (txt) return txt.trim();
        }
      } catch (e) {}
      return fallbackFn();
    }

    // =========================================================================
    // 12. 雲端試算表寫入（AI六步自主學習紀錄）、連線設定彈窗與第 3 輪結業特效
    // =========================================================================
    function saveCycleAndSyncSheets() {
      const topic = TOPICS[session.topicId];
      const mode = LEARNING_MODES[session.modeId];
      const rec = {
        id: 'CYC_' + Date.now(),
        timestamp: new Date().toLocaleString('zh-TW', { hour12: false }),
        studentName: settings.studentName || '探險小隊長',
        cycleNumber: session.cycleNumber,
        topicId: topic.id,
        topicName: topic.title,
        modeName: mode.shortName,
        goals: session.goals.join(' / '),
        learningOrder: '六步循環（3輪大滿貫制）',
        planMinutes: session.planMinutes,
        outputSummary: (session.outputText || '（口頭完成）').slice(0, 200),
        basicScore: session.basicScore,
        variantScore: session.variantScore,
        totalScore: session.totalScore,
        wrongFixed: `${Object.values(session.retryFixed).filter(Boolean).length} 題已訂正`,
        selfEvalStars: session.selfEvalStars,
        difficultyNote: session.difficultyNote || '無特別困難',
        nextPlan: session.nextPlan || (session.cycleNumber >= MAX_CYCLES ? '完成全部 3 輪大滿貫！' : '繼續挑戰下一輪！'),
        durationSec: Math.max(10, Math.round((Date.now() - session.startTime) / 1000))
      };

      records.unshift(rec);
      persistRecords();
      session.savedCurrentCycle = true;
      session.syncStatus = '⏳ 正在寫入 Google 試算表「AI六步自主學習紀錄」...';
      addXP(session.cycleNumber >= MAX_CYCLES ? 50 : 30, `完成第 ${session.cycleNumber} 輪！`);
      if (session.cycleNumber >= MAX_CYCLES) {
        playCheerTone('win');
        launchConfetti();
      }
      renderStepContent();

      pushRecordToGoogleSheets(rec).then(ok => {
        session.syncStatus = ok
          ? '☁️ 已傳送至試算表「AI六步自主學習紀錄」！（若未出現請點右上角「☁️ 連線」更新部署網址）'
          : '⚠️ 尚未設定有效的 Apps Script 網址，已先存於本機！請點右上角「☁️ 連線」設定。';
        if (session.step === 6) renderStepContent();
      });
    }

    async function pushRecordToGoogleSheets(rec) {
      const url = (settings.webappUrl || '').trim();
      if (!url || !url.includes('/exec')) return false;
      const payloadStr = JSON.stringify({ action: 'append', sheetName: TARGET_SHEET_NAME, record: rec });
      try {
        // 通道 1：標準 POST 寫入（no-cors 避免 GAS 重新導向 CORS 阻擋）
        await fetch(url, {
          method: 'POST',
          mode: 'no-cors',
          headers: { 'Content-Type': 'text/plain;charset=utf-8' },
          body: payloadStr
        });
        // 通道 2：GET 備援寫入（Code.gs 內建依 record.id 自動去重，確保 100% 寫入工作表）
        const getUrl = `${url}?action=append&payload=${encodeURIComponent(payloadStr)}`;
        if (getUrl.length < 7500) {
          fetch(getUrl, { method: 'GET', mode: 'no-cors' }).catch(() => {});
        }
        return true;
      } catch (e) {
        return false;
      }
    }

    async function pullFromGoogleSheets() {
      const url = (settings.webappUrl || '').trim();
      if (!url || !url.includes('/exec')) return showToast('請先點「⚙️ 設定雲端網址」貼上 Apps Script 網址！', 'warn');
      try {
        const res = await fetch(`${url}?action=list`);
        const data = await res.json();
        if (data && Array.isArray(data.records)) {
          const map = new Map(records.map(r => [r.id, r]));
          data.records.forEach(r => { if (r.id) map.set(r.id, r); });
          records = Array.from(map.values());
          persistRecords();
          renderDashboard();
          showToast(`☁️ 成功同步 ${data.records.length} 筆雲端成績！`, 'success');
        }
      } catch (e) {
        showToast('無法讀取雲端資料，請確認 Apps Script 已重新部署且權限設為「所有人」！', 'warn');
      }
    }

    function openCloudSettingsModal() {
      openModal('☁️ Google 試算表連線設定（AI六步自主學習紀錄）', `
        <div class="text-xs sm:text-sm space-y-2 text-slate-700">
          <p class="font-bold">目標試算表 ID：<code class="bg-slate-100 px-1.5 py-0.5 rounded">${TARGET_SPREADSHEET_ID}</code></p>
          <p class="font-bold">工作表名稱：<code class="bg-amber-100 px-1.5 py-0.5 rounded text-amber-900">${TARGET_SHEET_NAME}</code></p>
          <p class="text-xs text-rose-600 font-bold">⚠️ 若成績沒上傳，請在試算表「擴充功能 → Apps Script」貼上新版 Code.gs，點擊「部署 → 新增部署作業 → 網頁應用程式（誰可以存取：所有人）」，並將新產生的 <code>/exec</code> 網址貼在下方！</p>
        </div>
        <div class="space-y-2">
          <label class="block text-xs font-black text-slate-800">Apps Script 網頁應用程式網址（結尾須為 /exec）：</label>
          <input type="text" id="cloud-url-input" value="${escapeHtml(settings.webappUrl)}"
            class="w-full p-2.5 rounded-xl border-2 border-emerald-300 text-xs font-mono" />
        </div>
        <div class="flex flex-wrap gap-2">
          <button onclick="saveCloudUrl()" class="kid-btn px-4 py-2 rounded-xl bg-emerald-600 text-white text-xs font-black">💾 儲存網址</button>
          <button onclick="testCloudUpload()" class="kid-btn px-4 py-2 rounded-xl bg-sky-600 text-white text-xs font-black">🧪 傳送一筆測試資料到試算表</button>
        </div>
      `);
    }

    function saveCloudUrl() {
      const val = document.getElementById('cloud-url-input')?.value.trim();
      if (!val || !val.includes('/exec')) return showToast('網址格式不正確，結尾必須是 /exec！', 'warn');
      settings.webappUrl = val;
      saveSettings();
      showToast('✅ 已儲存新的雲端試算表網址！', 'success');
    }

    async function testCloudUpload() {
      saveCloudUrl();
      const testRec = {
        id: 'TEST_' + Date.now(), timestamp: new Date().toLocaleString('zh-TW', { hour12: false }),
        studentName: settings.studentName + '(連線測試)', cycleNumber: 1, topicId: 'TEST', topicName: '連線測試成功',
        modeName: '測試', goals: '驗證寫入', learningOrder: '測試', planMinutes: 1,
        outputSummary: '系統測試', basicScore: 100, variantScore: 100, totalScore: 100,
        wrongFixed: '0 題', selfEvalStars: 5, difficultyNote: '無', nextPlan: '連線正常！', durationSec: 1
      };
      const ok = await pushRecordToGoogleSheets(testRec);
      showToast(ok ? '🧪 已送出測試資料！請打開試算表查看是否新增一列！' : '❌ 傳送失敗，請檢查網址！', ok ? 'success' : 'warn');
    }

    function startNextCycleWithPlan() {
      if (session.cycleNumber >= MAX_CYCLES) return;
      const carried = session.nextPlan.trim() || '帶著上一輪的收穫，挑戰更高分！';
      const nextNum = session.cycleNumber + 1;
      const keys = Object.keys(TOPICS);
      const nextTopic = keys[(keys.indexOf(session.topicId) + 1) % keys.length];
      session = createFreshSession(nextNum, carried);
      session.topicId = nextTopic;
      showToast(`🔄 已開啟第 ${nextNum} / ${MAX_CYCLES} 輪循環！`, 'success');
      goToStep(1);
    }

    function resetBrandNewAdventure() {
      usedQuestionIds.clear();
      session = createFreshSession(1, '');
      showToast('✨ 已開啟全新 3 輪探險！', 'success');
      goToStep(1);
    }

    function launchConfetti() {
      const colors = ['#F43F5E', '#F59E0B', '#10B981', '#3B82F6', '#8B5CF6'];
      for (let i = 0; i < 50; i++) {
        const div = document.createElement('div');
        div.className = 'confetti-piece';
        div.style.left = Math.random() * 100 + 'vw';
        div.style.background = colors[i % colors.length];
        div.style.animationDelay = (Math.random() * 0.8) + 's';
        document.body.appendChild(div);
        setTimeout(() => div.remove(), 3600);
      }
    }

    // =========================================================================
    // 13. 成長儀表板、CSV 與通用工具
    // =========================================================================
    function renderDashboard() {
      const total = records.length;
      const avgB = total ? Math.round(records.reduce((s, r) => s + Number(r.basicScore || 0), 0) / total) : 0;
      const avgV = total ? Math.round(records.reduce((s, r) => s + Number(r.variantScore || 0), 0) / total) : 0;
      const avgS = total ? (records.reduce((s, r) => s + Number(r.selfEvalStars || 5), 0) / total).toFixed(1) : '5.0';

      document.getElementById('dashboard-stats').innerHTML = `
        <div class="p-4 rounded-2xl bg-white border-2 border-rose-200"><div class="text-xs font-black text-rose-500">🔄 完成輪次</div><div class="text-2xl font-black mt-1">${total} 輪</div></div>
        <div class="p-4 rounded-2xl bg-white border-2 border-emerald-200"><div class="text-xs font-black text-emerald-600">🌱 基礎題平均</div><div class="text-2xl font-black text-emerald-600 mt-1">${avgB} 分</div></div>
        <div class="p-4 rounded-2xl bg-white border-2 border-violet-200"><div class="text-xs font-black text-violet-600">🚀 變化題平均</div><div class="text-2xl font-black text-violet-600 mt-1">${avgV} 分</div></div>
        <div class="p-4 rounded-2xl bg-white border-2 border-amber-200"><div class="text-xs font-black text-amber-600">⭐ 平均自評</div><div class="text-2xl font-black text-amber-500 mt-1">${avgS} ★</div></div>
      `;

      const recent = records.slice(0, 6).reverse();
      const ctx = document.getElementById('modeChart');
      if (ctx && typeof Chart !== 'undefined') {
        if (modeChartInstance) modeChartInstance.destroy();
        modeChartInstance = new Chart(ctx, {
          type: 'bar',
          data: {
            labels: recent.length ? recent.map((r, i) => `第${r.cycleNumber || i + 1}輪(${r.topicId})`) : ['尚無紀錄'],
            datasets: [
              { label: '基礎題', data: recent.length ? recent.map(r => Number(r.basicScore || 0)) : [0], backgroundColor: '#34D399', borderRadius: 6 },
              { label: '變化題', data: recent.length ? recent.map(r => Number(r.variantScore || 0)) : [0], backgroundColor: '#A78BFA', borderRadius: 6 },
              { label: '總分',   data: recent.length ? recent.map(r => Number(r.totalScore || 0)) : [0], backgroundColor: '#FB7185', borderRadius: 6 }
            ]
          },
          options: { responsive: true, maintainAspectRatio: false, scales: { y: { beginAtZero: true, max: 100 } } }
        });
      }

      document.getElementById('dashboard-table').innerHTML = records.length === 0
        ? `<div class="text-center py-8 text-sm font-bold text-slate-400">尚無探險紀錄，快去完成第 1 輪吧！</div>`
        : `<table class="w-full text-left border-collapse text-xs sm:text-sm min-w-[600px]">
            <thead><tr class="border-b-2 border-amber-200 text-slate-600"><th class="py-2 px-2">輪次/姓名</th><th class="py-2 px-2">單元/模式</th><th class="py-2 px-2">基礎/變化/總分</th><th class="py-2 px-2">下次計畫</th></tr></thead>
            <tbody class="divide-y divide-amber-100">
              ${records.map(r => `
                <tr>
                  <td class="py-2 px-2"><div class="font-black">第${r.cycleNumber}輪・${escapeHtml(r.studentName)}</div><div class="text-[11px] text-slate-400">${escapeHtml(r.timestamp)}</div></td>
                  <td class="py-2 px-2"><div class="font-bold">${escapeHtml(r.topicName)}</div><span class="px-2 py-0.5 rounded bg-sky-100 text-sky-900 text-[11px] font-black">${escapeHtml(r.modeName)}</span></td>
                  <td class="py-2 px-2 font-black"><span class="text-emerald-600">${r.basicScore}</span> / <span class="text-violet-600">${r.variantScore}</span> / <span class="text-rose-600">${r.totalScore}分</span></td>
                  <td class="py-2 px-2 text-xs">${escapeHtml(r.nextPlan)}</td>
                </tr>`).join('')}
            </tbody>
          </table>`;
    }

    function exportCSV() {
      const headers = ['id','timestamp','studentName','cycleNumber','topicName','modeName','basicScore','variantScore','totalScore','selfEvalStars','nextPlan'];
      const csv = '\uFEFF' + [headers.join(','), ...records.map(r => headers.map(h => `"${String(r[h] ?? '').replace(/"/g, '""')}"`).join(','))].join('\n');
      const a = document.createElement('a');
      a.href = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8;' }));
      a.download = 'AI六步自主學習紀錄.csv';
      a.click();
    }

    function openModal(title, html) {
      document.getElementById('modal-title').textContent = title;
      document.getElementById('modal-body').innerHTML = html;
      document.getElementById('modal-overlay').classList.remove('hidden');
    }
    function closeModal() { document.getElementById('modal-overlay').classList.add('hidden'); }
    function showToast(msg, type = 'info') {
      const box = document.getElementById('toast-box'), el = document.getElementById('toast-msg');
      const bg = { success: 'bg-emerald-600', warn: 'bg-amber-600', info: 'bg-slate-800' }[type] || 'bg-slate-800';
      el.className = `px-5 py-3 rounded-2xl shadow-xl font-black text-xs sm:text-sm text-white ${bg}`;
      el.textContent = msg;
      box.classList.remove('opacity-0', 'translate-y-4');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => box.classList.add('opacity-0', 'translate-y-4'), 2800);
    }
    function escapeHtml(s) { return String(s ?? '').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;'); }

    window.onload = function () {
      updateHeaderXP();
      syncNavModeSelect();
      renderProgressBar();
      renderStepContent();
    };
  </script>
</body>
</html>
