<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>クラス・セッション・スタジオ</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- PeerJS (WebRTC) 読み込み ＋ CDNフォールバック -->
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js" onerror="var s=document.createElement('script');s.src='https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js';document.head.appendChild(s);"></script>
  <!-- Google Fonts: 教室のChromebookやプロジェクターで見やすい日本語フォント -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@500;700;800;900&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Noto Sans JP', 'Hiragino Sans', 'Meiryo', sans-serif;
      background-color: #f8fafc;
      color: #0f172a;
    }

    .studio-bg {
      background-image:
        radial-gradient(circle at 8% 8%, rgba(56, 189, 248, 0.12), transparent 32%),
        radial-gradient(circle at 92% 90%, rgba(244, 114, 182, 0.12), transparent 32%),
        linear-gradient(rgba(15, 23, 42, 0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(15, 23, 42, 0.03) 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 28px 28px, 28px 28px;
    }

    @keyframes noteJump {
      0% { transform: scale(1) translateY(0); }
      40% { transform: scale(1.24) translateY(-10px); }
      100% { transform: scale(1.06) translateY(-3px); }
    }
    .note-active {
      animation: noteJump 0.22s ease-out forwards;
      box-shadow: 0 0 22px rgba(250, 204, 21, 0.85), 0 4px 12px rgba(0, 0, 0, 0.25);
    }

    @keyframes sabiGlow {
      0%, 100% { box-shadow: 0 0 28px rgba(236, 72, 153, 0.45), inset 0 0 24px rgba(250, 204, 21, 0.18); }
      50% { box-shadow: 0 0 52px rgba(250, 204, 21, 0.7), inset 0 0 36px rgba(56, 189, 248, 0.25); }
    }
    .stage-fever {
      animation: sabiGlow 1.2s infinite ease-in-out;
      border-color: #facc15 !important;
    }

    .step-btn {
      transition: transform 0.07s ease, background-color 0.08s ease;
    }
    .step-btn:active:not(:disabled) {
      transform: scale(0.92);
    }

    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #e2e8f0; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb { background: #94a3b8; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #64748b; }
  </style>
</head>
<body class="studio-bg min-h-screen flex flex-col select-none">

  <!-- =========================================================
       ヘッダー：ロゴ・同期ステータス・ルーム・キー・先生コントロール
       ========================================================= -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-3 sm:px-5 py-2.5 flex flex-wrap items-center justify-between gap-2.5">

      <!-- 左：ロビー戻る ＆ ロゴ ＆ 同期ステータス -->
      <div class="flex flex-wrap items-center gap-2.5">
        <button id="btn-back-lobby" onclick="window.goLobby()" class="hidden px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-300 text-xs font-extrabold transition active:scale-95">
          ◀ パート選択
        </button>

        <div class="flex items-center gap-2 cursor-pointer" onclick="window.goLobby()">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-sky-500 via-indigo-500 to-pink-500 flex items-center justify-center text-lg text-white shadow-md">
            🎛️
          </div>
          <div>
            <h1 class="text-sm sm:text-base font-black tracking-tight text-slate-900 leading-none">
              クラス・セッション・スタジオ
            </h1>
            <div class="flex items-center gap-1.5 text-[11px] font-bold mt-0.5">
              <span id="sync-dot" class="w-2 h-2 rounded-full bg-slate-400"></span>
              <span id="sync-status" class="text-slate-600">未接続（ロビーで入室してください）</span>
              <button id="btn-manual-reconnect" onclick="window.manualReconnect()" class="hidden ml-1 px-1.5 py-0.5 rounded bg-amber-100 hover:bg-amber-200 text-amber-800 border border-amber-300 text-[10px] font-black">
                再接続
              </button>
            </div>
          </div>
        </div>

        <!-- ルームコード表示 -->
        <div class="flex items-center gap-1.5 bg-slate-100 border border-slate-300 rounded-xl px-2.5 py-1 text-xs font-bold">
          <span class="text-slate-500">ルーム:</span>
          <span id="header-room-code" class="text-indigo-600 font-black">class-1</span>
        </div>
      </div>

      <!-- 中央：現在のキー表示 ＆ 先生認証バッジ -->
      <div class="flex flex-wrap items-center gap-2">
        <div class="flex items-center gap-1.5 bg-indigo-50 border border-indigo-200 rounded-xl px-3 py-1 text-xs font-bold">
          <span class="text-indigo-500">キー:</span>
          <span id="header-key-badge" class="text-indigo-900 font-black">C（ド）</span>
        </div>

        <div id="teacher-unlocked-badge" class="hidden flex items-center gap-1.5 bg-amber-100 border border-amber-300 rounded-xl px-2.5 py-1 text-xs font-black text-amber-900">
          <span>🔓 先生認証中</span>
          <button onclick="window.lockTeacherSession()" class="ml-1 px-1.5 py-0.5 rounded-lg bg-amber-500 hover:bg-amber-600 text-white text-[10px] font-black transition">
            ロック
          </button>
        </div>
      </div>

      <!-- 右：先生コントロール ＆ 合体ライブ -->
      <div class="flex items-center gap-2">
        <button onclick="window.requestTeacherArea('teacher')" class="px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-900 text-white font-black text-xs shadow-sm transition active:scale-95 flex items-center gap-1.5">
          <span>🔒</span>
          <span>先生コントロール</span>
        </button>
        <button onclick="window.requestTeacherArea('live')" class="px-3 py-1.5 rounded-xl bg-gradient-to-r from-pink-500 to-rose-500 hover:from-pink-600 hover:to-rose-600 text-white font-black text-xs shadow-sm transition active:scale-95 flex items-center gap-1.5">
          <span>🎤</span>
          <span>合体ライブ</span>
        </button>
      </div>
    </div>
  </header>

  <!-- =========================================================
       グローバル・トランスポートバー（再生・セクション・コード・BPM）
       ========================================================= -->
  <section id="transport-bar" class="hidden bg-white border-b border-slate-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-3 sm:px-5 py-2.5 flex flex-wrap items-center justify-between gap-3">

      <!-- 再生＆モード -->
      <div class="flex flex-wrap items-center gap-2">
        <button id="master-play-btn" onclick="window.togglePlayback()" class="px-4 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-white font-black text-sm shadow-sm flex items-center gap-1.5 transition active:scale-95">
          <span id="master-play-icon">▶</span>
          <span id="master-play-text">再生</span>
        </button>

        <div class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200 text-xs font-extrabold">
          <button id="btn-playmode-loop" onclick="window.setPlayMode('loop')" class="px-2.5 py-1 rounded-lg transition bg-white text-indigo-700 shadow-sm">
            🔄 ループ再生
          </button>
          <button id="btn-playmode-full" onclick="window.setPlayMode('full')" class="px-2.5 py-1 rounded-lg transition text-slate-500 hover:text-slate-900">
            🎬 1番を通し再生
          </button>
        </div>
      </div>

      <!-- 現在のセクション＆コード進行（4小節） -->
      <div class="flex items-center gap-2 bg-slate-50 px-3 py-1.5 rounded-xl border border-slate-200">
        <span id="now-section-badge" class="px-2 py-0.5 rounded-md text-xs font-black bg-indigo-100 text-indigo-700">Aメロ</span>
        <div id="chord-pills-container" class="flex items-center gap-1"></div>
      </div>

      <!-- BPM（ビート隊・編集可時 または 先生のみ操作可能） -->
      <div class="flex items-center gap-2 bg-slate-50 px-3 py-1.5 rounded-xl border border-slate-200">
        <span class="text-xs font-extrabold text-slate-500">BPM</span>
        <div id="bpm-control-editable" class="flex items-center gap-2">
          <input id="bpm-slider" type="range" min="80" max="160" value="120" oninput="window.previewBpm(this.value)" onchange="window.commitBpm(this.value)" class="w-24 sm:w-28 accent-rose-500 cursor-pointer">
          <span id="bpm-display" class="text-sm font-black text-rose-600 tabular-nums min-w-[30px] text-right">120</span>
        </div>
        <div id="bpm-control-locked" class="hidden flex items-center gap-1.5">
          <span id="bpm-locked-value" class="text-sm font-black text-slate-800 tabular-nums">120</span>
          <span class="text-[11px] font-bold text-slate-500 bg-white px-2 py-0.5 rounded-lg border border-slate-200">🔒 BPMはビート隊が操作</span>
        </div>
      </div>

    </div>
  </section>

  <!-- =========================================================
       メインコンテンツ
       ========================================================= -->
  <main class="max-w-7xl mx-auto w-full px-3 sm:px-5 py-5 flex-1">

    <!-- =======================================================
         VIEW 1: ロビー（接続パネル ＋ 6パート選択画面）
         ======================================================= -->
    <div id="view-lobby" class="space-y-6 py-2">

      <!-- 同時編集 接続パネル -->
      <div id="lobby-connect-panel" class="max-w-3xl mx-auto bg-white border-2 border-indigo-200 rounded-3xl p-5 sm:p-7 shadow-md space-y-5">
        <div class="text-center space-y-1">
          <h2 class="text-2xl sm:text-3xl font-black text-slate-900">🎵 みんなで同時編集をはじめよう！</h2>
          <p class="text-xs sm:text-sm font-bold text-slate-500">同じルームコードを入力して、先生の部屋につながろう（設定不要・GitHub Pages対応）</p>
        </div>

        <!-- 共通ルームコード入力 -->
        <div class="max-w-md mx-auto space-y-1.5">
          <label class="text-xs font-black text-indigo-700 block text-center">共通のルームコード（日本語・英数字OK）</label>
          <input id="lobby-room-input" type="text" value="class-1" placeholder="例: 3年1組 / class-1" class="w-full bg-slate-50 border-2 border-indigo-300 focus:border-indigo-500 rounded-2xl px-4 py-3 text-center text-lg font-black text-indigo-900 focus:outline-none">
        </div>

        <!-- 先生用 ＆ 生徒用ボタン -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 pt-1">
          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-2.5 flex flex-col justify-between">
            <div>
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-black bg-slate-800 text-white mb-1.5">👨‍🏫 先生（最初に1回だけ）</span>
              <p class="text-xs font-bold text-slate-600">この端末を親機にして部屋を開きます。生徒のChromebookが自動でつながります。</p>
            </div>
            <button onclick="window.startTeacherHostFlow()" class="w-full py-3 px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-black text-xs sm:text-sm shadow-sm transition active:scale-95">
              📡 先生ホストとして部屋を開く（同時編集ON）
            </button>
          </div>

          <div class="bg-indigo-50/70 border border-indigo-200 rounded-2xl p-4 space-y-2.5 flex flex-col justify-between">
            <div>
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-black bg-indigo-600 text-white mb-1.5">🧑‍🎓 生徒（Chromebook）</span>
              <p class="text-xs font-bold text-indigo-900/80">先生が部屋を開いたら、ルームコードを入れて入室しよう！</p>
            </div>
            <button onclick="window.joinAsStudentGuest()" class="w-full py-3 px-4 rounded-xl bg-gradient-to-r from-indigo-600 to-sky-500 hover:from-indigo-700 hover:to-sky-600 text-white font-black text-xs sm:text-sm shadow-sm transition active:scale-95">
              🚀 先生の部屋に入室する（同時編集）
            </button>
          </div>
        </div>

        <!-- 下部：クラウド同期設定 ＆ 1台お試しモード -->
        <div class="pt-3 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2 text-xs">
          <button onclick="window.openCloudModal()" class="px-3 py-1.5 rounded-xl bg-sky-50 hover:bg-sky-100 text-sky-700 border border-sky-200 font-extrabold transition">
            ☁️ クラウド同期設定（Wi-Fiで繋がらない時用）
          </button>
          <button onclick="window.enterLocalPracticeMode()" class="text-slate-500 hover:text-slate-800 font-bold underline underline-offset-2">
            🧪 1台だけでお試し（ローカルモード）
          </button>
        </div>
      </div>

      <!-- 接続完了後（またはローカルお試し時）に表示される6パート選択エリア -->
      <div id="lobby-parts-section" class="hidden space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-2 max-w-5xl mx-auto">
          <div>
            <h2 class="text-2xl sm:text-3xl font-black tracking-tight text-slate-900">担当するパートを選ぼう！</h2>
            <p class="text-xs sm:text-sm font-bold text-slate-600">自分のパートのカードをタップして編集スタート！</p>
          </div>
          <button onclick="window.showConnectPanelAgain()" class="px-3 py-1.5 rounded-xl bg-white hover:bg-slate-100 border border-slate-300 text-xs font-extrabold text-slate-700">
            🔄 部屋・接続方法を変える
          </button>
        </div>

        <!-- 6パートカード -->
        <div id="lobby-part-cards" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 max-w-5xl mx-auto"></div>
      </div>
    </div>

    <!-- =======================================================
         VIEW 2: 先生コントロール画面（パスコード保護）
         ======================================================= -->
    <div id="view-teacher" class="hidden space-y-5">
      <div class="bg-white border border-slate-200 rounded-3xl p-5 sm:p-6 shadow-md space-y-6">

        <!-- 先生ヘッダー -->
        <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-slate-200">
          <div>
            <h2 class="text-xl sm:text-2xl font-black text-slate-900 flex items-center gap-2">
              <span>👨‍🏫</span> 先生コントロール
            </h2>
            <p class="text-xs sm:text-sm font-bold text-slate-500 mt-0.5">
              キー・コード進行・自動ベース・各パートの編集ロックを一括管理（全端末に即時同期）
            </p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button onclick="window.openMergeCodeModal()" class="px-3.5 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-white font-black text-xs sm:text-sm shadow-sm transition active:scale-95">
              📥 班データを合体
            </button>
            <button onclick="window.openCloudModal()" class="px-3.5 py-2 rounded-xl bg-sky-50 hover:bg-sky-100 text-sky-700 border border-sky-200 font-black text-xs sm:text-sm transition active:scale-95">
              ☁️ クラウド同期設定
            </button>
            <button onclick="window.loadDemoSong()" class="px-3.5 py-2 rounded-xl bg-amber-400 hover:bg-amber-500 text-slate-950 font-black text-xs sm:text-sm shadow-sm transition active:scale-95">
              💡 見本デモを読み込む
            </button>
            <button onclick="window.openResetModal()" class="px-3 py-2 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-600 border border-rose-200 font-black text-xs sm:text-sm transition active:scale-95">
              🗑️ 全リセット
            </button>
            <button onclick="window.lockTeacherSession()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white font-black text-xs sm:text-sm transition active:scale-95">
              🔒 先生ロック
            </button>
          </div>
        </div>

        <!-- 1. 音楽の基本設定（キー・自動ベース・Bメロフィル） -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-2">
            <label class="text-xs font-black text-indigo-700 block">🎼 全体のキー（全班に即時反映）</label>
            <select id="t-key-select" onchange="window.changeKey(this.value)" class="w-full bg-white border border-slate-300 rounded-xl px-3 py-2 text-sm font-black text-slate-900 cursor-pointer"></select>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-2">
            <label class="text-xs font-black text-emerald-700 block">🎸 自動ベース伴奏スタイル</label>
            <select id="t-bass-select" onchange="window.changeBassStyle(this.value)" class="w-full bg-white border border-slate-300 rounded-xl px-3 py-2 text-sm font-black text-slate-900 cursor-pointer">
              <option value="root">ルート弾き（シンプル）</option>
              <option value="eight">8ビート刻み（ロック風）</option>
              <option value="octave">オクターブノリノリ（ポップ風）</option>
              <option value="off">OFF</option>
            </select>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-2.5 flex flex-col justify-center">
            <label class="flex items-center gap-2 text-xs sm:text-sm font-bold text-slate-700 cursor-pointer">
              <input id="t-bfill-check" type="checkbox" onchange="window.changeBFill(this.checked)" class="accent-indigo-600 w-4 h-4 rounded">
              <span>Bメロ終わりに自動スネアフィルを入れる</span>
            </label>
            <button onclick="window.resetAllPartScales()" class="px-3 py-1.5 rounded-xl bg-white hover:bg-slate-100 border border-slate-300 text-xs font-extrabold text-slate-700 transition">
              🔄 全パートのスケールを王道ペンタに戻す
            </button>
          </div>
        </div>

        <!-- 2. セクション別コード進行エディタ（Aメロ / Bメロ / サビ 独立） -->
        <div class="bg-blue-50/60 border border-blue-200 rounded-2xl p-4 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-sm sm:text-base font-black text-blue-900">🎹 セクション別コード進行エディタ（Aメロ / Bメロ / サビ）</h3>
            <span class="text-xs font-bold text-blue-700">※コード隊の画面からも編集できます</span>
          </div>
          <div id="teacher-chord-editor" class="grid grid-cols-1 lg:grid-cols-3 gap-3"></div>
        </div>

        <!-- 3. パート編集ロック ＆ 先生パスコード管理 -->
        <div class="bg-amber-50/70 border border-amber-200 rounded-2xl p-4 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <h3 class="text-sm sm:text-base font-black text-amber-950">🛡️ パート編集ロック（他班の誤操作・いたずら防止）</h3>
              <p class="text-xs font-bold text-amber-800">ONのパートはパスコード入力で編集可能／未入力なら「見るだけモード」になります。</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <label class="flex items-center gap-2 bg-white px-3 py-1.5 rounded-xl border border-amber-300 text-xs font-black text-slate-800 cursor-pointer">
                <input id="t-master-lock" type="checkbox" onchange="window.toggleMasterPartLock(this.checked)" class="accent-amber-500 w-4 h-4">
                <span>全体ロック有効</span>
              </label>
              <button onclick="window.randomizePartCodes()" class="px-3 py-1.5 rounded-xl bg-amber-400 hover:bg-amber-500 text-slate-950 text-xs font-black transition active:scale-95">
                🎲 ランダム再発行
              </button>
            </div>
          </div>

          <!-- 6パート個別ロック・パスコード・任意ラベル -->
          <div id="teacher-part-security-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3"></div>

          <!-- 先生パスコード変更 -->
          <div class="pt-3 border-t border-amber-200 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-2">
              <span class="text-xs font-black text-slate-700">🔑 先生パスコード変更:</span>
              <input id="t-new-pin-input" type="text" maxlength="10" placeholder="新しいコード" class="w-32 bg-white border border-slate-300 rounded-lg px-2.5 py-1 text-xs font-black text-slate-900">
              <button onclick="window.updateTeacherPin()" class="px-3 py-1 rounded-lg bg-slate-800 hover:bg-slate-900 text-white text-xs font-black">保存</button>
            </div>
            <div class="flex flex-wrap items-center gap-1.5">
              <span class="text-xs font-bold text-slate-500">各パートを確認:</span>
              <div id="teacher-jump-buttons" class="flex flex-wrap gap-1.5"></div>
            </div>
          </div>
        </div>

      </div>
    </div>

    <!-- =======================================================
         VIEW 3: 楽器パート編集画面（ビート・コード・ギター・シンセ・メロディー）
         ======================================================= -->
    <div id="view-instrument" class="hidden space-y-4">

      <!-- 閲覧のみバナー -->
      <div id="inst-readonly-banner" class="hidden bg-amber-100 border-2 border-amber-400 text-amber-950 rounded-2xl px-4 py-2.5 flex flex-wrap items-center justify-between gap-2 shadow-sm">
        <div class="flex items-center gap-2 text-xs sm:text-sm font-black">
          <span>👀</span>
          <span>閲覧のみ：他の班のパートなので編集できません（再生して聴くことはできます）</span>
        </div>
        <button onclick="window.promptUnlockCurrentPart()" class="px-3 py-1 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs font-black transition">
          🔑 パスコードを入力して編集する
        </button>
      </div>

      <div class="bg-white border border-slate-200 rounded-3xl p-4 sm:p-6 shadow-md space-y-4">

        <!-- パートヘッダー -->
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3 pb-3 border-b border-slate-200">
          <div class="flex flex-wrap items-center gap-2.5">
            <span id="inst-part-icon" class="text-3xl">🥁</span>
            <h2 id="inst-part-title" class="text-xl sm:text-2xl font-black text-slate-900">ビート隊</h2>
            <span id="inst-part-label-badge" class="hidden px-2.5 py-0.5 rounded-full text-xs font-black bg-indigo-100 text-indigo-800"></span>

            <!-- 音色セレクター -->
            <div id="inst-tone-wrapper" class="hidden flex items-center gap-1.5 bg-slate-100 px-3 py-1 rounded-xl border border-slate-200">
              <span class="text-xs font-bold text-slate-500">音色:</span>
              <select id="inst-tone-select" onchange="window.changePartTone(this.value)" class="bg-white text-slate-900 font-black text-xs sm:text-sm rounded-lg px-2 py-0.5 border border-slate-300 cursor-pointer"></select>
            </div>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <!-- 抜け道②：パート合体コード作成 -->
            <button onclick="window.exportCurrentPartCode()" class="px-3 py-1.5 rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-300 font-black text-xs transition active:scale-95">
              📤 先生へ送るコード作成
            </button>

            <!-- 3セクション切替（Aメロ / Bメロ / サビ） -->
            <div class="flex flex-wrap items-center gap-1 bg-slate-100 p-1 rounded-2xl border border-slate-200">
              <button id="pat-btn-A" onclick="window.switchEditPattern('A')" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition bg-indigo-600 text-white shadow-sm">
                Aメロ
              </button>
              <button id="pat-btn-B" onclick="window.switchEditPattern('B')" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition text-slate-600 hover:text-slate-900">
                Bメロ
              </button>
              <button id="pat-btn-C" onclick="window.switchEditPattern('C')" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition text-slate-600 hover:text-slate-900">
                🔥 サビ
              </button>
            </div>
          </div>
        </div>

        <!-- パート別スケール選択バー（ビート隊以外の楽器パートに表示） -->
        <div id="inst-scale-bar" class="hidden bg-slate-50 border border-slate-200 rounded-2xl px-3.5 py-2.5 flex flex-wrap items-center justify-between gap-2">
          <div class="flex flex-wrap items-center gap-2">
            <span class="text-xs font-black text-indigo-700">✨ このパートのスケール:</span>
            <select id="inst-scale-select" onchange="window.changePartScale(this.value)" class="bg-white border border-slate-300 rounded-xl px-2.5 py-1 text-xs sm:text-sm font-black text-slate-900 cursor-pointer"></select>
          </div>
          <span id="inst-scale-desc" class="text-xs font-bold text-slate-600"></span>
        </div>

        <!-- コード隊専用：現在のセクションのコード進行エディタ -->
        <div id="chord-part-prog-box" class="hidden bg-blue-50/70 border border-blue-200 rounded-2xl p-3.5 space-y-2.5">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span id="chord-box-title" class="text-xs sm:text-sm font-black text-blue-900">🎹 Aメロのコード進行（全班の伴奏・自動ベースに連動）</span>
            <select id="chord-part-preset-sel" onchange="window.applyChordPreset(editPattern, this.value)" class="bg-white border border-blue-300 rounded-xl px-2.5 py-1 text-xs font-black text-blue-900 cursor-pointer"></select>
          </div>
          <div id="chord-part-bars" class="grid grid-cols-2 sm:grid-cols-4 gap-2"></div>
        </div>

        <!-- 操作バー（音量・ソロ・ミュート・ワンタップアレンジ・クリア） -->
        <div class="flex flex-wrap items-center justify-between gap-2.5">
          <div class="flex flex-wrap items-center gap-2">
            <div class="flex items-center gap-1.5 bg-slate-100 px-2.5 py-1 rounded-xl border border-slate-200 text-xs font-bold">
              <span>🔊</span>
              <input id="inst-vol-slider" type="range" min="0" max="100" value="85" oninput="window.setPartVolume(this.value)" class="w-20 accent-indigo-600 cursor-pointer">
            </div>
            <button id="inst-solo-btn" onclick="window.togglePartSolo()" class="px-2.5 py-1.5 rounded-xl border text-xs font-black transition bg-white border-slate-300 text-slate-700 hover:bg-slate-100">
              🎧 ソロ
            </button>
            <button id="inst-mute-btn" onclick="window.togglePartMute()" class="px-2.5 py-1.5 rounded-xl border text-xs font-black transition bg-white border-slate-300 text-slate-700 hover:bg-slate-100">
              🔇 ミュート
            </button>
          </div>

          <div id="inst-edit-actions" class="flex flex-wrap items-center gap-1.5">
            <button onclick="window.copyAExact()" class="px-2.5 py-1.5 bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-300 font-black text-xs rounded-xl transition active:scale-95">
              📋 Aをコピー
            </button>
            <button onclick="window.arrangeFromA('B')" class="px-3 py-1.5 bg-amber-100 hover:bg-amber-200 text-amber-900 border border-amber-300 font-black text-xs rounded-xl transition active:scale-95">
              ✨ Bメロっぽく変化
            </button>
            <button onclick="window.arrangeFromA('C')" class="px-3 py-1.5 bg-pink-100 hover:bg-pink-200 text-pink-900 border border-pink-300 font-black text-xs rounded-xl transition active:scale-95">
              🔥 サビ用に盛り上げる
            </button>
            <button onclick="window.clearCurrentPattern()" class="px-3 py-1.5 bg-rose-50 hover:bg-rose-100 text-rose-600 border border-rose-200 font-black text-xs rounded-xl transition active:scale-95">
              🗑️ クリア
            </button>
          </div>
        </div>

        <!-- メロディー隊専用：歌詞連動ステータス -->
        <div id="melody-lyric-hint" class="hidden flex flex-wrap items-center justify-between gap-2 bg-teal-50 border border-teal-200 rounded-xl px-3.5 py-2 text-xs font-bold">
          <span class="text-teal-800">🎤 作詞隊の歌詞が各音符マスにリアルタイム表示されています！</span>
          <span id="melody-note-count-info" class="text-teal-950 font-black"></span>
        </div>

        <!-- 16ステップシーケンサー -->
        <div class="overflow-x-auto pb-2">
          <div class="min-w-[680px]">
            <div class="grid grid-cols-[100px_repeat(16,minmax(0,1fr))] gap-1.5 mb-1.5 text-center">
              <div class="text-xs font-bold text-slate-400 flex items-center justify-center">音 / 楽器</div>
              <div id="step-headers" class="contents"></div>
            </div>
            <div id="sequencer-grid" class="space-y-1.5"></div>
          </div>
        </div>
      </div>
    </div>

    <!-- =======================================================
         VIEW 4: 作詞隊エディタ（メロディー完全連動）
         ======================================================= -->
    <div id="view-lyrics" class="hidden space-y-4">

      <!-- 閲覧のみバナー -->
      <div id="lyrics-readonly-banner" class="hidden bg-amber-100 border-2 border-amber-400 text-amber-950 rounded-2xl px-4 py-2.5 flex flex-wrap items-center justify-between gap-2 shadow-sm">
        <div class="flex items-center gap-2 text-xs sm:text-sm font-black">
          <span>👀</span>
          <span>閲覧のみ：他の班のパートなので編集できません（試聴や確認はできます）</span>
        </div>
        <button onclick="window.promptUnlockCurrentPart()" class="px-3 py-1 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs font-black transition">
          🔑 パスコードを入力して編集する
        </button>
      </div>

      <div class="bg-white border border-pink-200 rounded-3xl p-4 sm:p-6 shadow-md space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3 pb-3 border-b border-slate-200">
          <div class="flex items-center gap-2.5">
            <span class="text-3xl">🎤</span>
            <div>
              <div class="flex items-center gap-2">
                <h2 class="text-xl sm:text-2xl font-black text-slate-900">作詞隊スタジオ</h2>
                <span id="lyrics-part-label-badge" class="hidden px-2.5 py-0.5 rounded-full text-xs font-black bg-pink-100 text-pink-800"></span>
              </div>
              <p class="text-xs font-bold text-slate-500">メロディー隊が置いた音符の数に合わせて歌詞を作ろう！</p>
            </div>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <button onclick="window.exportCurrentPartCode()" class="px-3 py-2 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-300 font-black text-xs rounded-xl transition active:scale-95">
              📤 先生へ送るコード作成
            </button>
            <button id="btn-gacha" onclick="window.spinKeywordGacha()" class="px-3.5 py-2 bg-gradient-to-r from-purple-500 to-pink-500 hover:from-purple-600 hover:to-pink-600 text-white font-black text-xs sm:text-sm rounded-xl shadow-sm transition active:scale-95">
              🎰 お題ガチャ
            </button>
            <button onclick="window.copyAllLyrics()" class="px-3.5 py-2 bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-300 font-black text-xs sm:text-sm rounded-xl transition active:scale-95">
              📋 歌詞をコピー
            </button>
          </div>
        </div>

        <!-- お題ガチャ結果 -->
        <div id="gacha-bar" class="hidden bg-purple-50 border border-purple-200 rounded-2xl px-4 py-2.5 flex flex-wrap items-center gap-2 text-sm">
          <span class="font-bold text-purple-800">💡 お題キーワード：</span>
          <span id="gacha-words" class="font-black text-pink-600 text-base"></span>
        </div>

        <!-- 4セクションタブ（イントロ / Aメロ / Bメロ / サビ） -->
        <div class="flex flex-wrap items-center gap-1.5 bg-slate-100 p-1 rounded-2xl border border-slate-200 w-fit">
          <button id="ltab-intro" onclick="window.switchLyricTab('intro')" class="px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-black transition">🎬 イントロ</button>
          <button id="ltab-A" onclick="window.switchLyricTab('A')" class="px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-black transition">🌤️ Aメロ</button>
          <button id="ltab-B" onclick="window.switchLyricTab('B')" class="px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-black transition">⚡ Bメロ</button>
          <button id="ltab-C" onclick="window.switchLyricTab('C')" class="px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-black transition">🔥 サビ</button>
        </div>

        <!-- 選択中セクションの編集カード -->
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 sm:p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex flex-wrap items-center gap-2">
              <span id="lyric-sec-title" class="text-base sm:text-lg font-black text-slate-900">🌤️ Aメロの歌詞</span>
              <span id="lyric-count-badge" class="px-3 py-1 rounded-full text-xs font-black bg-white border border-slate-300 text-slate-800"></span>
            </div>
            <button id="btn-preview-lyric-sec" onclick="window.previewCurrentLyricSection()" class="px-3.5 py-1.5 rounded-xl bg-teal-500 hover:bg-teal-600 text-white font-black text-xs shadow-sm transition active:scale-95">
              ▶ このセクションを試聴
            </button>
          </div>

          <textarea id="lyric-textarea" rows="3" oninput="window.updateActiveLyric(this.value)" placeholder="ここに歌詞を入力しよう..." class="w-full bg-white border-2 border-slate-300 focus:border-pink-400 rounded-2xl p-3.5 text-base sm:text-lg font-bold text-slate-900 focus:outline-none resize-none"></textarea>

          <!-- 音符タイムラインプレビュー -->
          <div id="lyric-timeline-wrap" class="space-y-1.5">
            <div class="text-xs font-bold text-slate-500">音符との対応プレビュー（高さが音程を表します）：</div>
            <div id="lyric-timeline" class="flex flex-wrap items-end gap-2 min-h-[56px] p-3 bg-white rounded-xl border border-slate-200"></div>
          </div>
        </div>
      </div>
    </div>

    <!-- =======================================================
         VIEW 5: 合体ライブモード（先生認証後・大画面演出）
         ======================================================= -->
    <div id="view-live" class="hidden space-y-5">

      <!-- ダーク・ライブステージ -->
      <div id="live-stage" class="bg-slate-950 text-white border-2 border-slate-800 rounded-3xl p-5 sm:p-7 shadow-2xl space-y-5 transition-all duration-300">

        <!-- セクション進行バー ＆ 1番通し再生 -->
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
            <button onclick="window.jumpLiveSection('intro')" id="live-sec-intro" class="px-3 py-1 rounded-full text-xs sm:text-sm font-black bg-slate-800 text-slate-400 transition">INTRO</button>
            <span class="text-slate-600">→</span>
            <button onclick="window.jumpLiveSection('A')" id="live-sec-A" class="px-3 py-1 rounded-full text-xs sm:text-sm font-black bg-slate-800 text-slate-400 transition">Aメロ</button>
            <span class="text-slate-600">→</span>
            <button onclick="window.jumpLiveSection('B')" id="live-sec-B" class="px-3 py-1 rounded-full text-xs sm:text-sm font-black bg-slate-800 text-slate-400 transition">Bメロ</button>
            <span class="text-slate-600">→</span>
            <button onclick="window.jumpLiveSection('C')" id="live-sec-C" class="px-3 py-1 rounded-full text-xs sm:text-sm font-black bg-slate-800 text-slate-400 transition">🔥 サビ</button>
          </div>

          <div class="flex items-center gap-2">
            <button onclick="window.startFullSongLive()" class="px-4 py-2 rounded-xl bg-gradient-to-r from-amber-400 to-pink-500 hover:from-amber-300 hover:to-pink-400 text-slate-950 font-black text-xs sm:text-sm shadow-lg transition active:scale-95">
              🎬 1番を通し再生
            </button>
            <button onclick="window.copyAllLyrics()" class="px-3 py-2 bg-slate-800 hover:bg-slate-700 text-emerald-300 font-bold text-xs rounded-xl border border-slate-700">
              📋 歌詞コピー
            </button>
          </div>
        </div>

        <!-- 大画面カラオケ ＆ 音符ジャンプ -->
        <div id="live-lyrics-area" class="bg-slate-900/70 border border-slate-800 rounded-2xl p-4 sm:p-6 min-h-[200px] flex flex-col justify-between gap-4">
          <div id="live-section-label" class="text-center text-xs sm:text-sm font-black tracking-widest text-cyan-400 uppercase">READY TO LIVE</div>
          <div id="live-note-bubbles" class="flex flex-wrap items-end justify-center gap-2 sm:gap-3 min-h-[88px] py-2">
            <span class="text-slate-400 font-bold text-sm">「🎬 1番を通し再生」を押すと、音符に合わせて歌詞が光って跳ねます！</span>
          </div>
          <div id="live-karaoke-line" class="text-center text-2xl sm:text-4xl font-black leading-relaxed tracking-wide min-h-[44px]"></div>
        </div>

        <!-- リアルタイム波形ビジュアライザー -->
        <div class="w-full h-24 sm:h-28 bg-slate-900/80 rounded-2xl border border-slate-800 overflow-hidden">
          <canvas id="visualizer-canvas" class="w-full h-full block"></canvas>
        </div>
      </div>

      <!-- 6つのDJライブパッド -->
      <div class="bg-white border border-slate-200 rounded-3xl p-4 sm:p-5 shadow-md space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h3 class="text-sm sm:text-base font-black text-slate-800">🎛️ DJライブパッド（1つずつONにして音を重ねよう！）</h3>
          <div class="flex items-center gap-2">
            <button onclick="window.setAllLivePads(false)" class="px-3 py-1.5 bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs rounded-xl border border-slate-300">🔇 全部OFF</button>
            <button onclick="window.setAllLivePads(true)" class="px-3.5 py-1.5 bg-gradient-to-r from-amber-400 to-pink-500 text-slate-950 font-black text-xs rounded-xl shadow-sm">🔥 全部ON</button>
          </div>
        </div>
        <div id="live-dj-pads" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2.5"></div>
      </div>
    </div>

  </main>

  <!-- =========================================================
       モーダル群（alert / confirm 不使用）
       ========================================================= -->

  <!-- 1. 先生パスコード入力モーダル -->
  <div id="teacher-pin-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white border border-slate-200 rounded-3xl p-6 max-w-sm w-full space-y-4 shadow-2xl">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-black text-slate-900">🔒 先生パスコード</h3>
        <button onclick="window.closeModal('teacher-pin-modal')" class="w-8 h-8 rounded-full bg-slate-100 text-slate-500 font-bold">✕</button>
      </div>
      <p class="text-xs font-bold text-slate-500">先生ホスト開始・先生コントロール・合体ライブを開くにはパスコードを入力してください。</p>
      <input id="teacher-pin-input" type="password" inputmode="numeric" placeholder="パスコードを入力" onkeydown="if(event.key==='Enter') window.submitTeacherPin()" class="w-full bg-slate-50 border-2 border-slate-300 focus:border-indigo-500 rounded-xl px-4 py-2.5 text-center text-lg font-black tracking-widest text-slate-900 focus:outline-none">
      <p id="teacher-pin-error" class="hidden text-xs font-black text-rose-600 text-center">パスコードが違います</p>
      <div class="flex justify-end gap-2">
        <button onclick="window.closeModal('teacher-pin-modal')" class="px-4 py-2 rounded-xl bg-slate-100 text-slate-600 text-sm font-bold">キャンセル</button>
        <button onclick="window.submitTeacherPin()" class="px-5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-black">ロック解除</button>
      </div>
    </div>
  </div>

  <!-- 2. パート編集ロック解除モーダル -->
  <div id="part-pin-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white border border-slate-200 rounded-3xl p-6 max-w-sm w-full space-y-4 shadow-2xl">
      <div class="flex items-center justify-between">
        <h3 id="part-pin-modal-title" class="text-lg font-black text-slate-900">🔒 パート編集ロック</h3>
        <button onclick="window.closeModal('part-pin-modal')" class="w-8 h-8 rounded-full bg-slate-100 text-slate-500 font-bold">✕</button>
      </div>
      <p class="text-xs font-bold text-slate-600">このパートを編集するにはパスコードを入力してください。</p>
      <input id="part-pin-input" type="password" inputmode="numeric" placeholder="パートのパスコード" onkeydown="if(event.key==='Enter') window.submitPartPin()" class="w-full bg-slate-50 border-2 border-slate-300 focus:border-indigo-500 rounded-xl px-4 py-2.5 text-center text-lg font-black tracking-widest text-slate-900 focus:outline-none">
      <p id="part-pin-error" class="hidden text-xs font-black text-rose-600 text-center">パスコードが違います</p>
      <div class="flex flex-col gap-2 pt-1">
        <button onclick="window.submitPartPin()" class="w-full py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-black transition">
          🔓 ロック解除して編集する
        </button>
        <button onclick="window.openPartReadOnly()" class="w-full py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-300 text-sm font-extrabold transition">
          👀 見るだけモード（聴く・確認のみ）
        </button>
      </div>
    </div>
  </div>

  <!-- 3. Supabase クラウド同期設定モーダル（抜け道①） -->
  <div id="cloud-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white border border-sky-200 rounded-3xl p-5 sm:p-6 max-w-lg w-full space-y-4 shadow-2xl my-auto">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-black text-slate-900">☁️ クラウド同期設定（Supabase HTTPS）</h3>
        <button onclick="window.closeModal('cloud-modal')" class="w-8 h-8 rounded-full bg-slate-100 text-slate-500 font-bold">✕</button>
      </div>
      <p class="text-xs font-bold text-slate-600">
        校内Wi-FiでWebRTC（標準の同時編集）がブロックされる場合、GitHubアカウントで無料作成できる <b>Supabase</b> の純粋なHTTPS通信に切り替えられます。
      </p>

      <div class="space-y-2.5">
        <div>
          <label class="text-xs font-black text-slate-700 block mb-1">Project URL</label>
          <input id="sb-url-input" type="text" placeholder="https://xxxx.supabase.co" class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold text-slate-900">
        </div>
        <div>
          <label class="text-xs font-black text-slate-700 block mb-1">anon public key</label>
          <input id="sb-key-input" type="text" placeholder="eyJhbGciOiJIUzI1NiIsInR5cCI6..." class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold text-slate-900">
        </div>
      </div>

      <!-- 1回だけ実行するSQL -->
      <div class="bg-slate-900 text-slate-100 rounded-2xl p-3 space-y-2">
        <div class="flex items-center justify-between">
          <span class="text-[11px] font-black text-sky-300">Supabase SQL Editorで1回だけ実行するSQL</span>
          <button onclick="window.copySupabaseSql()" class="px-2.5 py-1 rounded-lg bg-sky-500 hover:bg-sky-400 text-slate-950 text-[11px] font-black">
            📋 SQLをコピー
          </button>
        </div>
        <pre id="sb-sql-code" class="text-[10px] leading-relaxed overflow-x-auto text-slate-300 font-mono">create table if not exists class_rooms (
  room_id text primary key,
  data jsonb not null default '{}'::jsonb,
  updated_at timestamptz default now()
);
alter table class_rooms enable row level security;
create policy "public_rw" on class_rooms
  for all using (true) with check (true);</pre>
      </div>

      <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
        <button onclick="window.copyStudentSyncUrl()" class="px-3.5 py-2 rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-300 text-xs font-black transition">
          🔗 設定入り生徒用URLをコピー
        </button>
        <div class="flex items-center gap-2">
          <button onclick="window.closeModal('cloud-modal')" class="px-3.5 py-2 rounded-xl bg-slate-100 text-slate-600 text-xs font-bold">閉じる</button>
          <button onclick="window.saveAndConnectSupabase()" class="px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-black">保存してHTTPS同期開始</button>
        </div>
      </div>
    </div>
  </div>

  <!-- 4. 班データ合体モーダル（抜け道②：先生用） -->
  <div id="merge-code-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white border border-emerald-200 rounded-3xl p-6 max-w-md w-full space-y-4 shadow-2xl">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-black text-slate-900">📥 班データを合体</h3>
        <button onclick="window.closeModal('merge-code-modal')" class="w-8 h-8 rounded-full bg-slate-100 text-slate-500 font-bold">✕</button>
      </div>
      <p class="text-xs font-bold text-slate-600">
        生徒から受け取った <code class="bg-slate-100 px-1 rounded">CSSPART:...</code> コードを貼り付けると、そのパートのデータだけを現在の曲に上書き合体します。
      </p>
      <textarea id="merge-code-input" rows="4" placeholder="ここに CSSPART:... を貼り付け" class="w-full bg-slate-50 border-2 border-slate-300 focus:border-emerald-500 rounded-xl p-3 text-xs font-mono text-slate-800 focus:outline-none"></textarea>
      <div class="flex justify-end gap-2">
        <button onclick="window.closeModal('merge-code-modal')" class="px-4 py-2 rounded-xl bg-slate-100 text-slate-600 text-sm font-bold">キャンセル</button>
        <button onclick="window.executeMergePartCode()" class="px-5 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-white text-sm font-black">合体する</button>
      </div>
    </div>
  </div>

  <!-- 5. 全リセット確認モーダル -->
  <div id="reset-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white border border-rose-200 rounded-3xl p-6 max-w-sm w-full text-center space-y-4 shadow-2xl">
      <div class="text-4xl">🗑️</div>
      <h3 class="text-lg font-black text-slate-900">すべてリセットしますか？</h3>
      <p class="text-xs font-bold text-slate-500">全パートの音符と歌詞が初期状態に戻ります。</p>
      <div class="flex justify-center gap-3">
        <button onclick="window.closeModal('reset-modal')" class="px-4 py-2 rounded-xl bg-slate-100 text-slate-600 text-sm font-bold">キャンセル</button>
        <button onclick="window.executeResetAll()" class="px-5 py-2 rounded-xl bg-rose-500 hover:bg-rose-600 text-white text-sm font-black">リセットする</button>
      </div>
    </div>
  </div>

  <!-- トースト通知 -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-900 text-white px-5 py-2.5 rounded-full font-bold text-sm shadow-xl flex items-center gap-2">
    <span id="toast-icon">✅</span>
    <span id="toast-msg">通知</span>
  </div>

  <!-- =========================================================
       JavaScript（PeerJS 先生ホスト同期 + Supabase HTTPS同期 + 合体コード + Web Audio API）
       ========================================================= -->
  <script>
    /* =========================================================
       1. 音楽理論・定数定義
       ========================================================= */
    const ALL_KEYS = ['C', 'C#', 'D', 'Eb', 'E', 'F', 'F#', 'G', 'Ab', 'A', 'Bb', 'B'];
    const NOTE_JP  = ['ド', 'ド#', 'レ', 'レ#', 'ミ', 'ファ', 'ファ#', 'ソ', 'ソ#', 'ラ', 'ラ#', 'シ'];

    const SCALES = {
      major_penta: { name: 'メジャー・ペンタ', intervals: [0, 2, 4, 7, 9], desc: '明るくポップ！どう押しても外れない王道5音' },
      minor_penta: { name: 'マイナー・ペンタ', intervals: [0, 3, 5, 7, 10], desc: 'クールでロック・ちょっと切ない5音' },
      yonanuki:    { name: 'ヨナ抜き音階',     intervals: [0, 2, 4, 7, 9, 12], desc: '日本の名曲・アニソン風の親しみやすい音階' },
      ryukyu:      { name: '琉球音階',         intervals: [0, 4, 5, 7, 11], desc: '明るく開放的な沖縄・南国ムード' },
      major:       { name: 'メジャースケール', intervals: [0, 2, 4, 5, 7, 9, 11], desc: 'ドレミファソラシ！自由度MAXの7音' }
    };

    const DEGREE_MAP = {
      'I':   { semi: 0, type: 'maj' },
      'ii':  { semi: 2, type: 'min' },
      'iii': { semi: 4, type: 'min' },
      'IV':  { semi: 5, type: 'maj' },
      'V':   { semi: 7, type: 'maj' },
      'vi':  { semi: 9, type: 'min' }
    };
    const ALL_DEGREES = ['I', 'ii', 'iii', 'IV', 'V', 'vi'];

    const CHORD_PRESETS = [
      { id: 'jpop',   name: '王道J-POP進行 (IV-V-iii-vi)',    chords: ['IV', 'V', 'iii', 'vi'] },
      { id: 'canon',  name: 'カノン進行 (I-V-vi-iii)',        chords: ['I', 'V', 'vi', 'iii'] },
      { id: 'pop',    name: '青春ポップ進行 (I-V-vi-IV)',     chords: ['I', 'V', 'vi', 'IV'] },
      { id: 'komuro', name: '小室進行・エモ系 (vi-IV-V-I)',   chords: ['vi', 'IV', 'V', 'I'] },
      { id: 'bmelo',  name: '切ないBメロ進行 (ii-iii-IV-V)',  chords: ['ii', 'iii', 'IV', 'V'] },
      { id: 'sabi',   name: '盛り上げサビ進行 (IV-V-I-vi)',   chords: ['IV', 'V', 'I', 'vi'] },
      { id: 'rock',   name: 'ロック進行 (I-IV-V-I)',          chords: ['I', 'IV', 'V', 'I'] }
    ];

    const PARTS = {
      beat:   { key: 'beat',   name: 'ビート隊',     icon: '🥁', desc: 'ドラム＆BPMコントロール', accentBg: 'bg-rose-500',    lightBg: 'bg-rose-50',    border: 'border-rose-300',    text: 'text-rose-700',    isDrum: true },
      chord:  { key: 'chord',  name: 'コード隊',     icon: '🎹', desc: '和音伴奏＆コード進行',     accentBg: 'bg-blue-500',    lightBg: 'bg-blue-50',    border: 'border-blue-300',    text: 'text-blue-700',    octave: 3, tones: [{ id: 'ep', label: 'エレピ' }, { id: 'piano', label: 'ピアノ' }, { id: 'organ', label: 'オルガン' }] },
      guitar: { key: 'guitar', name: 'ギター隊',     icon: '🎸', desc: 'カッティング＆フレーズ',   accentBg: 'bg-orange-500',  lightBg: 'bg-orange-50',  border: 'border-orange-300',  text: 'text-orange-700',  octave: 3, tones: [{ id: 'cut', label: 'カッティング' }, { id: 'aco', label: 'アコギ' }, { id: 'dist', label: 'ロックリード' }] },
      synth:  { key: 'synth',  name: 'シンセ隊',     icon: '✨', desc: 'キラキラ装飾＆パッド',     accentBg: 'bg-purple-500',  lightBg: 'bg-purple-50',  border: 'border-purple-300',  text: 'text-purple-700',  octave: 5, tones: [{ id: 'bell', label: 'ベル' }, { id: 'pad', label: 'パッド' }, { id: 'pluck', label: 'プラック' }] },
      melody: { key: 'melody', name: 'メロディー隊', icon: '🎺', desc: '主旋律（歌詞が乗る主役）', accentBg: 'bg-teal-500',    lightBg: 'bg-teal-50',    border: 'border-teal-300',    text: 'text-teal-700',    octave: 4, tones: [{ id: 'flute', label: 'フルート風' }, { id: 'lead', label: 'ブライトリード' }, { id: 'chip', label: 'チップチューン(8bit)' }, { id: 'brass', label: 'ブラス風' }] },
      lyrics: { key: 'lyrics', name: '作詞隊',       icon: '🎤', desc: '歌詞づくり＆音符連動',     accentBg: 'bg-pink-500',    lightBg: 'bg-pink-50',    border: 'border-pink-300',    text: 'text-pink-700',    isLyrics: true }
    };

    const INST_KEYS = ['beat', 'chord', 'guitar', 'synth', 'melody'];
    const MELODIC_KEYS = ['chord', 'guitar', 'synth', 'melody'];
    const DRUM_ROWS = ['クラッシュ', 'クラップ', 'ハイハット', 'スネア', 'キック'];
    const TOPIC_WORDS = ['チャイム', '放課後', '黒板', '全力', '笑い声', '青空', '席替え', '給食', 'ダッシュ', '仲間', 'テスト', '明日へ', 'ピース', '未来', 'チョーク'];

    function midiToFreq(m) { return 440 * Math.pow(2, (m - 69) / 12); }

    function getScaleRowsForPart(partKey) {
      const kIdx = Math.max(0, ALL_KEYS.indexOf(sessionData.key));
      const scaleId = sessionData.partScales[partKey] || 'major_penta';
      const intervals = SCALES[scaleId]?.intervals || SCALES.major_penta.intervals;
      const baseMidi = 12 * (PARTS[partKey].octave + 1) + kIdx;
      return [...intervals].reverse().map(semi => {
        const midi = baseMidi + semi;
        return { label: NOTE_JP[midi % 12], midi, freq: midiToFreq(midi) };
      });
    }

    function getChordsForSection(sec) {
      const kIdx = Math.max(0, ALL_KEYS.indexOf(sessionData.key));
      const degrees = sessionData.chordProgressions[sec] || ['I', 'V', 'vi', 'IV'];
      return degrees.map(deg => {
        const info = DEGREE_MAP[deg] || DEGREE_MAP['I'];
        const rootSemi = (kIdx + info.semi) % 12;
        const name = ALL_KEYS[rootSemi] + (info.type === 'min' ? 'm' : '');
        const third = info.type === 'min' ? 3 : 4;
        const rootMidi = 48 + rootSemi;
        return {
          deg,
          name,
          bassFreq: midiToFreq(36 + rootSemi),
          freqs: [midiToFreq(rootMidi), midiToFreq(rootMidi + third), midiToFreq(rootMidi + 7)]
        };
      });
    }

    /* =========================================================
       2. 日本語モーラ分割 ＆ メロディー音符抽出
       ========================================================= */
    function splitJapaneseMoras(text) {
      if (!text) return [];
      const cleaned = text.replace(/[、。,.!?！？「」『』()（）\[\]【】\r\n]/g, ' ').trim();
      if (!cleaned) return [];
      const smallChars = /^[ゃゅょぁぃぅぇぉャュョァィゥェォ]$/;
      const tokens = cleaned.split(/[\s　]+/).filter(Boolean);
      const out = [];
      tokens.forEach(tok => {
        const chars = Array.from(tok);
        let i = 0;
        while (i < chars.length) {
          if (chars[i + 1] && smallChars.test(chars[i + 1])) {
            out.push(chars[i] + chars[i + 1]);
            i += 2;
          } else {
            out.push(chars[i]);
            i += 1;
          }
        }
      });
      return out;
    }

    function extractMelodyNotes(pat) {
      const grid = getGrid('melody', pat);
      const rows = getScaleRowsForPart('melody');
      const notes = [];
      for (let s = 0; s < 16; s++) {
        for (let r = 0; r < rows.length; r++) {
          if (grid[r] && grid[r][s] === 1) {
            notes.push({ step: s, row: r, label: rows[r].label, freq: rows[r].freq });
            break;
          }
        }
      }
      return notes;
    }

    /* =========================================================
       3. セッションデータ ＆ 状態管理
       ========================================================= */
    function emptyGrid(rows) {
      return Array.from({ length: rows }, () => Array(16).fill(0));
    }

    function createDefaultData() {
      const tracks = {};
      INST_KEYS.forEach(k => {
        const rows = k === 'beat' ? 5 : 7;
        tracks[k] = {
          A: JSON.stringify(emptyGrid(rows)),
          B: JSON.stringify(emptyGrid(rows)),
          C: JSON.stringify(emptyGrid(rows))
        };
      });
      return {
        bpm: 120,
        key: 'C',
        bassStyle: 'octave',
        bFill: true,
        chordProgressions: {
          A: ['I', 'V', 'vi', 'IV'],
          B: ['ii', 'iii', 'IV', 'V'],
          C: ['IV', 'V', 'iii', 'vi']
        },
        partScales: {
          chord: 'major_penta',
          guitar: 'major_penta',
          synth: 'major_penta',
          melody: 'major_penta'
        },
        tones: { chord: 'ep', guitar: 'cut', synth: 'bell', melody: 'flute' },
        labels: { beat: '', chord: '', guitar: '', synth: '', melody: '', lyrics: '' },
        security: {
          teacherPin: '1234',
          masterPartLock: true,
          partLocks: { beat: true, chord: true, guitar: true, synth: true, melody: true, lyrics: true },
          partCodes: { beat: '101', chord: '202', guitar: '303', synth: '404', melody: '505', lyrics: '606' }
        },
        tracks,
        lyrics: { intro: '', A: '', B: '', C: '' },
        livePads: { beat: true, chord: true, guitar: true, synth: true, melody: true, lyrics: true }
      };
    }

    function mergeData(inc) {
      const def = createDefaultData();
      if (!inc || typeof inc !== 'object') return def;
      return {
        ...def,
        ...inc,
        chordProgressions: { ...def.chordProgressions, ...(inc.chordProgressions || {}) },
        partScales: { ...def.partScales, ...(inc.partScales || {}) },
        tones: { ...def.tones, ...(inc.tones || {}) },
        labels: { ...def.labels, ...(inc.labels || {}) },
        security: {
          ...def.security,
          ...(inc.security || {}),
          partLocks: { ...def.security.partLocks, ...(inc.security?.partLocks || {}) },
          partCodes: { ...def.security.partCodes, ...(inc.security?.partCodes || {}) }
        },
        tracks: { ...def.tracks, ...(inc.tracks || {}) },
        lyrics: { ...def.lyrics, ...(inc.lyrics || {}) },
        livePads: { ...def.livePads, ...(inc.livePads || {}) }
      };
    }

    let sessionData = createDefaultData();
    let currentView = 'lobby';
    let activePartKey = 'beat';
    let editPattern = 'A';
    let activeLyricTab = 'A';
    let playMode = 'loop';
    let roomId = 'class-1';

    // ローカル認証・ミキサー状態
    let isTeacherUnlocked = false;
    let pendingTeacherAction = null; // 'teacher' | 'live' | 'host'
    let unlockedPartsLocal = {};
    let pendingPartKey = null;
    let currentPartReadOnly = false;
    let partVolumes = { beat: 0.85, chord: 0.85, guitar: 0.85, synth: 0.85, melody: 0.9 };
    let soloPartKey = null;
    let mutedParts = {};

    function storageKey() { return `css_studio_v4_${roomId}`; }
    function saveLocalBackup() {
      try { localStorage.setItem(storageKey(), JSON.stringify(sessionData)); } catch {}
    }
    function loadLocalBackup() {
      try {
        const raw = localStorage.getItem(storageKey());
        if (raw) return mergeData(JSON.parse(raw));
      } catch {}
      return null;
    }

    function getGrid(partKey, pat) {
      const rowsNeeded = partKey === 'beat' ? 5 : 7;
      try {
        const parsed = JSON.parse(sessionData.tracks[partKey][pat]);
        if (Array.isArray(parsed) && parsed.length >= rowsNeeded) return parsed;
      } catch {}
      return emptyGrid(rowsNeeded);
    }

    /* =========================================================
       4. 3段構えの同時編集エンジン（PeerJS / Supabase HTTPS / 合体コード）
       ========================================================= */
    // syncMode: 'none' | 'peer_host' | 'peer_guest' | 'supabase' | 'local'
    let syncMode = 'none';
    let peer = null;
    let hostConnections = new Map(); // host用: peerId -> DataConnection
    let guestConn = null;            // guest用: DataConnection
    let reconnectTimer = null;

    // Supabase設定
    let supabaseConfig = { url: '', key: '' };
    let supabasePollTimer = null;
    let supabaseSyncing = false;

    // 日本語ルームコードも安全な英数字ハッシュIDに変換
    function hashRoomCode(str) {
      let h1 = 0xdeadbeef ^ str.length, h2 = 0x41c6ce57 ^ str.length;
      for (let i = 0; i < str.length; i++) {
        const ch = str.charCodeAt(i);
        h1 = Math.imul(h1 ^ ch, 2654435761);
        h2 = Math.imul(h2 ^ ch, 1597334677);
      }
      h1 = Math.imul(h1 ^ (h1 >>> 16), 2246822507) ^ Math.imul(h2 ^ (h2 >>> 13), 3266489909);
      h2 = Math.imul(h2 ^ (h2 >>> 16), 2246822507) ^ Math.imul(h1 ^ (h1 >>> 13), 3266489909);
      return (4294967296 * (2097151 & h2) + (h1 >>> 0)).toString(36);
    }

    function getHostPeerId(rId) {
      return `css-studio-v4-host-${hashRoomCode(rId)}`;
    }

    function setSyncBadge(text, dotClass, showReconnect = false) {
      document.getElementById('sync-dot').className = `w-2 h-2 rounded-full ${dotClass}`;
      document.getElementById('sync-status').textContent = text;
      document.getElementById('btn-manual-reconnect').classList.toggle('hidden', !showReconnect);
    }

    function cleanupNetwork() {
      clearInterval(reconnectTimer);
      clearInterval(supabasePollTimer);
      hostConnections.forEach(c => { try { c.close(); } catch {} });
      hostConnections.clear();
      if (guestConn) { try { guestConn.close(); } catch {} guestConn = null; }
      if (peer) { try { peer.destroy(); } catch {} peer = null; }
    }

    // パッチを sessionData に安全に適用（上書き事故防止）
    function applyPatchToState(patch) {
      if (!patch || !patch.type) return;
      switch (patch.type) {
        case 'FULL_STATE':
          sessionData = mergeData(patch.data);
          break;
        case 'PATCH_PART':
          if (sessionData.tracks[patch.partKey]) {
            sessionData.tracks[patch.partKey][patch.pattern] = patch.grid;
          }
          break;
        case 'SET_BPM':
          sessionData.bpm = patch.bpm;
          break;
        case 'SET_KEY':
          sessionData.key = patch.key;
          break;
        case 'SET_BASS':
          sessionData.bassStyle = patch.bassStyle;
          break;
        case 'SET_BFILL':
          sessionData.bFill = patch.bFill;
          break;
        case 'SET_CHORDS':
          sessionData.chordProgressions[patch.sec] = patch.chords;
          break;
        case 'SET_PART_SCALE':
          sessionData.partScales[patch.partKey] = patch.scaleId;
          break;
        case 'SET_ALL_SCALES':
          sessionData.partScales = patch.partScales;
          break;
        case 'SET_TONE':
          sessionData.tones[patch.partKey] = patch.tone;
          break;
        case 'SET_LYRICS':
          sessionData.lyrics[patch.sec] = patch.text;
          break;
        case 'SET_SECURITY':
          sessionData.security = patch.security;
          break;
        case 'SET_LABEL':
          sessionData.labels[patch.partKey] = patch.label;
          break;
        case 'SET_LIVE_PADS':
          sessionData.livePads = patch.livePads;
          break;
        case 'MERGE_PART_BUNDLE':
          if (patch.partKey === 'lyrics') {
            sessionData.lyrics = { ...sessionData.lyrics, ...patch.lyrics };
          } else if (sessionData.tracks[patch.partKey]) {
            sessionData.tracks[patch.partKey] = patch.tracks;
            if (patch.scale) sessionData.partScales[patch.partKey] = patch.scale;
            if (patch.tone) sessionData.tones[patch.partKey] = patch.tone;
            if (patch.chordProgressions) sessionData.chordProgressions = patch.chordProgressions;
            if (patch.bpm && patch.partKey === 'beat') sessionData.bpm = patch.bpm;
          }
          break;
      }
      saveLocalBackup();
    }

    // 変更をネットワークへ送信（モード別）
    function dispatchPatch(patch) {
      applyPatchToState(patch);

      if (syncMode === 'peer_host') {
        broadcastFromHost(patch);
      } else if (syncMode === 'peer_guest') {
        if (guestConn && guestConn.open) {
          guestConn.send(patch);
        } else {
          showToast('先生の部屋と再接続中です...', '⚠️');
        }
      } else if (syncMode === 'supabase') {
        pushPatchToSupabase(patch);
      }
    }

    function broadcastFromHost(msg, excludePeerId = null) {
      hostConnections.forEach((conn, pid) => {
        if (pid !== excludePeerId && conn.open) {
          try { conn.send(msg); } catch {}
        }
      });
    }

    // --- A. PeerJS 先生ホスト開始 ---
    window.startTeacherHostFlow = () => {
      const inputRoom = document.getElementById('lobby-room-input').value.trim() || 'class-1';
      roomId = inputRoom;
      document.getElementById('header-room-code').textContent = roomId;

      if (isTeacherUnlocked) {
        initPeerHost();
      } else {
        pendingTeacherAction = 'host';
        openTeacherPinModal();
      }
    };

    function initPeerHost() {
      if (typeof Peer === 'undefined') {
        showToast('PeerJSの読み込み中です。少し待ってからもう一度押してください', '⚠️');
        return;
      }
      cleanupNetwork();
      syncMode = 'peer_host';

      // 過去データの復元
      const restored = loadLocalBackup();
      if (restored) {
        sessionData = restored;
      }

      const hostId = getHostPeerId(roomId);
      setSyncBadge('部屋を開いています...', 'bg-amber-400 animate-pulse');

      peer = new Peer(hostId, { debug: 1 });

      peer.on('open', () => {
        updateHostStatusBadge();
        showLobbyParts();
        showToast(`部屋「${roomId}」を開きました！生徒は入室できます`, '📡');
        enterView('teacher');
      });

      peer.on('connection', (conn) => {
        conn.on('open', () => {
          hostConnections.set(conn.peer, conn);
          updateHostStatusBadge();
          // 新規接続生徒へ現在の最新全データを送信
          conn.send({ type: 'FULL_STATE', data: sessionData });
        });

        conn.on('data', (msg) => {
          applyPatchToState(msg);
          // 送信元以外の全生徒へブロードキャスト
          broadcastFromHost(msg, conn.peer);
          syncUI();
        });

        conn.on('close', () => {
          hostConnections.delete(conn.peer);
          updateHostStatusBadge();
        });

        conn.on('error', () => {
          hostConnections.delete(conn.peer);
          updateHostStatusBadge();
        });
      });

      peer.on('error', (err) => {
        console.warn('Host Peer error:', err);
        if (err.type === 'unavailable-id') {
          setSyncBadge('同じ部屋名がすでに開かれています', 'bg-rose-500');
          showToast('同じルームコードが既に使用中です。別のコードにするかタブを閉じてください', '⚠️');
        } else {
          setSyncBadge('通信エラー（クラウド同期も使えます）', 'bg-rose-500');
          showToast('WebRTC接続エラー。校内Wi-Fi制限時は「☁️ クラウド同期設定」をお試しください', '⚠️');
        }
      });
    }

    function updateHostStatusBadge() {
      if (syncMode !== 'peer_host') return;
      setSyncBadge(`🟢 同時編集ON（接続中：${hostConnections.size}台）`, 'bg-emerald-500');
    }

    // --- B. PeerJS 生徒ゲスト接続 ---
    window.joinAsStudentGuest = () => {
      const inputRoom = document.getElementById('lobby-room-input').value.trim() || 'class-1';
      roomId = inputRoom;
      document.getElementById('header-room-code').textContent = roomId;
      connectGuestPeer();
    };

    function connectGuestPeer() {
      if (typeof Peer === 'undefined') {
        showToast('PeerJSの読み込み中です。少し待ってからもう一度押してください', '⚠️');
        return;
      }
      cleanupNetwork();
      syncMode = 'peer_guest';
      const targetHostId = getHostPeerId(roomId);
      setSyncBadge('先生の部屋に接続中...', 'bg-amber-400 animate-pulse');

      peer = new Peer({ debug: 1 });

      peer.on('open', () => {
        openGuestConnection(targetHostId);
      });

      peer.on('error', (err) => {
        console.warn('Guest Peer error:', err);
        setSyncBadge('先生の部屋が見つかりません（再接続待機）', 'bg-rose-500', true);
        scheduleGuestReconnect(targetHostId);
      });
    }

    function openGuestConnection(targetHostId) {
      if (!peer || peer.destroyed) return;
      guestConn = peer.connect(targetHostId, { reliable: true });

      guestConn.on('open', () => {
        clearInterval(reconnectTimer);
        setSyncBadge('🟢 先生の部屋と同期中', 'bg-emerald-500', false);
        showLobbyParts();
        showToast(`先生の部屋「${roomId}」に入室しました！`, '🚀');
      });

      guestConn.on('data', (msg) => {
        applyPatchToState(msg);
        syncUI();
      });

      guestConn.on('close', () => {
        setSyncBadge('接続が切れました（自動再接続中...）', 'bg-amber-400 animate-pulse', true);
        scheduleGuestReconnect(targetHostId);
      });

      guestConn.on('error', () => {
        setSyncBadge('接続エラー（自動再接続中...）', 'bg-rose-500', true);
        scheduleGuestReconnect(targetHostId);
      });
    }

    function scheduleGuestReconnect(targetHostId) {
      clearInterval(reconnectTimer);
      reconnectTimer = setInterval(() => {
        if (syncMode !== 'peer_guest') { clearInterval(reconnectTimer); return; }
        if (guestConn && guestConn.open) { clearInterval(reconnectTimer); return; }
        if (!peer || peer.destroyed) {
          connectGuestPeer();
        } else {
          openGuestConnection(targetHostId);
        }
      }, 3000);
    }

    window.manualReconnect = () => {
      if (syncMode === 'peer_guest') {
        showToast('先生の部屋へ再接続しています...', '🔄');
        connectGuestPeer();
      } else if (syncMode === 'supabase') {
        pollSupabaseOnce();
      }
    };

    // --- C. Supabase HTTPS同期（抜け道①） ---
    window.openCloudModal = () => {
      document.getElementById('sb-url-input').value = supabaseConfig.url || '';
      document.getElementById('sb-key-input').value = supabaseConfig.key || '';
      document.getElementById('cloud-modal').classList.remove('hidden');
    };

    window.copySupabaseSql = () => {
      const sql = document.getElementById('sb-sql-code').textContent;
      copyTextToClipboard(sql, 'SQLをコピーしました！SupabaseのSQL Editorで実行してください');
    };

    window.saveAndConnectSupabase = () => {
      const url = document.getElementById('sb-url-input').value.trim().replace(/\/+$/, '');
      const key = document.getElementById('sb-key-input').value.trim();
      if (!url || !key) {
        showToast('Project URL と anon public key を両方入力してください', '⚠️');
        return;
      }
      roomId = document.getElementById('lobby-room-input').value.trim() || roomId || 'class-1';
      document.getElementById('header-room-code').textContent = roomId;
      supabaseConfig = { url, key };
      try { localStorage.setItem('css_sb_cfg', JSON.stringify(supabaseConfig)); } catch {}
      window.closeModal('cloud-modal');
      startSupabaseSync();
    };

    function startSupabaseSync() {
      cleanupNetwork();
      syncMode = 'supabase';
      setSyncBadge('☁️ HTTPS同期接続中...', 'bg-amber-400 animate-pulse');
      showLobbyParts();

      pollSupabaseOnce(true);
      supabasePollTimer = setInterval(() => pollSupabaseOnce(false), 1500);
    }

    async function pollSupabaseOnce(isFirst = false) {
      if (syncMode !== 'supabase' || !supabaseConfig.url || !supabaseConfig.key) return;
      try {
        const res = await fetch(
          `${supabaseConfig.url}/rest/v1/class_rooms?room_id=eq.${encodeURIComponent(roomId)}&select=data`,
          {
            headers: {
              'apikey': supabaseConfig.key,
              'Authorization': `Bearer ${supabaseConfig.key}`
            }
          }
        );
        if (!res.ok) throw new Error('HTTP ' + res.status);
        const rows = await res.json();
        if (rows && rows.length > 0 && rows[0].data) {
          sessionData = mergeData(rows[0].data);
          saveLocalBackup();
          syncUI();
        } else if (isFirst) {
          await upsertSupabaseFull();
        }
        setSyncBadge('🟢 クラウドHTTPS同期中', 'bg-emerald-500', false);
      } catch (e) {
        console.warn('Supabase poll error:', e);
        setSyncBadge('☁️ HTTPS同期エラー', 'bg-rose-500', true);
      }
    }

    async function pushPatchToSupabase(patch) {
      if (supabaseSyncing) return;
      supabaseSyncing = true;
      try {
        // 最新を取得してパッチだけマージして書き戻す（他班の上書き防止）
        const res = await fetch(
          `${supabaseConfig.url}/rest/v1/class_rooms?room_id=eq.${encodeURIComponent(roomId)}&select=data`,
          {
            headers: {
              'apikey': supabaseConfig.key,
              'Authorization': `Bearer ${supabaseConfig.key}`
            }
          }
        );
        if (res.ok) {
          const rows = await res.json();
          if (rows && rows.length > 0 && rows[0].data) {
            sessionData = mergeData(rows[0].data);
            applyPatchToState(patch);
          }
        }
        await upsertSupabaseFull();
      } catch (e) {
        console.warn('Supabase push error:', e);
      } finally {
        supabaseSyncing = false;
      }
    }

    async function upsertSupabaseFull() {
      await fetch(`${supabaseConfig.url}/rest/v1/class_rooms`, {
        method: 'POST',
        headers: {
          'apikey': supabaseConfig.key,
          'Authorization': `Bearer ${supabaseConfig.key}`,
          'Content-Type': 'application/json',
          'Prefer': 'resolution=merge-duplicates'
        },
        body: JSON.stringify({
          room_id: roomId,
          data: sessionData,
          updated_at: new Date().toISOString()
        })
      });
    }

    window.copyStudentSyncUrl = () => {
      const url = document.getElementById('sb-url-input').value.trim().replace(/\/+$/, '');
      const key = document.getElementById('sb-key-input').value.trim();
      const rId = document.getElementById('lobby-room-input').value.trim() || roomId || 'class-1';
      if (!url || !key) {
        showToast('先に Project URL と anon public key を入力してください', '⚠️');
        return;
      }
      const payload = btoa(unescape(encodeURIComponent(JSON.stringify({ r: rId, u: url, k: key }))));
      const base = location.href.split('#')[0];
      const fullUrl = `${base}#sync=${payload}`;
      copyTextToClipboard(fullUrl, '設定入り生徒用URLをコピーしました！Classroom等で配布してください');
    };

    // URLハッシュ #sync=... からの自動接続
    function checkAutoSyncFromHash() {
      const h = location.hash || '';
      if (!h.startsWith('#sync=')) return false;
      try {
        const b64 = h.slice(6);
        const obj = JSON.parse(decodeURIComponent(escape(atob(b64))));
        if (obj.r && obj.u && obj.k) {
          roomId = obj.r;
          supabaseConfig = { url: obj.u, key: obj.k };
          document.getElementById('lobby-room-input').value = roomId;
          document.getElementById('header-room-code').textContent = roomId;
          startSupabaseSync();
          showToast(`ルーム「${roomId}」へクラウド自動接続しました！`, '☁️');
          return true;
        }
      } catch (e) {
        console.warn('Hash parse error:', e);
      }
      return false;
    }

    // --- D. 1台だけでお試し（ローカルモード） ---
    window.enterLocalPracticeMode = () => {
      cleanupNetwork();
      syncMode = 'local';
      roomId = document.getElementById('lobby-room-input').value.trim() || 'class-1';
      document.getElementById('header-room-code').textContent = roomId;
      const restored = loadLocalBackup();
      if (restored) sessionData = restored;
      setSyncBadge('🧪 お試しモード（1台のみ）', 'bg-slate-400', false);
      showLobbyParts();
      syncUI();
      showToast('1台お試しモードで開きました', '🧪');
    };

    function showLobbyParts() {
      document.getElementById('lobby-connect-panel').classList.add('hidden');
      document.getElementById('lobby-parts-section').classList.remove('hidden');
      renderLobby();
    }

    window.showConnectPanelAgain = () => {
      document.getElementById('lobby-connect-panel').classList.remove('hidden');
      document.getElementById('lobby-parts-section').classList.add('hidden');
    };

    // --- E. 抜け道②：ワンクリック「パート合体コード」 ---
    window.exportCurrentPartCode = () => {
      const pk = activePartKey;
      let bundle = { partKey: pk };
      if (pk === 'lyrics') {
        bundle.lyrics = sessionData.lyrics;
      } else {
        bundle.tracks = sessionData.tracks[pk];
        if (sessionData.partScales[pk]) bundle.scale = sessionData.partScales[pk];
        if (sessionData.tones[pk]) bundle.tone = sessionData.tones[pk];
        if (pk === 'chord') bundle.chordProgressions = sessionData.chordProgressions;
        if (pk === 'beat') bundle.bpm = sessionData.bpm;
      }
      const code = 'CSSPART:' + btoa(unescape(encodeURIComponent(JSON.stringify(bundle))));
      copyTextToClipboard(code, `${PARTS[pk].name}の合体コードをコピーしました！先生に送ろう`);
    };

    window.openMergeCodeModal = () => {
      document.getElementById('merge-code-input').value = '';
      document.getElementById('merge-code-modal').classList.remove('hidden');
    };

    window.executeMergePartCode = () => {
      const raw = document.getElementById('merge-code-input').value.trim();
      if (!raw.startsWith('CSSPART:')) {
        showToast('CSSPART: から始まる正しいコードを貼り付けてください', '⚠️');
        return;
      }
      try {
        const bundle = JSON.parse(decodeURIComponent(escape(atob(raw.slice(8)))));
        if (!bundle.partKey || !PARTS[bundle.partKey]) throw new Error('invalid');
        dispatchPatch({ type: 'MERGE_PART_BUNDLE', ...bundle });
        syncUI();
        window.closeModal('merge-code-modal');
        showToast(`${PARTS[bundle.partKey].name}のデータを曲に合体しました！`, '📥');
      } catch {
        showToast('コードの読み込みに失敗しました。文字欠けがないか確認してください', '⚠️');
      }
    };

    /* =========================================================
       5. 認証・ロック制御（先生PIN & パート編集ロック）
       ========================================================= */
    function openTeacherPinModal() {
      document.getElementById('teacher-pin-input').value = '';
      document.getElementById('teacher-pin-error').classList.add('hidden');
      document.getElementById('teacher-pin-modal').classList.remove('hidden');
      setTimeout(() => document.getElementById('teacher-pin-input').focus(), 50);
    }

    window.requestTeacherArea = (targetView) => {
      if (isTeacherUnlocked) {
        enterView(targetView);
        return;
      }
      pendingTeacherAction = targetView;
      openTeacherPinModal();
    };

    window.submitTeacherPin = () => {
      const val = document.getElementById('teacher-pin-input').value.trim();
      if (val === String(sessionData.security.teacherPin)) {
        isTeacherUnlocked = true;
        window.closeModal('teacher-pin-modal');
        if (pendingTeacherAction === 'host') {
          initPeerHost();
        } else {
          showToast('先生モードのロックを解除しました', '🔓');
          enterView(pendingTeacherAction || 'teacher');
        }
      } else {
        document.getElementById('teacher-pin-error').classList.remove('hidden');
      }
    };

    window.lockTeacherSession = () => {
      isTeacherUnlocked = false;
      showToast('先生ロックをかけました', '🔒');
      if (currentView === 'teacher' || currentView === 'live') {
        enterView('lobby');
      } else {
        syncUI();
      }
    };

    function isPartLockedForCurrentUser(partKey) {
      if (isTeacherUnlocked) return false;
      if (!sessionData.security.masterPartLock) return false;
      if (!sessionData.security.partLocks[partKey]) return false;
      return !unlockedPartsLocal[partKey];
    }

    window.selectPartFromLobby = (partKey) => {
      ensureAudioContext();
      if (!isPartLockedForCurrentUser(partKey)) {
        currentPartReadOnly = false;
        enterView(PARTS[partKey].isLyrics ? 'lyrics' : 'instrument', partKey);
        return;
      }
      pendingPartKey = partKey;
      document.getElementById('part-pin-modal-title').textContent = `🔒 ${PARTS[partKey].name} の編集ロック`;
      document.getElementById('part-pin-input').value = '';
      document.getElementById('part-pin-error').classList.add('hidden');
      document.getElementById('part-pin-modal').classList.remove('hidden');
      setTimeout(() => document.getElementById('part-pin-input').focus(), 50);
    };

    window.promptUnlockCurrentPart = () => window.selectPartFromLobby(activePartKey);

    window.submitPartPin = () => {
      if (!pendingPartKey) return;
      const val = document.getElementById('part-pin-input').value.trim();
      const correct = String(sessionData.security.partCodes[pendingPartKey] || '');
      if (val === correct) {
        unlockedPartsLocal[pendingPartKey] = true;
        currentPartReadOnly = false;
        window.closeModal('part-pin-modal');
        showToast(`${PARTS[pendingPartKey].name} の編集ロックを解除しました！`, '🔓');
        enterView(PARTS[pendingPartKey].isLyrics ? 'lyrics' : 'instrument', pendingPartKey);
      } else {
        document.getElementById('part-pin-error').classList.remove('hidden');
      }
    };

    window.openPartReadOnly = () => {
      if (!pendingPartKey) return;
      currentPartReadOnly = true;
      window.closeModal('part-pin-modal');
      enterView(PARTS[pendingPartKey].isLyrics ? 'lyrics' : 'instrument', pendingPartKey);
    };

    function enterView(view, partKey = null) {
      if (partKey) activePartKey = partKey;
      currentView = view;
      ['lobby', 'teacher', 'instrument', 'lyrics', 'live'].forEach(v => {
        document.getElementById(`view-${v}`).classList.toggle('hidden', v !== view);
      });
      document.getElementById('btn-back-lobby').classList.toggle('hidden', view === 'lobby');
      document.getElementById('transport-bar').classList.toggle('hidden', view === 'lobby');
      if (view === 'live') resizeVisualizer();
      syncUI();
    }

    window.goLobby = () => enterView('lobby');

    /* =========================================================
       6. UI描画
       ========================================================= */
    function syncUI() {
      const kIdx = Math.max(0, ALL_KEYS.indexOf(sessionData.key));
      document.getElementById('header-room-code').textContent = roomId;
      document.getElementById('header-key-badge').textContent = `${sessionData.key}（${NOTE_JP[kIdx]}）`;
      document.getElementById('teacher-unlocked-badge').classList.toggle('hidden', !isTeacherUnlocked);

      const canEditBpm = isTeacherUnlocked || (currentView === 'instrument' && activePartKey === 'beat' && !currentPartReadOnly);
      document.getElementById('bpm-control-editable').classList.toggle('hidden', !canEditBpm);
      document.getElementById('bpm-control-locked').classList.toggle('hidden', canEditBpm);
      document.getElementById('bpm-slider').value = sessionData.bpm;
      document.getElementById('bpm-display').textContent = sessionData.bpm;
      document.getElementById('bpm-locked-value').textContent = sessionData.bpm;

      updateChordPillsUI(currentSectionNow, currentBarInFour);

      if (currentView === 'lobby') renderLobby();
      if (currentView === 'teacher') renderTeacherView();
      if (currentView === 'instrument') renderInstrumentView();
      if (currentView === 'lyrics') renderLyricsView();
      if (currentView === 'live') renderLivePads();
    }

    function renderLobby() {
      const container = document.getElementById('lobby-part-cards');
      container.innerHTML = '';
      Object.values(PARTS).forEach(part => {
        const label = (sessionData.labels[part.key] || '').trim();
        const locked = isPartLockedForCurrentUser(part.key);
        const card = document.createElement('button');
        card.onclick = () => window.selectPartFromLobby(part.key);
        card.className = `text-left p-5 rounded-3xl bg-white hover:${part.lightBg} border-2 ${part.border} shadow-sm hover:shadow-md transition transform hover:-translate-y-0.5 active:scale-95 flex flex-col gap-2.5`;
        card.innerHTML = `
          <div class="flex items-center justify-between">
            <span class="text-4xl">${part.icon}</span>
            <div class="flex items-center gap-1.5">
              ${label ? `<span class="px-2.5 py-0.5 rounded-full text-xs font-black bg-indigo-100 text-indigo-800">${escapeHtml(label)}</span>` : ''}
              <span class="px-2 py-0.5 rounded-full text-[11px] font-black ${locked ? 'bg-slate-100 text-slate-600' : 'bg-emerald-100 text-emerald-700'}">
                ${locked ? '🔒 ロック中' : '🔓 編集OK'}
              </span>
            </div>
          </div>
          <div class="text-xl font-black ${part.text}">${part.name}</div>
          <div class="text-xs font-bold text-slate-500">${part.desc}</div>
        `;
        container.appendChild(card);
      });
    }

    function renderTeacherView() {
      const keySel = document.getElementById('t-key-select');
      if (keySel.options.length === 0) {
        ALL_KEYS.forEach((k, i) => {
          const opt = document.createElement('option');
          opt.value = k;
          opt.textContent = `${k}（${NOTE_JP[i]}）`;
          keySel.appendChild(opt);
        });
      }
      keySel.value = sessionData.key;
      document.getElementById('t-bass-select').value = sessionData.bassStyle;
      document.getElementById('t-bfill-check').checked = !!sessionData.bFill;
      document.getElementById('t-master-lock').checked = !!sessionData.security.masterPartLock;

      // セクション別コード進行エディタ
      const chordEditor = document.getElementById('teacher-chord-editor');
      chordEditor.innerHTML = '';
      [{ k: 'A', label: '🌤️ Aメロ' }, { k: 'B', label: '⚡ Bメロ' }, { k: 'C', label: '🔥 サビ' }].forEach(sec => {
        const box = document.createElement('div');
        box.className = 'bg-white border border-blue-200 rounded-2xl p-3 space-y-2';
        const chords = getChordsForSection(sec.k);
        const presetOpts = `<option value="">プリセットから選ぶ...</option>` +
          CHORD_PRESETS.map(p => `<option value="${p.id}">${p.name}</option>`).join('');

        box.innerHTML = `
          <div class="flex items-center justify-between gap-2">
            <span class="text-xs font-black text-slate-800">${sec.label}</span>
            <select onchange="window.applyChordPreset('${sec.k}', this.value); this.value='';" class="bg-blue-50 border border-blue-200 rounded-lg px-2 py-0.5 text-[11px] font-bold text-blue-900 cursor-pointer max-w-[175px]">
              ${presetOpts}
            </select>
          </div>
          <div class="grid grid-cols-4 gap-1.5">
            ${chords.map((ch, idx) => `
              <div class="flex flex-col items-center bg-slate-50 border border-slate-200 rounded-xl p-1.5">
                <span class="text-[10px] font-bold text-slate-400">${idx + 1}小節</span>
                <select onchange="window.changeChordDegree('${sec.k}', ${idx}, this.value)" class="w-full text-center bg-white border border-slate-300 rounded-lg py-0.5 text-xs font-black text-indigo-700 mt-0.5 cursor-pointer">
                  ${ALL_DEGREES.map(d => `<option value="${d}" ${d === ch.deg ? 'selected' : ''}>${d}</option>`).join('')}
                </select>
                <span class="text-[11px] font-black text-slate-700 mt-0.5">${ch.name}</span>
              </div>
            `).join('')}
          </div>
        `;
        chordEditor.appendChild(box);
      });

      // 6パートのロック・パスコード・ラベル
      const secGrid = document.getElementById('teacher-part-security-grid');
      secGrid.innerHTML = '';
      Object.values(PARTS).forEach(part => {
        const isLocked = !!sessionData.security.partLocks[part.key];
        const codeVal = sessionData.security.partCodes[part.key] || '';
        const labelVal = sessionData.labels[part.key] || '';
        const card = document.createElement('div');
        card.className = 'bg-white border border-amber-200 rounded-2xl p-3 space-y-2';
        card.innerHTML = `
          <div class="flex items-center justify-between">
            <span class="text-xs font-black text-slate-900">${part.icon} ${part.name}</span>
            <label class="flex items-center gap-1 text-[11px] font-bold text-slate-600 cursor-pointer">
              <input type="checkbox" ${isLocked ? 'checked' : ''} onchange="window.toggleSinglePartLock('${part.key}', this.checked)" class="accent-amber-500">
              <span>ロック</span>
            </label>
          </div>
          <div class="flex items-center gap-1.5">
            <span class="text-[11px] font-bold text-slate-500 shrink-0">PIN:</span>
            <input type="text" maxlength="6" value="${escapeHtml(codeVal)}" onchange="window.updatePartCode('${part.key}', this.value)" class="w-20 bg-slate-50 border border-slate-300 rounded-lg px-2 py-0.5 text-xs font-black text-slate-900">
            <input type="text" maxlength="12" value="${escapeHtml(labelVal)}" placeholder="任意ラベル" onchange="window.updatePartLabel('${part.key}', this.value)" class="flex-1 min-w-0 bg-slate-50 border border-slate-300 rounded-lg px-2 py-0.5 text-xs font-bold text-indigo-700">
          </div>
        `;
        secGrid.appendChild(card);
      });

      const jump = document.getElementById('teacher-jump-buttons');
      jump.innerHTML = '';
      Object.values(PARTS).forEach(part => {
        const btn = document.createElement('button');
        btn.onclick = () => {
          currentPartReadOnly = false;
          enterView(part.isLyrics ? 'lyrics' : 'instrument', part.key);
        };
        btn.className = 'px-2.5 py-1 rounded-lg bg-white hover:bg-slate-100 border border-slate-300 text-xs font-black text-slate-800';
        btn.textContent = `${part.icon} ${part.name}`;
        jump.appendChild(btn);
      });
    }

    function renderInstrumentView() {
      const part = PARTS[activePartKey];
      const ro = currentPartReadOnly && !isTeacherUnlocked;

      document.getElementById('inst-readonly-banner').classList.toggle('hidden', !ro);
      document.getElementById('inst-part-icon').textContent = part.icon;
      document.getElementById('inst-part-title').textContent = part.name;

      const labelText = (sessionData.labels[part.key] || '').trim();
      const lBadge = document.getElementById('inst-part-label-badge');
      lBadge.textContent = labelText;
      lBadge.classList.toggle('hidden', !labelText);

      const toneWrap = document.getElementById('inst-tone-wrapper');
      if (part.tones) {
        toneWrap.classList.remove('hidden');
        const sel = document.getElementById('inst-tone-select');
        sel.innerHTML = part.tones.map(t => `<option value="${t.id}">${t.label}</option>`).join('');
        sel.value = sessionData.tones[part.key] || part.tones[0].id;
        sel.disabled = ro;
      } else {
        toneWrap.classList.add('hidden');
      }

      const scaleBar = document.getElementById('inst-scale-bar');
      if (!part.isDrum) {
        scaleBar.classList.remove('hidden');
        const sSel = document.getElementById('inst-scale-select');
        sSel.innerHTML = Object.entries(SCALES).map(([k, v]) => `<option value="${k}">${v.name}</option>`).join('');
        const curScale = sessionData.partScales[part.key] || 'major_penta';
        sSel.value = curScale;
        sSel.disabled = ro;
        document.getElementById('inst-scale-desc').textContent = SCALES[curScale]?.desc || '';
      } else {
        scaleBar.classList.add('hidden');
      }

      const chordBox = document.getElementById('chord-part-prog-box');
      if (activePartKey === 'chord') {
        chordBox.classList.remove('hidden');
        const secLabel = editPattern === 'A' ? 'Aメロ' : editPattern === 'B' ? 'Bメロ' : 'サビ';
        document.getElementById('chord-box-title').textContent = `🎹 ${secLabel}のコード進行（全班の伴奏・自動ベースに連動）`;
        const pSel = document.getElementById('chord-part-preset-sel');
        pSel.innerHTML = `<option value="">プリセットから選ぶ...</option>` +
          CHORD_PRESETS.map(p => `<option value="${p.id}">${p.name}</option>`).join('');
        pSel.disabled = ro;

        const chords = getChordsForSection(editPattern);
        document.getElementById('chord-part-bars').innerHTML = chords.map((ch, idx) => `
          <div class="bg-white border border-blue-200 rounded-xl p-2 flex items-center justify-between gap-2">
            <span class="text-xs font-bold text-slate-400">${idx + 1}小節</span>
            <select ${ro ? 'disabled' : ''} onchange="window.changeChordDegree('${editPattern}', ${idx}, this.value)" class="bg-blue-50 border border-blue-300 rounded-lg px-2 py-0.5 text-xs font-black text-blue-900 cursor-pointer">
              ${ALL_DEGREES.map(d => `<option value="${d}" ${d === ch.deg ? 'selected' : ''}>${d}</option>`).join('')}
            </select>
            <span class="text-xs font-black text-slate-800 min-w-[28px] text-right">${ch.name}</span>
          </div>
        `).join('');
      } else {
        chordBox.classList.add('hidden');
      }

      ['A', 'B', 'C'].forEach(p => {
        const btn = document.getElementById(`pat-btn-${p}`);
        if (p === editPattern) {
          btn.className = p === 'C'
            ? 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition bg-gradient-to-r from-amber-400 to-pink-500 text-slate-950 shadow-sm'
            : 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition bg-indigo-600 text-white shadow-sm';
        } else {
          btn.className = 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition text-slate-600 hover:text-slate-900';
        }
      });

      document.getElementById('inst-edit-actions').classList.toggle('hidden', ro);
      document.getElementById('inst-vol-slider').value = Math.round((partVolumes[activePartKey] ?? 0.85) * 100);
      document.getElementById('inst-solo-btn').className = (soloPartKey === activePartKey)
        ? 'px-2.5 py-1.5 rounded-xl border text-xs font-black transition bg-amber-400 border-amber-500 text-slate-950'
        : 'px-2.5 py-1.5 rounded-xl border text-xs font-black transition bg-white border-slate-300 text-slate-700 hover:bg-slate-100';
      document.getElementById('inst-mute-btn').className = mutedParts[activePartKey]
        ? 'px-2.5 py-1.5 rounded-xl border text-xs font-black transition bg-rose-500 border-rose-600 text-white'
        : 'px-2.5 py-1.5 rounded-xl border text-xs font-black transition bg-white border-slate-300 text-slate-700 hover:bg-slate-100';

      const isMelody = (activePartKey === 'melody');
      document.getElementById('melody-lyric-hint').classList.toggle('hidden', !isMelody);
      let stepLyricMap = {};
      if (isMelody) {
        const notes = extractMelodyNotes(editPattern);
        const moras = splitJapaneseMoras(sessionData.lyrics[editPattern] || '');
        notes.forEach((n, idx) => { stepLyricMap[`${n.row}-${n.step}`] = moras[idx] || '♪'; });
        document.getElementById('melody-note-count-info').textContent = `音数: ${notes.length}音 ／ 歌詞: ${moras.length}音`;
      }

      const stepHeaders = document.getElementById('step-headers');
      stepHeaders.innerHTML = '';
      for (let s = 0; s < 16; s++) {
        const isBeat = s % 4 === 0;
        const d = document.createElement('div');
        d.id = `step-head-${s}`;
        d.className = `text-xs font-black py-1 rounded-md ${isBeat ? 'text-indigo-700 bg-indigo-50' : 'text-slate-400'}`;
        d.textContent = s + 1;
        stepHeaders.appendChild(d);
      }

      const rows = part.isDrum ? DRUM_ROWS.map(l => ({ label: l })) : getScaleRowsForPart(activePartKey);
      const grid = getGrid(activePartKey, editPattern);
      const gridEl = document.getElementById('sequencer-grid');
      gridEl.innerHTML = '';

      rows.forEach((row, rIdx) => {
        const rowDiv = document.createElement('div');
        rowDiv.className = 'grid grid-cols-[100px_repeat(16,minmax(0,1fr))] gap-1.5 items-center';

        const lDiv = document.createElement('div');
        lDiv.className = 'text-xs font-extrabold text-slate-700 bg-slate-100 border border-slate-200 rounded-xl px-2 py-2 text-right truncate';
        lDiv.textContent = row.label;
        rowDiv.appendChild(lDiv);

        for (let s = 0; s < 16; s++) {
          const isOn = grid[rIdx] && grid[rIdx][s] === 1;
          const isBeat = s % 4 === 0;
          const btn = document.createElement('button');
          btn.disabled = ro;
          btn.onclick = () => toggleCell(rIdx, s);

          if (isOn) {
            const lyricBadge = (isMelody && stepLyricMap[`${rIdx}-${s}`]) ? stepLyricMap[`${rIdx}-${s}`] : '';
            btn.className = `step-btn h-10 sm:h-11 rounded-xl ${part.accentBg} text-white font-black text-xs sm:text-sm shadow-sm flex items-center justify-center overflow-hidden ${ro ? 'opacity-80 cursor-not-allowed' : ''}`;
            btn.textContent = lyricBadge;
          } else {
            btn.className = `step-btn h-10 sm:h-11 rounded-xl border ${isBeat ? 'bg-slate-100 border-indigo-200' : 'bg-white border-slate-200'} ${ro ? 'cursor-not-allowed opacity-70' : 'hover:bg-slate-200/70'}`;
          }
          rowDiv.appendChild(btn);
        }
        gridEl.appendChild(rowDiv);
      });
    }

    function renderLyricsView() {
      const ro = currentPartReadOnly && !isTeacherUnlocked;
      document.getElementById('lyrics-readonly-banner').classList.toggle('hidden', !ro);
      document.getElementById('btn-gacha').classList.toggle('hidden', ro);

      const labelText = (sessionData.labels.lyrics || '').trim();
      const lBadge = document.getElementById('lyrics-part-label-badge');
      lBadge.textContent = labelText;
      lBadge.classList.toggle('hidden', !labelText);

      ['intro', 'A', 'B', 'C'].forEach(k => {
        const btn = document.getElementById(`ltab-${k}`);
        btn.className = k === activeLyricTab
          ? 'px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-black transition bg-pink-500 text-white shadow-sm'
          : 'px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-black transition text-slate-600 hover:text-slate-900';
      });

      const titles = { intro: '🎬 イントロ（掛け声・タイトルコール）', A: '🌤️ Aメロの歌詞', B: '⚡ Bメロの歌詞', C: '🔥 サビの歌詞' };
      document.getElementById('lyric-sec-title').textContent = titles[activeLyricTab];

      const ta = document.getElementById('lyric-textarea');
      ta.disabled = ro;
      if (document.activeElement !== ta) {
        ta.value = sessionData.lyrics[activeLyricTab] || '';
      }

      const isIntro = activeLyricTab === 'intro';
      document.getElementById('lyric-timeline-wrap').classList.toggle('hidden', isIntro);
      document.getElementById('btn-preview-lyric-sec').classList.toggle('hidden', isIntro);
      const countBadge = document.getElementById('lyric-count-badge');

      if (isIntro) {
        countBadge.textContent = '掛け声自由入力';
        countBadge.className = 'px-3 py-1 rounded-full text-xs font-black bg-cyan-100 text-cyan-800';
        return;
      }

      const notes = extractMelodyNotes(activeLyricTab);
      const moras = splitJapaneseMoras(sessionData.lyrics[activeLyricTab] || '');
      const diff = moras.length - notes.length;

      if (notes.length === 0) {
        countBadge.textContent = `音数チェック 0 / 0（メロディー未入力）`;
        countBadge.className = 'px-3 py-1 rounded-full text-xs font-black bg-slate-200 text-slate-600';
      } else if (diff === 0) {
        countBadge.textContent = `音数チェック ${moras.length} / ${notes.length} ピッタリ！`;
        countBadge.className = 'px-3 py-1 rounded-full text-xs font-black bg-emerald-100 text-emerald-800 border border-emerald-300';
      } else if (diff < 0) {
        countBadge.textContent = `音数チェック ${moras.length} / ${notes.length}（あと${Math.abs(diff)}文字）`;
        countBadge.className = 'px-3 py-1 rounded-full text-xs font-black bg-amber-100 text-amber-800 border border-amber-300';
      } else {
        countBadge.textContent = `音数チェック ${moras.length} / ${notes.length}（+${diff}文字オーバー）`;
        countBadge.className = 'px-3 py-1 rounded-full text-xs font-black bg-rose-100 text-rose-700 border border-rose-300';
      }

      const tl = document.getElementById('lyric-timeline');
      tl.innerHTML = '';
      notes.forEach((n, idx) => {
        const lift = Math.max(0, (6 - n.row) * 4);
        const b = document.createElement('div');
        b.id = `lt-bubble-${idx}`;
        b.style.marginBottom = `${lift}px`;
        b.className = `px-2.5 py-1 rounded-xl font-black text-sm border-2 transition ${
          moras[idx] ? 'bg-teal-50 border-teal-400 text-teal-900' : 'bg-slate-100 border-slate-300 text-slate-400'
        }`;
        b.textContent = moras[idx] || '♪';
        tl.appendChild(b);
      });
      if (diff > 0) {
        for (let i = notes.length; i < moras.length; i++) {
          const ov = document.createElement('div');
          ov.className = 'px-2 py-1 rounded-xl font-black text-sm bg-rose-100 border-2 border-rose-400 text-rose-700';
          ov.textContent = moras[i];
          tl.appendChild(ov);
        }
      }
    }

    function renderLivePads() {
      const container = document.getElementById('live-dj-pads');
      container.innerHTML = '';
      Object.values(PARTS).forEach(part => {
        const isOn = !!sessionData.livePads[part.key];
        const label = (sessionData.labels[part.key] || '').trim();
        const btn = document.createElement('button');
        btn.onclick = () => {
          const nextPads = { ...sessionData.livePads, [part.key]: !isOn };
          dispatchPatch({ type: 'SET_LIVE_PADS', livePads: nextPads });
          renderLivePads();
        };
        btn.className = isOn
          ? `p-3.5 rounded-2xl border-2 ${part.border} ${part.lightBg} shadow-sm flex flex-col items-center gap-1 transition active:scale-95`
          : `p-3.5 rounded-2xl border border-slate-200 bg-slate-50 opacity-50 flex flex-col items-center gap-1 transition active:scale-95`;
        btn.innerHTML = `
          <span class="text-2xl">${part.icon}</span>
          <span class="text-xs font-black text-slate-900">${part.name}</span>
          ${label ? `<span class="text-[10px] font-bold text-indigo-700">${escapeHtml(label)}</span>` : ''}
          <span class="mt-0.5 px-2.5 py-0.5 rounded-full text-[10px] font-black ${isOn ? part.accentBg + ' text-white' : 'bg-slate-200 text-slate-500'}">${isOn ? 'ON' : 'OFF'}</span>
        `;
        container.appendChild(btn);
      });
    }

    /* =========================================================
       7. 編集・設定ハンドラ（すべてパッチ同期対応）
       ========================================================= */
    function toggleCell(rIdx, sIdx) {
      if (currentPartReadOnly && !isTeacherUnlocked) return;
      ensureAudioContext();
      const grid = getGrid(activePartKey, editPattern);
      const next = grid[rIdx][sIdx] ? 0 : 1;
      grid[rIdx][sIdx] = next;
      if (next === 1) playPartNote(activePartKey, rIdx, audioCtx.currentTime, 0.9);
      const gStr = JSON.stringify(grid);
      dispatchPatch({ type: 'PATCH_PART', partKey: activePartKey, pattern: editPattern, grid: gStr });
      renderInstrumentView();
    }

    window.switchEditPattern = (pat) => { editPattern = pat; renderInstrumentView(); };
    window.switchLyricTab = (tab) => { activeLyricTab = tab; renderLyricsView(); };

    window.copyAExact = () => {
      if (currentPartReadOnly && !isTeacherUnlocked) return;
      const gStr = sessionData.tracks[activePartKey].A;
      dispatchPatch({ type: 'PATCH_PART', partKey: activePartKey, pattern: editPattern, grid: gStr });
      renderInstrumentView();
      showToast('Aメロのパターンをコピーしました！', '📋');
    };

    window.arrangeFromA = (targetPat) => {
      if (currentPartReadOnly && !isTeacherUnlocked) return;
      const gA = getGrid(activePartKey, 'A');
      const g = JSON.parse(JSON.stringify(gA));
      if (activePartKey === 'beat') {
        if (targetPat === 'B') {
          for (let s = 0; s < 16; s++) if (s % 4 === 2) g[2][s] = 1;
        } else {
          g[0][0] = 1; g[1][4] = 1; g[1][12] = 1;
          for (let s = 0; s < 16; s += 2) g[2][s] = 1;
        }
      } else {
        const rows = getScaleRowsForPart(activePartKey).length;
        for (let s = 0; s < 16; s++) {
          if (targetPat === 'C') {
            for (let r = 1; r < rows; r++) {
              if (g[r][s] === 1) { g[r][s] = 0; g[Math.max(0, r - 1)][s] = 1; }
            }
            if (s % 4 === 2 && Math.random() > 0.45) g[Math.floor(Math.random() * Math.min(3, rows))][s] = 1;
          } else {
            if (s % 4 === 0 && Math.random() > 0.5) g[Math.floor(Math.random() * rows)][s] = 1;
          }
        }
      }
      const gStr = JSON.stringify(g);
      editPattern = targetPat;
      dispatchPatch({ type: 'PATCH_PART', partKey: activePartKey, pattern: targetPat, grid: gStr });
      renderInstrumentView();
      showToast(targetPat === 'B' ? 'AメロからBメロっぽく変化させました！' : 'Aメロからサビ用に盛り上げました！', '✨');
    };

    window.clearCurrentPattern = () => {
      if (currentPartReadOnly && !isTeacherUnlocked) return;
      const rows = activePartKey === 'beat' ? 5 : 7;
      const gStr = JSON.stringify(emptyGrid(rows));
      dispatchPatch({ type: 'PATCH_PART', partKey: activePartKey, pattern: editPattern, grid: gStr });
      renderInstrumentView();
    };

    window.applyChordPreset = (sec, presetId) => {
      if (!presetId) return;
      const found = CHORD_PRESETS.find(p => p.id === presetId);
      if (!found) return;
      dispatchPatch({ type: 'SET_CHORDS', sec, chords: [...found.chords] });
      syncUI();
      showToast(`${sec === 'A' ? 'Aメロ' : sec === 'B' ? 'Bメロ' : 'サビ'}のコード進行を変更しました`, '🎹');
    };

    window.changeChordDegree = (sec, barIdx, deg) => {
      const next = [...sessionData.chordProgressions[sec]];
      next[barIdx] = deg;
      dispatchPatch({ type: 'SET_CHORDS', sec, chords: next });
      syncUI();
    };

    window.changePartScale = (scaleId) => {
      if (currentPartReadOnly && !isTeacherUnlocked) return;
      dispatchPatch({ type: 'SET_PART_SCALE', partKey: activePartKey, scaleId });
      renderInstrumentView();
      showToast(`${PARTS[activePartKey].name}のスケールを変更しました`, '✨');
    };

    window.resetAllPartScales = () => {
      const next = { chord: 'major_penta', guitar: 'major_penta', synth: 'major_penta', melody: 'major_penta' };
      dispatchPatch({ type: 'SET_ALL_SCALES', partScales: next });
      syncUI();
      showToast('全パートのスケールをメジャー・ペンタに戻しました', '🔄');
    };

    window.changeKey = (v) => { dispatchPatch({ type: 'SET_KEY', key: v }); syncUI(); };
    window.changeBassStyle = (v) => { dispatchPatch({ type: 'SET_BASS', bassStyle: v }); };
    window.changeBFill = (v) => { dispatchPatch({ type: 'SET_BFILL', bFill: v }); };
    window.changePartTone = (v) => { dispatchPatch({ type: 'SET_TONE', partKey: activePartKey, tone: v }); };

    window.toggleMasterPartLock = (v) => {
      const next = { ...sessionData.security, masterPartLock: v };
      dispatchPatch({ type: 'SET_SECURITY', security: next });
    };
    window.toggleSinglePartLock = (pk, v) => {
      const next = { ...sessionData.security, partLocks: { ...sessionData.security.partLocks, [pk]: v } };
      dispatchPatch({ type: 'SET_SECURITY', security: next });
    };
    window.updatePartCode = (pk, v) => {
      const next = { ...sessionData.security, partCodes: { ...sessionData.security.partCodes, [pk]: v.trim() } };
      dispatchPatch({ type: 'SET_SECURITY', security: next });
    };
    window.updatePartLabel = (pk, v) => {
      dispatchPatch({ type: 'SET_LABEL', partKey: pk, label: v.trim() });
    };

    window.randomizePartCodes = () => {
      const codes = {};
      Object.keys(PARTS).forEach(pk => { codes[pk] = String(Math.floor(100 + Math.random() * 900)); });
      const next = { ...sessionData.security, partCodes: codes };
      dispatchPatch({ type: 'SET_SECURITY', security: next });
      renderTeacherView();
      showToast('全パートのパスコードをランダム再発行しました', '🎲');
    };

    window.updateTeacherPin = () => {
      const v = document.getElementById('t-new-pin-input').value.trim();
      if (!v) return;
      const next = { ...sessionData.security, teacherPin: v };
      document.getElementById('t-new-pin-input').value = '';
      dispatchPatch({ type: 'SET_SECURITY', security: next });
      showToast('先生パスコードを更新しました', '🔑');
    };

    window.previewBpm = (v) => {
      sessionData.bpm = parseInt(v, 10);
      document.getElementById('bpm-display').textContent = sessionData.bpm;
    };
    window.commitBpm = (v) => {
      dispatchPatch({ type: 'SET_BPM', bpm: parseInt(v, 10) });
    };

    window.setPartVolume = (v) => { partVolumes[activePartKey] = parseInt(v, 10) / 100; };
    window.togglePartSolo = () => { soloPartKey = (soloPartKey === activePartKey) ? null : activePartKey; renderInstrumentView(); };
    window.togglePartMute = () => { mutedParts[activePartKey] = !mutedParts[activePartKey]; renderInstrumentView(); };

    let lyricSaveTimer = null;
    window.updateActiveLyric = (val) => {
      if (currentPartReadOnly && !isTeacherUnlocked) return;
      sessionData.lyrics[activeLyricTab] = val;
      renderLyricsView();
      clearTimeout(lyricSaveTimer);
      lyricSaveTimer = setTimeout(() => {
        dispatchPatch({ type: 'SET_LYRICS', sec: activeLyricTab, text: val });
      }, 220);
    };

    window.previewCurrentLyricSection = () => {
      if (activeLyricTab === 'intro') return;
      ensureAudioContext();
      const notes = extractMelodyNotes(activeLyricTab);
      if (notes.length === 0) { showToast('メロディー隊の音がまだ置かれていません', '⚠️'); return; }
      const secPer16 = (60 / sessionData.bpm) * 0.25;
      const now = audioCtx.currentTime + 0.05;
      notes.forEach((n, idx) => {
        const t = now + n.step * secPer16;
        playPartNote('melody', n.row, t, 0.95);
        setTimeout(() => {
          const el = document.getElementById(`lt-bubble-${idx}`);
          if (el) {
            el.classList.add('note-active', 'bg-amber-300');
            setTimeout(() => el.classList.remove('note-active', 'bg-amber-300'), 260);
          }
        }, Math.max(0, (t - audioCtx.currentTime) * 1000));
      });
    };

    window.spinKeywordGacha = () => {
      const pick = [...TOPIC_WORDS].sort(() => Math.random() - 0.5).slice(0, 3);
      document.getElementById('gacha-words').textContent = pick.map(w => `「${w}」`).join('  ');
      document.getElementById('gacha-bar').classList.remove('hidden');
    };

    window.copyAllLyrics = () => {
      const l = sessionData.lyrics;
      const text = `🎵 クラス・テーマソング 歌詞\n\n【イントロ】\n${l.intro || ''}\n\n【Aメロ】\n${l.A || ''}\n\n【Bメロ】\n${l.B || ''}\n\n【サビ】\n${l.C || ''}`;
      copyTextToClipboard(text, '歌詞をコピーしました！');
    };

    window.setPlayMode = (mode) => {
      playMode = mode;
      document.getElementById('btn-playmode-loop').className = mode === 'loop'
        ? 'px-2.5 py-1 rounded-lg transition bg-white text-indigo-700 shadow-sm'
        : 'px-2.5 py-1 rounded-lg transition text-slate-500 hover:text-slate-900';
      document.getElementById('btn-playmode-full').className = mode === 'full'
        ? 'px-2.5 py-1 rounded-lg transition bg-gradient-to-r from-amber-400 to-pink-500 text-slate-950 font-black shadow-sm'
        : 'px-2.5 py-1 rounded-lg transition text-slate-500 hover:text-slate-900';
      if (isPlaying) { currentBar = 0; currentStep = 0; }
    };

    window.setAllLivePads = (state) => {
      const next = {};
      Object.keys(sessionData.livePads).forEach(k => { next[k] = state; });
      dispatchPatch({ type: 'SET_LIVE_PADS', livePads: next });
      renderLivePads();
    };

    window.startFullSongLive = () => {
      window.setPlayMode('full');
      currentBar = 0;
      currentStep = 0;
      if (!isPlaying) window.togglePlayback();
    };

    window.jumpLiveSection = (sec) => {
      window.setPlayMode('full');
      const map = { intro: 0, A: 4, B: 8, C: 12 };
      currentBar = map[sec] ?? 0;
      currentStep = 0;
      if (!isPlaying) window.togglePlayback();
    };

    /* =========================================================
       8. 見本デモ（100%音数一致）
       ========================================================= */
    window.loadDemoSong = () => {
      ensureAudioContext();
      const d = createDefaultData();
      d.security = sessionData.security;
      d.labels = sessionData.labels;
      d.bpm = 124;

      const bA = emptyGrid(5);
      [0, 8].forEach(s => bA[4][s] = 1); [4, 12].forEach(s => bA[3][s] = 1); [0, 4, 8, 12].forEach(s => bA[2][s] = 1);
      const bB = emptyGrid(5);
      [0, 6, 8].forEach(s => bB[4][s] = 1); [4, 12].forEach(s => bB[3][s] = 1); for (let s = 0; s < 16; s += 2) bB[2][s] = 1;
      const bC = emptyGrid(5);
      bC[0][0] = 1; [0, 6, 8, 10].forEach(s => bC[4][s] = 1); [4, 12].forEach(s => { bC[3][s] = 1; bC[1][s] = 1; }); for (let s = 0; s < 16; s += 2) bC[2][s] = 1;
      d.tracks.beat = { A: JSON.stringify(bA), B: JSON.stringify(bB), C: JSON.stringify(bC) };

      const cA = emptyGrid(7); [0, 8].forEach(s => cA[4][s] = 1);
      const cB = emptyGrid(7); [0, 6, 12].forEach(s => cB[3][s] = 1);
      const cC = emptyGrid(7); [0, 4, 8, 12].forEach(s => { cC[2][s] = 1; cC[4][s] = 1; });
      d.tracks.chord = { A: JSON.stringify(cA), B: JSON.stringify(cB), C: JSON.stringify(cC) };

      const gA = emptyGrid(7); [4, 12].forEach(s => gA[3][s] = 1);
      const gB = emptyGrid(7); [2, 6, 10, 14].forEach(s => gB[2][s] = 1);
      const gC = emptyGrid(7); for (let s = 0; s < 16; s += 2) gC[1][s] = 1;
      d.tracks.guitar = { A: JSON.stringify(gA), B: JSON.stringify(gB), C: JSON.stringify(gC) };

      const sA = emptyGrid(7); sA[2][0] = 1;
      const sB = emptyGrid(7); sB[1][0] = 1; sB[1][8] = 1;
      const sC = emptyGrid(7); [0, 3, 6, 10, 12].forEach((s, i) => sC[i % 3][s] = 1);
      d.tracks.synth = { A: JSON.stringify(sA), B: JSON.stringify(sB), C: JSON.stringify(sC) };

      const mA = emptyGrid(7);
      [[0,3],[1,2],[2,3],[3,4],[4,2],[5,2],[6,3],[8,1],[9,2],[10,3],[12,2],[14,4]].forEach(([s,r]) => mA[r][s] = 1);
      const mB = emptyGrid(7);
      [[0,2],[2,2],[4,1],[6,2],[8,1],[9,0],[10,1],[11,2],[12,1],[13,2],[14,0]].forEach(([s,r]) => mB[r][s] = 1);
      const mC = emptyGrid(7);
      [[0,0],[1,1],[2,0],[3,2],[4,0],[5,1],[6,2],[8,0],[9,1],[10,0],[11,2],[12,1],[13,0],[14,0]].forEach(([s,r]) => mC[r][s] = 1);
      d.tracks.melody = { A: JSON.stringify(mA), B: JSON.stringify(mB), C: JSON.stringify(mC) };

      d.lyrics = {
        intro: 'せーのっ！いくよー！',
        A: 'きょうもあさからわらおうよ',
        B: 'みんなのこえがかさなる',
        C: 'ぼくらのゆめはとまらないから'
      };

      dispatchPatch({ type: 'FULL_STATE', data: d });
      syncUI();
      showToast('見本デモを読み込みました！合体ライブで聴いてみよう！', '💡');
    };

    /* =========================================================
       9. Web Audio API シンセ音源 ＆ スケジューラ
       ========================================================= */
    let audioCtx = null, masterGain = null, compressor = null, analyser = null, noiseBuf = null;
    let isPlaying = false, currentStep = 0, currentBar = 0, currentBarInFour = 0, currentSectionNow = 'A';
    let nextNoteTime = 0, schedId = null;

    function ensureAudioContext() {
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        audioCtx = new AC();
        masterGain = audioCtx.createGain();
        masterGain.gain.value = 0.85;

        compressor = audioCtx.createDynamicsCompressor();
        compressor.threshold.value = -12;
        compressor.ratio.value = 6;

        analyser = audioCtx.createAnalyser();
        analyser.fftSize = 128;

        masterGain.connect(compressor);
        compressor.connect(analyser);
        analyser.connect(audioCtx.destination);

        noiseBuf = audioCtx.createBuffer(1, audioCtx.sampleRate * 0.5, audioCtx.sampleRate);
        const out = noiseBuf.getChannelData(0);
        for (let i = 0; i < out.length; i++) out[i] = Math.random() * 2 - 1;
      }
      if (audioCtx.state === 'suspended') audioCtx.resume();
    }

    window.togglePlayback = () => {
      ensureAudioContext();
      if (isPlaying) stopPlayback();
      else startPlayback();
    };

    function startPlayback() {
      isPlaying = true;
      currentStep = 0;
      if (playMode === 'full' && currentBar >= 16) currentBar = 0;
      nextNoteTime = audioCtx.currentTime + 0.05;
      schedId = setInterval(scheduler, 25);

      const btn = document.getElementById('master-play-btn');
      btn.className = 'px-4 py-2 rounded-xl bg-rose-500 hover:bg-rose-600 text-white font-black text-sm shadow-sm flex items-center gap-1.5 transition active:scale-95';
      document.getElementById('master-play-icon').textContent = '⏹';
      document.getElementById('master-play-text').textContent = 'ストップ';
    }

    function stopPlayback() {
      isPlaying = false;
      clearInterval(schedId);
      const btn = document.getElementById('master-play-btn');
      btn.className = 'px-4 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-white font-black text-sm shadow-sm flex items-center gap-1.5 transition active:scale-95';
      document.getElementById('master-play-icon').textContent = '▶';
      document.getElementById('master-play-text').textContent = '再生';
      document.getElementById('live-stage').classList.remove('stage-fever');
    }

    function scheduler() {
      while (nextNoteTime < audioCtx.currentTime + 0.1) {
        scheduleNote(currentStep, currentBar, nextNoteTime);
        nextNoteTime += 0.25 * (60.0 / sessionData.bpm);
        currentStep++;
        if (currentStep >= 16) {
          currentStep = 0;
          const totalBars = playMode === 'full' ? 16 : 4;
          currentBar = (currentBar + 1) % totalBars;
        }
      }
    }

    function scheduleNote(step, bar, time) {
      let sec = editPattern;
      let pat = editPattern;
      let activeMap = { beat: true, chord: true, guitar: true, synth: true, melody: true };
      let isBFillBar = false;

      if (playMode === 'full') {
        if (bar < 4) {
          sec = 'intro'; pat = 'A';
          activeMap = { beat: true, chord: true, guitar: false, synth: true, melody: false };
        } else if (bar < 8) {
          sec = 'A'; pat = 'A';
        } else if (bar < 12) {
          sec = 'B'; pat = 'B';
          isBFillBar = (bar === 11 && sessionData.bFill);
        } else {
          sec = 'C'; pat = 'C';
        }
      }

      const chords = getChordsForSection(sec === 'intro' ? 'A' : sec);
      const chord = chords[bar % 4];

      const bassAllowed = sessionData.bassStyle !== 'off' && (!soloPartKey || currentView === 'live');
      if (bassAllowed) playAutoBass(chord.bassFreq, step, time, sec === 'C' ? 0.95 : 0.75);

      INST_KEYS.forEach(pk => {
        let on = false;
        if (currentView === 'live') {
          on = !!sessionData.livePads[pk] && (playMode === 'full' ? activeMap[pk] : true);
        } else {
          if (mutedParts[pk]) on = false;
          else if (soloPartKey) on = (pk === soloPartKey);
          else on = (playMode === 'full' ? activeMap[pk] : true);
        }
        if (!on) return;

        const g = getGrid(pk, pat);
        const vol = partVolumes[pk] ?? 0.85;
        for (let r = 0; r < g.length; r++) {
          if (g[r] && g[r][step] === 1) playPartNote(pk, r, time, vol);
        }
      });

      if (isBFillBar && step >= 12 && step % 2 === 0) playSnare(time, 0.7);

      const delay = Math.max(0, (time - audioCtx.currentTime) * 1000);
      setTimeout(() => {
        if (!isPlaying) return;
        currentSectionNow = sec;
        currentBarInFour = bar % 4;
        updatePlayingUI(sec, pat, step, bar % 4);
      }, delay);
    }

    function updatePlayingUI(sec, pat, step, barInFour) {
      updateChordPillsUI(sec, barInFour);
      const names = { intro: 'INTRO', A: 'Aメロ', B: 'Bメロ', C: '🔥 サビ' };
      document.getElementById('now-section-badge').textContent = names[sec] || sec;

      for (let s = 0; s < 16; s++) {
        const el = document.getElementById(`step-head-${s}`);
        if (el) {
          el.classList.toggle('bg-indigo-600', s === step);
          el.classList.toggle('text-white', s === step);
        }
      }

      if (currentView === 'live') {
        document.getElementById('live-stage').classList.toggle('stage-fever', sec === 'C');
        ['intro', 'A', 'B', 'C'].forEach(k => {
          const pill = document.getElementById(`live-sec-${k}`);
          if (k === sec) {
            pill.className = k === 'C'
              ? 'px-3 py-1 rounded-full text-xs sm:text-sm font-black bg-gradient-to-r from-amber-400 to-pink-500 text-slate-950 shadow scale-110 transition'
              : 'px-3 py-1 rounded-full text-xs sm:text-sm font-black bg-cyan-400 text-slate-950 shadow scale-105 transition';
          } else {
            pill.className = 'px-3 py-1 rounded-full text-xs sm:text-sm font-black bg-slate-800 text-slate-400 transition';
          }
        });
        updateLiveLyricsStage(sec, pat, step);
      }
    }

    let lastLiveSec = '';
    function updateLiveLyricsStage(sec, pat, step) {
      const area = document.getElementById('live-lyrics-area');
      area.classList.toggle('opacity-20', !sessionData.livePads.lyrics);

      const labelEl = document.getElementById('live-section-label');
      const bubblesEl = document.getElementById('live-note-bubbles');
      const lineEl = document.getElementById('live-karaoke-line');

      if (sec === 'intro') {
        labelEl.textContent = 'INTRO';
        bubblesEl.innerHTML = `<div class="text-2xl sm:text-4xl font-black text-cyan-300 animate-pulse">${escapeHtml(sessionData.lyrics.intro || '♪ イントロ演奏中...')}</div>`;
        lineEl.textContent = '';
        lastLiveSec = 'intro';
        return;
      }

      const notes = extractMelodyNotes(pat);
      const moras = splitJapaneseMoras(sessionData.lyrics[pat] || '');
      labelEl.textContent = pat === 'C' ? '🔥 SABI（サビ）' : pat === 'B' ? '⚡ B-MELO（Bメロ）' : '🌤️ A-MELO（Aメロ）';

      if (lastLiveSec !== pat) {
        bubblesEl.innerHTML = '';
        notes.forEach((n, idx) => {
          const lift = Math.max(0, (6 - n.row) * 7);
          const b = document.createElement('div');
          b.id = `live-b-${idx}`;
          b.style.marginBottom = `${lift}px`;
          b.className = 'px-3 py-1.5 rounded-2xl bg-slate-800 border-2 border-slate-600 text-white font-black text-lg sm:text-2xl transition-all';
          b.textContent = moras[idx] || '♪';
          bubblesEl.appendChild(b);
        });
        lastLiveSec = pat;
      }

      notes.forEach((n, idx) => {
        const el = document.getElementById(`live-b-${idx}`);
        if (!el) return;
        if (n.step === step) {
          el.className = 'px-3 py-1.5 rounded-2xl bg-amber-400 border-2 border-white text-slate-950 font-black text-xl sm:text-3xl note-active';
        } else if (n.step < step) {
          el.className = 'px-3 py-1.5 rounded-2xl bg-cyan-500/30 border-2 border-cyan-400 text-cyan-200 font-black text-lg sm:text-2xl transition-all';
        } else {
          el.className = 'px-3 py-1.5 rounded-2xl bg-slate-800 border-2 border-slate-600 text-white font-black text-lg sm:text-2xl transition-all';
        }
      });

      let html = '';
      moras.forEach((m, i) => {
        const passed = notes[i] && notes[i].step <= step;
        html += `<span class="${passed ? 'text-amber-300' : 'text-slate-400'}">${escapeHtml(m)}</span>`;
      });
      lineEl.innerHTML = html;
    }

    function updateChordPillsUI(sec, barInFour) {
      const container = document.getElementById('chord-pills-container');
      const list = getChordsForSection(sec === 'intro' ? 'A' : sec);
      container.innerHTML = '';
      list.forEach((ch, idx) => {
        const d = document.createElement('div');
        d.className = (isPlaying && idx === barInFour)
          ? 'px-2 py-0.5 rounded text-xs font-black bg-indigo-600 text-white shadow-sm scale-105 transition'
          : 'px-2 py-0.5 rounded text-xs font-black bg-slate-200 text-slate-600';
        d.textContent = ch.name;
        container.appendChild(d);
      });
    }

    function playAutoBass(freq, step, time, vol) {
      const style = sessionData.bassStyle;
      if (style === 'root' && step === 0) playTone(freq, time, (60 / sessionData.bpm) * 3.5, 'triangle', 0.28 * vol, 400);
      else if (style === 'eight' && step % 2 === 0) playTone(freq, time, 0.16, 'sawtooth', 0.18 * vol, 460);
      else if (style === 'octave' && (step === 0 || step === 6 || step === 8 || step === 10 || step === 14)) {
        playTone(step === 14 ? freq * 2 : freq, time, 0.18, 'triangle', 0.26 * vol, 520);
      }
    }

    function playPartNote(pk, rowIdx, time, vol) {
      if (!audioCtx) return;
      if (pk === 'beat') {
        if (rowIdx === 4) playKick(time, vol);
        else if (rowIdx === 3) playSnare(time, vol);
        else if (rowIdx === 2) playHiHat(time, vol);
        else if (rowIdx === 1) playClap(time, vol);
        else if (rowIdx === 0) playCrash(time, vol);
        return;
      }

      const rows = getScaleRowsForPart(pk);
      if (!rows[rowIdx]) return;
      const freq = rows[rowIdx].freq;
      const tone = sessionData.tones[pk];

      if (pk === 'chord') {
        playTone(freq, time, 0.36, tone === 'organ' ? 'sine' : 'triangle', 0.18 * vol, 2600);
      } else if (pk === 'guitar') {
        playTone(freq, time, tone === 'aco' ? 0.28 : 0.14, 'sawtooth', 0.14 * vol, tone === 'dist' ? 1400 : 2200);
      } else if (pk === 'synth') {
        playTone(freq, time, tone === 'pad' ? 0.72 : tone === 'pluck' ? 0.16 : 0.4, tone === 'pluck' ? 'triangle' : 'sine', 0.15 * vol);
      } else if (pk === 'melody') {
        if (tone === 'flute') playTone(freq, time, 0.36, 'sine', 0.34 * vol);
        else if (tone === 'chip') playTone(freq, time, 0.19, 'square', 0.16 * vol, 2800);
        else if (tone === 'brass') playTone(freq, time, 0.28, 'sawtooth', 0.22 * vol, 2300);
        else { playTone(freq, time, 0.28, 'triangle', 0.3 * vol, 3200); playTone(freq * 2, time, 0.2, 'sine', 0.08 * vol); }
      }
    }

    function playTone(freq, time, dur, type, gainVal, filterFreq = null) {
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freq, time);
      gain.gain.setValueAtTime(0.001, time);
      gain.gain.linearRampToValueAtTime(gainVal, time + 0.015);
      gain.gain.exponentialRampToValueAtTime(0.001, time + dur);
      if (filterFreq) {
        const f = audioCtx.createBiquadFilter();
        f.type = 'lowpass'; f.frequency.value = filterFreq;
        osc.connect(f); f.connect(gain);
      } else osc.connect(gain);
      gain.connect(masterGain);
      osc.start(time);
      osc.stop(time + dur + 0.02);
    }

    function playKick(t, v) {
      const o = audioCtx.createOscillator(), g = audioCtx.createGain();
      o.frequency.setValueAtTime(150, t); o.frequency.exponentialRampToValueAtTime(40, t + 0.12);
      g.gain.setValueAtTime(0.62 * v, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.18);
      o.connect(g); g.connect(masterGain); o.start(t); o.stop(t + 0.19);
    }
    function playSnare(t, v) {
      const n = audioCtx.createBufferSource(); n.buffer = noiseBuf;
      const f = audioCtx.createBiquadFilter(); f.type = 'highpass'; f.frequency.value = 1000;
      const g = audioCtx.createGain(); g.gain.setValueAtTime(0.32 * v, t); g.gain.exponentialRampToValueAtTime(0.01, t + 0.13);
      n.connect(f); f.connect(g); g.connect(masterGain); n.start(t); n.stop(t + 0.14);
    }
    function playHiHat(t, v) {
      const n = audioCtx.createBufferSource(); n.buffer = noiseBuf;
      const f = audioCtx.createBiquadFilter(); f.type = 'highpass'; f.frequency.value = 7200;
      const g = audioCtx.createGain(); g.gain.setValueAtTime(0.14 * v, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.045);
      n.connect(f); f.connect(g); g.connect(masterGain); n.start(t); n.stop(t + 0.05);
    }
    function playClap(t, v) {
      const n = audioCtx.createBufferSource(); n.buffer = noiseBuf;
      const f = audioCtx.createBiquadFilter(); f.type = 'bandpass'; f.frequency.value = 1500;
      const g = audioCtx.createGain(); g.gain.setValueAtTime(0.28 * v, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.14);
      n.connect(f); f.connect(g); g.connect(masterGain); n.start(t); n.stop(t + 0.15);
    }
    function playCrash(t, v) {
      const n = audioCtx.createBufferSource(); n.buffer = noiseBuf;
      const f = audioCtx.createBiquadFilter(); f.type = 'highpass'; f.frequency.value = 5000;
      const g = audioCtx.createGain(); g.gain.setValueAtTime(0.26 * v, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.42);
      n.connect(f); f.connect(g); g.connect(masterGain); n.start(t); n.stop(t + 0.44);
    }

    /* =========================================================
       10. ビジュアライザー・モーダル・ユーティリティ
       ========================================================= */
    const canvas = document.getElementById('visualizer-canvas');
    const ctx = canvas.getContext('2d');
    function resizeVisualizer() {
      if (!canvas.parentElement) return;
      canvas.width = canvas.parentElement.clientWidth;
      canvas.height = canvas.parentElement.clientHeight;
    }
    function drawVisualizer() {
      requestAnimationFrame(drawVisualizer);
      if (currentView !== 'live') return;
      const w = canvas.width, h = canvas.height;
      ctx.clearRect(0, 0, w, h);
      if (!analyser || !isPlaying) {
        ctx.strokeStyle = 'rgba(56,189,248,0.28)'; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(0, h / 2); ctx.lineTo(w, h / 2); ctx.stroke();
        return;
      }
      const data = new Uint8Array(analyser.frequencyBinCount);
      analyser.getByteFrequencyData(data);
      const bw = (w / data.length) * 1.6;
      data.forEach((v, i) => {
        const bh = (v / 255) * h * 0.92;
        const hue = (190 + i * 3 + (currentSectionNow === 'C' ? Date.now() * 0.1 : 0)) % 360;
        ctx.fillStyle = `hsla(${hue},90%,60%,0.88)`;
        ctx.fillRect(i * bw, h - bh, bw - 2, bh);
      });
    }
    window.addEventListener('resize', resizeVisualizer);

    window.closeModal = (id) => document.getElementById(id).classList.add('hidden');
    window.openResetModal = () => document.getElementById('reset-modal').classList.remove('hidden');
    window.executeResetAll = () => {
      const secKeep = sessionData.security;
      const lblKeep = sessionData.labels;
      const next = createDefaultData();
      next.security = secKeep;
      next.labels = lblKeep;
      dispatchPatch({ type: 'FULL_STATE', data: next });
      syncUI();
      window.closeModal('reset-modal');
      showToast('すべてリセットしました', '🗑️');
    };

    function copyTextToClipboard(text, successMsg) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.left = '-9999px';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        showToast(successMsg, '📋');
      } catch {
        showToast('コピーに失敗しました', '⚠️');
      }
      document.body.removeChild(ta);
    }

    function escapeHtml(s) {
      return String(s).replace(/[&<>"']/g, m => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[m]));
    }

    let toastTid = null;
    function showToast(msg, icon = '✅') {
      const el = document.getElementById('toast');
      document.getElementById('toast-msg').textContent = msg;
      document.getElementById('toast-icon').textContent = icon;
      el.classList.remove('hidden');
      clearTimeout(toastTid);
      toastTid = setTimeout(() => el.classList.add('hidden'), 3000);
    }

    window.onload = () => {
      try {
        const savedSb = localStorage.getItem('css_sb_cfg');
        if (savedSb) supabaseConfig = JSON.parse(savedSb);
      } catch {}

      resizeVisualizer();
      drawVisualizer();

      if (!checkAutoSyncFromHash()) {
        syncUI();
      }
    };
  </script>
</body>
</html>
