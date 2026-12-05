# xauusd-signal-app
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aureum FX — XAUUSD Live Signal Terminal</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & JetBrains Mono for crisp financial numbers -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;600;700&display=swap" rel="stylesheet" />
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            obsidian: {
              950: '#07090E',
              900: '#0B0F17',
              850: '#101622',
              800: '#161E2E',
              700: '#1F2A3F',
            },
            gold: {
              400: '#FBBF24',
              500: '#F59E0B',
              600: '#D97706',
            }
          }
        }
      }
    };
  </script>

  <style>
    body {
      background-color: #07090E;
      color: #F8FAFC;
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
    }

    /* Custom subtle scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0B0F17;
    }
    ::-webkit-scrollbar-thumb {
      background: #1F2A3F;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #334155;
    }

    /* Smooth flash animations for price ticks */
    @keyframes flashGreen {
      0% { background-color: rgba(16, 185, 129, 0.25); }
      100% { background-color: transparent; }
    }
    @keyframes flashRed {
      0% { background-color: rgba(244, 63, 94, 0.25); }
      100% { background-color: transparent; }
    }
    .tick-up {
      animation: flashGreen 0.6s ease-out;
    }
    .tick-down {
      animation: flashRed 0.6s ease-out;
    }

    /* Push notification slide-in */
    @keyframes slideDown {
      0% { transform: translate(-50%, -120%); opacity: 0; }
      100% { transform: translate(-50%, 0); opacity: 1; }
    }
    .push-banner-enter {
      animation: slideDown 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-obsidian-950 text-slate-100 selection:bg-amber-500/30 selection:text-amber-200">

  <!-- Simulated Push Notification Banner (Top Overlay) -->
  <div id="pushNotificationBanner" class="fixed top-4 left-1/2 -translate-x-1/2 z-50 hidden w-[92%] max-w-md bg-obsidian-800/95 backdrop-blur-md border border-amber-500/40 shadow-2xl shadow-black/80 rounded-2xl p-3.5 transition-all">
    <div class="flex items-start gap-3">
      <div class="w-10 h-10 rounded-xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center shrink-0 text-amber-400">
        <i data-lucide="bell-ring" class="w-5 h-5"></i>
      </div>
      <div class="flex-1 min-w-0">
        <div class="flex items-center justify-between gap-2">
          <span class="text-[11px] font-bold uppercase tracking-wider text-amber-400">Aureum Push Alert • Just Now</span>
          <button onclick="dismissPushBanner()" class="text-slate-400 hover:text-white p-0.5 rounded-lg">
            <i data-lucide="x" class="w-4 h-4"></i>
          </button>
        </div>
        <p id="pushBannerTitle" class="text-sm font-bold text-white mt-0.5 truncate">NEW XAUUSD BUY SIGNAL</p>
        <p id="pushBannerBody" class="text-xs text-slate-300 mt-0.5 font-mono truncate">Entry: 2742.50 | SL: 2736.00 | TP1: 2750.00</p>
      </div>
    </div>
  </div>

  <!-- Toast Notification (Bottom Right / Bottom Center on Mobile) -->
  <div id="toastContainer" class="fixed bottom-5 left-1/2 -translate-x-1/2 sm:left-auto sm:right-6 sm:translate-x-0 z-50 flex flex-col gap-2 pointer-events-none w-[90%] max-w-xs"></div>

  <!-- Top Navigation & Live XAUUSD Ticker Header -->
  <header class="sticky top-0 z-40 bg-obsidian-900/90 backdrop-blur-lg border-b border-slate-800/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">

        <!-- Brand & Market Session Pill -->
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-amber-400 to-amber-600 flex items-center justify-center shadow-lg shadow-amber-500/20 text-obsidian-950 font-extrabold text-lg">
              Au
            </div>
            <div>
              <div class="flex items-center gap-2">
                <h1 class="text-base sm:text-lg font-extrabold tracking-tight text-white">AUREUM <span class="text-amber-400">XAUUSD</span></h1>
                <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-500/10 text-emerald-400 border border-emerald-500/25">
                  <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                  LIVE FEED
                </span>
              </div>
              <div class="flex items-center gap-2 text-xs text-slate-400 mt-0.5">
                <span id="marketSessionBadge" class="inline-flex items-center gap-1 text-amber-300/90 font-medium">
                  <i data-lucide="globe" class="w-3 h-3"></i>
                  London / NY Overlap
                </span>
                <span>•</span>
                <span id="utcClock" class="font-mono text-[11px]">14:22:00 UTC</span>
              </div>
            </div>
          </div>

          <!-- Mobile Role Toggle -->
          <div class="flex lg:hidden items-center bg-obsidian-800 p-1 rounded-xl border border-slate-700/70">
            <button onclick="switchRole('trader')" id="mobileRoleTrader" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold transition-all bg-amber-500 text-obsidian-950 shadow">
              Trader
            </button>
            <button onclick="switchRole('admin')" id="mobileRoleAdmin" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold transition-all text-slate-300 hover:text-white">
              Admin
            </button>
          </div>
        </div>

        <!-- Live XAUUSD Spot Price Box + Desktop View Switcher -->
        <div class="flex flex-wrap items-center justify-between lg:justify-end gap-3">
          <!-- Live Ticker Pill -->
          <div id="priceTickerBox" class="flex items-center justify-between sm:justify-start gap-4 bg-obsidian-850 border border-slate-800 rounded-xl px-3.5 py-2 w-full sm:w-auto transition-colors">
            <div>
              <div class="flex items-center gap-1.5">
                <span class="text-[11px] font-bold tracking-wider text-slate-400">XAU/USD SPOT</span>
                <span id="priceChangePct" class="text-[11px] font-mono font-semibold text-emerald-400 bg-emerald-500/10 px-1.5 py-0.2 rounded">+0.68%</span>
              </div>
              <div class="flex items-baseline gap-2 mt-0.5">
                <span id="liveMidPrice" class="text-xl sm:text-2xl font-mono font-bold text-white tracking-tight">2745.80</span>
                <span id="priceDirectionIcon" class="text-emerald-400 text-xs font-bold">▲</span>
              </div>
            </div>

            <div class="h-8 w-px bg-slate-800"></div>

            <!-- Bid / Ask / Spread -->
            <div class="grid grid-cols-2 gap-x-3 gap-y-0.5 text-right font-mono text-xs">
              <span class="text-slate-400 text-[10px] uppercase">Bid</span>
              <span class="text-slate-400 text-[10px] uppercase">Ask</span>
              <span id="liveBidPrice" class="text-rose-400 font-semibold">2745.65</span>
              <span id="liveAskPrice" class="text-emerald-400 font-semibold">2745.95</span>
            </div>

            <div class="hidden sm:block h-8 w-px bg-slate-800"></div>

            <div class="hidden sm:flex flex-col items-end">
              <span class="text-[10px] uppercase text-slate-400">Spread</span>
              <span class="text-xs font-mono font-semibold text-amber-400 mt-0.5">3.0 pips</span>
            </div>
          </div>

          <!-- Desktop Role Toggle (Trader View vs Admin Publisher) -->
          <div class="hidden lg:flex items-center bg-obsidian-800 p-1 rounded-xl border border-slate-700/70">
            <button onclick="switchRole('trader')" id="desktopRoleTrader" class="flex items-center gap-1.5 px-3.5 py-2 rounded-lg text-xs font-bold transition-all bg-amber-500 text-obsidian-950 shadow-md">
              <i data-lucide="candlestick-chart" class="w-4 h-4"></i>
              Trader View
            </button>
            <button onclick="switchRole('admin')" id="desktopRoleAdmin" class="flex items-center gap-1.5 px-3.5 py-2 rounded-lg text-xs font-bold transition-all text-slate-300 hover:text-white">
              <i data-lucide="radio" class="w-4 h-4"></i>
              Admin Publisher
            </button>
          </div>
        </div>

      </div>
    </div>
  </header>

  <!-- Main Content Container -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 space-y-6">

    <!-- Performance & KPI Summary Bar -->
    <section aria-label="Signal Performance Metrics" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
      <div class="bg-obsidian-900 border border-slate-800/90 rounded-2xl p-4 flex items-center justify-between">
        <div>
          <p class="text-xs font-medium text-slate-400">Win Rate (30D)</p>
          <p id="statWinRate" class="text-xl sm:text-2xl font-mono font-bold text-emerald-400 mt-1">81.8%</p>
          <p id="statWinRecord" class="text-[11px] text-slate-500 mt-0.5">9 Wins • 2 Losses</p>
        </div>
        <div class="w-10 h-10 rounded-xl bg-emerald-500/10 border border-emerald-500/20 flex items-center justify-center text-emerald-400">
          <i data-lucide="trophy" class="w-5 h-5"></i>
        </div>
      </div>

      <div class="bg-obsidian-900 border border-slate-800/90 rounded-2xl p-4 flex items-center justify-between">
        <div>
          <p class="text-xs font-medium text-slate-400">Net Pips Gained</p>
          <p id="statNetPips" class="text-xl sm:text-2xl font-mono font-bold text-amber-400 mt-1">+845.0</p>
          <p class="text-[11px] text-slate-500 mt-0.5">1 pip = $0.10 Gold move</p>
        </div>
        <div class="w-10 h-10 rounded-xl bg-amber-500/10 border border-amber-500/20 flex items-center justify-center text-amber-400">
          <i data-lucide="trending-up" class="w-5 h-5"></i>
        </div>
      </div>

      <div class="bg-obsidian-900 border border-slate-800/90 rounded-2xl p-4 flex items-center justify-between">
        <div>
          <p class="text-xs font-medium text-slate-400">Active Setups</p>
          <p id="statActiveCount" class="text-xl sm:text-2xl font-mono font-bold text-white mt-1">3</p>
          <p id="statFloatingPips" class="text-[11px] font-mono text-emerald-400 mt-0.5">Floating: +42.0 pips</p>
        </div>
        <div class="w-10 h-10 rounded-xl bg-sky-500/10 border border-sky-500/20 flex items-center justify-center text-sky-400">
          <i data-lucide="activity" class="w-5 h-5"></i>
        </div>
      </div>

      <div class="bg-obsidian-900 border border-slate-800/90 rounded-2xl p-4 flex items-center justify-between">
        <div>
          <p class="text-xs font-medium text-slate-400">Avg Risk : Reward</p>
          <p class="text-xl sm:text-2xl font-mono font-bold text-slate-100 mt-1">1 : 2.4</p>
          <p class="text-[11px] text-slate-500 mt-0.5">Strict SL protection</p>
        </div>
        <div class="w-10 h-10 rounded-xl bg-purple-500/10 border border-purple-500/20 flex items-center justify-center text-purple-400">
          <i data-lucide="shield-check" class="w-5 h-5"></i>
        </div>
      </div>
    </section>

    <!-- Primary Navigation Tabs (Live Signals Feed | Performance Log | Admin Publisher) -->
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-slate-800/90 pb-3">
      <div class="flex items-center gap-2 overflow-x-auto pb-1 sm:pb-0">
        <button onclick="switchTab('feed')" id="tabBtnFeed" class="flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold transition-all bg-obsidian-800 text-amber-400 border border-amber-500/30 shrink-0">
          <i data-lucide="zap" class="w-4 h-4"></i>
          Live Signals Feed
          <span id="feedBadgeCount" class="px-1.5 py-0.5 text-[11px] font-mono rounded-md bg-amber-500/20 text-amber-300">6</span>
        </button>

        <button onclick="switchTab('history')" id="tabBtnHistory" class="flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold transition-all text-slate-400 hover:text-white hover:bg-obsidian-900 shrink-0">
          <i data-lucide="history" class="w-4 h-4"></i>
          Performance & History
        </button>

        <button onclick="switchTab('admin')" id="tabBtnAdmin" class="flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold transition-all text-slate-400 hover:text-white hover:bg-obsidian-900 shrink-0">
          <i data-lucide="plus-circle" class="w-4 h-4"></i>
          Post New Signal (Admin)
        </button>
      </div>

      <!-- Quick Market Simulation Controls -->
      <div class="flex items-center gap-2 self-start sm:self-auto">
        <span class="text-xs text-slate-400 hidden md:inline">Simulate Gold Move:</span>
        <button onclick="nudgeGoldPrice(-4.5)" class="px-2.5 py-1.5 rounded-lg bg-rose-500/10 hover:bg-rose-500/20 border border-rose-500/30 text-rose-400 text-xs font-mono font-semibold transition" title="Simulate $4.50 drop">
          -$4.50
        </button>
        <button onclick="nudgeGoldPrice(4.5)" class="px-2.5 py-1.5 rounded-lg bg-emerald-500/10 hover:bg-emerald-500/20 border border-emerald-500/30 text-emerald-400 text-xs font-mono font-semibold transition" title="Simulate $4.50 rally">
          +$4.50
        </button>
      </div>
    </div>

    <!-- ========================================================= -->
    <!-- VIEW 1: LIVE SIGNALS FEED                                 -->
    <!-- ========================================================= -->
    <section id="viewFeed" class="space-y-4">
      <!-- Filter Pills & Search -->
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div class="flex flex-wrap items-center gap-2" id="filterPillsContainer">
          <button onclick="setFilter('ALL')" data-filter="ALL" class="filter-pill px-3.5 py-1.5 rounded-full text-xs font-semibold bg-amber-500 text-obsidian-950 transition">
            All Signals
          </button>
          <button onclick="setFilter('ACTIVE')" data-filter="ACTIVE" class="filter-pill px-3.5 py-1.5 rounded-full text-xs font-semibold bg-obsidian-900 text-slate-300 border border-slate-800 hover:border-slate-700 transition">
            Active Only
          </button>
          <button onclick="setFilter('CLOSED')" data-filter="CLOSED" class="filter-pill px-3.5 py-1.5 rounded-full text-xs font-semibold bg-obsidian-900 text-slate-300 border border-slate-800 hover:border-slate-700 transition">
            Closed / Hit
          </button>
          <button onclick="setFilter('BUY')" data-filter="BUY" class="filter-pill px-3.5 py-1.5 rounded-full text-xs font-semibold bg-obsidian-900 text-emerald-400 border border-slate-800 hover:border-emerald-500/40 transition">
            BUY Setups
          </button>
          <button onclick="setFilter('SELL')" data-filter="SELL" class="filter-pill px-3.5 py-1.5 rounded-full text-xs font-semibold bg-obsidian-900 text-rose-400 border border-slate-800 hover:border-rose-500/40 transition">
            SELL Setups
          </button>
        </div>

        <div class="flex items-center gap-2 text-xs text-slate-400">
          <span id="adminModeHint" class="hidden items-center gap-1.5 text-amber-400 bg-amber-500/10 border border-amber-500/25 px-3 py-1.5 rounded-xl font-medium">
            <i data-lucide="shield" class="w-3.5 h-3.5"></i>
            Admin Controls Unlocked on Cards
          </span>
        </div>
      </div>

      <!-- Signal Cards Grid -->
      <div id="signalsGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4">
        <!-- Cards rendered dynamically via JS -->
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- VIEW 2: PERFORMANCE & SIGNAL HISTORY LOG                  -->
    <!-- ========================================================= -->
    <section id="viewHistory" class="hidden space-y-5">
      <div class="bg-obsidian-900 border border-slate-800 rounded-2xl p-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
          <div>
            <h2 class="text-base font-bold text-white">Verified XAUUSD Signal Ledger</h2>
            <p class="text-xs text-slate-400">Historical breakdown of closed and target-hit gold setups</p>
          </div>
          <div class="flex items-center gap-3 text-xs font-mono">
            <span class="px-2.5 py-1 rounded-lg bg-emerald-500/10 text-emerald-400 border border-emerald-500/20">TP Hits: <strong id="ledgerTpCount">0</strong></span>
            <span class="px-2.5 py-1 rounded-lg bg-rose-500/10 text-rose-400 border border-rose-500/20">SL Hits: <strong id="ledgerSlCount">0</strong></span>
          </div>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="border-b border-slate-800 text-[11px] font-bold uppercase tracking-wider text-slate-400">
                <th class="py-3 px-3">Date / Time</th>
                <th class="py-3 px-3">Direction</th>
                <th class="py-3 px-3">TF</th>
                <th class="py-3 px-3">Entry</th>
                <th class="py-3 px-3">SL</th>
                <th class="py-3 px-3">TP1 / TP2</th>
                <th class="py-3 px-3">Outcome</th>
                <th class="py-3 px-3 text-right">Result (Pips)</th>
              </tr>
            </thead>
            <tbody id="historyTableBody" class="divide-y divide-slate-800/60 text-xs font-mono">
              <!-- Populated dynamically -->
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- VIEW 3: ADMIN SIGNAL PUBLISHER FORM                       -->
    <!-- ========================================================= -->
    <section id="viewAdmin" class="hidden">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- Form Column -->
        <div class="lg:col-span-7 bg-obsidian-900 border border-slate-800 rounded-2xl p-5 sm:p-6">
          <div class="flex flex-wrap items-center justify-between gap-3 pb-4 mb-5 border-b border-slate-800">
            <div>
              <span class="text-[11px] font-bold uppercase tracking-wider text-amber-400">Signal Broadcast Console</span>
              <h2 class="text-lg font-bold text-white mt-0.5">Publish New XAUUSD Signal</h2>
            </div>
            <button type="button" onclick="autoFillFromLivePrice()" class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/30 text-amber-300 text-xs font-semibold transition">
              <i data-lucide="wand-2" class="w-3.5 h-3.5"></i>
              Auto-fill from Live Price
            </button>
          </div>

          <form id="adminSignalForm" onsubmit="handlePublishSignal(event)" class="space-y-4">
            <!-- Direction Selector -->
            <div>
              <label class="block text-xs font-semibold text-slate-300 mb-2">Trade Direction</label>
              <div class="grid grid-cols-2 gap-3">
                <button type="button" id="btnDirBuy" onclick="setFormDirection('BUY')" class="py-3 px-4 rounded-xl font-bold text-sm border-2 border-emerald-500 bg-emerald-500/15 text-emerald-400 flex items-center justify-center gap-2 transition">
                  <i data-lucide="trending-up" class="w-4 h-4"></i>
                  BUY / LONG XAUUSD
                </button>
                <button type="button" id="btnDirSell" onclick="setFormDirection('SELL')" class="py-3 px-4 rounded-xl font-bold text-sm border border-slate-700 bg-obsidian-850 text-slate-400 hover:text-rose-400 flex items-center justify-center gap-2 transition">
                  <i data-lucide="trending-down" class="w-4 h-4"></i>
                  SELL / SHORT XAUUSD
                </button>
              </div>
              <input type="hidden" id="formDirection" value="BUY" />
            </div>

            <!-- Timeframe & Confidence -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="formTimeframe" class="block text-xs font-semibold text-slate-300 mb-1.5">Chart Timeframe</label>
                <select id="formTimeframe" class="w-full bg-obsidian-850 border border-slate-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-amber-500">
                  <option value="M5">M5 (5-Minute Scalp)</option>
                  <option value="M15" selected>M15 (15-Minute Intraday)</option>
                  <option value="H1">H1 (1-Hour Swing)</option>
                  <option value="H4">H4 (4-Hour Structure)</option>
                  <option value="D1">D1 (Daily Macro)</option>
                </select>
              </div>

              <div>
                <label for="formConfidence" class="block text-xs font-semibold text-slate-300 mb-1.5">Setup Confidence & Risk</label>
                <select id="formConfidence" class="w-full bg-obsidian-850 border border-slate-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-amber-500">
                  <option value="High (90%) • 1.5% Risk">High Confidence (90%) • 1.5% Risk</option>
                  <option value="Standard (80%) • 1.0% Risk" selected>Standard (80%) • 1.0% Risk</option>
                  <option value="Scalp (75%) • 0.5% Risk">Aggressive Scalp (75%) • 0.5% Risk</option>
                </select>
              </div>
            </div>

            <!-- Entry, SL, TP1, TP2 -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
              <div>
                <label for="formEntry" class="block text-xs font-semibold text-slate-300 mb-1.5">Entry Price</label>
                <input type="number" step="0.01" id="formEntry" required placeholder="2745.50" oninput="updateLivePreview()" class="w-full bg-obsidian-850 border border-slate-700 rounded-xl px-3 py-2.5 text-sm font-mono text-white focus:outline-none focus:border-amber-500" />
              </div>

              <div>
                <label for="formSL" class="block text-xs font-semibold text-rose-400 mb-1.5">Stop Loss (SL)</label>
                <input type="number" step="0.01" id="formSL" required placeholder="2739.00" oninput="updateLivePreview()" class="w-full bg-obsidian-850 border border-rose-500/40 rounded-xl px-3 py-2.5 text-sm font-mono text-rose-300 focus:outline-none focus:border-rose-500" />
              </div>

              <div>
                <label for="formTP1" class="block text-xs font-semibold text-emerald-400 mb-1.5">Take Profit 1</label>
                <input type="number" step="0.01" id="formTP1" required placeholder="2752.00" oninput="updateLivePreview()" class="w-full bg-obsidian-850 border border-emerald-500/40 rounded-xl px-3 py-2.5 text-sm font-mono text-emerald-300 focus:outline-none focus:border-emerald-500" />
              </div>

              <div>
                <label for="formTP2" class="block text-xs font-semibold text-emerald-400 mb-1.5">Take Profit 2</label>
                <input type="number" step="0.01" id="formTP2" required placeholder="2760.00" oninput="updateLivePreview()" class="w-full bg-obsidian-850 border border-emerald-500/40 rounded-xl px-3 py-2.5 text-sm font-mono text-emerald-300 focus:outline-none focus:border-emerald-500" />
              </div>
            </div>

            <!-- Analyst Note -->
            <div>
              <label for="formNote" class="block text-xs font-semibold text-slate-300 mb-1.5">Technical Confluence / Analyst Note</label>
              <textarea id="formNote" rows="2" placeholder="e.g., Bullish order block retest on M15 + London liquidity sweep. Move SL to breakeven after TP1." class="w-full bg-obsidian-850 border border-slate-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-amber-500"></textarea>
            </div>

            <!-- Validation Error Message -->
            <div id="formErrorBox" class="hidden p-3 rounded-xl bg-rose-500/10 border border-rose-500/30 text-rose-300 text-xs flex items-center gap-2">
              <i data-lucide="alert-circle" class="w-4 h-4 shrink-0"></i>
              <span id="formErrorText">Invalid SL/TP levels for selected direction.</span>
            </div>

            <!-- Submit Button -->
            <div class="pt-2 flex flex-col sm:flex-row items-center gap-3">
              <button type="submit" class="w-full sm:flex-1 py-3 px-5 rounded-xl bg-gradient-to-r from-amber-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 text-obsidian-950 font-extrabold text-sm shadow-lg shadow-amber-500/20 flex items-center justify-center gap-2 transition">
                <i data-lucide="send" class="w-4 h-4"></i>
                Publish Signal & Push Alert
              </button>
            </div>
          </form>
        </div>

        <!-- Live Preview & Webhook Payload Column -->
        <div class="lg:col-span-5 space-y-4">
          <div class="bg-obsidian-900 border border-slate-800 rounded-2xl p-5">
            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-3">Live Signal Preview & R:R Check</h3>
            <div id="adminPreviewCard" class="bg-obsidian-850 border border-slate-700/80 rounded-xl p-4 space-y-3">
              <div class="flex items-center justify-between">
                <span id="prevDirBadge" class="px-2.5 py-1 rounded-lg text-xs font-extrabold bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">BUY XAUUSD</span>
                <span id="prevRRBadge" class="text-xs font-mono font-bold text-amber-400">R:R 1 : 2.2</span>
              </div>
              <div class="grid grid-cols-2 gap-2 text-xs font-mono">
                <div class="bg-obsidian-900 p-2 rounded-lg border border-slate-800">
                  <span class="text-slate-400 block text-[10px]">ENTRY</span>
                  <span id="prevEntry" class="text-white font-bold">2745.50</span>
                </div>
                <div class="bg-obsidian-900 p-2 rounded-lg border border-rose-500/20">
                  <span class="text-rose-400 block text-[10px]">STOP LOSS</span>
                  <span id="prevSL" class="text-rose-300 font-bold">2739.00 (-65p)</span>
                </div>
                <div class="bg-obsidian-900 p-2 rounded-lg border border-emerald-500/20">
                  <span class="text-emerald-400 block text-[10px]">TP 1</span>
                  <span id="prevTP1" class="text-emerald-300 font-bold">2752.00 (+65p)</span>
                </div>
                <div class="bg-obsidian-900 p-2 rounded-lg border border-emerald-500/20">
                  <span class="text-emerald-400 block text-[10px]">TP 2</span>
                  <span id="prevTP2" class="text-emerald-300 font-bold">2760.00 (+145p)</span>
                </div>
              </div>
            </div>

            <!-- Simulated JSON Webhook Payload -->
            <div class="mt-4">
              <div class="flex items-center justify-between mb-1.5">
                <span class="text-[11px] font-semibold text-slate-400">FCM / Telegram Webhook Payload</span>
                <span class="text-[10px] font-mono text-emerald-400">JSON Ready</span>
              </div>
              <pre id="webhookJsonPreview" class="bg-obsidian-950 border border-slate-800 rounded-xl p-3 text-[11px] font-mono text-slate-300 overflow-x-auto leading-relaxed"></pre>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- Educational & Risk Disclaimer Footer -->
  <footer class="border-t border-slate-800/80 bg-obsidian-900/60 mt-10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-4 flex flex-col sm:flex-row items-center justify-between gap-3 text-[11px] text-slate-400">
      <p class="text-center sm:text-left leading-relaxed">
        <strong class="text-slate-300">Risk & Educational Disclaimer:</strong> Trading XAUUSD (Spot Gold) and leveraged CFDs carries a high level of risk. Signals shown in this prototype use simulated market ticks for educational and demonstration purposes only and do not constitute financial or investment advice.
      </p>
      <span class="font-mono text-slate-500 shrink-0">v1.0 MVP Prototype</span>
    </div>
  </footer>

  <script>
    // =========================================================================
    // STATE & INITIAL DATA
    // =========================================================================
    let currentGoldPrice = 2745.80; // Realistic XAUUSD spot price
    const referenceOpenPrice = 2727.25;
    let currentFilter = 'ALL';
    let currentTab = 'feed';
    let isAdminMode = false;
    let pushBannerTimeout = null;

    // Initial realistic XAUUSD signals
    let signals = [
      {
        id: 'SIG-106',
        direction: 'BUY',
        timeframe: 'M15',
        timestamp: '12 mins ago',
        status: 'ACTIVE', // ACTIVE, TP1 HIT, TP2 HIT, SL HIT, BREAKEVEN
        entry: 2742.50,
        sl: 2736.00,
        tp1: 2749.00,
        tp2: 2756.50,
        confidence: 'High (90%) • 1.5% Risk',
        note: 'M15 bullish fair value gap retest with London session liquidity sweep.',
        closedPips: null
      },
      {
        id: 'SIG-105',
        direction: 'SELL',
        timeframe: 'H1',
        timestamp: '48 mins ago',
        status: 'ACTIVE',
        entry: 2748.00,
        sl: 2755.00,
        tp1: 2740.00,
        tp2: 2732.00,
        confidence: 'Standard (80%) • 1.0% Risk',
        note: 'Rejection at H1 supply zone + bearish RSI divergence on 1H.',
        closedPips: null
      },
      {
        id: 'SIG-104',
        direction: 'BUY',
        timeframe: 'H4',
        timestamp: '2 hours ago',
        status: 'TP1 HIT',
        entry: 2734.00,
        sl: 2726.00,
        tp1: 2744.00,
        tp2: 2754.00,
        confidence: 'High (90%) • 1.5% Risk',
        note: 'TP1 secured (+100 pips). Stop loss trailed to breakeven for TP2 runner.',
        closedPips: 100.0
      },
      {
        id: 'SIG-103',
        direction: 'SELL',
        timeframe: 'M15',
        timestamp: 'Yesterday, 19:15',
        status: 'TP2 HIT',
        entry: 2751.00,
        sl: 2757.50,
        tp1: 2743.00,
        tp2: 2735.00,
        confidence: 'High (90%) • 1.5% Risk',
        note: 'Full target smash during NY afternoon pullback. Clean +160 pips.',
        closedPips: 160.0
      },
      {
        id: 'SIG-102',
        direction: 'BUY',
        timeframe: 'H1',
        timestamp: 'Yesterday, 14:30',
        status: 'SL HIT',
        entry: 2740.00,
        sl: 2733.50,
        tp1: 2748.00,
        tp2: 2756.00,
        confidence: 'Standard (80%) • 1.0% Risk',
        note: 'Stopped out on unexpected US yields spike. Risk strictly capped at -65 pips.',
        closedPips: -65.0
      },
      {
        id: 'SIG-101',
        direction: 'BUY',
        timeframe: 'H4',
        timestamp: '2 days ago',
        status: 'TP2 HIT',
        entry: 2712.00,
        sl: 2703.00,
        tp1: 2724.00,
        tp2: 2734.00,
        confidence: 'High (90%) • 1.5% Risk',
        note: 'Breakout above key psychological 2710 resistance. Full +220 pips captured.',
        closedPips: 220.0
      }
    ];

    // =========================================================================
    // HELPER FUNCTIONS (PIPS, R:R, CLIPBOARD, TOASTS)
    // =========================================================================
    // Standard Gold convention: 1 pip = $0.10 move (e.g., 2745.00 to 2746.00 = +10.0 pips)
    function calculatePips(direction, entry, targetPrice) {
      const diff = direction === 'BUY' ? (targetPrice - entry) : (entry - targetPrice);
      return Number((diff * 10).toFixed(1));
    }

    function calculateRR(direction, entry, sl, tp2) {
      const risk = Math.abs(entry - sl);
      const reward = Math.abs(tp2 - entry);
      if (risk === 0) return '1 : 0.0';
      return `1 : ${(reward / risk).toFixed(1)}`;
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toastContainer');
      const toast = document.createElement('div');
      const borderClass = type === 'success' ? 'border-emerald-500/40 text-emerald-300' : 'border-amber-500/40 text-amber-300';
      const iconName = type === 'success' ? 'check-circle-2' : 'info';

      toast.className = `pointer-events-auto flex items-center gap-2.5 bg-obsidian-850/95 backdrop-blur-md border ${borderClass} px-3.5 py-2.5 rounded-xl shadow-xl text-xs font-semibold transition-all duration-300`;
      toast.innerHTML = `<i data-lucide="${iconName}" class="w-4 h-4 shrink-0"></i><span>${message}</span>`;

      container.appendChild(toast);
      lucide.createIcons();

      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(8px)';
        setTimeout(() => toast.remove(), 300);
      }, 2600);
    }

    function copySignalLevels(signalId) {
      const sig = signals.find(s => s.id === signalId);
      if (!sig) return;

      const textToCopy = [
        `🏆 XAUUSD ${sig.direction} (${sig.timeframe})`,
        `📍 Entry: ${sig.entry.toFixed(2)}`,
        `🛑 SL: ${sig.sl.toFixed(2)}`,
        `🎯 TP1: ${sig.tp1.toFixed(2)}`,
        `🎯 TP2: ${sig.tp2.toFixed(2)}`,
        `📊 R:R ${calculateRR(sig.direction, sig.entry, sig.sl, sig.tp2)}`
      ].join('\n');

      // Use fallback textarea + execCommand('copy') for reliable iframe clipboard support
      const textArea = document.createElement('textarea');
      textArea.value = textToCopy;
      textArea.style.position = 'fixed';
      textArea.style.left = '-9999px';
      document.body.appendChild(textArea);
      textArea.select();
      try {
        document.execCommand('copy');
        showToast(`Copied ${sig.id} levels to clipboard!`);
      } catch (err) {
        showToast('Unable to copy levels', 'info');
      }
      document.body.removeChild(textArea);
    }

    function triggerPushNotification(title, body) {
      const banner = document.getElementById('pushNotificationBanner');
      document.getElementById('pushBannerTitle').textContent = title;
      document.getElementById('pushBannerBody').textContent = body;

      banner.classList.remove('hidden', 'push-banner-enter');
      void banner.offsetWidth; // trigger reflow
      banner.classList.add('push-banner-enter');

      if (pushBannerTimeout) clearTimeout(pushBannerTimeout);
      pushBannerTimeout = setTimeout(() => {
        dismissPushBanner();
      }, 5500);
    }

    function dismissPushBanner() {
      const banner = document.getElementById('pushNotificationBanner');
      banner.classList.add('hidden');
    }

    // =========================================================================
    // LIVE PRICE TICKER & SESSION CLOCK ENGINE
    // =========================================================================
    function updateTickerDisplay(prevPrice) {
      const midEl = document.getElementById('liveMidPrice');
      const bidEl = document.getElementById('liveBidPrice');
      const askEl = document.getElementById('liveAskPrice');
      const pctEl = document.getElementById('priceChangePct');
      const dirIconEl = document.getElementById('priceDirectionIcon');
      const tickerBox = document.getElementById('priceTickerBox');

      const spread = 0.30; // 3.0 pips spread
      const bid = currentGoldPrice - spread / 2;
      const ask = currentGoldPrice + spread / 2;
      const pctChange = ((currentGoldPrice - referenceOpenPrice) / referenceOpenPrice) * 100;

      midEl.textContent = currentGoldPrice.toFixed(2);
      bidEl.textContent = bid.toFixed(2);
      askEl.textContent = ask.toFixed(2);

      const isPositive = pctChange >= 0;
      pctEl.textContent = `${isPositive ? '+' : ''}${pctChange.toFixed(2)}%`;
      pctEl.className = `text-[11px] font-mono font-semibold px-1.5 py-0.2 rounded ${
        isPositive ? 'text-emerald-400 bg-emerald-500/10' : 'text-rose-400 bg-rose-500/10'
      }`;

      if (currentGoldPrice > prevPrice) {
        midEl.className = 'text-xl sm:text-2xl font-mono font-bold text-emerald-400 tracking-tight transition-colors';
        dirIconEl.textContent = '▲';
        dirIconEl.className = 'text-emerald-400 text-xs font-bold';
        tickerBox.classList.remove('tick-up', 'tick-down');
        void tickerBox.offsetWidth;
        tickerBox.classList.add('tick-up');
      } else if (currentGoldPrice < prevPrice) {
        midEl.className = 'text-xl sm:text-2xl font-mono font-bold text-rose-400 tracking-tight transition-colors';
        dirIconEl.textContent = '▼';
        dirIconEl.className = 'text-rose-400 text-xs font-bold';
        tickerBox.classList.remove('tick-up', 'tick-down');
        void tickerBox.offsetWidth;
        tickerBox.classList.add('tick-down');
      }

      updateStatsSummary();
      updateLivePnlOnly();
    }

    function simulateMarketTick() {
      const prev = currentGoldPrice;
      // Realistic small random walk (-0.45 to +0.45 USD)
      const delta = (Math.random() - 0.49) * 0.85;
      currentGoldPrice = Number((currentGoldPrice + delta).toFixed(2));
      updateTickerDisplay(prev);
    }

    function nudgeGoldPrice(amount) {
      const prev = currentGoldPrice;
      currentGoldPrice = Number((currentGoldPrice + amount).toFixed(2));
      updateTickerDisplay(prev);
      showToast(`Simulated Gold ${amount > 0 ? '+' : ''}$${amount.toFixed(2)} move`, 'info');
    }

    function updateUtcClock() {
      const now = new Date();
      const hours = String(now.getUTCHours()).padStart(2, '0');
      const mins = String(now.getUTCMinutes()).padStart(2, '0');
      const secs = String(now.getUTCSeconds()).padStart(2, '0');
      document.getElementById('utcClock').textContent = `${hours}:${mins}:${secs} UTC`;

      const h = now.getUTCHours();
      let session = 'Asian Session';
      if (h >= 7 && h < 12) session = 'London Session (High Vol)';
      else if (h >= 12 && h < 16) session = 'London / NY Overlap (Peak)';
      else if (h >= 16 && h < 21) session = 'New York Session';

      document.getElementById('marketSessionBadge').innerHTML = `<i data-lucide="globe" class="w-3 h-3"></i> ${session}`;
      lucide.createIcons();
    }

    // =========================================================================
    // NAVIGATION, ROLE SWITCHING & FILTERS
    // =========================================================================
    function switchRole(role) {
      isAdminMode = role === 'admin';

      // Desktop buttons
      const dTrader = document.getElementById('desktopRoleTrader');
      const dAdmin = document.getElementById('desktopRoleAdmin');
      // Mobile buttons
      const mTrader = document.getElementById('mobileRoleTrader');
      const mAdmin = document.getElementById('mobileRoleAdmin');
      const adminHint = document.getElementById('adminModeHint');

      if (isAdminMode) {
        dAdmin.className = 'flex items-center gap-1.5 px-3.5 py-2 rounded-lg text-xs font-bold transition-all bg-amber-500 text-obsidian-950 shadow-md';
        dTrader.className = 'flex items-center gap-1.5 px-3.5 py-2 rounded-lg text-xs font-bold transition-all text-slate-300 hover:text-white';
        mAdmin.className = 'px-2.5 py-1.5 rounded-lg text-xs font-semibold transition-all bg-amber-500 text-obsidian-950 shadow';
        mTrader.className = 'px-2.5 py-1.5 rounded-lg text-xs font-semibold transition-all text-slate-300 hover:text-white';
        adminHint.classList.remove('hidden');
        adminHint.classList.add('inline-flex');
        switchTab('admin');
      } else {
        dTrader.className = 'flex items-center gap-1.5 px-3.5 py-2 rounded-lg text-xs font-bold transition-all bg-amber-500 text-obsidian-950 shadow-md';
        dAdmin.className = 'flex items-center gap-1.5 px-3.5 py-2 rounded-lg text-xs font-bold transition-all text-slate-300 hover:text-white';
        mTrader.className = 'px-2.5 py-1.5 rounded-lg text-xs font-semibold transition-all bg-amber-500 text-obsidian-950 shadow';
        mAdmin.className = 'px-2.5 py-1.5 rounded-lg text-xs font-semibold transition-all text-slate-300 hover:text-white';
        adminHint.classList.add('hidden');
        adminHint.classList.remove('inline-flex');
        switchTab('feed');
      }
      renderSignals();
    }

    function switchTab(tabName) {
      currentTab = tabName;
      const views = {
        feed: document.getElementById('viewFeed'),
        history: document.getElementById('viewHistory'),
        admin: document.getElementById('viewAdmin')
      };
      const buttons = {
        feed: document.getElementById('tabBtnFeed'),
        history: document.getElementById('tabBtnHistory'),
        admin: document.getElementById('tabBtnAdmin')
      };

      Object.keys(views).forEach(key => {
        if (key === tabName) {
          views[key].classList.remove('hidden');
          buttons[key].className = 'flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold transition-all bg-obsidian-800 text-amber-400 border border-amber-500/30 shrink-0';
        } else {
          views[key].classList.add('hidden');
          buttons[key].className = 'flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold transition-all text-slate-400 hover:text-white hover:bg-obsidian-900 shrink-0';
        }
      });

      if (tabName === 'history') renderHistoryTable();
      if (tabName === 'admin') updateLivePreview();
    }

    function setFilter(filterVal) {
      currentFilter = filterVal;
      document.querySelectorAll('.filter-pill').forEach(btn => {
        const isSelected = btn.getAttribute('data-filter') === filterVal;
        if (isSelected) {
          btn.className = 'filter-pill px-3.5 py-1.5 rounded-full text-xs font-semibold bg-amber-500 text-obsidian-950 transition';
        } else {
          btn.className = 'filter-pill px-3.5 py-1.5 rounded-full text-xs font-semibold bg-obsidian-900 text-slate-300 border border-slate-800 hover:border-slate-700 transition';
        }
      });
      renderSignals();
    }

    // =========================================================================
    // SIGNAL CARD RENDERING & STATUS UPDATES
    // =========================================================================
    function getStatusBadgeStyle(status) {
      switch (status) {
        case 'ACTIVE':
          return 'bg-sky-500/15 text-sky-400 border-sky-500/30';
        case 'TP1 HIT':
          return 'bg-emerald-500/15 text-emerald-400 border-emerald-500/30';
        case 'TP2 HIT':
          return 'bg-emerald-500/25 text-emerald-300 border-emerald-400/40';
        case 'SL HIT':
          return 'bg-rose-500/15 text-rose-400 border-rose-500/30';
        case 'BREAKEVEN':
          return 'bg-amber-500/15 text-amber-300 border-amber-500/30';
        default:
          return 'bg-slate-800 text-slate-300 border-slate-700';
      }
    }

    function updateSignalStatus(signalId, newStatus) {
      const sig = signals.find(s => s.id === signalId);
      if (!sig) return;

      sig.status = newStatus;
      if (newStatus === 'TP1 HIT') {
        sig.closedPips = calculatePips(sig.direction, sig.entry, sig.tp1);
      } else if (newStatus === 'TP2 HIT') {
        sig.closedPips = calculatePips(sig.direction, sig.entry, sig.tp2);
      } else if (newStatus === 'SL HIT') {
        sig.closedPips = calculatePips(sig.direction, sig.entry, sig.sl);
      } else if (newStatus === 'BREAKEVEN') {
        sig.closedPips = 0.0;
      } else if (newStatus === 'ACTIVE') {
        sig.closedPips = null;
      }

      renderSignals();
      renderHistoryTable();
      updateStatsSummary();
      showToast(`${sig.id} marked as ${newStatus}`);

      if (newStatus !== 'ACTIVE') {
        triggerPushNotification(
          `UPDATE: XAUUSD ${sig.direction} — ${newStatus}`,
          `${sig.id} (${sig.timeframe}) • Result: ${sig.closedPips >= 0 ? '+' : ''}${sig.closedPips.toFixed(1)} pips`
        );
      }
    }

    function updateLivePnlOnly() {
      signals.forEach(sig => {
        const pnlEl = document.getElementById(`pnl-${sig.id}`);
        if (!pnlEl) return;

        const isActive = sig.status === 'ACTIVE' || sig.status === 'TP1 HIT';
        const pips = isActive
          ? calculatePips(sig.direction, sig.entry, currentGoldPrice)
          : (sig.closedPips ?? 0);

        const isPositive = pips >= 0;
        pnlEl.textContent = `${isPositive ? '+' : ''}${pips.toFixed(1)} pips`;
        pnlEl.className = `font-mono font-bold text-sm ${isPositive ? 'text-emerald-400' : 'text-rose-400'}`;
      });
    }

    function renderSignals() {
      const grid = document.getElementById('signalsGrid');
      const filtered = signals.filter(sig => {
        if (currentFilter === 'ALL') return true;
        if (currentFilter === 'ACTIVE') return sig.status === 'ACTIVE' || sig.status === 'TP1 HIT';
        if (currentFilter === 'CLOSED') return sig.status === 'TP2 HIT' || sig.status === 'SL HIT' || sig.status === 'BREAKEVEN';
        if (currentFilter === 'BUY') return sig.direction === 'BUY';
        if (currentFilter === 'SELL') return sig.direction === 'SELL';
        return true;
      });

      document.getElementById('feedBadgeCount').textContent = signals.length;

      if (filtered.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full bg-obsidian-900 border border-slate-800 rounded-2xl p-10 text-center">
            <p class="text-sm font-semibold text-slate-300">No XAUUSD signals match this filter.</p>
            <button onclick="setFilter('ALL')" class="mt-3 px-4 py-2 rounded-xl bg-amber-500/15 text-amber-400 text-xs font-semibold hover:bg-amber-500/25 transition">
              Reset Filter
            </button>
          </div>
        `;
        return;
      }

      grid.innerHTML = filtered.map(sig => {
        const isBuy = sig.direction === 'BUY';
        const isActive = sig.status === 'ACTIVE' || sig.status === 'TP1 HIT';
        const livePips = isActive
          ? calculatePips(sig.direction, sig.entry, currentGoldPrice)
          : (sig.closedPips ?? 0);

        const slPips = Math.abs(calculatePips(sig.direction, sig.entry, sig.sl));
        const tp1Pips = Math.abs(calculatePips(sig.direction, sig.entry, sig.tp1));
        const tp2Pips = Math.abs(calculatePips(sig.direction, sig.entry, sig.tp2));
        const rrRatio = calculateRR(sig.direction, sig.entry, sig.sl, sig.tp2);

        return `
          <article class="bg-obsidian-900 border ${isActive ? 'border-slate-800 hover:border-amber-500/40' : 'border-slate-800/60 opacity-90'} rounded-2xl p-4 sm:p-5 flex flex-col justify-between transition-all shadow-lg shadow-black/30">
            <div>
              <!-- Card Header: Direction, Timeframe, Status -->
              <div class="flex items-center justify-between gap-2 mb-3">
                <div class="flex items-center gap-2">
                  <span class="px-2.5 py-1 rounded-lg text-xs font-extrabold tracking-wide flex items-center gap-1 ${
                    isBuy
                      ? 'bg-emerald-500/15 text-emerald-400 border border-emerald-500/30'
                      : 'bg-rose-500/15 text-rose-400 border border-rose-500/30'
                  }">
                    <i data-lucide="${isBuy ? 'arrow-up-right' : 'arrow-down-right'}" class="w-3.5 h-3.5"></i>
                    ${sig.direction}
                  </span>
                  <span class="px-2 py-1 rounded-lg text-[11px] font-mono font-bold bg-obsidian-800 text-slate-300 border border-slate-700/70">
                    ${sig.timeframe}
                  </span>
                  <span class="text-[11px] font-mono text-slate-500">${sig.id}</span>
                </div>

                <span class="px-2.5 py-1 rounded-full text-[10px] font-extrabold uppercase tracking-wider border ${getStatusBadgeStyle(sig.status)}">
                  ${sig.status === 'ACTIVE' ? '● ACTIVE' : sig.status}
                </span>
              </div>

              <!-- Live Floating / Closed P&L Bar -->
              <div class="flex items-center justify-between bg-obsidian-950/90 border border-slate-800/80 rounded-xl px-3.5 py-2.5 mb-3">
                <div>
                  <span class="text-[10px] uppercase tracking-wider text-slate-400 block">
                    ${isActive ? 'Live Floating P&L' : 'Realized Result'}
                  </span>
                  <span id="pnl-${sig.id}" class="font-mono font-bold text-sm ${livePips >= 0 ? 'text-emerald-400' : 'text-rose-400'}">
                    ${livePips >= 0 ? '+' : ''}${livePips.toFixed(1)} pips
                  </span>
                </div>
                <div class="text-right">
                  <span class="text-[10px] uppercase tracking-wider text-slate-400 block">Risk : Reward</span>
                  <span class="font-mono font-bold text-xs text-amber-400">${rrRatio}</span>
                </div>
              </div>

              <!-- Entry / SL / TP1 / TP2 Levels Grid -->
              <div class="grid grid-cols-2 gap-2.5 mb-3 font-mono">
                <div class="bg-obsidian-850 border border-slate-800 rounded-xl p-2.5">
                  <div class="flex items-center justify-between text-[10px] text-slate-400 mb-0.5">
                    <span>ENTRY PRICE</span>
                    <i data-lucide="crosshair" class="w-3 h-3 text-amber-400"></i>
                  </div>
                  <div class="text-sm font-bold text-white">${sig.entry.toFixed(2)}</div>
                </div>

                <div class="bg-obsidian-850 border border-rose-500/20 rounded-xl p-2.5">
                  <div class="flex items-center justify-between text-[10px] text-rose-400 mb-0.5">
                    <span>STOP LOSS</span>
                    <span>-${slPips.toFixed(0)}p</span>
                  </div>
                  <div class="text-sm font-bold text-rose-300">${sig.sl.toFixed(2)}</div>
                </div>

                <div class="bg-obsidian-850 border border-emerald-500/20 rounded-xl p-2.5">
                  <div class="flex items-center justify-between text-[10px] text-emerald-400 mb-0.5">
                    <span>TAKE PROFIT 1</span>
                    <span>+${tp1Pips.toFixed(0)}p</span>
                  </div>
                  <div class="text-sm font-bold text-emerald-300">${sig.tp1.toFixed(2)}</div>
                </div>

                <div class="bg-obsidian-850 border border-emerald-500/20 rounded-xl p-2.5">
                  <div class="flex items-center justify-between text-[10px] text-emerald-400 mb-0.5">
                    <span>TAKE PROFIT 2</span>
                    <span>+${tp2Pips.toFixed(0)}p</span>
                  </div>
                  <div class="text-sm font-bold text-emerald-300">${sig.tp2.toFixed(2)}</div>
                </div>
              </div>

              <!-- Analyst Note -->
              <p class="text-xs text-slate-400 bg-obsidian-850/60 border border-slate-800/60 rounded-xl p-2.5 leading-relaxed mb-3">
                ${sig.note}
              </p>
            </div>

            <!-- Card Footer: Timestamp, Copy Levels & Quick Status Controls -->
            <div class="pt-3 border-t border-slate-800/80 space-y-2.5">
              <div class="flex items-center justify-between gap-2">
                <span class="text-[11px] text-slate-500 flex items-center gap-1">
                  <i data-lucide="clock" class="w-3 h-3"></i>
                  ${sig.timestamp}
                </span>

                <button onclick="copySignalLevels('${sig.id}')" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-obsidian-800 hover:bg-obsidian-700 border border-slate-700 text-xs font-semibold text-slate-200 transition">
                  <i data-lucide="copy" class="w-3.5 h-3.5 text-amber-400"></i>
                  Copy Levels
                </button>
              </div>

              <!-- Quick Status Update Controls (Always accessible for easy prototype testing, highlighted in Admin mode) -->
              <div class="pt-2 border-t border-slate-800/50">
                <div class="flex items-center justify-between mb-1.5">
                  <span class="text-[10px] font-bold uppercase tracking-wider ${isAdminMode ? 'text-amber-400' : 'text-slate-500'}">
                    ${isAdminMode ? 'Admin Trade Management:' : 'Simulate Trade Outcome:'}
                  </span>
                </div>
                <div class="grid grid-cols-4 gap-1.5">
                  <button onclick="updateSignalStatus('${sig.id}', 'TP1 HIT')" class="py-1.5 px-1 rounded-lg bg-emerald-500/10 hover:bg-emerald-500/20 border border-emerald-500/25 text-emerald-400 text-[10px] font-bold transition">
                    TP1 Hit
                  </button>
                  <button onclick="updateSignalStatus('${sig.id}', 'TP2 HIT')" class="py-1.5 px-1 rounded-lg bg-emerald-500/15 hover:bg-emerald-500/25 border border-emerald-500/35 text-emerald-300 text-[10px] font-bold transition">
                    TP2 Hit
                  </button>
                  <button onclick="updateSignalStatus('${sig.id}', 'SL HIT')" class="py-1.5 px-1 rounded-lg bg-rose-500/10 hover:bg-rose-500/20 border border-rose-500/25 text-rose-400 text-[10px] font-bold transition">
                    SL Hit
                  </button>
                  <button onclick="updateSignalStatus('${sig.id}', 'BREAKEVEN')" class="py-1.5 px-1 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-300 text-[10px] font-bold transition">
                    Close BE
                  </button>
                </div>
              </div>
            </div>
          </article>
        `;
      }).join('');

      lucide.createIcons();
    }

    // =========================================================================
    // PERFORMANCE STATS & HISTORY LEDGER
    // =========================================================================
    function updateStatsSummary() {
      const closedSignals = signals.filter(s => s.status !== 'ACTIVE');
      const wins = closedSignals.filter(s => s.status === 'TP1 HIT' || s.status === 'TP2 HIT').length;
      const losses = closedSignals.filter(s => s.status === 'SL HIT').length;

      // Baseline historical wins + current ledger
      const totalWins = 7 + wins;
      const totalLosses = 1 + losses;
      const winRate = ((totalWins / (totalWins + totalLosses)) * 100).toFixed(1);

      const realizedPips = closedSignals.reduce((acc, s) => acc + (s.closedPips || 0), 0);
      const totalNetPips = 430.0 + realizedPips;

      const activeSignals = signals.filter(s => s.status === 'ACTIVE' || s.status === 'TP1 HIT');
      const floatingPips = activeSignals.reduce((acc, s) => acc + calculatePips(s.direction, s.entry, currentGoldPrice), 0);

      document.getElementById('statWinRate').textContent = `${winRate}%`;
      document.getElementById('statWinRecord').textContent = `${totalWins} Wins • ${totalLosses} Losses`;
      document.getElementById('statNetPips').textContent = `${totalNetPips >= 0 ? '+' : ''}${totalNetPips.toFixed(1)}`;
      document.getElementById('statActiveCount').textContent = activeSignals.length;

      const floatingEl = document.getElementById('statFloatingPips');
      floatingEl.textContent = `Floating: ${floatingPips >= 0 ? '+' : ''}${floatingPips.toFixed(1)} pips`;
      floatingEl.className = `text-[11px] font-mono mt-0.5 ${floatingPips >= 0 ? 'text-emerald-400' : 'text-rose-400'}`;
    }

    function renderHistoryTable() {
      const tbody = document.getElementById('historyTableBody');
      const closed = signals.filter(s => s.status !== 'ACTIVE');

      const tpCount = closed.filter(s => s.status.includes('TP')).length;
      const slCount = closed.filter(s => s.status === 'SL HIT').length;
      document.getElementById('ledgerTpCount').textContent = tpCount;
      document.getElementById('ledgerSlCount').textContent = slCount;

      tbody.innerHTML = closed.map(sig => {
        const pips = sig.closedPips ?? 0;
        const isPos = pips >= 0;
        return `
          <tr class="hover:bg-obsidian-850/60 transition">
            <td class="py-3 px-3 text-slate-400">${sig.timestamp}</td>
            <td class="py-3 px-3 font-bold ${sig.direction === 'BUY' ? 'text-emerald-400' : 'text-rose-400'}">${sig.direction}</td>
            <td class="py-3 px-3 text-slate-300">${sig.timeframe}</td>
            <td class="py-3 px-3 text-white">${sig.entry.toFixed(2)}</td>
            <td class="py-3 px-3 text-rose-300">${sig.sl.toFixed(2)}</td>
            <td class="py-3 px-3 text-emerald-300">${sig.tp1.toFixed(2)} / ${sig.tp2.toFixed(2)}</td>
            <td class="py-3 px-3">
              <span class="px-2 py-0.5 rounded-full text-[10px] font-bold border ${getStatusBadgeStyle(sig.status)}">${sig.status}</span>
            </td>
            <td class="py-3 px-3 text-right font-bold ${isPos ? 'text-emerald-400' : 'text-rose-400'}">
              ${isPos ? '+' : ''}${pips.toFixed(1)}
            </td>
          </tr>
        `;
      }).join('');
    }

    // =========================================================================
    // ADMIN PUBLISHER FORM LOGIC
    // =========================================================================
    function setFormDirection(dir) {
      document.getElementById('formDirection').value = dir;
      const btnBuy = document.getElementById('btnDirBuy');
      const btnSell = document.getElementById('btnDirSell');

      if (dir === 'BUY') {
        btnBuy.className = 'py-3 px-4 rounded-xl font-bold text-sm border-2 border-emerald-500 bg-emerald-500/15 text-emerald-400 flex items-center justify-center gap-2 transition';
        btnSell.className = 'py-3 px-4 rounded-xl font-bold text-sm border border-slate-700 bg-obsidian-850 text-slate-400 hover:text-rose-400 flex items-center justify-center gap-2 transition';
      } else {
        btnSell.className = 'py-3 px-4 rounded-xl font-bold text-sm border-2 border-rose-500 bg-rose-500/15 text-rose-400 flex items-center justify-center gap-2 transition';
        btnBuy.className = 'py-3 px-4 rounded-xl font-bold text-sm border border-slate-700 bg-obsidian-850 text-slate-400 hover:text-emerald-400 flex items-center justify-center gap-2 transition';
      }
      autoFillFromLivePrice();
    }

    function autoFillFromLivePrice() {
      const dir = document.getElementById('formDirection').value;
      const entry = Number(currentGoldPrice.toFixed(2));

      if (dir === 'BUY') {
        document.getElementById('formEntry').value = entry.toFixed(2);
        document.getElementById('formSL').value = (entry - 6.50).toFixed(2);
        document.getElementById('formTP1').value = (entry + 7.00).toFixed(2);
        document.getElementById('formTP2').value = (entry + 15.00).toFixed(2);
        document.getElementById('formNote').value = 'Intraday demand zone bounce with bullish momentum confirmation. Move SL to BE at TP1.';
      } else {
        document.getElementById('formEntry').value = entry.toFixed(2);
        document.getElementById('formSL').value = (entry + 6.50).toFixed(2);
        document.getElementById('formTP1').value = (entry - 7.00).toFixed(2);
        document.getElementById('formTP2').value = (entry - 15.00).toFixed(2);
        document.getElementById('formNote').value = 'Supply resistance rejection + liquidity sweep above session highs. Manage 1% risk.';
      }
      updateLivePreview();
    }

    function updateLivePreview() {
      const dir = document.getElementById('formDirection').value;
      const tf = document.getElementById('formTimeframe').value;
      const entry = parseFloat(document.getElementById('formEntry').value) || currentGoldPrice;
      const sl = parseFloat(document.getElementById('formSL').value) || (dir === 'BUY' ? entry - 6.5 : entry + 6.5);
      const tp1 = parseFloat(document.getElementById('formTP1').value) || (dir === 'BUY' ? entry + 7 : entry - 7);
      const tp2 = parseFloat(document.getElementById('formTP2').value) || (dir === 'BUY' ? entry + 15 : entry - 15);

      const slPips = Math.abs(calculatePips(dir, entry, sl)).toFixed(0);
      const tp1Pips = Math.abs(calculatePips(dir, entry, tp1)).toFixed(0);
      const tp2Pips = Math.abs(calculatePips(dir, entry, tp2)).toFixed(0);
      const rr = calculateRR(dir, entry, sl, tp2);

      const badge = document.getElementById('prevDirBadge');
      badge.textContent = `${dir} XAUUSD (${tf})`;
      badge.className = `px-2.5 py-1 rounded-lg text-xs font-extrabold border ${
        dir === 'BUY'
          ? 'bg-emerald-500/15 text-emerald-400 border-emerald-500/30'
          : 'bg-rose-500/15 text-rose-400 border-rose-500/30'
      }`;

      document.getElementById('prevRRBadge').textContent = `R:R ${rr}`;
      document.getElementById('prevEntry').textContent = entry.toFixed(2);
      document.getElementById('prevSL').textContent = `${sl.toFixed(2)} (-${slPips}p)`;
      document.getElementById('prevTP1').textContent = `${tp1.toFixed(2)} (+${tp1Pips}p)`;
      document.getElementById('prevTP2').textContent = `${tp2.toFixed(2)} (+${tp2Pips}p)`;

      const payload = {
        symbol: 'XAUUSD',
        action: dir,
        timeframe: tf,
        entry: Number(entry.toFixed(2)),
        stop_loss: Number(sl.toFixed(2)),
        take_profit: [Number(tp1.toFixed(2)), Number(tp2.toFixed(2))],
        risk_reward: rr,
        push_topic: 'xauusd_vip_alerts'
      };
      document.getElementById('webhookJsonPreview').textContent = JSON.stringify(payload, null, 2);
    }

    function handlePublishSignal(event) {
      event.preventDefault();
      const dir = document.getElementById('formDirection').value;
      const tf = document.getElementById('formTimeframe').value;
      const confidence = document.getElementById('formConfidence').value;
      const entry = parseFloat(document.getElementById('formEntry').value);
      const sl = parseFloat(document.getElementById('formSL').value);
      const tp1 = parseFloat(document.getElementById('formTP1').value);
      const tp2 = parseFloat(document.getElementById('formTP2').value);
      const note = document.getElementById('formNote').value.trim() || 'Technical setup confirmed. Follow strict risk management.';

      const errorBox = document.getElementById('formErrorBox');
      const errorText = document.getElementById('formErrorText');

      // Validate logical price hierarchy
      if (dir === 'BUY' && !(sl < entry && tp1 > entry && tp2 >= tp1)) {
        errorText.textContent = 'For a BUY signal, Stop Loss must be below Entry, and TP1/TP2 must be above Entry.';
        errorBox.classList.remove('hidden');
        return;
      }
      if (dir === 'SELL' && !(sl > entry && tp1 < entry && tp2 <= tp1)) {
        errorText.textContent = 'For a SELL signal, Stop Loss must be above Entry, and TP1/TP2 must be below Entry.';
        errorBox.classList.remove('hidden');
        return;
      }

      errorBox.classList.add('hidden');

      const nextNum = 101 + signals.length;
      const newSignal = {
        id: `SIG-${nextNum}`,
        direction: dir,
        timeframe: tf,
        timestamp: 'Just now',
        status: 'ACTIVE',
        entry,
        sl,
        tp1,
        tp2,
        confidence,
        note,
        closedPips: null
      };

      signals.unshift(newSignal);
      switchTab('feed');
      setFilter('ALL');
      updateStatsSummary();

      triggerPushNotification(
        `NEW XAUUSD ${dir} SIGNAL (${tf})`,
        `Entry: ${entry.toFixed(2)} | SL: ${sl.toFixed(2)} | TP1: ${tp1.toFixed(2)}`
      );
      showToast(`Signal ${newSignal.id} broadcasted to live feed!`);
    }

    // =========================================================================
    // INITIALIZATION ON WINDOW LOAD
    // =========================================================================
    window.onload = function () {
      lucide.createIcons();
      autoFillFromLivePrice();
      renderSignals();
      renderHistoryTable();
      updateStatsSummary();
      updateUtcClock();

      // Start live simulated gold market ticks & UTC clock
      setInterval(simulateMarketTick, 1800);
      setInterval(updateUtcClock, 1000);
    };
  </script>
</body>
</html>
