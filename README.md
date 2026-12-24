<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>クラス・セッション・スタジオ</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: プロジェクターでもくっきり見やすい丸ゴシック -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=M+PLUS+Rounded+1c:wght@500;700;800;900&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'M PLUS Rounded 1c', sans-serif;
      background-color: #070b14;
      color: #f8fafc;
    }

    .studio-bg {
      background-image:
        radial-gradient(circle at 12% 10%, rgba(56, 189, 248, 0.14), transparent 36%),
        radial-gradient(circle at 88% 85%, rgba(236, 72, 153, 0.14), transparent 36%),
        linear-gradient(rgba(255, 255, 255, 0.025) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255, 255, 255, 0.025) 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 28px 28px, 28px 28px;
    }

    /* 音符＆歌詞ジャンプアニメーション */
    @keyframes noteJump {
      0% { transform: scale(1) translateY(0); }
      40% { transform: scale(1.22) translateY(-10px); }
      100% { transform: scale(1.06) translateY(-3px); }
    }
    .note-active {
      animation: noteJump 0.22s ease-out forwards;
      box-shadow: 0 0 22px rgba(250, 204, 21, 0.85), 0 0 8px rgba(255, 255, 255, 0.9);
    }

    /* 全パートON・サビ時のステージ発光 */
    @keyframes stageFever {
      0%, 100% { box-shadow: 0 0 30px rgba(236, 72, 153, 0.5), inset 0 0 28px rgba(56, 189, 248, 0.22); }
      50% { box-shadow: 0 0 55px rgba(250, 204, 21, 0.78), inset 0 0 40px rgba(168, 85, 247, 0.3); }
    }
    .stage-fever {
      animation: stageFever 1.2s infinite ease-in-out;
      border-color: #facc15 !important;
    }

    .step-btn {
      transition: transform 0.07s ease, background-color 0.08s ease;
    }
    .step-btn:active {
      transform: scale(0.91);
    }

    /* カスタムスクロールバー */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #0f172a; }
    ::-webkit-scrollbar-thumb { background: #334155; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #475569; }
  </style>
</head>
<body class="studio-bg min-h-screen flex flex-col select-none">

  <!-- =========================================================
       ヘッダー：ロゴ・ロビー戻る・ルーム・同期・キー/BPM・タイマー・ライブ
       ========================================================= -->
  <header class="sticky top-0 z-40 bg-slate-950/92 backdrop-blur-md border-b border-slate-800 shadow-xl">
    <div class="max-w-7xl mx-auto px-3 sm:px-5 py-2.5 flex flex-wrap items-center justify-between gap-2.5">

      <!-- 左：ロビー戻る ＆ ロゴ ＆ 同期バッジ -->
      <div class="flex flex-wrap items-center gap-2.5">
        <button id="btn-back-lobby" onclick="window.goLobby()" class="hidden px-2.5 py-1.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-300 border border-slate-700 text-xs font-extrabold transition active:scale-95">
          ◀ パート選択
        </button>

        <div class="flex items-center gap-2 cursor-pointer" onclick="window.goLobby()">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-cyan-400 via-indigo-500 to-pink-500 flex items-center justify-center text-lg shadow-lg">
            🎛️
          </div>
          <div>
            <h1 class="text-sm sm:text-base font-black tracking-tight text-white leading-none">
              クラス・セッション・スタジオ
            </h1>
            <div class="flex items-center gap-1.5 text-[11px] font-bold mt-0.5">
              <span id="sync-dot" class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span>
              <span id="sync-status" class="text-slate-400">接続中...</span>
            </div>
          </div>
        </div>

        <!-- ルームコードボタン -->
        <button onclick="window.openRoomModal()" class="flex items-center gap-1.5 bg-slate-900 hover:bg-slate-800 border border-slate-700 rounded-xl px-2.5 py-1 text-xs font-bold transition">
          <span class="text-slate-400">ルーム:</span>
          <span id="header-room-code" class="text-cyan-300 font-black">class-song</span>
          <span class="text-slate-500">✎</span>
        </button>
      </div>

      <!-- 中央：常時表示の現在のキー＆進行タイマー -->
      <div class="flex flex-wrap items-center gap-2">
        <div class="flex items-center gap-1.5 bg-slate-900 border border-slate-700 rounded-xl px-2.5 py-1 text-xs font-bold">
          <span class="text-slate-400">KEY:</span>
          <span id="header-key-badge" class="text-amber-300 font-black">C</span>
          <span class="text-slate-600">|</span>
          <span id="header-scale-badge" class="text-cyan-300 font-black">メジャーペンタ</span>
        </div>

        <!-- 進行タイマー -->
        <div class="flex items-center gap-1.5 bg-slate-900 border border-slate-700 rounded-xl px-2.5 py-1">
          <span class="text-xs">⏱️</span>
          <span id="timer-display" class="text-sm sm:text-base font-black tabular-nums text-amber-300">15:00</span>
          <button id="timer-toggle-btn" onclick="window.toggleTimer()" class="px-2 py-0.5 rounded-lg bg-emerald-500 hover:bg-emerald-400 text-slate-950 text-[11px] font-black transition">
            開始
          </button>
          <button onclick="window.resetTimer()" class="px-1.5 py-0.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 text-[11px] font-bold" title="リセット">↺</button>
          <select id="timer-preset-select" onchange="window.setTimerPreset(this.value)" class="bg-slate-950 text-slate-300 text-[11px] font-bold rounded px-1 py-0.5 border border-slate-700 cursor-pointer">
            <option value="10">10分</option>
            <option value="15" selected>15分</option>
            <option value="20">20分</option>
            <option value="25">25分</option>
          </select>
        </div>
      </div>

      <!-- 右：ライブ画面ボタン -->
      <div class="flex items-center gap-2">
        <button id="header-live-btn" onclick="window.enterView('live')" class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-pink-500 to-rose-500 hover:from-pink-400 hover:to-rose-400 text-white font-black text-xs sm:text-sm shadow-lg shadow-pink-500/20 transition active:scale-95 flex items-center gap-1.5">
          <span>🎤</span>
          <span>合体ライブ</span>
        </button>
      </div>
    </div>
  </header>

  <!-- =========================================================
       グローバル・トランスポートバー（再生・セクション・コード・BPM）
       ========================================================= -->
  <section id="transport-bar" class="hidden bg-slate-900/90 border-b border-slate-800">
    <div class="max-w-7xl mx-auto px-3 sm:px-5 py-2.5 flex flex-wrap items-center justify-between gap-3">

      <!-- 再生＆モード -->
      <div class="flex flex-wrap items-center gap-2">
        <button id="master-play-btn" onclick="window.togglePlayback()" class="px-4 py-2 rounded-xl bg-gradient-to-r from-emerald-400 to-cyan-400 hover:from-emerald-300 hover:to-cyan-300 text-slate-950 font-black text-sm sm:text-base shadow-md flex items-center gap-1.5 transition active:scale-95">
          <span id="master-play-icon">▶</span>
          <span id="master-play-text">再生</span>
        </button>

        <div class="flex items-center bg-slate-950 p-1 rounded-xl border border-slate-800 text-xs font-extrabold">
          <button id="btn-playmode-loop" onclick="window.setPlayMode('loop')" class="px-2.5 py-1.5 rounded-lg transition bg-cyan-500/20 text-cyan-300 border border-cyan-500/40">
            🔄 ループ再生
          </button>
          <button id="btn-playmode-full" onclick="window.setPlayMode('full')" class="px-2.5 py-1.5 rounded-lg transition text-slate-400 hover:text-white">
            🎬 1番を通し再生
          </button>
        </div>
      </div>

      <!-- セクション＆コード表示 -->
      <div class="flex items-center gap-2 bg-slate-950 px-3 py-1.5 rounded-xl border border-slate-800">
        <span id="now-section-badge" class="px-2 py-0.5 rounded-md text-xs font-black bg-indigo-500/20 text-indigo-300 border border-indigo-500/40">Aメロ</span>
        <div id="chord-pills-container" class="flex items-center gap-1">
          <!-- JSで4小節分のコード表示 -->
        </div>
      </div>

      <!-- BPM（ビート隊・先生のみ操作可能） -->
      <div class="flex items-center gap-2 bg-slate-950 px-3 py-1.5 rounded-xl border border-slate-800">
        <span class="text-xs font-bold text-slate-400">BPM</span>
        <div id="bpm-control-editable" class="flex items-center gap-2">
          <input id="bpm-slider" type="range" min="80" max="160" value="118" oninput="window.previewBpm(this.value)" onchange="window.commitBpm(this.value)" class="w-24 sm:w-28 accent-cyan-400 cursor-pointer">
          <span id="bpm-display" class="text-base font-black text-cyan-300 tabular-nums min-w-[34px] text-right">118</span>
        </div>
        <div id="bpm-control-locked" class="hidden flex items-center gap-2">
          <span id="bpm-locked-value" class="text-base font-black text-amber-300 tabular-nums">118</span>
          <span class="text-[11px] font-bold text-slate-400 bg-slate-900 px-2 py-0.5 rounded-lg border border-slate-700">🔒 ビート隊が操作中</span>
        </div>
      </div>

    </div>
  </section>

  <!-- =========================================================
       メインコンテンツ
       ========================================================= -->
  <main class="max-w-7xl mx-auto w-full px-3 sm:px-5 py-5 flex-1">

    <!-- =======================================================
         VIEW 1: ロビー（パート選択画面：班番号は一切なし！）
         ========================================================= -->
    <div id="view-lobby" class="space-y-6 py-2">
      <div class="text-center space-y-2">
        <h2 class="text-2xl sm:text-4xl font-black tracking-tight text-white">
          担当するパートを選ぼう！
        </h2>
        <p class="text-sm sm:text-base font-bold text-slate-400">
          全員の音はリアルタイムで合体！どの音を押してもバッチリ調和します。
        </p>
      </div>

      <!-- 6パートカード（固定番号なし） -->
      <div id="lobby-part-cards" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 max-w-5xl mx-auto">
        <!-- JSで描画 -->
      </div>

      <!-- 先生コントロール ＆ 合体ライブ 入口 -->
      <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
        <button onclick="window.enterView('teacher')" class="px-6 py-3.5 rounded-2xl bg-slate-900 hover:bg-slate-800 border-2 border-indigo-500/60 text-indigo-200 font-black text-base shadow-xl transition transform hover:-translate-y-0.5 active:scale-95 flex items-center gap-2">
          <span>👨‍🏫</span>
          <span>先生コントロール画面</span>
        </button>
        <button onclick="window.enterView('live')" class="px-7 py-3.5 rounded-2xl bg-gradient-to-r from-pink-500 to-amber-400 hover:from-pink-400 hover:to-amber-300 text-slate-950 font-black text-base shadow-xl transition transform hover:-translate-y-0.5 active:scale-95 flex items-center gap-2">
          <span>🎤</span>
          <span>大画面「合体ライブモード」へ</span>
        </button>
      </div>
    </div>

    <!-- =======================================================
         VIEW 2: 先生コントロール画面
         ======================================================= -->
    <div id="view-teacher" class="hidden space-y-5">
      <div class="bg-slate-900/90 border-2 border-indigo-500/50 rounded-3xl p-5 sm:p-6 shadow-2xl space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3 pb-3 border-b border-slate-800">
          <div>
            <h2 class="text-xl sm:text-2xl font-black text-white flex items-center gap-2">
              <span>👨‍🏫</span> 先生コントロール画面
            </h2>
            <p class="text-xs sm:text-sm font-bold text-slate-400 mt-0.5">
              キー・スケール・コード進行・自動ベース・担当ラベルを一括管理できます（全端末に即時同期）
            </p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button onclick="window.loadDemoSong()" class="px-4 py-2.5 rounded-2xl bg-gradient-to-r from-amber-400 to-orange-400 hover:from-amber-300 hover:to-orange-300 text-slate-950 font-black text-sm shadow-lg transition active:scale-95 flex items-center gap-1.5">
              <span>💡</span> 見本デモを読み込む
            </button>
            <button onclick="window.confirmResetAll()" class="px-4 py-2.5 rounded-2xl bg-rose-500/20 hover:bg-rose-500/30 text-rose-300 border border-rose-500/40 font-black text-sm transition active:scale-95">
              🗑️ 全リセット
            </button>
          </div>
        </div>

        <!-- 音楽全体設定グリッド -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
          <!-- キー選択（全12キー） -->
          <div class="bg-slate-950 border border-slate-800 rounded-2xl p-4 space-y-2">
            <label class="text-xs font-black text-amber-300">🎼 キー（調）</label>
            <select id="t-key-select" onchange="window.changeKey(this.value)" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-sm font-black text-white focus:outline-none cursor-pointer">
            </select>
          </div>

          <!-- スケール選択 -->
          <div class="bg-slate-950 border border-slate-800 rounded-2xl p-4 space-y-2">
            <label class="text-xs font-black text-cyan-300">✨ スケール（音階）</label>
            <select id="t-scale-select" onchange="window.changeScale(this.value)" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-sm font-black text-white focus:outline-none cursor-pointer">
            </select>
            <p id="t-scale-desc" class="text-[11px] font-bold text-slate-400 leading-snug"></p>
          </div>

          <!-- コード進行プリセット（A/B/Cセット） -->
          <div class="bg-slate-950 border border-slate-800 rounded-2xl p-4 space-y-2">
            <label class="text-xs font-black text-pink-300">🎹 コード進行セット</label>
            <select id="t-prog-select" onchange="window.changeProgPreset(this.value)" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-sm font-black text-white focus:outline-none cursor-pointer">
              <option value="pop">王道ポップ</option>
              <option value="emo">エモい・切ない</option>
              <option value="anison">疾走・アニソン風</option>
              <option value="chill">チル・さわやか</option>
            </select>
            <p id="t-prog-desc" class="text-[11px] font-bold text-slate-400 leading-snug"></p>
          </div>

          <!-- 自動ベース ＆ スマートイントロ ＆ Bメロフィル -->
          <div class="bg-slate-950 border border-slate-800 rounded-2xl p-4 space-y-2.5">
            <div>
              <label class="text-xs font-black text-emerald-300 block mb-1">🎸 自動ベース</label>
              <select id="t-bass-select" onchange="window.changeBassStyle(this.value)" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-2.5 py-1.5 text-xs font-black text-white focus:outline-none cursor-pointer">
                <option value="eight">8ビート</option>
                <option value="bounce">跳ねグルーヴ</option>
                <option value="long">ロングトーン</option>
                <option value="off">OFF</option>
              </select>
            </div>
            <div>
              <label class="text-xs font-black text-purple-300 block mb-1">🎬 スマートイントロ</label>
              <select id="t-intro-select" onchange="window.changeIntroStyle(this.value)" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-2.5 py-1.5 text-xs font-black text-white focus:outline-none cursor-pointer">
                <option value="calm">① コード＆シンセで静かに入る</option>
                <option value="groove">② リズム＆コードの軽快イントロ</option>
                <option value="teaser">③ サビメロ抜きの予告イントロ</option>
              </select>
            </div>
            <label class="flex items-center gap-2 text-xs font-bold text-slate-300 cursor-pointer pt-1">
              <input id="t-bfill-check" type="checkbox" onchange="window.changeBFill(this.checked)" class="accent-cyan-400 w-4 h-4 rounded">
              <span>Bメロ終わりに自動スネアフィル</span>
            </label>
          </div>
        </div>

        <!-- 担当ラベル（任意自由メモ欄・初期値は完全空欄！） -->
        <div class="bg-slate-950/70 border border-slate-800 rounded-2xl p-4 space-y-3">
          <div>
            <h3 class="text-sm sm:text-base font-black text-white">🏷️ 担当ラベル（任意・自由メモ）</h3>
            <p class="text-xs font-bold text-slate-400">
              空欄のままならパート名のみ表示されます。入力した場合だけパート名の横に小さなバッジで表示されます（例：青チーム、Aグループなど）。
            </p>
          </div>
          <div id="teacher-labels-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
            <!-- JSで描画 -->
          </div>
        </div>

        <!-- 各パートの編集画面へ直接ジャンプ -->
        <div class="pt-1">
          <div class="text-xs font-bold text-slate-400 mb-2">各パートの編集画面を確認・ヘルプする：</div>
          <div id="teacher-jump-buttons" class="flex flex-wrap gap-2"></div>
        </div>
      </div>
    </div>

    <!-- =======================================================
         VIEW 3: 楽器パート編集画面（ビート隊/コード隊/ギター隊/シンセ隊/メロディー隊）
         ======================================================= -->
    <div id="view-instrument" class="hidden space-y-4">
      <div class="bg-slate-900/90 border-2 border-slate-700 rounded-3xl p-4 sm:p-6 shadow-2xl space-y-4">

        <!-- パートヘッダー -->
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3 pb-3 border-b border-slate-800">
          <div class="flex flex-wrap items-center gap-2.5">
            <span id="inst-part-icon" class="text-3xl">🥁</span>
            <h2 id="inst-part-title" class="text-xl sm:text-2xl font-black text-white">ビート隊</h2>
            <span id="inst-part-label-badge" class="hidden px-2.5 py-0.5 rounded-full text-xs font-black bg-slate-800 text-amber-300 border border-amber-400/40"></span>

            <!-- 楽器ごとの音色セレクター -->
            <div id="inst-tone-wrapper" class="hidden flex items-center gap-1.5 bg-slate-950 px-3 py-1 rounded-xl border border-slate-700">
              <span class="text-xs font-bold text-slate-400">音色:</span>
              <select id="inst-tone-select" onchange="window.changePartTone(this.value)" class="bg-slate-900 text-white font-black text-xs sm:text-sm rounded-lg px-2 py-0.5 border border-slate-700 focus:outline-none cursor-pointer"></select>
            </div>
          </div>

          <!-- 3パターン切替（Aメロ / Bメロ / サビ） -->
          <div class="flex flex-wrap items-center gap-1.5 bg-slate-950 p-1 rounded-2xl border border-slate-700">
            <button id="pat-btn-A" onclick="window.switchEditPattern('A')" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition bg-cyan-500 text-slate-950 shadow">
              パターンA（Aメロ）
            </button>
            <button id="pat-btn-B" onclick="window.switchEditPattern('B')" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition text-slate-400 hover:text-white">
              パターンB（Bメロ）
            </button>
            <button id="pat-btn-C" onclick="window.switchEditPattern('C')" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition text-slate-400 hover:text-white">
              🔥 パターンC（サビ）
            </button>
          </div>
        </div>

        <!-- アシストボタンバー（コピー・Bメロ変化・サビ盛り上げ・試聴・ランダム・クリア） -->
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div class="flex flex-wrap items-center gap-2">
            <!-- 試聴切替 -->
            <div class="flex items-center bg-slate-950 p-1 rounded-xl border border-slate-800 text-xs font-extrabold">
              <button id="listen-solo-btn" onclick="window.setListenMode('solo')" class="px-2.5 py-1 rounded-lg transition bg-cyan-500/20 text-cyan-300 border border-cyan-500/40">🎧 自パートのみ</button>
              <button id="listen-all-btn" onclick="window.setListenMode('all')" class="px-2.5 py-1 rounded-lg transition text-slate-400 hover:text-white">🔊 全体ミックスで試聴</button>
            </div>

            <!-- コンテキストに応じたワンタップ補助ボタン -->
            <div id="pattern-helper-buttons" class="flex flex-wrap items-center gap-1.5"></div>
          </div>

          <div class="flex items-center gap-2">
            <button onclick="window.randomizeCurrentPattern()" class="px-3 py-1.5 bg-purple-500/20 hover:bg-purple-500/30 text-purple-300 border border-purple-500/40 font-black text-xs rounded-xl transition active:scale-95">
              🎲 ランダムおまかせ
            </button>
            <button onclick="window.clearCurrentPattern()" class="px-3 py-1.5 bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 border border-rose-500/30 font-black text-xs rounded-xl transition active:scale-95">
              🗑️ クリア
            </button>
          </div>
        </div>

        <!-- メロディー隊専用：現在の歌詞連動ステータス -->
        <div id="melody-lyric-hint" class="hidden flex flex-wrap items-center justify-between gap-2 bg-slate-950/70 border border-pink-500/30 rounded-xl px-3.5 py-2 text-xs font-bold">
          <span class="text-pink-300">🎤 作詞隊の歌詞が各音符マスにリアルタイム表示されています！</span>
          <span id="melody-note-count-info" class="text-amber-300 font-black"></span>
        </div>

        <!-- 16ステップシーケンサー・グリッド -->
        <div class="overflow-x-auto pb-2">
          <div class="min-w-[700px]">
            <div class="grid grid-cols-[110px_repeat(16,minmax(0,1fr))] gap-1.5 mb-2 text-center">
              <div class="text-xs font-bold text-slate-500 flex items-center justify-center">音 / 楽器</div>
              <div id="step-headers" class="contents"></div>
            </div>
            <div id="sequencer-grid" class="space-y-1.5"></div>
          </div>
        </div>
      </div>
    </div>

    <!-- =======================================================
         VIEW 4: 作詞隊エディタ（メロディー完全連動！）
         ======================================================= -->
    <div id="view-lyrics" class="hidden space-y-5">
      <div class="bg-slate-900/90 border-2 border-pink-500/50 rounded-3xl p-4 sm:p-6 shadow-2xl space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3 pb-3 border-b border-slate-800">
          <div class="flex items-center gap-2.5">
            <span class="text-3xl">🎤</span>
            <div>
              <div class="flex items-center gap-2">
                <h2 class="text-xl sm:text-2xl font-black text-white">作詞隊スタジオ</h2>
                <span id="lyrics-part-label-badge" class="hidden px-2.5 py-0.5 rounded-full text-xs font-black bg-slate-800 text-amber-300 border border-amber-400/40"></span>
              </div>
              <p class="text-xs font-bold text-slate-400">メロディー隊が置いた音符の数に合わせて歌詞を作ろう！</p>
            </div>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <button onclick="window.spinKeywordGacha()" class="px-4 py-2 bg-gradient-to-r from-purple-500 to-pink-500 hover:from-purple-400 hover:to-pink-400 text-white font-black text-xs sm:text-sm rounded-xl shadow transition active:scale-95">
              🎰 お題ガチャ
            </button>
            <button onclick="window.copyAllLyrics()" class="px-4 py-2 bg-emerald-500/20 hover:bg-emerald-500/30 text-emerald-300 border border-emerald-500/40 font-black text-xs sm:text-sm rounded-xl transition active:scale-95">
              📋 全歌詞をコピー
            </button>
          </div>
        </div>

        <!-- お題ガチャ結果 -->
        <div id="gacha-bar" class="hidden bg-purple-500/20 border border-purple-400/40 rounded-2xl px-4 py-2.5 flex flex-wrap items-center gap-2 text-sm">
          <span class="font-bold text-purple-200">💡 お題キーワード：</span>
          <span id="gacha-words" class="font-black text-amber-300 text-base"></span>
        </div>

        <!-- イントロ掛け声欄 -->
        <div class="bg-slate-950/80 border border-cyan-500/30 rounded-2xl p-4 space-y-2">
          <label class="text-sm font-black text-cyan-300">🎬 イントロ（掛け声・タイトルコール／任意）</label>
          <input id="lyrics-intro" type="text" oninput="window.updateLyricText('intro', this.value)" placeholder="例：せーのっ！いくよー！" class="w-full bg-slate-900 border border-slate-700 focus:border-cyan-400 rounded-xl px-3.5 py-2.5 text-base font-bold text-white focus:outline-none">
        </div>

        <!-- Aメロ / Bメロ / サビ 音符連動カード -->
        <div id="lyrics-cards-container" class="space-y-4">
          <!-- JSで描画 -->
        </div>
      </div>
    </div>

    <!-- =======================================================
         VIEW 5: 合体ライブモード（大画面カラオケ＆音符連動ステージ）
         ======================================================= -->
    <div id="view-live" class="hidden space-y-5">

      <!-- ステージ本体 -->
      <div id="live-stage" class="bg-slate-950 border-2 border-slate-800 rounded-3xl p-4 sm:p-6 shadow-2xl space-y-4 transition-all duration-300">

        <!-- セクション進行バー ＆ ライブ再生ショートカット -->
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

          <button onclick="window.copyAllLyrics()" class="px-3 py-1.5 bg-slate-800 hover:bg-slate-700 text-emerald-300 font-bold text-xs rounded-xl border border-slate-700">
            📋 歌詞コピー
          </button>
        </div>

        <!-- 音符×歌詞 連動バブルステージ -->
        <div id="live-lyrics-area" class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4 sm:p-6 min-h-[210px] flex flex-col justify-between gap-4">
          <div id="live-section-label" class="text-center text-xs sm:text-sm font-black tracking-widest text-cyan-400 uppercase">READY TO LIVE</div>

          <!-- 音高に合わせて上下配置されたノートバブル＋歌詞1音ずつ -->
          <div id="live-note-bubbles" class="flex flex-wrap items-end justify-center gap-2 sm:gap-3 min-h-[96px] py-2">
            <span class="text-slate-500 font-bold text-sm">「🎬 1番を通し再生」または「▶ 再生」を押すと、音符と歌詞が光って跳ねます！</span>
          </div>

          <!-- カラオケワイプ歌詞テキスト -->
          <div id="live-karaoke-line" class="text-center text-2xl sm:text-4xl font-black leading-relaxed tracking-wide min-h-[48px]"></div>
        </div>

        <!-- リアルタイム波形ビジュアライザー -->
        <div class="w-full h-24 sm:h-28 bg-slate-900/70 rounded-2xl border border-slate-800 overflow-hidden">
          <canvas id="visualizer-canvas" class="w-full h-full block"></canvas>
        </div>
      </div>

      <!-- DJミキサーパッド（班番号なし！） -->
      <div class="space-y-2.5">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h3 class="text-sm sm:text-base font-black text-slate-300">
            🎛️ DJミキサーパッド（再生中に1つずつONにして重ねよう！）
          </h3>
          <div class="flex items-center gap-2">
            <button onclick="window.setAllLivePads(false)" class="px-3 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-300 font-bold text-xs rounded-xl border border-slate-700">🔇 全部OFF</button>
            <button onclick="window.setAllLivePads(true)" class="px-3.5 py-1.5 bg-gradient-to-r from-amber-400 to-pink-500 text-slate-950 font-black text-xs rounded-xl shadow">🔥 全部ON</button>
          </div>
        </div>
        <div id="live-dj-pads" class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-7 gap-2.5">
          <!-- JSで描画 -->
        </div>
      </div>
    </div>

  </main>

  <!-- ルーム変更モーダル -->
  <div id="room-modal" class="fixed inset-0 z-50 hidden bg-slate-950/75 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-slate-900 border-2 border-cyan-500/50 rounded-3xl p-6 max-w-sm w-full space-y-4 shadow-2xl">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-black text-white">🚪 ルームコードの変更</h3>
        <button onclick="window.closeRoomModal()" class="w-8 h-8 rounded-full bg-slate-800 text-slate-300 font-bold">✕</button>
      </div>
      <p class="text-xs font-bold text-slate-400">同じルームコードに入っている全員でリアルタイム同期されます。</p>
      <input id="modal-room-input" type="text" class="w-full bg-slate-950 border border-slate-700 focus:border-cyan-400 rounded-xl px-3.5 py-2.5 text-base font-black text-cyan-300 focus:outline-none" placeholder="例: class-song">
      <div class="flex justify-end gap-2">
        <button onclick="window.closeRoomModal()" class="px-4 py-2 rounded-xl bg-slate-800 text-slate-300 text-sm font-bold">キャンセル</button>
        <button onclick="window.applyRoomCode()" class="px-5 py-2 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 text-sm font-black">入室する</button>
      </div>
    </div>
  </div>

  <!-- 全リセット確認モーダル（alert/confirm不使用） -->
  <div id="reset-modal" class="fixed inset-0 z-50 hidden bg-slate-950/75 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-slate-900 border-2 border-rose-500/50 rounded-3xl p-6 max-w-sm w-full text-center space-y-4 shadow-2xl">
      <div class="text-4xl">🗑️</div>
      <h3 class="text-lg font-black text-white">すべてリセットしますか？</h3>
      <p class="text-xs font-bold text-slate-400">全パートのパターンと歌詞が初期状態に戻ります。</p>
      <div class="flex justify-center gap-3">
        <button onclick="window.closeResetModal()" class="px-4 py-2 rounded-xl bg-slate-800 text-slate-300 text-sm font-bold">キャンセル</button>
        <button onclick="window.executeResetAll()" class="px-5 py-2 rounded-xl bg-rose-500 hover:bg-rose-400 text-white text-sm font-black">リセットする</button>
      </div>
    </div>
  </div>

  <!-- トースト通知 -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-800 border border-slate-600 text-white px-5 py-2.5 rounded-full font-bold text-sm shadow-2xl flex items-center gap-2">
    <span id="toast-icon">✅</span>
    <span id="toast-msg">通知</span>
  </div>

  <!-- =========================================================
       JavaScript ロジック
       ========================================================= -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, setDoc, onSnapshot, updateDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    /* =========================================================
       1. 音楽理論・定数定義
       ========================================================= */
    const ALL_KEYS = ['C', 'C#', 'D', 'Eb', 'E', 'F', 'F#', 'G', 'Ab', 'A', 'Bb', 'B'];
    const NOTE_JP = ['ド', 'ド#', 'レ', 'レ#', 'ミ', 'ファ', 'ファ#', 'ソ', 'ソ#', 'ラ', 'ラ#', 'シ'];

    const SCALES = {
      major_penta: { name: 'メジャーペンタ', intervals: [0, 2, 4, 7, 9], desc: '明るくポップで外さない！初心者でも安心の5音。' },
      minor_penta: { name: 'マイナーペンタ', intervals: [0, 3, 5, 7, 10], desc: '切なくカッコいい雰囲気！ロックやラップ向き。' },
      yonanuki:    { name: 'ヨナ抜き', intervals: [0, 2, 4, 7, 9, 12], desc: 'J-POP王道・口ずさみやすい青春ソングの響き。' },
      ryukyu:      { name: '琉球音階', intervals: [0, 4, 5, 7, 11], desc: '南国・沖縄っぽい明るい響きで一気に個性的に！' },
      major:       { name: 'メジャースケール', intervals: [0, 2, 4, 5, 7, 9, 11], desc: 'ドレミ全部・自由度高めの音階（中〜上級向け）。' }
    };

    // Aメロ・Bメロ・サビで明確に違うコード進行セット
    const PROG_PRESETS = {
      pop: {
        name: '王道ポップ',
        desc: 'Aメロは明るく、Bメロで切なく溜めて、サビで一気に解放！',
        A: [{ d: 0, t: 'm' }, { d: 7, t: 'm' }, { d: 9, t: 'n' }, { d: 5, t: 'm' }],
        B: [{ d: 5, t: 'm' }, { d: 7, t: 'm' }, { d: 4, t: 'n' }, { d: 9, t: 'n' }],
        C: [{ d: 0, t: 'm' }, { d: 7, t: 'm' }, { d: 9, t: 'n' }, { d: 5, t: 'm' }]
      },
      emo: {
        name: 'エモい・切ない',
        desc: '青春アニメ風のエモい展開。Bメロからサビの落差が最高！',
        A: [{ d: 9, t: 'n' }, { d: 5, t: 'm' }, { d: 0, t: 'm' }, { d: 7, t: 'm' }],
        B: [{ d: 5, t: 'm' }, { d: 4, t: 'n' }, { d: 2, t: 'n' }, { d: 7, t: 'm' }],
        C: [{ d: 5, t: 'm' }, { d: 7, t: 'm' }, { d: 4, t: 'n' }, { d: 9, t: 'n' }]
      },
      anison: {
        name: '疾走・アニソン風',
        desc: 'アップテンポで駆け抜ける熱い進行！',
        A: [{ d: 0, t: 'm' }, { d: 4, t: 'n' }, { d: 5, t: 'm' }, { d: 7, t: 'm' }],
        B: [{ d: 2, t: 'n' }, { d: 4, t: 'n' }, { d: 5, t: 'm' }, { d: 7, t: 'm' }],
        C: [{ d: 5, t: 'm' }, { d: 7, t: 'm' }, { d: 9, t: 'n' }, { d: 0, t: 'm' }]
      },
      chill: {
        name: 'チル・さわやか',
        desc: '放課後の夕焼けみたいなリラックスした雰囲気。',
        A: [{ d: 5, t: 'm' }, { d: 0, t: 'm' }, { d: 5, t: 'm' }, { d: 0, t: 'm' }],
        B: [{ d: 2, t: 'n' }, { d: 7, t: 'm' }, { d: 4, t: 'n' }, { d: 9, t: 'n' }],
        C: [{ d: 0, t: 'm' }, { d: 9, t: 'n' }, { d: 5, t: 'm' }, { d: 7, t: 'm' }]
      }
    };

    const PARTS = {
      beat:   { key: 'beat',   name: 'ビート隊',     icon: '🥁', desc: 'ドラム＆BPMコントロール', color: 'bg-cyan-400',    border: 'border-cyan-400',    isDrum: true },
      chord:  { key: 'chord',  name: 'コード隊',     icon: '🎹', desc: 'エレピ／ピアノ／オルガン', color: 'bg-emerald-400', border: 'border-emerald-400', octave: 3, tones: [{ id: 'ep', label: 'エレピ' }, { id: 'piano', label: 'ピアノ' }, { id: 'organ', label: 'オルガン' }] },
      guitar: { key: 'guitar', name: 'ギター隊',     icon: '🎸', desc: 'アコギ／カッティング／リード', color: 'bg-amber-400', border: 'border-amber-400', octave: 3, tones: [{ id: 'aco', label: 'アコギ' }, { id: 'cut', label: 'カッティング' }, { id: 'dist', label: '歪みリード風' }] },
      synth:  { key: 'synth',  name: 'シンセ隊',     icon: '✨', desc: 'パッド／ベル／プラック',   color: 'bg-purple-400',  border: 'border-purple-400',  octave: 5, tones: [{ id: 'pad', label: 'パッド' }, { id: 'bell', label: 'ベル' }, { id: 'pluck', label: 'プラック' }] },
      melody: { key: 'melody', name: 'メロディー隊', icon: '🎺', desc: '主旋律・歌詞が乗るパート', color: 'bg-rose-400',    border: 'border-rose-400',    octave: 4, tones: [{ id: 'lead', label: 'リード（くっきり王道）' }, { id: 'flute', label: 'フルート風（やさしい高音）' }, { id: 'chip', label: 'チップチューン（ピコピコ）' }, { id: 'brass', label: 'ブラス（明るいホーン）' }] },
      lyrics: { key: 'lyrics', name: '作詞隊',       icon: '🎤', desc: '歌詞づくり＆音符連動',     color: 'bg-pink-400',    border: 'border-pink-400',    isLyrics: true }
    };

    const DRUM_ROWS = ['クラッシュ', 'クラップ', 'ハイハット', 'スネア', 'キック'];
    const INST_KEYS = ['beat', 'chord', 'guitar', 'synth', 'melody'];
    const TOPIC_WORDS = ['チャイム', '放課後', '黒板', '全力', '笑い声', '青空', '席替え', '給食', 'ダッシュ', '仲間', 'テスト', '明日へ', 'ピース', '未来'];

    function midiToFreq(m) { return 440 * Math.pow(2, (m - 69) / 12); }

    function getScaleRows(octave) {
      const kIdx = ALL_KEYS.indexOf(sessionData.key);
      const intervals = SCALES[sessionData.scale]?.intervals || SCALES.major_penta.intervals;
      const baseMidi = 12 * (octave + 1) + (kIdx >= 0 ? kIdx : 0);
      return [...intervals].reverse().map(semi => {
        const midi = baseMidi + semi;
        return { label: NOTE_JP[midi % 12], midi, freq: midiToFreq(midi) };
      });
    }

    function getChordsForSection(sec) {
      const kIdx = ALL_KEYS.indexOf(sessionData.key);
      const base = kIdx >= 0 ? kIdx : 0;
      const preset = PROG_PRESETS[sessionData.progPreset] || PROG_PRESETS.pop;
      const list = preset[sec] || preset.A;
      return list.map(item => {
        const rootSemi = (base + item.d) % 12;
        const name = ALL_KEYS[rootSemi] + (item.t === 'n' ? 'm' : '');
        const third = item.t === 'n' ? 3 : 4;
        const rootMidi = 48 + rootSemi;
        return {
          name,
          bassFreq: midiToFreq(36 + rootSemi),
          freqs: [midiToFreq(rootMidi), midiToFreq(rootMidi + third), midiToFreq(rootMidi + 7)]
        };
      });
    }

    /* =========================================================
       2. 日本語スマートモーラ分割 ＆ メロディー音符抽出
       ========================================================= */
    function splitJapaneseMoras(text) {
      if (!text) return [];
      const cleaned = text.replace(/[、。,.!?！？「」『』()（）\[\]【】\r\n]/g, ' ').trim();
      if (!cleaned) return [];
      const smallChars = /^[ゃゅょぁぃぅぇぉャュョァィゥェォ]$/;
      const tokens = cleaned.split(/[\s　]+/).filter(Boolean);
      const result = [];

      tokens.forEach(tok => {
        const chars = Array.from(tok);
        let i = 0;
        while (i < chars.length) {
          const ch = chars[i];
          const next = chars[i + 1];
          if (next && smallChars.test(next)) {
            result.push(ch + next);
            i += 2;
          } else {
            result.push(ch);
            i += 1;
          }
        }
      });
      return result;
    }

    // メロディー隊の指定パターン(A/B/C)から「1音リスト」を抽出（同ステップ複数音なら最高音を主旋律に）
    function extractMelodyNotes(pat) {
      const grid = getGrid('melody', pat);
      const scaleRows = getScaleRows(PARTS.melody.octave);
      const notes = [];
      for (let s = 0; s < 16; s++) {
        for (let r = 0; r < scaleRows.length; r++) {
          if (grid[r] && grid[r][s] === 1) {
            notes.push({ step: s, row: r, label: scaleRows[r].label, freq: scaleRows[r].freq });
            break; // 一番上の行＝最高音を採用
          }
        }
      }
      return notes;
    }

    /* =========================================================
       3. データ状態管理（Firestore + BroadcastChannel/localStorage）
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
        bpm: 118,
        key: 'C',
        scale: 'major_penta',
        progPreset: 'pop',
        bassStyle: 'bounce',
        introStyle: 'groove',
        bFill: true,
        tones: { chord: 'ep', guitar: 'cut', synth: 'bell', melody: 'lead' },
        labels: { beat: '', chord: '', guitar: '', synth: '', melody: '', lyrics: '' },
        tracks,
        lyrics: { intro: '', A: '', B: '', C: '' },
        livePads: { beat: true, chord: true, guitar: true, synth: true, melody: true, bass: true, lyrics: true }
      };
    }

    let sessionData = createDefaultData();
    let currentView = 'lobby';      // 'lobby' | 'teacher' | 'instrument' | 'lyrics' | 'live'
    let activePartKey = 'beat';     // 'beat'..'melody'
    let editPattern = 'A';          // 'A' | 'B' | 'C'
    let playMode = 'loop';          // 'loop' | 'full'
    let listenMode = 'all';         // 'solo' | 'all'
    let roomId = 'class-song';

    // 同期関連
    let db = null, auth = null, currentUser = null, unsubRoom = null;
    let useLocalFallback = false;
    let bc = null;
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'class-session-studio';

    function localStorageKey() { return `css_studio_${roomId}`; }

    async function initSync() {
      setupBroadcastChannel();
      try {
        if (typeof __firebase_config === 'undefined') {
          activateLocalFallback('ローカルモード');
          return;
        }
        const app = initializeApp(JSON.parse(__firebase_config));
        auth = getAuth(app);
        db = getFirestore(app);

        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
        currentUser = auth.currentUser;
        connectFirestoreRoom(roomId);
      } catch (e) {
        console.warn('Firestore unavailable, falling back to local:', e);
        activateLocalFallback('ローカルモード');
      }
    }

    function setupBroadcastChannel() {
      if (bc) bc.close();
      try {
        bc = new BroadcastChannel('class_session_studio_sync');
        bc.onmessage = (ev) => {
          if (ev.data && ev.data.roomId === roomId && ev.data.payload) {
            sessionData = mergeSessionData(ev.data.payload);
            syncUI();
          }
        };
      } catch {}
    }

    function activateLocalFallback(label) {
      useLocalFallback = true;
      setSyncBadge(label, 'bg-amber-400');
      try {
        const saved = localStorage.getItem(localStorageKey());
        if (saved) sessionData = mergeSessionData(JSON.parse(saved));
      } catch {}
      syncUI();
    }

    function mergeSessionData(incoming) {
      const def = createDefaultData();
      return {
        ...def,
        ...incoming,
        tones: { ...def.tones, ...(incoming.tones || {}) },
        labels: { ...def.labels, ...(incoming.labels || {}) },
        tracks: { ...def.tracks, ...(incoming.tracks || {}) },
        lyrics: { ...def.lyrics, ...(incoming.lyrics || {}) },
        livePads: { ...def.livePads, ...(incoming.livePads || {}) }
      };
    }

    function connectFirestoreRoom(code) {
      roomId = code.trim() || 'class-song';
      document.getElementById('header-room-code').textContent = roomId;
      if (useLocalFallback || !db || !currentUser) {
        activateLocalFallback('ローカルモード');
        return;
      }
      if (unsubRoom) unsubRoom();
      setSyncBadge('接続中...', 'bg-amber-400 animate-pulse');
      const ref = doc(db, 'artifacts', appId, 'public', 'data', 'studio_rooms', roomId);
      unsubRoom = onSnapshot(ref, (snap) => {
        if (snap.exists()) {
          sessionData = mergeSessionData(snap.data());
          setSyncBadge('リアルタイム同期中', 'bg-emerald-400');
          syncUI();
        } else {
          const def = createDefaultData();
          setDoc(ref, def).catch(() => {});
          sessionData = def;
          setSyncBadge('リアルタイム同期中', 'bg-emerald-400');
          syncUI();
        }
      }, () => {
        activateLocalFallback('ローカルモード');
      });
    }

    function setSyncBadge(text, dotClass) {
      document.getElementById('sync-dot').className = `w-2 h-2 rounded-full ${dotClass}`;
      document.getElementById('sync-status').textContent = text;
    }

    async function persistChange(partialObj) {
      // ローカル保存＆同一ブラウザタブ同期
      try {
        localStorage.setItem(localStorageKey(), JSON.stringify(sessionData));
        if (bc) bc.postMessage({ roomId, payload: sessionData });
      } catch {}

      if (useLocalFallback || !db || !currentUser) return;
      const ref = doc(db, 'artifacts', appId, 'public', 'data', 'studio_rooms', roomId);
      try {
        await updateDoc(ref, partialObj);
      } catch {
        setDoc(ref, sessionData, { merge: true }).catch(() => {});
      }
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
       4. 画面遷移・UI描画
       ========================================================= */
    window.enterView = (view, partKey = null) => {
      ensureAudioContext();
      if (partKey) activePartKey = partKey;
      currentView = view;

      ['lobby', 'teacher', 'instrument', 'lyrics', 'live'].forEach(v => {
        document.getElementById(`view-${v}`).classList.toggle('hidden', v !== view);
      });

      document.getElementById('btn-back-lobby').classList.toggle('hidden', view === 'lobby');
      document.getElementById('transport-bar').classList.toggle('hidden', view === 'lobby');

      if (view === 'live') {
        resizeVisualizer();
      }
      syncUI();
    };

    window.goLobby = () => window.enterView('lobby');

    function syncUI() {
      // ヘッダー情報
      document.getElementById('header-room-code').textContent = roomId;
      document.getElementById('header-key-badge').textContent = sessionData.key;
      document.getElementById('header-scale-badge').textContent = SCALES[sessionData.scale]?.name || '';

      // BPM操作権限（ビート隊・先生・ライブ画面のみ操作可）
      const canEditBpm = (currentView === 'teacher' || currentView === 'live' || (currentView === 'instrument' && activePartKey === 'beat'));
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
        const card = document.createElement('button');
        card.onclick = () => window.enterView(part.isLyrics ? 'lyrics' : 'instrument', part.key);
        card.className = `text-left p-5 rounded-3xl bg-slate-900/90 hover:bg-slate-800 border-2 border-slate-800 hover:${part.border} shadow-xl transition transform hover:-translate-y-1 active:scale-95 flex flex-col gap-2`;
        card.innerHTML = `
          <div class="flex items-center justify-between">
            <span class="text-4xl">${part.icon}</span>
            ${label ? `<span class="px-2.5 py-0.5 rounded-full text-xs font-black bg-slate-800 text-amber-300 border border-amber-400/40">${escapeHtml(label)}</span>` : ''}
          </div>
          <div class="text-xl font-black text-white">${part.name}</div>
          <div class="text-xs font-bold text-slate-400">${part.desc}</div>
        `;
        container.appendChild(card);
      });
    }

    function renderTeacherView() {
      // セレクトボックス初期化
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

      const scaleSel = document.getElementById('t-scale-select');
      if (scaleSel.options.length === 0) {
        Object.entries(SCALES).forEach(([k, v]) => {
          const opt = document.createElement('option');
          opt.value = k;
          opt.textContent = v.name;
          scaleSel.appendChild(opt);
        });
      }
      scaleSel.value = sessionData.scale;
      document.getElementById('t-scale-desc').textContent = SCALES[sessionData.scale]?.desc || '';

      document.getElementById('t-prog-select').value = sessionData.progPreset;
      document.getElementById('t-prog-desc').textContent = PROG_PRESETS[sessionData.progPreset]?.desc || '';
      document.getElementById('t-bass-select').value = sessionData.bassStyle;
      document.getElementById('t-intro-select').value = sessionData.introStyle;
      document.getElementById('t-bfill-check').checked = !!sessionData.bFill;

      // 担当ラベル入力欄
      const labelGrid = document.getElementById('teacher-labels-grid');
      if (labelGrid.children.length === 0) {
        Object.values(PARTS).forEach(part => {
          const div = document.createElement('div');
          div.className = 'flex items-center gap-2 bg-slate-900 border border-slate-800 rounded-xl px-3 py-2';
          div.innerHTML = `
            <span class="text-lg">${part.icon}</span>
            <span class="text-xs font-black text-white min-w-[78px]">${part.name}</span>
            <input id="t-label-${part.key}" type="text" placeholder="空欄なら非表示" oninput="window.updatePartLabel('${part.key}', this.value)" class="flex-1 min-w-0 bg-slate-950 border border-slate-700 focus:border-amber-400 rounded-lg px-2 py-1 text-xs font-bold text-amber-300 focus:outline-none">
          `;
          labelGrid.appendChild(div);
        });
      }
      Object.values(PARTS).forEach(part => {
        const inp = document.getElementById(`t-label-${part.key}`);
        if (inp && document.activeElement !== inp) {
          inp.value = sessionData.labels[part.key] || '';
        }
      });

      // ジャンプボタン
      const jump = document.getElementById('teacher-jump-buttons');
      jump.innerHTML = '';
      Object.values(PARTS).forEach(part => {
        const btn = document.createElement('button');
        btn.onclick = () => window.enterView(part.isLyrics ? 'lyrics' : 'instrument', part.key);
        btn.className = 'px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-black text-white flex items-center gap-1.5 transition';
        btn.innerHTML = `<span>${part.icon}</span><span>${part.name}</span>`;
        jump.appendChild(btn);
      });
    }

    function renderInstrumentView() {
      const part = PARTS[activePartKey];
      document.getElementById('inst-part-icon').textContent = part.icon;
      document.getElementById('inst-part-title').textContent = part.name;

      const labelText = (sessionData.labels[part.key] || '').trim();
      const lBadge = document.getElementById('inst-part-label-badge');
      lBadge.textContent = labelText;
      lBadge.classList.toggle('hidden', !labelText);

      // 音色セレクター
      const toneWrap = document.getElementById('inst-tone-wrapper');
      if (part.tones) {
        toneWrap.classList.remove('hidden');
        const sel = document.getElementById('inst-tone-select');
        sel.innerHTML = '';
        part.tones.forEach(t => {
          const opt = document.createElement('option');
          opt.value = t.id;
          opt.textContent = t.label;
          sel.appendChild(opt);
        });
        sel.value = sessionData.tones[part.key] || part.tones[0].id;
      } else {
        toneWrap.classList.add('hidden');
      }

      // パターンA/B/Cボタン見た目
      ['A', 'B', 'C'].forEach(p => {
        const btn = document.getElementById(`pat-btn-${p}`);
        if (p === editPattern) {
          btn.className = p === 'C'
            ? 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition bg-gradient-to-r from-amber-400 to-pink-500 text-slate-950 shadow'
            : 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition bg-cyan-500 text-slate-950 shadow';
        } else {
          btn.className = 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black transition text-slate-400 hover:text-white';
        }
      });

      // ワンタップ補助ボタン（Bメロ/サビ）
      const helpers = document.getElementById('pattern-helper-buttons');
      helpers.innerHTML = '';
      if (editPattern === 'B') {
        helpers.innerHTML = `
          <button onclick="window.copyPattern('A','B')" class="px-2.5 py-1.5 bg-slate-800 hover:bg-slate-700 text-cyan-300 border border-slate-700 font-black text-xs rounded-xl">📋 Aメロをコピー</button>
          <button onclick="window.transformPattern('B')" class="px-2.5 py-1.5 bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 border border-amber-500/40 font-black text-xs rounded-xl">🎲 Bメロっぽく変化</button>
        `;
      } else if (editPattern === 'C') {
        helpers.innerHTML = `
          <button onclick="window.copyPattern('A','C')" class="px-2.5 py-1.5 bg-slate-800 hover:bg-slate-700 text-cyan-300 border border-slate-700 font-black text-xs rounded-xl">📋 Aメロをコピー</button>
          <button onclick="window.copyPattern('B','C')" class="px-2.5 py-1.5 bg-slate-800 hover:bg-slate-700 text-amber-300 border border-slate-700 font-black text-xs rounded-xl">📋 Bメロをコピー</button>
          <button onclick="window.transformPattern('C')" class="px-2.5 py-1.5 bg-pink-500/20 hover:bg-pink-500/30 text-pink-300 border border-pink-500/40 font-black text-xs rounded-xl">✨ サビ用に盛り上げる</button>
        `;
      }

      // メロディー隊の歌詞マップ準備
      const isMelody = (activePartKey === 'melody');
      document.getElementById('melody-lyric-hint').classList.toggle('hidden', !isMelody);
      let stepLyricMap = {};
      if (isMelody) {
        const notes = extractMelodyNotes(editPattern);
        const moras = splitJapaneseMoras(sessionData.lyrics[editPattern] || '');
        notes.forEach((n, idx) => {
          stepLyricMap[`${n.row}-${n.step}`] = moras[idx] || '♪';
        });
        document.getElementById('melody-note-count-info').textContent = `音数: ${notes.length}音 ／ 歌詞: ${moras.length}音`;
      }

      // ステップ番号
      const stepHeaders = document.getElementById('step-headers');
      stepHeaders.innerHTML = '';
      for (let s = 0; s < 16; s++) {
        const isBeat = s % 4 === 0;
        const d = document.createElement('div');
        d.id = `step-head-${s}`;
        d.className = `text-xs font-black py-1 rounded-md ${isBeat ? 'text-amber-300 bg-amber-400/10' : 'text-slate-500'}`;
        d.textContent = s + 1;
        stepHeaders.appendChild(d);
      }

      // シーケンサーグリッド
      const rows = part.isDrum ? DRUM_ROWS.map(l => ({ label: l })) : getScaleRows(part.octave);
      const grid = getGrid(activePartKey, editPattern);
      const gridEl = document.getElementById('sequencer-grid');
      gridEl.innerHTML = '';

      rows.forEach((row, rIdx) => {
        const rowDiv = document.createElement('div');
        rowDiv.className = 'grid grid-cols-[110px_repeat(16,minmax(0,1fr))] gap-1.5 items-center';

        const lDiv = document.createElement('div');
        lDiv.className = 'text-xs font-extrabold text-slate-200 bg-slate-950/80 border border-slate-800 rounded-xl px-2 py-2 text-right truncate';
        lDiv.textContent = row.label;
        rowDiv.appendChild(lDiv);

        for (let s = 0; s < 16; s++) {
          const isOn = grid[rIdx] && grid[rIdx][s] === 1;
          const isBeat = s % 4 === 0;
          const btn = document.createElement('button');
          btn.onclick = () => toggleCell(rIdx, s);

          if (isOn) {
            const lyricBadge = (isMelody && stepLyricMap[`${rIdx}-${s}`]) ? stepLyricMap[`${rIdx}-${s}`] : '';
            btn.className = `step-btn h-11 rounded-xl ${part.color} text-slate-950 font-black text-xs sm:text-sm shadow-md border-2 border-white/50 flex items-center justify-center overflow-hidden`;
            btn.textContent = lyricBadge;
          } else {
            btn.className = `step-btn h-11 rounded-xl border ${isBeat ? 'bg-slate-800/90 border-amber-400/30 hover:bg-slate-700' : 'bg-slate-950/90 border-slate-800 hover:bg-slate-800'}`;
          }
          rowDiv.appendChild(btn);
        }
        gridEl.appendChild(rowDiv);
      });
    }

    function renderLyricsView() {
      const labelText = (sessionData.labels.lyrics || '').trim();
      const lBadge = document.getElementById('lyrics-part-label-badge');
      lBadge.textContent = labelText;
      lBadge.classList.toggle('hidden', !labelText);

      const introEl = document.getElementById('lyrics-intro');
      if (document.activeElement !== introEl) introEl.value = sessionData.lyrics.intro || '';

      const container = document.getElementById('lyrics-cards-container');
      const sections = [
        { key: 'A', title: '🌤️ Aメロ', color: 'border-cyan-500/40', text: 'text-cyan-300', placeholder: '例：きょうもあさからわらおうよ' },
        { key: 'B', title: '⚡ Bメロ', color: 'border-amber-500/40', text: 'text-amber-300', placeholder: '例：みんなのこえがかさなる' },
        { key: 'C', title: '🔥 サビ', color: 'border-pink-500/50', text: 'text-pink-400', placeholder: '例：ぼくらのゆめはとまらないから' }
      ];

      // 入力中のフォーカスを失わないよう初回構築＋中身更新方式
      if (container.children.length === 0) {
        sections.forEach(sec => {
          const card = document.createElement('div');
          card.className = `bg-slate-950/85 border-2 ${sec.color} rounded-2xl p-4 space-y-3`;
          card.innerHTML = `
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="flex items-center gap-3">
                <span class="text-base sm:text-lg font-black ${sec.text}">${sec.title}</span>
                <span id="lcount-badge-${sec.key}" class="px-2.5 py-0.5 rounded-full text-xs font-black bg-slate-800 text-slate-200"></span>
                <span id="lstatus-badge-${sec.key}" class="px-2.5 py-0.5 rounded-full text-xs font-black"></span>
              </div>
              <button onclick="window.previewMelodyWithLyrics('${sec.key}')" class="px-3 py-1.5 rounded-xl bg-gradient-to-r from-cyan-500 to-blue-500 hover:from-cyan-400 hover:to-blue-400 text-slate-950 font-black text-xs shadow transition active:scale-95">
                ▶ メロディー＆歌詞で試聴
              </button>
            </div>
            <input id="lyrics-input-${sec.key}" type="text" oninput="window.updateLyricText('${sec.key}', this.value)" placeholder="${sec.placeholder}" class="w-full bg-slate-900 border border-slate-700 focus:border-pink-400 rounded-xl px-3.5 py-2.5 text-base sm:text-lg font-bold text-white focus:outline-none">
            <div id="lyrics-timeline-${sec.key}" class="flex flex-wrap items-end gap-2 pt-1 min-h-[54px]"></div>
          `;
          container.appendChild(card);
        });
      }

      sections.forEach(sec => {
        const inp = document.getElementById(`lyrics-input-${sec.key}`);
        if (inp && document.activeElement !== inp) {
          inp.value = sessionData.lyrics[sec.key] || '';
        }
        updateLyricsCardVisual(sec.key);
      });
    }

    function updateLyricsCardVisual(secKey) {
      const notes = extractMelodyNotes(secKey);
      const moras = splitJapaneseMoras(sessionData.lyrics[secKey] || '');
      const countBadge = document.getElementById(`lcount-badge-${secKey}`);
      const statusBadge = document.getElementById(`lstatus-badge-${secKey}`);
      const timeline = document.getElementById(`lyrics-timeline-${secKey}`);
      if (!countBadge || !statusBadge || !timeline) return;

      countBadge.textContent = `音数: ${notes.length}音 ／ 歌詞: ${moras.length}音`;
      const diff = moras.length - notes.length;

      if (notes.length === 0) {
        statusBadge.textContent = 'メロディー未入力';
        statusBadge.className = 'px-2.5 py-0.5 rounded-full text-xs font-black bg-slate-800 text-slate-400';
      } else if (diff === 0) {
        statusBadge.textContent = 'ぴったり！';
        statusBadge.className = 'px-2.5 py-0.5 rounded-full text-xs font-black bg-emerald-500/20 text-emerald-300 border border-emerald-400/50';
      } else if (diff < 0) {
        statusBadge.textContent = `あと ${Math.abs(diff)} 音たりない`;
        statusBadge.className = 'px-2.5 py-0.5 rounded-full text-xs font-black bg-amber-500/20 text-amber-300 border border-amber-400/50';
      } else {
        statusBadge.textContent = `${diff} 音オーバー（はみ出し）`;
        statusBadge.className = 'px-2.5 py-0.5 rounded-full text-xs font-black bg-rose-500/20 text-rose-300 border border-rose-400/50';
      }

      // タイムライン・プレビュー
      timeline.innerHTML = '';
      notes.forEach((n, idx) => {
        const ch = moras[idx] || '♪';
        const lift = Math.max(0, (6 - n.row) * 4);
        const bubble = document.createElement('div');
        bubble.id = `lt-bubble-${secKey}-${idx}`;
        bubble.style.marginBottom = `${lift}px`;
        bubble.className = `px-2.5 py-1.5 rounded-xl font-black text-sm border-2 transition ${
          moras[idx] ? 'bg-slate-800 border-cyan-400/70 text-white' : 'bg-slate-900 border-slate-700 text-slate-500'
        }`;
        bubble.textContent = ch;
        timeline.appendChild(bubble);
      });

      // オーバーした歌詞を赤系表示
      if (diff > 0) {
        for (let i = notes.length; i < moras.length; i++) {
          const ov = document.createElement('div');
          ov.className = 'px-2 py-1 rounded-xl font-black text-sm bg-rose-500/25 border-2 border-rose-500 text-rose-300';
          ov.textContent = moras[i];
          timeline.appendChild(ov);
        }
      }
    }

    function renderLivePads() {
      const container = document.getElementById('live-dj-pads');
      container.innerHTML = '';
      const items = [
        ...Object.values(PARTS).filter(p => !p.isLyrics).map(p => ({ key: p.key, name: p.name, icon: p.icon, color: p.color, border: p.border })),
        { key: 'bass', name: '自動ベース', icon: '🎸', color: 'bg-indigo-400', border: 'border-indigo-400' },
        { key: 'lyrics', name: '歌詞表示', icon: '🎤', color: 'bg-pink-400', border: 'border-pink-400' }
      ];

      items.forEach(item => {
        const isOn = !!sessionData.livePads[item.key];
        const label = (sessionData.labels[item.key] || '').trim();
        const btn = document.createElement('button');
        btn.onclick = () => {
          sessionData.livePads[item.key] = !isOn;
          renderLivePads();
          persistChange({ [`livePads.${item.key}`]: sessionData.livePads[item.key] });
        };
        btn.className = isOn
          ? `p-3 rounded-2xl border-2 ${item.border} bg-slate-900 shadow-lg flex flex-col items-center gap-1 transition active:scale-95`
          : `p-3 rounded-2xl border border-slate-800 bg-slate-950 opacity-50 flex flex-col items-center gap-1 transition active:scale-95`;
        btn.innerHTML = `
          <span class="text-2xl">${item.icon}</span>
          <span class="text-xs font-black text-white leading-tight">${item.name}</span>
          ${label ? `<span class="text-[10px] font-bold text-amber-300">${escapeHtml(label)}</span>` : ''}
          <span class="mt-0.5 px-2 py-0.5 rounded-full text-[10px] font-black ${isOn ? item.color + ' text-slate-950' : 'bg-slate-800 text-slate-400'}">${isOn ? 'ON' : 'OFF'}</span>
        `;
        container.appendChild(btn);
      });
    }

    /* =========================================================
       5. 編集・操作ハンドラ
       ========================================================= */
    function toggleCell(rIdx, sIdx) {
      ensureAudioContext();
      const grid = getGrid(activePartKey, editPattern);
      const next = grid[rIdx][sIdx] ? 0 : 1;
      grid[rIdx][sIdx] = next;
      if (next === 1) playPartNote(activePartKey, rIdx, audioCtx.currentTime, 0.85, 0);

      const gStr = JSON.stringify(grid);
      sessionData.tracks[activePartKey][editPattern] = gStr;
      renderInstrumentView();
      persistChange({ [`tracks.${activePartKey}.${editPattern}`]: gStr });
    }

    window.switchEditPattern = (pat) => {
      editPattern = pat;
      renderInstrumentView();
    };

    window.copyPattern = (from, to) => {
      const data = sessionData.tracks[activePartKey][from];
      sessionData.tracks[activePartKey][to] = data;
      renderInstrumentView();
      persistChange({ [`tracks.${activePartKey}.${to}`]: data });
      showToast(`パターン${from}を${to}にコピーしました！`, '📋');
    };

    window.transformPattern = (targetPat) => {
      const grid = getGrid(activePartKey, targetPat);
      if (activePartKey === 'beat') {
        if (targetPat === 'B') {
          for (let s = 0; s < 16; s++) grid[2][s] = (s % 4 === 2) ? 1 : grid[2][s];
        } else {
          grid[0][0] = 1; // クラッシュ
          for (let s = 0; s < 16; s++) grid[2][s] = (s % 2 === 1 || s % 2 === 0) ? 1 : 0;
          grid[1][4] = 1; grid[1][12] = 1;
        }
      } else {
        // 上の行へ少しシフト＆音を少し足す
        const rows = getScaleRows(PARTS[activePartKey].octave).length;
        for (let s = 0; s < 16; s++) {
          for (let r = 1; r < rows; r++) {
            if (grid[r][s] === 1 && targetPat === 'C') {
              grid[r][s] = 0;
              grid[Math.max(0, r - 1)][s] = 1;
            }
          }
          if (targetPat === 'C' && s % 4 === 2 && Math.random() > 0.45) {
            grid[Math.floor(Math.random() * Math.min(3, rows))][s] = 1;
          }
          if (targetPat === 'B' && s % 4 === 0 && Math.random() > 0.5) {
            grid[Math.floor(Math.random() * rows)][s] = 1;
          }
        }
      }
      const gStr = JSON.stringify(grid);
      sessionData.tracks[activePartKey][targetPat] = gStr;
      renderInstrumentView();
      persistChange({ [`tracks.${activePartKey}.${targetPat}`]: gStr });
      showToast(targetPat === 'B' ? 'Bメロっぽく変化させました！' : 'サビ用に盛り上げました！', '✨');
    };

    window.randomizeCurrentPattern = () => {
      ensureAudioContext();
      const rowsMax = activePartKey === 'beat' ? 5 : 7;
      const g = emptyGrid(rowsMax);
      if (activePartKey === 'beat') {
        const isC = editPattern === 'C';
        for (let s = 0; s < 16; s++) {
          if (s === 0 || s === 8 || (isC && s === 10)) g[4][s] = 1;
          if (s === 4 || s === 12) g[3][s] = 1;
          if (s % 2 === 0 || (isC && Math.random() > 0.5)) g[2][s] = 1;
          if (isC && s === 0) g[0][s] = 1;
        }
      } else {
        const count = getScaleRows(PARTS[activePartKey].octave).length;
        const density = editPattern === 'C' ? 0.55 : editPattern === 'B' ? 0.42 : 0.35;
        for (let s = 0; s < 16; s++) {
          if (Math.random() < density) g[Math.floor(Math.random() * count)][s] = 1;
        }
      }
      const gStr = JSON.stringify(g);
      sessionData.tracks[activePartKey][editPattern] = gStr;
      renderInstrumentView();
      persistChange({ [`tracks.${activePartKey}.${editPattern}`]: gStr });
    };

    window.clearCurrentPattern = () => {
      const rows = activePartKey === 'beat' ? 5 : 7;
      const gStr = JSON.stringify(emptyGrid(rows));
      sessionData.tracks[activePartKey][editPattern] = gStr;
      renderInstrumentView();
      persistChange({ [`tracks.${activePartKey}.${editPattern}`]: gStr });
    };

    let lyricTimer = null;
    window.updateLyricText = (secKey, val) => {
      sessionData.lyrics[secKey] = val;
      if (secKey !== 'intro') updateLyricsCardVisual(secKey);
      clearTimeout(lyricTimer);
      lyricTimer = setTimeout(() => persistChange({ [`lyrics.${secKey}`]: val }), 250);
    };

    window.previewMelodyWithLyrics = (secKey) => {
      ensureAudioContext();
      const notes = extractMelodyNotes(secKey);
      if (notes.length === 0) {
        showToast('メロディー隊の音がまだ置かれていません', '⚠️');
        return;
      }
      const secPer16 = (60 / sessionData.bpm) * 0.25;
      const now = audioCtx.currentTime + 0.05;
      notes.forEach((n, idx) => {
        const t = now + n.step * secPer16;
        playPartNote('melody', n.row, t, 0.95, 0);
        setTimeout(() => {
          const el = document.getElementById(`lt-bubble-${secKey}-${idx}`);
          if (el) {
            el.classList.add('note-active', 'bg-amber-400', 'text-slate-950');
            setTimeout(() => el.classList.remove('note-active', 'bg-amber-400', 'text-slate-950'), 280);
          }
        }, Math.max(0, (t - audioCtx.currentTime) * 1000));
      });
    };

    window.spinKeywordGacha = () => {
      const pick = [...TOPIC_WORDS].sort(() => Math.random() - 0.5).slice(0, 3);
      document.getElementById('gacha-words').textContent = pick.map(w => `「${w}」`).join(' ');
      document.getElementById('gacha-bar').classList.remove('hidden');
    };

    window.copyAllLyrics = () => {
      const l = sessionData.lyrics;
      const text = `🎵 クラス・テーマソング 歌詞\n\n【イントロ】\n${l.intro || ''}\n\n【Aメロ】\n${l.A || ''}\n\n【Bメロ】\n${l.B || ''}\n\n【サビ】\n${l.C || ''}`;
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.left = '-9999px';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        showToast('全歌詞をコピーしました！', '📋');
      } catch {}
      document.body.removeChild(ta);
    };

    // 設定変更系
    window.previewBpm = (v) => {
      sessionData.bpm = parseInt(v, 10);
      document.getElementById('bpm-display').textContent = sessionData.bpm;
    };
    window.commitBpm = (v) => {
      sessionData.bpm = parseInt(v, 10);
      persistChange({ bpm: sessionData.bpm });
    };
    window.changeKey = (v) => { sessionData.key = v; syncUI(); persistChange({ key: v }); };
    window.changeScale = (v) => { sessionData.scale = v; syncUI(); persistChange({ scale: v }); };
    window.changeProgPreset = (v) => { sessionData.progPreset = v; syncUI(); persistChange({ progPreset: v }); };
    window.changeBassStyle = (v) => { sessionData.bassStyle = v; persistChange({ bassStyle: v }); };
    window.changeIntroStyle = (v) => { sessionData.introStyle = v; persistChange({ introStyle: v }); };
    window.changeBFill = (v) => { sessionData.bFill = v; persistChange({ bFill: v }); };
    window.changePartTone = (v) => { sessionData.tones[activePartKey] = v; persistChange({ [`tones.${activePartKey}`]: v }); };
    window.updatePartLabel = (pk, v) => {
      sessionData.labels[pk] = v;
      persistChange({ [`labels.${pk}`]: v });
    };

    window.setPlayMode = (mode) => {
      playMode = mode;
      document.getElementById('btn-playmode-loop').className = mode === 'loop'
        ? 'px-2.5 py-1.5 rounded-lg transition bg-cyan-500/20 text-cyan-300 border border-cyan-500/40'
        : 'px-2.5 py-1.5 rounded-lg transition text-slate-400 hover:text-white';
      document.getElementById('btn-playmode-full').className = mode === 'full'
        ? 'px-2.5 py-1.5 rounded-lg transition bg-gradient-to-r from-amber-400 to-pink-500 text-slate-950 font-black'
        : 'px-2.5 py-1.5 rounded-lg transition text-slate-400 hover:text-white';
      if (isPlaying) { currentBar = 0; currentStep = 0; }
    };

    window.setListenMode = (mode) => {
      listenMode = mode;
      document.getElementById('listen-solo-btn').className = mode === 'solo'
        ? 'px-2.5 py-1 rounded-lg transition bg-cyan-500/20 text-cyan-300 border border-cyan-500/40'
        : 'px-2.5 py-1 rounded-lg transition text-slate-400 hover:text-white';
      document.getElementById('listen-all-btn').className = mode === 'all'
        ? 'px-2.5 py-1 rounded-lg transition bg-cyan-500/20 text-cyan-300 border border-cyan-500/40'
        : 'px-2.5 py-1 rounded-lg transition text-slate-400 hover:text-white';
    };

    window.setAllLivePads = (state) => {
      Object.keys(sessionData.livePads).forEach(k => { sessionData.livePads[k] = state; });
      renderLivePads();
      persistChange({ livePads: sessionData.livePads });
    };

    window.jumpLiveSection = (sec) => {
      playMode = 'full';
      window.setPlayMode('full');
      const startBars = { intro: 0, A: 4, B: 12, C: 20 };
      currentBar = startBars[sec] ?? 0;
      currentStep = 0;
      if (!isPlaying) window.togglePlayback();
    };

    /* =========================================================
       6. 見本デモデータ（Aメロ・Bメロ・サビの音数と歌詞モーラが100%完全一致！）
       ========================================================= */
    window.loadDemoSong = () => {
      ensureAudioContext();
      const d = createDefaultData();
      d.bpm = 124;
      d.key = 'C';
      d.scale = 'major_penta';
      d.progPreset = 'pop';
      d.bassStyle = 'bounce';
      d.introStyle = 'groove';
      d.bFill = true;

      // ビート隊（A/B/C明確に変化）
      const bA = emptyGrid(5);
      [0, 8].forEach(s => bA[4][s] = 1); [4, 12].forEach(s => bA[3][s] = 1); [0, 4, 8, 12].forEach(s => bA[2][s] = 1);
      const bB = emptyGrid(5);
      [0, 6, 8].forEach(s => bB[4][s] = 1); [4, 12].forEach(s => bB[3][s] = 1); [0, 2, 4, 6, 8, 10, 12, 14].forEach(s => bB[2][s] = 1);
      const bC = emptyGrid(5);
      bC[0][0] = 1; [0, 6, 8, 10].forEach(s => bC[4][s] = 1); [4, 12].forEach(s => { bC[3][s] = 1; bC[1][s] = 1; }); for (let s = 0; s < 16; s += 2) bC[2][s] = 1;
      d.tracks.beat = { A: JSON.stringify(bA), B: JSON.stringify(bB), C: JSON.stringify(bC) };

      // コード隊
      const cA = emptyGrid(7); [0, 8].forEach(s => cA[4][s] = 1);
      const cB = emptyGrid(7); [0, 6, 12].forEach(s => cB[3][s] = 1);
      const cC = emptyGrid(7); [0, 4, 8, 12].forEach(s => { cC[2][s] = 1; cC[4][s] = 1; });
      d.tracks.chord = { A: JSON.stringify(cA), B: JSON.stringify(cB), C: JSON.stringify(cC) };

      // ギター隊
      const gA = emptyGrid(7); [4, 12].forEach(s => gA[3][s] = 1);
      const gB = emptyGrid(7); [2, 6, 10, 14].forEach(s => gB[2][s] = 1);
      const gC = emptyGrid(7); [0, 2, 4, 6, 8, 10, 12, 14].forEach(s => gC[1][s] = 1);
      d.tracks.guitar = { A: JSON.stringify(gA), B: JSON.stringify(gB), C: JSON.stringify(gC) };

      // シンセ隊
      const sA = emptyGrid(7); [0].forEach(s => sA[2][s] = 1);
      const sB = emptyGrid(7); [0, 8].forEach(s => sB[1][s] = 1);
      const sC = emptyGrid(7); [0, 3, 6, 10, 12].forEach((s, i) => sC[i % 3][s] = 1);
      d.tracks.synth = { A: JSON.stringify(sA), B: JSON.stringify(sB), C: JSON.stringify(sC) };

      // メロディー隊（音符数とモーラ数を厳密に一致！）
      // Aメロ: 12音 -> 「きょうもあさからわらおうよ」(きょ/う/も/あ/さ/か/ら/わ/ら/お/う/よ = 12)
      const mA = emptyGrid(7);
      [[0,3],[1,2],[2,3],[3,4],[4,2],[5,2],[6,3],[8,1],[9,2],[10,3],[12,2],[14,4]].forEach(([s,r]) => mA[r][s] = 1);

      // Bメロ: 11音 -> 「みんなのこえがかさなる」(み/ん/な/の/こ/え/が/か/さ/な/る = 11)
      const mB = emptyGrid(7);
      [[0,2],[2,2],[4,1],[6,2],[8,1],[9,0],[10,1],[11,2],[12,1],[13,2],[14,0]].forEach(([s,r]) => mB[r][s] = 1);

      // サビ: 14音 -> 「ぼくらのゆめはとまらないから」(ぼ/く/ら/の/ゆ/め/は/と/ま/ら/な/い/か/ら = 14)
      const mC = emptyGrid(7);
      [[0,0],[1,1],[2,0],[3,2],[4,0],[5,1],[6,2],[8,0],[9,1],[10,0],[11,2],[12,1],[13,0],[14,0]].forEach(([s,r]) => mC[r][s] = 1);

      d.tracks.melody = { A: JSON.stringify(mA), B: JSON.stringify(mB), C: JSON.stringify(mC) };

      d.lyrics = {
        intro: 'せーのっ！いくよー！',
        A: 'きょうもあさからわらおうよ',
        B: 'みんなのこえがかさなる',
        C: 'ぼくらのゆめはとまらないから'
      };

      sessionData = d;
      syncUI();
      persistChange(d);
      showToast('見本デモを読み込みました！音符と歌詞が100%ピッタリ合います', '💡');
    };

    /* =========================================================
       7. Web Audio API 音源＆スケジューラ
       ========================================================= */
    let audioCtx = null, masterGain = null, analyser = null, noiseBuf = null;
    let isPlaying = false, currentStep = 0, currentBar = 0, currentBarInFour = 0, currentSectionNow = 'A';
    let nextNoteTime = 0, schedId = null;

    function ensureAudioContext() {
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        audioCtx = new AC();
        masterGain = audioCtx.createGain();
        masterGain.gain.value = 0.78;
        analyser = audioCtx.createAnalyser();
        analyser.fftSize = 128;
        masterGain.connect(analyser);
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
      if (playMode === 'full') currentBar = 0;
      nextNoteTime = audioCtx.currentTime + 0.05;
      schedId = setInterval(scheduler, 25);

      const btn = document.getElementById('master-play-btn');
      btn.className = 'px-4 py-2 rounded-xl bg-gradient-to-r from-rose-500 to-pink-500 text-white font-black text-sm sm:text-base shadow-md flex items-center gap-1.5 transition active:scale-95';
      document.getElementById('master-play-icon').textContent = '⏹';
      document.getElementById('master-play-text').textContent = 'ストップ';
    }

    function stopPlayback() {
      isPlaying = false;
      clearInterval(schedId);
      const btn = document.getElementById('master-play-btn');
      btn.className = 'px-4 py-2 rounded-xl bg-gradient-to-r from-emerald-400 to-cyan-400 text-slate-950 font-black text-sm sm:text-base shadow-md flex items-center gap-1.5 transition active:scale-95';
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
          const totalBars = playMode === 'full' ? 28 : 4; // Intro(4)+A(8)+B(8)+C(8)=28小節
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
          if (sessionData.introStyle === 'calm') activeMap = { beat: false, chord: true, guitar: false, synth: true, melody: false };
          else if (sessionData.introStyle === 'groove') activeMap = { beat: true, chord: true, guitar: false, synth: true, melody: false };
          else activeMap = { beat: true, chord: true, guitar: true, synth: true, melody: false };
        } else if (bar < 12) {
          sec = 'A'; pat = 'A';
        } else if (bar < 20) {
          sec = 'B'; pat = 'B';
          isBFillBar = (bar === 19 && sessionData.bFill);
        } else {
          sec = 'C'; pat = 'C';
        }
      }

      const chordList = getChordsForSection(sec === 'intro' ? 'A' : sec);
      const chord = chordList[bar % 4];

      // 自動ベース
      const bassAllowed = sessionData.bassStyle !== 'off' && (currentView === 'live' ? sessionData.livePads.bass : (playMode === 'full' || listenMode === 'all'));
      if (bassAllowed) playAutoBass(chord.bassFreq, step, time, sec === 'C' ? 1.0 : 0.78);

      // 各楽器パート
      INST_KEYS.forEach(pk => {
        let on = false;
        if (currentView === 'live') {
          on = !!sessionData.livePads[pk] && (playMode === 'full' ? activeMap[pk] : true);
        } else if (playMode === 'full') {
          on = activeMap[pk];
        } else {
          on = (listenMode === 'all') ? true : (pk === activePartKey);
        }
        if (!on) return;

        const g = getGrid(pk, pat);
        for (let r = 0; r < g.length; r++) {
          if (g[r] && g[r][step] === 1) {
            playPartNote(pk, r, time, 0.85, bar % 4, sec === 'intro' ? 'A' : sec);
          }
        }
      });

      // Bメロ終盤の自動スネアフィル
      if (isBFillBar && step >= 12 && step % 2 === 0) {
        playSnare(time, 0.65);
      }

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
          el.classList.toggle('bg-cyan-400', s === step);
          el.classList.toggle('text-slate-950', s === step);
        }
      }

      if (currentView === 'live') {
        const stage = document.getElementById('live-stage');
        const allPadsOn = Object.values(sessionData.livePads).every(Boolean);
        stage.classList.toggle('stage-fever', sec === 'C' || allPadsOn);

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

    let lastRenderedLiveSec = '';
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
        lastRenderedLiveSec = 'intro';
        return;
      }

      const secKey = pat;
      const notes = extractMelodyNotes(secKey);
      const moras = splitJapaneseMoras(sessionData.lyrics[secKey] || '');
      labelEl.textContent = secKey === 'C' ? '🔥 SABI（サビ）' : secKey === 'B' ? '⚡ B-MELO（Bメロ）' : '🌤️ A-MELO（Aメロ）';

      if (lastRenderedLiveSec !== secKey) {
        bubblesEl.innerHTML = '';
        notes.forEach((n, idx) => {
          const lift = Math.max(0, (6 - n.row) * 7);
          const b = document.createElement('div');
          b.id = `live-b-${idx}`;
          b.style.marginBottom = `${lift}px`;
          b.className = 'px-3 py-2 rounded-2xl bg-slate-800 border-2 border-slate-600 text-white font-black text-lg sm:text-2xl transition-all';
          b.textContent = moras[idx] || '♪';
          bubblesEl.appendChild(b);
        });
        lastRenderedLiveSec = secKey;
      }

      // 現在のステップに該当する音符を光らせてジャンプ！
      let activeIdx = -1;
      notes.forEach((n, idx) => {
        const el = document.getElementById(`live-b-${idx}`);
        if (!el) return;
        if (n.step === step) {
          el.className = 'px-3 py-2 rounded-2xl bg-amber-400 border-2 border-white text-slate-950 font-black text-xl sm:text-3xl note-active';
          activeIdx = idx;
        } else if (n.step < step) {
          el.className = 'px-3 py-2 rounded-2xl bg-cyan-500/30 border-2 border-cyan-400 text-cyan-200 font-black text-lg sm:text-2xl transition-all';
        } else {
          el.className = 'px-3 py-2 rounded-2xl bg-slate-800 border-2 border-slate-600 text-white font-black text-lg sm:text-2xl transition-all';
        }
      });

      // カラオケワイプ歌詞テキスト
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
          ? 'px-2 py-0.5 rounded text-xs font-black bg-amber-400 text-slate-950 shadow scale-105 transition'
          : 'px-2 py-0.5 rounded text-xs font-black bg-slate-800 text-slate-400';
        d.textContent = ch.name;
        container.appendChild(d);
      });
    }

    function playAutoBass(freq, step, time, vol) {
      const style = sessionData.bassStyle;
      if (style === 'long' && step === 0) playTone(freq, time, (60 / sessionData.bpm) * 3.6, 'triangle', 0.3 * vol, 400);
      else if (style === 'eight' && step % 2 === 0) playTone(freq, time, 0.16, 'sawtooth', 0.2 * vol, 460);
      else if (style === 'bounce' && (step === 0 || step === 6 || step === 8 || step === 10 || step === 14)) {
        playTone(step === 14 ? freq * 2 : freq, time, 0.18, 'triangle', 0.28 * vol, 520);
      }
    }

    function playPartNote(pk, rowIdx, time, vol, barInFour, sec = 'A') {
      if (!audioCtx) return;
      if (pk === 'beat') {
        if (rowIdx === 4) playKick(time, vol);
        else if (rowIdx === 3) playSnare(time, vol);
        else if (rowIdx === 2) playHiHat(time, vol);
        else if (rowIdx === 1) playClap(time, vol);
        else if (rowIdx === 0) playCrash(time, vol);
        return;
      }

      const rows = getScaleRows(PARTS[pk].octave);
      if (!rows[rowIdx]) return;
      const freq = rows[rowIdx].freq;
      const tone = sessionData.tones[pk];

      if (pk === 'chord') {
        const w = tone === 'organ' ? 'sine' : tone === 'piano' ? 'triangle' : 'triangle';
        playTone(freq, time, 0.38, w, 0.18 * vol, 2600);
      } else if (pk === 'guitar') {
        const w = tone === 'dist' ? 'sawtooth' : 'sawtooth';
        const f = tone === 'dist' ? 1400 : tone === 'aco' ? 2800 : 1800;
        playTone(freq, time, tone === 'aco' ? 0.28 : 0.14, w, (tone === 'dist' ? 0.13 : 0.15) * vol, f);
      } else if (pk === 'synth') {
        const dur = tone === 'pad' ? 0.75 : tone === 'pluck' ? 0.16 : 0.42;
        playTone(freq, time, dur, tone === 'pluck' ? 'triangle' : 'sine', 0.15 * vol);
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
      g.gain.setValueAtTime(0.65 * v, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.18);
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
      const g = audioCtx.createGain(); g.gain.setValueAtTime(0.28 * v, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.45);
      n.connect(f); f.connect(g); g.connect(masterGain); n.start(t); n.stop(t + 0.46);
    }

    /* =========================================================
       8. ビジュアライザー・タイマー・モーダル・ユーティリティ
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
        ctx.strokeStyle = 'rgba(56,189,248,0.25)'; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(0, h / 2); ctx.lineTo(w, h / 2); ctx.stroke();
        return;
      }
      const data = new Uint8Array(analyser.frequencyBinCount);
      analyser.getByteFrequencyData(data);
      const bw = (w / data.length) * 1.6;
      data.forEach((v, i) => {
        const bh = (v / 255) * h * 0.92;
        const hue = (190 + i * 3 + (currentSectionNow === 'C' ? Date.now() * 0.1 : 0)) % 360;
        ctx.fillStyle = `hsla(${hue},90%,60%,0.85)`;
        ctx.fillRect(i * bw, h - bh, bw - 2, bh);
      });
    }
    window.addEventListener('resize', resizeVisualizer);

    // 進行タイマー
    let tTotal = 15 * 60, tRem = tTotal, tId = null, tRun = false;
    function renderTimer() {
      const m = String(Math.floor(tRem / 60)).padStart(2, '0');
      const s = String(tRem % 60).padStart(2, '0');
      document.getElementById('timer-display').textContent = `${m}:${s}`;
    }
    window.setTimerPreset = (mins) => { clearInterval(tId); tRun = false; tTotal = parseInt(mins, 10) * 60; tRem = tTotal; renderTimer(); document.getElementById('timer-toggle-btn').textContent = '開始'; };
    window.toggleTimer = () => {
      if (tRun) { clearInterval(tId); tRun = false; document.getElementById('timer-toggle-btn').textContent = '開始'; }
      else {
        if (tRem <= 0) tRem = tTotal;
        tRun = true; document.getElementById('timer-toggle-btn').textContent = '停止';
        tId = setInterval(() => {
          tRem--; renderTimer();
          if (tRem <= 0) { clearInterval(tId); tRun = false; document.getElementById('timer-toggle-btn').textContent = '開始'; showToast('時間になりました！', '🔔'); }
        }, 1000);
      }
    };
    window.resetTimer = () => { clearInterval(tId); tRun = false; tRem = tTotal; renderTimer(); document.getElementById('timer-toggle-btn').textContent = '開始'; };

    // モーダル
    window.openRoomModal = () => { document.getElementById('modal-room-input').value = roomId; document.getElementById('room-modal').classList.remove('hidden'); };
    window.closeRoomModal = () => document.getElementById('room-modal').classList.add('hidden');
    window.applyRoomCode = () => { const v = document.getElementById('modal-room-input').value.trim(); if (v) connectFirestoreRoom(v); window.closeRoomModal(); };

    window.confirmResetAll = () => document.getElementById('reset-modal').classList.remove('hidden');
    window.closeResetModal = () => document.getElementById('reset-modal').classList.add('hidden');
    window.executeResetAll = () => { sessionData = createDefaultData(); syncUI(); persistChange(sessionData); window.closeResetModal(); showToast('すべてリセットしました', '🗑️'); };

    function escapeHtml(s) { return String(s).replace(/[&<>"']/g, m => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[m])); }
    let toastTid = null;
    function showToast(msg, icon = '✅') {
      const el = document.getElementById('toast');
      document.getElementById('toast-msg').textContent = msg;
      document.getElementById('toast-icon').textContent = icon;
      el.classList.remove('hidden');
      clearTimeout(toastTid);
      toastTid = setTimeout(() => el.classList.add('hidden'), 2600);
    }

    window.onload = () => {
      renderTimer();
      initSync();
      resizeVisualizer();
      drawVisualizer();
    };
  </script>
</body>
</html>
