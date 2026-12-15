<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CutCraft Web Studio — Pro CapCut-Style Video Editor</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Space+Grotesk:wght@700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Space Grotesk', 'sans-serif'],
          },
          colors: {
            brand: {
              indigo: '#4F46E5',
              teal: '#0D9488',
              coral: '#F43F5E',
              amber: '#F59E0B',
            }
          }
        }
      }
    };
  </script>
  <style>
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #F1F5F9; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb { background: #CBD5E1; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #94A3B8; }

    .canvas-stage-bg {
      background-color: #F8FAFC;
      background-image:
        linear-gradient(45deg, #E2E8F0 25%, transparent 25%),
        linear-gradient(-45deg, #E2E8F0 25%, transparent 25%),
        linear-gradient(45deg, transparent 75%, #E2E8F0 75%),
        linear-gradient(-45deg, transparent 75%, #E2E8F0 75%);
      background-size: 20px 20px;
      background-position: 0 0, 0 10px, 10px -10px, -10px 0px;
    }

    input[type="range"] { accent-color: #4F46E5; }

    @keyframes teleprompterScroll {
      0% { transform: translateY(35%); }
      100% { transform: translateY(-100%); }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased selection:bg-indigo-100 selection:text-indigo-700 overflow-x-hidden flex flex-col min-h-screen lg:h-screen lg:overflow-hidden">

  <!-- ===================================================================== -->
  <!-- TOP STUDIO HEADER & CROSS-PLATFORM ECOSYSTEM BAR                      -->
  <!-- ===================================================================== -->
  <header class="bg-white border-b border-slate-200 px-3 sm:px-4 py-2 flex flex-wrap items-center justify-between gap-2 shadow-xs z-30 shrink-0">
    <!-- Left: Brand, Project Name & Cloud Sync Badge -->
    <div class="flex items-center gap-2.5 flex-wrap">
      <div class="flex items-center gap-2 select-none">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-tr from-indigo-600 via-teal-500 to-amber-400 flex items-center justify-center text-white shadow-md shadow-indigo-200">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </div>
        <div>
          <span class="font-display font-bold text-base sm:text-lg tracking-tight bg-gradient-to-r from-indigo-600 to-teal-600 bg-clip-text text-transparent">CutCraft</span>
          <span class="ml-1 text-[10px] font-extrabold uppercase tracking-wider px-1.5 py-0.5 rounded-md bg-gradient-to-r from-amber-200 to-amber-100 text-amber-800">Studio</span>
        </div>
      </div>

      <!-- Editable Project Name -->
      <div class="flex items-center bg-slate-100 hover:bg-slate-200/70 focus-within:bg-white focus-within:ring-2 focus-within:ring-indigo-500 rounded-xl px-2.5 py-1 transition">
        <input id="projectNameInput" type="text" value="Desi_Reels_4K_Cut" aria-label="Project Name"
          class="bg-transparent text-xs font-bold text-slate-700 focus:outline-none w-28 sm:w-36 truncate" />
      </div>

      <!-- Instant Cloud Handoff Sync Pill -->
      <button id="cloudSyncBtn" title="Instant Cloud Handoff (Mobile ↔ PC Sync)"
        class="hidden md:flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 text-emerald-700 text-[11px] font-bold transition">
        <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
        <span id="cloudSyncLabel">Cloud Synced • Mobile ↔ PC</span>
      </button>
    </div>

    <!-- Center: Ecosystem & Pro Controls (Brand Vault, Mobile Remote, Proxy, Shortcuts) -->
    <div class="flex items-center gap-1.5 flex-wrap">
      <!-- Brand Asset Vault -->
      <button id="openBrandVaultBtn" title="Custom Asset Cloud (Fonts, Logos, Intros)"
        class="px-2.5 py-1.5 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200/80 text-xs font-bold flex items-center gap-1.5 transition">
        <span>☁️</span>
        <span class="hidden xl:inline">Brand Vault</span>
      </button>

      <!-- Mobile as Remote / Second Screen -->
      <button id="toggleRemoteBtn" title="Mobile as Second-Screen Remote (Jog-Wheel, Color Wheel, Mixer)"
        class="px-2.5 py-1.5 rounded-xl bg-teal-50 hover:bg-teal-100 text-teal-700 border border-teal-200/80 text-xs font-bold flex items-center gap-1.5 transition">
        <span>📱</span>
        <span class="hidden sm:inline">Phone Remote</span>
      </button>

      <!-- Proxy Editing Mode Toggle -->
      <button id="proxyModeBtn" title="Proxy Mode: Smooth 540p preview for heavy 4K clips"
        class="px-2.5 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-200 text-xs font-bold flex items-center gap-1 transition">
        <span id="proxyDot" class="w-2 h-2 rounded-full bg-slate-400"></span>
        <span>Proxy: <span id="proxyStateText">OFF</span></span>
      </button>

      <!-- Keyboard Shortcuts Cheat-Sheet -->
      <button id="openShortcutsBtn" title="Pro Keyboard Shortcuts (J-K-L, Split, Frame Step)"
        class="p-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-200 text-xs font-bold transition" aria-label="Keyboard Shortcuts">
        ⌨️
      </button>

      <!-- Undo / Redo -->
      <div class="flex items-center gap-1 ml-0.5">
        <button id="undoBtn" title="Undo (Ctrl+Z)" disabled
          class="p-1.5 rounded-xl bg-slate-100 text-slate-600 hover:bg-indigo-50 hover:text-indigo-600 disabled:opacity-40 disabled:pointer-events-none transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 10h10a8 8 0 018 8v2M3 10l6 6m-6-6l6-6" />
          </svg>
        </button>
        <button id="redoBtn" title="Redo (Ctrl+Y)" disabled
          class="p-1.5 rounded-xl bg-slate-100 text-slate-600 hover:bg-indigo-50 hover:text-indigo-600 disabled:opacity-40 disabled:pointer-events-none transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 10h-10a8 8 0 00-8 8v2M21 10l-6 6m6-6l-6-6" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Right: Status Toast & 4K Export Button -->
    <div class="flex items-center gap-2">
      <div id="statusToast" class="hidden xl:flex items-center gap-1.5 text-xs font-semibold px-3 py-1 rounded-full bg-slate-100 text-slate-700 border border-slate-200">
        <span class="w-2 h-2 rounded-full bg-indigo-500"></span>
        <span id="statusToastText">Studio Ready</span>
      </div>

      <button id="exportBtn"
        class="px-3.5 py-2 rounded-xl font-extrabold text-xs text-white bg-gradient-to-r from-indigo-600 via-teal-500 to-rose-500 hover:opacity-95 shadow-md shadow-indigo-200 active:scale-[0.98] transition flex items-center gap-1.5">
        <span>Export</span>
        <span class="px-1.5 py-0.5 text-[10px] font-black rounded-md bg-amber-300 text-slate-900">4K 60FPS</span>
      </button>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- MAIN WORKSPACE: LEFT SIDEBAR + CENTER STAGE + RIGHT PRO INSPECTOR     -->
  <!-- ===================================================================== -->
  <div class="flex-1 flex flex-col lg:flex-row min-h-0 overflow-hidden">

    <!-- 1. LEFT CREATIVE TOOLBOX SIDEBAR -->
    <aside class="w-full lg:w-80 xl:w-[360px] bg-white border-b lg:border-b-0 lg:border-r border-slate-200 flex flex-col sm:flex-row lg:flex-row shrink-0 lg:min-h-0">
      <!-- Icon Navigation Rail -->
      <nav class="flex sm:flex-col justify-around sm:justify-start gap-1 p-1.5 bg-slate-50 border-b sm:border-b-0 sm:border-r border-slate-200 shrink-0 overflow-x-auto">
        <button data-tab="media" class="tool-tab active flex flex-col items-center justify-center p-2 rounded-xl text-[10px] font-bold transition bg-indigo-600 text-white shadow-xs min-w-[54px]">
          <span class="text-base mb-0.5">🎬</span>
          <span>Media</span>
        </button>
        <button data-tab="templates" class="tool-tab flex flex-col items-center justify-center p-2 rounded-xl text-[10px] font-bold transition text-slate-600 hover:bg-slate-200/70 min-w-[54px]">
          <span class="text-base mb-0.5">⚡</span>
          <span>Templates</span>
        </button>
        <button data-tab="text" class="tool-tab flex flex-col items-center justify-center p-2 rounded-xl text-[10px] font-bold transition text-slate-600 hover:bg-slate-200/70 min-w-[54px]">
          <span class="text-base mb-0.5">🔤</span>
          <span>Text/AI</span>
        </button>
        <button data-tab="audio" class="tool-tab flex flex-col items-center justify-center p-2 rounded-xl text-[10px] font-bold transition text-slate-600 hover:bg-slate-200/70 min-w-[54px]">
          <span class="text-base mb-0.5">🎵</span>
          <span>Audio</span>
        </button>
        <button data-tab="fx" class="tool-tab flex flex-col items-center justify-center p-2 rounded-xl text-[10px] font-bold transition text-slate-600 hover:bg-slate-200/70 min-w-[54px]">
          <span class="text-base mb-0.5">✨</span>
          <span>FX & LUT</span>
        </button>
        <button data-tab="overlay" class="tool-tab flex flex-col items-center justify-center p-2 rounded-xl text-[10px] font-bold transition text-slate-600 hover:bg-slate-200/70 min-w-[54px]">
          <span class="text-base mb-0.5">🎭</span>
          <span>PiP/Mask</span>
        </button>
      </nav>

      <!-- Active Tool Panel Content -->
      <div class="flex-1 p-3.5 overflow-y-auto max-h-64 sm:max-h-72 lg:max-h-none space-y-4">

        <!-- TAB 1: MEDIA & IN-APP TELEPROMPTER CAMERA -->
        <div id="panel-media" class="tab-panel space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-extrabold text-slate-800">Media &amp; Teleprompter</h2>
            <button id="openTeleprompterBtn" class="px-2.5 py-1 rounded-lg bg-rose-600 hover:bg-rose-700 text-white text-[11px] font-bold flex items-center gap-1 shadow-xs transition">
              <span>🎥</span><span>Rec + Script</span>
            </button>
          </div>

          <!-- Upload Dropzone -->
          <div class="grid grid-cols-2 gap-2">
            <label class="cursor-pointer group">
              <input id="mediaUploadInput" type="file" accept="video/*,image/*,audio/*" multiple class="hidden" />
              <div class="border-2 border-dashed border-indigo-200 group-hover:border-indigo-500 bg-indigo-50/40 group-hover:bg-indigo-50 rounded-2xl p-3 text-center transition h-full flex flex-col justify-center">
                <span class="text-xl mb-1">📁</span>
                <p class="text-[11px] font-extrabold text-slate-700">Main Track Upload</p>
                <p class="text-[10px] text-slate-500">Video / Photo / MP3</p>
              </div>
            </label>

            <label class="cursor-pointer group">
              <input id="pipUploadInput" type="file" accept="video/*,image/*" class="hidden" />
              <div class="border-2 border-dashed border-teal-200 group-hover:border-teal-500 bg-teal-50/40 group-hover:bg-teal-50 rounded-2xl p-3 text-center transition h-full flex flex-col justify-center">
                <span class="text-xl mb-1">🖼️</span>
                <p class="text-[11px] font-extrabold text-slate-700">Add PiP Overlay</p>
                <p class="text-[10px] text-slate-500">Multi-Layer Screen/Cam</p>
              </div>
            </label>
          </div>

          <!-- Built-in Motion Clips -->
          <div>
            <p class="text-[11px] font-extrabold uppercase tracking-wider text-slate-400 mb-2">Studio Motion Clips (Click to Add)</p>
            <div class="space-y-2">
              <button data-sample="sunset-wave" class="add-sample-btn w-full flex items-center gap-2.5 p-2 rounded-xl border border-slate-200 hover:border-rose-400 hover:bg-rose-50/40 transition text-left">
                <div class="w-11 h-9 rounded-lg bg-gradient-to-br from-amber-400 via-rose-500 to-indigo-600 shrink-0 flex items-center justify-center text-white font-bold text-[11px]">4.5s</div>
                <div class="min-w-0 flex-1">
                  <p class="text-xs font-bold text-slate-800 truncate">Sunset Kinetic Waves</p>
                  <p class="text-[10px] text-slate-500">Smooth gradient &amp; bokeh orbs</p>
                </div>
                <span class="text-[11px] font-extrabold text-indigo-600 bg-indigo-50 px-2 py-1 rounded-lg">+ Main</span>
              </button>

              <button data-sample="cyber-grid" class="add-sample-btn w-full flex items-center gap-2.5 p-2 rounded-xl border border-slate-200 hover:border-teal-400 hover:bg-teal-50/40 transition text-left">
                <div class="w-11 h-9 rounded-lg bg-gradient-to-br from-teal-400 via-cyan-500 to-indigo-600 shrink-0 flex items-center justify-center text-white font-bold text-[11px]">4.5s</div>
                <div class="min-w-0 flex-1">
                  <p class="text-xs font-bold text-slate-800 truncate">Neo-Mint Pulse Grid</p>
                  <p class="text-[10px] text-slate-500">Tech &amp; gaming motion loop</p>
                </div>
                <span class="text-[11px] font-extrabold text-indigo-600 bg-indigo-50 px-2 py-1 rounded-lg">+ Main</span>
              </button>

              <button data-sample="desi-gold" class="add-sample-btn w-full flex items-center gap-2.5 p-2 rounded-xl border border-slate-200 hover:border-amber-400 hover:bg-amber-50/40 transition text-left">
                <div class="w-11 h-9 rounded-lg bg-gradient-to-br from-amber-300 via-orange-500 to-rose-600 shrink-0 flex items-center justify-center text-white font-bold text-[11px]">4.0s</div>
                <div class="min-w-0 flex-1">
                  <p class="text-xs font-bold text-slate-800 truncate">Festive Gold Sparkle</p>
                  <p class="text-[10px] text-slate-500">Celebration bokeh particles</p>
                </div>
                <span class="text-[11px] font-extrabold text-indigo-600 bg-indigo-50 px-2 py-1 rounded-lg">+ Main</span>
              </button>

              <button data-sample="greenscreen-demo" class="add-pip-sample-btn w-full flex items-center gap-2.5 p-2 rounded-xl border border-emerald-200 bg-emerald-50/30 hover:border-emerald-500 transition text-left">
                <div class="w-11 h-9 rounded-lg bg-emerald-500 shrink-0 flex items-center justify-center text-white font-extrabold text-[10px]">CHROMA</div>
                <div class="min-w-0 flex-1">
                  <p class="text-xs font-bold text-slate-800 truncate">Green Screen Subscribe PiP</p>
                  <p class="text-[10px] text-slate-500">Test Chroma Key BG removal</p>
                </div>
                <span class="text-[11px] font-extrabold text-emerald-700 bg-emerald-100 px-2 py-1 rounded-lg">+ PiP</span>
              </button>
            </div>
          </div>

          <!-- Uploaded Bin -->
          <div id="uploadedBinSection" class="hidden space-y-1.5">
            <p class="text-[11px] font-extrabold uppercase tracking-wider text-slate-400">Your Uploaded Assets</p>
            <div id="uploadedMediaList" class="space-y-1.5"></div>
          </div>
        </div>

        <!-- TAB 2: READY-MADE REELS / SHORTS TEMPLATES -->
        <div id="panel-templates" class="tab-panel hidden space-y-3.5">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-extrabold text-slate-800">Trending Reels Templates</h2>
            <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-amber-100 text-amber-800">1-Click Auto Edit</span>
          </div>
          <p class="text-[11px] text-slate-500">Apply a complete timeline with synced transitions, beat drops, LUTs, and animated titles.</p>

          <div class="grid grid-cols-1 gap-2.5">
            <button data-template="beat-drop" class="apply-template-btn p-3 rounded-2xl border border-slate-200 hover:border-indigo-500 bg-gradient-to-r from-indigo-50/70 to-rose-50/70 text-left transition group">
              <div class="flex items-center justify-between mb-1">
                <span class="text-xs font-extrabold text-slate-900 group-hover:text-indigo-600">🔥 Viral Beat Drop (9:16)</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded-md bg-indigo-600 text-white">Apply</span>
              </div>
              <p class="text-[11px] text-slate-600">Fast Whip-Pan cuts, Glitch pulse FX, 132 BPM Hyper-Arp &amp; bold hook text.</p>
            </button>

            <button data-template="travel-vlog" class="apply-template-btn p-3 rounded-2xl border border-slate-200 hover:border-teal-500 bg-gradient-to-r from-teal-50/70 to-amber-50/70 text-left transition group">
              <div class="flex items-center justify-between mb-1">
                <span class="text-xs font-extrabold text-slate-900 group-hover:text-teal-600">✈️ Aesthetic Travel Vlog</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded-md bg-teal-600 text-white">Apply</span>
              </div>
              <p class="text-[11px] text-slate-600">Smooth Dissolve transitions, Teal &amp; Orange LUT, Chill Lo-Fi chords &amp; clean badges.</p>
            </button>

            <button data-template="desi-promo" class="apply-template-btn p-3 rounded-2xl border border-slate-200 hover:border-amber-500 bg-gradient-to-r from-amber-50/80 to-rose-50/80 text-left transition group">
              <div class="flex items-center justify-between mb-1">
                <span class="text-xs font-extrabold text-slate-900 group-hover:text-amber-700">🎉 Desi Festive Promo</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded-md bg-amber-500 text-white">Apply</span>
              </div>
              <p class="text-[11px] text-slate-600">Desi Gold LUT, Hinglish auto-captions, Flash transitions &amp; upbeat bounce music.</p>
            </button>

            <button data-template="gaming-montage" class="apply-template-btn p-3 rounded-2xl border border-slate-200 hover:border-purple-500 bg-gradient-to-r from-slate-100 to-indigo-50 text-left transition group">
              <div class="flex items-center justify-between mb-1">
                <span class="text-xs font-extrabold text-slate-900 group-hover:text-purple-600">🎮 Pro Gaming Montage (16:9)</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded-md bg-purple-600 text-white">Apply</span>
              </div>
              <p class="text-[11px] text-slate-600">Zoom Blur cuts, Hero Moment speed ramp, Neon Glow FX &amp; Subscribe sticker.</p>
            </button>
          </div>
        </div>

        <!-- TAB 3: TEXT, AI AUTO-CAPTIONS & TEXT-TO-SPEECH (TTS) -->
        <div id="panel-text" class="tab-panel hidden space-y-3.5">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-extrabold text-slate-800">Text, AI Captions &amp; TTS</h2>
            <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-indigo-100 text-indigo-700">AI Powered</span>
          </div>

          <!-- Text Style Presets -->
          <div class="grid grid-cols-2 gap-2">
            <button data-preset="title" class="add-text-preset p-2.5 rounded-xl border border-slate-200 hover:border-indigo-500 bg-white text-center transition">
              <span class="block font-display font-bold text-sm text-slate-900">HERO TITLE</span>
              <span class="text-[10px] text-slate-500">Bold Header</span>
            </button>
            <button data-preset="subtitle" class="add-text-preset p-2.5 rounded-xl border border-slate-200 hover:border-teal-500 bg-white text-center transition">
              <span class="block font-bold text-xs px-2 py-0.5 rounded-full bg-indigo-600 text-white mx-auto w-fit">Pill Caption</span>
              <span class="text-[10px] text-slate-500 mt-0.5 block">Rounded Badge</span>
            </button>
            <button data-preset="neon" class="add-text-preset p-2.5 rounded-xl border border-slate-200 hover:border-rose-500 bg-white text-center transition">
              <span class="block font-extrabold text-xs text-rose-500">NEON GLOW</span>
              <span class="text-[10px] text-slate-500">Vibrant Pop</span>
            </button>
            <button data-preset="brand" class="add-text-preset p-2.5 rounded-xl border border-slate-200 hover:border-amber-500 bg-white text-center transition">
              <span class="block font-black text-xs text-amber-600">BRAND FONT</span>
              <span class="text-[10px] text-slate-500">From Brand Vault</span>
            </button>
          </div>

          <!-- AI Auto-Captions (Hinglish & English) -->
          <div class="p-3 rounded-2xl bg-gradient-to-br from-indigo-50 to-teal-50 border border-indigo-200/80 space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold text-indigo-900">🪄 AI Auto-Captions</span>
              <select id="captionLangSelect" class="text-[11px] font-bold bg-white border border-indigo-200 rounded-lg px-2 py-0.5 text-indigo-700">
                <option value="hinglish">Hinglish (Trending)</option>
                <option value="english">English (Pro)</option>
              </select>
            </div>
            <p class="text-[10px] text-slate-600">Auto-generates timed karaoke subtitle clips across your timeline.</p>
            <button id="generateAutoCaptionsBtn" class="w-full py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-xs shadow-xs transition">
              Generate Timed Captions on Timeline
            </button>
          </div>

          <!-- Text-to-Speech (AI Voiceover) -->
          <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200 space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold text-slate-800">🗣️ AI Text-to-Speech (TTS)</span>
              <select id="ttsVoicePreset" class="text-[11px] font-bold bg-white border border-slate-200 rounded-lg px-2 py-0.5 text-slate-700">
                <option value="energetic">Creator Hype (Fast)</option>
                <option value="narrator">Deep Narrator</option>
                <option value="friendly">Warm &amp; Friendly</option>
              </select>
            </div>
            <textarea id="ttsScriptInput" rows="2" placeholder="Type Hinglish or English script to speak..."
              class="w-full p-2 text-xs bg-white border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-teal-500">Swagat hai dosto! Aaj hum banayenge ek next-level 4K video edit.</textarea>
            <div class="flex gap-2">
              <button id="previewTtsBtn" class="flex-1 py-1.5 rounded-xl bg-white border border-slate-200 hover:bg-slate-100 text-xs font-bold text-slate-700 transition">
                🔊 Preview Voice
              </button>
              <button id="addTtsToTimelineBtn" class="flex-1 py-1.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold transition">
                + Add to Audio Track
              </button>
            </div>
          </div>
        </div>

        <!-- TAB 4: AUDIO, SFX LIBRARY & AI NOISE REDUCTION -->
        <div id="panel-audio" class="tab-panel hidden space-y-3.5">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-extrabold text-slate-800">Audio, SFX &amp; Clean Voice</h2>
            <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-rose-100 text-rose-700">Royalty-Free</span>
          </div>

          <!-- AI Noise Reduction & Audio Enhance Card -->
          <div class="p-3 rounded-2xl bg-emerald-50/70 border border-emerald-200 flex items-center justify-between">
            <div>
              <p class="text-xs font-extrabold text-emerald-900">🎙️ AI Noise Reduction</p>
              <p class="text-[10px] text-emerald-700">Removes background hum &amp; wind noise</p>
            </div>
            <label class="relative inline-flex items-center cursor-pointer">
              <input id="noiseReductionToggle" type="checkbox" class="sr-only peer" checked />
              <div class="w-10 h-5 bg-slate-300 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:bg-emerald-600 after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-4 after:w-4 after:transition-all"></div>
            </label>
          </div>

          <!-- Built-in Music Loops -->
          <div class="space-y-1.5">
            <p class="text-[11px] font-extrabold uppercase tracking-wider text-slate-400">Trending Music Loops</p>
            <button data-beat="chill-lofi" class="add-beat-btn w-full flex items-center justify-between p-2.5 rounded-xl border border-slate-200 hover:border-teal-500 hover:bg-teal-50/40 transition text-left">
              <div class="flex items-center gap-2">
                <span class="w-7 h-7 rounded-lg bg-teal-100 text-teal-600 flex items-center justify-center text-sm">🎹</span>
                <div>
                  <p class="text-xs font-bold text-slate-800">Sunny Lo-Fi Chords</p>
                  <p class="text-[10px] text-slate-500">95 BPM • Aesthetic Vlog</p>
                </div>
              </div>
              <span class="text-[11px] font-bold text-teal-700 bg-teal-50 px-2 py-1 rounded-lg">+ Add</span>
            </button>

            <button data-beat="upbeat-pop" class="add-beat-btn w-full flex items-center justify-between p-2.5 rounded-xl border border-slate-200 hover:border-indigo-500 hover:bg-indigo-50/40 transition text-left">
              <div class="flex items-center gap-2">
                <span class="w-7 h-7 rounded-lg bg-indigo-100 text-indigo-600 flex items-center justify-center text-sm">⚡</span>
                <div>
                  <p class="text-xs font-bold text-slate-800">Upbeat Creator Bounce</p>
                  <p class="text-[10px] text-slate-500">120 BPM • Commercial &amp; Tech</p>
                </div>
              </div>
              <span class="text-[11px] font-bold text-indigo-700 bg-indigo-50 px-2 py-1 rounded-lg">+ Add</span>
            </button>

            <button data-beat="cyber-pulse" class="add-beat-btn w-full flex items-center justify-between p-2.5 rounded-xl border border-slate-200 hover:border-rose-500 hover:bg-rose-50/40 transition text-left">
              <div class="flex items-center gap-2">
                <span class="w-7 h-7 rounded-lg bg-rose-100 text-rose-600 flex items-center justify-center text-sm">🔥</span>
                <div>
                  <p class="text-xs font-bold text-slate-800">Neon Hyper-Arp Drop</p>
                  <p class="text-[10px] text-slate-500">132 BPM • Reels &amp; Gaming</p>
                </div>
              </div>
              <span class="text-[11px] font-bold text-rose-700 bg-rose-50 px-2 py-1 rounded-lg">+ Add</span>
            </button>
          </div>

          <!-- Funny & Trending Sound Effects (SFX Pads) -->
          <div class="space-y-1.5">
            <p class="text-[11px] font-extrabold uppercase tracking-wider text-slate-400">Funny &amp; Transition SFX (Click to Stamp)</p>
            <div class="grid grid-cols-3 gap-1.5">
              <button data-sfx="whoosh" class="add-sfx-btn p-2 rounded-xl border border-slate-200 hover:border-indigo-500 bg-white text-center transition">
                <span class="block text-base">💨</span>
                <span class="text-[10px] font-bold text-slate-700">Whoosh</span>
              </button>
              <button data-sfx="pop" class="add-sfx-btn p-2 rounded-xl border border-slate-200 hover:border-teal-500 bg-white text-center transition">
                <span class="block text-base">🫧</span>
                <span class="text-[10px] font-bold text-slate-700">Bubble Pop</span>
              </button>
              <button data-sfx="airhorn" class="add-sfx-btn p-2 rounded-xl border border-slate-200 hover:border-rose-500 bg-white text-center transition">
                <span class="block text-base">📯</span>
                <span class="text-[10px] font-bold text-slate-700">Airhorn</span>
              </button>
              <button data-sfx="bassdrop" class="add-sfx-btn p-2 rounded-xl border border-slate-200 hover:border-purple-500 bg-white text-center transition">
                <span class="block text-base">💥</span>
                <span class="text-[10px] font-bold text-slate-700">Bass Boom</span>
              </button>
              <button data-sfx="ding" class="add-sfx-btn p-2 rounded-xl border border-slate-200 hover:border-amber-500 bg-white text-center transition">
                <span class="block text-base">🔔</span>
                <span class="text-[10px] font-bold text-slate-700">Correct Ding</span>
              </button>
              <button data-sfx="boing" class="add-sfx-btn p-2 rounded-xl border border-slate-200 hover:border-orange-500 bg-white text-center transition">
                <span class="block text-base">🤪</span>
                <span class="text-[10px] font-bold text-slate-700">Funny Boing</span>
              </button>
            </div>
          </div>

          <!-- Master Volume -->
          <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200">
            <div class="flex justify-between text-xs font-bold text-slate-700 mb-1">
              <span>Master Output Gain</span>
              <span id="masterVolumeVal" class="font-mono text-indigo-600">80%</span>
            </div>
            <input id="masterVolumeSlider" type="range" min="0" max="100" value="80" class="w-full" />
          </div>
        </div>

        <!-- TAB 5: EFFECTS, TRANSITIONS & CINEMATIC LUT COLOR GRADING -->
        <div id="panel-fx" class="tab-panel hidden space-y-3.5">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-extrabold text-slate-800">Effects, Transitions &amp; LUTs</h2>
            <button id="resetFiltersBtn" class="text-[11px] font-bold text-rose-600 hover:underline">Reset</button>
          </div>

          <!-- Clip Transition Selector -->
          <div class="p-3 rounded-2xl bg-indigo-50/50 border border-indigo-200/80 space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold text-indigo-900">🔀 Clip Transition</span>
              <span id="transitionTargetLabel" class="text-[10px] font-bold text-indigo-600">Select a Video Clip</span>
            </div>
            <div class="grid grid-cols-3 gap-1.5">
              <button data-trans="none" class="trans-btn py-1.5 px-2 rounded-lg text-[11px] font-bold bg-white border border-slate-200 hover:border-indigo-500">None</button>
              <button data-trans="dissolve" class="trans-btn py-1.5 px-2 rounded-lg text-[11px] font-bold bg-white border border-slate-200 hover:border-indigo-500">Dissolve</button>
              <button data-trans="whip" class="trans-btn py-1.5 px-2 rounded-lg text-[11px] font-bold bg-white border border-slate-200 hover:border-indigo-500">Whip Pan</button>
              <button data-trans="zoom" class="trans-btn py-1.5 px-2 rounded-lg text-[11px] font-bold bg-white border border-slate-200 hover:border-indigo-500">Zoom Blur</button>
              <button data-trans="flash" class="trans-btn py-1.5 px-2 rounded-lg text-[11px] font-bold bg-white border border-slate-200 hover:border-indigo-500">White Flash</button>
              <button data-trans="glitch" class="trans-btn py-1.5 px-2 rounded-lg text-[11px] font-bold bg-white border border-slate-200 hover:border-indigo-500">Glitch Cut</button>
            </div>
          </div>

          <!-- Visual FX Overlay Toggle -->
          <div>
            <p class="text-[11px] font-extrabold uppercase tracking-wider text-slate-400 mb-1.5">Trending Visual FX</p>
            <div class="grid grid-cols-3 gap-1.5">
              <button data-vfx="none" class="vfx-btn active py-2 px-2 rounded-xl border-2 border-indigo-600 bg-indigo-50/50 text-[11px] font-bold text-indigo-700">Clean</button>
              <button data-vfx="glitch" class="vfx-btn py-2 px-2 rounded-xl border border-slate-200 hover:border-rose-400 text-[11px] font-bold text-slate-700">RGB Glitch</button>
              <button data-vfx="vhs" class="vfx-btn py-2 px-2 rounded-xl border border-slate-200 hover:border-amber-400 text-[11px] font-bold text-slate-700">Retro VHS</button>
              <button data-vfx="shake" class="vfx-btn py-2 px-2 rounded-xl border border-slate-200 hover:border-teal-400 text-[11px] font-bold text-slate-700">Camera Shake</button>
              <button data-vfx="vignette" class="vfx-btn py-2 px-2 rounded-xl border border-slate-200 hover:border-slate-500 text-[11px] font-bold text-slate-700">Cinema Vignette</button>
              <button data-vfx="flare" class="vfx-btn py-2 px-2 rounded-xl border border-slate-200 hover:border-amber-400 text-[11px] font-bold text-slate-700">Lens Flare</button>
            </div>
          </div>

          <!-- Cinematic LUTs -->
          <div>
            <p class="text-[11px] font-extrabold uppercase tracking-wider text-slate-400 mb-1.5">Cinematic Color LUTs</p>
            <div class="grid grid-cols-2 gap-1.5">
              <button data-filter="normal" class="filter-preset-btn active p-2 rounded-xl border-2 border-indigo-600 bg-indigo-50/40 text-left">
                <div class="h-4 rounded bg-gradient-to-r from-indigo-400 via-teal-400 to-amber-300 mb-1"></div>
                <span class="text-[11px] font-bold text-slate-800">Rec.709 Natural</span>
              </button>
              <button data-filter="teal-orange" class="filter-preset-btn p-2 rounded-xl border border-slate-200 hover:border-teal-500 text-left">
                <div class="h-4 rounded bg-gradient-to-r from-teal-600 via-cyan-400 to-orange-500 mb-1"></div>
                <span class="text-[11px] font-bold text-slate-800">Teal &amp; Orange LUT</span>
              </button>
              <button data-filter="desi-gold" class="filter-preset-btn p-2 rounded-xl border border-slate-200 hover:border-amber-500 text-left">
                <div class="h-4 rounded bg-gradient-to-r from-amber-500 via-yellow-400 to-rose-500 mb-1"></div>
                <span class="text-[11px] font-bold text-slate-800">Desi Warm Gold</span>
              </button>
              <button data-filter="vintage" class="filter-preset-btn p-2 rounded-xl border border-slate-200 hover:border-amber-600 text-left">
                <div class="h-4 rounded bg-gradient-to-r from-amber-700 via-orange-300 to-stone-400 sepia mb-1"></div>
                <span class="text-[11px] font-bold text-slate-800">Kodak Film 35mm</span>
              </button>
              <button data-filter="vivid" class="filter-preset-btn p-2 rounded-xl border border-slate-200 hover:border-rose-500 text-left">
                <div class="h-4 rounded bg-gradient-to-r from-rose-500 via-amber-400 to-emerald-400 mb-1"></div>
                <span class="text-[11px] font-bold text-slate-800">Vivid Reels Pop</span>
              </button>
              <button data-filter="bw" class="filter-preset-btn p-2 rounded-xl border border-slate-200 hover:border-slate-500 text-left">
                <div class="h-4 rounded bg-gradient-to-r from-slate-900 via-slate-500 to-slate-200 mb-1"></div>
                <span class="text-[11px] font-bold text-slate-800">Noir Contrast B&amp;W</span>
              </button>
            </div>
          </div>

          <!-- Fine Color Sliders -->
          <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200 space-y-2.5">
            <div>
              <div class="flex justify-between text-[11px] font-bold text-slate-600"><span>Brightness</span><span id="brightnessVal">100%</span></div>
              <input id="brightnessSlider" type="range" min="50" max="150" value="100" class="w-full" />
            </div>
            <div>
              <div class="flex justify-between text-[11px] font-bold text-slate-600"><span>Contrast</span><span id="contrastVal">100%</span></div>
              <input id="contrastSlider" type="range" min="50" max="160" value="100" class="w-full" />
            </div>
            <div>
              <div class="flex justify-between text-[11px] font-bold text-slate-600"><span>Saturation</span><span id="saturationVal">100%</span></div>
              <input id="saturationSlider" type="range" min="0" max="200" value="100" class="w-full" />
            </div>
          </div>
        </div>

        <!-- TAB 6: STICKERS, MASKING, CHROMA KEY & STABILIZATION -->
        <div id="panel-overlay" class="tab-panel hidden space-y-3.5">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-extrabold text-slate-800">Stickers, Mask &amp; Cutout</h2>
            <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-teal-100 text-teal-800">Pro Layer FX</span>
          </div>

          <!-- Stickers Grid -->
          <div class="grid grid-cols-3 gap-2">
            <button data-sticker="subscribe" class="add-sticker-btn p-2 rounded-xl border border-slate-200 hover:border-rose-500 bg-white flex flex-col items-center gap-1 transition">
              <span class="px-2 py-0.5 rounded-full bg-rose-600 text-white font-extrabold text-[9px]">🔔 SUB</span>
              <span class="text-[10px] text-slate-500">Subscribe</span>
            </button>
            <button data-sticker="like" class="add-sticker-btn p-2 rounded-xl border border-slate-200 hover:border-indigo-500 bg-white flex flex-col items-center gap-1 transition">
              <span class="px-2 py-0.5 rounded-full bg-indigo-600 text-white font-extrabold text-[9px]">👍 LIKE</span>
              <span class="text-[10px] text-slate-500">Like Pill</span>
            </button>
            <button data-sticker="fire" class="add-sticker-btn p-2 rounded-xl border border-slate-200 hover:border-amber-500 bg-white flex flex-col items-center gap-1 transition">
              <span class="text-xl leading-none">🔥</span>
              <span class="text-[10px] text-slate-500">Fire</span>
            </button>
            <button data-sticker="star" class="add-sticker-btn p-2 rounded-xl border border-slate-200 hover:border-amber-500 bg-white flex flex-col items-center gap-1 transition">
              <span class="text-xl leading-none">⭐</span>
              <span class="text-[10px] text-slate-500">Star</span>
            </button>
            <button data-sticker="arrow" class="add-sticker-btn p-2 rounded-xl border border-slate-200 hover:border-teal-500 bg-white flex flex-col items-center gap-1 transition">
              <span class="text-xl leading-none">➡️</span>
              <span class="text-[10px] text-slate-500">Pointer</span>
            </button>
            <button data-sticker="100" class="add-sticker-btn p-2 rounded-xl border border-slate-200 hover:border-rose-500 bg-white flex flex-col items-center gap-1 transition">
              <span class="text-xl leading-none">💯</span>
              <span class="text-[10px] text-slate-500">100%</span>
            </button>
          </div>

          <!-- Shape Masking Tool (Applies to Selected Video or PiP Clip) -->
          <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200 space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold text-slate-800">⭕ Shape Masking</span>
              <span id="maskTargetBadge" class="text-[10px] font-bold text-indigo-600">Select Video / PiP</span>
            </div>
            <div class="grid grid-cols-5 gap-1">
              <button data-mask="none" class="mask-btn py-1.5 rounded-lg bg-white border border-slate-200 text-[10px] font-bold">None</button>
              <button data-mask="circle" class="mask-btn py-1.5 rounded-lg bg-white border border-slate-200 text-[10px] font-bold">Circle</button>
              <button data-mask="heart" class="mask-btn py-1.5 rounded-lg bg-white border border-slate-200 text-[10px] font-bold">Heart</button>
              <button data-mask="star" class="mask-btn py-1.5 rounded-lg bg-white border border-slate-200 text-[10px] font-bold">Star</button>
              <button data-mask="split" class="mask-btn py-1.5 rounded-lg bg-white border border-slate-200 text-[10px] font-bold">Split</button>
            </div>
          </div>

          <!-- Chroma Key (Green Screen Remover) -->
          <div class="p-3 rounded-2xl bg-emerald-50/70 border border-emerald-200 space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold text-emerald-900">🟩 Chroma Key / Cutout</span>
              <input id="chromaKeyToggle" type="checkbox" class="w-4 h-4 rounded text-emerald-600" />
            </div>
            <div class="flex items-center gap-2">
              <label class="text-[11px] font-semibold text-emerald-800">Key Color:</label>
              <input id="chromaColorInput" type="color" value="#10B981" class="w-7 h-7 rounded border border-emerald-300 cursor-pointer" />
              <div class="flex-1">
                <div class="flex justify-between text-[10px] font-bold text-emerald-800">
                  <span>Tolerance</span>
                  <span id="chromaTolVal">85</span>
                </div>
                <input id="chromaTolSlider" type="range" min="20" max="180" value="85" class="w-full" />
              </div>
            </div>
          </div>

          <!-- Video Stabilization -->
          <div class="p-3 rounded-2xl bg-indigo-50/70 border border-indigo-200 flex items-center justify-between">
            <div>
              <p class="text-xs font-extrabold text-indigo-900">📐 AI Video Stabilization</p>
              <p class="text-[10px] text-indigo-700">Smooths shaky handheld footage</p>
            </div>
            <input id="stabilizeToggle" type="checkbox" class="w-4 h-4 rounded text-indigo-600" />
          </div>
        </div>

      </div>
    </aside>

    <!-- 2. CENTER INTERACTIVE PREVIEW CANVAS -->
    <main class="flex-1 flex flex-col min-w-0 bg-slate-100/80 relative">
      <!-- Top Canvas Utility Bar -->
      <div class="bg-white/90 backdrop-blur border-b border-slate-200 px-3 py-1.5 flex flex-wrap items-center justify-between gap-2 z-10">
        <!-- Aspect Ratio Switcher -->
        <div class="flex items-center bg-slate-100 p-0.5 rounded-xl border border-slate-200/80">
          <button data-ratio="16:9" class="ratio-btn px-2.5 py-1 rounded-lg text-[11px] font-bold transition bg-white text-indigo-600 shadow-xs">16:9 YouTube</button>
          <button data-ratio="9:16" class="ratio-btn px-2.5 py-1 rounded-lg text-[11px] font-bold transition text-slate-600 hover:text-slate-900">9:16 Reels</button>
          <button data-ratio="1:1" class="ratio-btn px-2.5 py-1 rounded-lg text-[11px] font-bold transition text-slate-600 hover:text-slate-900">1:1 Post</button>
        </div>

        <!-- Resolution & Safe-Zone / Dual-Monitor Fullscreen -->
        <div class="flex items-center gap-1.5">
          <span id="canvasDimLabel" class="hidden sm:inline font-mono text-[11px] font-bold text-slate-500 bg-slate-100 px-2 py-1 rounded-lg">1280 × 720</span>
          <button id="safeZoneBtn" title="Toggle Reels/Shorts Safe-Zone Guides"
            class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] font-bold transition">
            ⊞ Safe-Zone
          </button>
          <button id="fullscreenPreviewBtn" title="Dual-Monitor / Fullscreen Cinema Preview"
            class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-indigo-50 hover:text-indigo-600 text-slate-700 text-[11px] font-bold transition">
            ⛶ Cinema View
          </button>
        </div>
      </div>

      <!-- Canvas Viewport Stage -->
      <div id="canvasViewport" class="flex-1 canvas-stage-bg flex items-center justify-center p-3 sm:p-5 overflow-hidden relative min-h-[240px]">
        <div id="canvasWrapper" class="relative shadow-2xl shadow-slate-300/90 rounded-2xl overflow-hidden bg-slate-900 ring-1 ring-slate-900/10 flex items-center justify-center">
          <canvas id="previewCanvas" class="block cursor-grab active:cursor-grabbing"></canvas>
        </div>
      </div>

      <!-- Playback Transport Controls -->
      <div class="bg-white border-t border-slate-200 px-3 sm:px-4 py-2 flex flex-wrap items-center justify-between gap-2 shrink-0">
        <div class="flex items-center gap-1.5 font-mono text-xs font-extrabold">
          <span id="currentTimeDisplay" class="px-2.5 py-1 rounded-lg bg-indigo-50 text-indigo-700">00:00.0</span>
          <span class="text-slate-400">/</span>
          <span id="totalDurationDisplay" class="text-slate-600">00:11.0</span>
          <span id="jogSpeedBadge" class="hidden sm:inline ml-1 px-1.5 py-0.5 rounded bg-amber-100 text-amber-800 text-[10px]">1.0x</span>
        </div>

        <!-- J-K-L & Transport Controls -->
        <div class="flex items-center gap-1.5">
          <button id="skipStartBtn" title="Jump to Start (Home)" class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 transition">⏮</button>
          <button id="stepBackBtn" title="Step Back 1 Frame (Left Arrow)" class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">-1f</button>

          <button id="playPauseBtn" title="Play / Pause (Space or K)"
            class="px-5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold text-xs shadow-md shadow-indigo-200 flex items-center gap-1.5 transition active:scale-95">
            <span id="playIcon">▶</span>
            <span id="pauseIcon" class="hidden">⏸</span>
            <span id="playPauseLabel">Play</span>
          </button>

          <button id="stepFwdBtn" title="Step Forward 1 Frame (Right Arrow)" class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">+1f</button>
        </div>

        <!-- Fit View -->
        <button id="zoomFitBtn" class="px-2.5 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">
          <span id="zoomFitLabel">Fit 100%</span>
        </button>
      </div>
    </main>

    <!-- 3. RIGHT PRO INSPECTOR (KEYFRAMES, CURVE SPEED, TRANSFORM & TEXT) -->
    <aside class="w-full lg:w-72 xl:w-80 bg-white border-t lg:border-t-0 lg:border-l border-slate-200 p-3.5 overflow-y-auto shrink-0 space-y-3.5 max-h-64 lg:max-h-none">
      <div class="flex items-center justify-between border-b border-slate-100 pb-2">
        <h3 class="text-xs font-extrabold uppercase tracking-wider text-slate-500">Clip Inspector &amp; Keyframes</h3>
        <span id="inspectorClipBadge" class="text-[10px] font-extrabold px-2 py-0.5 rounded-full bg-slate-100 text-slate-600">No Clip Selected</span>
      </div>

      <!-- KEYFRAME ANIMATION ENGINE -->
      <div class="p-3 rounded-2xl bg-gradient-to-br from-indigo-50/80 to-purple-50/60 border border-indigo-200/80 space-y-2.5">
        <div class="flex items-center justify-between">
          <span class="text-xs font-extrabold text-indigo-900">◆ Keyframe Animation</span>
          <button id="addKeyframeBtn" disabled
            class="px-2.5 py-1 rounded-lg bg-indigo-600 hover:bg-indigo-700 disabled:opacity-40 text-white text-[11px] font-extrabold shadow-xs transition">
            + ◆ Add Keyframe
          </button>
        </div>
        <p class="text-[10px] text-slate-600">Move playhead inside a clip, add a keyframe, then adjust Scale, Rotation, or Opacity for smooth motion.</p>

        <!-- Transform Sliders (Interpolated via Keyframes if present) -->
        <div class="grid grid-cols-2 gap-2">
          <div>
            <div class="flex justify-between text-[10px] font-bold text-slate-600"><span>Scale</span><span id="inspScaleVal">100%</span></div>
            <input id="inspScaleSlider" type="range" min="20" max="220" value="100" disabled class="w-full disabled:opacity-40" />
          </div>
          <div>
            <div class="flex justify-between text-[10px] font-bold text-slate-600"><span>Opacity</span><span id="inspOpacityVal">100%</span></div>
            <input id="inspOpacitySlider" type="range" min="0" max="100" value="100" disabled class="w-full disabled:opacity-40" />
          </div>
          <div>
            <div class="flex justify-between text-[10px] font-bold text-slate-600"><span>Rotate</span><span id="inspRotateVal">0°</span></div>
            <input id="inspRotateSlider" type="range" min="-180" max="180" value="0" disabled class="w-full disabled:opacity-40" />
          </div>
          <div class="flex items-end">
            <button id="clearKeyframesBtn" disabled class="w-full py-1 rounded-lg bg-white border border-slate-200 hover:border-rose-400 text-[10px] font-bold text-rose-600 disabled:opacity-40">
              Clear ◆ (<span id="keyframeCountLabel">0</span>)
            </button>
          </div>
        </div>
      </div>

      <!-- SPEED CONTROL: NORMAL + CURVE SPEED RAMPS -->
      <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200 space-y-2.5">
        <div class="flex items-center justify-between">
          <span class="text-xs font-extrabold text-slate-800">⏱️ Speed &amp; Curve Ramp</span>
          <span id="inspSpeedVal" class="font-mono text-xs font-extrabold text-teal-600">1.0x</span>
        </div>

        <div>
          <label class="text-[10px] font-bold text-slate-500 block mb-0.5">Normal Speed (0.2x Slow-Mo – 4.0x Fast)</label>
          <input id="inspSpeedSlider" type="range" min="0.2" max="4.0" step="0.1" value="1.0" disabled class="w-full disabled:opacity-40" />
        </div>

        <div>
          <span class="text-[10px] font-bold text-slate-500 block mb-1">Curve Speed Ramp Presets</span>
          <div class="grid grid-cols-2 gap-1.5">
            <button data-ramp="none" class="speed-ramp-btn py-1 px-2 rounded-lg bg-white border border-slate-200 text-[10px] font-bold hover:border-teal-500">Linear (Flat)</button>
            <button data-ramp="montage" class="speed-ramp-btn py-1 px-2 rounded-lg bg-white border border-slate-200 text-[10px] font-bold hover:border-teal-500">📈 Montage</button>
            <button data-ramp="hero" class="speed-ramp-btn py-1 px-2 rounded-lg bg-white border border-slate-200 text-[10px] font-bold hover:border-teal-500">🦸 Hero Moment</button>
            <button data-ramp="bullet" class="speed-ramp-btn py-1 px-2 rounded-lg bg-white border border-slate-200 text-[10px] font-bold hover:border-teal-500">⚡ Bullet Time</button>
          </div>
        </div>

        <!-- Visual SVG Speed Curve Graph -->
        <div class="bg-white rounded-xl border border-slate-200 p-2">
          <svg id="speedCurveSvg" viewBox="0 0 200 48" class="w-full h-10 overflow-visible">
            <line x1="0" y1="24" x2="200" y2="24" stroke="#E2E8F0" stroke-dasharray="3 3" />
            <path id="speedCurvePath" d="M 0 24 L 200 24" fill="none" stroke="#0D9488" stroke-width="2.5" stroke-linecap="round" />
          </svg>
        </div>
      </div>

      <!-- TEXT CONTENT & STYLE EDITOR (Contextual when Text Clip Selected) -->
      <div id="textInspectorBox" class="p-3 rounded-2xl bg-amber-50/60 border border-amber-200/80 space-y-2">
        <span class="text-xs font-extrabold text-amber-900 block">✏️ Text Caption Styling</span>
        <input id="textContentInput" type="text" placeholder="Select a text clip to edit..." disabled
          class="w-full px-2.5 py-1.5 text-xs font-semibold bg-white border border-amber-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-indigo-500 disabled:opacity-50" />
        <div class="grid grid-cols-2 gap-2">
          <select id="textFontSelect" disabled class="px-2 py-1 text-xs font-bold bg-white border border-amber-200 rounded-lg disabled:opacity-50">
            <option value="Inter">Inter Modern</option>
            <option value="Space Grotesk">Space Grotesk</option>
            <option value="Impact">Impact Bold</option>
            <option value="Georgia">Classic Serif</option>
          </select>
          <div class="flex items-center gap-1.5">
            <input id="textColorInput" type="color" value="#FFFFFF" disabled class="w-7 h-7 rounded border border-slate-200 cursor-pointer disabled:opacity-50" />
            <label class="flex items-center gap-1 text-[10px] font-bold text-slate-700">
              <input id="textBgToggle" type="checkbox" disabled /> Pill
            </label>
            <input id="textBgColorInput" type="color" value="#4F46E5" disabled class="w-7 h-7 rounded border border-slate-200 cursor-pointer disabled:opacity-50" />
          </div>
        </div>
      </div>
    </aside>
  </div>

  <!-- ===================================================================== -->
  <!-- BOTTOM MULTI-TRACK TIMELINE (OVERLAY, TEXT, VIDEO+TRANSITIONS, AUDIO) -->
  <!-- ===================================================================== -->
  <section class="h-60 sm:h-64 bg-white border-t border-slate-200 flex flex-col shrink-0 z-20 select-none">
    <!-- Timeline Action Toolbar -->
    <div class="px-3 py-1.5 bg-slate-50 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-1.5 flex-wrap">
        <button id="splitClipBtn" disabled
          class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 hover:border-indigo-500 hover:text-indigo-600 disabled:opacity-40 text-xs font-bold text-slate-700 flex items-center gap-1 shadow-2xs transition">
          <span>✂️</span><span>Split (S)</span>
        </button>

        <button id="trimStartBtn" disabled class="px-2 py-1 rounded-lg bg-white border border-slate-200 hover:border-teal-500 disabled:opacity-40 text-xs font-bold text-slate-700">
          Trim In +0.5s
        </button>

        <button id="trimEndBtn" disabled class="px-2 py-1 rounded-lg bg-white border border-slate-200 hover:border-teal-500 disabled:opacity-40 text-xs font-bold text-slate-700">
          Trim Out -0.5s
        </button>

        <button id="duplicateClipBtn" disabled class="px-2 py-1 rounded-lg bg-white border border-slate-200 hover:border-indigo-500 disabled:opacity-40 text-xs font-bold text-slate-700">
          📋 Duplicate
        </button>

        <button id="deleteClipBtn" disabled
          class="px-2.5 py-1 rounded-lg bg-rose-50 border border-rose-200 hover:bg-rose-100 disabled:opacity-40 text-xs font-bold text-rose-600 transition">
          🗑️ Delete
        </button>
      </div>

      <!-- Ending Watermark Clip Toggle & Timeline Zoom -->
      <div class="flex items-center gap-2.5">
        <button id="toggleEndingClipBtn" title="Remove or restore CapCut-style ending watermark card"
          class="px-2.5 py-1 rounded-lg bg-amber-50 hover:bg-amber-100 border border-amber-200 text-amber-800 text-[11px] font-extrabold transition">
          🚫 No Watermark Outro: <span id="endingClipStatus">ON</span>
        </button>

        <div class="flex items-center gap-1">
          <span class="text-[10px] font-bold text-slate-400">Zoom</span>
          <input id="timelineZoomSlider" type="range" min="45" max="140" value="75" class="w-20 sm:w-24" />
        </div>
      </div>
    </div>

    <!-- Scrollable Multi-Track Canvas -->
    <div id="timelineScrollContainer" class="flex-1 overflow-x-auto overflow-y-auto relative bg-slate-50/50">
      <div id="timelineCanvasArea" class="relative min-w-full" style="width: 1200px;">
        <!-- Time Ruler -->
        <div class="sticky top-0 z-20 flex bg-white border-b border-slate-200 h-6">
          <div class="w-24 sm:w-28 shrink-0 bg-slate-100 border-r border-slate-200 px-2 flex items-center text-[10px] font-extrabold uppercase tracking-wider text-slate-500">
            Timeline
          </div>
          <div id="timeRuler" class="flex-1 relative cursor-pointer"></div>
        </div>

        <!-- 4 Track Lanes -->
        <div class="divide-y divide-slate-200/80 relative">
          <!-- Track 1: Overlay / PiP / Stickers -->
          <div class="flex h-10 items-stretch">
            <div class="w-24 sm:w-28 shrink-0 bg-white border-r border-slate-200 px-2 flex items-center gap-1 text-[11px] font-extrabold text-amber-600">
              <span>🖼️</span><span>Overlay/PiP</span>
            </div>
            <div id="track-overlay" class="track-lane flex-1 relative bg-amber-50/20"></div>
          </div>

          <!-- Track 2: Text & AI Captions -->
          <div class="flex h-10 items-stretch">
            <div class="w-24 sm:w-28 shrink-0 bg-white border-r border-slate-200 px-2 flex items-center gap-1 text-[11px] font-extrabold text-teal-600">
              <span>🔤</span><span>Text/Sub</span>
            </div>
            <div id="track-text" class="track-lane flex-1 relative bg-teal-50/20"></div>
          </div>

          <!-- Track 3: Main Video Track (with Transitions) -->
          <div class="flex h-12 items-stretch">
            <div class="w-24 sm:w-28 shrink-0 bg-white border-r border-slate-200 px-2 flex items-center gap-1 text-[11px] font-extrabold text-indigo-600">
              <span>🎬</span><span>Main Video</span>
            </div>
            <div id="track-video" class="track-lane flex-1 relative bg-indigo-50/25"></div>
          </div>

          <!-- Track 4: Audio / Music / TTS / SFX -->
          <div class="flex h-10 items-stretch">
            <div class="w-24 sm:w-28 shrink-0 bg-white border-r border-slate-200 px-2 flex items-center gap-1 text-[11px] font-extrabold text-rose-600">
              <span>🎵</span><span>Audio/TTS</span>
            </div>
            <div id="track-audio" class="track-lane flex-1 relative bg-rose-50/20"></div>
          </div>
        </div>

        <!-- Playhead Scrubber -->
        <div id="playhead" class="absolute top-0 bottom-0 z-30 pointer-events-none" style="left: 112px;">
          <div id="playheadHandle" class="w-3.5 h-3.5 -ml-[6px] bg-rose-500 rounded-b-md shadow cursor-ew-resize pointer-events-auto flex items-center justify-center">
            <div class="w-1 h-1.5 bg-white rounded-full"></div>
          </div>
          <div class="w-0.5 h-full bg-rose-500 shadow-[0_0_8px_rgba(244,63,94,0.6)]"></div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- FLOATING MOBILE AS SECOND-SCREEN / REMOTE CONTROL DRAWER              -->
  <!-- ===================================================================== -->
  <div id="phoneRemoteDrawer" class="hidden fixed bottom-4 right-4 z-40 w-72 bg-slate-900 text-white rounded-3xl p-4 shadow-2xl border border-slate-700 space-y-3.5">
    <div class="flex items-center justify-between border-b border-slate-800 pb-2">
      <div class="flex items-center gap-2">
        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
        <span class="text-xs font-extrabold tracking-wide">📱 Phone Second-Screen</span>
      </div>
      <button id="closeRemoteBtn" class="text-slate-400 hover:text-white text-xs font-bold">✕</button>
    </div>

    <!-- Rotary Jog-Wheel -->
    <div class="flex flex-col items-center">
      <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400 mb-1.5">Precision Timeline Jog-Wheel</span>
      <div id="jogWheelDial" class="w-28 h-28 rounded-full bg-gradient-to-tr from-slate-800 to-slate-700 border-4 border-indigo-500/60 shadow-inner flex items-center justify-center cursor-ew-resize relative select-none">
        <div id="jogWheelKnob" class="w-4 h-4 rounded-full bg-amber-400 shadow-md absolute top-2"></div>
        <span class="font-mono text-[11px] font-bold text-slate-300">SCRUB</span>
      </div>
    </div>

    <!-- Color Grading Wheel & Audio Mixer -->
    <div class="grid grid-cols-2 gap-2.5 pt-1">
      <div class="bg-slate-800/90 p-2.5 rounded-2xl text-center space-y-1.5">
        <span class="text-[10px] font-bold text-teal-300 block">🎨 Color Wheel</span>
        <input id="remoteHueWheel" type="color" value="#4F46E5" class="w-10 h-10 rounded-full mx-auto cursor-pointer border-0 bg-transparent" />
        <span class="text-[9px] text-slate-400 block">Tint Balance</span>
      </div>
      <div class="bg-slate-800/90 p-2.5 rounded-2xl text-center space-y-1.5">
        <span class="text-[10px] font-bold text-rose-300 block">🎚️ Audio Mixer</span>
        <input id="remoteMixerSlider" type="range" min="0" max="100" value="80" class="w-full mt-2" />
        <span id="remoteMixerLabel" class="text-[10px] font-mono text-slate-300 block">80% Gain</span>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 1: IN-APP TELEPROMPTER & CAMERA RECORDER                        -->
  <!-- ===================================================================== -->
  <div id="teleprompterModal" class="fixed inset-0 z-50 hidden bg-slate-900/65 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-2xl w-full p-5 shadow-2xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl">🎥</span>
          <div>
            <h3 class="font-display font-bold text-base text-slate-900">In-App Teleprompter &amp; Camera Studio</h3>
            <p class="text-xs text-slate-500">Read scrolling script while recording — drops directly onto your timeline</p>
          </div>
        </div>
        <button id="closeTeleprompterBtn" class="p-2 rounded-xl text-slate-400 hover:bg-slate-100">✕</button>
      </div>

      <!-- Camera Preview + Scrolling Script Overlay -->
      <div class="relative rounded-2xl overflow-hidden bg-slate-900 aspect-video flex items-center justify-center">
        <video id="teleprompterVideo" autoplay muted playsinline class="w-full h-full object-cover scale-x-[-1]"></video>
        <div id="teleprompterFallbackMsg" class="hidden text-center text-white p-4">
          <p class="text-sm font-bold">Camera permission unavailable — Simulated Studio Camera Active</p>
        </div>

        <!-- Scrolling Teleprompter Overlay -->
        <div class="absolute inset-x-8 top-4 bottom-4 bg-slate-950/55 backdrop-blur-[2px] rounded-2xl p-4 overflow-hidden pointer-events-none border border-white/15">
          <div id="teleprompterScrollText" class="text-white font-extrabold text-xl sm:text-2xl leading-relaxed text-center">
            Namaste Creators! Aaj hum CutCraft Web Studio par apni viral Reel shoot kar rahe hain. Bina kisi cable ke seedha PC aur Mobile par sync karein aur 4K 60fps mein export karein!
          </div>
        </div>

        <div id="recIndicatorBadge" class="hidden absolute top-3 left-3 px-3 py-1 rounded-full bg-rose-600 text-white text-xs font-extrabold flex items-center gap-1.5">
          <span class="w-2 h-2 rounded-full bg-white animate-ping"></span>
          <span id="recTimerText">REC 00:00</span>
        </div>
      </div>

      <!-- Script Input & Record Controls -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 items-center">
        <input id="teleprompterInput" type="text" value="Namaste Creators! Aaj hum CutCraft Web Studio par apni viral Reel shoot kar rahe hain..."
          class="sm:col-span-2 px-3 py-2 text-xs font-semibold bg-slate-50 border border-slate-200 rounded-xl" />
        <button id="toggleRecordCameraBtn"
          class="py-2.5 px-4 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-extrabold text-xs shadow-md transition">
          ● Start Recording
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 2: CUSTOM ASSET CLOUD / BRAND VAULT & PLAN TIER                 -->
  <!-- ===================================================================== -->
  <div id="brandVaultModal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between">
        <div>
          <h3 class="font-display font-bold text-lg text-slate-900">☁️ Custom Asset Cloud &amp; Brand Vault</h3>
          <p class="text-xs text-slate-500">Synced across Android, iOS, Windows &amp; Web • 100GB Pro Cloud</p>
        </div>
        <button id="closeBrandVaultBtn" class="p-2 rounded-xl text-slate-400 hover:bg-slate-100">✕</button>
      </div>

      <div class="grid grid-cols-2 gap-3">
        <div class="p-3.5 rounded-2xl bg-indigo-50/70 border border-indigo-200 space-y-2">
          <span class="text-xs font-extrabold text-indigo-900 block">🏷️ Brand Watermark / Logo</span>
          <p class="text-[11px] text-slate-600">Stamp your creator logo onto the Overlay track.</p>
          <button id="stampBrandLogoBtn" class="w-full py-2 rounded-xl bg-indigo-600 text-white text-xs font-bold hover:bg-indigo-700 transition">
            + Add Creator Badge
          </button>
        </div>

        <div class="p-3.5 rounded-2xl bg-teal-50/70 border border-teal-200 space-y-2">
          <span class="text-xs font-extrabold text-teal-900 block">🎬 Saved Intro / Outro</span>
          <p class="text-[11px] text-slate-600">Insert your 3-second channel intro hook.</p>
          <button id="insertBrandIntroBtn" class="w-full py-2 rounded-xl bg-teal-600 text-white text-xs font-bold hover:bg-teal-700 transition">
            + Insert Channel Intro
          </button>
        </div>
      </div>

      <div class="p-3.5 rounded-2xl bg-gradient-to-r from-amber-50 to-rose-50 border border-amber-200 flex items-center justify-between">
        <div>
          <span class="text-[10px] font-black uppercase tracking-wider px-2 py-0.5 rounded bg-amber-400 text-slate-900">PRO STUDIO ACTIVE</span>
          <p class="text-xs font-bold text-slate-800 mt-1">4K 60fps Export, Hinglish AI Captions &amp; 100GB Sync Unlocked</p>
        </div>
        <span class="text-2xl">👑</span>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 3: KEYBOARD SHORTCUTS CHEAT-SHEET (PREMIERE / DAVINCI MAPPING)  -->
  <!-- ===================================================================== -->
  <div id="shortcutsModal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="font-display font-bold text-lg text-slate-900">⌨️ Pro Keyboard Shortcuts</h3>
        <button id="closeShortcutsBtn" class="p-2 rounded-xl text-slate-400 hover:bg-slate-100">✕</button>
      </div>
      <div class="divide-y divide-slate-100 text-xs">
        <div class="py-2 flex justify-between"><span class="font-semibold text-slate-600">Play / Pause</span><kbd class="px-2 py-0.5 bg-slate-100 rounded font-mono font-bold">Space / K</kbd></div>
        <div class="py-2 flex justify-between"><span class="font-semibold text-slate-600">Fast Forward (2x Jog)</span><kbd class="px-2 py-0.5 bg-slate-100 rounded font-mono font-bold">L</kbd></div>
        <div class="py-2 flex justify-between"><span class="font-semibold text-slate-600">Rewind (-2x Jog)</span><kbd class="px-2 py-0.5 bg-slate-100 rounded font-mono font-bold">J</kbd></div>
        <div class="py-2 flex justify-between"><span class="font-semibold text-slate-600">Split Clip at Playhead</span><kbd class="px-2 py-0.5 bg-slate-100 rounded font-mono font-bold">S / C</kbd></div>
        <div class="py-2 flex justify-between"><span class="font-semibold text-slate-600">Step 1 Frame Back / Forward</span><kbd class="px-2 py-0.5 bg-slate-100 rounded font-mono font-bold">← / →</kbd></div>
        <div class="py-2 flex justify-between"><span class="font-semibold text-slate-600">Delete Selected Clip</span><kbd class="px-2 py-0.5 bg-slate-100 rounded font-mono font-bold">Delete / Backspace</kbd></div>
        <div class="py-2 flex justify-between"><span class="font-semibold text-slate-600">Undo / Redo</span><kbd class="px-2 py-0.5 bg-slate-100 rounded font-mono font-bold">Ctrl+Z / Ctrl+Y</kbd></div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 4: 4K 60FPS WATERMARK-FREE EXPORT & DOWNLOAD                    -->
  <!-- ===================================================================== -->
  <div id="exportModal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl border border-slate-100 space-y-5">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-indigo-600 to-teal-500 text-white flex items-center justify-center font-bold text-lg shadow-md">🎬</div>
          <div>
            <div class="flex items-center gap-2">
              <h3 class="font-display font-bold text-lg text-slate-900">Export Master Video</h3>
              <span id="modalSelectedResBadge" class="px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-amber-100 text-amber-800 border border-amber-300">4K ULTRA HD</span>
            </div>
            <p id="exportSubtitle" class="text-xs text-slate-500">Zero watermark • Hardware-accelerated Canvas + Web Audio</p>
          </div>
        </div>
        <button id="closeExportModalBtn" class="p-2 rounded-xl text-slate-400 hover:bg-slate-100">✕</button>
      </div>

      <!-- Export Settings Panel -->
      <div id="exportSettingsPanel" class="space-y-4">
        <div>
          <label class="block text-xs font-extrabold uppercase tracking-wider text-slate-500 mb-2">Resolution</label>
          <div class="grid grid-cols-3 gap-2.5">
            <button type="button" data-res="720p" class="export-res-btn p-3 rounded-2xl border border-slate-200 hover:border-indigo-400 text-left transition">
              <span class="block text-sm font-extrabold text-slate-800">720p</span>
              <span class="block text-[11px] text-slate-500">Free HD</span>
            </button>
            <button type="button" data-res="1080p" class="export-res-btn p-3 rounded-2xl border border-slate-200 hover:border-indigo-400 text-left transition">
              <span class="block text-sm font-extrabold text-slate-800">1080p</span>
              <span class="block text-[11px] text-slate-500">Full HD</span>
            </button>
            <button type="button" data-res="4k" class="export-res-btn active p-3 rounded-2xl border-2 border-indigo-600 bg-indigo-50/50 text-left transition">
              <span class="inline-block px-1.5 py-0.5 rounded bg-gradient-to-r from-amber-400 to-rose-500 text-white text-[9px] font-extrabold mb-0.5">4K ULTRA HD</span>
              <span class="block text-sm font-extrabold text-indigo-700">2160p</span>
              <span class="block text-[10px] text-indigo-600">Zero Watermark</span>
            </button>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-extrabold uppercase tracking-wider text-slate-500 mb-1.5">Frame Rate</label>
            <div class="grid grid-cols-2 gap-1 bg-slate-100 p-1 rounded-xl">
              <button type="button" data-fps="30" class="export-fps-btn py-1.5 rounded-lg text-xs font-bold text-slate-600">30 FPS</button>
              <button type="button" data-fps="60" class="export-fps-btn active py-1.5 rounded-lg text-xs font-bold bg-white text-indigo-600 shadow-xs">60 FPS</button>
            </div>
          </div>
          <div>
            <label class="block text-xs font-extrabold uppercase tracking-wider text-slate-500 mb-1.5">Bitrate</label>
            <select id="exportBitrateSelect" class="w-full px-3 py-2 rounded-xl bg-slate-50 border border-slate-200 text-xs font-bold text-slate-800">
              <option value="8000000">Standard (8 Mbps)</option>
              <option value="18000000">High (18 Mbps)</option>
              <option value="35000000" selected>4K Master (35 Mbps)</option>
            </select>
          </div>
        </div>

        <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200 flex items-center justify-between text-xs">
          <div>
            <span class="text-[10px] font-bold uppercase text-slate-400 block">Dimensions</span>
            <span id="exportDimPreview" class="font-mono font-extrabold text-slate-800 text-sm">3840 × 2160 px</span>
          </div>
          <div class="text-right">
            <span class="text-[10px] font-bold uppercase text-slate-400 block">Est. File Size</span>
            <span id="exportSizePreview" class="font-mono font-extrabold text-teal-700 text-sm">~48.1 MB</span>
          </div>
        </div>

        <button id="startRenderBtn" type="button"
          class="w-full py-3.5 rounded-2xl font-extrabold text-sm text-white bg-gradient-to-r from-indigo-600 via-teal-500 to-amber-500 hover:opacity-95 shadow-lg transition flex items-center justify-center gap-2">
          <span>🚀</span>
          <span id="startRenderBtnLabel">Start 4K Ultra HD 60fps Export</span>
        </button>
      </div>

      <!-- Export Progress & Download Panel -->
      <div id="exportProgressPanel" class="hidden space-y-4">
        <div class="p-3.5 rounded-2xl bg-indigo-50/70 border border-indigo-100 flex items-center justify-between">
          <span id="renderingTierBadge" class="text-xs font-extrabold text-indigo-900">Rendering 4K Ultra HD...</span>
          <span id="renderingSpecTag" class="font-mono text-[11px] font-bold text-indigo-600">3840×2160 • 60fps</span>
        </div>

        <div class="space-y-1.5">
          <div class="flex justify-between text-xs font-bold">
            <span id="exportStatusLabel" class="text-slate-600">Encoding frames &amp; audio...</span>
            <span id="exportPercentLabel" class="font-mono text-indigo-700">0%</span>
          </div>
          <div class="w-full h-3.5 bg-slate-100 rounded-full overflow-hidden p-0.5">
            <div id="exportProgressBar" class="h-full rounded-full bg-gradient-to-r from-indigo-600 via-teal-500 to-amber-400 transition-all duration-150" style="width: 0%;"></div>
          </div>
        </div>

        <div id="exportReadyBox" class="hidden p-4 rounded-2xl bg-teal-50 border border-teal-200 space-y-3">
          <div class="flex items-center justify-between text-xs font-bold text-teal-800">
            <span id="exportCompleteMsg">✅ 4K Render Complete!</span>
            <span id="exportActualSizeBadge" class="font-mono bg-white px-2 py-0.5 rounded border border-teal-200"></span>
          </div>
          <div class="flex gap-2">
            <a id="downloadVideoLink" download="cutcraft-4k-export.webm"
              class="flex-1 py-2.5 px-4 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-extrabold text-xs text-center shadow transition">
              ⬇️ Download 4K .WEBM
            </a>
            <button id="downloadAgainBtn" type="button" class="py-2.5 px-3 rounded-xl bg-white border border-slate-200 font-bold text-xs text-slate-700">
              🔁 Again
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- COMPLETE STUDIO ENGINE SCRIPT                                         -->
  <!-- ===================================================================== -->
  <script>
    // -------------------------------------------------------------------------
    // 1. CONSTANTS & STUDIO STATE
    // -------------------------------------------------------------------------
    const ASPECT_RATIOS = {
      '16:9': { width: 1280, height: 720 },
      '9:16': { width: 720, height: 1280 },
      '1:1':  { width: 1080, height: 1080 },
    };

    const EXPORT_RESOLUTIONS = {
      '720p':  { label: '720p HD',       badge: '720P HD',       defaultBitrate: 8000000,  dims: { '16:9': { width: 1280, height: 720 },  '9:16': { width: 720, height: 1280 },  '1:1': { width: 720, height: 720 } } },
      '1080p': { label: '1080p Full HD', badge: '1080P FULL HD', defaultBitrate: 18000000, dims: { '16:9': { width: 1920, height: 1080 }, '9:16': { width: 1080, height: 1920 }, '1:1': { width: 1080, height: 1080 } } },
      '4k':    { label: '4K Ultra HD',   badge: '4K ULTRA HD',   defaultBitrate: 35000000, dims: { '16:9': { width: 3840, height: 2160 }, '9:16': { width: 2160, height: 3840 }, '1:1': { width: 2160, height: 2160 } } },
    };

    const TRANSITION_TYPES = ['none', 'dissolve', 'whip', 'zoom', 'flash', 'glitch'];

    const state = {
      aspectRatio: '16:9',
      currentTime: 0,
      isPlaying: false,
      playbackRate: 1.0, // J-K-L jog speed
      zoomFit: true,
      safeZone: false,
      proxyMode: false,
      noiseReduction: true,
      stabilize: false,
      noWatermarkOutro: true,
      pixelsPerSecond: 75,
      selectedClipId: null,
      draggingOverlay: null,
      isScrubbing: false,
      masterVolume: 0.8,
      remoteHueTint: null,
      vfx: 'none',
      chromaKey: { enabled: false, color: '#10B981', tolerance: 85 },
      exportSettings: { resolution: '4k', fps: 60, bitrate: 35000000 },
      filters: { preset: 'normal', brightness: 100, contrast: 100, saturation: 100 },
      clips: [],
    };

    const historyStack = [];
    const redoStack = [];

    function cloneClips(clips) {
      return clips.map(c => ({
        ...c,
        keyframes: c.keyframes ? c.keyframes.map(k => ({ ...k })) : [],
      }));
    }

    function saveHistorySnapshot() {
      historyStack.push({
        clips: cloneClips(state.clips),
        filters: { ...state.filters },
        aspectRatio: state.aspectRatio,
        vfx: state.vfx,
      });
      if (historyStack.length > 30) historyStack.shift();
      redoStack.length = 0;
      updateUndoRedoButtons();
    }

    function undo() {
      if (!historyStack.length) return;
      redoStack.push({ clips: cloneClips(state.clips), filters: { ...state.filters }, aspectRatio: state.aspectRatio, vfx: state.vfx });
      const prev = historyStack.pop();
      state.clips = prev.clips;
      state.filters = prev.filters;
      state.vfx = prev.vfx;
      setAspectRatio(prev.aspectRatio, false);
      syncFilterUI();
      selectClip(null);
      renderTimeline();
      updateUndoRedoButtons();
      showToast('Undid action');
    }

    function redo() {
      if (!redoStack.length) return;
      historyStack.push({ clips: cloneClips(state.clips), filters: { ...state.filters }, aspectRatio: state.aspectRatio, vfx: state.vfx });
      const next = redoStack.pop();
      state.clips = next.clips;
      state.filters = next.filters;
      state.vfx = next.vfx;
      setAspectRatio(next.aspectRatio, false);
      syncFilterUI();
      selectClip(null);
      renderTimeline();
      updateUndoRedoButtons();
      showToast('Redid action');
    }

    function updateUndoRedoButtons() {
      document.getElementById('undoBtn').disabled = historyStack.length === 0;
      document.getElementById('redoBtn').disabled = redoStack.length === 0;
    }

    function showToast(msg) {
      const text = document.getElementById('statusToastText');
      if (text) text.textContent = msg;
      const syncLabel = document.getElementById('cloudSyncLabel');
      if (syncLabel) {
        syncLabel.textContent = 'Syncing to Cloud...';
        clearTimeout(syncLabel._t);
        syncLabel._t = setTimeout(() => {
          syncLabel.textContent = 'Cloud Synced • Mobile ↔ PC';
        }, 900);
      }
    }

    // -------------------------------------------------------------------------
    // 2. CANVAS SETUP & RESPONSIVE DISPLAY
    // -------------------------------------------------------------------------
    const canvas = document.getElementById('previewCanvas');
    const ctx = canvas.getContext('2d');
    const canvasViewport = document.getElementById('canvasViewport');
    const canvasWrapper = document.getElementById('canvasWrapper');

    function getLogicalDimensions() {
      const base = ASPECT_RATIOS[state.aspectRatio];
      if (state.proxyMode) {
        return { width: Math.round(base.width * 0.5), height: Math.round(base.height * 0.5) };
      }
      return base;
    }

    function resizeCanvasDisplay() {
      const base = ASPECT_RATIOS[state.aspectRatio];
      const logical = getLogicalDimensions();
      canvas.width = logical.width;
      canvas.height = logical.height;

      document.getElementById('canvasDimLabel').textContent = state.proxyMode
        ? `${logical.width}×${logical.height} (Proxy)`
        : `${base.width} × ${base.height}`;

      const pad = 28;
      const availW = Math.max(220, canvasViewport.clientWidth - pad);
      const availH = Math.max(180, canvasViewport.clientHeight - pad);
      const scale = state.zoomFit
        ? Math.min(availW / base.width, availH / base.height)
        : Math.min((availW * 1.15) / base.width, (availH * 1.15) / base.height);

      canvasWrapper.style.width = `${Math.round(base.width * scale)}px`;
      canvasWrapper.style.height = `${Math.round(base.height * scale)}px`;
      canvas.style.width = '100%';
      canvas.style.height = '100%';
    }

    function setAspectRatio(ratio, recordHistory = true) {
      if (recordHistory) saveHistorySnapshot();
      state.aspectRatio = ratio;
      document.querySelectorAll('.ratio-btn').forEach(btn => {
        const active = btn.dataset.ratio === ratio;
        btn.className = active
          ? 'ratio-btn px-2.5 py-1 rounded-lg text-[11px] font-bold transition bg-white text-indigo-600 shadow-xs'
          : 'ratio-btn px-2.5 py-1 rounded-lg text-[11px] font-bold transition text-slate-600 hover:text-slate-900';
      });
      resizeCanvasDisplay();
      renderFrame(state.currentTime);
    }

    // -------------------------------------------------------------------------
    // 3. WEB AUDIO SYNTH ENGINE, SFX & TTS VOICEOVER
    // -------------------------------------------------------------------------
    let audioCtx = null;
    let masterGainNode = null;
    let mediaStreamDest = null;
    let lastBeatStep = -1;
    let triggeredSfxIds = new Set();

    function ensureAudioContext() {
      if (!audioCtx) {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        audioCtx = new AudioCtx();
        masterGainNode = audioCtx.createGain();
        masterGainNode.gain.value = state.masterVolume;
        masterGainNode.connect(audioCtx.destination);
        mediaStreamDest = audioCtx.createMediaStreamDestination();
        masterGainNode.connect(mediaStreamDest);
      }
      if (audioCtx.state === 'suspended') audioCtx.resume();
    }

    function triggerSynthNote(beatType, stepIndex) {
      if (!audioCtx || state.masterVolume <= 0.01) return;
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();

      let freqs = [261.63, 329.63, 392.00, 493.88];
      let type = 'triangle';
      let dur = 0.26;

      if (beatType === 'upbeat-pop') {
        freqs = [293.66, 369.99, 440.00, 587.33, 440.00, 369.99];
        type = 'sine';
        dur = 0.2;
      } else if (beatType === 'cyber-pulse') {
        freqs = [130.81, 261.63, 311.13, 392.00, 523.25, 392.00];
        type = 'sawtooth';
        dur = 0.16;
      }

      osc.type = type;
      osc.frequency.setValueAtTime(freqs[stepIndex % freqs.length], now);
      gain.gain.setValueAtTime(0.001, now);
      gain.gain.exponentialRampToValueAtTime(beatType === 'cyber-pulse' ? 0.12 : 0.19, now + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.001, now + dur);

      osc.connect(gain);
      gain.connect(masterGainNode);
      osc.start(now);
      osc.stop(now + dur + 0.02);
    }

    function playSoundEffect(sfxType) {
      ensureAudioContext();
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();

      if (sfxType === 'whoosh') {
        osc.type = 'sine';
        osc.frequency.setValueAtTime(140, now);
        osc.frequency.exponentialRampToValueAtTime(620, now + 0.25);
        gain.gain.setValueAtTime(0.25, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
      } else if (sfxType === 'pop') {
        osc.type = 'sine';
        osc.frequency.setValueAtTime(420, now);
        osc.frequency.exponentialRampToValueAtTime(980, now + 0.09);
        gain.gain.setValueAtTime(0.3, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.11);
      } else if (sfxType === 'airhorn') {
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(466, now);
        osc.frequency.setValueAtTime(485, now + 0.15);
        gain.gain.setValueAtTime(0.25, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.45);
      } else if (sfxType === 'bassdrop') {
        osc.type = 'sine';
        osc.frequency.setValueAtTime(150, now);
        osc.frequency.exponentialRampToValueAtTime(36, now + 0.55);
        gain.gain.setValueAtTime(0.4, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.6);
      } else if (sfxType === 'ding') {
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(1046.5, now);
        gain.gain.setValueAtTime(0.28, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.4);
      } else {
        // boing
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(220, now);
        osc.frequency.exponentialRampToValueAtTime(540, now + 0.18);
        osc.frequency.exponentialRampToValueAtTime(280, now + 0.35);
        gain.gain.setValueAtTime(0.28, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.38);
      }

      osc.connect(gain);
      gain.connect(masterGainNode);
      osc.start(now);
      osc.stop(now + 0.65);
    }

    function speakTextToSpeech(text, voicePreset) {
      if (!('speechSynthesis' in window)) {
        showToast('TTS SpeechSynthesis not supported in this browser');
        return;
      }
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      if (voicePreset === 'energetic') { utter.rate = 1.22; utter.pitch = 1.15; }
      else if (voicePreset === 'narrator') { utter.rate = 0.92; utter.pitch = 0.82; }
      else { utter.rate = 1.04; utter.pitch = 1.05; }
      utter.volume = state.masterVolume;
      window.speechSynthesis.speak(utter);
    }

    function syncAudioPlayback(time, isPlaying) {
      state.clips.forEach(clip => {
        if (clip.mediaEl && (clip.type === 'video' || clip.type === 'overlay' || clip.type === 'audio')) {
          const inRange = isPlaying && time >= clip.start && time < clip.start + clip.duration;
          if (inRange) {
            clip.mediaEl.volume = state.masterVolume;
            clip.mediaEl.playbackRate = Math.min(4, Math.max(0.25, (clip.speed || 1) * Math.abs(state.playbackRate)));
            const targetMediaTime = (time - clip.start) * (clip.speed || 1) + (clip.trimOffset || 0);
            if (Math.abs(clip.mediaEl.currentTime - targetMediaTime) > 0.35) {
              try { clip.mediaEl.currentTime = targetMediaTime; } catch (e) {}
            }
            if (clip.mediaEl.paused) clip.mediaEl.play().catch(() => {});
          } else if (!clip.mediaEl.paused) {
            clip.mediaEl.pause();
          }
        }
      });

      if (!isPlaying) {
        lastBeatStep = -1;
        triggeredSfxIds.clear();
        return;
      }

      // Trigger one-shot SFX & TTS clips on entry
      state.clips.forEach(clip => {
        if (clip.type === 'audio' && time >= clip.start && time < clip.start + 0.25 && !triggeredSfxIds.has(clip.id)) {
          triggeredSfxIds.add(clip.id);
          if (clip.sfxType) playSoundEffect(clip.sfxType);
          if (clip.ttsText) speakTextToSpeech(clip.ttsText, clip.ttsVoice);
        }
      });

      // Synth beat loop
      const activeBeat = state.clips.find(
        c => c.type === 'audio' && c.beatType && time >= c.start && time < c.start + c.duration
      );
      if (activeBeat) {
        ensureAudioContext();
        const bpm = activeBeat.beatType === 'cyber-pulse' ? 132 : activeBeat.beatType === 'upbeat-pop' ? 120 : 95;
        const stepDur = 60 / bpm / 2;
        const stepIdx = Math.floor((time - activeBeat.start) / stepDur);
        if (stepIdx !== lastBeatStep) {
          lastBeatStep = stepIdx;
          triggerSynthNote(activeBeat.beatType, stepIdx);
        }
      }
    }

    // -------------------------------------------------------------------------
    // 4. KEYFRAME INTERPOLATION & SPEED RAMP MATH
    // -------------------------------------------------------------------------
    function getInterpolatedTransform(clip, time) {
      const base = {
        x: clip.x !== undefined ? clip.x : 0.5,
        y: clip.y !== undefined ? clip.y : 0.5,
        scale: clip.scale !== undefined ? clip.scale : 1,
        rotation: clip.rotation !== undefined ? clip.rotation : 0,
        opacity: clip.opacity !== undefined ? clip.opacity : 1,
      };
      if (!clip.keyframes || clip.keyframes.length === 0) return base;

      const sorted = [...clip.keyframes].sort((a, b) => a.time - b.time);
      const localT = Math.max(0, Math.min(clip.duration, time - clip.start));

      if (localT <= sorted[0].time) return { ...base, ...sorted[0] };
      if (localT >= sorted[sorted.length - 1].time) return { ...base, ...sorted[sorted.length - 1] };

      for (let i = 0; i < sorted.length - 1; i++) {
        const k1 = sorted[i];
        const k2 = sorted[i + 1];
        if (localT >= k1.time && localT <= k2.time) {
          const span = Math.max(0.001, k2.time - k1.time);
          const rawP = (localT - k1.time) / span;
          // Smooth ease-in-out interpolation
          const p = rawP * rawP * (3 - 2 * rawP);
          return {
            x: k1.x + (k2.x - k1.x) * p,
            y: k1.y + (k2.y - k1.y) * p,
            scale: k1.scale + (k2.scale - k1.scale) * p,
            rotation: k1.rotation + (k2.rotation - k1.rotation) * p,
            opacity: k1.opacity + (k2.opacity - k1.opacity) * p,
          };
        }
      }
      return base;
    }

    function getSpeedMultiplierAt(clip, localProgress) {
      const baseSpeed = clip.speed || 1;
      const ramp = clip.speedRamp || 'none';
      if (ramp === 'none') return baseSpeed;
      if (ramp === 'montage') return baseSpeed * (0.6 + 1.4 * Math.sin(localProgress * Math.PI));
      if (ramp === 'hero') return baseSpeed * (localProgress > 0.3 && localProgress < 0.7 ? 0.4 : 1.7);
      if (ramp === 'bullet') return baseSpeed * (localProgress > 0.25 && localProgress < 0.75 ? 0.3 : 2.1);
      return baseSpeed;
    }

    // -------------------------------------------------------------------------
    // 5. DEFAULT STARTER TIMELINE
    // -------------------------------------------------------------------------
    function initStarterProject() {
      state.clips = [
        {
          id: 'clip-v1',
          type: 'video',
          subtype: 'sample',
          sampleKey: 'sunset-wave',
          name: 'Sunset Kinetic Waves',
          start: 0,
          duration: 4.5,
          speed: 1,
          speedRamp: 'none',
          transitionIn: 'none',
          mask: 'none',
          scale: 1,
          rotation: 0,
          opacity: 1,
          keyframes: [],
        },
        {
          id: 'clip-v2',
          type: 'video',
          subtype: 'sample',
          sampleKey: 'cyber-grid',
          name: 'Neo-Mint Pulse Grid',
          start: 4.5,
          duration: 4.5,
          speed: 1,
          speedRamp: 'montage',
          transitionIn: 'whip',
          mask: 'none',
          scale: 1,
          rotation: 0,
          opacity: 1,
          keyframes: [],
        },
        {
          id: 'clip-t1',
          type: 'text',
          name: 'Hook Title',
          text: 'CREATE VIRAL 4K EDITS ✨',
          font: 'Space Grotesk',
          fontSize: 52,
          color: '#FFFFFF',
          bgEnabled: true,
          bgColor: '#4F46E5',
          x: 0.5,
          y: 0.44,
          scale: 1,
          rotation: 0,
          opacity: 1,
          start: 0.3,
          duration: 4.0,
          speed: 1,
          keyframes: [
            { time: 0, x: 0.5, y: 0.55, scale: 0.7, rotation: 0, opacity: 0 },
            { time: 0.6, x: 0.5, y: 0.44, scale: 1.0, rotation: 0, opacity: 1 },
          ],
        },
        {
          id: 'clip-o1',
          type: 'overlay',
          subtype: 'sticker',
          stickerKey: 'fire',
          name: '🔥 Hype Flame',
          x: 0.83,
          y: 0.24,
          scale: 1.05,
          rotation: 0,
          opacity: 1,
          start: 0.8,
          duration: 6.2,
          speed: 1,
          keyframes: [],
        },
        {
          id: 'clip-a1',
          type: 'audio',
          beatType: 'upbeat-pop',
          name: 'Upbeat Creator Bounce',
          start: 0,
          duration: 9.0,
          speed: 1,
        },
      ];
    }

    // -------------------------------------------------------------------------
    // 6. CANVAS COMPOSITOR (MASKING, CHROMA KEY, TRANSITIONS, LUTS, VFX)
    // -------------------------------------------------------------------------
    let interactiveHitBoxes = [];

    function applyMaskPath(targetCtx, maskType, w, h) {
      if (!maskType || maskType === 'none') return;
      targetCtx.beginPath();
      const cx = w / 2;
      const cy = h / 2;
      const r = Math.min(w, h) * 0.42;

      if (maskType === 'circle') {
        targetCtx.arc(cx, cy, r, 0, Math.PI * 2);
      } else if (maskType === 'split') {
        targetCtx.rect(w * 0.15, h * 0.12, w * 0.7, h * 0.76);
      } else if (maskType === 'heart') {
        const topY = cy - r * 0.4;
        targetCtx.moveTo(cx, topY + r * 0.3);
        targetCtx.bezierCurveTo(cx, topY, cx - r, topY, cx - r, topY + r * 0.55);
        targetCtx.bezierCurveTo(cx - r, topY + r * 1.1, cx, topY + r * 1.45, cx, topY + r * 1.7);
        targetCtx.bezierCurveTo(cx, topY + r * 1.45, cx + r, topY + r * 1.1, cx + r, topY + r * 0.55);
        targetCtx.bezierCurveTo(cx + r, topY, cx, topY, cx, topY + r * 0.3);
      } else if (maskType === 'star') {
        for (let i = 0; i < 10; i++) {
          const rad = i % 2 === 0 ? r : r * 0.45;
          const ang = (i * Math.PI) / 5 - Math.PI / 2;
          const px = cx + Math.cos(ang) * rad;
          const py = cy + Math.sin(ang) * rad;
          if (i === 0) targetCtx.moveTo(px, py);
          else targetCtx.lineTo(px, py);
        }
        targetCtx.closePath();
      }
      targetCtx.clip();
    }

    function drawSampleClip(targetCtx, sampleKey, localTime, w, h) {
      if (sampleKey === 'sunset-wave') {
        const grad = targetCtx.createLinearGradient(0, 0, w, h);
        grad.addColorStop(0, '#F59E0B');
        grad.addColorStop(0.5, '#F43F5E');
        grad.addColorStop(1, '#4F46E5');
        targetCtx.fillStyle = grad;
        targetCtx.fillRect(0, 0, w, h);

        for (let i = 0; i < 6; i++) {
          const cx = w * (0.2 + 0.6 * Math.sin(localTime * 0.9 + i * 1.3) * 0.5 + 0.3);
          const cy = h * (0.2 + 0.6 * Math.cos(localTime * 0.7 + i * 1.7) * 0.5 + 0.3);
          const radius = Math.min(w, h) * (0.12 + 0.04 * Math.sin(localTime * 2 + i));
          targetCtx.beginPath();
          targetCtx.arc(cx, cy, radius, 0, Math.PI * 2);
          targetCtx.fillStyle = i % 2 === 0 ? 'rgba(255,255,255,0.18)' : 'rgba(253,224,71,0.2)';
          targetCtx.fill();
        }
      } else if (sampleKey === 'cyber-grid') {
        const grad = targetCtx.createLinearGradient(0, h, w, 0);
        grad.addColorStop(0, '#0F172A');
        grad.addColorStop(0.5, '#0D9488');
        grad.addColorStop(1, '#4F46E5');
        targetCtx.fillStyle = grad;
        targetCtx.fillRect(0, 0, w, h);

        targetCtx.strokeStyle = 'rgba(255, 255, 255, 0.22)';
        targetCtx.lineWidth = 2;
        const step = 64;
        const offset = (localTime * 65) % step;
        for (let x = offset; x < w; x += step) {
          targetCtx.beginPath(); targetCtx.moveTo(x, 0); targetCtx.lineTo(x, h); targetCtx.stroke();
        }
        for (let y = offset; y < h; y += step) {
          targetCtx.beginPath(); targetCtx.moveTo(0, y); targetCtx.lineTo(w, y); targetCtx.stroke();
        }
        const pulse = 1 + 0.12 * Math.sin(localTime * 5);
        targetCtx.beginPath();
        targetCtx.arc(w / 2, h / 2, Math.min(w, h) * 0.22 * pulse, 0, Math.PI * 2);
        targetCtx.strokeStyle = 'rgba(45, 212, 191, 0.7)';
        targetCtx.lineWidth = 8;
        targetCtx.stroke();
      } else if (sampleKey === 'desi-gold') {
        const grad = targetCtx.createLinearGradient(0, 0, w, h);
        grad.addColorStop(0, '#FDE68A');
        grad.addColorStop(0.5, '#F59E0B');
        grad.addColorStop(1, '#E11D48');
        targetCtx.fillStyle = grad;
        targetCtx.fillRect(0, 0, w, h);
        for (let i = 0; i < 24; i++) {
          const px = ((i * 137 + localTime * 80) % (w + 40)) - 20;
          const py = ((i * 97 + localTime * 110) % (h + 40)) - 20;
          targetCtx.beginPath();
          targetCtx.arc(px, py, 8 + (i % 5) * 3, 0, Math.PI * 2);
          targetCtx.fillStyle = 'rgba(255,255,255,0.35)';
          targetCtx.fill();
        }
      } else if (sampleKey === 'greenscreen-demo') {
        // Green screen background unless Chroma Key is enabled
        if (!state.chromaKey.enabled) {
          targetCtx.fillStyle = '#10B981';
          targetCtx.fillRect(0, 0, w, h);
        }
        // Creator Lower-Third Card
        targetCtx.fillStyle = '#1E1B4B';
        roundRect(targetCtx, w * 0.1, h * 0.2, w * 0.8, h * 0.6, 24);
        targetCtx.fill();
        targetCtx.fillStyle = '#F43F5E';
        roundRect(targetCtx, w * 0.16, h * 0.34, w * 0.68, h * 0.32, 16);
        targetCtx.fill();
        targetCtx.fillStyle = '#FFFFFF';
        targetCtx.font = `900 ${Math.round(h * 0.15)}px Inter, sans-serif`;
        targetCtx.textAlign = 'center';
        targetCtx.textBaseline = 'middle';
        targetCtx.fillText('🔔 SUBSCRIBE NOW', w / 2, h / 2);
      }
    }

    function buildCanvasFilterString() {
      const { preset, brightness, contrast, saturation } = state.filters;
      let extra = '';
      if (preset === 'vivid') extra = ' saturate(145%) contrast(114%)';
      else if (preset === 'teal-orange') extra = ' contrast(118%) saturate(135%) hue-rotate(-8deg)';
      else if (preset === 'desi-gold') extra = ' sepia(28%) saturate(145%) brightness(106%)';
      else if (preset === 'vintage') extra = ' sepia(55%) contrast(95%) brightness(105%)';
      else if (preset === 'bw') extra = ' grayscale(100%) contrast(125%)';
      return `brightness(${brightness}%) contrast(${contrast}%) saturate(${saturation}%)${extra}`;
    }

    function renderFrame(time, targetCtx = ctx, customDims = null, isExportPass = false) {
      const dims = customDims || getLogicalDimensions();
      const { width: w, height: h } = dims;
      const resScale = Math.max(w, h) / (state.aspectRatio === '1:1' ? 1080 : 1280);

      if (!isExportPass) interactiveHitBoxes = [];

      targetCtx.save();
      targetCtx.imageSmoothingEnabled = true;
      targetCtx.imageSmoothingQuality = 'high';
      targetCtx.clearRect(0, 0, w, h);

      targetCtx.fillStyle = '#0F172A';
      targetCtx.fillRect(0, 0, w, h);

      // Visual Layer with LUT Color Grading & Stabilization
      targetCtx.save();
      targetCtx.filter = buildCanvasFilterString();

      // Stabilization subtle anti-shake crop zoom
      if (state.stabilize) {
        const smoothX = Math.sin(time * 1.5) * 4 * resScale;
        const smoothY = Math.cos(time * 1.3) * 4 * resScale;
        targetCtx.translate(w / 2 + smoothX, h / 2 + smoothY);
        targetCtx.scale(1.06, 1.06);
        targetCtx.translate(-w / 2, -h / 2);
      }

      // 1. Main Video Track Clip
      const activeVisual = state.clips.find(
        c => c.type === 'video' && time >= c.start && time < c.start + c.duration
      );

      if (activeVisual) {
        const clipElapsed = time - activeVisual.start;
        const progress = Math.min(1, Math.max(0, clipElapsed / Math.max(0.1, activeVisual.duration)));
        const effectiveSpeed = getSpeedMultiplierAt(activeVisual, progress);
        const localTime = clipElapsed * effectiveSpeed;
        const tr = getInterpolatedTransform(activeVisual, time);

        targetCtx.save();
        targetCtx.globalAlpha = tr.opacity;

        // Apply Clip-In Transition (first 0.55s of clip)
        const transDur = 0.55;
        if (activeVisual.transitionIn && activeVisual.transitionIn !== 'none' && clipElapsed < transDur) {
          const tp = clipElapsed / transDur;
          if (activeVisual.transitionIn === 'dissolve') targetCtx.globalAlpha *= tp;
          else if (activeVisual.transitionIn === 'whip') targetCtx.translate((1 - tp) * w * 0.45, 0);
          else if (activeVisual.transitionIn === 'zoom') {
            const z = 1.45 - 0.45 * tp;
            targetCtx.translate(w / 2, h / 2); targetCtx.scale(z, z); targetCtx.translate(-w / 2, -h / 2);
          } else if (activeVisual.transitionIn === 'glitch') {
            targetCtx.translate((Math.random() - 0.5) * 35 * (1 - tp) * resScale, 0);
          }
        }

        // Keyframe Scale & Rotation
        targetCtx.translate(w / 2, h / 2);
        targetCtx.rotate((tr.rotation * Math.PI) / 180);
        targetCtx.scale(tr.scale, tr.scale);
        targetCtx.translate(-w / 2, -h / 2);

        // Shape Masking
        applyMaskPath(targetCtx, activeVisual.mask, w, h);

        if (activeVisual.subtype === 'sample') {
          drawSampleClip(targetCtx, activeVisual.sampleKey, localTime, w, h);
        } else if (activeVisual.subtype === 'image' && activeVisual.imageEl) {
          drawMediaCover(targetCtx, activeVisual.imageEl, activeVisual.imageEl.width, activeVisual.imageEl.height, w, h);
        } else if (activeVisual.subtype === 'uploaded-video' && activeVisual.mediaEl && activeVisual.mediaEl.readyState >= 2) {
          drawMediaCover(targetCtx, activeVisual.mediaEl, activeVisual.mediaEl.videoWidth, activeVisual.mediaEl.videoHeight, w, h);
        }

        // White Flash Transition Overlay
        if (activeVisual.transitionIn === 'flash' && clipElapsed < 0.35) {
          targetCtx.fillStyle = `rgba(255, 255, 255, ${1 - clipElapsed / 0.35})`;
          targetCtx.fillRect(0, 0, w, h);
        }

        targetCtx.restore();
      } else {
        targetCtx.fillStyle = '#1E293B';
        targetCtx.fillRect(0, 0, w, h);
        targetCtx.fillStyle = '#94A3B8';
        targetCtx.font = `700 ${Math.round(24 * resScale)}px Inter, sans-serif`;
        targetCtx.textAlign = 'center';
        targetCtx.fillText('Timeline End • Add Media or Export 4K', w / 2, h / 2);
      }

      targetCtx.restore(); // End base LUT filter

      // 2. OVERLAY / PiP / STICKERS LAYER
      const activeOverlays = state.clips.filter(
        c => c.type === 'overlay' && time >= c.start && time < c.start + c.duration
      );

      activeOverlays.forEach(clip => {
        const tr = getInterpolatedTransform(clip, time);
        const cx = tr.x * w;
        const cy = tr.y * h;
        const scale = tr.scale * resScale;

        targetCtx.save();
        targetCtx.globalAlpha = tr.opacity;
        targetCtx.translate(cx, cy);
        targetCtx.rotate((tr.rotation * Math.PI) / 180);

        let boxW = 120 * scale;
        let boxH = 120 * scale;

        if (clip.subtype === 'pip-sample' || clip.subtype === 'pip-image' || clip.subtype === 'pip-video') {
          boxW = w * 0.36 * tr.scale;
          boxH = h * 0.36 * tr.scale;
          targetCtx.save();
          roundRect(targetCtx, -boxW / 2, -boxH / 2, boxW, boxH, 18 * resScale);
          targetCtx.clip();
          if (clip.subtype === 'pip-sample') {
            targetCtx.translate(-boxW / 2, -boxH / 2);
            drawSampleClip(targetCtx, clip.sampleKey, time - clip.start, boxW, boxH);
          } else if (clip.subtype === 'pip-image' && clip.imageEl) {
            drawMediaCover(targetCtx, clip.imageEl, clip.imageEl.width, clip.imageEl.height, boxW, boxH);
          } else if (clip.subtype === 'pip-video' && clip.mediaEl && clip.mediaEl.readyState >= 2) {
            drawMediaCover(targetCtx, clip.mediaEl, clip.mediaEl.videoWidth, clip.mediaEl.videoHeight, boxW, boxH);
          }
          targetCtx.restore();
          targetCtx.strokeStyle = 'rgba(255,255,255,0.65)';
          targetCtx.lineWidth = 3 * resScale;
          roundRect(targetCtx, -boxW / 2, -boxH / 2, boxW, boxH, 18 * resScale);
          targetCtx.stroke();
        } else if (clip.stickerKey === 'subscribe' || clip.stickerKey === 'like' || clip.stickerKey === 'brand-logo') {
          const isSub = clip.stickerKey === 'subscribe';
          const isBrand = clip.stickerKey === 'brand-logo';
          boxW = 240 * scale;
          boxH = 62 * scale;
          targetCtx.fillStyle = isBrand ? '#0F172A' : isSub ? '#E11D48' : '#4F46E5';
          roundRect(targetCtx, -boxW / 2, -boxH / 2, boxW, boxH, 30 * scale);
          targetCtx.fill();
          targetCtx.fillStyle = '#FFFFFF';
          targetCtx.font = `800 ${Math.round(22 * scale)}px Inter, sans-serif`;
          targetCtx.textAlign = 'center';
          targetCtx.textBaseline = 'middle';
          targetCtx.fillText(isBrand ? '👑 CUTCRAFT PRO' : isSub ? '🔔 SUBSCRIBE' : '👍 LIKE!', 0, 2 * resScale);
        } else {
          const emojiMap = { fire: '🔥', star: '⭐', arrow: '➡️', '100': '💯' };
          const emoji = emojiMap[clip.stickerKey] || '🔥';
          targetCtx.font = `${Math.round(88 * scale)}px sans-serif`;
          targetCtx.textAlign = 'center';
          targetCtx.textBaseline = 'middle';
          targetCtx.fillText(emoji, 0, 4 * resScale);
        }

        if (!isExportPass && state.selectedClipId === clip.id) {
          targetCtx.strokeStyle = '#FBBF24';
          targetCtx.lineWidth = 3;
          targetCtx.setLineDash([8, 6]);
          targetCtx.strokeRect(-boxW / 2 - 8, -boxH / 2 - 8, boxW + 16, boxH + 16);
          targetCtx.setLineDash([]);
        }
        targetCtx.restore();

        if (!isExportPass) {
          interactiveHitBoxes.push({ clipId: clip.id, x: cx - boxW / 2, y: cy - boxH / 2, w: boxW, h: boxH });
        }
      });

      // 3. TEXT & AI CAPTIONS LAYER
      const activeTexts = state.clips.filter(
        c => c.type === 'text' && time >= c.start && time < c.start + c.duration
      );

      activeTexts.forEach(clip => {
        const tr = getInterpolatedTransform(clip, time);
        const cx = tr.x * w;
        const cy = tr.y * h;
        const fontSize = Math.round((clip.fontSize || 44) * tr.scale * resScale);

        targetCtx.save();
        targetCtx.globalAlpha = tr.opacity;
        targetCtx.translate(cx, cy);
        targetCtx.rotate((tr.rotation * Math.PI) / 180);

        targetCtx.font = `800 ${fontSize}px "${clip.font || 'Inter'}", sans-serif`;
        targetCtx.textAlign = 'center';
        targetCtx.textBaseline = 'middle';

        const metrics = targetCtx.measureText(clip.text || '');
        const textW = metrics.width;
        const textH = fontSize * 1.25;
        const padX = 24 * resScale;
        const padY = 14 * resScale;

        if (clip.bgEnabled) {
          targetCtx.fillStyle = clip.bgColor || '#4F46E5';
          roundRect(targetCtx, -textW / 2 - padX, -textH / 2 - padY / 2, textW + padX * 2, textH + padY, 16 * resScale);
          targetCtx.fill();
        }

        targetCtx.shadowColor = 'rgba(0,0,0,0.45)';
        targetCtx.shadowBlur = clip.bgEnabled ? 0 : 12 * resScale;
        targetCtx.fillStyle = clip.color || '#FFFFFF';
        targetCtx.fillText(clip.text || '', 0, 0);
        targetCtx.shadowBlur = 0;

        if (!isExportPass && state.selectedClipId === clip.id) {
          targetCtx.strokeStyle = '#38BDF8';
          targetCtx.lineWidth = 3;
          targetCtx.setLineDash([8, 6]);
          targetCtx.strokeRect(-textW / 2 - padX - 6, -textH / 2 - padY / 2 - 6, textW + (padX + 6) * 2, textH + padY + 12);
          targetCtx.setLineDash([]);
        }
        targetCtx.restore();

        if (!isExportPass) {
          interactiveHitBoxes.push({
            clipId: clip.id,
            x: cx - textW / 2 - padX,
            y: cy - textH / 2 - padY / 2,
            w: textW + padX * 2,
            h: textH + padY,
          });
        }
      });

      // 4. GLOBAL VISUAL FX (RGB Glitch, Retro VHS, Camera Shake, Vignette, Lens Flare)
      if (state.vfx === 'glitch') {
        if (Math.sin(time * 24) > 0.55) {
          targetCtx.fillStyle = 'rgba(244, 63, 94, 0.16)';
          targetCtx.fillRect(0, (time * 320) % h, w, 24 * resScale);
          targetCtx.fillStyle = 'rgba(45, 212, 191, 0.16)';
          targetCtx.fillRect(0, (time * 510) % h, w, 16 * resScale);
        }
      } else if (state.vfx === 'vhs') {
        targetCtx.fillStyle = 'rgba(255, 255, 255, 0.06)';
        for (let y = 0; y < h; y += 6 * resScale) {
          targetCtx.fillRect(0, y, w, 2 * resScale);
        }
      } else if (state.vfx === 'vignette') {
        const vig = targetCtx.createRadialGradient(w / 2, h / 2, w * 0.25, w / 2, h / 2, w * 0.72);
        vig.addColorStop(0, 'rgba(0,0,0,0)');
        vig.addColorStop(1, 'rgba(0,0,0,0.68)');
        targetCtx.fillStyle = vig;
        targetCtx.fillRect(0, 0, w, h);
      } else if (state.vfx === 'flare') {
        const fx = w * (0.25 + 0.5 * Math.sin(time * 0.8));
        const fy = h * 0.22;
        const flare = targetCtx.createRadialGradient(fx, fy, 4, fx, fy, w * 0.35);
        flare.addColorStop(0, 'rgba(255, 251, 235, 0.85)');
        flare.addColorStop(0.3, 'rgba(251, 191, 36, 0.35)');
        flare.addColorStop(1, 'rgba(251, 191, 36, 0)');
        targetCtx.fillStyle = flare;
        targetCtx.fillRect(0, 0, w, h);
      }

      // Phone Remote Color Wheel Tint
      if (state.remoteHueTint) {
        targetCtx.fillStyle = state.remoteHueTint;
        targetCtx.globalAlpha = 0.14;
        targetCtx.fillRect(0, 0, w, h);
        targetCtx.globalAlpha = 1;
      }

      // Safe-Zone Guides (Preview Only)
      if (!isExportPass && state.safeZone) {
        targetCtx.strokeStyle = 'rgba(251, 191, 36, 0.8)';
        targetCtx.lineWidth = 2;
        targetCtx.setLineDash([10, 6]);
        targetCtx.strokeRect(w * 0.08, h * 0.1, w * 0.84, h * 0.76);
        targetCtx.setLineDash([]);
      }

      targetCtx.restore();
    }

    function drawMediaCover(targetCtx, media, mediaW, mediaH, targetW, targetH) {
      if (!mediaW || !mediaH) return;
      const scale = Math.max(targetW / mediaW, targetH / mediaH);
      const drawW = mediaW * scale;
      const drawH = mediaH * scale;
      targetCtx.drawImage(media, (targetW - drawW) / 2, (targetH - drawH) / 2, drawW, drawH);
    }

    function roundRect(targetCtx, x, y, width, height, radius) {
      targetCtx.beginPath();
      targetCtx.moveTo(x + radius, y);
      targetCtx.lineTo(x + width - radius, y);
      targetCtx.quadraticCurveTo(x + width, y, x + width, y + radius);
      targetCtx.lineTo(x + width, y + height - radius);
      targetCtx.quadraticCurveTo(x + width, y + height, x + width - radius, y + height);
      targetCtx.lineTo(x + radius, y + height);
      targetCtx.quadraticCurveTo(x, y + height, x, y + height - radius);
      targetCtx.lineTo(x, y + radius);
      targetCtx.quadraticCurveTo(x, y, x + radius, y);
      targetCtx.closePath();
    }

    // -------------------------------------------------------------------------
    // 7. TIMELINE RENDERING & INTERACTIONS
    // -------------------------------------------------------------------------
    function getTimelineTotalDuration() {
      if (!state.clips.length) return 12;
      const maxEnd = Math.max(...state.clips.map(c => c.start + c.duration));
      return Math.max(12, Math.ceil(maxEnd + 3));
    }

    function formatTimecode(sec) {
      const s = Math.max(0, sec);
      const mins = Math.floor(s / 60);
      const secs = Math.floor(s % 60);
      const tenths = Math.floor((s % 1) * 10);
      return `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}.${tenths}`;
    }

    function updatePlayheadPosition() {
      const labelWidth = window.innerWidth < 640 ? 96 : 112;
      const x = labelWidth + state.currentTime * state.pixelsPerSecond;
      document.getElementById('playhead').style.left = `${x}px`;
      document.getElementById('currentTimeDisplay').textContent = formatTimecode(state.currentTime);
      const activeDur = state.clips.length ? Math.max(...state.clips.map(c => c.start + c.duration)) : 0;
      document.getElementById('totalDurationDisplay').textContent = formatTimecode(activeDur);
    }

    function renderTimeline() {
      const totalDur = getTimelineTotalDuration();
      const pps = state.pixelsPerSecond;
      const labelWidth = window.innerWidth < 640 ? 96 : 112;
      document.getElementById('timelineCanvasArea').style.width = `${labelWidth + totalDur * pps + 80}px`;

      // Time Ruler
      const ruler = document.getElementById('timeRuler');
      ruler.innerHTML = '';
      for (let t = 0; t <= totalDur; t++) {
        const tick = document.createElement('div');
        tick.className = 'absolute top-0 bottom-0 border-l border-slate-300 text-[10px] font-mono text-slate-400 pl-1 pt-0.5';
        tick.style.left = `${t * pps}px`;
        tick.textContent = `${t}s`;
        ruler.appendChild(tick);
      }

      const lanes = {
        overlay: document.getElementById('track-overlay'),
        text: document.getElementById('track-text'),
        video: document.getElementById('track-video'),
        audio: document.getElementById('track-audio'),
      };
      Object.values(lanes).forEach(el => (el.innerHTML = ''));

      const colorMap = {
        overlay: 'from-amber-400 to-orange-500 text-white',
        text:    'from-teal-500 to-emerald-600 text-white',
        video:   'from-indigo-600 to-indigo-500 text-white',
        audio:   'from-rose-500 to-pink-600 text-white',
      };

      state.clips.forEach(clip => {
        const lane = lanes[clip.type];
        if (!lane) return;
        const isSelected = state.selectedClipId === clip.id;

        const block = document.createElement('div');
        block.className = `absolute top-1 bottom-1 rounded-xl px-2.5 flex items-center justify-between text-[11px] font-bold shadow-xs cursor-pointer bg-gradient-to-r ${colorMap[clip.type]} ${
          isSelected ? 'ring-2 ring-slate-900 ring-offset-1 z-10' : 'opacity-95 hover:opacity-100'
        }`;
        block.style.left = `${clip.start * pps}px`;
        block.style.width = `${Math.max(28, clip.duration * pps)}px`;

        const kfDiamond = clip.keyframes && clip.keyframes.length ? ` ◆${clip.keyframes.length}` : '';
        block.innerHTML = `
          <span class="truncate">${clip.name || clip.text || clip.type}${kfDiamond}</span>
          <span class="text-[9px] font-mono opacity-85 ml-1 shrink-0">${clip.duration.toFixed(1)}s</span>
        `;

        // Click to select + drag clip horizontally along timeline
        block.addEventListener('mousedown', e => {
          e.stopPropagation();
          selectClip(clip.id);
          const startX = e.clientX;
          const origStart = clip.start;
          let moved = false;

          function onMove(ev) {
            const dx = ev.clientX - startX;
            if (Math.abs(dx) > 4) moved = true;
            clip.start = Math.max(0, Math.round((origStart + dx / state.pixelsPerSecond) * 10) / 10);
            block.style.left = `${clip.start * state.pixelsPerSecond}px`;
            renderFrame(state.currentTime);
          }
          function onUp() {
            window.removeEventListener('mousemove', onMove);
            window.removeEventListener('mouseup', onUp);
            if (moved) {
              saveHistorySnapshot();
              renderTimeline();
              updatePlayheadPosition();
            }
          }
          window.addEventListener('mousemove', onMove);
          window.addEventListener('mouseup', onUp);
        });

        lane.appendChild(block);

        // Transition Badge on Video Clips
        if (clip.type === 'video' && clip.start > 0) {
          const transBtn = document.createElement('button');
          const hasTrans = clip.transitionIn && clip.transitionIn !== 'none';
          transBtn.title = `Transition: ${clip.transitionIn || 'none'} (Click to cycle)`;
          transBtn.className = `absolute top-1/2 -translate-y-1/2 -translate-x-1/2 z-20 w-5 h-5 rounded-md text-[10px] font-black flex items-center justify-center shadow border ${
            hasTrans ? 'bg-amber-400 text-slate-900 border-white' : 'bg-white text-slate-600 border-slate-300 hover:border-indigo-500'
          }`;
          transBtn.style.left = `${clip.start * pps}px`;
          transBtn.textContent = hasTrans ? '⚡' : '⇄';
          transBtn.addEventListener('click', e => {
            e.stopPropagation();
            saveHistorySnapshot();
            const idx = TRANSITION_TYPES.indexOf(clip.transitionIn || 'none');
            clip.transitionIn = TRANSITION_TYPES[(idx + 1) % TRANSITION_TYPES.length];
            selectClip(clip.id);
            renderTimeline();
            renderFrame(state.currentTime);
            showToast(`Transition: ${clip.transitionIn.toUpperCase()}`);
          });
          lane.appendChild(transBtn);
        }
      });

      updatePlayheadPosition();
    }

    // -------------------------------------------------------------------------
    // 8. CLIP SELECTION & RIGHT INSPECTOR SYNC
    // -------------------------------------------------------------------------
    function selectClip(clipId) {
      state.selectedClipId = clipId;
      const clip = state.clips.find(c => c.id === clipId);
      const hasClip = Boolean(clip);

      document.getElementById('splitClipBtn').disabled = !hasClip;
      document.getElementById('trimStartBtn').disabled = !hasClip;
      document.getElementById('trimEndBtn').disabled = !hasClip;
      document.getElementById('duplicateClipBtn').disabled = !hasClip;
      document.getElementById('deleteClipBtn').disabled = !hasClip;

      const badge = document.getElementById('inspectorClipBadge');
      const addKfBtn = document.getElementById('addKeyframeBtn');
      const clearKfBtn = document.getElementById('clearKeyframesBtn');
      const scaleSl = document.getElementById('inspScaleSlider');
      const opSl = document.getElementById('inspOpacitySlider');
      const rotSl = document.getElementById('inspRotateSlider');
      const spdSl = document.getElementById('inspSpeedSlider');

      const isVisualOrOverlay = clip && (clip.type === 'video' || clip.type === 'overlay' || clip.type === 'text');
      addKfBtn.disabled = !isVisualOrOverlay;
      clearKfBtn.disabled = !isVisualOrOverlay;
      scaleSl.disabled = !isVisualOrOverlay;
      opSl.disabled = !isVisualOrOverlay;
      rotSl.disabled = !isVisualOrOverlay;
      spdSl.disabled = !hasClip;

      // Text Inspector Inputs
      const isText = clip && clip.type === 'text';
      const txtIn = document.getElementById('textContentInput');
      const fntSel = document.getElementById('textFontSelect');
      const colIn = document.getElementById('textColorInput');
      const bgTog = document.getElementById('textBgToggle');
      const bgCol = document.getElementById('textBgColorInput');
      txtIn.disabled = !isText;
      fntSel.disabled = !isText;
      colIn.disabled = !isText;
      bgTog.disabled = !isText;
      bgCol.disabled = !isText;

      if (clip) {
        badge.textContent = clip.name || clip.type.toUpperCase();
        badge.className = 'text-[10px] font-extrabold px-2 py-0.5 rounded-full bg-indigo-100 text-indigo-700';

        const tr = getInterpolatedTransform(clip, state.currentTime);
        scaleSl.value = Math.round(tr.scale * 100);
        document.getElementById('inspScaleVal').textContent = `${scaleSl.value}%`;
        opSl.value = Math.round(tr.opacity * 100);
        document.getElementById('inspOpacityVal').textContent = `${opSl.value}%`;
        rotSl.value = Math.round(tr.rotation);
        document.getElementById('inspRotateVal').textContent = `${rotSl.value}°`;
        document.getElementById('keyframeCountLabel').textContent = (clip.keyframes || []).length;

        spdSl.value = clip.speed || 1;
        document.getElementById('inspSpeedVal').textContent = `${Number(spdSl.value).toFixed(1)}x`;
        updateSpeedCurveVisual(clip.speedRamp || 'none');

        if (isText) {
          txtIn.value = clip.text || '';
          fntSel.value = clip.font || 'Inter';
          colIn.value = clip.color || '#FFFFFF';
          bgTog.checked = Boolean(clip.bgEnabled);
          bgCol.value = clip.bgColor || '#4F46E5';
        }
      } else {
        badge.textContent = 'No Clip Selected';
        badge.className = 'text-[10px] font-extrabold px-2 py-0.5 rounded-full bg-slate-100 text-slate-600';
        txtIn.value = '';
        document.getElementById('keyframeCountLabel').textContent = '0';
      }

      renderTimeline();
      renderFrame(state.currentTime);
    }

    function updateSpeedCurveVisual(ramp) {
      const path = document.getElementById('speedCurvePath');
      if (ramp === 'montage') path.setAttribute('d', 'M 0 38 Q 100 4, 200 38');
      else if (ramp === 'hero') path.setAttribute('d', 'M 0 10 L 60 10 Q 100 44, 140 10 L 200 10');
      else if (ramp === 'bullet') path.setAttribute('d', 'M 0 6 L 50 42 L 150 42 L 200 6');
      else path.setAttribute('d', 'M 0 24 L 200 24');
    }

    // -------------------------------------------------------------------------
    // 9. CANVAS INTERACTIVE DRAG & DROP FOR TEXT / OVERLAYS / PiP
    // -------------------------------------------------------------------------
    function getCanvasNormalizedCoords(clientX, clientY) {
      const rect = canvas.getBoundingClientRect();
      return {
        nx: (clientX - rect.left) / rect.width,
        ny: (clientY - rect.top) / rect.height,
        px: ((clientX - rect.left) / rect.width) * canvas.width,
        py: ((clientY - rect.top) / rect.height) * canvas.height,
      };
    }

    canvas.addEventListener('mousedown', e => {
      const { nx, ny, px, py } = getCanvasNormalizedCoords(e.clientX, e.clientY);
      for (let i = interactiveHitBoxes.length - 1; i >= 0; i--) {
        const box = interactiveHitBoxes[i];
        if (px >= box.x && px <= box.x + box.w && py >= box.y && py <= box.y + box.h) {
          const clip = state.clips.find(c => c.id === box.clipId);
          if (clip) {
            saveHistorySnapshot();
            selectClip(clip.id);
            state.draggingOverlay = { clipId: clip.id, offsetX: nx - clip.x, offsetY: ny - clip.y };
            return;
          }
        }
      }
      selectClip(null);
    });

    window.addEventListener('mousemove', e => {
      if (!state.draggingOverlay) return;
      const clip = state.clips.find(c => c.id === state.draggingOverlay.clipId);
      if (!clip) return;
      const { nx, ny } = getCanvasNormalizedCoords(e.clientX, e.clientY);
      clip.x = Math.min(0.95, Math.max(0.05, nx - state.draggingOverlay.offsetX));
      clip.y = Math.min(0.95, Math.max(0.05, ny - state.draggingOverlay.offsetY));
      renderFrame(state.currentTime);
    });

    window.addEventListener('mouseup', () => {
      state.draggingOverlay = null;
    });

    // -------------------------------------------------------------------------
    // 10. UI EVENT WIRING (TABS, TEMPLATES, AI CAPTIONS, TTS, KEYFRAMES, ETC.)
    // -------------------------------------------------------------------------
    // Sidebar Tabs
    document.querySelectorAll('.tool-tab').forEach(tab => {
      tab.addEventListener('click', () => {
        document.querySelectorAll('.tool-tab').forEach(t => {
          t.className = 'tool-tab flex flex-col items-center justify-center p-2 rounded-xl text-[10px] font-bold transition text-slate-600 hover:bg-slate-200/70 min-w-[54px]';
        });
        tab.className = 'tool-tab active flex flex-col items-center justify-center p-2 rounded-xl text-[10px] font-bold transition bg-indigo-600 text-white shadow-xs min-w-[54px]';
        document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
        document.getElementById(`panel-${tab.dataset.tab}`).classList.remove('hidden');
      });
    });

    // Aspect Ratio & Safe Zone & Cinema View
    document.querySelectorAll('.ratio-btn').forEach(btn => {
      btn.addEventListener('click', () => setAspectRatio(btn.dataset.ratio));
    });

    document.getElementById('safeZoneBtn').addEventListener('click', () => {
      state.safeZone = !state.safeZone;
      renderFrame(state.currentTime);
      showToast(state.safeZone ? 'Reels Safe-Zone ON' : 'Safe-Zone OFF');
    });

    document.getElementById('fullscreenPreviewBtn').addEventListener('click', () => {
      if (!document.fullscreenElement) {
        canvasWrapper.requestFullscreen?.().catch(() => {});
      } else {
        document.exitFullscreen?.();
      }
    });

    document.getElementById('zoomFitBtn').addEventListener('click', () => {
      state.zoomFit = !state.zoomFit;
      document.getElementById('zoomFitLabel').textContent = state.zoomFit ? 'Fit 100%' : 'Fill Stage';
      resizeCanvasDisplay();
    });

    // Proxy Editing Mode
    document.getElementById('proxyModeBtn').addEventListener('click', () => {
      state.proxyMode = !state.proxyMode;
      document.getElementById('proxyStateText').textContent = state.proxyMode ? 'ON (540p)' : 'OFF';
      document.getElementById('proxyDot').className = state.proxyMode
        ? 'w-2 h-2 rounded-full bg-amber-500 animate-pulse'
        : 'w-2 h-2 rounded-full bg-slate-400';
      resizeCanvasDisplay();
      renderFrame(state.currentTime);
      showToast(state.proxyMode ? 'Proxy Mode Enabled (Fast Playback)' : 'Full Resolution Preview');
    });

    // Add Built-in Motion Clips
    document.querySelectorAll('.add-sample-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        saveHistorySnapshot();
        const videoClips = state.clips.filter(c => c.type === 'video');
        const nextStart = videoClips.length ? Math.max(...videoClips.map(c => c.start + c.duration)) : 0;
        const names = { 'sunset-wave': 'Sunset Kinetic Waves', 'cyber-grid': 'Neo-Mint Pulse Grid', 'desi-gold': 'Festive Gold Sparkle' };
        const newClip = {
          id: `clip-v-${Date.now()}`,
          type: 'video',
          subtype: 'sample',
          sampleKey: btn.dataset.sample,
          name: names[btn.dataset.sample] || 'Motion Clip',
          start: nextStart,
          duration: 4.0,
          speed: 1,
          speedRamp: 'none',
          transitionIn: nextStart > 0 ? 'dissolve' : 'none',
          mask: 'none',
          scale: 1,
          rotation: 0,
          opacity: 1,
          keyframes: [],
        };
        state.clips.push(newClip);
        selectClip(newClip.id);
        showToast(`Added ${newClip.name}`);
      });
    });

    // Add Green-Screen Subscribe PiP
    document.querySelector('.add-pip-sample-btn').addEventListener('click', () => {
      saveHistorySnapshot();
      const newClip = {
        id: `clip-pip-${Date.now()}`,
        type: 'overlay',
        subtype: 'pip-sample',
        sampleKey: 'greenscreen-demo',
        name: '🟩 Green Screen PiP',
        x: 0.72,
        y: 0.75,
        scale: 0.9,
        rotation: 0,
        opacity: 1,
        start: state.currentTime,
        duration: 4.0,
        speed: 1,
        keyframes: [],
      };
      state.clips.push(newClip);
      selectClip(newClip.id);
      showToast('Added Green Screen PiP Overlay');
    });

    // Main Media Upload & PiP Upload
    function handleFileUpload(file, isPip = false) {
      const url = URL.createObjectURL(file);
      const isVideo = file.type.startsWith('video/');
      const isImage = file.type.startsWith('image/');
      const isAudio = file.type.startsWith('audio/');

      if (isAudio) {
        const audioEl = new Audio(url);
        audioEl.addEventListener('loadedmetadata', () => {
          saveHistorySnapshot();
          const newClip = {
            id: `clip-a-${Date.now()}`,
            type: 'audio',
            mediaEl: audioEl,
            name: file.name,
            start: state.currentTime,
            duration: Math.min(30, Math.max(2, audioEl.duration || 6)),
            speed: 1,
          };
          state.clips.push(newClip);
          selectClip(newClip.id);
          showToast(`Imported Audio: ${file.name}`);
        });
      } else if (isImage) {
        const img = new Image();
        img.onload = () => {
          saveHistorySnapshot();
          const newClip = isPip
            ? { id: `clip-pip-${Date.now()}`, type: 'overlay', subtype: 'pip-image', imageEl: img, name: `PiP: ${file.name}`, x: 0.72, y: 0.3, scale: 0.85, rotation: 0, opacity: 1, start: state.currentTime, duration: 4.5, speed: 1, keyframes: [] }
            : { id: `clip-v-${Date.now()}`, type: 'video', subtype: 'image', imageEl: img, name: file.name, start: state.currentTime, duration: 4.5, speed: 1, speedRamp: 'none', transitionIn: 'dissolve', mask: 'none', scale: 1, rotation: 0, opacity: 1, keyframes: [] };
          state.clips.push(newClip);
          selectClip(newClip.id);
          showToast(`Added ${file.name}`);
        };
        img.src = url;
      } else if (isVideo) {
        const vid = document.createElement('video');
        vid.src = url;
        vid.muted = false;
        vid.playsInline = true;
        vid.addEventListener('loadedmetadata', () => {
          saveHistorySnapshot();
          const dur = Math.min(30, Math.max(2, vid.duration || 5));
          const newClip = isPip
            ? { id: `clip-pip-${Date.now()}`, type: 'overlay', subtype: 'pip-video', mediaEl: vid, name: `PiP: ${file.name}`, x: 0.74, y: 0.7, scale: 0.85, rotation: 0, opacity: 1, start: state.currentTime, duration: dur, speed: 1, keyframes: [] }
            : { id: `clip-v-${Date.now()}`, type: 'video', subtype: 'uploaded-video', mediaEl: vid, name: file.name, start: state.currentTime, duration: dur, speed: 1, speedRamp: 'none', transitionIn: 'none', mask: 'none', scale: 1, rotation: 0, opacity: 1, keyframes: [] };
          state.clips.push(newClip);
          selectClip(newClip.id);
          showToast(`Imported Video: ${file.name}`);
        });
      }
    }

    document.getElementById('mediaUploadInput').addEventListener('change', e => {
      Array.from(e.target.files).forEach(f => handleFileUpload(f, false));
      e.target.value = '';
    });

    document.getElementById('pipUploadInput').addEventListener('change', e => {
      if (e.target.files[0]) handleFileUpload(e.target.files[0], true);
      e.target.value = '';
    });

    // Ready-Made Reels / Shorts Templates
    document.querySelectorAll('.apply-template-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        saveHistorySnapshot();
        const tpl = btn.dataset.template;
        if (tpl === 'beat-drop') {
          setAspectRatio('9:16', false);
          state.vfx = 'glitch';
          state.filters.preset = 'vivid';
          state.clips = [
            { id: 'tpl-v1', type: 'video', subtype: 'sample', sampleKey: 'sunset-wave', name: 'Hook Intro', start: 0, duration: 2.5, speed: 1, speedRamp: 'none', transitionIn: 'none', mask: 'none', scale: 1, rotation: 0, opacity: 1, keyframes: [] },
            { id: 'tpl-v2', type: 'video', subtype: 'sample', sampleKey: 'cyber-grid', name: 'Beat Drop Cut', start: 2.5, duration: 3.5, speed: 1, speedRamp: 'bullet', transitionIn: 'whip', mask: 'none', scale: 1, rotation: 0, opacity: 1, keyframes: [] },
            { id: 'tpl-t1', type: 'text', name: 'Viral Hook', text: 'WAIT FOR THE DROP 🔥', font: 'Space Grotesk', fontSize: 48, color: '#FFFFFF', bgEnabled: true, bgColor: '#E11D48', x: 0.5, y: 0.25, scale: 1, rotation: 0, opacity: 1, start: 0.2, duration: 2.3, speed: 1, keyframes: [] },
            { id: 'tpl-a1', type: 'audio', beatType: 'cyber-pulse', name: 'Neon Hyper-Arp Drop', start: 0, duration: 6.0, speed: 1 },
          ];
        } else if (tpl === 'travel-vlog') {
          setAspectRatio('9:16', false);
          state.vfx = 'flare';
          state.filters.preset = 'teal-orange';
          state.clips = [
            { id: 'tpl-v1', type: 'video', subtype: 'sample', sampleKey: 'sunset-wave', name: 'Golden Hour', start: 0, duration: 4.0, speed: 1, speedRamp: 'hero', transitionIn: 'dissolve', mask: 'none', scale: 1, rotation: 0, opacity: 1, keyframes: [] },
            { id: 'tpl-v2', type: 'video', subtype: 'sample', sampleKey: 'desi-gold', name: 'Scenic View', start: 4.0, duration: 4.0, speed: 1, speedRamp: 'none', transitionIn: 'dissolve', mask: 'none', scale: 1, rotation: 0, opacity: 1, keyframes: [] },
            { id: 'tpl-t1', type: 'text', name: 'Travel Title', text: 'WANDERLUST DIARIES ✈️', font: 'Georgia', fontSize: 44, color: '#FFFFFF', bgEnabled: false, x: 0.5, y: 0.5, scale: 1, rotation: 0, opacity: 1, start: 0.5, duration: 4.5, speed: 1, keyframes: [] },
            { id: 'tpl-a1', type: 'audio', beatType: 'chill-lofi', name: 'Sunny Lo-Fi Chords', start: 0, duration: 8.0, speed: 1 },
          ];
        } else if (tpl === 'desi-promo') {
          setAspectRatio('9:16', false);
          state.vfx = 'none';
          state.filters.preset = 'desi-gold';
          state.clips = [
            { id: 'tpl-v1', type: 'video', subtype: 'sample', sampleKey: 'desi-gold', name: 'Festive Promo', start: 0, duration: 6.0, speed: 1, speedRamp: 'montage', transitionIn: 'flash', mask: 'none', scale: 1, rotation: 0, opacity: 1, keyframes: [] },
            { id: 'tpl-t1', type: 'text', name: 'Hinglish Hook', text: 'DHAMAKA OFFER AA GAYA! 🎉', font: 'Impact', fontSize: 46, color: '#FEF08A', bgEnabled: true, bgColor: '#B91C1C', x: 0.5, y: 0.45, scale: 1, rotation: 0, opacity: 1, start: 0.3, duration: 5.2, speed: 1, keyframes: [] },
            { id: 'tpl-a1', type: 'audio', beatType: 'upbeat-pop', name: 'Upbeat Creator Bounce', start: 0, duration: 6.0, speed: 1 },
          ];
        } else {
          setAspectRatio('16:9', false);
          state.vfx = 'vignette';
          state.filters.preset = 'vivid';
          state.clips = [
            { id: 'tpl-v1', type: 'video', subtype: 'sample', sampleKey: 'cyber-grid', name: 'Clutch Play', start: 0, duration: 6.0, speed: 1, speedRamp: 'hero', transitionIn: 'zoom', mask: 'none', scale: 1, rotation: 0, opacity: 1, keyframes: [] },
            { id: 'tpl-o1', type: 'overlay', subtype: 'sticker', stickerKey: 'subscribe', name: '🔔 SUBSCRIBE', x: 0.8, y: 0.82, scale: 1, rotation: 0, opacity: 1, start: 1.0, duration: 4.5, speed: 1, keyframes: [] },
            { id: 'tpl-a1', type: 'audio', beatType: 'cyber-pulse', name: 'Neon Hyper-Arp Drop', start: 0, duration: 6.0, speed: 1 },
          ];
        }
        state.currentTime = 0;
        syncFilterUI();
        selectClip(null);
        renderTimeline();
        showToast('Template Applied!');
      });
    });

    // Text Presets, AI Auto-Captions & Text-to-Speech
    document.querySelectorAll('.add-text-preset').forEach(btn => {
      btn.addEventListener('click', () => {
        saveHistorySnapshot();
        const preset = btn.dataset.preset;
        const map = {
          title:    { text: 'YOUR BIG HEADLINE', font: 'Space Grotesk', fontSize: 54, color: '#FFFFFF', bgEnabled: false, bgColor: '#4F46E5' },
          subtitle: { text: 'Clean Pill Subtitle', font: 'Inter', fontSize: 34, color: '#FFFFFF', bgEnabled: true, bgColor: '#4F46E5' },
          neon:     { text: 'NEON VIBE ⚡', font: 'Impact', fontSize: 56, color: '#F43F5E', bgEnabled: false, bgColor: '#0F172A' },
          brand:    { text: '@CUTCRAFT_PRO', font: 'Space Grotesk', fontSize: 36, color: '#FBBF24', bgEnabled: true, bgColor: '#0F172A' },
        };
        const cfg = map[preset] || map.title;
        const newClip = {
          id: `clip-t-${Date.now()}`,
          type: 'text',
          name: cfg.text.slice(0, 16),
          ...cfg,
          x: 0.5,
          y: 0.5,
          scale: 1,
          rotation: 0,
          opacity: 1,
          start: state.currentTime,
          duration: 3.5,
          speed: 1,
          keyframes: [],
        };
        state.clips.push(newClip);
        selectClip(newClip.id);
        showToast('Added Text Overlay');
      });
    });

    document.getElementById('generateAutoCaptionsBtn').addEventListener('click', () => {
      saveHistorySnapshot();
      const lang = document.getElementById('captionLangSelect').value;
      const lines = lang === 'hinglish'
        ? ['Dosto aaj ka edit🔥', 'Bilkul next-level hone wala hai!', '4K 60fps bina watermark ke 🚀']
        : ['Watch till the very end 🔥', 'Smooth transitions & 4K LUTs', 'Exported with zero watermark 🚀'];

      lines.forEach((line, idx) => {
        state.clips.push({
          id: `ai-cap-${Date.now()}-${idx}`,
          type: 'text',
          name: `CC: ${line.slice(0, 12)}`,
          text: line,
          font: 'Inter',
          fontSize: 38,
          color: '#FEF08A',
          bgEnabled: true,
          bgColor: '#0F172A',
          x: 0.5,
          y: 0.82,
          scale: 1,
          rotation: 0,
          opacity: 1,
          start: idx * 2.4,
          duration: 2.3,
          speed: 1,
          keyframes: [],
        });
      });
      renderTimeline();
      renderFrame(state.currentTime);
      showToast(`Generated ${lines.length} ${lang.toUpperCase()} AI Captions!`);
    });

    document.getElementById('previewTtsBtn').addEventListener('click', () => {
      const script = document.getElementById('ttsScriptInput').value.trim();
      const voice = document.getElementById('ttsVoicePreset').value;
      if (script) speakTextToSpeech(script, voice);
    });

    document.getElementById('addTtsToTimelineBtn').addEventListener('click', () => {
      const script = document.getElementById('ttsScriptInput').value.trim();
      const voice = document.getElementById('ttsVoicePreset').value;
      if (!script) return;
      saveHistorySnapshot();
      const newClip = {
        id: `clip-tts-${Date.now()}`,
        type: 'audio',
        ttsText: script,
        ttsVoice: voice,
        name: `🗣️ AI Voice: ${script.slice(0, 16)}...`,
        start: state.currentTime,
        duration: Math.max(2.5, Math.min(10, script.length * 0.08)),
        speed: 1,
      };
      state.clips.push(newClip);
      selectClip(newClip.id);
      speakTextToSpeech(script, voice);
      showToast('Added AI Voiceover to Audio Track');
    });

    // Audio Beats, SFX Pads & Noise Reduction
    document.querySelectorAll('.add-beat-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        saveHistorySnapshot();
        const names = { 'chill-lofi': 'Sunny Lo-Fi Chords', 'upbeat-pop': 'Upbeat Creator Bounce', 'cyber-pulse': 'Neon Hyper-Arp Drop' };
        const newClip = {
          id: `clip-a-${Date.now()}`,
          type: 'audio',
          beatType: btn.dataset.beat,
          name: names[btn.dataset.beat] || 'Synth Beat',
          start: state.currentTime,
          duration: 8.0,
          speed: 1,
        };
        state.clips.push(newClip);
        selectClip(newClip.id);
        showToast(`Added ${newClip.name}`);
      });
    });

    document.querySelectorAll('.add-sfx-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        saveHistorySnapshot();
        const sfx = btn.dataset.sfx;
        playSoundEffect(sfx);
        const newClip = {
          id: `clip-sfx-${Date.now()}`,
          type: 'audio',
          sfxType: sfx,
          name: `SFX: ${sfx.toUpperCase()}`,
          start: state.currentTime,
          duration: 1.2,
          speed: 1,
        };
        state.clips.push(newClip);
        selectClip(newClip.id);
        showToast(`Stamped ${sfx.toUpperCase()} SFX`);
      });
    });

    document.getElementById('noiseReductionToggle').addEventListener('change', e => {
      state.noiseReduction = e.target.checked;
      showToast(state.noiseReduction ? 'AI Noise Reduction Active' : 'Noise Reduction Bypassed');
    });

    document.getElementById('masterVolumeSlider').addEventListener('input', e => {
      state.masterVolume = parseInt(e.target.value, 10) / 100;
      document.getElementById('masterVolumeVal').textContent = `${e.target.value}%`;
      if (masterGainNode) masterGainNode.gain.value = state.masterVolume;
    });

    // Transitions, Visual FX, LUT Filters, Masking, Chroma Key & Stabilization
    document.querySelectorAll('.trans-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const clip = state.clips.find(c => c.id === state.selectedClipId && c.type === 'video');
        if (!clip) {
          showToast('Select a Main Video clip first');
          return;
        }
        saveHistorySnapshot();
        clip.transitionIn = btn.dataset.trans;
        renderTimeline();
        renderFrame(state.currentTime);
        showToast(`Applied ${btn.dataset.trans.toUpperCase()} Transition`);
      });
    });

    document.querySelectorAll('.vfx-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        saveHistorySnapshot();
        state.vfx = btn.dataset.vfx;
        document.querySelectorAll('.vfx-btn').forEach(b => {
          b.className = b.dataset.vfx === state.vfx
            ? 'vfx-btn active py-2 px-2 rounded-xl border-2 border-indigo-600 bg-indigo-50/50 text-[11px] font-bold text-indigo-700'
            : 'vfx-btn py-2 px-2 rounded-xl border border-slate-200 hover:border-rose-400 text-[11px] font-bold text-slate-700';
        });
        renderFrame(state.currentTime);
        showToast(`Visual FX: ${state.vfx.toUpperCase()}`);
      });
    });

    function syncFilterUI() {
      document.getElementById('brightnessSlider').value = state.filters.brightness;
      document.getElementById('brightnessVal').textContent = `${state.filters.brightness}%`;
      document.getElementById('contrastSlider').value = state.filters.contrast;
      document.getElementById('contrastVal').textContent = `${state.filters.contrast}%`;
      document.getElementById('saturationSlider').value = state.filters.saturation;
      document.getElementById('saturationVal').textContent = `${state.filters.saturation}%`;
      document.querySelectorAll('.filter-preset-btn').forEach(btn => {
        const active = btn.dataset.filter === state.filters.preset;
        btn.className = active
          ? 'filter-preset-btn active p-2 rounded-xl border-2 border-indigo-600 bg-indigo-50/40 text-left'
          : 'filter-preset-btn p-2 rounded-xl border border-slate-200 hover:border-indigo-400 text-left';
      });
    }

    document.querySelectorAll('.filter-preset-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        saveHistorySnapshot();
        state.filters.preset = btn.dataset.filter;
        syncFilterUI();
        renderFrame(state.currentTime);
        showToast(`LUT Applied: ${btn.dataset.filter}`);
      });
    });

    ['brightness', 'contrast', 'saturation'].forEach(key => {
      document.getElementById(`${key}Slider`).addEventListener('input', e => {
        state.filters[key] = parseInt(e.target.value, 10);
        document.getElementById(`${key}Val`).textContent = `${state.filters[key]}%`;
        renderFrame(state.currentTime);
      });
    });

    document.getElementById('resetFiltersBtn').addEventListener('click', () => {
      saveHistorySnapshot();
      state.filters = { preset: 'normal', brightness: 100, contrast: 100, saturation: 100 };
      state.vfx = 'none';
      syncFilterUI();
      renderFrame(state.currentTime);
      showToast('Reset LUTs & FX');
    });

    // Stickers
    document.querySelectorAll('.add-sticker-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        saveHistorySnapshot();
        const key = btn.dataset.sticker;
        const newClip = {
          id: `clip-s-${Date.now()}`,
          type: 'overlay',
          subtype: 'sticker',
          stickerKey: key,
          name: `Sticker: ${key.toUpperCase()}`,
          x: 0.5,
          y: 0.35,
          scale: 1,
          rotation: 0,
          opacity: 1,
          start: state.currentTime,
          duration: 3.5,
          speed: 1,
          keyframes: [],
        };
        state.clips.push(newClip);
        selectClip(newClip.id);
        showToast(`Added ${key.toUpperCase()} Sticker`);
      });
    });

    // Shape Masking
    document.querySelectorAll('.mask-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const clip = state.clips.find(c => c.id === state.selectedClipId && c.type === 'video');
        if (!clip) {
          showToast('Select a Main Video clip to apply Mask');
          return;
        }
        saveHistorySnapshot();
        clip.mask = btn.dataset.mask;
        renderFrame(state.currentTime);
        showToast(`Mask Shape: ${clip.mask.toUpperCase()}`);
      });
    });

    // Chroma Key & Stabilization
    document.getElementById('chromaKeyToggle').addEventListener('change', e => {
      state.chromaKey.enabled = e.target.checked;
      renderFrame(state.currentTime);
      showToast(state.chromaKey.enabled ? 'Chroma Key Green Removed' : 'Chroma Key Disabled');
    });

    document.getElementById('chromaTolSlider').addEventListener('input', e => {
      state.chromaKey.tolerance = parseInt(e.target.value, 10);
      document.getElementById('chromaTolVal').textContent = state.chromaKey.tolerance;
      renderFrame(state.currentTime);
    });

    document.getElementById('stabilizeToggle').addEventListener('change', e => {
      state.stabilize = e.target.checked;
      renderFrame(state.currentTime);
      showToast(state.stabilize ? 'AI Video Stabilization Active' : 'Stabilization Off');
    });

    // -------------------------------------------------------------------------
    // 11. KEYFRAME ADDITION, INSPECTOR TRANSFORMS & SPEED RAMPS
    // -------------------------------------------------------------------------
    document.getElementById('addKeyframeBtn').addEventListener('click', () => {
      const clip = state.clips.find(c => c.id === state.selectedClipId);
      if (!clip) return;
      saveHistorySnapshot();
      if (!clip.keyframes) clip.keyframes = [];
      const localT = Math.max(0, Math.min(clip.duration, state.currentTime - clip.start));
      const curr = getInterpolatedTransform(clip, state.currentTime);
      // Replace keyframe if within 0.15s of existing one
      clip.keyframes = clip.keyframes.filter(k => Math.abs(k.time - localT) > 0.15);
      clip.keyframes.push({
        time: Math.round(localT * 100) / 100,
        x: curr.x,
        y: curr.y,
        scale: curr.scale,
        rotation: curr.rotation,
        opacity: curr.opacity,
      });
      selectClip(clip.id);
      showToast(`Added Keyframe ◆ at ${localT.toFixed(1)}s`);
    });

    document.getElementById('clearKeyframesBtn').addEventListener('click', () => {
      const clip = state.clips.find(c => c.id === state.selectedClipId);
      if (!clip) return;
      saveHistorySnapshot();
      clip.keyframes = [];
      selectClip(clip.id);
      showToast('Cleared Clip Keyframes');
    });

    function updateClipTransformProperty(prop, value) {
      const clip = state.clips.find(c => c.id === state.selectedClipId);
      if (!clip) return;
      clip[prop] = value;
      // Also update nearest keyframe if keyframes exist
      if (clip.keyframes && clip.keyframes.length > 0) {
        const localT = Math.max(0, Math.min(clip.duration, state.currentTime - clip.start));
        let nearest = clip.keyframes[0];
        clip.keyframes.forEach(k => {
          if (Math.abs(k.time - localT) < Math.abs(nearest.time - localT)) nearest = k;
        });
        nearest[prop] = value;
      }
      renderFrame(state.currentTime);
    }

    document.getElementById('inspScaleSlider').addEventListener('input', e => {
      const val = parseInt(e.target.value, 10) / 100;
      document.getElementById('inspScaleVal').textContent = `${e.target.value}%`;
      updateClipTransformProperty('scale', val);
    });

    document.getElementById('inspOpacitySlider').addEventListener('input', e => {
      const val = parseInt(e.target.value, 10) / 100;
      document.getElementById('inspOpacityVal').textContent = `${e.target.value}%`;
      updateClipTransformProperty('opacity', val);
    });

    document.getElementById('inspRotateSlider').addEventListener('input', e => {
      const val = parseInt(e.target.value, 10);
      document.getElementById('inspRotateVal').textContent = `${val}°`;
      updateClipTransformProperty('rotation', val);
    });

    document.getElementById('inspSpeedSlider').addEventListener('input', e => {
      const clip = state.clips.find(c => c.id === state.selectedClipId);
      if (!clip) return;
      clip.speed = parseFloat(e.target.value);
      document.getElementById('inspSpeedVal').textContent = `${clip.speed.toFixed(1)}x`;
      renderFrame(state.currentTime);
    });

    document.querySelectorAll('.speed-ramp-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const clip = state.clips.find(c => c.id === state.selectedClipId);
        if (!clip) {
          showToast('Select a clip to apply Speed Curve');
          return;
        }
        saveHistorySnapshot();
        clip.speedRamp = btn.dataset.ramp;
        updateSpeedCurveVisual(clip.speedRamp);
        renderFrame(state.currentTime);
        showToast(`Speed Curve: ${clip.speedRamp.toUpperCase()}`);
      });
    });

    // Text Inspector Inputs
    document.getElementById('textContentInput').addEventListener('input', e => {
      const clip = state.clips.find(c => c.id === state.selectedClipId && c.type === 'text');
      if (!clip) return;
      clip.text = e.target.value;
      clip.name = clip.text.slice(0, 16) || 'Text';
      renderTimeline();
      renderFrame(state.currentTime);
    });

    document.getElementById('textFontSelect').addEventListener('change', e => {
      const clip = state.clips.find(c => c.id === state.selectedClipId && c.type === 'text');
      if (clip) { clip.font = e.target.value; renderFrame(state.currentTime); }
    });

    document.getElementById('textColorInput').addEventListener('input', e => {
      const clip = state.clips.find(c => c.id === state.selectedClipId && c.type === 'text');
      if (clip) { clip.color = e.target.value; renderFrame(state.currentTime); }
    });

    document.getElementById('textBgToggle').addEventListener('change', e => {
      const clip = state.clips.find(c => c.id === state.selectedClipId && c.type === 'text');
      if (clip) { clip.bgEnabled = e.target.checked; renderFrame(state.currentTime); }
    });

    document.getElementById('textBgColorInput').addEventListener('input', e => {
      const clip = state.clips.find(c => c.id === state.selectedClipId && c.type === 'text');
      if (clip) { clip.bgColor = e.target.value; renderFrame(state.currentTime); }
    });

    // -------------------------------------------------------------------------
    // 12. TIMELINE ACTIONS (SPLIT, TRIM, DUPLICATE, DELETE, WATERMARK OUTRO)
    // -------------------------------------------------------------------------
    function splitSelectedClip() {
      const clip = state.clips.find(c => c.id === state.selectedClipId);
      if (!clip) return;
      const t = state.currentTime;
      if (t <= clip.start + 0.2 || t >= clip.start + clip.duration - 0.2) {
        showToast('Move playhead inside selected clip to split');
        return;
      }
      saveHistorySnapshot();
      const leftDur = Math.round((t - clip.start) * 10) / 10;
      const rightDur = Math.round((clip.duration - leftDur) * 10) / 10;
      clip.duration = leftDur;

      const rightClip = {
        ...clip,
        id: `${clip.id}-part2-${Date.now()}`,
        start: t,
        duration: rightDur,
        trimOffset: (clip.trimOffset || 0) + leftDur * (clip.speed || 1),
        keyframes: [],
      };
      state.clips.push(rightClip);
      selectClip(rightClip.id);
      showToast('Split Clip at Playhead');
    }

    document.getElementById('splitClipBtn').addEventListener('click', splitSelectedClip);

    document.getElementById('trimStartBtn').addEventListener('click', () => {
      const clip = state.clips.find(c => c.id === state.selectedClipId);
      if (!clip || clip.duration <= 0.8) return;
      saveHistorySnapshot();
      clip.start = Math.round((clip.start + 0.5) * 10) / 10;
      clip.duration = Math.round((clip.duration - 0.5) * 10) / 10;
      clip.trimOffset = (clip.trimOffset || 0) + 0.5;
      renderTimeline();
      renderFrame(state.currentTime);
    });

    document.getElementById('trimEndBtn').addEventListener('click', () => {
      const clip = state.clips.find(c => c.id === state.selectedClipId);
      if (!clip || clip.duration <= 0.8) return;
      saveHistorySnapshot();
      clip.duration = Math.round((clip.duration - 0.5) * 10) / 10;
      renderTimeline();
      renderFrame(state.currentTime);
    });

    document.getElementById('duplicateClipBtn').addEventListener('click', () => {
      const clip = state.clips.find(c => c.id === state.selectedClipId);
      if (!clip) return;
      saveHistorySnapshot();
      const dup = {
        ...clip,
        id: `dup-${Date.now()}`,
        start: Math.round((clip.start + clip.duration) * 10) / 10,
        keyframes: clip.keyframes ? clip.keyframes.map(k => ({ ...k })) : [],
      };
      state.clips.push(dup);
      selectClip(dup.id);
      showToast('Duplicated Clip');
    });

    document.getElementById('deleteClipBtn').addEventListener('click', () => {
      if (!state.selectedClipId) return;
      saveHistorySnapshot();
      state.clips = state.clips.filter(c => c.id !== state.selectedClipId);
      selectClip(null);
      showToast('Deleted Clip');
    });

    // No-Watermark Ending Clip Toggle
    document.getElementById('toggleEndingClipBtn').addEventListener('click', () => {
      saveHistorySnapshot();
      state.noWatermarkOutro = !state.noWatermarkOutro;
      document.getElementById('endingClipStatus').textContent = state.noWatermarkOutro ? 'ON' : 'OFF';
      state.clips = state.clips.filter(c => c.id !== 'ending-watermark-clip');
      if (!state.noWatermarkOutro) {
        const videoClips = state.clips.filter(c => c.type === 'video');
        const endPos = videoClips.length ? Math.max(...videoClips.map(c => c.start + c.duration)) : 0;
        state.clips.push({
          id: 'ending-watermark-clip',
          type: 'text',
          name: 'Ending Watermark Card',
          text: 'Made with CutCraft Studio',
          font: 'Space Grotesk',
          fontSize: 36,
          color: '#FFFFFF',
          bgEnabled: true,
          bgColor: '#0F172A',
          x: 0.5,
          y: 0.5,
          scale: 1,
          rotation: 0,
          opacity: 1,
          start: endPos,
          duration: 2.0,
          speed: 1,
          keyframes: [],
        });
        showToast('Ending Watermark Card Added');
      } else {
        showToast('Ending Watermark Removed (Clean Export)');
      }
      renderTimeline();
      renderFrame(state.currentTime);
    });

    document.getElementById('timelineZoomSlider').addEventListener('input', e => {
      state.pixelsPerSecond = parseInt(e.target.value, 10);
      renderTimeline();
    });

    // Scrubbing Playhead on Ruler & Track Lanes
    function seekFromClientX(clientX) {
      const rulerRect = document.getElementById('timeRuler').getBoundingClientRect();
      const relX = Math.max(0, clientX - rulerRect.left);
      state.currentTime = Math.min(getTimelineTotalDuration(), relX / state.pixelsPerSecond);
      updatePlayheadPosition();
      renderFrame(state.currentTime);
    }

    document.getElementById('timeRuler').addEventListener('mousedown', e => {
      state.isScrubbing = true;
      seekFromClientX(e.clientX);
    });

    document.getElementById('playheadHandle').addEventListener('mousedown', e => {
      e.stopPropagation();
      state.isScrubbing = true;
    });

    window.addEventListener('mousemove', e => {
      if (state.isScrubbing) seekFromClientX(e.clientX);
    });

    window.addEventListener('mouseup', () => {
      state.isScrubbing = false;
    });

    // -------------------------------------------------------------------------
    // 13. PLAYBACK LOOP & PRO J-K-L KEYBOARD SHORTCUTS
    // -------------------------------------------------------------------------
    function updatePlayPauseUI() {
      document.getElementById('playIcon').classList.toggle('hidden', state.isPlaying);
      document.getElementById('pauseIcon').classList.toggle('hidden', !state.isPlaying);
      document.getElementById('playPauseLabel').textContent = state.isPlaying ? 'Pause' : 'Play';
      document.getElementById('jogSpeedBadge').textContent = `${state.playbackRate.toFixed(1)}x`;
    }

    function togglePlayPause() {
      state.isPlaying = !state.isPlaying;
      if (state.isPlaying) {
        state.playbackRate = 1.0;
        ensureAudioContext();
        const maxDur = state.clips.length ? Math.max(...state.clips.map(c => c.start + c.duration)) : 12;
        if (state.currentTime >= maxDur) state.currentTime = 0;
      } else {
        syncAudioPlayback(state.currentTime, false);
      }
      updatePlayPauseUI();
    }

    document.getElementById('playPauseBtn').addEventListener('click', togglePlayPause);
    document.getElementById('skipStartBtn').addEventListener('click', () => {
      state.currentTime = 0;
      updatePlayheadPosition();
      renderFrame(0);
    });
    document.getElementById('stepBackBtn').addEventListener('click', () => {
      state.isPlaying = false;
      updatePlayPauseUI();
      state.currentTime = Math.max(0, state.currentTime - 1 / 30);
      updatePlayheadPosition();
      renderFrame(state.currentTime);
    });
    document.getElementById('stepFwdBtn').addEventListener('click', () => {
      state.isPlaying = false;
      updatePlayPauseUI();
      state.currentTime += 1 / 30;
      updatePlayheadPosition();
      renderFrame(state.currentTime);
    });

    // Global Keyboard Shortcuts (Premiere / DaVinci J-K-L + Split + Frame Step)
    window.addEventListener('keydown', e => {
      if (['INPUT', 'TEXTAREA', 'SELECT'].includes(document.activeElement.tagName)) return;
      if (e.code === 'Space' || e.key.toLowerCase() === 'k') {
        e.preventDefault();
        togglePlayPause();
      } else if (e.key.toLowerCase() === 'l') {
        e.preventDefault();
        state.isPlaying = true;
        state.playbackRate = state.playbackRate === 2.0 ? 4.0 : 2.0;
        updatePlayPauseUI();
      } else if (e.key.toLowerCase() === 'j') {
        e.preventDefault();
        state.isPlaying = true;
        state.playbackRate = -2.0;
        updatePlayPauseUI();
      } else if (e.key.toLowerCase() === 's' || e.key.toLowerCase() === 'c') {
        splitSelectedClip();
      } else if (e.key === 'ArrowLeft') {
        e.preventDefault();
        state.currentTime = Math.max(0, state.currentTime - 1 / 30);
        updatePlayheadPosition();
        renderFrame(state.currentTime);
      } else if (e.key === 'ArrowRight') {
        e.preventDefault();
        state.currentTime += 1 / 30;
        updatePlayheadPosition();
        renderFrame(state.currentTime);
      } else if (e.key === 'Delete' || e.key === 'Backspace') {
        if (state.selectedClipId) document.getElementById('deleteClipBtn').click();
      } else if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'z') {
        e.preventDefault();
        undo();
      } else if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'y') {
        e.preventDefault();
        redo();
      }
    });

    document.getElementById('undoBtn').addEventListener('click', undo);
    document.getElementById('redoBtn').addEventListener('click', redo);

    let lastPerfTime = performance.now();
    function animationLoop(now) {
      const dt = (now - lastPerfTime) / 1000;
      lastPerfTime = now;

      if (state.isPlaying && !isExporting) {
        const maxDur = state.clips.length ? Math.max(...state.clips.map(c => c.start + c.duration)) : 12;
        state.currentTime += dt * state.playbackRate;
        if (state.currentTime >= maxDur) {
          state.currentTime = maxDur;
          state.isPlaying = false;
          state.playbackRate = 1.0;
          updatePlayPauseUI();
          syncAudioPlayback(state.currentTime, false);
        } else if (state.currentTime <= 0 && state.playbackRate < 0) {
          state.currentTime = 0;
          state.isPlaying = false;
          state.playbackRate = 1.0;
          updatePlayPauseUI();
        } else {
          syncAudioPlayback(state.currentTime, true);
        }
        updatePlayheadPosition();
        renderFrame(state.currentTime);
      }
      requestAnimationFrame(animationLoop);
    }

    // -------------------------------------------------------------------------
    // 14. ECOSYSTEM MODALS: PHONE REMOTE, TELEPROMPTER CAMERA, BRAND VAULT
    // -------------------------------------------------------------------------
    // Phone Second-Screen Remote
    document.getElementById('toggleRemoteBtn').addEventListener('click', () => {
      document.getElementById('phoneRemoteDrawer').classList.toggle('hidden');
    });
    document.getElementById('closeRemoteBtn').addEventListener('click', () => {
      document.getElementById('phoneRemoteDrawer').classList.add('hidden');
    });

    let jogDragging = false;
    let jogLastX = 0;
    let jogAngle = 0;
    document.getElementById('jogWheelDial').addEventListener('mousedown', e => {
      jogDragging = true;
      jogLastX = e.clientX;
    });
    window.addEventListener('mousemove', e => {
      if (!jogDragging) return;
      const dx = e.clientX - jogLastX;
      jogLastX = e.clientX;
      jogAngle += dx * 3;
      document.getElementById('jogWheelDial').style.transform = `rotate(${jogAngle}deg)`;
      state.currentTime = Math.max(0, Math.min(getTimelineTotalDuration(), state.currentTime + dx * 0.03));
      updatePlayheadPosition();
      renderFrame(state.currentTime);
    });
    window.addEventListener('mouseup', () => { jogDragging = false; });

    document.getElementById('remoteHueWheel').addEventListener('input', e => {
      state.remoteHueTint = e.target.value;
      renderFrame(state.currentTime);
    });

    document.getElementById('remoteMixerSlider').addEventListener('input', e => {
      state.masterVolume = parseInt(e.target.value, 10) / 100;
      document.getElementById('remoteMixerLabel').textContent = `${e.target.value}% Gain`;
      document.getElementById('masterVolumeSlider').value = e.target.value;
      document.getElementById('masterVolumeVal').textContent = `${e.target.value}%`;
      if (masterGainNode) masterGainNode.gain.value = state.masterVolume;
    });

    // In-App Teleprompter & Camera Recorder
    let cameraStream = null;
    let cameraRecorder = null;
    let cameraChunks = [];
    let isRecordingCam = false;
    let recTimerInterval = null;

    document.getElementById('openTeleprompterBtn').addEventListener('click', async () => {
      document.getElementById('teleprompterModal').classList.remove('hidden');
      const vid = document.getElementById('teleprompterVideo');
      try {
        cameraStream = await navigator.mediaDevices.getUserMedia({ video: true, audio: true });
        vid.srcObject = cameraStream;
        document.getElementById('teleprompterFallbackMsg').classList.add('hidden');
      } catch (err) {
        document.getElementById('teleprompterFallbackMsg').classList.remove('hidden');
      }
    });

    document.getElementById('teleprompterInput').addEventListener('input', e => {
      document.getElementById('teleprompterScrollText').textContent = e.target.value;
    });

    document.getElementById('toggleRecordCameraBtn').addEventListener('click', () => {
      const btn = document.getElementById('toggleRecordCameraBtn');
      const badge = document.getElementById('recIndicatorBadge');
      const scrollEl = document.getElementById('teleprompterScrollText');

      if (!isRecordingCam) {
        isRecordingCam = true;
        btn.textContent = '■ Stop & Add to Timeline';
        badge.classList.remove('hidden');
        scrollEl.style.animation = 'teleprompterScroll 14s linear infinite';
        let sec = 0;
        recTimerInterval = setInterval(() => {
          sec++;
          document.getElementById('recTimerText').textContent = `REC 00:${String(sec).padStart(2, '0')}`;
        }, 1000);

        if (cameraStream) {
          cameraChunks = [];
          cameraRecorder = new MediaRecorder(cameraStream);
          cameraRecorder.ondataavailable = e => { if (e.data.size > 0) cameraChunks.push(e.data); };
          cameraRecorder.onstop = () => {
            const blob = new Blob(cameraChunks, { type: 'video/webm' });
            const file = new File([blob], `Teleprompter_Take_${Date.now()}.webm`, { type: 'video/webm' });
            handleFileUpload(file, false);
          };
          cameraRecorder.start();
        }
      } else {
        isRecordingCam = false;
        clearInterval(recTimerInterval);
        btn.textContent = '● Start Recording';
        badge.classList.add('hidden');
        scrollEl.style.animation = 'none';

        if (cameraRecorder && cameraRecorder.state === 'recording') {
          cameraRecorder.stop();
        } else {
          // Fallback if no webcam hardware available
          saveHistorySnapshot();
          state.clips.push({
            id: `cam-sim-${Date.now()}`,
            type: 'video',
            subtype: 'sample',
            sampleKey: 'sunset-wave',
            name: '🎥 Teleprompter Take 1',
            start: state.currentTime,
            duration: 4.5,
            speed: 1,
            speedRamp: 'none',
            transitionIn: 'dissolve',
            mask: 'none',
            scale: 1,
            rotation: 0,
            opacity: 1,
            keyframes: [],
          });
          renderTimeline();
          renderFrame(state.currentTime);
        }
        closeTeleprompter();
        showToast('Teleprompter Take Added to Timeline!');
      }
    });

    function closeTeleprompter() {
      if (cameraStream) {
        cameraStream.getTracks().forEach(t => t.stop());
        cameraStream = null;
      }
      document.getElementById('teleprompterModal').classList.add('hidden');
    }
    document.getElementById('closeTeleprompterBtn').addEventListener('click', closeTeleprompter);

    // Brand Asset Vault & Shortcuts Modals
    document.getElementById('openBrandVaultBtn').addEventListener('click', () => {
      document.getElementById('brandVaultModal').classList.remove('hidden');
    });
    document.getElementById('closeBrandVaultBtn').addEventListener('click', () => {
      document.getElementById('brandVaultModal').classList.add('hidden');
    });

    document.getElementById('stampBrandLogoBtn').addEventListener('click', () => {
      saveHistorySnapshot();
      state.clips.push({
        id: `brand-logo-${Date.now()}`,
        type: 'overlay',
        subtype: 'sticker',
        stickerKey: 'brand-logo',
        name: '👑 Brand Logo Badge',
        x: 0.2,
        y: 0.14,
        scale: 0.9,
        rotation: 0,
        opacity: 1,
        start: 0,
        duration: getTimelineTotalDuration(),
        speed: 1,
        keyframes: [],
      });
      renderTimeline();
      renderFrame(state.currentTime);
      document.getElementById('brandVaultModal').classList.add('hidden');
      showToast('Stamped Brand Logo from Cloud Vault');
    });

    document.getElementById('insertBrandIntroBtn').addEventListener('click', () => {
      saveHistorySnapshot();
      state.clips.forEach(c => { c.start += 2.5; });
      state.clips.unshift({
        id: `brand-intro-${Date.now()}`,
        type: 'video',
        subtype: 'sample',
        sampleKey: 'desi-gold',
        name: '🎬 Brand Intro Hook',
        start: 0,
        duration: 2.5,
        speed: 1,
        speedRamp: 'none',
        transitionIn: 'flash',
        mask: 'none',
        scale: 1,
        rotation: 0,
        opacity: 1,
        keyframes: [],
      });
      renderTimeline();
      renderFrame(state.currentTime);
      document.getElementById('brandVaultModal').classList.add('hidden');
      showToast('Inserted 2.5s Brand Intro');
    });

    document.getElementById('openShortcutsBtn').addEventListener('click', () => {
      document.getElementById('shortcutsModal').classList.remove('hidden');
    });
    document.getElementById('closeShortcutsBtn').addEventListener('click', () => {
      document.getElementById('shortcutsModal').classList.add('hidden');
    });

    // -------------------------------------------------------------------------
    // 15. 4K 60FPS WATERMARK-FREE EXPORT PIPELINE
    // -------------------------------------------------------------------------
    let isExporting = false;
    let activeRecorder = null;
    let lastExportedBlobUrl = null;
    let lastExportedFilename = 'cutcraft-4k-export.webm';

    function getExportDuration() {
      return state.clips.length
        ? Math.max(2, Math.max(...state.clips.map(c => c.start + c.duration)))
        : 4;
    }

    function updateExportSettingsPreview() {
      const { resolution, fps, bitrate } = state.exportSettings;
      const resConfig = EXPORT_RESOLUTIONS[resolution] || EXPORT_RESOLUTIONS['4k'];
      const dims = resConfig.dims[state.aspectRatio];
      const dur = getExportDuration();

      document.getElementById('modalSelectedResBadge').textContent = resConfig.badge;
      document.getElementById('exportDimPreview').textContent = `${dims.width} × ${dims.height} px`;
      const estMB = ((bitrate / 8) * dur) / (1024 * 1024);
      document.getElementById('exportSizePreview').textContent = `~${estMB.toFixed(1)} MB`;
      document.getElementById('startRenderBtnLabel').textContent = `Start ${resConfig.label} ${fps}fps Export`;

      document.querySelectorAll('.export-res-btn').forEach(btn => {
        const active = btn.dataset.res === resolution;
        btn.className = active
          ? 'export-res-btn active p-3 rounded-2xl border-2 border-indigo-600 bg-indigo-50/50 text-left transition'
          : 'export-res-btn p-3 rounded-2xl border border-slate-200 hover:border-indigo-400 text-left transition';
      });

      document.querySelectorAll('.export-fps-btn').forEach(btn => {
        const active = parseInt(btn.dataset.fps, 10) === fps;
        btn.className = active
          ? 'export-fps-btn active py-1.5 rounded-lg text-xs font-bold bg-white text-indigo-600 shadow-xs transition'
          : 'export-fps-btn py-1.5 rounded-lg text-xs font-bold text-slate-600';
      });
      document.getElementById('exportBitrateSelect').value = String(bitrate);
    }

    document.getElementById('exportBtn').addEventListener('click', () => {
      if (isExporting) return;
      state.isPlaying = false;
      updatePlayPauseUI();
      syncAudioPlayback(state.currentTime, false);
      document.getElementById('exportSettingsPanel').classList.remove('hidden');
      document.getElementById('exportProgressPanel').classList.add('hidden');
      document.getElementById('exportReadyBox').classList.add('hidden');
      updateExportSettingsPreview();
      document.getElementById('exportModal').classList.remove('hidden');
    });

    document.querySelectorAll('.export-res-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        state.exportSettings.resolution = btn.dataset.res;
        state.exportSettings.bitrate = EXPORT_RESOLUTIONS[btn.dataset.res].defaultBitrate;
        updateExportSettingsPreview();
      });
    });

    document.querySelectorAll('.export-fps-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        state.exportSettings.fps = parseInt(btn.dataset.fps, 10);
        updateExportSettingsPreview();
      });
    });

    document.getElementById('exportBitrateSelect').addEventListener('change', e => {
      state.exportSettings.bitrate = parseInt(e.target.value, 10);
      updateExportSettingsPreview();
    });

    document.getElementById('startRenderBtn').addEventListener('click', startVideoExport);

    document.getElementById('downloadAgainBtn').addEventListener('click', () => {
      if (!lastExportedBlobUrl) return;
      const a = document.createElement('a');
      a.href = lastExportedBlobUrl;
      a.download = lastExportedFilename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
    });

    document.getElementById('closeExportModalBtn').addEventListener('click', () => {
      if (activeRecorder && activeRecorder.state === 'recording') activeRecorder.stop();
      isExporting = false;
      document.getElementById('exportModal').classList.add('hidden');
    });

    function startVideoExport() {
      if (isExporting) return;
      state.isPlaying = false;
      updatePlayPauseUI();
      selectClip(null);

      const { resolution, fps, bitrate } = state.exportSettings;
      const resConfig = EXPORT_RESOLUTIONS[resolution] || EXPORT_RESOLUTIONS['4k'];
      const targetDims = resConfig.dims[state.aspectRatio];

      const offscreenCanvas = document.createElement('canvas');
      offscreenCanvas.width = targetDims.width;
      offscreenCanvas.height = targetDims.height;
      const offscreenCtx = offscreenCanvas.getContext('2d');

      document.getElementById('exportSettingsPanel').classList.add('hidden');
      document.getElementById('exportProgressPanel').classList.remove('hidden');
      document.getElementById('exportReadyBox').classList.add('hidden');
      document.getElementById('renderingTierBadge').textContent = `Rendering ${resConfig.label} (Zero Watermark)...`;
      document.getElementById('renderingSpecTag').textContent = `${targetDims.width}×${targetDims.height} • ${fps}fps`;

      ensureAudioContext();
      const exportDuration = getExportDuration();
      const canvasStream = offscreenCanvas.captureStream(fps);
      const tracks = [...canvasStream.getVideoTracks()];
      if (mediaStreamDest && mediaStreamDest.stream.getAudioTracks().length > 0) {
        tracks.push(...mediaStreamDest.stream.getAudioTracks());
      }
      const mixedStream = new MediaStream(tracks);
      const mimeType = ['video/webm;codecs=vp9,opus', 'video/webm;codecs=vp8,opus', 'video/webm'].find(m => MediaRecorder.isTypeSupported(m)) || '';

      const chunks = [];
      try {
        activeRecorder = mimeType
          ? new MediaRecorder(mixedStream, { mimeType, videoBitsPerSecond: bitrate })
          : new MediaRecorder(mixedStream, { videoBitsPerSecond: bitrate });
      } catch (e) {
        activeRecorder = new MediaRecorder(mixedStream);
      }

      activeRecorder.ondataavailable = e => { if (e.data && e.data.size > 0) chunks.push(e.data); };
      activeRecorder.onstop = () => {
        isExporting = false;
        syncAudioPlayback(0, false);
        if (lastExportedBlobUrl) URL.revokeObjectURL(lastExportedBlobUrl);
        const blob = new Blob(chunks, { type: 'video/webm' });
        lastExportedBlobUrl = URL.createObjectURL(blob);

        const rawName = (document.getElementById('projectNameInput').value || '').trim().replace(/[^a-zA-Z0-9_-]/g, '_');
        lastExportedFilename = rawName ? `${rawName}-${resolution}.webm` : `cutcraft-${resolution}-export.webm`;

        const actualMB = (blob.size / (1024 * 1024)).toFixed(2);
        document.getElementById('exportCompleteMsg').textContent = `✅ ${resConfig.label} Render Complete!`;
        document.getElementById('exportActualSizeBadge').textContent = `${actualMB} MB`;
        const dlLink = document.getElementById('downloadVideoLink');
        dlLink.href = lastExportedBlobUrl;
        dlLink.download = lastExportedFilename;
        dlLink.textContent = `⬇️ Download ${resolution.toUpperCase()} .WEBM`;

        document.getElementById('exportProgressBar').style.width = '100%';
        document.getElementById('exportPercentLabel').textContent = '100%';
        document.getElementById('exportStatusLabel').textContent = 'Done! Downloading master file...';
        document.getElementById('exportReadyBox').classList.remove('hidden');
        dlLink.click();
      };

      isExporting = true;
      state.currentTime = 0;
      lastBeatStep = -1;
      activeRecorder.start(100);
      const startPerf = performance.now();

      function stepExport(now) {
        if (!isExporting) return;
        const elapsed = (now - startPerf) / 1000;
        const pct = Math.min(100, Math.round((elapsed / exportDuration) * 100));
        state.currentTime = Math.min(exportDuration, elapsed);
        updatePlayheadPosition();

        renderFrame(state.currentTime, ctx, null, false);
        renderFrame(state.currentTime, offscreenCtx, targetDims, true);
        syncAudioPlayback(state.currentTime, true);

        document.getElementById('exportProgressBar').style.width = `${pct}%`;
        document.getElementById('exportPercentLabel').textContent = `${pct}%`;
        document.getElementById('exportStatusLabel').textContent = `Encoding ${resConfig.label}: ${state.currentTime.toFixed(1)}s / ${exportDuration.toFixed(1)}s`;

        if (elapsed >= exportDuration) {
          if (activeRecorder && activeRecorder.state === 'recording') activeRecorder.stop();
        } else {
          requestAnimationFrame(stepExport);
        }
      }
      requestAnimationFrame(stepExport);
    }

    // -------------------------------------------------------------------------
    // 16. INITIALIZE ON WINDOW LOAD
    // -------------------------------------------------------------------------
    window.addEventListener('resize', () => {
      resizeCanvasDisplay();
      renderTimeline();
      renderFrame(state.currentTime);
    });

    window.onload = function () {
      initStarterProject();
      resizeCanvasDisplay();
      renderTimeline();
      renderFrame(0);
      requestAnimationFrame(animationLoop);
    };
  </script>
</body>
</html>
