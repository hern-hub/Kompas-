
<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>Kompas — Przewodnik PL/UK (v52)</title>
  <meta name="theme-color" content="#1d4ed8" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root { --bg: #f1f5f9; --card: #ffffff; --text: #0f172a; --muted: #475569; --border: #cbd5e1; --primary: #1d4ed8; --soft: #dbeafe; }
    body.dark { --bg: #0b1120; --card: #111827; --text: #f8fafc; --muted: #cbd5e1; --border: #334155; --primary: #3b82f6; --soft: rgba(59,130,246,.22); }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body { font-family: "Inter", -apple-system, BlinkMacSystemFont, sans-serif; background: var(--bg); color: var(--text); margin: 0; padding-bottom: calc(84px + env(safe-area-inset-bottom, 0px)); overflow-x: hidden; }
    .surface { background: var(--card); border: 1px solid var(--border); border-radius: 16px; }
    .muted { color: var(--muted); }
    .chip { flex: 0 0 auto; white-space: nowrap; border: 1px solid var(--border); background: var(--card); color: var(--text); border-radius: 999px; padding: 7px 12px; font-size: 12.5px; font-weight: 600; cursor: pointer; }
    .chip.active { background: var(--primary); border-color: var(--primary); color: #fff; }
    .btn { display: inline-flex; align-items: center; justify-content: center; gap: 5px; border-radius: 12px; padding: 8px 12px; font-size: 12.5px; font-weight: 700; border: 1px solid var(--border); background: var(--card); color: var(--text); cursor: pointer; text-decoration: none; }
    .btn-primary { background: var(--primary); border-color: var(--primary); color: #fff; }
    .btn-danger { background: rgba(220,38,38,.12); border-color: #ef4444; color: #ef4444; }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { scrollbar-width: none; }
    .view { display: none; }
    .view.active { display: block; }
    .nav-btn { display: flex; flex-direction: column; align-items: center; gap: 2px; font-size: 10.5px; font-weight: 700; color: var(--muted); padding: 6px 2px; border-radius: 12px; cursor: pointer; border: none; background: transparent; }
    .nav-btn.active { background: var(--soft); color: var(--primary); }
    .toast { position: fixed; top: calc(12px + env(safe-area-inset-top, 0px)); left: 50%; transform: translateX(-50%) translateY(-120px); background: #0f172a; color: #fff; padding: 10px 18px; border-radius: 999px; font-size: 13px; font-weight: 600; z-index: 999; transition: transform .25s ease; max-width: 92vw; text-align: center; }
    .toast.show { transform: translateX(-50%) translateY(0); }
    .header-grad { background: linear-gradient(135deg, #0f172a 0%, #1d4ed8 100%); }
  </style>
</head>
<body>
  <div id="toast" class="toast"></div>

  <header class="header-grad text-white sticky top-0 z-40 shadow-lg" style="padding: calc(10px + env(safe-area-inset-top,0px)) 12px 10px;">
    <div class="max-w-3xl mx-auto space-y-2">
      <div class="flex items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <span class="w-8 h-8 rounded-xl bg-white/20 flex items-center justify-center text-lg">🧭</span>
          <span class="text-lg font-extrabold tracking-tight">Kompas</span>
          <span id="onlineBadge" class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-emerald-500/30 border border-emerald-200/60">Online</span>
        </div>
        <div class="flex items-center gap-1.5">
          <select id="langSelect" class="px-2 py-1.5 rounded-xl text-xs font-bold bg-white/15 border border-white/30 text-white outline-none" aria-label="Language">
            <option value="pl" class="text-slate-900">🇵🇱 PL</option>
            <option value="en" class="text-slate-900">🇬🇧 EN</option>
          </select>
          <button type="button" id="gpsShareBtn" class="px-2.5 py-1.5 rounded-xl text-xs font-bold bg-white/15 border border-white/30">📍 GPS</button>
          <button type="button" id="themeBtn" class="px-2.5 py-1.5 rounded-xl text-xs font-bold bg-white/15 border border-white/30">🌙 Ciemny</button>
        </div>
      </div>

      <div class="grid grid-cols-2 gap-2">
        <select id="countrySelect" class="w-full rounded-xl px-2.5 py-2 text-sm font-semibold bg-white/15 border border-white/30 text-white outline-none"></select>
        <select id="citySelect" class="w-full rounded-xl px-2.5 py-2 text-sm font-semibold bg-white/15 border border-white/30 text-white outline-none"></select>
      </div>

      <input type="search" id="globalSearch" class="w-full rounded-xl px-3 py-2 text-sm bg-white/15 border border-white/30 text-white placeholder-white/80 outline-none" placeholder="🔍 Szukaj miasta, kampera, szlaku, schroniska, banku..." />

      <div id="emergencyStrip" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5"></div>

      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5">
        <button type="button" id="quickCamperSitesBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-lime-600/55 border border-lime-200/70 whitespace-nowrap">🚐 Kampery (nocleg)</button>
        <button type="button" id="quickTimetablesBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-blue-500/40 border border-blue-200/70 whitespace-nowrap">🚆 Rozkłady (bus / pociąg)</button>
        <button type="button" id="quickTrailsBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-emerald-600/50 border border-emerald-200/70 whitespace-nowrap">🥾 Szlaki turystyczne</button>
        <button type="button" id="quickTouristSheltersBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-amber-600/50 border border-amber-200/70 whitespace-nowrap">🏕️ Schroniska turystyczne</button>
        <button type="button" id="quickTaxiBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-amber-500/40 border border-amber-200/70 whitespace-nowrap">🚕 Numery Taxi</button>
        <button type="button" id="quickFreeParkingBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-teal-500/40 border border-teal-200/70 whitespace-nowrap">🅿️ Bezpłatne parkingi</button>
        <button type="button" id="quickPaidParkingBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-rose-500/40 border border-rose-200/70 whitespace-nowrap">💳 Płatne parkingi</button>
        <button type="button" id="quickHotelsBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-emerald-500/40 border border-emerald-200/70 whitespace-nowrap">🏨 Hotele</button>
        <button type="button" id="quickConcertsBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-purple-500/40 border border-purple-200/70 whitespace-nowrap">🎵 Koncerty</button>
        <button type="button" id="quickTheatresBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-pink-500/40 border border-pink-200/70 whitespace-nowrap">🎭 Teatry</button>
        <button type="button" id="quickBanksBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-cyan-500/40 border border-cyan-200/70 whitespace-nowrap">🏦 Banki / ATM</button>
        <button type="button" id="quickLockersBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-orange-500/40 border border-orange-200/70 whitespace-nowrap">📦 Paczkomaty</button>
        <button type="button" id="quickChurchesBtn" class="px-3 py-1.5 rounded-full text-xs font-bold bg-indigo-500/40 border border-indigo-200/70 whitespace-nowrap">⛪ Kościoły</button>
      </div>
    </div>
  </header>

  <main class="max-w-3xl mx-auto p-3 space-y-3">
    <div class="surface p-3 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
      <div>
        <h1 id="cityTitle" class="text-lg font-extrabold leading-tight">Wisbech</h1>
        <p id="cityMeta" class="text-xs muted">Wielka Brytania · Cambridgeshire · GBP</p>
      </div>
      <div id="cityStats" class="text-xs font-bold px-2.5 py-1 rounded-full bg-blue-100 text-blue-800 dark:bg-blue-900/40 dark:text-blue-200 self-start sm:self-auto"></div>
    </div>

    <div id="weatherCard" class="surface p-3 space-y-2">
      <div class="flex items-center justify-between gap-2">
        <div class="flex items-center gap-2.5">
          <span id="weatherIcon" class="text-2xl">⛅</span>
          <div>
            <div class="flex items-baseline gap-2">
              <span id="weatherTemp" class="text-lg font-extrabold">--°C</span>
              <span id="weatherDesc" class="text-xs font-semibold muted">Ładowanie pogody...</span>
            </div>
            <div id="weatherMeta" class="text-[11px] muted">Wiatr: -- km/h · Wilgotność: --%</div>
          </div>
        </div>
        <button type="button" id="weatherRefreshBtn" class="btn text-xs py-1.5 px-2.5">🔄 Odśwież</button>
      </div>
      <div id="weatherForecast" class="grid grid-cols-3 gap-1.5 text-center text-[11px]"></div>
    </div>

    <section id="view-places" class="view active space-y-3">
      <div id="quickFilterStrip" class="flex gap-1.5 overflow-x-auto no-scrollbar pb-1"></div>
      <div id="categoryStrip" class="flex gap-1.5 overflow-x-auto no-scrollbar pb-1"></div>

      <div class="surface p-2.5 space-y-2">
        <div class="flex flex-col sm:flex-row gap-2">
          <input type="search" id="placeFilter" class="flex-1 rounded-xl px-3 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent outline-none" placeholder="🔎 Filtruj w tej kategorii..." />
          <button type="button" id="openCustomBtn" class="btn btn-primary whitespace-nowrap">+ Dodaj</button>
        </div>
        <div class="flex flex-wrap items-center gap-1.5">
          <select id="osmRadiusSelect" class="rounded-xl px-2.5 py-2 text-xs font-bold border border-slate-300 dark:border-slate-700 bg-transparent outline-none" aria-label="Radius">
            <option value="4000">4 km</option>
            <option value="10000">10 km</option>
            <option value="25000">25 km</option>
          </select>
          <button type="button" id="osmCityBtn" class="btn text-xs">🔄 Pobierz z sieci (OSM)</button>
          <button type="button" id="osmSearchBtn" class="btn text-xs">🔎 Szukaj więcej (OSM)</button>
          <button type="button" id="osmGpsBtn" class="btn text-xs">📡 OSM z GPS</button>
          <button type="button" id="googleFetchBtn" class="btn text-xs">🌐 Pobierz z Google</button>
          <button type="button" id="clearOsmBtn" class="btn btn-danger text-xs">🗑️ Wyczyść OSM</button>
          <span id="osmStatus" class="text-xs muted self-center ml-1"></span>
        </div>
      </div>

      <form id="customForm" class="surface p-3 space-y-2 hidden border-dashed border-2">
        <div class="flex items-center justify-between">
          <h3 id="customFormTitle" class="font-bold text-sm">Dodaj wpis</h3>
          <button type="button" id="closeCustomBtn" class="btn py-1 px-2 text-xs">✕</button>
        </div>
        <input id="cfName" class="w-full rounded-xl px-3 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" placeholder="Nazwa" required />
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
          <input id="cfAddress" class="w-full rounded-xl px-3 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" placeholder="Adres" />
          <input id="cfPhone" type="tel" class="w-full rounded-xl px-3 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" placeholder="Telefon" />
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
          <input id="cfHours" class="w-full rounded-xl px-3 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" placeholder="Godziny / data" />
          <input id="cfNote" class="w-full rounded-xl px-3 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" placeholder="Notatka" />
        </div>
        <button type="submit" class="btn btn-primary w-full">Zapisz</button>
      </form>

      <div id="timetablesBox" class="surface p-3 space-y-2.5 hidden">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 id="timetablesTitle" class="font-bold text-sm">🕒 Rozkłady jazdy (autobusy i pociągi)</h2>
            <span id="timetablesSub" class="text-[11px] muted">Orientacyjnie · działa offline</span>
          </div>
          <div class="flex gap-1">
            <button type="button" class="chip active tt-filter" data-tt="all">Wszystkie</button>
            <button type="button" class="chip tt-filter" data-tt="bus">🚌 Autobusy</button>
            <button type="button" class="chip tt-filter" data-tt="train">🚆 Pociągi</button>
          </div>
        </div>
        <div id="timetablesList" class="space-y-2"></div>
        <div id="timetablesLinks" class="space-y-1.5 pt-1"></div>
        <div id="timetablesNotice" class="text-[11px] muted"></div>
      </div>

      <div id="placesList" class="space-y-2.5"></div>
    </section>

    <section id="view-planner" class="view space-y-3">
      <div class="surface p-3 space-y-2">
        <div class="flex items-center justify-between gap-2">
          <h2 class="font-bold text-sm"><span id="plannerHeading">Planer dnia</span> — <span id="plannerCity"></span></h2>
          <button type="button" id="exportIcsBtn" class="btn text-xs">📅 Eksportuj .ics</button>
        </div>
        <form id="plannerForm" class="space-y-2">
          <div class="grid grid-cols-3 gap-2">
            <input type="time" id="plTime" class="rounded-xl px-2.5 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" />
            <input type="text" id="plTitle" class="col-span-2 rounded-xl px-3 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" placeholder="Punkt planu..." required />
          </div>
          <button type="submit" id="plannerSubmitBtn" class="btn btn-primary w-full">+ Dodaj do planu</button>
        </form>
        <div id="plannerList" class="divide-y divide-slate-200 dark:divide-slate-800 pt-1"></div>
      </div>

      <div class="surface p-3 space-y-2.5">
        <div class="flex items-center justify-between gap-2">
          <h3 id="aiPlannerTitle" class="font-bold text-sm">✨ Sugestie AI do planu dnia</h3>
          <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-purple-100 text-purple-800 dark:bg-purple-900/40 dark:text-purple-200">AI</span>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
          <select id="aiPlannerStyle" class="rounded-xl px-2.5 py-2 text-xs font-semibold border border-slate-300 dark:border-slate-700 bg-transparent outline-none">
            <option value="sightseeing">🏛️ Zwiedzanie i atrakcje</option>
            <option value="family">👨‍👩‍👧 Rodzina i dzieci</option>
            <option value="food">🍽️ Restauracje i kawiarnie</option>
            <option value="culture">🎭 Kultura (teatr, kino, koncert)</option>
            <option value="relax">🌳 Parki i spokojny spacer</option>
          </select>
          <input type="text" id="aiPlannerHint" class="sm:col-span-2 rounded-xl px-3 py-2 text-xs border border-slate-300 dark:border-slate-700 bg-transparent outline-none" placeholder="Dodatkowa wskazówka (np. z psem, 4 godziny, budżetowo)..." />
        </div>
        <div class="flex flex-wrap gap-2">
          <button type="button" id="aiSuggestBtn" class="btn btn-primary text-xs">✨ Generuj sugestie AI</button>
          <button type="button" id="aiAddAllBtn" class="btn text-xs hidden">➕ Dodaj wszystkie do planu</button>
          <span id="aiPlannerStatus" class="text-xs muted self-center"></span>
        </div>
        <div id="aiSuggestionsList" class="space-y-1.5"></div>
      </div>
    </section>

    <section id="view-budget" class="view space-y-3">
      <div class="surface p-3 space-y-2">
        <h2 class="font-bold text-sm">💱 Przelicznik walut (PLN / GBP / EUR)</h2>
        <div class="grid grid-cols-3 gap-2">
          <input type="number" id="convVal" value="100" step="0.01" class="rounded-xl px-2.5 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" />
          <select id="convFrom" class="rounded-xl px-2 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent">
            <option>GBP</option><option>PLN</option><option>EUR</option>
          </select>
          <select id="convTo" class="rounded-xl px-2 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent">
            <option>PLN</option><option>GBP</option><option>EUR</option>
          </select>
        </div>
        <div id="convOut" class="text-right font-extrabold text-base">—</div>
      </div>

      <div class="surface p-3 space-y-2">
        <h2 class="font-bold text-sm">🚗 Przelicznik mph / mi ↔ km/h / km</h2>
        <div class="grid grid-cols-2 gap-2">
          <input type="number" id="speedVal" value="30" step="0.1" class="rounded-xl px-2.5 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" />
          <select id="speedDir" class="rounded-xl px-2 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent">
            <option value="mph">mph / mi → km/h / km</option>
            <option value="kmh">km/h / km → mph / mi</option>
          </select>
        </div>
        <div id="speedOut" class="text-right font-extrabold text-base">—</div>
      </div>

      <div class="surface p-3 space-y-2">
        <h2 class="font-bold text-sm">💸 Wydatki</h2>
        <form id="budgetForm" class="space-y-2">
          <input id="expDesc" class="w-full rounded-xl px-3 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" placeholder="Opis" required />
          <div class="grid grid-cols-2 gap-2">
            <input id="expAmt" type="number" step="0.01" min="0.01" class="rounded-xl px-3 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" placeholder="Kwota" required />
            <select id="expCur" class="rounded-xl px-2 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent">
              <option>GBP</option><option>PLN</option><option>EUR</option>
            </select>
          </div>
          <button type="submit" class="btn btn-primary w-full">+ Dodaj wydatek</button>
        </form>
        <div id="expensesList" class="divide-y divide-slate-200 dark:divide-slate-800 pt-1"></div>
      </div>
    </section>

    <section id="view-favorites" class="view space-y-2">
      <div class="surface p-3 flex items-center justify-between">
        <h2 class="font-bold text-sm">⭐ Ulubione miejsca</h2>
        <span id="favBadge" class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-800">0</span>
      </div>
      <div id="favoritesList" class="space-y-2"></div>
    </section>

    <section id="view-mushrooms" class="view space-y-3">
      <div class="surface p-3 space-y-2">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 id="mushroomsTitle" class="font-bold text-base">🍄 Katalog grzybów — jadalne i niejadalne</h2>
            <p id="mushroomsWarning" class="text-xs text-rose-600 dark:text-rose-400 font-semibold">
              ⚠️ Nigdy nie zbieraj ani nie jedz grzybów, co do których nie masz 100% pewności.
            </p>
          </div>
          <div class="flex gap-1.5 flex-wrap">
            <button type="button" class="chip active msh-filter" data-msh="all">Wszystkie</button>
            <button type="button" class="chip msh-filter" data-msh="edible">✅ Jadalne</button>
            <button type="button" class="chip msh-filter" data-msh="inedible">⛔ Niejadalne / Trujące</button>
          </div>
        </div>
        <input type="search" id="mushroomSearch" class="w-full rounded-xl px-3 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent outline-none" placeholder="🔎 Szukaj grzyba (np. borowik, kurka, muchomor)..." />
      </div>
      <div id="mushroomsGrid" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
    </section>

    <section id="view-data" class="view space-y-3">
      <div class="surface p-3 space-y-2">
        <h2 class="font-bold text-sm">⛽ Dziennik paliwa</h2>
        <form id="fuelForm" class="grid grid-cols-3 gap-2">
          <input id="fuelLiters" type="number" step="0.01" placeholder="Litry" class="rounded-xl px-2.5 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" required />
          <input id="fuelCost" type="number" step="0.01" placeholder="Kwota" class="rounded-xl px-2.5 py-2 text-sm border border-slate-300 dark:border-slate-700 bg-transparent" required />
          <button type="submit" class="btn btn-primary">+ Zapisz</button>
        </form>
        <div id="fuelList" class="text-xs space-y-1 muted"></div>
      </div>

      <div class="surface p-3 space-y-2">
        <h2 class="font-bold text-sm">💾 Kopia zapasowa JSON</h2>
        <div class="flex flex-wrap gap-2">
          <button type="button" id="exportJsonBtn" class="btn btn-primary">⬇ Eksportuj JSON</button>
          <button type="button" id="importJsonBtn" class="btn">⬆ Importuj JSON</button>
          <input type="file" id="importJsonInput" accept=".json,application/json" class="hidden" />
        </div>
        <div id="storageStats" class="text-xs muted pt-1"></div>
      </div>
    </section>
  </main>

  <nav class="fixed bottom-0 left-0 right-0 z-40 border-t border-slate-300 dark:border-slate-700" style="background: var(--card); padding: 6px 8px calc(6px + env(safe-area-inset-bottom,0px));">
    <div class="max-w-3xl mx-auto grid grid-cols-6 gap-1">
      <button type="button" class="nav-btn active" data-view="places"><span>📍</span><span id="navPlaces">Miejsca</span></button>
      <button type="button" class="nav-btn" data-view="planner"><span>🗓️</span><span id="navPlanner">Planer</span></button>
      <button type="button" class="nav-btn" data-view="budget"><span>💱</span><span id="navBudget">Budżet</span></button>
      <button type="button" class="nav-btn" data-view="favorites"><span>⭐</span><span id="navFavorites">Ulubione</span></button>
      <button type="button" class="nav-btn" data-view="mushrooms"><span>🍄</span><span id="navMushrooms">Grzyby</span></button>
      <button type="button" class="nav-btn" data-view="data"><span>💾</span><span id="navData">Dane</span></button>
    </div>
  </nav>

  <script>
    const SW_CACHE_VERSION = "kompas-cache-v52";
    const RATES = { PLN: 1, GBP: 5.05, EUR: 4.30 };

    const LS = {
      lang: "kompas_lang_v1",
      dark: "kompas_dark_v1",
      sel: "kompas_sel_v1",
      custom: "kompas_custom_v1",
      osm: "kompas_osm_v1",
      favs: "kompas_favs_v1",
      planner: "kompas_planner_v1",
      expenses: "kompas_expenses_v1",
      fuel: "kompas_fuel_v1",
      weather: "kompas_weather_v1",
      geminiKey: "kompas_gemini_key_v1"
    };

    const CATS = [
      { id: "camperSites", icon: "🚐", pl: "Miejsca dla kamperów", en: "Camper / RV overnight" },
      { id: "trails", icon: "🥾", pl: "Szlaki turystyczne", en: "Tourist trails" },
      { id: "touristShelters", icon: "🏕️", pl: "Schroniska turystyczne", en: "Tourist shelters" },
      { id: "concerts", icon: "🎵", pl: "Koncerty", en: "Concerts" },
      { id: "theatres", icon: "🎭", pl: "Teatry", en: "Theatres" },
      { id: "shows", icon: "🎪", pl: "Przedstawienia", en: "Shows" },
      { id: "cinemas", icon: "🎬", pl: "Kina", en: "Cinemas" },
      { id: "hotels", icon: "🏨", pl: "Hotele", en: "Hotels" },
      { id: "cottages", icon: "🏡", pl: "Domki", en: "Cottages" },
      { id: "restaurants", icon: "🍽️", pl: "Restauracje", en: "Restaurants" },
      { id: "shops", icon: "🛍️", pl: "Sklepy", en: "Shops" },
      { id: "banks", icon: "🏦", pl: "Banki i bankomaty", en: "Banks & ATMs" },
      { id: "lockers", icon: "📦", pl: "Paczkomaty", en: "Parcel lockers" },
      { id: "churches", icon: "⛪", pl: "Kościoły", en: "Churches" },
      { id: "pharmacies", icon: "💊", pl: "Apteki", en: "Pharmacies" },
      { id: "clinics", icon: "🩺", pl: "Przychodnie", en: "Clinics" },
      { id: "hospitals", icon: "🏥", pl: "Szpitale", en: "Hospitals" },
      { id: "schools", icon: "🏫", pl: "Szkoły", en: "Schools" },
      { id: "kindergartens", icon: "🧸", pl: "Przedszkola", en: "Nurseries" },
      { id: "parks", icon: "🌳", pl: "Parki", en: "Parks" },
      { id: "attractions", icon: "📸", pl: "Atrakcje", en: "Attractions" },
      { id: "vets", icon: "🐾", pl: "Weterynarze", en: "Vets" },
      { id: "petShops", icon: "🦴", pl: "Sklepy zoo", en: "Pet shops" },
      { id: "petHotels", icon: "🐶", pl: "Hotele dla zwierząt", en: "Pet hotels" },
      { id: "shelters", icon: "🏠", pl: "Schroniska (zwierzęta)", en: "Animal shelters" },
      { id: "taxi", icon: "🚕", pl: "Taxi", en: "Taxi" },
      { id: "transport", icon: "🚆", pl: "Rozkłady", en: "Timetables" },
      { id: "freeParking", icon: "🅿️", pl: "Bezpłatne parkingi", en: "Free parking" },
      { id: "paidParking", icon: "💳", pl: "Płatne parkingi", en: "Paid parking" }
    ];

    const OSM_TAG_MAP = {
      camperSites: '["tourism"~"caravan_site|camp_site"]',
      trails: '["route"~"hiking|foot|bicycle"]',
      touristShelters: '["tourism"~"alpine_hut|wilderness_hut|hostel"]',
      concerts: '["amenity"="music_venue"]',
      theatres: '["amenity"="theatre"]',
      shows: '["amenity"="arts_centre"]',
      cinemas: '["amenity"="cinema"]',
      hotels: '["tourism"="hotel"]',
      cottages: '["tourism"~"chalet|guest_house|apartment"]',
      restaurants: '["amenity"~"restaurant|cafe|fast_food"]',
      shops: '["shop"~"supermarket|convenience|bakery|clothes|department_store|mall|electronics|books"]',
      banks: '["amenity"~"bank|atm"]',
      lockers: '["amenity"="parcel_locker"]',
      churches: '["amenity"="place_of_worship"]',
      pharmacies: '["amenity"="pharmacy"]',
      clinics: '["amenity"="clinic"]',
      hospitals: '["amenity"="hospital"]',
      schools: '["amenity"="school"]',
      kindergartens: '["amenity"="kindergarten"]',
      parks: '["leisure"="park"]',
      attractions: '["tourism"~"attraction|museum"]',
      vets: '["amenity"="veterinary"]',
      petShops: '["shop"="pet"]',
      petHotels: '["tourism"~"pet_boarding|kennel"]',
      shelters: '["amenity"="animal_shelter"]',
      taxi: '["amenity"="taxi"]',
      transport: '["public_transport"~"station|stop_position"]',
      freeParking: '["amenity"="parking"]["fee"="no"]',
      paidParking: '["amenity"="parking"]["fee"="yes"]'
    };

    const QUICK_CATS = ["camperSites", "trails", "touristShelters", "transport", "freeParking", "paidParking", "banks", "lockers", "churches", "concerts", "theatres", "hotels", "restaurants", "shops", "pharmacies", "taxi"];

    const MUSHROOMS = [
      { id: "boletus-edulis", status: "edible", pl: "Borowik szlachetny", en: "Penny Bun (Porcini)", latin: "Boletus edulis", cap: "#7c4727", spots: false, gills: false, descPl: "Ceniony grzyb jadalny o brązowym kapeluszu i gąbczastym spodzie.", descEn: "Prized edible bolete with a brown cap and spongy pore underside.", lookalikePl: "Uważaj na goryczaka żółciowego (gorzki smak).", lookalikeEn: "Watch for bitter bolete (bitter taste)." },
      { id: "cantharellus-cibarius", status: "edible", pl: "Pieprznik jadalny (Kurka)", en: "Golden Chanterelle", latin: "Cantharellus cibarius", cap: "#f59e0b", spots: false, gills: true, descPl: "Żółty grzyb jadalny o owocowym aromacie i zbiegających fałdach.", descEn: "Golden edible mushroom with fruity aroma and forked ridges.", lookalikePl: "Mylony z lisówką pomarańczową.", lookalikeEn: "Can be confused with false chanterelle." },
      { id: "macrolepiota-procera", status: "edible", pl: "Czubajka kania", en: "Parasol Mushroom", latin: "Macrolepiota procera", cap: "#a87c5b", spots: true, gills: true, descPl: "Duży grzyb jadalny z ruchomym pierścieniem na trzonie.", descEn: "Large edible mushroom with a movable ring on the stem.", lookalikePl: "Nie myl z małymi, trującymi sinoblaszkami.", lookalikeEn: "Do not confuse with small toxic Lepiota species." },
      { id: "xerocomus-badius", status: "edible", pl: "Podgrzybek brunatny", en: "Bay Bolete", latin: "Imleria badia", cap: "#5c341e", spots: false, gills: false, descPl: "Popularny grzyb rurkowy; rurki po uciśnięciu lekko sinieją.", descEn: "Popular pore mushroom; tubes may lightly bruise blue.", lookalikePl: "Sprawdź, czy miąższ nie jest gorzki ani robaczywy.", lookalikeEn: "Check that flesh is not bitter or wormy." },
      { id: "leccinum-scabrum", status: "edible", pl: "Koźlarz babka", en: "Brown Birch Bolete", latin: "Leccinum scabrum", cap: "#8c6d53", spots: false, gills: false, descPl: "Rośnie pod brzozami; smukły trzon pokryty ciemnymi łuseczkami.", descEn: "Found under birch; slender stem covered in dark scales.", lookalikePl: "Nie myl z innymi koźlarzami o ciemnym kapeluszu.", lookalikeEn: "Distinguish from other dark-capped boletes." },
      { id: "lactarius-deliciosus", status: "edible", pl: "Mleczaj rydz", en: "Saffron Milk Cap", latin: "Lactarius deliciosus", cap: "#ea580c", spots: true, gills: true, descPl: "Pomarańczowy kapelusz ze strefowaniem; wycieka marchewkowe mleczko.", descEn: "Zoned orange cap releasing carrot-colored milk when cut.", lookalikePl: "Mylony z mleczajem wełnianką (włochaty brzeg, trujący).", lookalikeEn: "Watch for woolly milk cap (hairy margin, toxic)." },
      { id: "armillaria-mellea", status: "edible", pl: "Opieńka miodowa", en: "Honey Fungus", latin: "Armillaria mellea", cap: "#b4833e", spots: true, gills: true, descPl: "Rośnie kępami na drewnie; wymaga dokładnego obgotowania.", descEn: "Grows in clusters on wood; requires thorough cooking.", lookalikePl: "Bardzo uważaj na trującą maślankę wiązkową!", lookalikeEn: "Beware the toxic sulphur tuft!" },
      { id: "agaricus-campestris", status: "edible", pl: "Pieczarka polna", en: "Field Mushroom", latin: "Agaricus campestris", cap: "#e2e8f0", spots: false, gills: true, descPl: "Łąkowy grzyb o różowiejących, potem czekoladowych blaszkach.", descEn: "Meadow mushroom with gills turning pink then chocolate brown.", lookalikePl: "Śmiertelnie groźny muchomor sromotnikowy ma białe blaszki.", lookalikeEn: "Deadly death cap has permanently white gills." },
      { id: "amanita-muscaria", status: "inedible", pl: "Muchomor czerwony", en: "Fly Agaric", latin: "Amanita muscaria", cap: "#dc2626", spots: true, gills: true, descPl: "Grzyb trujący / psychoaktywny — czerwony kapelusz w białe kropki.", descEn: "Toxic / poisonous mushroom — bright red cap with white spots.", lookalikePl: "Zawsze omijaj z daleka.", lookalikeEn: "Always avoid." },
      { id: "amanita-phalloides", status: "inedible", pl: "Muchomor sromotnikowy", en: "Death Cap", latin: "Amanita phalloides", cap: "#84a93c", spots: false, gills: true, descPl: "Śmiertelnie trujący! Posiada pochwę u nasady trzonu i białe blaszki.", descEn: "Deadly poisonous! Has a basal volva sac and white gills.", lookalikePl: "Najczęstsza przyczyna zatruć — łatwo mylony z kanią/czubajką.", lookalikeEn: "Most dangerous lookalike to edible field mushrooms." },
      { id: "amanita-virosa", status: "inedible", pl: "Muchomor jadowity", en: "Destroying Angel", latin: "Amanita virosa", cap: "#f8fafc", spots: false, gills: true, descPl: "Śmiertelnie trujący, śnieżnobiały grzyb z pochwą u podstawy.", descEn: "Deadly poisonous pure-white mushroom with a basal volva.", lookalikePl: "Łatwo pomylić z białą pieczarką.", lookalikeEn: "Easily mistaken for white button mushrooms." },
      { id: "amanita-pantherina", status: "inedible", pl: "Muchomor plamisty", en: "Panther Cap", latin: "Amanita pantherina", cap: "#57534e", spots: true, gills: true, descPl: "Silnie trujący; brązowy kapelusz z równymi białymi łatkami.", descEn: "Strongly poisonous; brown cap with neat white warts.", lookalikePl: "Mylony z jadalnymi czubajkami lub muchomorem twardawym.", lookalikeEn: "Confused with parasols or blushers." },
      { id: "tylopilus-felleus", status: "inedible", pl: "Goryczak żółciowy (Szatanek)", en: "Bitter Bolete", latin: "Tylopilus felleus", cap: "#b47b56", spots: false, gills: false, descPl: "Niejadalny przez silnie gorzki smak, który psuje cały zbiór.", descEn: "Inedible due to intense bitterness that ruins a basket.", lookalikePl: "Bardzo podobny do borowika.", lookalikeEn: "Closely resembles porcini." },
      { id: "hypholoma-fasciculare", status: "inedible", pl: "Maślanka wiązkowa", en: "Sulphur Tuft", latin: "Hypholoma fasciculare", cap: "#eab308", spots: false, gills: true, descPl: "Trująca; gęste kępki na pniakach, zielonkawo-żółte blaszki.", descEn: "Poisonous; dense clusters on stumps with greenish-yellow gills.", lookalikePl: "Często mylona z opieńką miodową.", lookalikeEn: "Often confused with honey fungus." },
      { id: "galerina-marginata", status: "inedible", pl: "Hełmówka obrzeżona", en: "Funeral Bell", latin: "Galerina marginata", cap: "#92400e", spots: false, gills: true, descPl: "Śmiertelnie trująca; niewielki brązowy grzyb na drewnie.", descEn: "Deadly poisonous; small brown wood-rotting mushroom.", lookalikePl: "Niebezpiecznie podobna do łysiczek lub opieniek.", lookalikeEn: "Dangerously similar to small edible wood mushrooms." },
      { id: "paxillus-involutus", status: "inedible", pl: "Krowiak podwinięty (Olszówka)", en: "Brown Roll-Rim", latin: "Paxillus involutus", cap: "#78350f", spots: false, gills: true, descPl: "Uznawany za trujący — wywołuje groźne reakcje autoimmunologiczne.", descEn: "Considered poisonous — can trigger severe autoimmune reactions.", lookalikePl: "Nie zbieraj mimo dawnych tradycji.", lookalikeEn: "Do not pick despite historical myths." }
    ];

    function mushroomSvg(m) {
      const spotsHtml = m.spots ? `<circle cx="48" cy="40" r="5" fill="#fff"/><circle cx="72" cy="34" r="6" fill="#fff"/><circle cx="60" cy="50" r="4" fill="#fff"/>` : "";
      const gillsHtml = m.gills ? `<path d="M30 62 Q60 72 90 62" stroke="#f8fafc" stroke-width="4" fill="none"/>` : `<rect x="36" y="60" width="48" height="8" rx="4" fill="#fde68a"/>`;
      return `<svg viewBox="0 0 120 110" class="w-20 h-20 shrink-0 rounded-xl bg-slate-100 dark:bg-slate-800 p-1" aria-hidden="true">
        <rect x="52" y="58" width="16" height="38" rx="7" fill="#f1f5f9" stroke="#cbd5e1" stroke-width="2"/>
        <path d="M18 62 C18 28, 102 28, 102 62 Z" fill="${m.cap}" stroke="#0f172a" stroke-opacity="0.15" stroke-width="2"/>
        ${gillsHtml}${spotsHtml}
      </svg>`;
    }

    const DATA = {
      countries: [
        {
          code: "GB", name: "Wielka Brytania", nameEn: "United Kingdom", currency: "GBP",
          emergency: [{ label: "Alarmowy", num: "999" }, { label: "NHS", num: "111" }, { label: "Policja", num: "101" }],
          cities: [
            {
              id: "gb-wisbech", name: "Wisbech", region: "Cambridgeshire", coords: [52.6661, 0.1597],
              timetables: [
                { type: "bus", line: "Stagecoach Excel", route: "Wisbech ↔ Peterborough / King's Lynn", times: "co 30–60 min (06:15–22:00)" },
                { type: "train", line: "Najbliższe stacje: March / Peterborough", route: "Połączenia przesiadkowe do London King's Cross", times: "wg rozkładu National Rail" }
              ],
              places: {
                camperSites: [
                  { name: "Cromwell View Camping & Caravan Site (okolice)", address: "Wisbech / Fenland, PE14", note: "Stanowiska dla kamperów i przyczep, prąd i woda" },
                  { name: "Three Holes / Upwell Moorings & CL Site", address: "Upwell, PE14", note: "Spokojny nocleg dla kampera nad kanałem" }
                ],
                trails: [
                  { name: "River Nene & Fenland Walk", address: "Wisbech → Nene Quay → Wisbech Park", note: "Łatwa trasa spacerowa i rodzinna · ~6.5 km" },
                  { name: "Wisbech – Outwell Cycle Path", address: "Wisbech Park → River Nene towpath", note: "Płaska trasa rowerowa · ~13.2 km" }
                ],
                touristShelters: [
                  { name: "YHA King's Lynn / Fenland Hostel (okolice)", address: "King's Lynn / Cambridgeshire", note: "Nocleg turystyczny dla piechurów i rowerzystów" }
                ],
                freeParking: [{ name: "Horsefair Shopping Centre Car Park", address: "Horsefair, PE13 1AR" }],
                paidParking: [{ name: "Church Terrace Car Park", address: "Church Terrace, PE13 1BJ" }],
                banks: [{ name: "Lloyds Bank / ATM", address: "10 Market Pl, PE13 1DP" }],
                lockers: [{ name: "InPost Locker (Tesco Extra)", address: "Cromwell Rd, PE14 0RG", hours: "24/7" }],
                churches: [{ name: "St Peter & St Paul Church", address: "Church Terrace, PE13 1BJ" }],
                cinemas: [{ name: "The Light Cinema Wisbech", address: "Cromwell Rd, PE14 0RG" }],
                taxi: [{ name: "Wisbech Local Taxi", phone: "+44 1945 588888", hours: "24/7" }],
                transport: [{ name: "Wisbech Bus Station", address: "Horsefair, PE13" }]
              }
            },
            {
              id: "gb-spalding", name: "Spalding", region: "Lincolnshire", coords: [52.7885, -0.1526],
              timetables: [
                { type: "train", line: "East Midlands Railway (EMR)", route: "Spalding ↔ Peterborough / Lincoln", times: "06:22, 07:25, co 60 min" },
                { type: "bus", line: "Stagecoach 505 / Interconnect", route: "Spalding ↔ King's Lynn / Boston", times: "07:05, 08:35, co 60 min" }
              ],
              places: {
                camperSites: [{ name: "Spalding Touring & Caravan Park (okolice)", address: "Lincolnshire, PE11 / PE12", note: "Miejsca noclegowe dla kamperów, przyłącze prądu" }],
                trails: [{ name: "River Welland Towpath Walk", address: "Spalding Town → Ayscoughfee Hall", note: "Trasa piesza nad rzeką · ~5 km" }],
                touristShelters: [{ name: "Spalding Guest House & Hostel Options", address: "Spalding, PE11", note: "Noclegi turystyczne przy szlaku" }],
                freeParking: [{ name: "Springfields Outlet Car Park", address: "Camel Gate, PE12 6EU" }],
                paidParking: [{ name: "Winfrey Avenue Car Park", address: "Winfrey Ave, PE11 1DA" }],
                banks: [{ name: "Lloyds Bank / ATM", address: "15 Market Pl, PE11 1SL" }],
                lockers: [{ name: "InPost Locker (Sainsbury's)", address: "Holland Market, PE11 1RQ", hours: "24/7" }],
                churches: [{ name: "St Mary & St Nicolas Church", address: "Church St, PE11 2PB" }],
                theatres: [{ name: "South Holland Centre", address: "23 Market Pl, PE11 1SS", phone: "+44 1775 764777" }],
                shops: [{ name: "Springfields Outlet", address: "Camel Gate, PE12 6EU" }],
                taxi: [{ name: "Spalding Taxis", phone: "+44 1775 766666" }],
                transport: [{ name: "Spalding Railway Station", address: "Station St, PE11 1EY" }]
              }
            },
            {
              id: "gb-boston", name: "Boston", region: "Lincolnshire", coords: [52.9789, -0.0266],
              timetables: [
                { type: "train", line: "EMR Poacher Line", route: "Boston ↔ Nottingham / Grantham / Skegness", times: "06:10, 07:40, co 60 min" },
                { type: "bus", line: "Brylaine / Stagecoach", route: "Boston ↔ Spalding / Kirton", times: "wybrane kursy 07:00–19:00" }
              ],
              places: {
                camperSites: [{ name: "Boston West / Touring Site (okolice)", address: "Hubberts Bridge, PE20", note: "Nocleg dla kamperów z dostępem do sanitariatów" }],
                trails: [{ name: "Water Rail Way (Boston – Lincoln)", address: "Boston → River Witham", note: "Długa trasa rowerowa i piesza" }],
                freeParking: [{ name: "Asda Boston Customer Car Park", address: "Sleaford Rd, PE21 8EH" }],
                paidParking: [{ name: "Botolph Street Car Park", address: "Botolph St, PE21 6BA" }],
                banks: [{ name: "Lloyds Bank Boston", address: "17 Market Pl, PE21 6EH" }],
                lockers: [{ name: "InPost Locker (Asda Boston)", address: "Sleaford Rd, PE21 8EH", hours: "24/7" }],
                churches: [{ name: "St Botolph's Church (Boston Stump)", address: "Church St, PE21 6NW" }],
                theatres: [{ name: "Blackfriars Theatre & Arts Centre", address: "Spain Ln, PE21 6HP" }],
                taxi: [{ name: "Boston Cabs", phone: "+44 1205 353535" }],
                transport: [{ name: "Boston Railway Station", address: "Station Approach, PE21 8RN" }]
              }
            },
            {
              id: "gb-kirton", name: "Kirton", region: "Lincolnshire", coords: [52.9277, -0.0688],
              timetables: [{ type: "bus", line: "Brylaine B1 / B2", route: "Kirton ↔ Boston / Spalding", times: "07:18, 09:18, 12:18, 15:18, 17:45" }],
              places: {
                camperSites: [{ name: "Fenland CL Touring Site (Kirton / okolice)", address: "Kirton, PE20", note: "Kameralne miejsce postojowe na nocleg" }],
                trails: [{ name: "Kirton – Boston Fenland Footpath", address: "Kirton High St → Boston", note: "Trasa piesza wśród pól" }],
                freeParking: [{ name: "Co-op Food Kirton Car Park", address: "High St, PE20 1EG" }],
                banks: [{ name: "ATM Co-op Food Kirton", address: "High St, PE20 1EG", hours: "24/7" }],
                churches: [{ name: "SS Peter & Paul Church Kirton", address: "Church Ln, PE20 1LD" }],
                shops: [{ name: "Co-op Food Kirton", address: "High St, PE20 1EG" }],
                transport: [{ name: "Kirton High Street Bus Stop", address: "PE20 1EG" }]
              }
            }
          ]
        },
        {
          code: "PL", name: "Polska", nameEn: "Poland", currency: "PLN",
          emergency: [{ label: "Alarmowy", num: "112" }, { label: "Pogotowie", num: "999" }, { label: "Policja", num: "997" }, { label: "Straż", num: "998" }],
          cities: [
            {
              id: "pl-jaslo", name: "Jasło", region: "Podkarpackie", coords: [49.7453, 21.4719],
              timetables: [
                { type: "train", line: "Polregio / PKP L108", route: "Jasło ↔ Rzeszów / Krosno / Zagórz", times: "05:38, 07:14, 11:20, 15:42, 18:10" },
                { type: "bus", line: "MKS / PKS / Busy", route: "Jasło ↔ Kraków / Tarnów / Gorlice", times: "co 20–60 min w godz. 05:30–21:00" }
              ],
              places: {
                camperSites: [
                  { name: "Camper Park / Pole biwakowe (okolice Karpackiej Troi)", address: "Trzcinica / Jasło", note: "Spokojny postój dla kampera blisko skansenu" },
                  { name: "Pole namiotowe / kemping w Beskidzie Niskim", address: "Krempna / Bartne (okolice Jasła)", note: "Nocleg kamperem w pobliżu Magurskiego Parku Narodowego" }
                ],
                trails: [
                  { name: "Szlak na Magurę Małastowską (Beskid Niski)", address: "Jasło → Przełęcz Małastowska", note: "Szlak górski · 14.5 km · +460 m" },
                  { name: "Pętla rowerowa nad Wisłoką i do Trzcinicy", address: "Jasło → Karpacka Troja", note: "Trasa rowerowa · 16.8 km" },
                  { name: "Spacer miejski: Rynek, Fara i Park Miejski", address: "Jasło Centrum", note: "Trasa miejska · 4.2 km" }
                ],
                touristShelters: [
                  { name: "Schronisko PTTK na Magurze Małastowskiej", address: "Magura Małastowska (Beskid Niski)", note: "Klasyczne schronisko górskie PTTK" },
                  { name: "Schronisko PTTK im. W. Pola w Bartnem", address: "Bartne, Beskid Niski", note: "Baza noclegowa na Głównym Szlaku Beskidzkim" },
                  { name: "Bacówka PTTK w Bartnem", address: "Bartne 28", note: "Kameralne schronisko górskie" }
                ],
                freeParking: [{ name: "Parking Galeria Jasło", address: "ul. Lwowska 45, 38-200 Jasło" }],
                paidParking: [{ name: "Strefa Płatnego Parkowania — Rynek", address: "Rynek, 38-200 Jasło" }],
                banks: [{ name: "PKO Bank Polski (Oddział + Bankomat)", address: "ul. Czackiego 1, 38-200 Jasło" }],
                lockers: [{ name: "Paczkomat InPost (Galeria Jasło)", address: "ul. Lwowska 45, 38-200 Jasło", hours: "24/7" }],
                churches: [{ name: "Kościół Farny pw. Wniebowzięcia NMP", address: "ul. Farna 2, 38-200 Jasło" }],
                concerts: [{ name: "Jasielski Dom Kultury (JDK)", address: "ul. Kołłątaja 1, 38-200 Jasło" }],
                cinemas: [{ name: "Kino Syrena", address: "ul. Kołłątaja 1, 38-200 Jasło" }],
                hotels: [{ name: "Hotel Imperial Jasło", address: "ul. Jana Pawła II" }],
                hospitals: [{ name: "Szpital Specjalistyczny w Jaśle (SOR)", address: "ul. Lwowska 22", hours: "24/7" }],
                taxi: [{ name: "Taxi Jasło (T. Frączek)", phone: "+48 509 248 547", hours: "24/7" }],
                transport: [{ name: "Stacja PKP / Dworzec Jasło", address: "ul. Kolejowa 1" }]
              }
            },
            {
              id: "pl-rzeszow", name: "Rzeszów", region: "Podkarpackie", coords: [50.0412, 21.9991],
              timetables: [
                { type: "bus", line: "MPK Rzeszów 51", route: "Rzeszów Główny ↔ Lotnisko Jasionka", times: "co 30–60 min" },
                { type: "train", line: "PKP IC / Polregio / PKA", route: "Rzeszów Główny ↔ Kraków / Jasło / Przemyśl", times: "częste kursy co 20–45 min" }
              ],
              places: {
                camperSites: [{ name: "Camper Park nad Wisłokiem / Żwirownia", address: "ul. Kwiatkowskiego, Rzeszów", note: "Dogodne miejsce na postój kamperem w pobliżu wody" }],
                trails: [{ name: "Bulwary nad Wisłokiem i Rynek", address: "Rzeszów", note: "Trasa rowerowa i piesza · 11.4 km" }],
                touristShelters: [{ name: "Szkolne Schronisko Młodzieżowe (PTSM)", address: "ul. Hetmańska, Rzeszów", note: "Tani nocleg turystyczny" }],
                freeParking: [{ name: "Parking Millenium Hall", address: "ul. Kopisto 1, Rzeszów" }],
                paidParking: [{ name: "Strefa Płatnego Parkowania (Centrum)", address: "ul. 3 Maja / Rynek, Rzeszów" }],
                banks: [{ name: "PKO BP / ING Bank Śląski", address: "ul. 3 Maja, Rzeszów" }],
                lockers: [{ name: "Paczkomat InPost (Millenium Hall)", address: "ul. Kopisto 1, Rzeszów", hours: "24/7" }],
                churches: [{ name: "Kościół Farny", address: "pl. Farny 5, Rzeszów" }],
                theatres: [{ name: "Teatr im. Wandy Siemaszkowej", address: "ul. Sokoła 7/9" }],
                taxi: [{ name: "Radio Taxi Rzeszów", phone: "19191", hours: "24/7" }],
                transport: [{ name: "Rzeszów Główny PKP", address: "pl. Dworcowy 1" }]
              }
            },
            {
              id: "pl-krakow", name: "Kraków", region: "Małopolskie", coords: [50.0647, 19.9450],
              timetables: [
                { type: "train", line: "SKA1 Koleje Małopolskie", route: "Kraków Główny ↔ Lotnisko Balice", times: "co 30 min" },
                { type: "bus", line: "MDA / MPK / FlixBus", route: "Kraków ↔ Katowice / Zakopane / Rzeszów", times: "co 15–60 min" }
              ],
              places: {
                camperSites: [
                  { name: "Camping Smok (Kraków)", address: "ul. Kamedulska 18, Kraków", note: "Popularny kemping i camper park z prądem i serwisem" },
                  { name: "Camping Clepardia", address: "ul. Mackiewicza 14, Kraków", note: "Stanowiska dla kamperów, sanitariaty, blisko centrum" }
                ],
                trails: [
                  { name: "Trakt Królewski, Kazimierz i Bulwary Wiślane", address: "Kraków", note: "Trasa piesza · 7.8 km" },
                  { name: "Wiślana Trasa Rowerowa — odcinek krakowski", address: "Salwator → Tyniec", note: "Trasa rowerowa · 18 km" }
                ],
                touristShelters: [{ name: "Szkolne Schronisko Młodzieżowe w Krakowie", address: "ul. Grochowa 21, Kraków", note: "Baza turystyczna i grupy" }],
                freeParking: [{ name: "Parking P+R (wybrane punkty)", address: "Kraków" }],
                paidParking: [{ name: "Obszar Płatnego Parkowania", address: "Centrum, Kraków" }],
                banks: [{ name: "Bankomat / Oddziały", address: "Rynek Główny, Kraków" }],
                lockers: [{ name: "Paczkomat InPost (Galeria Krakowska)", address: "ul. Pawia 5, Kraków", hours: "24/7" }],
                churches: [{ name: "Bazylika Mariacka", address: "pl. Mariacki 5, Kraków" }],
                theatres: [{ name: "Teatr im. Juliusza Słowackiego", address: "pl. Św. Ducha 1" }],
                taxi: [{ name: "Kraków Radio Taxi", phone: "+48 12 196 22", hours: "24/7" }],
                transport: [{ name: "Kraków Główny PKP / MDA", address: "ul. Pawia 5a" }]
              }
            }
          ]
        }
      ]
    };

    const readLS = (k, fb) => { try { const r = localStorage.getItem(k); return r ? JSON.parse(r) : fb; } catch { return fb; } };
    const writeLS = (k, v) => { try { localStorage.setItem(k, JSON.stringify(v)); } catch {} };
    const esc = (s) => String(s || "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;");
    const cleanTel = (p) => String(p || "").replace(/[^0-9+]/g, "");

    let currentLang = localStorage.getItem(LS.lang) || "pl";
    let currentCountry = DATA.countries[0];
    let currentCity = currentCountry.cities[0];
    let activeCat = "camperSites";
    let activeTtFilter = "all";
    let activeMshFilter = "all";
    let lastAiSuggestions = [];

    function toast(msg) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.classList.add("show");
      clearTimeout(toast._t);
      toast._t = setTimeout(() => el.classList.remove("show"), 2600);
    }

    window.copyUrl = (url) => {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(url).then(() => {
          toast(currentLang === "en" ? "Link copied — paste in browser" : "Skopiowano link — wklej w przeglądarce");
        }).catch(() => toast(url));
      } else {
        toast(url);
      }
    };

    function catLabel(c) { return currentLang === "en" ? c.en : c.pl; }

    function getItems(city, catId) {
      const base = (city.places && city.places[catId]) || [];
      const custom = ((readLS(LS.custom, {})[city.id] || {})[catId]) || [];
      const osm = ((readLS(LS.osm, {})[city.id] || {})[catId]) || [];
      return [...custom, ...osm, ...base];
    }

    function applyLang() {
      const en = currentLang === "en";
      document.documentElement.lang = currentLang;
      document.getElementById("langSelect").value = currentLang;
      document.getElementById("globalSearch").placeholder = en ? "🔍 Search city, camper site, trail, shelter, bank..." : "🔍 Szukaj miasta, kampera, szlaku, schroniska, banku...";
      document.getElementById("placeFilter").placeholder = en ? "🔎 Filter in this category..." : "🔎 Filtruj w tej kategorii...";
      document.getElementById("openCustomBtn").textContent = en ? "+ Add" : "+ Dodaj";
      document.getElementById("osmCityBtn").textContent = en ? "🔄 Fetch online (OSM)" : "🔄 Pobierz z sieci (OSM)";
      document.getElementById("osmSearchBtn").textContent = en ? "🔎 Search more (OSM)" : "🔎 Szukaj więcej (OSM)";
      document.getElementById("osmGpsBtn").textContent = en ? "📡 OSM from GPS" : "📡 OSM z GPS";
      document.getElementById("googleFetchBtn").textContent = en ? "🌐 Open in Google" : "🌐 Pobierz z Google";
      document.getElementById("clearOsmBtn").textContent = en ? "🗑️ Clear OSM" : "🗑️ Wyczyść OSM";
      document.getElementById("quickCamperSitesBtn").textContent = en ? "🚐 Camper sites" : "🚐 Kampery (nocleg)";
      document.getElementById("quickTrailsBtn").textContent = en ? "🥾 Tourist trails" : "🥾 Szlaki turystyczne";
      document.getElementById("quickTouristSheltersBtn").textContent = en ? "🏕️ Tourist shelters" : "🏕️ Schroniska turystyczne";
      document.getElementById("quickTimetablesBtn").textContent = en ? "🚆 Timetables (bus / train)" : "🚆 Rozkłady (bus / pociąg)";
      document.getElementById("quickTaxiBtn").textContent = en ? "🚕 Taxi numbers" : "🚕 Numery Taxi";
      document.getElementById("quickFreeParkingBtn").textContent = en ? "🅿️ Free parking" : "🅿️ Bezpłatne parkingi";
      document.getElementById("quickPaidParkingBtn").textContent = en ? "💳 Paid parking" : "💳 Płatne parkingi";
      document.getElementById("quickHotelsBtn").textContent = en ? "🏨 Hotels" : "🏨 Hotele";
      document.getElementById("quickConcertsBtn").textContent = en ? "🎵 Concerts" : "🎵 Koncerty";
      document.getElementById("quickTheatresBtn").textContent = en ? "🎭 Theatres" : "🎭 Teatry";
      document.getElementById("quickBanksBtn").textContent = en ? "🏦 Banks / ATMs" : "🏦 Banki / ATM";
      document.getElementById("quickLockersBtn").textContent = en ? "📦 Lockers" : "📦 Paczkomaty";
      document.getElementById("quickChurchesBtn").textContent = en ? "⛪ Churches" : "⛪ Kościoły";
      document.getElementById("navPlaces").textContent = en ? "Places" : "Miejsca";
      document.getElementById("navPlanner").textContent = en ? "Planner" : "Planer";
      document.getElementById("navBudget").textContent = en ? "Budget" : "Budżet";
      document.getElementById("navFavorites").textContent = en ? "Saved" : "Ulubione";
      document.getElementById("navMushrooms").textContent = en ? "Mushrooms" : "Grzyby";
      document.getElementById("navData").textContent = en ? "Data" : "Dane";
      document.getElementById("plannerHeading").textContent = en ? "Day planner" : "Planer dnia";
      document.getElementById("plannerSubmitBtn").textContent = en ? "+ Add to plan" : "+ Dodaj do planu";
      document.getElementById("aiPlannerTitle").textContent = en ? "✨ AI day-plan suggestions" : "✨ Sugestie AI do planu dnia";
      document.getElementById("aiPlannerHint").placeholder = en ? "Extra hint (e.g. with dog, 4 hours, low budget)..." : "Dodatkowa wskazówka (np. z psem, 4 godziny, budżetowo)...";
      document.getElementById("aiSuggestBtn").textContent = en ? "✨ Generate AI suggestions" : "✨ Generuj sugestie AI";
      document.getElementById("aiAddAllBtn").textContent = en ? "➕ Add all to plan" : "➕ Dodaj wszystkie do planu";
      document.getElementById("timetablesTitle").textContent = en ? "🕒 Bus & train timetables" : "🕒 Rozkłady jazdy (autobusy i pociągi)";
      document.getElementById("timetablesSub").textContent = en ? "Indicative · works offline" : "Orientacyjnie · działa offline";
      applyTheme(localStorage.getItem(LS.dark) === "true");
    }

    function applyTheme(dark) {
      document.body.classList.toggle("dark", dark);
      const en = currentLang === "en";
      document.getElementById("themeBtn").textContent = dark ? (en ? "☀️ Light" : "☀️ Jasny") : (en ? "🌙 Dark" : "🌙 Ciemny");
    }

    function renderSelectors() {
      const cSel = document.getElementById("countrySelect");
      cSel.innerHTML = DATA.countries.map((c) => `<option value="${c.code}" class="text-slate-900">${esc(currentLang === "en" ? c.nameEn : c.name)} (${c.currency})</option>`).join("");
      cSel.value = currentCountry.code;
      const ciSel = document.getElementById("citySelect");
      ciSel.innerHTML = currentCountry.cities.map((ci) => `<option value="${ci.id}" class="text-slate-900">${esc(ci.name)}</option>`).join("");
      ciSel.value = currentCity.id;
    }

    function renderHeader() {
      const en = currentLang === "en";
      document.getElementById("cityTitle").textContent = currentCity.name;
      document.getElementById("cityMeta").textContent = `${en ? currentCountry.nameEn : currentCountry.name} · ${currentCity.region} · ${currentCountry.currency}`;
      document.getElementById("emergencyStrip").innerHTML = currentCountry.emergency.map((e) => `<a href="tel:${cleanTel(e.num)}" class="px-2.5 py-1 rounded-full text-[11.5px] font-bold bg-red-600/60 border border-red-200/70 whitespace-nowrap">📞 ${esc(e.label)}: ${esc(e.num)}</a>`).join("");
      const badge = document.getElementById("onlineBadge");
      badge.textContent = navigator.onLine ? "Online" : "Offline";
      badge.className = navigator.onLine ? "text-[11px] font-bold px-2 py-0.5 rounded-full bg-emerald-500/30 border border-emerald-200/60" : "text-[11px] font-bold px-2 py-0.5 rounded-full bg-amber-500/40 border border-amber-200/70";
      const totalCatsWithData = CATS.filter((c) => getItems(currentCity, c.id).length > 0).length;
      document.getElementById("cityStats").textContent = en ? `${totalCatsWithData}/${CATS.length} categories` : `${totalCatsWithData}/${CATS.length} kategorii`;
    }

    function renderFilters() {
      const qStrip = document.getElementById("quickFilterStrip");
      qStrip.innerHTML = QUICK_CATS.map((id) => {
        const c = CATS.find((x) => x.id === id);
        return c ? `<button type="button" class="chip ${activeCat === id ? "active" : ""}" data-cat="${id}">${c.icon} ${esc(catLabel(c))}</button>` : "";
      }).join("");
      const cStrip = document.getElementById("categoryStrip");
      cStrip.innerHTML = CATS.map((c) => `<button type="button" class="chip ${activeCat === c.id ? "active" : ""}" data-cat="${c.id}">${c.icon} ${esc(catLabel(c))} (${getItems(currentCity, c.id).length})</button>`).join("");
      document.querySelectorAll("[data-cat]").forEach((btn) => {
        btn.onclick = () => { activeCat = btn.dataset.cat; renderFilters(); renderPlaces(); };
      });
    }

    function renderTimetables() {
      const box = document.getElementById("timetablesBox");
      const tts = currentCity.timetables || [];
      if (activeCat !== "transport") { box.classList.add("hidden"); return; }
      box.classList.remove("hidden");
      const filtered = activeTtFilter === "all" ? tts : tts.filter((t) => t.type === activeTtFilter);
      const en = currentLang === "en";
      document.getElementById("timetablesList").innerHTML = filtered.length
        ? filtered.map((t) => {
            const icon = t.type === "train" ? "🚆" : "🚌";
            const badge = t.type === "train" ? (en ? "Train" : "Pociąg") : (en ? "Bus" : "Autobus");
            return `<div class="p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800/70 text-xs space-y-0.5"><div class="flex items-center justify-between"><span class="font-bold">${icon} ${esc(t.line)}</span><span class="px-2 py-0.5 rounded-full bg-blue-100 text-blue-800 dark:bg-blue-900/40 dark:text-blue-200 font-bold text-[10px]">${badge}</span></div><div class="muted">${esc(t.route)}</div><div class="font-semibold">${esc(t.times)}</div></div>`;
          }).join("")
        : `<div class="text-xs muted">${en ? "No entries for this filter." : "Brak kursów dla tego filtra."}</div>`;

      const transitMapsUrl = `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(`dworzec ${currentCity.name}`)}`;
      const links = currentCountry.code === "GB"
        ? [
            { label: "🚆 National Rail Live", url: "https://www.nationalrail.co.uk/live-trains/" },
            { label: "🚌 Traveline UK", url: "https://www.traveline.info/" },
            { label: "🗺️ Google Maps Transit", url: transitMapsUrl },
            { label: "🌍 Rome2Rio", url: `https://www.rome2rio.com/s/${encodeURIComponent(currentCity.name)}` }
          ]
        : [
            { label: "🗺️ Google Maps Transit", url: transitMapsUrl },
            { label: "🌍 Rome2Rio (działa z UK)", url: `https://www.rome2rio.com/s/${encodeURIComponent(currentCity.name)}` },
            { label: "🚆 Omio (PL / EU)", url: "https://www.omio.com/" },
            { label: "🚆 Koleo", url: "https://koleo.pl/" },
            { label: "🚆 PKP Intercity", url: "https://www.intercity.pl/pl/" },
            { label: "🚆 Portal Pasażera PKP", url: "https://portalpasazera.pl/" },
            { label: "🚌 e-podróżnik.pl", url: "https://www.e-podroznik.pl/" }
          ];

      document.getElementById("timetablesLinks").innerHTML = links.map((l) => `
        <div class="flex items-center justify-between gap-2 p-2 rounded-xl bg-slate-100 dark:bg-slate-800/70">
          <a href="${l.url}" target="_blank" rel="noopener noreferrer" class="text-xs font-bold text-blue-700 dark:text-blue-300 underline truncate">${esc(l.label)}</a>
          <div class="flex gap-1 shrink-0">
            <button type="button" class="btn py-1 px-2 text-[11px]" onclick="copyUrl('${esc(l.url)}')">📋 ${en ? "Copy" : "Kopiuj"}</button>
            <a href="${l.url}" target="_blank" rel="noopener noreferrer" class="btn btn-primary py-1 px-2 text-[11px]">↗</a>
          </div>
        </div>
      `).join("");

      document.getElementById("timetablesNotice").textContent = currentCountry.code === "PL"
        ? (en ? "If a link is blocked in preview or from outside PL, tap Copy and open it in your browser, or use Google Maps / Rome2Rio / Omio." : "Jeśli link nie otwiera się w podglądzie lub jest blokowany spoza PL/przez VPN, kliknij Kopiuj i wklej w przeglądarce albo użyj Google Maps / Rome2Rio / Omio.")
        : (en ? "If preview blocks external tabs, tap Copy and paste the link into your browser." : "Jeśli podgląd blokuje zewnętrzne karty, kliknij Kopiuj i wklej link w przeglądarce.");
    }

    function isFav(id) { return readLS(LS.favs, []).some((x) => x.id === id); }
    window.toggleFav = (id, name, address, phone) => {
      let favs = readLS(LS.favs, []);
      const idx = favs.findIndex((x) => x.id === id);
      if (idx >= 0) { favs.splice(idx, 1); toast(currentLang === "en" ? "Removed from saved" : "Usunięto z ulubionych"); }
      else { favs.unshift({ id, name, address, phone, city: currentCity.name }); toast(currentLang === "en" ? "Saved to favorites" : "Dodano do ulubionych"); }
      writeLS(LS.favs, favs); renderPlaces(); renderFavorites();
    };

    function renderPlaces() {
      renderTimetables();
      const q = (document.getElementById("placeFilter").value || "").toLowerCase().trim();
      let items = getItems(currentCity, activeCat);
      if (q) items = items.filter((it) => `${it.name || ""} ${it.address || ""} ${it.note || ""}`.toLowerCase().includes(q));
      const cat = CATS.find((c) => c.id === activeCat) || CATS[0];
      const list = document.getElementById("placesList");
      if (!items.length) {
        list.innerHTML = `<div class="surface p-4 text-center text-sm muted">${currentLang === "en" ? "No entries yet. Tap Fetch online (OSM)." : "Brak wpisów. Kliknij Pobierz z sieci (OSM)."}</div>`;
        return;
      }
      list.innerHTML = items.map((it) => {
        const id = `${currentCity.id}-${activeCat}-${it.name}`;
        const tel = cleanTel(it.phone);
        const mapUrl = `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(`${it.name} ${it.address || currentCity.name}`)}`;
        const fav = isFav(id);
        return `<div class="surface p-3 space-y-1.5"><div class="flex items-start justify-between gap-2"><div class="font-bold text-sm">${cat.icon} ${esc(it.name)}</div><span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-blue-100 text-blue-800 dark:bg-blue-900/40 dark:text-blue-200">${it.source === "osm" ? "OSM" : it.source === "custom" ? (currentLang === "en" ? "Custom" : "Własne") : esc(catLabel(cat))}</span></div>${it.address ? `<div class="text-xs muted">${esc(it.address)}</div>` : ""}${it.hours ? `<div class="text-xs font-semibold">${esc(it.hours)}</div>` : ""}${it.phone ? `<div class="text-xs muted">Tel: ${esc(it.phone)}</div>` : ""}${it.note ? `<div class="text-xs muted">${esc(it.note)}</div>` : ""}<div class="flex flex-wrap gap-1.5 pt-1">${tel ? `<a href="tel:${tel}" class="btn btn-primary text-xs py-1.5 px-2.5">📞 ${currentLang === "en" ? "Call" : "Zadzwoń"}</a>` : ""}<a href="${mapUrl}" target="_blank" rel="noopener" class="btn text-xs py-1.5 px-2.5">🗺️ ${currentLang === "en" ? "Map" : "Mapa"}</a><button type="button" class="btn text-xs py-1.5 px-2.5" onclick="toggleFav('${esc(id)}','${esc(it.name)}','${esc(it.address || "")}','${esc(it.phone || "")}')">${fav ? "★" : "☆"}</button></div></div>`;
      }).join("");
    }

    function renderFavorites() {
      const favs = readLS(LS.favs, []);
      document.getElementById("favBadge").textContent = String(favs.length);
      document.getElementById("favoritesList").innerHTML = favs.length
        ? favs.map((f) => `<div class="surface p-3 flex items-center justify-between gap-2"><div><div class="font-bold text-sm">⭐ ${esc(f.name)}</div><div class="text-xs muted">${esc(f.city || "")} · ${esc(f.address || "")}</div></div><button type="button" class="btn btn-danger text-xs" onclick="toggleFav('${esc(f.id)}','${esc(f.name)}','${esc(f.address || "")}','${esc(f.phone || "")}')">✕</button></div>`).join("")
        : `<div class="surface p-4 text-center text-sm muted">${currentLang === "en" ? "No saved places." : "Brak ulubionych miejsc."}</div>`;
    }

    function renderMushrooms() {
      const en = currentLang === "en";
      document.getElementById("mushroomsTitle").textContent = en ? `🍄 Mushroom Guide — Edible & Inedible (${MUSHROOMS.length})` : `🍄 Katalog grzybów — jadalne i niejadalne (${MUSHROOMS.length})`;
      document.getElementById("mushroomsWarning").textContent = en ? "⚠️ Never pick or eat wild mushrooms unless you are 100% certain of identification." : "⚠️ Nigdy nie zbieraj ani nie jedz grzybów, co do których nie masz 100% pewności.";
      document.getElementById("mushroomSearch").placeholder = en ? "🔎 Search mushroom (e.g. porcini, chanterelle, fly agaric)..." : "🔎 Szukaj grzyba (np. borowik, kurka, muchomor)...";
      const q = (document.getElementById("mushroomSearch").value || "").toLowerCase().trim();
      const list = MUSHROOMS.filter((m) => {
        if (activeMshFilter !== "all" && m.status !== activeMshFilter) return false;
        if (!q) return true;
        return `${m.pl} ${m.en} ${m.latin} ${m.descPl} ${m.descEn}`.toLowerCase().includes(q);
      });
      document.getElementById("mushroomsGrid").innerHTML = list.length
        ? list.map((m) => {
            const isEdible = m.status === "edible";
            const badgeCls = isEdible ? "bg-emerald-100 text-emerald-800 dark:bg-emerald-900/40 dark:text-emerald-200" : "bg-rose-100 text-rose-800 dark:bg-rose-900/40 dark:text-rose-200";
            const badgeTxt = isEdible ? (en ? "✅ Edible" : "✅ Jadalny") : (en ? "⛔ Inedible / Toxic" : "⛔ Niejadalny / Trujący");
            return `<div class="surface p-3 flex gap-3 items-start">${mushroomSvg(m)}<div class="space-y-1 min-w-0 flex-1"><div class="flex items-start justify-between gap-1.5"><div class="font-bold text-sm leading-snug">${esc(en ? m.en : m.pl)}</div><span class="text-[10px] font-bold px-2 py-0.5 rounded-full whitespace-nowrap ${badgeCls}">${badgeTxt}</span></div><div class="text-[11px] italic muted">${esc(m.latin)}</div><div class="text-xs">${esc(en ? m.descEn : m.descPl)}</div><div class="text-[11px] muted">${esc(en ? m.lookalikeEn : m.lookalikePl)}</div></div></div>`;
          }).join("")
        : `<div class="surface p-4 text-center text-sm muted col-span-full">${en ? "No mushrooms match your search." : "Brak grzybów pasujących do wyszukiwania."}</div>`;
    }

    function renderPlanner() {
      document.getElementById("plannerCity").textContent = currentCity.name;
      const all = readLS(LS.planner, {});
      const arr = all[currentCity.id] || [];
      document.getElementById("plannerList").innerHTML = arr.length
        ? arr.map((p, i) => `<div class="py-2 flex items-center justify-between text-sm"><div><span class="font-bold text-blue-600 mr-2">${esc(p.time || "--:--")}</span>${esc(p.title)}</div><button type="button" class="btn btn-danger py-0.5 px-2 text-xs" onclick="delPlan(${i})">✕</button></div>`).join("")
        : `<div class="py-2 text-xs muted">${currentLang === "en" ? "No items yet." : "Brak punktów w planie."}</div>`;
    }
    window.delPlan = (i) => { const all = readLS(LS.planner, {}); (all[currentCity.id] || []).splice(i, 1); writeLS(LS.planner, all); renderPlanner(); };

    window.addAiSuggestion = (idx) => {
      const item = lastAiSuggestions[idx]; if (!item) return;
      const all = readLS(LS.planner, {}); all[currentCity.id] = all[currentCity.id] || [];
      all[currentCity.id].push({ time: item.time || "", title: item.title });
      writeLS(LS.planner, all); renderPlanner();
      toast(currentLang === "en" ? "Added to planner" : "Dodano do planera");
    };

    function extractJsonArray(rawText) {
      if (!rawText || typeof rawText !== "string") return [];
      const cleaned = rawText.replace(/```json|```/gi, "").trim();
      try { const d = JSON.parse(cleaned); if (Array.isArray(d)) return d; if (d && Array.isArray(d.plan)) return d.plan; } catch {}
      const m = cleaned.match(/\[[\s\S]*\]/);
      if (m) { try { const p = JSON.parse(m[0]); if (Array.isArray(p)) return p; } catch {} }
      return [];
    }

    function buildLocalFallbackSuggestions(style, hint) {
      const en = currentLang === "en";
      const pick = (catId) => (getItems(currentCity, catId)[0]?.name) || "";
      const suffix = hint ? ` (${hint})` : "";
      const map = {
        sightseeing: [{ time: "09:30", title: (en ? "Start in " : "Start w ") + currentCity.name + suffix }, { time: "11:30", title: pick("trails") || pick("attractions") || (en ? "Trail / Landmarks" : "Szlak / Zabytki") }, { time: "14:00", title: pick("restaurants") || (en ? "Lunch" : "Obiad") }, { time: "16:30", title: pick("parks") || (en ? "Park walk" : "Spacer") }],
        family: [{ time: "09:30", title: (en ? "Breakfast " : "Śniadanie ") + currentCity.name + suffix }, { time: "11:00", title: pick("parks") || (en ? "Park" : "Park") }, { time: "13:30", title: pick("restaurants") || (en ? "Lunch" : "Obiad") }, { time: "15:30", title: pick("cinemas") || (en ? "Cinema" : "Kino") }],
        food: [{ time: "09:30", title: (en ? "Coffee & bakery" : "Kawa i piekarnia") + suffix }, { time: "13:30", title: pick("restaurants") || (en ? "Local lunch" : "Obiad") }, { time: "18:30", title: pick("shops") || (en ? "Market" : "Targ") }],
        culture: [{ time: "10:30", title: pick("churches") || (en ? "Heritage" : "Zabytki") + suffix }, { time: "15:30", title: pick("cinemas") || (en ? "Cinema" : "Kino") }, { time: "19:00", title: pick("theatres") || pick("concerts") || (en ? "Show" : "Spektakl") }],
        relax: [{ time: "10:00", title: (en ? "Slow morning" : "Spokojny poranek") + suffix }, { time: "12:00", title: pick("trails") || pick("parks") || (en ? "Park" : "Park") }, { time: "15:00", title: pick("restaurants") || (en ? "Cafe" : "Kawiarnia") }]
      };
      return map[style] || map.sightseeing;
    }

    async function callGeminiWithBackoff(url, payload, maxRetries = 2) {
      let delay = 800;
      for (let attempt = 0; attempt <= maxRetries; attempt++) {
        const res = await fetch(url, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify(payload) });
        if (res.ok) return res.json();
        if (attempt === maxRetries || (res.status !== 429 && res.status < 500)) throw new Error(`HTTP_${res.status}`);
        await new Promise((r) => setTimeout(r, delay)); delay *= 2;
      }
      throw new Error("RETRY_EXHAUSTED");
    }

    function renderAiSuggestionsList(items, statusText) {
      const en = currentLang === "en";
      lastAiSuggestions = items;
      document.getElementById("aiPlannerStatus").textContent = statusText;
      document.getElementById("aiAddAllBtn").classList.toggle("hidden", !items.length);
      document.getElementById("aiSuggestionsList").innerHTML = items.map((it, i) => `<div class="p-2 rounded-xl bg-slate-100 dark:bg-slate-800/70 flex items-center justify-between gap-2 text-xs"><div>${it.time ? `<span class="font-bold text-blue-600 mr-1.5">${esc(it.time)}</span>` : ""}<span>${esc(it.title)}</span></div><button type="button" class="btn py-1 px-2 text-xs whitespace-nowrap" onclick="addAiSuggestion(${i})">+ ${en ? "Add" : "Dodaj"}</button></div>`).join("");
    }

    async function generateAiSuggestions() {
      const en = currentLang === "en";
      const style = document.getElementById("aiPlannerStyle").value;
      const hint = document.getElementById("aiPlannerHint").value.trim();
      document.getElementById("aiPlannerStatus").textContent = en ? "Generating..." : "Generuję propozycje...";
      if (!navigator.onLine) { renderAiSuggestionsList(buildLocalFallbackSuggestions(style, hint), en ? "Offline plan ready" : "Plan lokalny (offline)"); return; }
      const apiKey = localStorage.getItem(LS.geminiKey) || "";
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${encodeURIComponent(apiKey)}`;
      const prompt = en ? `Create 5-step itinerary for ${currentCity.name} (${style}, ${hint || "none"}). JSON array of {time,title}.` : `Stwórz 5-punktowy plan dnia dla ${currentCity.name} (${style}, ${hint || "brak"}). Tablica JSON {time,title}.`;
      try {
        const data = await callGeminiWithBackoff(apiUrl, { contents: [{ parts: [{ text: prompt }] }], generationConfig: { responseMimeType: "application/json" } });
        const parsed = extractJsonArray(data?.candidates?.[0]?.content?.parts?.[0]?.text || "[]").filter((x) => x && x.title);
        if (!parsed.length) throw new Error("empty");
        renderAiSuggestionsList(parsed, en ? `${parsed.length} AI suggestions ready` : `Gotowe: ${parsed.length} sugestii AI`);
      } catch {
        renderAiSuggestionsList(buildLocalFallbackSuggestions(style, hint), en ? "API unavailable — local plan ready" : "API niedostępne — plan lokalny");
      }
    }

    function weatherMetaFromCode(code) {
      const en = currentLang === "en";
      if (code === 0) return ["☀️", en ? "Clear sky" : "Bezchmurnie"];
      if (code <= 3) return ["⛅", en ? "Cloudy" : "Zachmurzenie"];
      if (code <= 67) return ["🌧️", en ? "Rain" : "Deszcz"];
      return ["⛈️", en ? "Storm" : "Burza"];
    }

    function renderWeather(data, fromCache = false) {
      const en = currentLang === "en";
      if (!data || !data.current) { document.getElementById("weatherTemp").textContent = "--°C"; return; }
      const c = data.current;
      const [icon, desc] = weatherMetaFromCode(c.weather_code);
      document.getElementById("weatherIcon").textContent = icon;
      document.getElementById("weatherTemp").textContent = `${Math.round(c.temperature_2m)}°C`;
      document.getElementById("weatherDesc").textContent = `${desc}${fromCache ? (en ? " (saved)" : " (zapisana)") : ""}`;
      document.getElementById("weatherMeta").textContent = en ? `Feels ${Math.round(c.apparent_temperature)}°C · Wind ${Math.round(c.wind_speed_10m)} km/h` : `Odczuwalna ${Math.round(c.apparent_temperature)}°C · Wiatr ${Math.round(c.wind_speed_10m)} km/h`;
      if (data.daily && Array.isArray(data.daily.time)) {
        document.getElementById("weatherForecast").innerHTML = data.daily.time.slice(0, 3).map((day, idx) => {
          const [dIcon] = weatherMetaFromCode(data.daily.weather_code[idx]);
          return `<div class="p-1.5 rounded-xl bg-slate-100 dark:bg-slate-800/70"><div class="muted font-semibold">${idx === 0 ? (en ? "Today" : "Dziś") : day.slice(5)}</div><div class="text-base">${dIcon}</div><div class="font-bold">${Math.round(data.daily.temperature_2m_max[idx])}° / ${Math.round(data.daily.temperature_2m_min[idx])}°</div></div>`;
        }).join("");
      }
    }

    async function fetchWeather(force = false) {
      const cache = readLS(LS.weather, {});
      const saved = cache[currentCity.id];
      if (!force && saved && Date.now() - saved.ts < 30 * 60 * 1000) { renderWeather(saved.data, true); return; }
      if (!navigator.onLine) { renderWeather(saved ? saved.data : null, true); return; }
      const [lat, lng] = currentCity.coords;
      try {
        const res = await fetch(`https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lng}&current=temperature_2m,relative_humidity_2m,apparent_temperature,weather_code,wind_speed_10m&daily=weather_code,temperature_2m_max,temperature_2m_min&timezone=auto&forecast_days=3`);
        if (!res.ok) throw new Error("weather");
        const data = await res.json();
        cache[currentCity.id] = { ts: Date.now(), data }; writeLS(LS.weather, cache);
        renderWeather(data, false);
      } catch { renderWeather(saved ? saved.data : null, true); }
    }

    function updateConv() { const v = parseFloat(document.getElementById("convVal").value) || 0; const f = document.getElementById("convFrom").value; const t = document.getElementById("convTo").value; document.getElementById("convOut").textContent = `${((v * RATES[f]) / RATES[t]).toFixed(2)} ${t}`; }
    function updateSpeed() { const v = parseFloat(document.getElementById("speedVal").value) || 0; const dir = document.getElementById("speedDir").value; document.getElementById("speedOut").textContent = dir === "mph" ? `${(v * 1.60934).toFixed(1)} km/h` : `${(v / 1.60934).toFixed(1)} mph`; }
    function renderBudget() { const arr = readLS(LS.expenses, []); document.getElementById("expensesList").innerHTML = arr.length ? arr.map((e, i) => `<div class="py-2 flex items-center justify-between text-sm"><span>${esc(e.desc)}</span><div class="flex items-center gap-2"><strong>${esc(e.amt)} ${esc(e.cur)}</strong><button type="button" class="btn btn-danger py-0.5 px-2 text-xs" onclick="delExp(${i})">✕</button></div></div>`).join("") : `<div class="py-2 text-xs muted">${currentLang === "en" ? "No expenses yet." : "Brak wydatków."}</div>`; }
    window.delExp = (i) => { const a = readLS(LS.expenses, []); a.splice(i, 1); writeLS(LS.expenses, a); renderBudget(); };
    function renderFuel() { const arr = readLS(LS.fuel, []); document.getElementById("fuelList").innerHTML = arr.map((f) => `<div>${esc(f.date)}: ${esc(f.liters)} L · ${esc(f.cost)}</div>`).join(""); }
    function renderStorageStats() { const osm = readLS(LS.osm, {}); let c = 0; Object.values(osm).forEach((co) => Object.values(co).forEach((a) => { c += a.length; })); document.getElementById("storageStats").textContent = `Cache OSM: ${c} · ${SW_CACHE_VERSION}`; }

    function mergeOsmEntries(found) {
      const store = readLS(LS.osm, {}); store[currentCity.id] = store[currentCity.id] || {};
      const prev = store[currentCity.id][activeCat] || []; const seen = new Set(prev.map((x) => x.name.toLowerCase()));
      let added = 0;
      found.forEach((f) => { if (f.name && !seen.has(f.name.toLowerCase())) { prev.push(f); seen.add(f.name.toLowerCase()); added++; } });
      store[currentCity.id][activeCat] = prev; writeLS(LS.osm, store); return added;
    }

    async function fetchOSM(lat, lng) {
      if (!navigator.onLine) { toast(currentLang === "en" ? "No internet" : "Brak internetu"); return; }
      const tag = OSM_TAG_MAP[activeCat]; if (!tag) return;
      const radius = Number(document.getElementById("osmRadiusSelect").value) || 4000;
      const status = document.getElementById("osmStatus");
      status.textContent = currentLang === "en" ? `Fetching (${radius / 1000} km)...` : `Pobieram (${radius / 1000} km)...`;
      const endpoints = ["https://overpass-api.de/api/interpreter", "https://overpass.kumi.systems/api/interpreter", "https://overpass.openstreetmap.ru/api/interpreter"];
      const q = `[out:json][timeout:25];(node${tag}(around:${radius},${lat},${lng});way${tag}(around:${radius},${lat},${lng});relation${tag}(around:${radius},${lat},${lng}););out center 150;`;
      let data = null;
      for (const url of endpoints) {
        try { const res = await fetch(url, { method: "POST", headers: { "Content-Type": "application/x-www-form-urlencoded; charset=UTF-8" }, body: "data=" + encodeURIComponent(q) }); if (res.ok) { const j = await res.json(); if (j && Array.isArray(j.elements)) { data = j; break; } } } catch {}
      }
      if (!data) { status.textContent = "OSM busy"; return; }
      const found = data.elements.filter((e) => e.tags && (e.tags.name || e.tags.operator || e.tags.brand)).map((e) => ({ name: e.tags.name || e.tags.brand || e.tags.operator, address: [e.tags["addr:street"], e.tags["addr:housenumber"], e.tags["addr:city"]].filter(Boolean).join(" "), phone: e.tags.phone || "", hours: e.tags.opening_hours || "", note: "OpenStreetMap", source: "osm" }));
      const added = mergeOsmEntries(found);
      status.textContent = currentLang === "en" ? `Added ${added}` : `Dodano ${added}`;
      renderHeader(); renderFilters(); renderPlaces(); renderStorageStats();
    }

    async function searchMoreNominatim() {
      if (!navigator.onLine) return;
      const cat = CATS.find((c) => c.id === activeCat) || CATS[0];
      const collected = [];
      for (const q of [`${cat.en} in ${currentCity.name}`, `${cat.pl} ${currentCity.name}`]) {
        try { const res = await fetch(`https://nominatim.openstreetmap.org/search?format=json&addressdetails=1&limit=30&q=${encodeURIComponent(q)}`); if (res.ok) { const arr = await res.json(); arr.forEach((item) => { const name = (item.display_name || "").split(",")[0].trim(); if (name) collected.push({ name, address: item.display_name || "", note: "Nominatim", source: "osm" }); }); } } catch {}
      }
      const added = mergeOsmEntries(collected);
      toast(currentLang === "en" ? `Added ${added} more` : `Dodano ${added} więcej`);
      renderHeader(); renderFilters(); renderPlaces(); renderStorageStats();
    }

    function exportPlanIcs() {
      const arr = (readLS(LS.planner, {})[currentCity.id]) || [];
      if (!arr.length) { toast("Planer jest pusty"); return; }
      const stamp = new Date().toISOString().replace(/[-:]/g, "").split(".")[0] + "Z";
      const day = new Date().toISOString().slice(0, 10).replace(/-/g, "");
      const events = arr.map((item, idx) => ["BEGIN:VEVENT", `UID:kompas-${currentCity.id}-${idx}@local`, `DTSTAMP:${stamp}`, `DTSTART:${day}T${(item.time || "09:00").replace(":", "")}00`, `SUMMARY:${String(item.title || "Plan").replace(/,/g, " ")}`, `LOCATION:${currentCity.name}`, "END:VEVENT"].join("\r\n")).join("\r\n");
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([["BEGIN:VCALENDAR", "VERSION:2.0", "PRODID:-//Kompas//Planner//EN", events, "END:VCALENDAR"].join("\r\n")], { type: "text/calendar;charset=utf-8" }));
      a.download = `kompas-${currentCity.id}.ics`; a.click();
    }

    function selectView(v) {
      document.querySelectorAll(".nav-btn").forEach((b) => b.classList.toggle("active", b.dataset.view === v));
      document.querySelectorAll(".view").forEach((s) => s.classList.toggle("active", s.id === `view-${v}`));
    }

    function renderAll() {
      applyLang(); renderSelectors(); renderHeader(); renderFilters(); renderPlaces();
      renderPlanner(); renderBudget(); renderFavorites(); renderMushrooms(); renderStorageStats(); renderFuel();
      updateConv(); updateSpeed(); fetchWeather(false);
    }

    function init() {
      const saved = readLS(LS.sel, null);
      if (saved) { const co = DATA.countries.find((c) => c.code === saved.co); if (co) { currentCountry = co; currentCity = co.cities.find((ci) => ci.id === saved.ci) || co.cities[0]; } }
      renderAll();

      document.querySelectorAll(".tt-filter").forEach((btn) => {
        btn.onclick = () => { activeTtFilter = btn.dataset.tt; document.querySelectorAll(".tt-filter").forEach((b) => b.classList.toggle("active", b.dataset.tt === activeTtFilter)); renderTimetables(); };
      });
      document.querySelectorAll(".msh-filter").forEach((btn) => {
        btn.onclick = () => { activeMshFilter = btn.dataset.msh; document.querySelectorAll(".msh-filter").forEach((b) => b.classList.toggle("active", b.dataset.msh === activeMshFilter)); renderMushrooms(); };
      });
      document.getElementById("mushroomSearch").oninput = renderMushrooms;

      document.getElementById("langSelect").onchange = (e) => { currentLang = e.target.value; localStorage.setItem(LS.lang, currentLang); renderAll(); };
      document.getElementById("themeBtn").onclick = () => { const n = !document.body.classList.contains("dark"); localStorage.setItem(LS.dark, String(n)); applyTheme(n); };
      document.getElementById("countrySelect").onchange = (e) => { currentCountry = DATA.countries.find((c) => c.code === e.target.value) || DATA.countries[0]; currentCity = currentCountry.cities[0]; writeLS(LS.sel, { co: currentCountry.code, ci: currentCity.id }); renderAll(); };
      document.getElementById("citySelect").onchange = (e) => { currentCity = currentCountry.cities.find((ci) => ci.id === e.target.value) || currentCountry.cities[0]; writeLS(LS.sel, { co: currentCountry.code, ci: currentCity.id }); renderAll(); };
      document.getElementById("placeFilter").oninput = renderPlaces;
      document.getElementById("globalSearch").oninput = (e) => { const q = e.target.value.toLowerCase().trim(); if (!q) return; for (const co of DATA.countries) for (const ci of co.cities) if (ci.name.toLowerCase().includes(q)) { currentCountry = co; currentCity = ci; renderAll(); return; } };

      document.getElementById("quickCamperSitesBtn").onclick = () => { activeCat = "camperSites"; selectView("places"); renderFilters(); renderPlaces(); };
      document.getElementById("quickTrailsBtn").onclick = () => { activeCat = "trails"; selectView("places"); renderFilters(); renderPlaces(); };
      document.getElementById("quickTouristSheltersBtn").onclick = () => { activeCat = "touristShelters"; selectView("places"); renderFilters(); renderPlaces(); };
      document.getElementById("quickTimetablesBtn").onclick = () => { activeCat = "transport"; selectView("places"); renderAll(); };
      document.getElementById("quickTaxiBtn").onclick = () => { activeCat = "taxi"; selectView("places"); renderFilters(); renderPlaces(); };
      document.getElementById("quickFreeParkingBtn").onclick = () => { activeCat = "freeParking"; selectView("places"); renderFilters(); renderPlaces(); };
      document.getElementById("quickPaidParkingBtn").onclick = () => { activeCat = "paidParking"; selectView("places"); renderFilters(); renderPlaces(); };
      document.getElementById("quickHotelsBtn").onclick = () => { activeCat = "hotels"; selectView("places"); renderFilters(); renderPlaces(); };
      document.getElementById("quickConcertsBtn").onclick = () => { activeCat = "concerts"; selectView("places"); renderFilters(); renderPlaces(); };
      document.getElementById("quickTheatresBtn").onclick = () => { activeCat = "theatres"; selectView("places"); renderFilters(); renderPlaces(); };
      document.getElementById("quickBanksBtn").onclick = () => { activeCat = "banks"; selectView("places"); renderFilters(); renderPlaces(); };
      document.getElementById("quickLockersBtn").onclick = () => { activeCat = "lockers"; selectView("places"); renderFilters(); renderPlaces(); };
      document.getElementById("quickChurchesBtn").onclick = () => { activeCat = "churches"; selectView("places"); renderFilters(); renderPlaces(); };

      document.getElementById("openCustomBtn").onclick = () => document.getElementById("customForm").classList.remove("hidden");
      document.getElementById("closeCustomBtn").onclick = () => document.getElementById("customForm").classList.add("hidden");
      document.getElementById("customForm").onsubmit = (e) => {
        e.preventDefault(); const store = readLS(LS.custom, {}); store[currentCity.id] = store[currentCity.id] || {}; store[currentCity.id][activeCat] = store[currentCity.id][activeCat] || [];
        store[currentCity.id][activeCat].unshift({ name: document.getElementById("cfName").value.trim(), address: document.getElementById("cfAddress").value.trim(), phone: document.getElementById("cfPhone").value.trim(), hours: document.getElementById("cfHours").value.trim(), note: document.getElementById("cfNote").value.trim(), source: "custom" });
        writeLS(LS.custom, store); e.target.reset(); e.target.classList.add("hidden"); renderFilters(); renderPlaces();
      };

      document.getElementById("osmCityBtn").onclick = () => fetchOSM(currentCity.coords[0], currentCity.coords[1]);
      document.getElementById("osmSearchBtn").onclick = searchMoreNominatim;
      document.getElementById("weatherRefreshBtn").onclick = () => fetchWeather(true);
      document.getElementById("osmGpsBtn").onclick = () => navigator.geolocation && navigator.geolocation.getCurrentPosition((p) => fetchOSM(p.coords.latitude, p.coords.longitude));
      document.getElementById("googleFetchBtn").onclick = () => { const cat = CATS.find((c) => c.id === activeCat) || CATS[0]; window.open(`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(`${catLabel(cat)} ${currentCity.name}`)}`, "_blank", "noopener"); };
      document.getElementById("clearOsmBtn").onclick = () => { const store = readLS(LS.osm, {}); delete store[currentCity.id]; writeLS(LS.osm, store); renderFilters(); renderPlaces(); renderStorageStats(); };
      document.getElementById("gpsShareBtn").onclick = () => navigator.geolocation && navigator.geolocation.getCurrentPosition((p) => { const url = `https://maps.google.com/?q=${p.coords.latitude.toFixed(5)},${p.coords.longitude.toFixed(5)}`; if (navigator.share) navigator.share({ title: "GPS", text: url, url }).catch(() => {}); else window.open(`sms:?&body=${encodeURIComponent(url)}`); });

      document.getElementById("exportIcsBtn").onclick = exportPlanIcs;
      document.getElementById("plannerForm").onsubmit = (e) => { e.preventDefault(); const all = readLS(LS.planner, {}); all[currentCity.id] = all[currentCity.id] || []; all[currentCity.id].push({ time: document.getElementById("plTime").value, title: document.getElementById("plTitle").value.trim() }); writeLS(LS.planner, all); e.target.reset(); renderPlanner(); };
      document.getElementById("aiSuggestBtn").onclick = generateAiSuggestions;
      document.getElementById("aiAddAllBtn").onclick = () => { const all = readLS(LS.planner, {}); all[currentCity.id] = all[currentCity.id] || []; lastAiSuggestions.forEach((it) => all[currentCity.id].push({ time: it.time || "", title: it.title })); writeLS(LS.planner, all); renderPlanner(); toast(currentLang === "en" ? "Added all" : "Dodano wszystkie"); };

      ["convVal", "convFrom", "convTo"].forEach((id) => { document.getElementById(id).oninput = updateConv; document.getElementById(id).onchange = updateConv; });
      ["speedVal", "speedDir"].forEach((id) => { document.getElementById(id).oninput = updateSpeed; document.getElementById(id).onchange = updateSpeed; });
      document.getElementById("budgetForm").onsubmit = (e) => { e.preventDefault(); const arr = readLS(LS.expenses, []); arr.unshift({ desc: document.getElementById("expDesc").value.trim(), amt: parseFloat(document.getElementById("expAmt").value).toFixed(2), cur: document.getElementById("expCur").value }); writeLS(LS.expenses, arr); e.target.reset(); renderBudget(); };
      document.getElementById("fuelForm").onsubmit = (e) => { e.preventDefault(); const arr = readLS(LS.fuel, []); arr.unshift({ date: new Date().toLocaleDateString(), liters: document.getElementById("fuelLiters").value, cost: document.getElementById("fuelCost").value }); writeLS(LS.fuel, arr); e.target.reset(); renderFuel(); };
      document.getElementById("exportJsonBtn").onclick = () => { const a = document.createElement("a"); a.href = URL.createObjectURL(new Blob([JSON.stringify({ custom: readLS(LS.custom, {}), osm: readLS(LS.osm, {}), favs: readLS(LS.favs, {}), planner: readLS(LS.planner, {}), expenses: readLS(LS.expenses, {}), fuel: readLS(LS.fuel, {}) }, null, 2)], { type: "application/json" })); a.download = "kompas-backup.json"; a.click(); };
      document.getElementById("importJsonBtn").onclick = () => document.getElementById("importJsonInput").click();
      document.getElementById("importJsonInput").onchange = (e) => { const f = e.target.files[0]; if (!f) return; const r = new FileReader(); r.onload = () => { try { const d = JSON.parse(String(r.result)); if (d.custom) writeLS(LS.custom, d.custom); if (d.osm) writeLS(LS.osm, d.osm); if (d.favs) writeLS(LS.favs, d.favs); if (d.planner) writeLS(LS.planner, d.planner); if (d.expenses) writeLS(LS.expenses, d.expenses); if (d.fuel) writeLS(LS.fuel, d.fuel); renderAll(); toast("OK"); } catch { toast("JSON error"); } }; r.readAsText(f); };

      document.querySelectorAll(".nav-btn").forEach((b) => { b.onclick = () => selectView(b.dataset.view); });
      window.addEventListener("online", renderHeader);
      window.addEventListener("offline", renderHeader);
    }

    init();
  </script>
</body>
</html>
