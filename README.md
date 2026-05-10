# finance-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FinCorpIQ — Enterprise Financial Intelligence</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<style>
  :root {
    --cream: #FAF7F2;
    --dark: #1C1208;
    --brown: #3D1F0A;
    --amber: #C4600A;
    --amber-light: #F5A742;
    --amber-pale: #FDF0DC;
    --amber-mid: #E8820C;
    --text: #2A1505;
    --text-muted: #7A5C3A;
    --border: rgba(60,30,8,0.12);
    --border-strong: rgba(60,30,8,0.22);
    --card: #FFFFFF;
    --green: #1A6B3A;
    --green-pale: #E6F5EC;
    --red: #B8220E;
    --red-pale: #FDECEA;
    --blue: #1A4E8A;
    --blue-pale: #E6EEFA;
    --sidebar-w: 240px;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--text);
    display: flex;
    min-height: 100vh;
    font-size: 14px;
  }

  /* ── SIDEBAR ─────────────────────────────── */
  .sidebar {
    width: var(--sidebar-w);
    background: var(--dark);
    display: flex;
    flex-direction: column;
    position: fixed;
    top: 0; left: 0; bottom: 0;
    z-index: 100;
    overflow: hidden;
  }

  .logo-wrap {
    padding: 24px 20px 20px;
    border-bottom: 1px solid rgba(255,255,255,0.07);
  }

  .logo-badge {
    display: inline-block;
    background: var(--amber);
    color: #fff;
    font-size: 9px;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    padding: 3px 8px;
    border-radius: 4px;
    margin-bottom: 8px;
  }

  .logo-name {
    font-family: 'DM Serif Display', serif;
    font-size: 22px;
    color: #fff;
    letter-spacing: -0.02em;
    line-height: 1;
  }

  .logo-name span { color: var(--amber-light); }

  .logo-tagline {
    font-size: 10px;
    color: rgba(255,255,255,0.38);
    margin-top: 4px;
    letter-spacing: 0.04em;
  }

  .nav-section {
    padding: 16px 12px 8px;
    font-size: 9px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: rgba(255,255,255,0.28);
    font-weight: 600;
  }

  .nav-item {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 9px 12px;
    margin: 1px 8px;
    border-radius: 8px;
    color: rgba(255,255,255,0.55);
    cursor: pointer;
    transition: all 0.15s;
    font-size: 13px;
    font-weight: 400;
    border: none;
    background: none;
    width: calc(100% - 16px);
    text-align: left;
    text-decoration: none;
  }

  .nav-item:hover { background: rgba(255,255,255,0.07); color: rgba(255,255,255,0.85); }
  .nav-item.active { background: var(--amber); color: #fff; font-weight: 500; }

  .nav-icon {
    width: 18px;
    height: 18px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .nav-icon svg { width: 16px; height: 16px; stroke: currentColor; fill: none; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }

  .sidebar-footer {
    margin-top: auto;
    padding: 16px 12px;
    border-top: 1px solid rgba(255,255,255,0.07);
  }

  .user-pill {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 8px;
    border-radius: 8px;
    cursor: pointer;
    transition: background 0.15s;
  }
  .user-pill:hover { background: rgba(255,255,255,0.07); }

  .avatar {
    width: 32px; height: 32px;
    border-radius: 50%;
    background: var(--amber);
    display: flex; align-items: center; justify-content: center;
    font-size: 12px; font-weight: 600; color: #fff;
    flex-shrink: 0;
  }

  .user-info { flex: 1; min-width: 0; }
  .user-name { font-size: 12px; font-weight: 500; color: rgba(255,255,255,0.85); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .user-role { font-size: 10px; color: rgba(255,255,255,0.38); }

  /* ── MAIN ─────────────────────────────────── */
  .main {
    margin-left: var(--sidebar-w);
    flex: 1;
    display: flex;
    flex-direction: column;
    min-height: 100vh;
  }

  .topbar {
    background: #fff;
    border-bottom: 1px solid var(--border);
    padding: 0 32px;
    height: 60px;
    display: flex;
    align-items: center;
    gap: 16px;
    position: sticky;
    top: 0;
    z-index: 50;
  }

  .topbar-title {
    font-family: 'DM Serif Display', serif;
    font-size: 18px;
    color: var(--dark);
    flex: 1;
  }

  .topbar-chip {
    display: flex;
    align-items: center;
    gap: 6px;
    background: var(--green-pale);
    color: var(--green);
    font-size: 11px;
    font-weight: 600;
    padding: 5px 12px;
    border-radius: 20px;
  }

  .pulse-dot {
    width: 7px; height: 7px;
    border-radius: 50%;
    background: var(--green);
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(0.85); }
  }

  .btn {
    padding: 8px 18px;
    border-radius: 8px;
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
    border: none;
    transition: all 0.15s;
  }

  .btn-primary { background: var(--amber); color: #fff; }
  .btn-primary:hover { background: var(--amber-mid); }
  .btn-outline { background: transparent; border: 1px solid var(--border-strong); color: var(--text); }
  .btn-outline:hover { background: var(--amber-pale); }

  .content { padding: 28px 32px; flex: 1; }

  /* ── PAGES ─────────────────────────────────── */
  .page { display: none; }
  .page.active { display: block; }

  /* ── KPI STRIP ─────────────────────────────── */
  .kpi-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 16px;
    margin-bottom: 28px;
  }

  .kpi-card {
    background: #fff;
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 18px 20px;
    position: relative;
    overflow: hidden;
    transition: border-color 0.15s, transform 0.15s;
    cursor: default;
  }
  .kpi-card:hover { border-color: var(--amber-light); transform: translateY(-1px); }

  .kpi-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: var(--accent, var(--amber));
    border-radius: 14px 14px 0 0;
  }

  .kpi-label {
    font-size: 11px;
    font-weight: 500;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-bottom: 8px;
  }

  .kpi-value {
    font-family: 'DM Serif Display', serif;
    font-size: 26px;
    color: var(--dark);
    line-height: 1;
    margin-bottom: 6px;
  }

  .kpi-delta {
    font-size: 11px;
    font-weight: 600;
    display: flex;
    align-items: center;
    gap: 4px;
  }

  .kpi-delta.up { color: var(--green); }
  .kpi-delta.down { color: var(--red); }

  /* ── GRID LAYOUTS ─────────────────────────── */
  .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-bottom: 20px; }
  .grid-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 20px; margin-bottom: 20px; }
  .grid-2-1 { display: grid; grid-template-columns: 2fr 1fr; gap: 20px; margin-bottom: 20px; }

  /* ── PANEL CARD ─────────────────────────────── */
  .panel {
    background: #fff;
    border: 1px solid var(--border);
    border-radius: 14px;
    overflow: hidden;
  }

  .panel-header {
    padding: 16px 20px;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .panel-title {
    font-size: 13px;
    font-weight: 600;
    color: var(--dark);
  }

  .panel-sub { font-size: 11px; color: var(--text-muted); margin-top: 1px; }
  .panel-body { padding: 20px; }

  /* ── CHART CONTAINERS ─────────────────────── */
  .chart-wrap { position: relative; height: 220px; }
  .chart-wrap canvas { width: 100% !important; }

  /* ── ALERT FEED ─────────────────────────────── */
  .alert-item {
    display: flex;
    gap: 12px;
    padding: 12px 0;
    border-bottom: 1px solid var(--border);
    align-items: flex-start;
  }
  .alert-item:last-child { border-bottom: none; padding-bottom: 0; }
  .alert-item:first-child { padding-top: 0; }

  .alert-icon {
    width: 32px; height: 32px;
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
    font-size: 14px;
  }

  .alert-icon.warn { background: #FEF3C7; color: #92400E; }
  .alert-icon.danger { background: var(--red-pale); color: var(--red); }
  .alert-icon.info { background: var(--blue-pale); color: var(--blue); }
  .alert-icon.ok { background: var(--green-pale); color: var(--green); }

  .alert-body { flex: 1; }
  .alert-title { font-size: 12px; font-weight: 600; color: var(--dark); margin-bottom: 2px; }
  .alert-desc { font-size: 11px; color: var(--text-muted); line-height: 1.5; }
  .alert-time { font-size: 10px; color: var(--text-muted); margin-top: 3px; font-family: 'JetBrains Mono', monospace; }

  /* ── TRANSACTIONS TABLE ─────────────────────── */
  .data-table { width: 100%; border-collapse: collapse; }
  .data-table th {
    text-align: left;
    font-size: 10px;
    font-weight: 600;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--text-muted);
    padding: 0 16px 10px;
    border-bottom: 1px solid var(--border);
  }
  .data-table td {
    padding: 11px 16px;
    font-size: 12px;
    border-bottom: 1px solid var(--border);
    color: var(--text);
    vertical-align: middle;
  }
  .data-table tr:last-child td { border-bottom: none; }
  .data-table tbody tr:hover { background: var(--amber-pale); }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    font-size: 10px;
    font-weight: 600;
    padding: 3px 8px;
    border-radius: 20px;
  }
  .badge.green { background: var(--green-pale); color: var(--green); }
  .badge.red { background: var(--red-pale); color: var(--red); }
  .badge.amber { background: var(--amber-pale); color: var(--amber); }
  .badge.blue { background: var(--blue-pale); color: var(--blue); }

  .mono { font-family: 'JetBrains Mono', monospace; font-size: 11px; }

  /* ── RISK HEATMAP ─────────────────────────── */
  .heatmap-grid {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 6px;
  }

  .hmap-cell {
    border-radius: 8px;
    padding: 10px 8px;
    font-size: 10px;
    font-weight: 600;
    text-align: center;
    line-height: 1.3;
    cursor: default;
    transition: transform 0.1s;
  }
  .hmap-cell:hover { transform: scale(1.04); }

  .hmap-1 { background: #E6F5EC; color: #1A5C35; }
  .hmap-2 { background: #FEF9C3; color: #7C5E08; }
  .hmap-3 { background: #FEECDC; color: #9A3412; }
  .hmap-4 { background: #FEE2E2; color: #991B1B; }

  /* ── FORECAST WIDGET ─────────────────────── */
  .forecast-row {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 8px 0;
    border-bottom: 1px solid var(--border);
  }
  .forecast-row:last-child { border-bottom: none; }
  .forecast-bar-wrap { flex: 1; height: 8px; background: var(--amber-pale); border-radius: 4px; overflow: hidden; }
  .forecast-bar { height: 100%; border-radius: 4px; background: var(--amber); transition: width 0.6s ease; }
  .forecast-bar.up { background: var(--green); }
  .forecast-bar.risk { background: var(--red); }

  /* ── AI CHAT ─────────────────────────────── */
  .chat-messages {
    height: 340px;
    overflow-y: auto;
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 12px;
    background: var(--cream);
    border-radius: 10px;
    margin-bottom: 12px;
    scroll-behavior: smooth;
  }

  .chat-bubble {
    max-width: 82%;
    padding: 10px 14px;
    border-radius: 12px;
    font-size: 12px;
    line-height: 1.6;
  }

  .chat-bubble.ai {
    background: #fff;
    border: 1px solid var(--border);
    align-self: flex-start;
    border-bottom-left-radius: 3px;
    color: var(--text);
  }

  .chat-bubble.user {
    background: var(--amber);
    color: #fff;
    align-self: flex-end;
    border-bottom-right-radius: 3px;
  }

  .chat-sender {
    font-size: 10px;
    font-weight: 600;
    color: var(--text-muted);
    margin-bottom: 3px;
  }

  .chat-input-row {
    display: flex;
    gap: 8px;
  }

  .chat-input {
    flex: 1;
    padding: 10px 14px;
    border: 1px solid var(--border-strong);
    border-radius: 10px;
    font-family: 'DM Sans', sans-serif;
    font-size: 12px;
    background: #fff;
    outline: none;
    color: var(--text);
  }
  .chat-input:focus { border-color: var(--amber); }

  .chat-send {
    padding: 10px 16px;
    background: var(--amber);
    border: none;
    border-radius: 10px;
    color: #fff;
    cursor: pointer;
    font-size: 13px;
    transition: background 0.15s;
  }
  .chat-send:hover { background: var(--amber-mid); }

  .typing-dots {
    display: flex; gap: 4px; align-items: center; padding: 6px 0;
  }
  .typing-dots span {
    width: 6px; height: 6px;
    border-radius: 50%; background: var(--text-muted);
    animation: dot-bounce 1.2s infinite;
  }
  .typing-dots span:nth-child(2) { animation-delay: 0.2s; }
  .typing-dots span:nth-child(3) { animation-delay: 0.4s; }
  @keyframes dot-bounce { 0%,60%,100% { transform: translateY(0); } 30% { transform: translateY(-5px); } }

  /* ── FRAUD PAGE ─────────────────────────── */
  .fraud-score-ring {
    width: 120px; height: 120px;
    border-radius: 50%;
    position: relative;
    display: flex; align-items: center; justify-content: center;
    flex-direction: column;
    margin: 0 auto 12px;
  }

  .fraud-score-ring svg { position: absolute; top: 0; left: 0; }

  .fraud-score-val {
    font-family: 'DM Serif Display', serif;
    font-size: 28px;
    color: var(--dark);
    position: relative;
    z-index: 1;
    line-height: 1;
  }
  .fraud-score-label {
    font-size: 9px;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--text-muted);
    position: relative; z-index: 1;
    margin-top: 2px;
  }

  /* ── INVOICE PAGE ─────────────────────────── */
  .inv-row {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr 80px;
    gap: 16px;
    align-items: center;
    padding: 12px 16px;
    border-bottom: 1px solid var(--border);
    font-size: 12px;
    transition: background 0.12s;
    cursor: default;
  }
  .inv-row:hover { background: var(--amber-pale); }
  .inv-row:last-child { border-bottom: none; }
  .inv-header {
    font-size: 10px;
    font-weight: 600;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--text-muted);
    border-bottom: 1px solid var(--border);
    padding: 0 16px 10px;
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr 80px;
    gap: 16px;
  }

  /* ── SETTINGS PAGE ─────────────────────── */
  .settings-section { margin-bottom: 28px; }
  .settings-title {
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-bottom: 12px;
    padding-bottom: 8px;
    border-bottom: 1px solid var(--border);
  }

  .settings-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 0;
    border-bottom: 1px solid var(--border);
  }
  .settings-row:last-child { border-bottom: none; }
  .settings-row-label { font-size: 13px; font-weight: 500; }
  .settings-row-desc { font-size: 11px; color: var(--text-muted); margin-top: 2px; }

  .toggle {
    width: 38px; height: 22px;
    background: #ddd;
    border-radius: 11px;
    position: relative;
    cursor: pointer;
    transition: background 0.2s;
    border: none;
  }
  .toggle.on { background: var(--amber); }
  .toggle::after {
    content: '';
    width: 16px; height: 16px;
    background: #fff;
    border-radius: 50%;
    position: absolute;
    top: 3px; left: 3px;
    transition: transform 0.2s;
    box-shadow: 0 1px 3px rgba(0,0,0,0.2);
  }
  .toggle.on::after { transform: translateX(16px); }

  /* ── REPORT PAGE ─────────────────────────── */
  .report-card {
    background: #fff;
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 20px;
    cursor: pointer;
    transition: all 0.15s;
  }
  .report-card:hover { border-color: var(--amber-light); transform: translateY(-2px); box-shadow: 0 4px 16px rgba(196,96,10,0.1); }
  .report-icon { width: 40px; height: 40px; border-radius: 10px; background: var(--amber-pale); display: flex; align-items: center; justify-content: center; margin-bottom: 12px; }
  .report-icon svg { width: 20px; height: 20px; stroke: var(--amber); fill: none; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
  .report-name { font-size: 13px; font-weight: 600; margin-bottom: 4px; }
  .report-meta { font-size: 11px; color: var(--text-muted); }

  /* ── ANIM ─────────────────────────────────── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(12px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .page.active { animation: fadeUp 0.25s ease; }

  /* ── PROGRESS BAR ─────────────────────────── */
  .progress-wrap { height: 6px; background: var(--border); border-radius: 3px; overflow: hidden; }
  .progress-fill { height: 100%; border-radius: 3px; background: var(--amber); }

  /* ── SCROLLBAR ─────────────────────────────── */
  ::-webkit-scrollbar { width: 5px; height: 5px; }
  ::-webkit-scrollbar-track { background: transparent; }
  ::-webkit-scrollbar-thumb { background: rgba(60,30,8,0.15); border-radius: 3px; }
</style>
</head>
<body>

<!-- SIDEBAR -->
<aside class="sidebar">
  <div class="logo-wrap">
    <div class="logo-badge">Enterprise AI</div>
    <div class="logo-name">FinCorp<span>IQ</span></div>
    <div class="logo-tagline">Financial Intelligence Platform</div>
  </div>

  <div class="nav-section">Overview</div>
  <button class="nav-item active" onclick="showPage('dashboard', this)">
    <span class="nav-icon"><svg viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg></span>
    Dashboard
  </button>
  <button class="nav-item" onclick="showPage('analytics', this)">
    <span class="nav-icon"><svg viewBox="0 0 24 24"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg></span>
    Analytics
  </button>
  <button class="nav-item" onclick="showPage('fraud', this)">
    <span class="nav-icon"><svg viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg></span>
    Fraud Detection
  </button>

  <div class="nav-section">Finance</div>
  <button class="nav-item" onclick="showPage('invoices', this)">
    <span class="nav-icon"><svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><polyline points="10 9 9 9 8 9"/></svg></span>
    Invoices
  </button>
  <button class="nav-item" onclick="showPage('reports', this)">
    <span class="nav-icon"><svg viewBox="0 0 24 24"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg></span>
    Reports
  </button>
  <button class="nav-item" onclick="showPage('ai', this)">
    <span class="nav-icon"><svg viewBox="0 0 24 24"><path d="M12 2a2 2 0 0 1 2 2c0 .74-.4 1.39-1 1.73V7h1a7 7 0 0 1 7 7h1a1 1 0 0 1 1 1v3a1 1 0 0 1-1 1h-1v1a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-1H2a1 1 0 0 1-1-1v-3a1 1 0 0 1 1-1h1a7 7 0 0 1 7-7h1V5.73c-.6-.34-1-.99-1-1.73a2 2 0 0 1 2-2z"/></svg></span>
    AI CFO Assistant
  </button>

  <div class="nav-section">System</div>
  <button class="nav-item" onclick="showPage('settings', this)">
    <span class="nav-icon"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06A1.65 1.65 0 0 0 4.68 15a1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06A1.65 1.65 0 0 0 9 4.68a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06A1.65 1.65 0 0 0 19.4 9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg></span>
    Settings
  </button>

  <div class="sidebar-footer">
    <div class="user-pill">
      <div class="avatar">MM</div>
      <div class="user-info">
        <div class="user-name">Mirra M</div>
        <div class="user-role">Chief Financial Officer</div>
      </div>
    </div>
  </div>
</aside>

<!-- MAIN CONTENT -->
<main class="main">

  <!-- TOPBAR -->
  <header class="topbar">
    <span class="topbar-title" id="page-title">Executive Dashboard</span>
    <div class="topbar-chip"><div class="pulse-dot"></div> Live Data</div>
    <span class="mono" style="font-size:11px; color:var(--text-muted);" id="live-time"></span>
    <button class="btn btn-outline" style="font-size:12px; padding:6px 14px;">Export</button>
    <button class="btn btn-primary" style="font-size:12px; padding:6px 14px;">+ New Report</button>
  </header>

  <div class="content">

    <!-- ═══════════════════════════════════════════ -->
    <!-- PAGE: DASHBOARD                             -->
    <!-- ═══════════════════════════════════════════ -->
    <div class="page active" id="page-dashboard">

      <div class="kpi-grid">
        <div class="kpi-card" style="--accent: #C4600A;">
          <div class="kpi-label">Total Revenue</div>
          <div class="kpi-value">$48.3M</div>
          <div class="kpi-delta up">▲ 12.4% vs last quarter</div>
        </div>
        <div class="kpi-card" style="--accent: #1A6B3A;">
          <div class="kpi-label">Net Profit</div>
          <div class="kpi-value">$11.7M</div>
          <div class="kpi-delta up">▲ 8.1% vs last quarter</div>
        </div>
        <div class="kpi-card" style="--accent: #B8220E;">
          <div class="kpi-label">Operating Expenses</div>
          <div class="kpi-value">$29.4M</div>
          <div class="kpi-delta down">▼ 3.2% (flagged)</div>
        </div>
        <div class="kpi-card" style="--accent: #1A4E8A;">
          <div class="kpi-label">Cash Position</div>
          <div class="kpi-value">$6.2M</div>
          <div class="kpi-delta up">▲ 5.7% vs last month</div>
        </div>
      </div>

      <div class="grid-2-1">
        <div class="panel">
          <div class="panel-header">
            <div><div class="panel-title">Revenue & Expense Trend</div><div class="panel-sub">Last 12 months</div></div>
            <select style="font-size:11px; border:1px solid var(--border); border-radius:6px; padding:4px 8px; background:#fff; color:var(--text); cursor:pointer;">
              <option>All Divisions</option><option>APAC</option><option>EMEA</option><option>Americas</option>
            </select>
          </div>
          <div class="panel-body">
            <div class="chart-wrap"><canvas id="revenueChart"></canvas></div>
          </div>
        </div>

        <div class="panel">
          <div class="panel-header">
            <div><div class="panel-title">AI Alerts</div><div class="panel-sub">Real-time monitoring</div></div>
            <span class="badge amber">3 Active</span>
          </div>
          <div class="panel-body" style="padding:16px;">
            <div class="alert-item">
              <div class="alert-icon danger">⚠</div>
              <div class="alert-body">
                <div class="alert-title">Suspicious Transaction</div>
                <div class="alert-desc">$47K transfer to unverified vendor — frozen pending review</div>
                <div class="alert-time">2 min ago</div>
              </div>
            </div>
            <div class="alert-item">
              <div class="alert-icon warn">📈</div>
              <div class="alert-body">
                <div class="alert-title">OpEx Spike +18%</div>
                <div class="alert-desc">APAC region unauthorized vendor payments detected</div>
                <div class="alert-time">14 min ago</div>
              </div>
            </div>
            <div class="alert-item">
              <div class="alert-icon info">🔍</div>
              <div class="alert-body">
                <div class="alert-title">Anomalous Login</div>
                <div class="alert-desc">Impossible travel: login from Chennai & Singapore within 4 min</div>
                <div class="alert-time">1h ago</div>
              </div>
            </div>
            <div class="alert-item">
              <div class="alert-icon ok">✓</div>
              <div class="alert-body">
                <div class="alert-title">Q3 Audit Complete</div>
                <div class="alert-desc">All 1,284 transactions verified — no discrepancies found</div>
                <div class="alert-time">3h ago</div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="grid-2">
        <div class="panel">
          <div class="panel-header">
            <div><div class="panel-title">Recent Transactions</div><div class="panel-sub">Latest 6 of 1,284</div></div>
            <span class="badge blue">Live</span>
          </div>
          <div class="panel-body" style="padding:0;">
            <table class="data-table">
              <thead><tr>
                <th>Vendor</th><th>Department</th><th>Amount</th><th>Status</th>
              </tr></thead>
              <tbody>
                <tr><td><span style="font-weight:500;">Apex Supplies Ltd</span><br><span class="mono" style="color:var(--text-muted);">TXN-00482</span></td><td>Operations</td><td class="mono">$12,400</td><td><span class="badge green">Cleared</span></td></tr>
                <tr><td><span style="font-weight:500;">GlobalTech APAC</span><br><span class="mono" style="color:var(--text-muted);">TXN-00481</span></td><td>APAC</td><td class="mono" style="color:var(--red);">$47,000</td><td><span class="badge red">Frozen</span></td></tr>
                <tr><td><span style="font-weight:500;">NovaSoft Services</span><br><span class="mono" style="color:var(--text-muted);">TXN-00480</span></td><td>IT</td><td class="mono">$8,750</td><td><span class="badge green">Cleared</span></td></tr>
                <tr><td><span style="font-weight:500;">Delta Logistics</span><br><span class="mono" style="color:var(--text-muted);">TXN-00479</span></td><td>Supply Chain</td><td class="mono">$23,100</td><td><span class="badge amber">Pending</span></td></tr>
                <tr><td><span style="font-weight:500;">Meridian Consulting</span><br><span class="mono" style="color:var(--text-muted);">TXN-00478</span></td><td>Strategy</td><td class="mono">$5,200</td><td><span class="badge green">Cleared</span></td></tr>
                <tr><td><span style="font-weight:500;">Pacific HR Solutions</span><br><span class="mono" style="color:var(--text-muted);">TXN-00477</span></td><td>HR</td><td class="mono">$31,600</td><td><span class="badge blue">Review</span></td></tr>
              </tbody>
            </table>
          </div>
        </div>

        <div class="panel">
          <div class="panel-header">
            <div><div class="panel-title">Budget vs Actual</div><div class="panel-sub">By department, FY2026</div></div>
          </div>
          <div class="panel-body">
            <div class="chart-wrap" style="height:200px;"><canvas id="budgetChart"></canvas></div>
          </div>
        </div>
      </div>

    </div>

    <!-- ═══════════════════════════════════════════ -->
    <!-- PAGE: ANALYTICS                             -->
    <!-- ═══════════════════════════════════════════ -->
    <div class="page" id="page-analytics">

      <div class="kpi-grid">
        <div class="kpi-card" style="--accent:#C4600A;"><div class="kpi-label">YoY Growth</div><div class="kpi-value">+23.7%</div><div class="kpi-delta up">▲ Best in 4 years</div></div>
        <div class="kpi-card" style="--accent:#1A6B3A;"><div class="kpi-label">EBITDA Margin</div><div class="kpi-value">24.1%</div><div class="kpi-delta up">▲ 2.4pp</div></div>
        <div class="kpi-card" style="--accent:#1A4E8A;"><div class="kpi-label">Free Cash Flow</div><div class="kpi-value">$4.8M</div><div class="kpi-delta up">▲ 18%</div></div>
        <div class="kpi-card" style="--accent:#7C3AC4;"><div class="kpi-label">Forecast Accuracy</div><div class="kpi-value">94.2%</div><div class="kpi-delta up">▲ AI-powered</div></div>
      </div>

      <div class="grid-2">
        <div class="panel">
          <div class="panel-header"><div><div class="panel-title">Cash Flow Forecast</div><div class="panel-sub">Next 6 months — AI prediction</div></div></div>
          <div class="panel-body"><div class="chart-wrap"><canvas id="cashflowChart"></canvas></div></div>
        </div>
        <div class="panel">
          <div class="panel-header"><div><div class="panel-title">Expense Breakdown</div><div class="panel-sub">By category, current quarter</div></div></div>
          <div class="panel-body"><div class="chart-wrap"><canvas id="expenseChart"></canvas></div></div>
        </div>
      </div>

      <div class="panel">
        <div class="panel-header"><div><div class="panel-title">Department Performance</div><div class="panel-sub">Budget utilization vs targets</div></div></div>
        <div class="panel-body">
          <div style="display:grid; grid-template-columns:1fr 1fr; gap:16px;">
            <div>
              <div style="display:flex; justify-content:space-between; margin-bottom:4px;"><span style="font-size:12px;font-weight:500;">Operations</span><span class="mono">82% / 100%</span></div>
              <div class="progress-wrap"><div class="progress-fill" style="width:82%; background:var(--green);"></div></div>
            </div>
            <div>
              <div style="display:flex; justify-content:space-between; margin-bottom:4px;"><span style="font-size:12px;font-weight:500;">APAC Region</span><span class="mono">118% / 100%</span></div>
              <div class="progress-wrap"><div class="progress-fill" style="width:100%; background:var(--red);"></div></div>
            </div>
            <div>
              <div style="display:flex; justify-content:space-between; margin-bottom:4px;"><span style="font-size:12px;font-weight:500;">IT & Infrastructure</span><span class="mono">64% / 100%</span></div>
              <div class="progress-wrap"><div class="progress-fill" style="width:64%;"></div></div>
            </div>
            <div>
              <div style="display:flex; justify-content:space-between; margin-bottom:4px;"><span style="font-size:12px;font-weight:500;">Sales & Marketing</span><span class="mono">91% / 100%</span></div>
              <div class="progress-wrap"><div class="progress-fill" style="width:91%; background:var(--amber-mid);"></div></div>
            </div>
            <div>
              <div style="display:flex; justify-content:space-between; margin-bottom:4px;"><span style="font-size:12px;font-weight:500;">R&D</span><span class="mono">55% / 100%</span></div>
              <div class="progress-wrap"><div class="progress-fill" style="width:55%; background:var(--green);"></div></div>
            </div>
            <div>
              <div style="display:flex; justify-content:space-between; margin-bottom:4px;"><span style="font-size:12px;font-weight:500;">HR & Admin</span><span class="mono">77% / 100%</span></div>
              <div class="progress-wrap"><div class="progress-fill" style="width:77%;"></div></div>
            </div>
          </div>
        </div>
      </div>

    </div>

    <!-- ═══════════════════════════════════════════ -->
    <!-- PAGE: FRAUD DETECTION                       -->
    <!-- ═══════════════════════════════════════════ -->
    <div class="page" id="page-fraud">

      <div class="kpi-grid">
        <div class="kpi-card" style="--accent:#B8220E;"><div class="kpi-label">Threats Detected</div><div class="kpi-value">14</div><div class="kpi-delta up" style="color:var(--green);">▼ 3 resolved today</div></div>
        <div class="kpi-card" style="--accent:#1A6B3A;"><div class="kpi-label">Blocked Losses</div><div class="kpi-value">$2.1M</div><div class="kpi-delta up">▲ YTD savings</div></div>
        <div class="kpi-card" style="--accent:#C4600A;"><div class="kpi-label">Transactions Scanned</div><div class="kpi-value">98.4K</div><div class="kpi-delta up">▲ Today</div></div>
        <div class="kpi-card" style="--accent:#1A4E8A;"><div class="kpi-label">Detection Rate</div><div class="kpi-value">99.8%</div><div class="kpi-delta up">▲ Sub-second AI</div></div>
      </div>

      <div class="grid-2-1">
        <div class="panel">
          <div class="panel-header"><div><div class="panel-title">Fraud Incident Log</div><div class="panel-sub">AI-flagged, last 24 hours</div></div><span class="badge red">2 Critical</span></div>
          <div class="panel-body" style="padding:0;">
            <table class="data-table">
              <thead><tr><th>Incident</th><th>Amount</th><th>Risk Score</th><th>Status</th><th>Time</th></tr></thead>
              <tbody>
                <tr>
                  <td><span style="font-weight:600; color:var(--red);">Unauthorized Wire</span><br><span style="font-size:10px; color:var(--text-muted);">GlobalTech APAC — no PO</span></td>
                  <td class="mono" style="color:var(--red);">$47,000</td>
                  <td><div style="display:flex;align-items:center;gap:6px;"><div style="width:48px;height:6px;background:var(--border);border-radius:3px;overflow:hidden;"><div style="width:94%;height:100%;background:var(--red);border-radius:3px;"></div></div><span class="mono">94</span></div></td>
                  <td><span class="badge red">Frozen</span></td>
                  <td class="mono">02:14</td>
                </tr>
                <tr>
                  <td><span style="font-weight:600; color:var(--amber);">Duplicate Invoice</span><br><span style="font-size:10px; color:var(--text-muted);">Apex Supplies — INV-0091</span></td>
                  <td class="mono">$12,400</td>
                  <td><div style="display:flex;align-items:center;gap:6px;"><div style="width:48px;height:6px;background:var(--border);border-radius:3px;overflow:hidden;"><div style="width:72%;height:100%;background:var(--amber);border-radius:3px;"></div></div><span class="mono">72</span></div></td>
                  <td><span class="badge amber">Review</span></td>
                  <td class="mono">01:50</td>
                </tr>
                <tr>
                  <td><span style="font-weight:500;">Impossible Travel</span><br><span style="font-size:10px; color:var(--text-muted);">User: j.santos@corp.com</span></td>
                  <td class="mono">—</td>
                  <td><div style="display:flex;align-items:center;gap:6px;"><div style="width:48px;height:6px;background:var(--border);border-radius:3px;overflow:hidden;"><div style="width:81%;height:100%;background:var(--red);border-radius:3px;"></div></div><span class="mono">81</span></div></td>
                  <td><span class="badge red">Blocked</span></td>
                  <td class="mono">01:07</td>
                </tr>
                <tr>
                  <td><span style="font-weight:500;">Unusual Vendor</span><br><span style="font-size:10px; color:var(--text-muted);">New vendor, no history</span></td>
                  <td class="mono">$8,200</td>
                  <td><div style="display:flex;align-items:center;gap:6px;"><div style="width:48px;height:6px;background:var(--border);border-radius:3px;overflow:hidden;"><div style="width:55%;height:100%;background:var(--amber-mid);border-radius:3px;"></div></div><span class="mono">55</span></div></td>
                  <td><span class="badge amber">Pending</span></td>
                  <td class="mono">00:33</td>
                </tr>
                <tr>
                  <td><span style="font-weight:500; color:var(--green);">Pattern Anomaly</span><br><span style="font-size:10px; color:var(--text-muted);">Resolved — false positive</span></td>
                  <td class="mono">$3,100</td>
                  <td><div style="display:flex;align-items:center;gap:6px;"><div style="width:48px;height:6px;background:var(--border);border-radius:3px;overflow:hidden;"><div style="width:22%;height:100%;background:var(--green);border-radius:3px;"></div></div><span class="mono">22</span></div></td>
                  <td><span class="badge green">Cleared</span></td>
                  <td class="mono">23:55</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <div class="panel">
          <div class="panel-header"><div><div class="panel-title">Risk Heatmap</div><div class="panel-sub">By region & category</div></div></div>
          <div class="panel-body">
            <div style="font-size:10px; color:var(--text-muted); margin-bottom:10px; font-weight:600; letter-spacing:0.06em; text-transform:uppercase;">Region → Category</div>
            <div class="heatmap-grid">
              <div></div>
              <div style="font-size:9px;color:var(--text-muted);text-align:center;font-weight:600;">Wire</div>
              <div style="font-size:9px;color:var(--text-muted);text-align:center;font-weight:600;">Vendor</div>
              <div style="font-size:9px;color:var(--text-muted);text-align:center;font-weight:600;">Login</div>
              <div style="font-size:9px;color:var(--text-muted);text-align:center;font-weight:600;">Invoice</div>
              <div style="font-size:9px;color:var(--text-muted);text-align:center;font-weight:600;">Payroll</div>

              <div style="font-size:9px;color:var(--text-muted);font-weight:600;display:flex;align-items:center;">APAC</div>
              <div class="hmap-cell hmap-4">94</div><div class="hmap-cell hmap-3">71</div><div class="hmap-cell hmap-4">81</div><div class="hmap-cell hmap-2">43</div><div class="hmap-cell hmap-1">12</div>

              <div style="font-size:9px;color:var(--text-muted);font-weight:600;display:flex;align-items:center;">EMEA</div>
              <div class="hmap-cell hmap-2">38</div><div class="hmap-cell hmap-1">22</div><div class="hmap-cell hmap-2">45</div><div class="hmap-cell hmap-3">60</div><div class="hmap-cell hmap-1">18</div>

              <div style="font-size:9px;color:var(--text-muted);font-weight:600;display:flex;align-items:center;">Americas</div>
              <div class="hmap-cell hmap-1">15</div><div class="hmap-cell hmap-2">31</div><div class="hmap-cell hmap-1">20</div><div class="hmap-cell hmap-2">44</div><div class="hmap-cell hmap-1">9</div>

              <div style="font-size:9px;color:var(--text-muted);font-weight:600;display:flex;align-items:center;">HQ</div>
              <div class="hmap-cell hmap-1">8</div><div class="hmap-cell hmap-1">14</div><div class="hmap-cell hmap-2">33</div><div class="hmap-cell hmap-1">11</div><div class="hmap-cell hmap-1">5</div>
            </div>
            <div style="display:flex; gap:8px; margin-top:14px; align-items:center;">
              <span style="font-size:10px;color:var(--text-muted);">Risk:</span>
              <div class="hmap-cell hmap-1" style="padding:3px 8px;font-size:9px;">Low</div>
              <div class="hmap-cell hmap-2" style="padding:3px 8px;font-size:9px;">Med</div>
              <div class="hmap-cell hmap-3" style="padding:3px 8px;font-size:9px;">High</div>
              <div class="hmap-cell hmap-4" style="padding:3px 8px;font-size:9px;">Critical</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ═══════════════════════════════════════════ -->
    <!-- PAGE: INVOICES                              -->
    <!-- ═══════════════════════════════════════════ -->
    <div class="page" id="page-invoices">

      <div class="kpi-grid">
        <div class="kpi-card" style="--accent:#C4600A;"><div class="kpi-label">Total Invoices</div><div class="kpi-value">1,284</div><div class="kpi-delta up">This month</div></div>
        <div class="kpi-card" style="--accent:#1A6B3A;"><div class="kpi-label">Auto-Processed</div><div class="kpi-value">94.3%</div><div class="kpi-delta up">▲ OCR accuracy</div></div>
        <div class="kpi-card" style="--accent:#B8220E;"><div class="kpi-label">Pending Approval</div><div class="kpi-value">23</div><div class="kpi-delta down">▲ 4 overdue</div></div>
        <div class="kpi-card" style="--accent:#1A4E8A;"><div class="kpi-label">Total Value</div><div class="kpi-value">$8.4M</div><div class="kpi-delta up">Processed MTD</div></div>
      </div>

      <div class="panel">
        <div class="panel-header">
          <div><div class="panel-title">Invoice Registry</div><div class="panel-sub">AI-processed with OCR — showing 8 of 1,284</div></div>
          <div style="display:flex; gap:8px;">
            <button class="btn btn-outline" style="font-size:11px; padding:5px 12px;">Filter</button>
            <button class="btn btn-primary" style="font-size:11px; padding:5px 12px;">Upload Invoice</button>
          </div>
        </div>
        <div style="padding:0;">
          <div class="inv-header">
            <span>Vendor / Invoice ID</span><span>Department</span><span>Amount</span><span>Due Date</span><span>Status</span>
          </div>
          <div class="inv-row"><div><div style="font-weight:600;">Apex Supplies Ltd</div><div class="mono" style="color:var(--text-muted);font-size:10px;">INV-2026-0091</div></div><div>Operations</div><div class="mono">$12,400</div><div class="mono">May 15</div><div><span class="badge green">Paid</span></div></div>
          <div class="inv-row"><div><div style="font-weight:600;">GlobalTech APAC</div><div class="mono" style="color:var(--text-muted);font-size:10px;">INV-2026-0090</div></div><div>APAC</div><div class="mono" style="color:var(--red);">$47,000</div><div class="mono">May 12</div><div><span class="badge red">Frozen</span></div></div>
          <div class="inv-row"><div><div style="font-weight:600;">NovaSoft Services</div><div class="mono" style="color:var(--text-muted);font-size:10px;">INV-2026-0089</div></div><div>IT</div><div class="mono">$8,750</div><div class="mono">May 20</div><div><span class="badge amber">Pending</span></div></div>
          <div class="inv-row"><div><div style="font-weight:600;">Delta Logistics</div><div class="mono" style="color:var(--text-muted);font-size:10px;">INV-2026-0088</div></div><div>Supply Chain</div><div class="mono">$23,100</div><div class="mono">May 18</div><div><span class="badge amber">Pending</span></div></div>
          <div class="inv-row"><div><div style="font-weight:600;">Meridian Consulting</div><div class="mono" style="color:var(--text-muted);font-size:10px;">INV-2026-0087</div></div><div>Strategy</div><div class="mono">$5,200</div><div class="mono">May 8</div><div><span class="badge green">Paid</span></div></div>
          <div class="inv-row"><div><div style="font-weight:600;">Pacific HR Solutions</div><div class="mono" style="color:var(--text-muted);font-size:10px;">INV-2026-0086</div></div><div>HR</div><div class="mono">$31,600</div><div class="mono">May 22</div><div><span class="badge blue">Review</span></div></div>
          <div class="inv-row"><div><div style="font-weight:600;">Vertex Analytics</div><div class="mono" style="color:var(--text-muted);font-size:10px;">INV-2026-0085</div></div><div>Finance</div><div class="mono">$4,800</div><div class="mono">Apr 30</div><div><span class="badge red">Overdue</span></div></div>
          <div class="inv-row"><div><div style="font-weight:600;">CloudInfra Corp</div><div class="mono" style="color:var(--text-muted);font-size:10px;">INV-2026-0084</div></div><div>IT</div><div class="mono">$14,200</div><div class="mono">May 25</div><div><span class="badge green">Approved</span></div></div>
        </div>
      </div>
    </div>

    <!-- ═══════════════════════════════════════════ -->
    <!-- PAGE: REPORTS                               -->
    <!-- ═══════════════════════════════════════════ -->
    <div class="page" id="page-reports">
      <div style="margin-bottom:24px;">
        <div style="font-size:12px; color:var(--text-muted); margin-bottom:4px;">Available report templates</div>
        <div style="font-family:'DM Serif Display',serif; font-size:24px; color:var(--dark);">Financial Reports</div>
      </div>

      <div class="grid-3" style="margin-bottom:0;">
        <div class="report-card">
          <div class="report-icon"><svg viewBox="0 0 24 24"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg></div>
          <div class="report-name">P&L Statement</div>
          <div class="report-meta">Monthly / Quarterly / Annual</div>
          <div style="margin-top:12px;"><span class="badge amber">Auto-generated</span></div>
        </div>
        <div class="report-card">
          <div class="report-icon"><svg viewBox="0 0 24 24"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg></div>
          <div class="report-name">Cash Flow Analysis</div>
          <div class="report-meta">Actual + AI Forecast</div>
          <div style="margin-top:12px;"><span class="badge blue">AI-powered</span></div>
        </div>
        <div class="report-card">
          <div class="report-icon"><svg viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg></div>
          <div class="report-name">Fraud Audit Trail</div>
          <div class="report-meta">Immutable blockchain log</div>
          <div style="margin-top:12px;"><span class="badge red">Compliance</span></div>
        </div>
        <div class="report-card">
          <div class="report-icon"><svg viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg></div>
          <div class="report-name">Board Pack</div>
          <div class="report-meta">Executive summary slides</div>
          <div style="margin-top:12px;"><span class="badge green">Ready</span></div>
        </div>
        <div class="report-card">
          <div class="report-icon"><svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg></div>
          <div class="report-name">Tax Compliance</div>
          <div class="report-meta">Multi-jurisdiction</div>
          <div style="margin-top:12px;"><span class="badge blue">Regulatory</span></div>
        </div>
        <div class="report-card">
          <div class="report-icon"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg></div>
          <div class="report-name">Budget Variance</div>
          <div class="report-meta">Department-level analysis</div>
          <div style="margin-top:12px;"><span class="badge amber">Weekly</span></div>
        </div>
      </div>
    </div>

    <!-- ═══════════════════════════════════════════ -->
    <!-- PAGE: AI CFO ASSISTANT                      -->
    <!-- ═══════════════════════════════════════════ -->
    <div class="page" id="page-ai">
      <div class="grid-2-1">
        <div class="panel" style="display:flex; flex-direction:column;">
          <div class="panel-header">
            <div>
              <div class="panel-title" style="display:flex;align-items:center;gap:8px;">
                <div style="width:8px;height:8px;border-radius:50%;background:var(--green);"></div>
                AI CFO Assistant
              </div>
              <div class="panel-sub">Powered by FinCorpIQ Intelligence Engine</div>
            </div>
            <button class="btn btn-outline" style="font-size:11px;padding:5px 12px;" onclick="clearChat()">Clear</button>
          </div>
          <div class="panel-body" style="flex:1;">
            <div class="chat-messages" id="chatMessages">
              <div>
                <div class="chat-sender">FinCorpIQ AI</div>
                <div class="chat-bubble ai">Good morning, Mirra. I've analyzed your financial data as of today. Revenue is tracking +12.4% ahead of forecast, but I've flagged 3 anomalies requiring your attention — including a suspicious $47K wire transfer in APAC. How can I assist you today?</div>
              </div>
            </div>
            <div class="chat-input-row">
              <input class="chat-input" id="chatInput" type="text" placeholder="Ask me anything — 'Show Q3 burn rate by department'..." onkeydown="if(event.key==='Enter') sendChat()">
              <button class="chat-send" onclick="sendChat()">→</button>
            </div>
            <div style="display:flex; gap:6px; margin-top:8px; flex-wrap:wrap;">
              <button class="btn btn-outline" style="font-size:10px;padding:4px 10px;" onclick="askSuggestion('What is our Q2 cash burn rate?')">Q2 burn rate</button>
              <button class="btn btn-outline" style="font-size:10px;padding:4px 10px;" onclick="askSuggestion('Summarize fraud risks this week')">Fraud risks</button>
              <button class="btn btn-outline" style="font-size:10px;padding:4px 10px;" onclick="askSuggestion('Forecast revenue for next quarter')">Revenue forecast</button>
              <button class="btn btn-outline" style="font-size:10px;padding:4px 10px;" onclick="askSuggestion('Which departments are over budget?')">Over budget</button>
            </div>
          </div>
        </div>

        <div style="display:flex;flex-direction:column;gap:16px;">
          <div class="panel">
            <div class="panel-header"><div class="panel-title">AI Confidence</div></div>
            <div class="panel-body">
              <div class="fraud-score-ring">
                <svg width="120" height="120" viewBox="0 0 120 120">
                  <circle cx="60" cy="60" r="50" fill="none" stroke="#F5F0E8" stroke-width="10"/>
                  <circle cx="60" cy="60" r="50" fill="none" stroke="#C4600A" stroke-width="10" stroke-dasharray="283" stroke-dashoffset="28" stroke-linecap="round" transform="rotate(-90 60 60)"/>
                </svg>
                <div class="fraud-score-val">94%</div>
                <div class="fraud-score-label">Accuracy</div>
              </div>
              <div style="font-size:11px; color:var(--text-muted); text-align:center; line-height:1.5;">Trained on 4 years of your enterprise data</div>
            </div>
          </div>

          <div class="panel">
            <div class="panel-header"><div class="panel-title">Revenue Forecast</div></div>
            <div class="panel-body" style="padding:16px;">
              <div class="forecast-row"><span style="font-size:11px;font-weight:600;min-width:36px;">Jun</span><div class="forecast-bar-wrap"><div class="forecast-bar up" style="width:78%;"></div></div><span class="mono" style="font-size:11px;">$4.2M</span></div>
              <div class="forecast-row"><span style="font-size:11px;font-weight:600;min-width:36px;">Jul</span><div class="forecast-bar-wrap"><div class="forecast-bar up" style="width:84%;"></div></div><span class="mono" style="font-size:11px;">$4.5M</span></div>
              <div class="forecast-row"><span style="font-size:11px;font-weight:600;min-width:36px;">Aug</span><div class="forecast-bar-wrap"><div class="forecast-bar up" style="width:90%;"></div></div><span class="mono" style="font-size:11px;">$4.8M</span></div>
              <div class="forecast-row"><span style="font-size:11px;font-weight:600;min-width:36px;">Sep</span><div class="forecast-bar-wrap"><div class="forecast-bar" style="width:95%;"></div></div><span class="mono" style="font-size:11px;">$5.1M</span></div>
              <div class="forecast-row" style="border:none;"><span style="font-size:11px;font-weight:600;min-width:36px;">Oct</span><div class="forecast-bar-wrap"><div class="forecast-bar" style="width:100%;"></div></div><span class="mono" style="font-size:11px;">$5.4M</span></div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ═══════════════════════════════════════════ -->
    <!-- PAGE: SETTINGS                              -->
    <!-- ═══════════════════════════════════════════ -->
    <div class="page" id="page-settings">
      <div style="max-width:680px;">

        <div class="settings-section">
          <div class="settings-title">Security & Authentication</div>
          <div class="panel">
            <div class="panel-body" style="padding:0 20px;">
              <div class="settings-row">
                <div><div class="settings-row-label">Multi-Factor Authentication</div><div class="settings-row-desc">Require MFA for all privileged access</div></div>
                <button class="toggle on" onclick="this.classList.toggle('on')"></button>
              </div>
              <div class="settings-row">
                <div><div class="settings-row-label">AES-256 Encryption</div><div class="settings-row-desc">Encrypt all data at rest and in transit</div></div>
                <button class="toggle on" onclick="this.classList.toggle('on')"></button>
              </div>
              <div class="settings-row">
                <div><div class="settings-row-label">Suspicious Login Detection</div><div class="settings-row-desc">AI monitors for impossible travel and anomalous patterns</div></div>
                <button class="toggle on" onclick="this.classList.toggle('on')"></button>
              </div>
              <div class="settings-row">
                <div><div class="settings-row-label">Immutable Audit Logs</div><div class="settings-row-desc">Tamper-proof logging of every platform action</div></div>
                <button class="toggle on" onclick="this.classList.toggle('on')"></button>
              </div>
            </div>
          </div>
        </div>

        <div class="settings-section">
          <div class="settings-title">AI & Fraud Detection</div>
          <div class="panel">
            <div class="panel-body" style="padding:0 20px;">
              <div class="settings-row">
                <div><div class="settings-row-label">Live Fraud Monitoring</div><div class="settings-row-desc">Sub-second transaction anomaly detection</div></div>
                <button class="toggle on" onclick="this.classList.toggle('on')"></button>
              </div>
              <div class="settings-row">
                <div><div class="settings-row-label">Auto-freeze Suspicious Transactions</div><div class="settings-row-desc">Automatically hold transactions with risk score &gt;80</div></div>
                <button class="toggle on" onclick="this.classList.toggle('on')"></button>
              </div>
              <div class="settings-row">
                <div><div class="settings-row-label">AI Revenue Forecasting</div><div class="settings-row-desc">Predictive models trained on your historical data</div></div>
                <button class="toggle on" onclick="this.classList.toggle('on')"></button>
              </div>
              <div class="settings-row">
                <div><div class="settings-row-label">Natural Language Queries</div><div class="settings-row-desc">Ask the AI CFO Assistant in plain English</div></div>
                <button class="toggle on" onclick="this.classList.toggle('on')"></button>
              </div>
            </div>
          </div>
        </div>

        <div class="settings-section">
          <div class="settings-title">Notifications</div>
          <div class="panel">
            <div class="panel-body" style="padding:0 20px;">
              <div class="settings-row">
                <div><div class="settings-row-label">Critical Fraud Alerts</div><div class="settings-row-desc">Instant SMS + email for risk score &gt;90</div></div>
                <button class="toggle on" onclick="this.classList.toggle('on')"></button>
              </div>
              <div class="settings-row">
                <div><div class="settings-row-label">Weekly Finance Digest</div><div class="settings-row-desc">AI-generated summary every Monday 9 AM</div></div>
                <button class="toggle on" onclick="this.classList.toggle('on')"></button>
              </div>
              <div class="settings-row">
                <div><div class="settings-row-label">Budget Overrun Alerts</div><div class="settings-row-desc">Alert when any department exceeds 95% of budget</div></div>
                <button class="toggle" onclick="this.classList.toggle('on')"></button>
              </div>
            </div>
          </div>
        </div>

        <div style="display:flex; gap:12px; justify-content:flex-end; margin-top:8px;">
          <button class="btn btn-outline">Reset Defaults</button>
          <button class="btn btn-primary">Save Changes</button>
        </div>

      </div>
    </div>

  </div><!-- /content -->
</main>

<script>
// ── PAGE NAVIGATION ────────────────────────────
const pages = {
  dashboard: 'Executive Dashboard',
  analytics: 'Analytics & Forecasting',
  fraud: 'Fraud Detection Engine',
  invoices: 'Invoice Management',
  reports: 'Financial Reports',
  ai: 'AI CFO Assistant',
  settings: 'Platform Settings'
};

function showPage(id, btn) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  document.getElementById('page-' + id).classList.add('active');
  btn.classList.add('active');
  document.getElementById('page-title').textContent = pages[id];
}

// ── LIVE TIME ──────────────────────────────────
function updateTime() {
  const now = new Date();
  document.getElementById('live-time').textContent =
    now.toLocaleTimeString('en-IN', { hour:'2-digit', minute:'2-digit', second:'2-digit' });
}
setInterval(updateTime, 1000);
updateTime();

// ── CHART.JS DEFAULTS ──────────────────────────
Chart.defaults.font.family = "'DM Sans', sans-serif";
Chart.defaults.font.size = 11;
Chart.defaults.color = '#7A5C3A';

const months = ['Jun','Jul','Aug','Sep','Oct','Nov','Dec','Jan','Feb','Mar','Apr','May'];

// Revenue Chart
new Chart(document.getElementById('revenueChart'), {
  type: 'line',
  data: {
    labels: months,
    datasets: [
      {
        label: 'Revenue',
        data: [3.8,4.1,4.0,4.4,4.3,3.9,3.7,4.6,4.8,4.5,5.1,5.3],
        borderColor: '#C4600A',
        backgroundColor: 'rgba(196,96,10,0.08)',
        borderWidth: 2,
        tension: 0.4,
        fill: true,
        pointRadius: 3,
        pointBackgroundColor: '#C4600A'
      },
      {
        label: 'Expenses',
        data: [2.9,3.1,3.0,3.4,3.2,2.8,2.7,3.1,3.3,3.2,3.0,3.4],
        borderColor: '#1A4E8A',
        backgroundColor: 'rgba(26,78,138,0.06)',
        borderWidth: 2,
        tension: 0.4,
        fill: true,
        pointRadius: 3,
        pointBackgroundColor: '#1A4E8A',
        borderDash: []
      }
    ]
  },
  options: {
    responsive: true,
    maintainAspectRatio: false,
    plugins: { legend: { position: 'top', labels: { usePointStyle: true, padding: 16 } } },
    scales: {
      y: { grid: { color: 'rgba(60,30,8,0.06)' }, ticks: { callback: v => '$' + v + 'M' } },
      x: { grid: { display: false } }
    }
  }
});

// Budget Chart
new Chart(document.getElementById('budgetChart'), {
  type: 'bar',
  data: {
    labels: ['Ops','APAC','IT','Sales','R&D','HR'],
    datasets: [
      { label: 'Budget', data: [8, 6, 5, 7, 4, 4.5], backgroundColor: 'rgba(196,96,10,0.15)', borderRadius: 4 },
      { label: 'Actual', data: [6.6, 7.1, 3.2, 6.4, 2.2, 3.5], backgroundColor: '#C4600A', borderRadius: 4 }
    ]
  },
  options: {
    responsive: true,
    maintainAspectRatio: false,
    plugins: { legend: { position: 'top', labels: { usePointStyle: true, padding: 12 } } },
    scales: {
      y: { grid: { color: 'rgba(60,30,8,0.06)' }, ticks: { callback: v => '$' + v + 'M' } },
      x: { grid: { display: false } }
    }
  }
});

// Cashflow chart (analytics page)
const cashCtx = document.getElementById('cashflowChart');
if (cashCtx) {
  new Chart(cashCtx, {
    type: 'line',
    data: {
      labels: ['Jun','Jul','Aug','Sep','Oct','Nov'],
      datasets: [
        {
          label: 'Actual',
          data: [5.2, 6.1, null, null, null, null],
          borderColor: '#1A6B3A', borderWidth: 2, tension: 0.4,
          pointRadius: 4, pointBackgroundColor: '#1A6B3A'
        },
        {
          label: 'AI Forecast',
          data: [5.2, 6.1, 6.8, 7.2, 7.9, 8.4],
          borderColor: '#C4600A', borderWidth: 2, tension: 0.4,
          borderDash: [5, 4],
          pointRadius: 3, pointBackgroundColor: '#C4600A',
          backgroundColor: 'rgba(196,96,10,0.07)', fill: true
        }
      ]
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      plugins: { legend: { position: 'top', labels: { usePointStyle: true, padding: 14 } } },
      scales: {
        y: { grid: { color: 'rgba(60,30,8,0.06)' }, ticks: { callback: v => '$' + v + 'M' } },
        x: { grid: { display: false } }
      }
    }
  });
}

// Expense donut
const expCtx = document.getElementById('expenseChart');
if (expCtx) {
  new Chart(expCtx, {
    type: 'doughnut',
    data: {
      labels: ['Operations', 'HR & Payroll', 'IT Infra', 'Sales & Mktg', 'R&D', 'Admin'],
      datasets: [{
        data: [28, 22, 16, 18, 10, 6],
        backgroundColor: ['#C4600A','#1A6B3A','#1A4E8A','#7C3AC4','#B8220E','#8B7355'],
        borderWidth: 0,
        spacing: 2
      }]
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      cutout: '60%',
      plugins: {
        legend: { position: 'right', labels: { usePointStyle: true, padding: 12, font: { size: 11 } } }
      }
    }
  });
}

// ── AI CHAT ────────────────────────────────────
const responses = {
  default: [
    "Based on your Q2 data, cash burn is running at $2.4M/month — 8% below plan. Your runway is currently 18 months at this rate. I recommend reviewing APAC expenses which are 18% over budget.",
    "Revenue forecast for Q3 2026: $14.8M with 94% confidence. Key growth drivers include EMEA contracts (+22%) and recurring SaaS subscriptions. Risk factors: APAC vendor payments and FX exposure.",
    "I've identified 14 fraud events this month, with total exposure of $87,200. $47,000 has been frozen. The APAC region carries the highest risk score at 94/100. I recommend an immediate vendor audit.",
    "Currently, Operations (82%), Sales (91%), and IT (64%) are within budget. APAC is over budget at 118% — driven by unapproved vendor payments. Recommend a budget freeze on APAC until cleared.",
    "Your top 3 cost-saving opportunities: (1) Consolidate 4 overlapping SaaS subscriptions — saves $18K/month. (2) Renegotiate Delta Logistics contract — potential 12% reduction. (3) Reduce APAC vendor count by 30%."
  ]
};

let rIdx = 0;

function addBubble(msg, who) {
  const box = document.getElementById('chatMessages');
  const wrap = document.createElement('div');
  if (who === 'ai') {
    wrap.innerHTML = '<div class="chat-sender">FinCorpIQ AI</div><div class="chat-bubble ai">' + msg + '</div>';
  } else {
    wrap.innerHTML = '<div class="chat-bubble user">' + msg + '</div>';
    wrap.style.display = 'flex';
    wrap.style.justifyContent = 'flex-end';
  }
  box.appendChild(wrap);
  box.scrollTop = box.scrollHeight;
}

function showTyping() {
  const box = document.getElementById('chatMessages');
  const t = document.createElement('div');
  t.id = 'typingIndicator';
  t.innerHTML = '<div class="chat-sender">FinCorpIQ AI</div><div class="chat-bubble ai"><div class="typing-dots"><span></span><span></span><span></span></div></div>';
  box.appendChild(t);
  box.scrollTop = box.scrollHeight;
}

function removeTyping() {
  const t = document.getElementById('typingIndicator');
  if (t) t.remove();
}

function sendChat() {
  const inp = document.getElementById('chatInput');
  const msg = inp.value.trim();
  if (!msg) return;
  inp.value = '';
  addBubble(msg, 'user');
  showTyping();
  setTimeout(() => {
    removeTyping();
    const reply = responses.default[rIdx % responses.default.length];
    rIdx++;
    addBubble(reply, 'ai');
  }, 1200 + Math.random() * 600);
}

function askSuggestion(q) {
  document.getElementById('chatInput').value = q;
  sendChat();
}

function clearChat() {
  const box = document.getElementById('chatMessages');
  box.innerHTML = '';
  rIdx = 0;
  addBubble('Chat cleared. How can I help you today, Mirra?', 'ai');
  const wrap = box.firstChild;
  const sender = document.createElement('div');
  sender.className = 'chat-sender';
  sender.textContent = 'FinCorpIQ AI';
  box.firstChild.insertBefore(sender, box.firstChild.firstChild);
}
</script>
</body>
</html>
