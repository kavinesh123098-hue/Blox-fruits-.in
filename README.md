# Blox-fruits-.in

<!doctype html>
<html lang="en" class="dark">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>BloxMatcher // Trade Matcher &amp; Value Checker</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap"
      rel="stylesheet"
    />
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
      tailwind.config = {
        darkMode: 'class',
        theme: {
          extend: {
            fontFamily: {
              sans: ['"Plus Jakarta Sans"', 'Inter', 'system-ui', 'sans-serif'],
              mono: ['"JetBrains Mono"', 'monospace'],
            },
          },
        },
      };
    </script>
    <style>
      body {
        background: #0b0e14;
        color: #f1f5f9;
        overflow-x: hidden;
      }
      ::-webkit-scrollbar {
        width: 8px;
        height: 8px;
      }
      ::-webkit-scrollbar-track {
        background: #0b0e14;
      }
      ::-webkit-scrollbar-thumb {
        background: #242c3d;
        border-radius: 999px;
      }
      ::-webkit-scrollbar-thumb:hover {
        background: #334155;
      }
      .glass-card {
        background: rgba(21, 26, 36, 0.88);
        backdrop-filter: blur(14px);
      }
    </style>
  </head>
  <body class="min-h-screen flex flex-col selection:bg-indigo-500/30 selection:text-indigo-200">
    <!-- Toast -->
    <div
      id="toast"
      class="fixed bottom-5 right-5 z-50 hidden items-center gap-2.5 bg-[#151A24]/95 border border-indigo-500/50 text-slate-100 px-4 py-3 rounded-xl shadow-2xl text-sm font-medium"
    >
      <span id="toast-text"></span>
    </div>

    <!-- Sticky Top Navbar -->
    <header class="sticky top-0 z-40 bg-[#0B0E14]/90 backdrop-blur-xl border-b border-slate-800/80">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
        <button
          type="button"
          onclick="switchTab('matcher')"
          class="flex items-center gap-2.5 text-left shrink-0 group"
        >
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-red-500 via-pink-500 to-amber-500 p-[1px]">
            <div class="w-full h-full bg-[#151A24] rounded-[11px] flex items-center justify-center text-lg">
              ⚖️
            </div>
          </div>
          <div>
            <span class="font-extrabold tracking-tight text-lg text-white">
              BLOX<span class="text-red-500">MATCHER</span>
            </span>
            <span class="hidden sm:inline-block ml-2 text-[10px] font-mono uppercase tracking-wider px-1.5 py-0.5 rounded bg-amber-500/10 text-amber-300 border border-amber-500/30">
              2026 META
            </span>
          </div>
        </button>

        <!-- 2-Tab Switcher (Desktop) -->
        <nav class="hidden md:flex items-center bg-[#151A24] p-1 rounded-xl border border-slate-800">
          <button
            id="tab-matcher"
            type="button"
            onclick="switchTab('matcher')"
            class="px-4 py-2 rounded-lg text-sm font-semibold transition bg-indigo-600 text-white shadow"
          >
            Trade Matcher
          </button>
          <button
            id="tab-values"
            type="button"
            onclick="switchTab('values')"
            class="px-4 py-2 rounded-lg text-sm font-semibold transition text-slate-400 hover:text-slate-200"
          >
            Value Checker
          </button>
        </nav>

        <!-- Quick Search + Mobile Menu Button -->
        <div class="flex items-center gap-2">
          <div class="relative w-44 sm:w-60">
            <input
              id="quick-search"
              type="text"
              oninput="handleQuickSearch(this.value)"
              placeholder="Quick search item..."
              class="w-full bg-[#151A24] border border-slate-800 focus:border-indigo-500 rounded-xl px-3.5 py-1.5 text-sm text-slate-200 placeholder-slate-500 outline-none"
            />
          </div>
          <button
            type="button"
            onclick="toggleMobileMenu()"
            aria-label="Toggle navigation"
            class="md:hidden px-3 py-1.5 rounded-xl bg-[#151A24] border border-slate-800 text-slate-300 text-sm font-semibold"
          >
            Menu
          </button>
        </div>
      </div>

      <!-- Mobile Drawer -->
      <div id="mobile-menu" class="hidden md:hidden border-t border-slate-800 bg-[#0B0E14] px-4 py-3 space-y-2">
        <button
          type="button"
          onclick="switchTab('matcher'); toggleMobileMenu(false);"
          class="w-full text-left px-3.5 py-2.5 rounded-xl text-sm font-semibold bg-[#151A24] text-white border border-slate-700"
        >
          Trade Matcher
        </button>
        <button
          type="button"
          onclick="switchTab('values'); toggleMobileMenu(false);"
          class="w-full text-left px-3.5 py-2.5 rounded-xl text-sm font-semibold bg-[#151A24] text-slate-300 border border-slate-800"
        >
          Value Checker
        </button>
      </div>
    </header>

    <!-- Main Container -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 space-y-8">
      <!-- ==================== VIEW 1: TRADE MATCHER ==================== -->
      <section id="view-matcher" class="space-y-6">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight text-white">
              Blox Fruits Trade Matcher &amp; W/F/L Engine
            </h1>
            <p class="text-sm text-slate-400 mt-0.5">
              Compare offers, validate the 40% Beli rule, detect downgrades, and auto-match fair counter-trades.
            </p>
          </div>
          <div class="flex items-center gap-2.5">
            <button
              type="button"
              onclick="resetTrade()"
              class="px-3.5 py-2 rounded-xl bg-[#151A24] hover:bg-[#1C2331] border border-slate-800 text-xs sm:text-sm font-semibold text-slate-300 transition"
            >
              Reset Trade
            </button>
            <button
              id="copy-summary-btn"
              type="button"
              onclick="copyTradeSummary()"
              class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-xs sm:text-sm font-semibold text-white shadow-lg shadow-indigo-600/25 transition"
            >
              Copy Trade Summary
            </button>
          </div>
        </div>

        <!-- Verdict + 40% Beli Rule Banner -->
        <div
          id="verdict-banner"
          class="glass-card border border-slate-800 rounded-2xl p-4 sm:p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-4"
        >
          <div class="flex items-center gap-4">
            <div class="px-4 py-2 rounded-xl bg-[#0B0E14] border border-slate-800">
              <span class="text-[10px] font-mono uppercase tracking-widest text-slate-400 block">Verdict</span>
              <span id="verdict-label" class="text-xl sm:text-2xl font-black text-slate-400">FAIR</span>
            </div>
            <div>
              <div class="text-xs text-slate-400">Value Difference</div>
              <div id="verdict-diff" class="font-mono font-bold text-base sm:text-lg text-slate-200">0 (0.0%)</div>
            </div>
          </div>

          <div id="beli-rule-badge" class="px-3.5 py-2.5 rounded-xl border text-xs font-medium bg-emerald-500/10 border-emerald-500/30 text-emerald-300">
            <span id="beli-rule-title" class="font-bold block">40% Beli Rule: Checking...</span>
            <span id="beli-rule-sub" class="text-[11px] opacity-85"></span>
          </div>
        </div>

        <!-- Downgrade Warning -->
        <div
          id="downgrade-warning"
          class="hidden items-start gap-3 bg-amber-500/10 border border-amber-500/40 text-amber-200 rounded-2xl p-4 text-xs sm:text-sm"
        >
          <span class="text-lg leading-none">🛡️</span>
          <div>
            <span class="font-bold text-amber-300 block">High-Demand Downgrade Warning</span>
            <span id="downgrade-warning-text"></span>
          </div>
        </div>

        <!-- Two-Column Offer Board -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <!-- Your Offer -->
          <div class="glass-card border border-slate-800 rounded-2xl p-5 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between pb-3.5 mb-4 border-b border-slate-800">
                <div>
                  <h2 class="font-extrabold text-lg text-sky-400">Your Offer</h2>
                  <p class="text-xs text-slate-400">Items you are giving (up to 6 slots)</p>
                </div>
                <span id="your-slot-count" class="text-xs font-mono bg-[#0B0E14] border border-slate-800 px-2.5 py-1 rounded-lg text-slate-400">
                  0 / 6 Slots
                </span>
              </div>
              <div id="your-slots" class="grid grid-cols-2 sm:grid-cols-3 gap-3"></div>
            </div>
            <div class="mt-5 pt-4 border-t border-slate-800 grid grid-cols-2 gap-3 bg-[#0B0E14] rounded-xl p-3.5">
              <div>
                <span class="text-[11px] text-slate-400 block">Trade Value</span>
                <span id="your-total-val" class="font-mono font-extrabold text-lg text-white">0</span>
              </div>
              <div class="text-right">
                <span class="text-[11px] text-slate-400 block">Beli Total</span>
                <span id="your-total-beli" class="font-mono font-bold text-sm text-emerald-400">$0</span>
              </div>
            </div>
          </div>

          <!-- Their Offer -->
          <div class="glass-card border border-slate-800 rounded-2xl p-5 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between pb-3.5 mb-4 border-b border-slate-800">
                <div>
                  <h2 class="font-extrabold text-lg text-purple-400">Their Offer</h2>
                  <p class="text-xs text-slate-400">Items you receive (up to 6 slots)</p>
                </div>
                <span id="their-slot-count" class="text-xs font-mono bg-[#0B0E14] border border-slate-800 px-2.5 py-1 rounded-lg text-slate-400">
                  0 / 6 Slots
                </span>
              </div>
              <div id="their-slots" class="grid grid-cols-2 sm:grid-cols-3 gap-3"></div>
            </div>
            <div class="mt-5 pt-4 border-t border-slate-800 grid grid-cols-2 gap-3 bg-[#0B0E14] rounded-xl p-3.5">
              <div>
                <span class="text-[11px] text-slate-400 block">Trade Value</span>
                <span id="their-total-val" class="font-mono font-extrabold text-lg text-white">0</span>
              </div>
              <div class="text-right">
                <span class="text-[11px] text-slate-400 block">Beli Total</span>
                <span id="their-total-beli" class="font-mono font-bold text-sm text-emerald-400">$0</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Auto-Match Fair Trades Panel -->
        <div class="glass-card border border-indigo-500/30 rounded-2xl p-5 space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <div>
              <h2 class="font-extrabold text-lg text-white flex items-center gap-2">
                <span>⚡ Auto-Match Fair Trades</span>
                <span class="text-[11px] font-mono px-2 py-0.5 rounded bg-indigo-500/15 text-indigo-300 border border-indigo-500/30">
                  ±6% Parity
                </span>
              </h2>
              <p id="matcher-hint" class="text-xs text-slate-400">
                Balanced counter-offers generated from your active side.
              </p>
            </div>
            <button
              type="button"
              onclick="renderMatcher()"
              class="self-start sm:self-auto px-3 py-1.5 rounded-lg bg-[#0B0E14] hover:bg-[#1C2331] border border-slate-700 text-xs font-semibold text-slate-200 transition"
            >
              Regenerate Matches
            </button>
          </div>
          <div id="auto-matches-grid" class="grid grid-cols-1 md:grid-cols-3 gap-3.5"></div>
        </div>
      </section>

      <!-- ==================== VIEW 2: VALUE CHECKER ==================== -->
      <section id="view-values" class="hidden space-y-6">
        <!-- Top Market Movers -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <div class="glass-card border border-emerald-500/25 rounded-2xl p-4">
            <div class="text-xs font-mono uppercase tracking-wider text-emerald-400 mb-3">
              ▲ Top 3 Market Gainers (24h)
            </div>
            <div id="top-gainers" class="grid grid-cols-1 sm:grid-cols-3 gap-2.5"></div>
          </div>
          <div class="glass-card border border-red-500/25 rounded-2xl p-4">
            <div class="text-xs font-mono uppercase tracking-wider text-red-400 mb-3">
              ▼ Top 3 Market Drops (24h)
            </div>
            <div id="top-losers" class="grid grid-cols-1 sm:grid-cols-3 gap-2.5"></div>
          </div>
        </div>

        <!-- Filters & Sort -->
        <div class="glass-card border border-slate-800 rounded-2xl p-4 sm:p-5 space-y-4">
          <div class="flex flex-col md:flex-row gap-3 justify-between">
            <input
              id="value-search"
              type="text"
              oninput="valueFilters.search = this.value; renderValueChecker();"
              placeholder="Search fruits, perms, gamepasses, or limited skins..."
              class="flex-1 max-w-md bg-[#0B0E14] border border-slate-800 focus:border-indigo-500 rounded-xl px-3.5 py-2 text-sm text-white outline-none"
            />
            <div class="flex items-center gap-2">
              <label for="value-sort" class="text-xs text-slate-400">Sort:</label>
              <select
                id="value-sort"
                onchange="valueFilters.sort = this.value; renderValueChecker();"
                class="bg-[#0B0E14] border border-slate-800 rounded-xl px-3 py-2 text-xs font-semibold text-slate-200 outline-none"
              >
                <option value="value">Highest Trade Value</option>
                <option value="demand">Highest Demand (10/10)</option>
                <option value="beli">In-Game Beli Price</option>
              </select>
            </div>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-3 pt-2 border-t border-slate-800/80">
            <div id="category-chips" class="flex flex-wrap gap-1.5"></div>
            <div id="rarity-chips" class="flex flex-wrap gap-1.5"></div>
          </div>
        </div>

        <!-- Value Table -->
        <div class="glass-card border border-slate-800 rounded-2xl overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="border-b border-slate-800 bg-[#0B0E14]/80 text-[11px] font-mono uppercase tracking-wider text-slate-400">
                  <th class="py-3.5 px-4">Item</th>
                  <th class="py-3.5 px-4">Physical Value</th>
                  <th class="py-3.5 px-4">Perm Value</th>
                  <th class="py-3.5 px-4">Beli</th>
                  <th class="py-3.5 px-4">Robux</th>
                  <th class="py-3.5 px-4">Demand</th>
                  <th class="py-3.5 px-4">Trend</th>
                  <th class="py-3.5 px-4 text-right">Matcher</th>
                </tr>
              </thead>
              <tbody id="value-table-body" class="divide-y divide-slate-800/70 text-sm"></tbody>
            </table>
          </div>
        </div>
      </section>
    </main>

    <!-- Item Selector Modal -->
    <div
      id="selector-modal"
      class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-sm items-center justify-center p-4"
    >
      <div class="bg-[#151A24] border border-slate-700 rounded-2xl max-w-2xl w-full max-h-[85vh] flex flex-col overflow-hidden shadow-2xl">
        <div class="px-5 py-4 border-b border-slate-800 flex items-center justify-between">
          <div>
            <h3 id="modal-title" class="font-extrabold text-lg text-white">Add Item</h3>
            <p class="text-xs text-slate-400">Filter by category, rarity, or search name</p>
          </div>
          <button
            type="button"
            onclick="closeSelectorModal()"
            class="px-3 py-1.5 rounded-lg bg-[#0B0E14] border border-slate-800 text-slate-300 hover:text-white text-xs font-semibold"
          >
            Close
          </button>
        </div>

        <div class="p-4 border-b border-slate-800 space-y-3 bg-[#0B0E14]/50">
          <div id="modal-cat-tabs" class="flex flex-wrap gap-1.5"></div>
          <input
            id="modal-search"
            type="text"
            oninput="modalFilters.search = this.value; renderModalItems();"
            placeholder="Search item name..."
            class="w-full bg-[#0B0E14] border border-slate-800 focus:border-indigo-500 rounded-xl px-3.5 py-2 text-sm text-white outline-none"
          />
          <div id="modal-rarity-chips" class="flex flex-wrap gap-1.5"></div>
        </div>

        <div id="modal-items-grid" class="p-4 overflow-y-auto grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
      </div>
    </div>

    <footer class="border-t border-slate-800/70 py-5 px-4 text-center text-xs text-slate-500">
      BloxMatcher • Community Trade Matcher &amp; Value Checker (2026 Meta)
    </footer>

    <script>
      // ==================== CENTRALIZED DATASET (BLOX_ITEMS) ====================
      const RARITY_STYLES = {
        Common: { hex: '#9CA3AF', border: 'border-[#9CA3AF]/40', badge: 'text-[#9CA3AF] bg-[#9CA3AF]/15 border-[#9CA3AF]/40' },
        Uncommon: { hex: '#3B82F6', border: 'border-[#3B82F6]/45', badge: 'text-[#60A5FA] bg-[#3B82F6]/15 border-[#3B82F6]/40' },
        Rare: { hex: '#8B5CF6', border: 'border-[#8B5CF6]/45', badge: 'text-[#A78BFA] bg-[#8B5CF6]/15 border-[#8B5CF6]/40' },
        Legendary: { hex: '#EC4899', border: 'border-[#EC4899]/45', badge: 'text-[#F472B6] bg-[#EC4899]/15 border-[#EC4899]/40' },
        Mythical: { hex: '#EF4444', border: 'border-[#EF4444]/50', badge: 'text-[#F87171] bg-[#EF4444]/15 border-[#EF4444]/45' },
        Limited: { hex: '#F59E0B', border: 'border-[#F59E0B]/55', badge: 'text-[#FBBF24] bg-[#F59E0B]/15 border-[#F59E0B]/50' },
      };

      const BLOX_ITEMS = [
        { id: 'dragon-west', name: 'West Dragon', category: 'Physical', rarity: 'Mythical', beli: 15000000, robux: 5000, value: 410000000, permValue: 1650000000, demand: 10, trend: 'Overpaid', change24h: 8.4, emoji: '🐉' },
        { id: 'dragon-east', name: 'East Dragon', category: 'Physical', rarity: 'Mythical', beli: 15000000, robux: 5000, value: 375000000, permValue: 1650000000, demand: 10, trend: 'Overpaid', change24h: 6.2, emoji: '🐲' },
        { id: 'kitsune', name: 'Kitsune', category: 'Physical', rarity: 'Mythical', beli: 8000000, robux: 4000, value: 145000000, permValue: 920000000, demand: 10, trend: 'Stable', change24h: 1.5, emoji: '🦊' },
        { id: 'magnet', name: 'Magnet', category: 'Physical', rarity: 'Mythical', beli: 5500000, robux: 3200, value: 130000000, permValue: 790000000, demand: 9, trend: 'Rising', change24h: 11.4, emoji: '🧲' },
        { id: 'tiger', name: 'Tiger', category: 'Physical', rarity: 'Mythical', beli: 5000000, robux: 3000, value: 122000000, permValue: 760000000, demand: 9, trend: 'Rising', change24h: 7.9, emoji: '🐯' },
        { id: 'yeti', name: 'Yeti', category: 'Physical', rarity: 'Mythical', beli: 5000000, robux: 3000, value: 115000000, permValue: 740000000, demand: 9, trend: 'Rising', change24h: 9.5, emoji: '❄️' },
        { id: 'gas', name: 'Gas', category: 'Physical', rarity: 'Mythical', beli: 3200000, robux: 2500, value: 75000000, permValue: 610000000, demand: 9, trend: 'Rising', change24h: 5.8, emoji: '🧪' },
        { id: 'leopard', name: 'Leopard', category: 'Physical', rarity: 'Mythical', beli: 5000000, robux: 3000, value: 48000000, permValue: 680000000, demand: 8, trend: 'Stable', change24h: 0.4, emoji: '🐆' },
        { id: 'dough', name: 'Dough', category: 'Physical', rarity: 'Mythical', beli: 2800000, robux: 2400, value: 28000000, permValue: 550000000, demand: 9, trend: 'Overpaid', change24h: 3.7, emoji: '🍩' },
        { id: 't-rex', name: 'T-Rex', category: 'Physical', rarity: 'Mythical', beli: 2700000, robux: 2350, value: 20000000, permValue: 510000000, demand: 8, trend: 'Dropping', change24h: -3.4, emoji: '🦖' },
        { id: 'control', name: 'Control', category: 'Physical', rarity: 'Mythical', beli: 3200000, robux: 2500, value: 14000000, permValue: 490000000, demand: 7, trend: 'Rising', change24h: 12.0, emoji: '💠' },
        { id: 'spirit', name: 'Spirit', category: 'Physical', rarity: 'Mythical', beli: 3400000, robux: 2550, value: 10000000, permValue: 475000000, demand: 7, trend: 'Stable', change24h: 1.1, emoji: '👻' },
        { id: 'venom', name: 'Venom', category: 'Physical', rarity: 'Mythical', beli: 3000000, robux: 2450, value: 9000000, permValue: 460000000, demand: 7, trend: 'Stable', change24h: 0.0, emoji: '🐍' },
        { id: 'mammoth', name: 'Mammoth', category: 'Physical', rarity: 'Mythical', beli: 2700000, robux: 2350, value: 8500000, permValue: 440000000, demand: 6, trend: 'Dropping', change24h: -4.2, emoji: '🦣' },
        { id: 'shadow', name: 'Shadow', category: 'Physical', rarity: 'Mythical', beli: 2900000, robux: 2425, value: 6500000, permValue: 420000000, demand: 6, trend: 'Dropping', change24h: -6.1, emoji: '🦇' },
        { id: 'buddha', name: 'Buddha', category: 'Physical', rarity: 'Legendary', beli: 1200000, robux: 1650, value: 10000000, permValue: 390000000, demand: 10, trend: 'Overpaid', change24h: 4.5, emoji: '🧘' },
        { id: 'portal', name: 'Portal', category: 'Physical', rarity: 'Legendary', beli: 1900000, robux: 2000, value: 10000000, permValue: 450000000, demand: 10, trend: 'Overpaid', change24h: 5.0, emoji: '🌀' },
        { id: 'lightning-rumble', name: 'Lightning (Rumble)', category: 'Physical', rarity: 'Legendary', beli: 2100000, robux: 2100, value: 9500000, permValue: 425000000, demand: 9, trend: 'Rising', change24h: 6.7, emoji: '⚡' },
        { id: 'magma', name: 'Magma', category: 'Physical', rarity: 'Rare', beli: 960000, robux: 1300, value: 1350000, permValue: 260000000, demand: 8, trend: 'Stable', change24h: 0.8, emoji: '🌋' },
        { id: 'light', name: 'Light', category: 'Physical', rarity: 'Rare', beli: 650000, robux: 1100, value: 950000, permValue: 230000000, demand: 8, trend: 'Stable', change24h: 0.5, emoji: '✨' },
        { id: 'ice', name: 'Ice', category: 'Physical', rarity: 'Uncommon', beli: 350000, robux: 750, value: 550000, permValue: 165000000, demand: 7, trend: 'Stable', change24h: 0.0, emoji: '🧊' },
        { id: 'rocket', name: 'Rocket', category: 'Physical', rarity: 'Common', beli: 5000, robux: 50, value: 5000, permValue: 25000000, demand: 2, trend: 'Stable', change24h: 0.0, emoji: '🚀' },
        { id: 'gp-storage', name: '+1 Fruit Storage', category: 'Gamepass', rarity: 'Legendary', beli: 0, robux: 400, value: 75000000, permValue: 75000000, demand: 10, trend: 'Rising', change24h: 6.4, emoji: '📦' },
        { id: 'gp-mastery', name: '2x Mastery', category: 'Gamepass', rarity: 'Legendary', beli: 0, robux: 450, value: 80000000, permValue: 80000000, demand: 9, trend: 'Stable', change24h: 2.1, emoji: '⚔️' },
        { id: 'gp-money', name: '2x Money', category: 'Gamepass', rarity: 'Legendary', beli: 0, robux: 450, value: 75000000, permValue: 75000000, demand: 9, trend: 'Stable', change24h: 1.8, emoji: '💰' },
        { id: 'gp-darkblade', name: 'Dark Blade', category: 'Gamepass', rarity: 'Mythical', beli: 0, robux: 1200, value: 215000000, permValue: 215000000, demand: 9, trend: 'Stable', change24h: 1.0, emoji: '🗡️' },
        { id: 'gp-notifier', name: 'Fruit Notifier', category: 'Gamepass', rarity: 'Mythical', beli: 0, robux: 2700, value: 590000000, permValue: 590000000, demand: 9, trend: 'Rising', change24h: 4.9, emoji: '📡' },
        { id: 'perm-dragon', name: 'Perm Dragon', category: 'Perm', rarity: 'Mythical', beli: 0, robux: 5000, value: 1650000000, permValue: 1650000000, demand: 10, trend: 'Overpaid', change24h: 7.2, emoji: '👑' },
        { id: 'perm-kitsune', name: 'Perm Kitsune', category: 'Perm', rarity: 'Mythical', beli: 0, robux: 4000, value: 920000000, permValue: 920000000, demand: 10, trend: 'Stable', change24h: 2.4, emoji: '🔮' },
        { id: 'perm-buddha', name: 'Perm Buddha', category: 'Perm', rarity: 'Legendary', beli: 0, robux: 1650, value: 390000000, permValue: 390000000, demand: 10, trend: 'Overpaid', change24h: 3.9, emoji: '🪷' },
        { id: 'perm-portal', name: 'Perm Portal', category: 'Perm', rarity: 'Legendary', beli: 0, robux: 2000, value: 450000000, permValue: 450000000, demand: 10, trend: 'Overpaid', change24h: 4.1, emoji: '🌌' },
        { id: 'skin-eclipse', name: 'Eclipse Dragon Skin', category: 'Limited', rarity: 'Limited', beli: 0, robux: 2000, value: 1350000000, permValue: 1350000000, demand: 10, trend: 'Rising', change24h: 14.8, emoji: '🌑' },
        { id: 'skin-ember', name: 'Ember Kitsune Skin', category: 'Limited', rarity: 'Limited', beli: 0, robux: 1500, value: 540000000, permValue: 540000000, demand: 9, trend: 'Dropping', change24h: -5.4, emoji: '🏮' },
      ];
      window.BLOX_ITEMS = BLOX_ITEMS;

      // ==================== APP STATE ====================
      const MAX_SLOTS = 6;
      const state = {
        yours: [BLOX_ITEMS.find((i) => i.id === 'kitsune')],
        theirs: [],
        modalSide: null,
      };
      const modalFilters = { category: 'All', rarity: 'All', search: '' };
      const valueFilters = { category: 'All', rarity: 'All', search: '', sort: 'value' };

      // ==================== HELPERS ====================
      const fmtVal = (n) => {
        if (!n) return '0';
        if (n >= 1e9) return (n / 1e9).toFixed(2).replace(/\.00$/, '') + 'B';
        if (n >= 1e6) return (n / 1e6).toFixed(1).replace(/\.0$/, '') + 'M';
        if (n >= 1e3) return Math.round(n / 1e3) + 'K';
        return n.toLocaleString();
      };
      const fmtBeli = (n) => '$' + Number(n || 0).toLocaleString();

      function showToast(msg) {
        const el = document.getElementById('toast');
        document.getElementById('toast-text').textContent = msg;
        el.classList.remove('hidden');
        el.classList.add('flex');
        clearTimeout(showToast._t);
        showToast._t = setTimeout(() => {
          el.classList.add('hidden');
          el.classList.remove('flex');
        }, 2600);
      }

      function switchTab(tab) {
        const isMatcher = tab === 'matcher';
        document.getElementById('view-matcher').classList.toggle('hidden', !isMatcher);
        document.getElementById('view-values').classList.toggle('hidden', isMatcher);
        const mBtn = document.getElementById('tab-matcher');
        const vBtn = document.getElementById('tab-values');
        mBtn.className = `px-4 py-2 rounded-lg text-sm font-semibold transition ${isMatcher ? 'bg-indigo-600 text-white shadow' : 'text-slate-400 hover:text-slate-200'}`;
        vBtn.className = `px-4 py-2 rounded-lg text-sm font-semibold transition ${!isMatcher ? 'bg-indigo-600 text-white shadow' : 'text-slate-400 hover:text-slate-200'}`;
        if (!isMatcher) renderValueChecker();
      }

      function toggleMobileMenu(force) {
        const el = document.getElementById('mobile-menu');
        if (typeof force === 'boolean') el.classList.toggle('hidden', !force);
        else el.classList.toggle('hidden');
      }

      function handleQuickSearch(val) {
        valueFilters.search = val;
        document.getElementById('value-search').value = val;
        if (val.trim()) switchTab('values');
        renderValueChecker();
      }

      // ==================== TRADE MATCHER ====================
      function sumSide(list) {
        return {
          value: list.reduce((a, i) => a + i.value, 0),
          beli: list.reduce((a, i) => a + i.beli, 0),
          hasPaidItem: list.some((i) => i.category === 'Perm' || i.category === 'Gamepass' || i.category === 'Limited'),
        };
      }

      function renderSlots(side) {
        const list = state[side];
        const container = document.getElementById(`${side}-slots`);
        document.getElementById(`${side}-slot-count`).textContent = `${list.length} / ${MAX_SLOTS} Slots`;

        const cards = list.map((item, idx) => {
          const st = RARITY_STYLES[item.rarity];
          return `
            <div class="relative bg-[#0B0E14] border ${st.border} rounded-xl p-3 flex flex-col justify-between min-h-[116px]">
              <button type="button" onclick="removeSlot('${side}', ${idx})" class="absolute top-2 right-2 w-6 h-6 rounded-lg bg-slate-900 border border-slate-700 text-slate-400 hover:text-red-400 text-xs">×</button>
              <div class="flex items-center gap-2">
                <span class="text-2xl">${item.emoji}</span>
                <span class="text-[9px] font-bold uppercase px-1.5 py-0.5 rounded border ${st.badge}">${item.category}</span>
              </div>
              <div class="mt-2">
                <div class="font-bold text-xs sm:text-sm text-white truncate">${item.name}</div>
                <div class="font-mono text-xs font-bold text-indigo-400">${fmtVal(item.value)}</div>
                <div class="font-mono text-[10px] text-slate-500">Beli: ${fmtVal(item.beli)}</div>
              </div>
            </div>
          `;
        });

        for (let i = list.length; i < MAX_SLOTS; i++) {
          cards.push(`
            <button type="button" onclick="openSelectorModal('${side}')" class="min-h-[116px] rounded-xl border border-dashed border-slate-700/80 hover:border-indigo-500/70 bg-[#0B0E14]/40 flex flex-col items-center justify-center gap-1 text-slate-500 hover:text-indigo-300 transition">
              <span class="text-lg font-bold">+</span>
              <span class="text-xs font-semibold">Add Item</span>
            </button>
          `);
        }
        container.innerHTML = cards.join('');
      }

      function removeSlot(side, idx) {
        state[side].splice(idx, 1);
        renderMatcher();
      }

      function resetTrade() {
        state.yours = [];
        state.theirs = [];
        renderMatcher();
        showToast('Trade cleared');
      }

      function renderMatcher() {
        renderSlots('yours');
        renderSlots('theirs');

        const y = sumSide(state.yours);
        const t = sumSide(state.theirs);

        document.getElementById('your-total-val').textContent = fmtVal(y.value);
        document.getElementById('your-total-beli').textContent = fmtBeli(y.beli);
        document.getElementById('their-total-val').textContent = fmtVal(t.value);
        document.getElementById('their-total-beli').textContent = fmtBeli(t.beli);

        // Verdict
        const diff = t.value - y.value;
        const pct = y.value > 0 ? (diff / y.value) * 100 : (t.value > 0 ? 100 : 0);
        let verdict = 'FAIR';
        let color = 'text-blue-400';
        if (y.value === 0 && t.value === 0) { verdict = 'ADD ITEMS'; color = 'text-slate-400'; }
        else if (pct >= 20) { verdict = 'BIG WIN'; color = 'text-emerald-400'; }
        else if (pct >= 6) { verdict = 'WIN'; color = 'text-green-400'; }
        else if (pct <= -20) { verdict = 'BIG LOSE'; color = 'text-red-400'; }
        else if (pct <= -6) { verdict = 'LOSE'; color = 'text-orange-400'; }

        const vEl = document.getElementById('verdict-label');
        vEl.textContent = verdict;
        vEl.className = `text-xl sm:text-2xl font-black ${color}`;
        document.getElementById('verdict-diff').textContent =
          `${diff >= 0 ? '+' : ''}${fmtVal(diff)} (${pct >= 0 ? '+' : ''}${pct.toFixed(1)}%)`;

        // 40% Beli rule (waived if either side contains Perm/Gamepass/Limited)
        const beliBadge = document.getElementById('beli-rule-badge');
        const beliTitle = document.getElementById('beli-rule-title');
        const beliSub = document.getElementById('beli-rule-sub');

        if (y.hasPaidItem || t.hasPaidItem) {
          beliBadge.className = 'px-3.5 py-2.5 rounded-xl border text-xs font-medium bg-indigo-500/10 border-indigo-500/35 text-indigo-200';
          beliTitle.textContent = '40% Beli Rule: WAIVED (Perm/GP/Skin)';
          beliSub.textContent = 'Paid/Limited items bypass the in-game Beli cap.';
        } else if (y.beli === 0 || t.beli === 0) {
          beliBadge.className = 'px-3.5 py-2.5 rounded-xl border text-xs font-medium bg-slate-800/70 border-slate-700 text-slate-300';
          beliTitle.textContent = '40% Beli Rule: Pending Both Sides';
          beliSub.textContent = 'Add physical fruits to both offers to validate.';
        } else {
          const gapPct = Math.round(((Math.max(y.beli, t.beli) - Math.min(y.beli, t.beli)) / Math.max(y.beli, t.beli)) * 100);
          const ok = gapPct <= 40;
          beliBadge.className = ok
            ? 'px-3.5 py-2.5 rounded-xl border text-xs font-medium bg-emerald-500/10 border-emerald-500/35 text-emerald-300'
            : 'px-3.5 py-2.5 rounded-xl border text-xs font-medium bg-red-500/15 border-red-500/45 text-red-200';
          beliTitle.textContent = `40% Beli Rule: ${ok ? 'PASS' : 'FAIL'} (${gapPct}% gap)`;
          beliSub.textContent = ok ? 'Within trading table limits.' : 'Add Beli filler fruits to pass in-game.';
        }

        // Downgrade warning
        const warnEl = document.getElementById('downgrade-warning');
        const isDowngrade =
          state.yours.length === 1 &&
          state.theirs.length >= 3 &&
          state.yours[0].demand >= 9 &&
          state.yours[0].value >= 75e6 &&
          state.theirs.reduce((a, i) => a + i.demand, 0) / state.theirs.length <= 7.5;
        if (isDowngrade) {
          warnEl.classList.remove('hidden');
          warnEl.classList.add('flex');
          document.getElementById('downgrade-warning-text').textContent =
            `Trading single S-tier ${state.yours[0].name} for ${state.theirs.length} lower-demand items can hurt liquidity.`;
        } else {
          warnEl.classList.add('hidden');
          warnEl.classList.remove('flex');
        }

        renderAutoMatches();
      }

      function renderAutoMatches() {
        const grid = document.getElementById('auto-matches-grid');
        const hint = document.getElementById('matcher-hint');
        const sourceSide = state.yours.length ? 'yours' : (state.theirs.length ? 'theirs' : null);
        const targetSide = sourceSide === 'yours' ? 'theirs' : 'yours';
        const sourceItems = sourceSide ? state[sourceSide] : [];
        const targetValue = sourceItems.reduce((a, i) => a + i.value, 0);

        if (!sourceSide || targetValue === 0) {
          hint.textContent = 'Add at least 1 item to either side to generate fair counter-matches.';
          grid.innerHTML = '';
          return;
        }

        hint.textContent = `Suggested ${targetSide === 'theirs' ? 'Their Offer' : 'Your Offer'} bundles near ${fmtVal(targetValue)} value.`;

        const pool = [...BLOX_ITEMS].sort((a, b) => Math.abs(a.value - targetValue) - Math.abs(b.value - targetValue));
        const equalMatch = pool[0];

        const upgradeCandidate = BLOX_ITEMS.find((i) => i.value >= targetValue * 0.96 && i.value <= targetValue * 1.08 && i.id !== equalMatch.id) || equalMatch;

        // Build a 2-item bundle close to targetValue
        let bestPair = [equalMatch];
        let bestDelta = Infinity;
        for (let i = 0; i < BLOX_ITEMS.length; i++) {
          for (let j = i; j < BLOX_ITEMS.length; j++) {
            const sum = BLOX_ITEMS[i].value + BLOX_ITEMS[j].value;
            const d = Math.abs(sum - targetValue);
            if (d < bestDelta && sum > 0) {
              bestDelta = d;
              bestPair = [BLOX_ITEMS[i], BLOX_ITEMS[j]];
            }
          }
        }

        const suggestions = [
          { label: '1-for-1 Equal Match', items: [equalMatch] },
          { label: 'Alt Parity Pick', items: [upgradeCandidate] },
          { label: 'Split Bundle Match', items: bestPair },
        ];

        grid.innerHTML = suggestions
          .map((s, idx) => {
            const sVal = s.items.reduce((a, i) => a + i.value, 0);
            const deltaPct = (((sVal - targetValue) / targetValue) * 100).toFixed(1);
            return `
              <div class="bg-[#0B0E14] border border-slate-800 rounded-xl p-3.5 flex flex-col justify-between gap-3">
                <div>
                  <div class="flex items-center justify-between text-xs mb-1.5">
                    <span class="font-bold text-indigo-300">${s.label}</span>
                    <span class="font-mono text-slate-400">${Number(deltaPct) >= 0 ? '+' : ''}${deltaPct}%</span>
                  </div>
                  <div class="text-sm font-bold text-white">${s.items.map((i) => `${i.emoji} ${i.name}`).join(' + ')}</div>
                  <div class="text-xs font-mono text-emerald-400 mt-1">Total: ${fmtVal(sVal)}</div>
                </div>
                <button type="button" onclick="applyMatch('${targetSide}', ${idx})" class="w-full py-1.5 rounded-lg bg-indigo-600/20 hover:bg-indigo-600 border border-indigo-500/40 text-xs font-bold text-indigo-200 hover:text-white transition">
                  Apply Match
                </button>
              </div>
            `;
          })
          .join('');

        window._lastMatches = suggestions.map((s) => s.items.map((i) => i.id));
      }

      function applyMatch(targetSide, idx) {
        const ids = (window._lastMatches && window._lastMatches[idx]) || [];
        state[targetSide] = ids.map((id) => BLOX_ITEMS.find((i) => i.id === id)).filter(Boolean);
        renderMatcher();
        showToast(`Applied match to ${targetSide === 'theirs' ? 'Their Offer' : 'Your Offer'}`);
      }

      function copyTradeSummary() {
        const y = sumSide(state.yours);
        const t = sumSide(state.theirs);
        const diff = t.value - y.value;
        const text = [
          'Blox Fruits Trade Check',
          `My Offer: ${state.yours.map((i) => i.name).join(' + ') || 'None'} (${fmtVal(y.value)})`,
          `Their Offer: ${state.theirs.map((i) => i.name).join(' + ') || 'None'} (${fmtVal(t.value)})`,
          `Difference: ${diff >= 0 ? '+' : ''}${fmtVal(diff)}`,
        ].join('\n');
        navigator.clipboard?.writeText(text).catch(() => {});
        const btn = document.getElementById('copy-summary-btn');
        btn.textContent = 'Copied!';
        setTimeout(() => (btn.textContent = 'Copy Trade Summary'), 1800);
        showToast('Trade summary copied for Discord');
      }

      // ==================== SELECTOR MODAL ====================
      function openSelectorModal(side) {
        state.modalSide = side;
        modalFilters.category = 'All';
        modalFilters.rarity = 'All';
        modalFilters.search = '';
        document.getElementById('modal-search').value = '';
        document.getElementById('modal-title').textContent =
          `Add Item to ${side === 'yours' ? 'Your Offer' : 'Their Offer'}`;
        renderModalChips();
        renderModalItems();
        const m = document.getElementById('selector-modal');
        m.classList.remove('hidden');
        m.classList.add('flex');
      }

      function closeSelectorModal() {
        const m = document.getElementById('selector-modal');
        m.classList.add('hidden');
        m.classList.remove('flex');
      }

      function renderModalChips() {
        const cats = ['All', 'Physical', 'Perm', 'Gamepass', 'Limited'];
        document.getElementById('modal-cat-tabs').innerHTML = cats
          .map(
            (c) => `<button type="button" onclick="modalFilters.category='${c}'; renderModalChips(); renderModalItems();" class="px-3 py-1 rounded-lg text-xs font-bold ${modalFilters.category === c ? 'bg-indigo-600 text-white' : 'bg-[#151A24] text-slate-400 border border-slate-800'}">${c}</button>`
          )
          .join('');

        const rarities = ['All', 'Mythical', 'Legendary', 'Rare', 'Uncommon', 'Common', 'Limited'];
        document.getElementById('modal-rarity-chips').innerHTML = rarities
          .map(
            (r) => `<button type="button" onclick="modalFilters.rarity='${r}'; renderModalChips(); renderModalItems();" class="px-2.5 py-1 rounded-md text-[11px] font-semibold border ${modalFilters.rarity === r ? 'bg-slate-200 text-slate-900 border-white' : 'bg-[#151A24] text-slate-400 border-slate-800'}">${r}</button>`
          )
          .join('');
      }

      function renderModalItems() {
        const q = modalFilters.search.trim().toLowerCase();
        const items = BLOX_ITEMS
          .filter((i) => (modalFilters.category === 'All' || i.category === modalFilters.category))
          .filter((i) => (modalFilters.rarity === 'All' || i.rarity === modalFilters.rarity))
          .filter((i) => (!q || i.name.toLowerCase().includes(q)))
          .sort((a, b) => b.value - a.value);

        document.getElementById('modal-items-grid').innerHTML = items
          .map((item) => {
            const st = RARITY_STYLES[item.rarity];
            return `
              <button type="button" onclick="selectModalItem('${item.id}')" class="flex items-center justify-between p-3 rounded-xl bg-[#0B0E14] hover:bg-[#1C2331] border ${st.border} text-left transition">
                <div class="flex items-center gap-2.5 min-w-0">
                  <span class="text-2xl">${item.emoji}</span>
                  <div class="min-w-0">
                    <div class="font-bold text-sm text-white truncate">${item.name}</div>
                    <div class="text-[11px] text-slate-400">${item.rarity} • Demand ${item.demand}/10</div>
                  </div>
                </div>
                <div class="text-right font-mono ml-2 shrink-0">
                  <div class="text-sm font-bold text-indigo-400">${fmtVal(item.value)}</div>
                  <div class="text-[10px] text-emerald-400">${fmtVal(item.beli)} Beli</div>
                </div>
              </button>
            `;
          })
          .join('');
      }

      function selectModalItem(id) {
        const item = BLOX_ITEMS.find((i) => i.id === id);
        if (item && state.modalSide && state[state.modalSide].length < MAX_SLOTS) {
          state[state.modalSide].push(item);
          renderMatcher();
        }
        closeSelectorModal();
      }

      // ==================== VALUE CHECKER ====================
      function renderMovers() {
        const gainers = [...BLOX_ITEMS].filter((i) => i.change24h > 0).sort((a, b) => b.change24h - a.change24h).slice(0, 3);
        const losers = [...BLOX_ITEMS].filter((i) => i.change24h < 0).sort((a, b) => a.change24h - b.change24h).slice(0, 3);

        const card = (i, pos) => `
          <div class="bg-[#0B0E14] border border-slate-800 rounded-xl p-2.5 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2 min-w-0">
              <span class="text-lg">${i.emoji}</span>
              <div class="min-w-0">
                <div class="text-xs font-bold text-white truncate">${i.name}</div>
                <div class="text-[10px] font-mono text-slate-400">${fmtVal(i.value)}</div>
              </div>
            </div>
            <span class="font-mono text-[11px] font-bold px-1.5 py-0.5 rounded ${pos ? 'text-emerald-400 bg-emerald-500/10' : 'text-red-400 bg-red-500/10'}">${pos ? '+' : ''}${i.change24h}%</span>
          </div>
        `;
        document.getElementById('top-gainers').innerHTML = gainers.map((i) => card(i, true)).join('');
        document.getElementById('top-losers').innerHTML = losers.map((i) => card(i, false)).join('');
      }

      function renderValueChips() {
        const cats = ['All', 'Physical', 'Perm', 'Gamepass', 'Limited'];
        document.getElementById('category-chips').innerHTML = cats
          .map(
            (c) => `<button type="button" onclick="valueFilters.category='${c}'; renderValueChips(); renderValueChecker();" class="px-3 py-1.5 rounded-lg text-xs font-bold ${valueFilters.category === c ? 'bg-indigo-600 text-white' : 'bg-[#0B0E14] text-slate-400 border border-slate-800'}">${c}</button>`
          )
          .join('');

        const rarities = ['All', 'Mythical', 'Legendary', 'Rare', 'Uncommon', 'Common', 'Limited'];
        document.getElementById('rarity-chips').innerHTML = rarities
          .map(
            (r) => `<button type="button" onclick="valueFilters.rarity='${r}'; renderValueChips(); renderValueChecker();" class="px-2.5 py-1 rounded-md text-[11px] font-semibold border ${valueFilters.rarity === r ? 'bg-slate-200 text-slate-900 border-white' : 'bg-[#0B0E14] text-slate-400 border-slate-800'}">${r}</button>`
          )
          .join('');
      }

      function renderValueChecker() {
        const q = valueFilters.search.trim().toLowerCase();
        const rows = BLOX_ITEMS
          .filter((i) => (valueFilters.category === 'All' || i.category === valueFilters.category))
          .filter((i) => (valueFilters.rarity === 'All' || i.rarity === valueFilters.rarity))
          .filter((i) => (!q || i.name.toLowerCase().includes(q)))
          .sort((a, b) => {
            if (valueFilters.sort === 'demand') return b.demand - a.demand || b.value - a.value;
            if (valueFilters.sort === 'beli') return b.beli - a.beli;
            return b.value - a.value;
          });

        document.getElementById('value-table-body').innerHTML = rows
          .map((item) => {
            const st = RARITY_STYLES[item.rarity];
            const trendHtml =
              item.trend === 'Rising'
                ? `<span class="text-xs font-bold text-emerald-400">▲ Rising</span>`
                : item.trend === 'Overpaid'
                ? `<span class="text-xs font-bold text-amber-300">🔥 Overpaid</span>`
                : item.trend === 'Dropping'
                ? `<span class="text-xs font-bold text-red-400">▼ Dropping</span>`
                : `<span class="text-xs font-semibold text-slate-400">– Stable</span>`;
            return `
              <tr class="hover:bg-[#1C2331]/60 transition">
                <td class="py-3 px-4">
                  <div class="flex items-center gap-2.5">
                    <span class="text-xl">${item.emoji}</span>
                    <div>
                      <div class="font-bold text-white">${item.name}</div>
                      <span class="text-[10px] font-bold px-1.5 py-0.5 rounded border ${st.badge}">${item.rarity}</span>
                    </div>
                  </div>
                </td>
                <td class="py-3 px-4 font-mono font-bold text-indigo-400">${fmtVal(item.value)}</td>
                <td class="py-3 px-4 font-mono text-slate-300">${item.permValue ? fmtVal(item.permValue) : '—'}</td>
                <td class="py-3 px-4 font-mono text-xs text-emerald-400">${item.beli ? fmtBeli(item.beli) : '—'}</td>
                <td class="py-3 px-4 font-mono text-xs text-amber-400">${item.robux ? 'R$ ' + item.robux.toLocaleString() : '—'}</td>
                <td class="py-3 px-4">
                  <div class="flex items-center gap-2">
                    <span class="font-mono text-xs font-bold text-white">${item.demand}/10</span>
                    <div class="w-14 h-1.5 bg-slate-800 rounded-full overflow-hidden">
                      <div class="h-full bg-indigo-400" style="width:${item.demand * 10}%"></div>
                    </div>
                  </div>
                </td>
                <td class="py-3 px-4">${trendHtml}</td>
                <td class="py-3 px-4 text-right">
                  <button type="button" onclick="addToMatcherFromTable('${item.id}')" class="px-3 py-1.5 rounded-lg bg-[#0B0E14] hover:bg-indigo-600 border border-slate-700 text-xs font-semibold text-slate-200 hover:text-white transition">
                    + Add to Matcher
                  </button>
                </td>
              </tr>
            `;
          })
          .join('');
      }

      function addToMatcherFromTable(id) {
        const item = BLOX_ITEMS.find((i) => i.id === id);
        if (!item) return;
        if (state.yours.length < MAX_SLOTS) {
          state.yours.push(item);
          switchTab('matcher');
          renderMatcher();
          showToast(`Added ${item.name} to Your Offer`);
        } else {
          showToast('Your Offer slots are full (6/6)');
        }
      }

      // ==================== INIT ====================
      renderMatcher();
      renderMovers();
      renderValueChips();
      renderValueChecker();
    </script>
  </body>
</html>
