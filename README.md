<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>تحدي المعرفة — نظام متكامل (أوفلاين + سحابة + صوت)</title>
<style>
  :root {
    --bg:#0f172a; --card:#1e293b; --card2:#273449; --text:#f8fafc;
    --muted:#94a3b8; --primary:#38bdf8; --primary-dark:#0284c7;
    --success:#22c55e; --danger:#ef4444; --warning:#f59e0b; --border:#334155;
  }
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
  html,body{margin:0;padding:0;}
  body{font-family:Tahoma,"Segoe UI",Arial,sans-serif;background:radial-gradient(circle at top,#1e293b,#0f172a 70%);color:var(--text);min-height:100vh;padding:16px;}
  .app{max-width:1140px;margin:0 auto;}
  .topbar{position:sticky;top:0;z-index:90;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;background:rgba(30,41,59,.96);backdrop-filter:blur(10px);border:1px solid var(--border);padding:12px 18px;border-radius:16px;margin-bottom:16px;box-shadow:0 8px 30px rgba(0,0,0,.35);}
  .brand{display:flex;align-items:center;gap:10px;}
  .brand .logo{width:44px;height:44px;border-radius:12px;background:linear-gradient(135deg,#38bdf8,#818cf8);display:flex;align-items:center;justify-content:center;font-size:24px;}
  .brand h1{font-size:18px;margin:0;}
  .stats{display:flex;gap:8px;flex-wrap:wrap;align-items:center;}
  .pill{background:var(--card2);border:1px solid var(--border);padding:6px 12px;border-radius:999px;font-size:12px;}
  .pill b{color:var(--primary);}
  .net-pill.online{border-color:#16a34a;color:#bbf7d0;}
  .net-pill.offline{border-color:#d97706;color:#fde68a;}
  .panel{background:var(--card);border:1px solid var(--border);border-radius:18px;padding:22px;margin-bottom:16px;box-shadow:0 10px 30px rgba(0,0,0,.22);}
  .panel h2{margin:0 0 6px;font-size:19px;}
  .panel p.sub{margin:0 0 18px;color:var(--muted);font-size:13px;}
  .form-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px;margin-bottom:18px;}
  .field label{display:block;font-size:12px;color:var(--muted);margin-bottom:6px;font-weight:bold;}
  select,input[type="text"],input[type="number"],input[type="password"],textarea{width:100%;padding:10px 12px;border-radius:10px;background:var(--card2);border:1px solid var(--border);color:var(--text);font-family:inherit;font-size:14px;outline:none;}
  select:focus,input:focus,textarea:focus{border-color:var(--primary);}
  textarea{resize:vertical;min-height:60px;}
  .btn-row{display:flex;gap:10px;flex-wrap:wrap;}
  button,.btn{cursor:pointer;border:none;border-radius:12px;padding:11px 16px;font-family:inherit;font-weight:bold;font-size:14px;transition:transform .08s,filter .15s;text-decoration:none;display:inline-flex;align-items:center;justify-content:center;gap:6px;}
  button:active,.btn:active{transform:scale(.98);}
  .btn-primary{background:linear-gradient(135deg,#38bdf8,#2563eb);color:#fff;}
  .btn-success{background:linear-gradient(135deg,#22c55e,#15803d);color:#fff;}
  .btn-warning{background:linear-gradient(135deg,#f59e0b,#d97706);color:#111;}
  .btn-ghost{background:var(--card2);color:var(--text);border:1px solid var(--border);}
  .btn-danger{background:#7f1d1d;color:#fecaca;}
  button:disabled{opacity:.5;cursor:not-allowed;filter:grayscale(.4);}
  .rounds-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(122px,1fr));gap:8px;max-height:230px;overflow-y:auto;padding:4px;background:#0b1220;border-radius:12px;border:1px solid var(--border);}
  .round-chip{background:var(--card2);border:1px solid var(--border);color:var(--text);padding:10px 8px;border-radius:10px;font-size:12px;text-align:center;}
  .round-chip.active{background:var(--primary-dark);border-color:var(--primary);}
  .round-chip small{display:block;color:var(--muted);font-size:10px;margin-top:2px;}
  .round-chip.active small{color:#e0f2fe;}
  .quiz-top{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:14px;}
  .quiz-badges,.quiz-meta{display:flex;gap:8px;flex-wrap:wrap;align-items:center;}
  .badge{display:inline-flex;align-items:center;gap:6px;background:#172554;color:#bfdbfe;border:1px solid #1d4ed8;padding:5px 11px;border-radius:999px;font-size:12px;font-weight:bold;}
  .badge.easy{background:#052e16;color:#bbf7d0;border-color:#166534;}
  .badge.medium{background:#451a03;color:#fde68a;border-color:#b45309;}
  .badge.hard{background:#450a0a;color:#fecaca;border-color:#991b1b;}
  .badge.expert{background:#3b0764;color:#e9d5ff;border-color:#9333ea;}
  .timer-pill{background:#172554;border:1px solid #38bdf8;color:#e0f2fe;padding:6px 12px;border-radius:999px;font-size:13px;font-weight:bold;}
  .timer-pill.urgent{background:#7f1d1d;border-color:#ef4444;color:#fecaca;animation:timerPulse .6s infinite alternate;}
  .progress-wrap{height:12px;background:#0b1220;border-radius:999px;overflow:hidden;border:1px solid var(--border);margin-bottom:12px;}
  .progress-bar{height:100%;width:0%;background:linear-gradient(90deg,#38bdf8,#22c55e);transition:width .3s ease;}
  .timer-bar-wrap{height:8px;background:#0b1220;border-radius:999px;overflow:hidden;border:1px solid var(--border);margin-bottom:16px;}
  .timer-bar{height:100%;width:100%;background:linear-gradient(90deg,#22c55e,#f59e0b,#ef4444);transition:width 1s linear;}
  @keyframes timerPulse{from{transform:scale(1);}to{transform:scale(1.06);}}
  .question-card{background:linear-gradient(180deg,#172338,#111a2b);border:1px solid var(--border);border-radius:16px;padding:22px;margin-bottom:16px;text-align:center;}
  .question-text{font-size:21px;line-height:1.6;font-weight:bold;margin:0;}
  .question-image{margin:14px 0 10px;text-align:center;}
  .question-image img{max-width:100%;max-height:240px;border-radius:12px;border:2px solid var(--border);background:#fff;padding:4px;}
  .options-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
  @media(max-width:600px){.options-grid{grid-template-columns:1fr;}}
  .option-btn{background:var(--card2);border:2px solid var(--border);color:var(--text);padding:16px 14px;border-radius:14px;font-size:16px;font-weight:bold;text-align:right;display:flex;align-items:center;gap:12px;}
  .option-btn:hover:not(:disabled){border-color:var(--primary);background:#314159;}
  .option-btn .num{width:30px;height:30px;border-radius:8px;background:#0f172a;border:1px solid var(--border);display:flex;align-items:center;justify-content:center;font-size:13px;flex-shrink:0;color:var(--primary);}
  .option-btn.correct{background:#14532d;border-color:var(--success);color:#dcfce7;}
  .option-btn.wrong{background:#7f1d1d;border-color:var(--danger);color:#fee2e2;}
  .option-btn.dimmed{opacity:.25;pointer-events:none;}
  .feedback-box{margin-top:14px;padding:14px 16px;border-radius:12px;font-size:14px;line-height:1.6;display:none;}
  .feedback-box.show{display:block;animation:pop .25s ease;}
  .feedback-box.ok{background:#052e16;border:1px solid #16a34a;color:#bbf7d0;}
  .feedback-box.bad{background:#450a0a;border:1px solid #dc2626;color:#fecaca;}
  @keyframes pop{from{transform:scale(.97);opacity:0;}to{transform:scale(1);opacity:1;}}
  .quiz-controls{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-top:16px;}
  .lifelines{display:flex;gap:8px;flex-wrap:wrap;}
  .life-btn{background:#312e81;color:#e0e7ff;border:1px solid #4338ca;padding:9px 13px;font-size:13px;}
  .result-box{text-align:center;padding:10px;}
  .result-stars{font-size:40px;letter-spacing:6px;margin:10px 0;}
  .result-score{font-size:26px;font-weight:bold;color:var(--primary);margin:6px 0;}
  .result-meta{font-size:12px;color:var(--muted);margin-bottom:10px;}
  .wrong-list{text-align:right;margin-top:18px;max-height:260px;overflow-y:auto;}
  .wrong-item{background:#1f1315;border:1px solid #7f1d1d;border-radius:10px;padding:10px 12px;margin-bottom:8px;font-size:13px;line-height:1.6;}
  .wrong-item b{color:#fca5a5;}
  .wrong-item span.ok{color:#86efac;}
  .modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,.78);display:none;align-items:center;justify-content:center;padding:12px;z-index:120;}
  .modal-backdrop.open{display:flex;}
  .modal{width:min(1140px,97vw);height:92vh;max-height:92vh;background:var(--card);border:1px solid var(--border);border-radius:18px;display:flex;flex-direction:column;overflow:hidden;}
  .modal-head{flex:0 0 auto;background:var(--card);padding:14px 18px;border-bottom:1px solid var(--border);display:flex;justify-content:space-between;align-items:center;gap:10px;}
  .modal-head h3{margin:0;font-size:17px;}
  .admin-tabs{flex:0 0 auto;display:flex;align-items:stretch;border-bottom:2px solid var(--border);background:#0b1220;padding:0 8px;overflow-x:auto;overflow-y:hidden;min-height:46px;}
  .admin-tabs button{flex:0 0 auto;background:transparent;color:var(--muted);border:none;padding:12px 16px;font-weight:bold;font-size:13px;border-bottom:3px solid transparent;white-space:nowrap;}
  .admin-tabs button.active{color:var(--primary);border-bottom-color:var(--primary);}
  .admin-body{flex:1 1 auto;min-height:0;padding:16px;overflow-y:auto;}
  .tab-pane{display:none;}
  .tab-pane.active{display:block;}
  .filter-row{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:10px;align-items:center;}
  .filter-row input,.filter-row select{padding:8px 10px;font-size:13px;width:auto;}
  .q-list{max-height:50vh;overflow-y:auto;border:1px solid var(--border);border-radius:10px;}
  .q-row{display:grid;grid-template-columns:30px 1fr auto;gap:10px;padding:10px;border-bottom:1px solid var(--border);align-items:center;}
  .q-row:hover{background:#0b1220;}
  .q-row .q-title{font-weight:bold;font-size:13px;margin-bottom:4px;}
  .q-row .q-meta{font-size:11px;color:var(--muted);display:flex;gap:6px;flex-wrap:wrap;align-items:center;}
  .q-row .q-meta .chip{padding:1px 7px;border-radius:6px;background:var(--card2);font-size:10px;}
  .q-row .chip.src-builtin{background:#1e3a8a;color:#bfdbfe;}
  .q-row .chip.src-math{background:#7c2d12;color:#fed7aa;}
  .q-row .chip.src-user{background:#14532d;color:#bbf7d0;}
  .q-row .chip.src-ext{background:#0e7490;color:#cffafe;}
  .q-row .chip.lvl-1{background:#052e16;color:#bbf7d0;}
  .q-row .chip.lvl-2{background:#451a03;color:#fde68a;}
  .q-row .chip.lvl-3{background:#450a0a;color:#fecaca;}
  .q-row .chip.lvl-4{background:#3b0764;color:#e9d5ff;}
  .q-actions{display:flex;gap:4px;}
  .q-actions button{padding:5px 9px;font-size:12px;border-radius:6px;}
  .bulk-bar{display:none;background:#0b1220;padding:8px 10px;border-radius:8px;margin-bottom:10px;gap:8px;flex-wrap:wrap;align-items:center;border:1px solid var(--primary);}
  .bulk-bar.show{display:flex;}
  .bulk-bar select,.bulk-bar button{padding:6px 10px;font-size:12px;width:auto;}
  .pagination{text-align:center;margin-top:12px;display:flex;gap:8px;justify-content:center;align-items:center;}
  .pagination button{padding:6px 12px;font-size:12px;}
  .pagination span{font-size:13px;color:var(--muted);}
  .form-field{margin-bottom:12px;}
  .form-field label{display:block;font-weight:bold;font-size:13px;margin-bottom:5px;color:var(--muted);}
  .form-row{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:10px;}
  .cat-item,.user-item,.attempt-item{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;background:var(--card2);border:1px solid var(--border);padding:10px 14px;border-radius:10px;margin-bottom:8px;}
  .role-badge{padding:2px 8px;border-radius:6px;font-size:10px;font-weight:bold;margin-right:6px;}
  .role-badge.admin{background:#7c2d12;color:#fed7aa;}
  .role-badge.editor{background:#14532d;color:#bbf7d0;}
  .role-badge.player{background:#1e3a8a;color:#bfdbfe;}
  .stat-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(125px,1fr));gap:6px;margin-bottom:10px;}
  .stat-card{background:var(--card2);border:1px solid var(--border);padding:8px 6px;border-radius:8px;text-align:center;}
  .stat-card .n{font-size:15px;font-weight:bold;color:var(--primary);line-height:1.2;}
  .stat-card .l{font-size:10px;color:var(--muted);margin-top:2px;}
  .cat-stat-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(155px,1fr));gap:6px;margin-bottom:12px;}
  .cat-stat{background:#0b1220;border:1px solid var(--border);padding:5px 8px;border-radius:8px;display:flex;justify-content:space-between;align-items:center;font-size:11px;}
  .cat-stat .cn{font-weight:bold;color:#e0f2fe;}
  .cat-stat .cc{background:#1e3a8a;color:#bfdbfe;padding:2px 6px;border-radius:6px;font-weight:bold;font-size:10px;}
  .toast{position:fixed;top:76px;left:50%;transform:translateX(-50%);background:#1e293b;color:#fff;padding:12px 24px;border-radius:10px;box-shadow:0 6px 20px rgba(0,0,0,.4);z-index:300;font-weight:bold;animation:toastIn .3s ease;}
  .toast.success{background:#052e16;color:#bbf7d0;border:1px solid #16a34a;}
  .toast.error{background:#450a0a;color:#fecaca;border:1px solid #dc2626;}
  .toast.warn{background:#451a03;color:#fde68a;border:1px solid #b45309;}
  @keyframes toastIn{from{opacity:0;transform:translate(-50%,-10px);}to{opacity:1;transform:translate(-50%,0);}}
  .hidden{display:none !important;}
  #confettiCanvas{position:fixed;inset:0;pointer-events:none;z-index:200;}
  .help-text{font-size:12px;color:var(--muted);margin-top:6px;line-height:1.6;}
  code{background:#0b1220;padding:2px 6px;border-radius:5px;font-size:12px;color:#fbbf24;}
  body.not-logged-in .app{display:none !important;}
  body.not-logged-in #adminModal{display:none !important;}
  body:not(.not-logged-in) #loginScreen{display:none !important;}
  #loginScreen{position:fixed;inset:0;z-index:500;background:radial-gradient(circle at top,#1e293b,#0f172a 70%);display:flex;align-items:center;justify-content:center;padding:20px;}
  .login-card{width:min(420px,100%);background:var(--card);border:1px solid var(--border);border-radius:20px;padding:32px;box-shadow:0 20px 60px rgba(0,0,0,.5);text-align:center;}
  .login-card .logo-big{width:80px;height:80px;border-radius:20px;margin:0 auto 16px;background:linear-gradient(135deg,#38bdf8,#818cf8);display:flex;align-items:center;justify-content:center;font-size:44px;}
  .login-card h2{margin:0 0 6px;font-size:22px;}
  .login-card p.sub{color:var(--muted);font-size:13px;margin:0 0 22px;}
  .login-card .field{text-align:right;margin-bottom:14px;}
  .login-card .field label{display:block;font-size:12px;color:var(--muted);margin-bottom:6px;font-weight:bold;}
  .login-card input{width:100%;padding:12px 14px;font-size:15px;border-radius:10px;background:var(--card2);border:2px solid var(--border);color:var(--text);}
  .pw-wrap{position:relative;display:flex;align-items:center;}
  .pw-wrap input{padding-left:44px;}
  .pw-eye{position:absolute;left:8px;background:transparent;border:none;color:var(--muted);cursor:pointer;font-size:17px;padding:4px 6px;border-radius:8px;}
  .pw-eye:hover{color:var(--text);background:rgba(255,255,255,.06);}
  .login-card button.btn-primary{width:100%;padding:14px;font-size:16px;margin-top:8px;}
  .login-error{color:#fca5a5;font-size:13px;margin-top:10px;min-height:20px;}
  .user-chip{display:inline-flex;align-items:center;gap:8px;background:#312e81;color:#e0e7ff;border:1px solid #4338ca;padding:6px 12px;border-radius:999px;font-size:12px;font-weight:bold;}
  .user-chip .role-tag{background:#1e1b4b;padding:2px 8px;border-radius:6px;font-size:10px;}
  .user-chip.role-admin{background:#7c2d12;border-color:#b45309;color:#fed7aa;}
  .user-chip.role-editor{background:#14532d;border-color:#16a34a;color:#bbf7d0;}
  .user-chip.role-player{background:#1e3a8a;border-color:#3b82f6;color:#bfdbfe;}
  .image-preview{margin-top:8px;text-align:center;}
  .image-preview img{max-height:140px;border-radius:8px;border:1px solid var(--border);background:#fff;padding:4px;}
  .image-upload-row{display:flex;gap:8px;align-items:center;margin-top:6px;flex-wrap:wrap;}
  .image-upload-row label{display:inline-block;padding:6px 12px;background:var(--card2);border:1px solid var(--border);border-radius:8px;cursor:pointer;font-size:12px;font-weight:bold;}
  .image-upload-row input[type=file]{display:none;}
  .sound-slot{background:#0b1220;border:1px solid var(--border);border-radius:14px;padding:14px;margin-bottom:12px;}
  .sound-slot h4{margin:0 0 6px;font-size:14px;}
  .sound-slot audio{width:100%;margin-top:8px;display:none;}
  .rec-dot{display:inline-block;width:9px;height:9px;border-radius:50%;background:#ef4444;margin-left:6px;animation:timerPulse .6s infinite alternate;}
  /* Device filter UI */
  .device-summary{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:8px;margin-bottom:12px;font-size:12px;}
  .device-summary .box{background:var(--card2);border:1px solid var(--border);border-radius:10px;padding:8px 10px;direction:ltr;text-align:left;}
  .device-summary .box b{color:var(--primary);display:block;font-size:10px;margin-bottom:3px;}
  .device-summary .box span{word-break:break-all;font-family:Tahoma,sans-serif;font-size:12px;}
</style>
</head>
<body class="not-logged-in">

<div id="loginScreen">
  <div class="login-card">
    <div class="logo-big">🎯</div>
    <h2>تحدي المعرفة</h2>
    <p class="sub">أعمار 3–22 • أوفلاين + سحابة + صوت</p>
    <div class="field">
      <label>اسم المستخدم</label>
      <input id="loginUsername" type="text" placeholder="admin" autocomplete="username">
    </div>
    <div class="field">
      <label>كلمة المرور</label>
      <div class="pw-wrap">
        <input id="loginPassword" type="password" placeholder="••••••" autocomplete="current-password">
        <button type="button" class="pw-eye" onclick="toggleLoginPass()" title="إظهار / إخفاء كلمة المرور" id="pwEyeBtn">👁️</button>
      </div>
    </div>
    <button id="btnLogin" class="btn-primary">🔓 دخول</button>
    <div id="loginError" class="login-error"></div>
  </div>
</div>

<canvas id="confettiCanvas"></canvas>

<div class="app">
  <div class="topbar">
    <div class="brand">
      <div class="logo">🎯</div>
      <div><h1>تحدي المعرفة . ابو شهرزاد</h1></div>
    </div>
    <div class="stats">
      <div id="netStatusPill" class="pill net-pill offline">📴 أوفلاين</div>
      <div class="pill">معلّقة: <b id="pendingQueueCount">0</b></div>
      <div class="pill">الأسئلة: <b id="totalCount">0</b></div>
      <div class="pill">الفقرات: <b id="roundCount">0</b></div>
      <div class="pill">أفضل نتيجة: <b id="bestScore">0</b></div>
      <span id="userBadge" class="user-chip">
        <span id="userName">---</span>
        <span id="userRole" class="role-tag">---</span>
      </span>
      <button id="btnSyncNow" class="btn-ghost" style="padding:8px 12px;font-size:12px;">☁️ مزامنة</button>
      <button id="btnLogout" class="btn-ghost" style="padding:8px 14px;font-size:13px;">🚪 خروج</button>
      <button id="btnAdmin" class="btn-warning" style="padding:8px 14px;font-size:13px;">⚙️ إدارة الأسئلة</button>
    </div>
  </div>

  <div id="homePanel" class="panel">
    <h2>🚀 اختر الفئة العمرية والإعدادات وابدأ</h2>
    <p class="sub">سهل (3–6) • متوسط (7–10) • صعب (11–15) • متفوق (16–22)</p>
    <div class="form-grid">
      <div class="field">
        <label>الفئة العمرية:</label>
        <select id="ageSelect">
          <option value="all">الكل (3 – 22 سنة)</option>
          <option value="1">سهل (3 – 6 سنوات)</option>
          <option value="2">متوسط (7 – 10 سنوات)</option>
          <option value="3">صعب (11 – 15 سنة)</option>
          <option value="4">متفوق (16 – 22 سنة)</option>
        </select>
      </div>
      <div class="field">
        <label>عدد الأسئلة في الجلسة:</label>
        <select id="sizeSelect">
          <option value="50" selected>50 سؤالاً</option>
          <option value="30">30 سؤالاً</option>
          <option value="20">20 سؤالاً</option>
          <option value="10">10 أسئلة (سريعة)</option>
        </select>
      </div>
      <div class="field">
        <label>التصنيف:</label>
        <select id="catSelect"><option value="all">جميع التصنيفات</option></select>
      </div>
    </div>
    <h3 style="margin:0 0 8px;font-size:15px;">اختر الفقرة:</h3>
    <div id="roundsGrid" class="rounds-grid"></div>
    <div class="btn-row" style="margin-top:18px;">
      <button id="btnStartSelected" class="btn-primary" style="flex:1;min-width:200px;">▶ ابدأ الفقرة المحددة</button>
      <button id="btnRandomRound" class="btn-warning">🎲 جولة عشوائية</button>
    </div>
  </div>

  <div id="quizPanel" class="panel hidden">
    <div class="quiz-top">
      <div class="quiz-badges">
        <span id="roundBadge" class="badge">الفقرة 1</span>
        <span id="diffBadge" class="badge easy">سهل (3-6)</span>
        <span id="catBadge" class="badge">الرياضيات والجداول</span>
      </div>
      <div class="quiz-meta">
        <span id="timerPill" class="timer-pill">⏱️ 30 ث</span>
        <span id="qCounter" class="pill">السؤال 1 / 50</span>
        <span id="scorePill" class="pill">النقاط: <b>0</b></span>
      </div>
    </div>
    <div class="progress-wrap"><div id="progressBar" class="progress-bar"></div></div>
    <div class="timer-bar-wrap"><div id="timerBar" class="timer-bar"></div></div>
    <div class="question-card"><p id="questionText" class="question-text">...</p></div>
    <div id="optionsGrid" class="options-grid"></div>
    <div id="feedbackBox" class="feedback-box"></div>
    <div class="quiz-controls">
      <div class="lifelines">
        <button id="btn5050" class="life-btn">✂️ حذف إجابتين (3)</button>
        <button id="btnHint" class="life-btn">💡 تلميح (3)</button>
      </div>
      <div class="btn-row">
        <button id="btnQuit" class="btn-danger">إنهاء</button>
        <button id="btnNext" class="btn-success" disabled>التالي ➔</button>
      </div>
    </div>
  </div>

  <div id="resultPanel" class="panel hidden">
    <div class="result-box">
      <h2 id="resultTitle">🎉 أحسنت!</h2>
      <div id="resultStars" class="result-stars">⭐⭐⭐</div>
      <div id="resultScore" class="result-score">0 / 0</div>
      <div id="resultDateTime" class="result-meta"></div>
      <div id="wrongSection" class="wrong-list"></div>
      <div class="btn-row" style="justify-content:center;margin-top:18px;">
        <button id="btnResend" class="btn-warning">☁️ رفع النتيجة للاعب</button>
        <button id="btnRetrySame" class="btn-primary">🔁 إعادة</button>
        <button id="btnNextRound" class="btn-success">➡ الفقرة التالية</button>
        <button id="btnBackHome" class="btn-ghost">🏠 الرئيسية</button>
      </div>
    </div>
  </div>
</div>

<div id="adminModal" class="modal-backdrop">
  <div class="modal">
    <div class="modal-head">
      <h3>⚙️ لوحة التحكم بالأسئلة</h3>
      <button id="btnCloseAdmin" class="btn-ghost" style="padding:8px 14px;">✖ إغلاق</button>
    </div>
    <div class="admin-tabs">
      <button data-tab="list" class="active">📋 قائمة الأسئلة</button>
      <button data-tab="add">➕ إضافة / تعديل</button>
      <button data-tab="bulk">📥 استيراد / تصدير</button>
      <button data-tab="cloud">☁️ نتائج اللاعبين</button>
      <button data-tab="users">👥 المستخدمون</button>
      <button data-tab="devices">📱 الأجهزة</button>
      <button data-tab="sound">🔊 الصوت</button>
      <button data-tab="settings">🔧 إعدادات</button>
      <button type="button" onclick="document.getElementById('adminImportJSON').click()">📂 تحميل ملف البيانات (JSON)</button>
      <input type="file" id="adminImportJSON" accept=".json,application/json" style="display:none;">
    </div>

    <div class="admin-body">
      <div class="tab-pane active" id="tab-list">
        <div class="stat-grid" id="statsGrid"></div>
        <h4 style="margin:0 0 6px;font-size:12px;color:var(--muted);">📊 توزيع الأسئلة حسب التصنيف:</h4>
        <div class="cat-stat-grid" id="catStatsGrid"></div>
        <div class="filter-row">
          <input id="listSearch" placeholder="🔍 ابحث..." style="flex:1;min-width:200px;">
          <select id="listCategory"><option value="all">كل التصنيفات</option></select>
          <select id="listLevel">
            <option value="all">كل المستويات</option>
            <option value="1">سهل (3-6)</option>
            <option value="2">متوسط (7-10)</option>
            <option value="3">صعب (11-15)</option>
            <option value="4">متفوق (16-22)</option>
          </select>
          <select id="listSource">
            <option value="all">كل المصادر</option>
            <option value="builtin">أساسية</option>
            <option value="math">رياضيات مولّدة</option>
            <option value="ext">موازنة معرفية</option>
            <option value="user">أسئلة المستخدم</option>
          </select>
          <button type="button" id="btnPurgeDuplicates" class="btn-warning" style="padding:8px 12px;font-size:12px;">🧹 تنظيف المكررات</button>
        </div>
        <div class="bulk-bar" id="bulkBar">
          <span id="selectedCount" style="font-weight:bold;">0 محدد</span>
          <select id="bulkCategory"><option value="">-- تصنيف --</option></select>
          <button id="bulkApplyCategory" class="btn-primary">📁 تطبيق</button>
          <select id="bulkLevel">
            <option value="">-- مستوى --</option>
            <option value="1">سهل (3-6)</option>
            <option value="2">متوسط (7-10)</option>
            <option value="3">صعب (11-15)</option>
            <option value="4">متفوق (16-22)</option>
          </select>
          <button id="bulkApplyLevel" class="btn-primary">⬆ تطبيق</button>
          <button id="bulkDelete" class="btn-danger">🗑️ حذف</button>
          <button id="bulkClear" class="btn-ghost">إلغاء</button>
        </div>
        <div id="listStats" style="font-size:12px;color:var(--muted);margin-bottom:8px;"></div>
        <div id="qList" class="q-list"></div>
        <div class="pagination">
          <button id="pagePrev" class="btn-ghost">◀ السابق</button>
          <span id="pageInfo">صفحة 1 / 1</span>
          <button id="pageNext" class="btn-ghost">التالي ▶</button>
        </div>
      </div>

      <div class="tab-pane" id="tab-add">
        <h4 id="addTabTitle" style="margin:0 0 14px;">➕ إضافة سؤال جديد</h4>
        <div class="form-field"><label>نص السؤال *</label><textarea id="addQuestion"></textarea></div>
        <div class="form-field"><label>الإجابة الصحيحة *</label><input id="addAnswer"></div>
        <div class="form-row">
          <div class="form-field"><label>خيار خاطئ 1 *</label><input id="addWrong1"></div>
          <div class="form-field"><label>خيار خاطئ 2 *</label><input id="addWrong2"></div>
          <div class="form-field"><label>خيار خاطئ 3 *</label><input id="addWrong3"></div>
        </div>
        <div class="form-row">
          <div class="form-field">
            <label>المستوى *</label>
            <select id="addLevel">
              <option value="1">سهل (3-6)</option>
              <option value="2">متوسط (7-10)</option>
              <option value="3">صعب (11-15)</option>
              <option value="4">متفوق (16-22)</option>
            </select>
          </div>
          <div class="form-field">
            <label>التصنيف *</label>
            <select id="addCategory"></select>
            <button id="btnNewCategory" type="button" class="btn-ghost" style="margin-top:6px;padding:6px 10px;font-size:12px;">➕ تصنيف جديد</button>
          </div>
        </div>
        <div class="form-field">
          <label>🖼️ صورة السؤال (تُضغط وتُزامن مع السحابة تلقائياً)</label>
          <input id="addImageUrl" type="text" placeholder="flags/sa.png أو https://...">
          <div class="image-upload-row">
            <label>☁️ رفع صورة <input type="file" id="addImageFile" accept="image/*"></label>
            <button id="btnUploadImgCloud" type="button" class="btn-primary" style="padding:6px 12px;font-size:12px;">☁️ حفظ في السحابة</button>
            <button id="btnPreviewImg" type="button" class="btn-ghost" style="padding:6px 12px;font-size:12px;">👁️ معاينة</button>
            <button id="btnClearImage" type="button" class="btn-ghost" style="padding:6px 10px;font-size:12px;">🗑️ إزالة</button>
          </div>
          <div id="imageCloudStatus" class="help-text"></div>
          <div id="imagePreview" class="image-preview"></div>
        </div>
        <div class="form-field"><label>التوضيح</label><textarea id="addExplanation"></textarea></div>
        <div class="btn-row">
          <button id="btnSaveQuestion" class="btn-success">💾 حفظ السؤال</button>
          <button id="btnSaveAndNew" class="btn-primary">💾 حفظ وإضافة آخر</button>
          <button id="btnCancelEdit" class="btn-danger hidden">❌ إلغاء</button>
        </div>
      </div>

      <div class="tab-pane" id="tab-bulk">
        <h4 style="margin:0 0 10px;">📥 استيراد نص</h4>
        <p class="help-text">صيغة: <code>السؤال | الإجابة | خيار1,خيار2,خيار3 | المستوى (1-4) | التوضيح</code></p>
        <div class="form-field"><textarea id="importText" style="min-height:140px;"></textarea></div>
        <div class="form-row">
          <div class="form-field"><label>التصنيف الافتراضي</label><select id="importDefaultCat"></select></div>
          <div class="form-field">
            <label>المستوى الافتراضي</label>
            <select id="importDefaultLvl">
              <option value="1">سهل (3-6)</option>
              <option value="2" selected>متوسط (7-10)</option>
              <option value="3">صعب (11-15)</option>
              <option value="4">متفوق (16-22)</option>
            </select>
          </div>
        </div>
        <button id="btnImportText" class="btn-success">📥 استيراد النص</button>
        <h4 style="margin:20px 0 10px;">📤 تصدير</h4>
        <div class="btn-row">
          <button id="btnExportJSON" class="btn-primary">📤 تصدير JSON</button>
          <button id="btnExportCSV" class="btn-primary">📤 تصدير CSV</button>
        </div>
      </div>

      <div class="tab-pane" id="tab-cloud">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;">
          <h4 style="margin:0;">☁️ نتائج اللاعبين المرسلة</h4>
          <button id="btnCloudRefresh" class="btn-primary">🔄 تحديث النتائج</button>
        </div>
        <p class="help-text" id="cloudStatus">يتم عرض النتائج مع التاريخ والوقت وإمكانية رفعها للاعب</p>
        <div id="cloudList"></div>
      </div>

      <div class="tab-pane" id="tab-users">
        <h4 style="margin:0 0 14px;">👥 إدارة المستخدمين</h4>
        <button id="btnAddUser" class="btn-success" style="margin-bottom:12px;">➕ إضافة مستخدم</button>
        <div id="usersList"></div>
      </div>

      <!-- ══════════ NEW: تبويب الأجهزة ══════════ -->
      <div class="tab-pane" id="tab-devices">
        <div class="edit-box" style="background:#0b1220;border:1px solid var(--primary);border-radius:12px;padding:14px;margin-bottom:14px;">
          <h4 style="margin:0 0 10px;">📌 بيانات الجهاز الحالي</h4>
          <div id="currentDeviceSummary" class="device-summary"></div>
          <button id="dfCopyCurrentBtn" class="btn-ghost" style="padding:8px 14px;font-size:12px;">📋 نسخ بيانات الجهاز الحالي</button>
        </div>

        <div class="edit-box" style="background:#0b1220;border:1px solid var(--warning);border-radius:12px;padding:14px;margin-bottom:14px;">
          <h4 style="margin:0 0 10px;">⚙️ وضع الفلترة</h4>
          <div class="form-field">
            <label>اختر الوضع</label>
            <select id="dfMode">
              <option value="off">معطّل (الجميع مسموح)</option>
              <option value="allow">قائمة السماح (المذكورون فقط)</option>
              <option value="deny">قائمة الحظر (المذكورون ممنوعون)</option>
            </select>
          </div>
          <div class="form-field">
            <label>إضافة جهاز</label>
            <div class="form-row">
              <input id="dfNewValue" type="text" placeholder="192.168.1.10 أو fp_abc أو dev_xx">
              <select id="dfNewType">
                <option value="auto">تلقائي</option>
                <option value="ip">IP</option>
                <option value="fp">Fingerprint</option>
                <option value="token">Token</option>
              </select>
            </div>
            <div class="btn-row" style="margin-top:8px;">
              <button id="dfAddBtn" class="btn-primary">➕ إضافة</button>
              <button id="dfAddCurrentBtn" class="btn-warning">📌 إضافة الجهاز الحالي</button>
              <button id="dfSaveBtn" class="btn-success">💾 حفظ الإعدادات</button>
            </div>
          </div>
          <div class="help-text" id="dfStatus"></div>
        </div>

        <h4 style="color:var(--primary);">📋 الأجهزة المسجّلة</h4>
        <div id="dfList"></div>
      </div>

      <div class="tab-pane" id="tab-sound">
        <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;margin-bottom:10px;">
          <h4 style="margin:0;">🔊 إعدادات ومسجل الأصوات (أوفلاين + متزامن مع السحابة)</h4>
          <button type="button" class="btn btn-primary" style="padding:7px 12px;font-size:12px;" onclick="syncSoundsFromCloudManual()">☁️ مزامنة من السحابة</button>
        </div>
        <div class="sound-slot">
          <h4>🏆 1. صوت إتمام جميع الأسئلة بنتيجة 100%</h4>
          <div id="status_perfect" class="help-text">الوضع الحالي: الافتراضي</div>
          <div class="btn-row" style="margin-top:8px;">
            <label class="btn btn-primary" style="cursor:pointer;padding:8px 12px;font-size:12px;">📁 رفع ملف<input type="file" accept="audio/*" onchange="uploadSoundSlot('perfect',this)"></label>
            <button type="button" class="btn btn-danger" style="padding:8px 12px;font-size:12px;" onclick="toggleRecordSlot('perfect',this)">⏺ تسجيل</button>
            <button type="button" class="btn btn-ghost" style="padding:8px 12px;font-size:12px;" onclick="clearSoundSlot('perfect')">🗑️ إزالة</button>
          </div>
          <audio id="preview_perfect" controls></audio>
        </div>
        <div class="sound-slot">
          <h4>📉 2. صوت إنهاء السباق بأقل من 100%</h4>
          <div id="status_incomplete" class="help-text">الوضع الحالي: الافتراضي</div>
          <div class="btn-row" style="margin-top:8px;">
            <label class="btn btn-primary" style="cursor:pointer;padding:8px 12px;font-size:12px;">📁 رفع ملف<input type="file" accept="audio/*" onchange="uploadSoundSlot('incomplete',this)"></label>
            <button type="button" class="btn btn-danger" style="padding:8px 12px;font-size:12px;" onclick="toggleRecordSlot('incomplete',this)">⏺ تسجيل</button>
            <button type="button" class="btn btn-ghost" style="padding:8px 12px;font-size:12px;" onclick="clearSoundSlot('incomplete')">🗑️ إزالة</button>
          </div>
          <audio id="preview_incomplete" controls></audio>
        </div>
        <div class="sound-slot">
          <h4>✅ 3. صوت عند الإجابة الصحيحة</h4>
          <div id="status_correct" class="help-text">الوضع الحالي: الافتراضي</div>
          <label style="display:flex;align-items:center;gap:8px;font-size:12.5px;margin-bottom:8px;cursor:pointer;">
            <input type="checkbox" id="chkEnableAnswerSound">
            <span>تفعيل الأصوات المخصصة عند الإجابة على الأسئلة</span>
          </label>
          <div class="btn-row">
            <label class="btn btn-primary" style="cursor:pointer;padding:8px 12px;font-size:12px;">📁 رفع ملف<input type="file" accept="audio/*" onchange="uploadSoundSlot('correct',this)"></label>
            <button type="button" class="btn btn-danger" style="padding:8px 12px;font-size:12px;" onclick="toggleRecordSlot('correct',this)">⏺ تسجيل</button>
            <button type="button" class="btn btn-ghost" style="padding:8px 12px;font-size:12px;" onclick="clearSoundSlot('correct')">🗑️ إزالة</button>
          </div>
          <audio id="preview_correct" controls></audio>
        </div>
        <div class="sound-slot">
          <h4>❌ 4. صوت عند الإجابة الخاطئة (أو انتهاء الوقت)</h4>
          <div id="status_wrong" class="help-text">الوضع الحالي: الافتراضي</div>
          <div class="btn-row" style="margin-top:8px;">
            <label class="btn btn-primary" style="cursor:pointer;padding:8px 12px;font-size:12px;">📁 رفع ملف<input type="file" accept="audio/*" onchange="uploadSoundSlot('wrong',this)"></label>
            <button type="button" class="btn btn-danger" style="padding:8px 12px;font-size:12px;" onclick="toggleRecordSlot('wrong',this)">⏺ تسجيل</button>
            <button type="button" class="btn btn-ghost" style="padding:8px 12px;font-size:12px;" onclick="clearSoundSlot('wrong')">🗑️ إزالة</button>
          </div>
          <audio id="preview_wrong" controls></audio>
        </div>
        <div id="recordLiveStatus" class="help-text"></div>
        <label style="display:flex;align-items:center;gap:8px;font-size:13px;margin-top:8px;cursor:pointer;">
          <input type="checkbox" id="chkSpeakAfterCustom">
          <span>نطق اسم المتسابق بعد انتهاء الصوت المخصص في شاشة النتائج</span>
        </label>
      </div>

      <div class="tab-pane" id="tab-settings">
        <h4 style="margin:0 0 10px;">📁 إدارة التصنيفات (إضافة / تعديل / حذف)</h4>
        <div id="categoriesList"></div>
        <button id="btnAddCategory" class="btn-primary" style="margin-top:8px;">➕ إضافة تصنيف</button>
        <h4 style="margin:24px 0 10px;">⚙️ إعدادات عامة</h4>
        <div class="form-row">
          <div class="form-field"><label>الحد الأقصى للأسئلة في الفقرة (10-50)</label><input type="number" id="setMaxPerRound" min="10" max="50" value="50"></div>
        </div>
        <button id="btnSaveGeneral" class="btn-primary">💾 حفظ</button>
        <h4 style="margin:24px 0 10px;color:#fca5a5;">⚠️ منطقة الخطر</h4>
        <button id="btnResetAll" class="btn-danger">🔄 إعادة الإعدادات (مع حفظ نسخة احتياطية للأسئلة)</button>
      </div>
    </div>
  </div>
</div>

<script>
/* ============================================================
   [0] الإعدادات العامة
   ============================================================ */
const STORAGE_KEY = 'quizSystemV24';
const LEGACY_STORAGE_KEYS = ['quizSystemV23','quizSystemV22','quizSystemV21','quizSystemV20','quizSystemV19','quizSystemV18','quizSystemV6'];
const FIREBASE_URL = 'https://different-questions-default-rtdb.firebaseio.com/';
const SOUND_STORE_KEY = 'quizCustomSoundsV2';
const SOUND_PREFS_KEY = 'quizSoundPrefsV2';
const PENDING_ATTEMPTS_KEY = 'quizPendingAttemptsV1';
const LOCAL_ATTEMPTS_KEY = 'quizLocalAttemptsV1';
const SOUND_CLOUD_PATH = '/quizSoundSettings.json';
const IMAGE_CLOUD_PATH = '/quizQuestionImages.json';
const DEVICE_FILTER_KEY = 'quizDeviceFilterV1';
const DEVICE_TOKEN_KEY  = 'quizDeviceTokenV1';
const QUESTION_TIME_LIMIT = 30;
const AGE_TARGET_PER_BAND = 2000;
const LEVEL_DISTRIBUTION_TARGET = 1000;

/* ============================================================
   [1] المتغيرات العامة
   ============================================================ */
let questionTimer = null, timeLeft = QUESTION_TIME_LIMIT;
let audioCtx = null, activeAudioEl = null;
let mediaRecorder = null, recordingSlot = null, recordedChunks = [], recordTimer = null, recordSec = 0;
let cloudImagesCache = {}, currentImageCloudKey = '';
let lastAttemptRecord = null;
let deviceFilter = { mode:'off', allow:[], deny:[] };

/* ============================================================
   [2] بيانات التصنيفات والمستخدمين
   ============================================================ */
const DEFAULT_CATEGORIES = {
  math: 'الرياضيات والجداول',
  animals: 'الحيوانات وغذائها',
  science: 'العلوم والفضاء',
  industries: 'الصناعات',
  plants: 'النباتات والطبيعة',
  earth_space: 'الأرض والفضاء',
  arabic: 'اللغة العربية',
  geography: 'الجغرافيا والأعلام',
  general: 'معلومات عامة',
  riddles: 'ألغاز وتفكير',
  values: 'سلوك وصحة',
  english: 'اللغة الإنجليزية',
  history: 'التاريخ والحضارات',
  islamic: 'التربية الإسلامية',
  algebra_logic: 'جبر ومنطق'
};

const ROLES = {
  admin: { name: 'مدير', canEdit: true, canManageUsers: true },
  editor: { name: 'محرر', canEdit: true, canManageUsers: false },
  player: { name: 'لاعب', canEdit: false, canManageUsers: false }
};

const DEFAULT_USERS = [
  { id: 'u_admin', username: 'admin', password: 'admin', displayName: 'المدير', role: 'admin' },
  { id: 'u_editor', username: 'editor', password: 'editor', displayName: 'المحرر', role: 'editor' },
  { id: 'u_player', username: 'player', password: 'player', displayName: 'اللاعب', role: 'player' }
];

const WORLD_COUNTRIES = [
  ['sa','المملكة العربية السعودية','الرياض'],['ae','الإمارات العربية المتحدة','أبوظبي'],['eg','مصر','القاهرة'],
  ['jo','الأردن','عمّان'],['kw','الكويت','مدينة الكويت'],['qa','قطر','الدوحة'],['bh','البحرين','المنامة'],
  ['om','عمان','مسقط'],['ma','المغرب','الرباط'],['dz','الجزائر','الجزائر'],['tn','تونس','تونس'],
  ['iq','العراق','بغداد'],['sy','سوريا','دمشق'],['lb','لبنان','بيروت'],['ye','اليمن','صنعاء'],
  ['jp','اليابان','طوكيو'],['kr','كوريا الجنوبية','سول'],['cn','الصين','بكين'],['in','الهند','نيودلهي'],
  ['tr','تركيا','أنقرة'],['fr','فرنسا','باريس'],['de','ألمانيا','برلين'],['gb','المملكة المتحدة','لندن'],
  ['it','إيطاليا','روما'],['es','إسبانيا','مدريد'],['br','البرازيل','برازيليا'],['ca','كندا','أوتاوا'],
  ['us','الولايات المتحدة','واشنطن'],['kz','كازاخستان','أستانا'],['au','أستراليا','كانبرا']
];

const KNOWLEDGE_SEEDS = {
  plants: [
    ['أي جزء من النبات يثبته في التربة ويمتص الماء؟','الجذر',['الزهرة','الثمرة','الورقة'],1,'يمتص الجذر الماء والأملاح.'],
    ['ما أعلى قمة جبلية في العالم؟','إيفرست',['كليمنجارو','توبقال','مون بلان'],2,'تقع في جبال الهيمالايا.'],
    ['ما العملية التي يصنع بها النبات غذاءه بوجود الضوء؟','البناء الضوئي',['التنفس','النتح','التخمر'],3,'يحول النبات الضوء إلى غذاء.'],
    ['ما نوع السحب المرتفعة الرقيقة التي تشبه خيوط الريش؟','السمحاق',['الركام','الضباب','الطبقية'],4,'سحب جليدية عالية.']
  ],
  animals: [
    ['ما الغذاء الأساسي للأرنب؟','الجزر والخضروات الورقية',['الأسماك','اللحوم','الحشرات'],1,'الأرانب عاشبة.'],
    ['كيف تتنفس الأسماك تحت الماء؟','بالخياشيم',['بالرئتين','بالأجنحة','بالجلد'],2,'تستخلص الأكسجين المذاب.'],
    ['كم عدد أرجل الحشرة البالغة؟','6 أرجل',['4 أرجل','8 أرجل','10 أرجل'],3,'للحشرات ستة أرجل مفصلية.'],
    ['إلى أي طائفة ينتمي فرس البحر؟','الأسماك العظمية',['الثدييات','البرمائيات','الزواحف'],4,'فرس البحر من الأسماك العظمية.']
  ],
  history: [
    ['في أي بلد توجد الأهرامات الشهيرة؟','مصر',['العراق','الأردن','المغرب'],1,'بنى الفراعنة الأهرامات.'],
    ['ما السد التاريخي الذي اشتهر به السبأيون في اليمن؟','سد مأرب',['السد العالي','سد الفرات','سد أسوان'],2,'من أبرز منجزات سبأ.'],
    ['ماذا كان يُلقّب ملوك حمير في اليمن القديم؟','التبابعة',['الفراعنة','القياصرة','الأكاسرة'],3,'لقب ملوك حمير.'],
    ['ماذا كان يُلقّب ملوك الفرس الساسانيين؟','كسرى',['قيصر','النجاشي','فرعون'],4,'لقب ملوك الفرس.']
  ],
  english: [
    ['ما معنى كلمة Tree بالعربية؟','شجرة',['نهر','جبل','قلم'],1,'Tree = شجرة.'],
    ['أكمل الجملة: The sky is ____.','blue',['heavy','hungry','loud'],2,'السماء زرقاء.'],
    ['اختر الفعل الصحيح: Yesterday, I ____ a book.','read',['reads','reading','am read'],3,'ماضٍ بسيط.'],
    ['ما معنى المصطلح Break a leg؟','تمنٍ بالتوفيق',['إصابة قدم','الركض','التوقف'],4,'عبارة اصطلاحية إنجليزية.']
  ],
  riddles: [
    ['ما الشيء الذي يكتب ولا يقرأ؟','القلم',['الدفتر','الممحاة','المسطرة'],1,'أداة كتابة.'],
    ['ما الشيء الذي له أسنان ولا يعض؟','المشط',['المنشار','الأسد','التمساح'],2,'لتمشيط الشعر.'],
    ['ما الشيء الذي كلما أخذت منه كبر؟','الحفرة',['الكعكة','الحقيبة','البالون'],3,'يزداد حجمها بالحفر.'],
    ['ما الشيء الذي يطير بلا جناح ويبكي بلا عين؟','السحاب',['الطائر','الطائرة','النحلة'],4,'يهطل منه المطر.']
  ],
  general: [
    ['كم عدد أيام الأسبوع؟','7',['5','6','8'],1,'الأسبوع 7 أيام.'],
    ['كم عدد فصول السنة؟','4 فصول',['2','3','6'],2,'الربيع والصيف والخريف والشتاء.'],
    ['ما أطول نهر في العالم؟','النيل',['الأمازون','الفرات','دجلة'],3,'نهر النيل.'],
    ['ما أكبر محيط في العالم؟','المحيط الهادئ',['الأطلسي','الهندي','المتجمد'],4,'يغطي مساحة شاسعة.']
  ]
};

/* ============================================================
   [3] الحالة العامة
   ============================================================ */
let store = { version: 24, questions: [], userQuestions: [], categories: {...DEFAULT_CATEGORIES}, settings: { maxPerRound: 50 }, users: DEFAULT_USERS.map(u=>({...u})) };
let ROUNDS = [], currentRoundIdx = 0, currentQuestions = [], currentQIdx = 0, score = 0, wrongAnswers = [];
let answeredCurrent = false, used5050 = false, usedHint = false, lifes = { fifty: 3, hint: 3 };
let editingId = null, selectedIds = new Set(), listPage = 0;
const LIST_PAGE_SIZE = 50;
let currentUser = null, quizStartTime = null, userAnswers = [];

/* ============================================================
   [4] دوال مساعدة
   ============================================================ */
function genId(p){return (p||'u')+'_'+Date.now().toString(36)+'_'+Math.random().toString(36).slice(2,8);}
function randInt(min,max){return Math.floor(Math.random()*(max-min+1))+min;}
function shuffleArr(a){for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];}return a;}
function escapeHtml(s){return String(s||'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function toast(msg,type){type=type||'info';const t=document.createElement('div');t.className='toast '+type;t.textContent=msg;document.body.appendChild(t);setTimeout(()=>t.remove(),2800);}
function formatDateTime(ts){
  const d=new Date(ts||Date.now());
  return d.toLocaleDateString('ar-SA')+' — '+d.toLocaleTimeString('ar-SA',{hour:'2-digit',minute:'2-digit'});
}
function isOnlineReady(){return typeof navigator!=='undefined'&&navigator.onLine&&FIREBASE_URL&&FIREBASE_URL.trim()!=='';}
function updateNetworkUI(){
  const pill=document.getElementById('netStatusPill'),online=typeof navigator!=='undefined'&&navigator.onLine;
  if(pill){pill.textContent=online?'☁️ متصل':'📴 أوفلاين';pill.className='pill net-pill '+(online?'online':'offline');}
  const cnt=document.getElementById('pendingQueueCount');
  if(cnt)cnt.textContent=String(getPendingAttempts().length);
}
async function cloudFetch(path,options={}){
  if(!isOnlineReady())return null;
  const ctrl=typeof AbortController!=='undefined'?new AbortController():null;
  const timer=ctrl?setTimeout(()=>ctrl.abort(),5000):null;
  try{
    const res=await fetch(FIREBASE_URL.replace(/\/$/,'')+path,{...options,signal:ctrl?ctrl.signal:undefined});
    if(!res.ok)return null;
    return await res.json();
  }catch(e){return null;}
  finally{if(timer)clearTimeout(timer);}
}

/* ============================================================
   [5] الصلاحيات
   ============================================================ */
function isAdmin(){return currentUser&&currentUser.role==='admin';}
function canEdit(){return currentUser&&(currentUser.role==='admin'||currentUser.role==='editor');}
function canManageUsers(){return isAdmin();}
function canAccessAdmin(){return currentUser&&currentUser.role!=='player';}
function toggleLoginPass(){
  const inp=document.getElementById('loginPassword'),btn=document.getElementById('pwEyeBtn');
  if(!inp||!btn)return;
  const isPw=inp.type==='password';inp.type=isPw?'text':'password';btn.textContent=isPw?'🙈':'👁️';
}

/* ============================================================
   [6] Device Filter
   ============================================================ */
function saveDeviceFilter(){
  try{ localStorage.setItem(DEVICE_FILTER_KEY, JSON.stringify(deviceFilter)); }catch(e){}
}
function getBrowserFingerprint(){
  const parts=[
    navigator.userAgent||"", navigator.language||"", navigator.platform||"",
    `${screen.width}x${screen.height}x${screen.colorDepth}`,
    Intl.DateTimeFormat().resolvedOptions().timeZone||"",
    navigator.hardwareConcurrency||0, navigator.deviceMemory||0
  ];
  let hash=5381; const str=parts.join("|");
  for(let i=0;i<str.length;i++){ hash=((hash<<5)+hash)+str.charCodeAt(i); hash|=0; }
  return "fp_"+Math.abs(hash).toString(36);
}
function getDeviceToken(){
  let token=localStorage.getItem(DEVICE_TOKEN_KEY);
  if(!token){
    token="dev_"+crypto.getRandomValues(new Uint32Array(2)).join("");
    localStorage.setItem(DEVICE_TOKEN_KEY, token);
  }
  return token;
}
async function getClientIP(){
  try{
    if(!navigator.onLine) return "offline";
    const res=await fetch("https://api.ipify.org?format=json",{cache:"no-store"});
    const data=await res.json();
    return data.ip||"unknown";
  }catch(e){ return "unknown"; }
}
async function isDeviceAllowed(){
  if(deviceFilter.mode==="off") return true;
  const fp=getBrowserFingerprint(), token=getDeviceToken(), ip=await getClientIP();
  const list=deviceFilter.mode==="allow" ? deviceFilter.allow : deviceFilter.deny;
  const matched=list.some(entry=>{
    if(!entry) return false;
    if(entry.ip && entry.ip===ip) return true;
    if(entry.fp && entry.fp===fp) return true;
    if(entry.token && entry.token===token) return true;
    return false;
  });
  return deviceFilter.mode==="allow" ? matched : !matched;
}
async function requireDeviceAllowed(){
  if(await isDeviceAllowed()) return true;
  const ip=await getClientIP();
  document.body.innerHTML=`
    <div style="display:flex;align-items:center;justify-content:center;min-height:100vh;
                background:#0f172a;color:#f8fafc;font-family:Tahoma,sans-serif;text-align:center;padding:24px;">
      <div style="max-width:520px;border:1px solid rgba(56,189,248,.3);border-radius:20px;padding:32px;
                  background:#1e293b;box-shadow:0 20px 50px rgba(0,0,0,.5);">
        <h2 style="color:#38bdf8;margin-top:0;">🚫 الوصول مرفوض</h2>
        <p style="line-height:1.9;">هذا الجهاز غير مصرّح له بالوصول إلى التطبيق.</p>
        <p style="color:#94a3b8;font-size:13px;">تواصل مع مدير النظام لإضافة جهازك.</p>
        <hr style="border-color:rgba(56,189,248,.2);margin:18px 0;">
        <div style="font-size:12px;color:#94a3b8;text-align:right;direction:ltr;">
          <div><strong>IP:</strong> ${escapeHtml(ip)}</div>
          <div><strong>FP:</strong> ${escapeHtml(getBrowserFingerprint())}</div>
          <div><strong>Token:</strong> ${escapeHtml(getDeviceToken())}</div>
        </div>
      </div>
    </div>`;
  throw new Error("ACCESS_DENIED");
}

/* ============================================================
   [7] تطبيع الأسئلة والتحقق
   ============================================================ */
function normalizeStrictQuestion(text){
  return String(text||'').replace(/[ًٌٍَُِّْـ]/g,'').replace(/[؟?.,،!؛:()«»"'\[\]#]/g,' ').replace(/\s+/g,' ').trim().toLowerCase();
}
function strictDeduplicateQuestions(list){
  const seen=new Set();
  const sorted=[...(list||[])].sort((a,b)=>((b.source==='user'?3:0)+(b.imageUrl||b.imageCloudKey?2:0))-((a.source==='user'?3:0)+(a.imageUrl||a.imageCloudKey?2:0)));
  const clean=[];
  for(const q of sorted){
    if(!q||!q.question||!q.answer)continue;
    const key=`${q.category||'general'}::${normalizeStrictQuestion(q.question)}::${normalizeStrictQuestion(q.answer)}`;
    if(seen.has(key))continue;
    seen.add(key);clean.push(q);
  }
  return clean;
}
function validateAndNormalizeImportedQuestions(rawData){
  const list=Array.isArray(rawData)?rawData:(Array.isArray(rawData?.questions)?rawData.questions:[]);
  const valid=[];
  for(const item of list){
    if(!item||typeof item!=='object')continue;
    const question=String(item.question||'').trim(),answer=String(item.answer||'').trim();
    if(!question||!answer)continue;
    const rawOpts=Array.isArray(item.options)?item.options.map(o=>String(o).trim()).filter(Boolean):[];
    const options=Array.from(new Set([answer,...rawOpts])).slice(0,4);
    while(options.length<4)options.push(`خيار ${options.length+1}`);
    const parsedLevel=parseInt(item.level,10);
    const level=[1,2,3,4].includes(parsedLevel)?parsedLevel:2;
    const category=String(item.category||'general').trim()||'general';
    valid.push({
      id:item.id||genId('imp'),category,level,question,
      options:shuffleArr(options),answer,
      explanation:String(item.explanation||`الإجابة الصحيحة: ${answer}`).trim(),
      imageUrl:String(item.imageUrl||'').trim(),
      imageCloudKey:String(item.imageCloudKey||'').trim(),
      source:item.source==='builtin'?'builtin':'user'
    });
  }
  return strictDeduplicateQuestions(valid);
}
function collectLegacyUserQuestions(){
  const merged=[];
  for(const key of LEGACY_STORAGE_KEYS){
    try{
      const raw=JSON.parse(localStorage.getItem(key));
      if(!raw)continue;
      if(Array.isArray(raw.userQuestions))merged.push(...raw.userQuestions);
      if(Array.isArray(raw.questions))merged.push(...raw.questions.filter(q=>q&&q.source==='user'));
    }catch(e){}
  }
  return merged;
}

/* ============================================================
   [8] بنوك الأسئلة
   ============================================================ */
function generateMathTablesBank(){
  const bank=[];let id=1;
  const makeOpts=(ans)=>{
    const set=new Set([String(ans)]);
    while(set.size<4){const cand=Math.max(0,ans+randInt(-5,6));if(cand!==ans)set.add(String(cand));}
    return shuffleArr([...set]);
  };
  for(let a=1;a<=12;a++){
    for(let b=1;b<=12;b++){
      const sum=a+b;
      bank.push({id:`M_ADD_${id++}`,category:'math',level:a<=6&&b<=6?1:2,question:`ما ناتج الجمع: ${a} + ${b} ؟`,options:makeOpts(sum),answer:String(sum),explanation:`${a} + ${b} = ${sum}`,source:'math',imageUrl:'',imageCloudKey:''});
      const hi=Math.max(a,b),lo=Math.min(a,b),diff=hi-lo;
      bank.push({id:`M_SUB_${id++}`,category:'math',level:hi<=6?1:2,question:`ما ناتج الطرح: ${hi} - ${lo} ؟`,options:makeOpts(diff),answer:String(diff),explanation:`${hi} - ${lo} = ${diff}`,source:'math',imageUrl:'',imageCloudKey:''});
      const prod=a*b;
      bank.push({id:`M_MUL_${id++}`,category:'math',level:a<=6&&b<=6?2:3,question:`ما ناتج الضرب: ${a} × ${b} ؟`,options:makeOpts(prod),answer:String(prod),explanation:`${a} × ${b} = ${prod}`,source:'math',imageUrl:'',imageCloudKey:''});
      bank.push({id:`M_DIV_${id++}`,category:'math',level:b<=6?2:3,question:`ما ناتج القسمة: ${prod} ÷ ${a} ؟`,options:makeOpts(b),answer:String(b),explanation:`${prod} ÷ ${a} = ${b}`,source:'math',imageUrl:'',imageCloudKey:''});
    }
  }
  return bank;
}
function buildKnowledgeSeedQuestions(){
  const out=[];
  const names=WORLD_COUNTRIES.map(([,n])=>n);
  const capitals=WORLD_COUNTRIES.map(([, ,c])=>c);
  WORLD_COUNTRIES.forEach(([code,name,capital],i)=>{
    const level=(i%4)+1;
    out.push({id:`GEO_FLAG_${code.toUpperCase()}`,category:'geography',level,imageUrl:`flags/${code}.png`,question:'ما اسم الدولة التي ينتمي إليها هذا العلم؟',options:shuffleArr([name,...shuffleArr(names.filter(x=>x!==name)).slice(0,3)]),answer:name,explanation:`علم ${name}.`,source:'builtin',imageCloudKey:''});
    out.push({id:`GEO_CAP_${code.toUpperCase()}`,category:'geography',level,imageUrl:'',question:`ما عاصمة ${name}؟`,options:shuffleArr([capital,...shuffleArr(capitals.filter(x=>x!==capital)).slice(0,3)]),answer:capital,explanation:`عاصمة ${name} هي ${capital}.`,source:'builtin',imageCloudKey:''});
  });
  Object.entries(KNOWLEDGE_SEEDS).forEach(([cat,rows])=>{
    rows.forEach(([q,a,w,lvl,exp],i)=>{
      out.push({id:`SEED_${cat.toUpperCase()}_${i+1}`,category:cat,level:lvl,imageUrl:'',question:q,options:shuffleArr([a,...w]),answer:a,explanation:exp,source:'builtin',imageCloudKey:''});
    });
  });
  return out;
}
function buildBalancedQuestions(userQs=[]){
  const base=strictDeduplicateQuestions([...userQs,...buildKnowledgeSeedQuestions(),...generateMathTablesBank()]);
  const seen=new Set(base.map(q=>`${q.category||'general'}::${normalizeStrictQuestion(q.question)}::${normalizeStrictQuestion(q.answer)}`));
  const combined=[...base];
  const nonMathCats=Object.keys(DEFAULT_CATEGORIES).filter(c=>c!=='math'&&c!=='algebra_logic');
  const byLevel={1:0,2:0,3:0,4:0};
  combined.forEach(q=>{byLevel[q.level]=(byLevel[q.level]||0)+1;});
  let seq=1;
  for(let lvl=1;lvl<=4;lvl++){
    while(byLevel[lvl]<LEVEL_DISTRIBUTION_TARGET){
      const cat=nonMathCats[seq%nonMathCats.length];
      const seeds=KNOWLEDGE_SEEDS[cat]||KNOWLEDGE_SEEDS.general;
      const [qBase,ans,wrongs, ,exp]=seeds[seq%seeds.length];
      const qText=`[معيار ${lvl}-${seq}] ${qBase}`;
      const key=`${cat}::${normalizeStrictQuestion(qText)}::${normalizeStrictQuestion(ans)}`;
      seq++;
      if(seen.has(key))continue;
      seen.add(key);
      combined.push({id:`BAL_${lvl}_${seq}`,category:cat,level:lvl,question:qText,options:shuffleArr([ans,...wrongs]),answer:ans,explanation:exp,source:'ext',imageUrl:'',imageCloudKey:''});
      byLevel[lvl]++;
    }
  }
  return combined;
}

/* ============================================================
   [9] تحميل/حفظ البيانات
   ============================================================ */
function loadStore(){
  let saved=null;
  try{saved=JSON.parse(localStorage.getItem(STORAGE_KEY));}catch(e){}
  const currentUserQs=(saved&&Array.isArray(saved.userQuestions))?saved.userQuestions:[];
  const legacyUserQs=collectLegacyUserQuestions();
  const userQs=validateAndNormalizeImportedQuestions([...currentUserQs,...legacyUserQs]);
  let users=DEFAULT_USERS.map(u=>({...u}));
  if(saved&&Array.isArray(saved.users)&&saved.users.length){
    saved.users.forEach(u=>{if(u&&u.username){const idx=users.findIndex(x=>x.username===u.username);if(idx>=0)users[idx]=u;else users.push(u);}});
  }
  store={
    version:24,
    categories:(saved&&saved.categories)?{...DEFAULT_CATEGORIES,...saved.categories}:{...DEFAULT_CATEGORIES},
    settings:(saved&&saved.settings)?saved.settings:{maxPerRound:50},
    users,userQuestions:userQs,questions:buildBalancedQuestions(userQs)
  };
  saveStore();
}
function saveStore(){
  try{localStorage.setItem(STORAGE_KEY,JSON.stringify({version:24,categories:store.categories,settings:store.settings,users:store.users,userQuestions:store.userQuestions}));}catch(e){}
}
function rebuildRounds(){
  const qs=store.questions,N=qs.length;
  let perRound=Math.max(10,Math.min(50,store.settings.maxPerRound||50));
  if(N>perRound*60)perRound=Math.ceil(N/60);
  const roundCount=Math.max(1,Math.ceil(N/perRound));
  ROUNDS=[];
  for(let r=0;r<roundCount;r++)ROUNDS.push({index:r,questions:qs.slice(r*perRound,(r+1)*perRound)});
  if(currentRoundIdx>=ROUNDS.length)currentRoundIdx=0;
  const tc=document.getElementById('totalCount'),rc=document.getElementById('roundCount');
  if(tc)tc.textContent=N.toLocaleString('en-US');
  if(rc)rc.textContent=ROUNDS.length;
  renderRoundChips();refreshCategorySelects();
}
function renderRoundChips(){
  const grid=document.getElementById('roundsGrid');if(!grid)return;
  grid.innerHTML='';
  ROUNDS.forEach((r,idx)=>{
    const btn=document.createElement('button');
    btn.className='round-chip'+(idx===currentRoundIdx?' active':'');
    btn.innerHTML='الفقرة '+(idx+1)+'<small>'+r.questions.length+' سؤال</small>';
    btn.onclick=()=>{currentRoundIdx=idx;renderRoundChips();};
    grid.appendChild(btn);
  });
}
function refreshCategorySelects(){
  const counts={};
  store.questions.forEach(q=>{counts[q.category]=(counts[q.category]||0)+1;});
  const opts=Object.entries(store.categories).map(([k,v])=>'<option value="'+k+'">'+escapeHtml(v)+' ('+(counts[k]||0).toLocaleString('en-US')+')</option>').join('');
  ['catSelect','listCategory'].forEach(id=>{const el=document.getElementById(id);if(!el)return;const cur=el.value;el.innerHTML='<option value="all">جميع التصنيفات ('+store.questions.length.toLocaleString('en-US')+')</option>'+opts;if(cur&&[...el.options].some(o=>o.value===cur))el.value=cur;});
  ['bulkCategory','addCategory','importDefaultCat'].forEach(id=>{const el=document.getElementById(id);if(!el)return;const cur=el.value;el.innerHTML=(id==='bulkCategory'?'<option value="">-- تصنيف --</option>':'')+opts;if(cur&&[...el.options].some(o=>o.value===cur))el.value=cur;});
}

/* ============================================================
   [10] الصوت والسحابة
   ============================================================ */
function getSoundStore(){try{return JSON.parse(localStorage.getItem(SOUND_STORE_KEY))||{};}catch(e){return{};}}
function saveSoundStore(obj){try{localStorage.setItem(SOUND_STORE_KEY,JSON.stringify(obj));return true;}catch(e){toast('❌ حجم الصوت كبير على التخزين المحلي','error');return false;}}
function getSoundPrefs(){try{return JSON.parse(localStorage.getItem(SOUND_PREFS_KEY))||{answerEnabled:false,speakAfter:true};}catch(e){return{answerEnabled:false,speakAfter:true};}}
function saveSoundPrefs(p){localStorage.setItem(SOUND_PREFS_KEY,JSON.stringify(p));}
function refreshSoundTabUI(){
  const s=getSoundStore(),p=getSoundPrefs();
  const chkAns=document.getElementById('chkEnableAnswerSound'),chkSpk=document.getElementById('chkSpeakAfterCustom');
  if(chkAns)chkAns.checked=!!p.answerEnabled;if(chkSpk)chkSpk.checked=p.speakAfter!==false;
  ['perfect','incomplete','correct','wrong'].forEach(slot=>{
    const st=document.getElementById('status_'+slot),prev=document.getElementById('preview_'+slot);
    if(s[slot]&&s[slot].dataUrl){if(st)st.textContent=`الوضع الحالي: مخصص (${s[slot].name||'تسجيل'})`;if(prev){prev.src=s[slot].dataUrl;prev.style.display='block';}}
    else{if(st)st.textContent='الوضع الحالي: الافتراضي (يعمل أوفلاين)';if(prev){prev.removeAttribute('src');prev.style.display='none';}}
  });
}
async function syncSoundsToCloud(){
  if(!isOnlineReady()){toast('📴 تم الحفظ محلياً — ستتم المزامنة عند عودة الاتصال','warn');return false;}
  const ok=await cloudFetch(SOUND_CLOUD_PATH,{method:'PUT',headers:{'Content-Type':'application/json'},body:JSON.stringify({sounds:getSoundStore(),prefs:getSoundPrefs(),updatedAt:Date.now()})});
  if(ok){toast('☁️ تمت مزامنة الأصوات مع السحابة','success');return true;}
  toast('⚠️ تعذّر رفع الأصوات للسحابة؛ المحفوظ محلياً سليم','warn');return false;
}
async function fetchSoundsFromCloud(){
  const data=await cloudFetch(SOUND_CLOUD_PATH);
  if(!data||typeof data!=='object')return false;
  if(data.sounds&&typeof data.sounds==='object')saveSoundStore(data.sounds);
  if(data.prefs&&typeof data.prefs==='object')saveSoundPrefs({...getSoundPrefs(),...data.prefs});
  refreshSoundTabUI();return true;
}
async function syncSoundsFromCloudManual(){const ok=await fetchSoundsFromCloud();toast(ok?'☁️ تم تحديث الأصوات من السحابة':'📴 تعذّر الجلب — الاعتماد على النسخة المحلية',ok?'success':'warn');}
function uploadSoundSlot(slot,input){
  const f=input.files&&input.files[0];if(!f)return;const r=new FileReader();
  r.onload=async ev=>{const s=getSoundStore();s[slot]={name:f.name,dataUrl:ev.target.result};if(!saveSoundStore(s))return;refreshSoundTabUI();toast('✅ تم حفظ الصوت محلياً','success');await syncSoundsToCloud();};
  r.readAsDataURL(f);input.value='';
}
async function clearSoundSlot(slot){const s=getSoundStore();delete s[slot];saveSoundStore(s);refreshSoundTabUI();toast('تمت إزالة الصوت المخصص','success');await syncSoundsToCloud();}
function toggleRecordSlot(slot,btn){
  if(mediaRecorder&&mediaRecorder.state!=='inactive'){if(recordingSlot===slot)mediaRecorder.stop();return;}
  if(!navigator.mediaDevices||!navigator.mediaDevices.getUserMedia)return toast('❌ المتصفح لا يدعم التسجيل','error');
  navigator.mediaDevices.getUserMedia({audio:true}).then(stream=>{
    recordedChunks=[];recordingSlot=slot;recordSec=0;mediaRecorder=new MediaRecorder(stream);
    mediaRecorder.ondataavailable=e=>{if(e.data.size>0)recordedChunks.push(e.data);};
    mediaRecorder.onstop=()=>{
      stream.getTracks().forEach(t=>t.stop());if(recordTimer){clearInterval(recordTimer);recordTimer=null;}
      const blob=new Blob(recordedChunks,{type:mediaRecorder.mimeType||'audio/webm'});
      const r=new FileReader();
      r.onload=async ev=>{const s=getSoundStore();s[slot]={name:`تسجيل (${recordSec}ث)`,dataUrl:ev.target.result};if(!saveSoundStore(s))return;refreshSoundTabUI();toast('✅ تم حفظ التسجيل محلياً','success');await syncSoundsToCloud();};
      r.readAsDataURL(blob);btn.textContent='⏺ تسجيل';recordingSlot=null;
      const live=document.getElementById('recordLiveStatus');if(live)live.textContent='';
    };
    mediaRecorder.start();btn.textContent='⏹ إيقاف';
    recordTimer=setInterval(()=>{recordSec++;const live=document.getElementById('recordLiveStatus');if(live)live.innerHTML=`<span class="rec-dot"></span>جارٍ التسجيل... ${recordSec} ث`;},1000);
  }).catch(()=>toast('❌ تعذّر الوصول للميكروفون','error'));
}
function playSlotAudio(slot){const s=getSoundStore();if(!s[slot]||!s[slot].dataUrl)return null;if(activeAudioEl){activeAudioEl.pause();activeAudioEl.currentTime=0;}const a=new Audio(s[slot].dataUrl);activeAudioEl=a;a.play().catch(()=>{});return a;}

function resolveQuestionImage(q){if(q&&q.imageCloudKey&&cloudImagesCache[q.imageCloudKey])return cloudImagesCache[q.imageCloudKey].dataUrl||cloudImagesCache[q.imageCloudKey];return(q&&q.imageUrl)||'';}
async function compressImageFile(file,maxW=640,quality=0.72){
  return new Promise((resolve,reject)=>{
    const reader=new FileReader();
    reader.onload=ev=>{const img=new Image();img.onload=()=>{const scale=Math.min(1,maxW/(img.width||maxW));const canvas=document.createElement('canvas');canvas.width=Math.max(1,Math.round(img.width*scale));canvas.height=Math.max(1,Math.round(img.height*scale));canvas.getContext('2d').drawImage(img,0,0,canvas.width,canvas.height);resolve(canvas.toDataURL('image/jpeg',quality));};img.onerror=reject;img.src=ev.target.result;};
    reader.onerror=reject;reader.readAsDataURL(file);
  });
}
async function syncImageToCloud(key,dataUrl,name='image.jpg'){
  const cleanKey=String(key||('img_'+Date.now())).replace(/[.#$/\[\]]/g,'_');
  const payload={name,dataUrl,updatedAt:Date.now()};cloudImagesCache[cleanKey]=payload;currentImageCloudKey=cleanKey;
  if(!isOnlineReady())return cleanKey;
  const saved=await cloudFetch('/questionImages/'+cleanKey+'.json',{method:'PUT',headers:{'Content-Type':'application/json'},body:JSON.stringify(payload)});
  return saved?cleanKey:false;
}
async function fetchImagesFromCloud(){const data=await cloudFetch(IMAGE_CLOUD_PATH);if(data&&typeof data==='object'){cloudImagesCache={...cloudImagesCache,...data};return true;}return false;}

function getPendingAttempts(){try{return JSON.parse(localStorage.getItem(PENDING_ATTEMPTS_KEY))||[];}catch(e){return[];}}
function savePendingAttempts(arr){localStorage.setItem(PENDING_ATTEMPTS_KEY,JSON.stringify(arr));updateNetworkUI();}
function getLocalAttempts(){try{return JSON.parse(localStorage.getItem(LOCAL_ATTEMPTS_KEY))||[];}catch(e){return[];}}
function saveLocalAttempt(attemptId,attempt){
  const list=getLocalAttempts().filter(x=>x.attemptId!==attemptId);
  list.unshift({attemptId,...attempt});
  localStorage.setItem(LOCAL_ATTEMPTS_KEY,JSON.stringify(list.slice(0,200)));
}
async function flushPendingAttempts(){
  const pending=getPendingAttempts();if(!pending.length||!isOnlineReady()){updateNetworkUI();return;}
  const remaining=[];let sent=0;
  for(const item of pending){
    const ok=await cloudFetch('/attempts/'+item.attemptId+'.json',{method:'PUT',headers:{'Content-Type':'application/json'},body:JSON.stringify(item.attempt)});
    if(ok)sent++;else remaining.push(item);
  }
  savePendingAttempts(remaining);
  if(sent)toast(`☁️ تم رفع ${sent} نتيجة معلّقة للسحابة`,'success');
}

/* ============================================================
   [11] المؤقت والأسئلة
   ============================================================ */
function stopQuestionTimer(){if(questionTimer){clearInterval(questionTimer);questionTimer=null;}}
function updateTimerUI(){
  const pill=document.getElementById('timerPill'),bar=document.getElementById('timerBar');
  if(pill){pill.textContent=`⏱️ ${timeLeft} ث`;pill.classList.toggle('urgent',timeLeft<=5);}
  if(bar){bar.style.width=`${Math.max(0,(timeLeft/QUESTION_TIME_LIMIT)*100)}%`;}
}
function startQuestionTimer(){
  stopQuestionTimer();timeLeft=QUESTION_TIME_LIMIT;updateTimerUI();
  questionTimer=setInterval(()=>{timeLeft--;updateTimerUI();if(timeLeft<=0){stopQuestionTimer();handleTimeOut();}},1000);
}
function handleTimeOut(){
  if(answeredCurrent)return;answeredCurrent=true;
  const q=currentQuestions[currentQIdx];
  [...document.querySelectorAll('.option-btn')].forEach(b=>{b.disabled=true;if(b.dataset.value===q.answer)b.classList.add('correct');});
  userAnswers.push({questionId:q.id,question:q.question,chosen:'انتهى الوقت',correct:q.answer,isCorrect:false,category:q.category,level:q.level});
  wrongAnswers.push({q,chosen:'انتهى الوقت (30 ثانية)'});
  const prefs=getSoundPrefs();if(!(prefs.answerEnabled&&playSlotAudio('wrong')))playSound(false);
  const fb=document.getElementById('feedbackBox');fb.className='feedback-box show bad';
  fb.innerHTML=`⏰ <b>انتهى الوقت!</b> الإجابة الصحيحة: <b>${escapeHtml(q.answer)}</b><br>${escapeHtml(q.explanation)}`;
  document.getElementById('btnNext').disabled=false;
}

function startRound(roundIdx){
  quizStartTime=Date.now();userAnswers=[];
  const ageFilter=document.getElementById('ageSelect').value,catFilter=document.getElementById('catSelect').value;
  const size=Math.min(50,parseInt(document.getElementById('sizeSelect').value,10)||50);
  let pool=store.questions.filter(q=>(ageFilter==='all'||q.level===parseInt(ageFilter,10))&&(catFilter==='all'||q.category===catFilter));
  if(!pool.length){toast('لا توجد أسئلة مطابقة — تم عرض الكل','warn');pool=[...store.questions];}
  const selected=shuffleArr([...pool]).slice(0,Math.min(size,pool.length));
  currentQuestions=selected.map(q=>({...q,options:shuffleArr([...q.options])}));
  currentQIdx=0;score=0;wrongAnswers=[];lifes={fifty:3,hint:3};
  document.getElementById('roundBadge').textContent=roundIdx==='random'?'جولة عشوائية':'الفقرة '+(roundIdx+1);
  document.getElementById('homePanel').classList.add('hidden');document.getElementById('resultPanel').classList.add('hidden');document.getElementById('quizPanel').classList.remove('hidden');
  renderQuestion();
}

function renderQuestion(){
  const q=currentQuestions[currentQIdx];
  answeredCurrent=false;used5050=false;usedHint=false;
  document.getElementById('btnNext').disabled=true;
  const fb=document.getElementById('feedbackBox');fb.className='feedback-box';fb.textContent='';
  document.getElementById('qCounter').textContent='السؤال '+(currentQIdx+1)+' / '+currentQuestions.length;
  document.getElementById('scorePill').innerHTML='النقاط: <b>'+score+'</b>';
  document.getElementById('progressBar').style.width=Math.round((currentQIdx/currentQuestions.length)*100)+'%';
  const diffNames={1:'سهل (3-6)',2:'متوسط (7-10)',3:'صعب (11-15)',4:'متفوق (16-22)'};
  const diffCls={1:'easy',2:'medium',3:'hard',4:'expert'};
  const db=document.getElementById('diffBadge');db.textContent=diffNames[q.level]||'سهل (3-6)';db.className='badge '+(diffCls[q.level]||'easy');
  document.getElementById('catBadge').textContent=store.categories[q.category]||'عام';
  const qEl=document.getElementById('questionText');qEl.textContent=q.question;
  const existingImg=document.querySelector('.question-image');if(existingImg)existingImg.remove();
  const imgSrc=resolveQuestionImage(q);
  if(imgSrc){
    const imgDiv=document.createElement('div');imgDiv.className='question-image';
    const fbMatch=imgSrc.match(/flags\/([a-z]{2})\.png/i);
    const fbSrc=fbMatch?`https://flagcdn.com/w320/${fbMatch[1].toLowerCase()}.png`:'';
    imgDiv.innerHTML=`<img src="${escapeHtml(imgSrc)}" alt="صورة السؤال" onerror="${fbSrc?`if(!this.dataset.fb){this.dataset.fb=1;this.src='${fbSrc}';}else{this.style.display='none';}`:`this.style.display='none';`}">`;
    qEl.parentNode.insertBefore(imgDiv,qEl.nextSibling);
  }
  const grid=document.getElementById('optionsGrid');grid.innerHTML='';
  const letters=['أ','ب','ج','د'];
  q.options.forEach((opt,idx)=>{
    const btn=document.createElement('button');btn.className='option-btn';
    btn.innerHTML='<span class="num">'+letters[idx]+'</span><span>'+escapeHtml(opt)+'</span>';
    btn.dataset.value=opt;btn.onclick=()=>selectAnswer(opt,btn);grid.appendChild(btn);
  });
  document.getElementById('btn5050').disabled=lifes.fifty<=0;document.getElementById('btn5050').textContent='✂️ حذف إجابتين ('+lifes.fifty+')';
  document.getElementById('btnHint').disabled=lifes.hint<=0;document.getElementById('btnHint').textContent='💡 تلميح ('+lifes.hint+')';
  startQuestionTimer();
}

function selectAnswer(value,btnEl){
  if(answeredCurrent)return;answeredCurrent=true;stopQuestionTimer();
  const q=currentQuestions[currentQIdx],isCorrect=value===q.answer;
  [...document.querySelectorAll('.option-btn')].forEach(b=>{b.disabled=true;if(b.dataset.value===q.answer)b.classList.add('correct');});
  userAnswers.push({questionId:q.id,question:q.question,chosen:value,correct:q.answer,isCorrect,category:q.category,level:q.level});
  const fb=document.getElementById('feedbackBox'),pts=q.level>=4?20:q.level===3?15:q.level===2?10:5,prefs=getSoundPrefs();
  if(isCorrect){score+=pts;fireConfetti();if(!(prefs.answerEnabled&&playSlotAudio('correct')))playSound(true);fb.className='feedback-box show ok';fb.innerHTML='✅ <b>إجابة صحيحة!</b> +'+pts+' نقطة — '+escapeHtml(q.explanation);}
  else{btnEl.classList.add('wrong');wrongAnswers.push({q,chosen:value});if(!(prefs.answerEnabled&&playSlotAudio('wrong')))playSound(false);fb.className='feedback-box show bad';fb.innerHTML='❌ إجابة خاطئة. الصحيح: <b>'+escapeHtml(q.answer)+'</b><br>'+escapeHtml(q.explanation);}
  document.getElementById('scorePill').innerHTML='النقاط: <b>'+score+'</b>';
  document.getElementById('btnNext').disabled=false;
}

function finishRound(){
  stopQuestionTimer();
  document.getElementById('quizPanel').classList.add('hidden');document.getElementById('resultPanel').classList.remove('hidden');
  const maxScore=currentQuestions.reduce((s,q)=>s+(q.level>=4?20:q.level===3?15:q.level===2?10:5),0);
  const pct=maxScore?Math.round((score/maxScore)*100):0,allCorrect=(wrongAnswers.length===0&&pct===100);
  const stars=pct>=90?5:pct>=75?4:pct>=60?3:pct>=40?2:1;
  const finishedAt=Date.now();
  document.getElementById('resultStars').textContent='⭐'.repeat(stars)+'☆'.repeat(5-stars);
  document.getElementById('resultScore').textContent=score+' / '+maxScore+' ('+pct+'%)';
  document.getElementById('resultDateTime').textContent='📅 التاريخ والوقت: '+formatDateTime(finishedAt);
  document.getElementById('resultTitle').textContent=allCorrect?'🏆 علامة كاملة 100%!':pct>=75?'🎉 رائع!':pct>=50?'👍 جيد':'💪 حاول مرة أخرى';
  try{const best=Math.max(parseInt(localStorage.getItem('quizBest')||'0',10),score);localStorage.setItem('quizBest',best);document.getElementById('bestScore').textContent=best;}catch(e){}
  const ws=document.getElementById('wrongSection');
  ws.innerHTML=wrongAnswers.length===0?'<div class="wrong-item" style="background:#052e16;border-color:#16a34a;color:#bbf7d0;">🎯 لم تخطئ!</div>':'<h4 style="margin:0 0 8px;">📝 الأخطاء ('+wrongAnswers.length+'):</h4>'+wrongAnswers.map(w=>'<div class="wrong-item"><div><b>'+escapeHtml(w.q.question)+'</b></div><div>إجابتك: <span style="color:#fca5a5">'+escapeHtml(w.chosen)+'</span> • الصحيح: <span class="ok">'+escapeHtml(w.q.answer)+'</span></div></div>').join('');
  const playerName=currentUser?(currentUser.displayName||currentUser.username):'المتسابق',prefs=getSoundPrefs(),played=playSlotAudio(allCorrect?'perfect':'incomplete');
  if(played){if(prefs.speakAfter!==false)played.onended=()=>announceFinish(playerName,pct);}
  else if(allCorrect){playApplause(2.4);if(prefs.speakAfter!==false)setTimeout(()=>announceFinish(playerName,pct),450);}
  else{playSound(false);if(prefs.speakAfter!==false)setTimeout(()=>announceFinish(playerName,pct),350);}
  const attemptId='attempt_'+finishedAt+'_'+Math.random().toString(36).slice(2,8);
  lastAttemptRecord={
    attemptId,
    attempt:{username:currentUser?currentUser.username:'player',displayName:playerName,score,total:currentQuestions.length,maxScore,percentage:pct,startedAt:quizStartTime,finishedAt,dateTimeLabel:formatDateTime(finishedAt),roundLabel:document.getElementById('roundBadge').textContent,answers:userAnswers}
  };
  saveLocalAttempt(attemptId,lastAttemptRecord.attempt);
  uploadAttemptRecord(lastAttemptRecord.attemptId,lastAttemptRecord.attempt);
}

async function uploadAttemptRecord(attemptId,attempt){
  saveLocalAttempt(attemptId,attempt);
  const ok=await cloudFetch('/attempts/'+attemptId+'.json',{method:'PUT',headers:{'Content-Type':'application/json'},body:JSON.stringify(attempt)});
  if(ok){
    const q=getPendingAttempts().filter(x=>x.attemptId!==attemptId);
    savePendingAttempts(q);
    toast('✅ تم رفع نتيجة اللاعب مع التاريخ والوقت','success');
    return true;
  }
  const q=getPendingAttempts();
  if(!q.some(x=>x.attemptId===attemptId)){q.push({attemptId,attempt});savePendingAttempts(q);}
  toast('📴 حُفظت النتيجة محلياً وستُرفع عند عودة الاتصال','warn');
  return false;
}

function playApplause(durationSec=2.4){
  try{const ctx=audioCtx||new(window.AudioContext||window.webkitAudioContext)();audioCtx=ctx;if(ctx.state==='suspended')ctx.resume();const sr=ctx.sampleRate,len=Math.floor(sr*durationSec),buf=ctx.createBuffer(1,len,sr),data=buf.getChannelData(0);for(let c=0;c<20;c++){const center=Math.floor(Math.random()*len),width=Math.floor(sr*0.03),amp=0.2+Math.random()*0.4;for(let i=-width;i<width;i++){const idx=center+i;if(idx>=0&&idx<len)data[idx]+=(Math.random()*2-1)*Math.exp(-Math.pow(i/(width*0.45),2))*amp;}}const src=ctx.createBufferSource();src.buffer=buf;const g=ctx.createGain();g.gain.value=0.25;src.connect(g);g.connect(ctx.destination);src.start();}catch(e){}
}
function announceFinish(playerName,pct){
  try{if(!('speechSynthesis'in window))return;window.speechSynthesis.cancel();const msg=new SpeechSynthesisUtterance(`مبروك! لقد أنهى المتسابق ${playerName||'المتسابق'} السباق بنسبة ${pct} بالمائة.`);msg.lang='ar-SA';window.speechSynthesis.speak(msg);}catch(e){}
}
function playSound(ok){
  try{audioCtx=audioCtx||new(window.AudioContext||window.webkitAudioContext)();const o=audioCtx.createOscillator(),g=audioCtx.createGain();o.connect(g);g.connect(audioCtx.destination);if(ok){o.type='sine';o.frequency.setValueAtTime(523,audioCtx.currentTime);o.frequency.setValueAtTime(784,audioCtx.currentTime+0.12);}else{o.type='sawtooth';o.frequency.setValueAtTime(200,audioCtx.currentTime);o.frequency.setValueAtTime(140,audioCtx.currentTime+0.1);}g.gain.setValueAtTime(0.08,audioCtx.currentTime);g.gain.exponentialRampToValueAtTime(0.001,audioCtx.currentTime+0.3);o.start();o.stop(audioCtx.currentTime+0.31);}catch(e){}
}
const confettiCanvas=document.getElementById('confettiCanvas'),cctx=confettiCanvas.getContext('2d');
let confetti=[],confettiRunning=false;
function resizeConfetti(){confettiCanvas.width=window.innerWidth;confettiCanvas.height=window.innerHeight;}
window.addEventListener('resize',resizeConfetti);resizeConfetti();
function fireConfetti(){const colors=['#38bdf8','#22c55e','#f59e0b','#ef4444','#a855f7'];for(let i=0;i<24;i++)confetti.push({x:window.innerWidth/2+randInt(-90,90),y:window.innerHeight/2,vx:randInt(-6,6),vy:randInt(-10,-3),size:randInt(5,9),color:colors[randInt(0,colors.length-1)],life:60});if(!confettiRunning)runConfetti();}
function runConfetti(){confettiRunning=true;cctx.clearRect(0,0,confettiCanvas.width,confettiCanvas.height);confetti.forEach(p=>{p.x+=p.vx;p.y+=p.vy;p.vy+=0.25;p.life--;cctx.fillStyle=p.color;cctx.fillRect(p.x,p.y,p.size,p.size);});confetti=confetti.filter(p=>p.life>0&&p.y<confettiCanvas.height);if(confetti.length)requestAnimationFrame(runConfetti);else confettiRunning=false;}

/* ============================================================
   [12] المستخدمون والدخول
   ============================================================ */
async function fetchUsersFromCloud(){const d=await cloudFetch('/users.json');if(!d)return null;if(Array.isArray(d)&&d.length)return d;if(typeof d==='object'){const arr=Object.values(d).filter(u=>u&&u.username);if(arr.length)return arr;}return null;}
async function syncUsersToCloud(){await cloudFetch('/users.json',{method:'PUT',headers:{'Content-Type':'application/json'},body:JSON.stringify(store.users)});}
async function handleLogin(){
  const username=document.getElementById('loginUsername').value.trim(),password=document.getElementById('loginPassword').value,errEl=document.getElementById('loginError');
  if(!username||!password){errEl.textContent='⚠️ أدخل اسم المستخدم وكلمة المرور';return;}
  const cu=await fetchUsersFromCloud();if(cu&&cu.length){store.users=cu;saveStore();}
  let user=store.users.find(u=>u.username===username&&u.password===password);
  if(!user){const def=DEFAULT_USERS.find(u=>u.username===username&&u.password===password);if(def){user={...def};store.users.push(user);saveStore();}}
  if(!user){errEl.textContent='❌ اسم المستخدم أو كلمة المرور غير صحيحة';return;}
  currentUser=user;localStorage.setItem('currentUserId',user.id);errEl.textContent='';enterApp();
}
function enterApp(){
  document.body.classList.remove('not-logged-in');
  const badge=document.getElementById('userBadge'),roleInfo=ROLES[currentUser.role]||{name:currentUser.role};
  document.getElementById('userName').textContent=currentUser.displayName||currentUser.username;
  document.getElementById('userRole').textContent=roleInfo.name;
  badge.className='user-chip role-'+currentUser.role;
  document.getElementById('btnAdmin').style.display=canAccessAdmin()?'':'none';
  document.querySelectorAll('.admin-tabs button').forEach(b=>{if(['settings','users','cloud','sound','devices'].includes(b.dataset.tab))b.style.display=canManageUsers()?'':'none';});
  rebuildRounds();refreshSoundTabUI();updateNetworkUI();
  document.getElementById('bestScore').textContent=localStorage.getItem('quizBest')||'0';
  toast('👋 مرحباً '+(currentUser.displayName||currentUser.username),'success');
}
function handleLogout(){
  if(!confirm('تسجيل الخروج؟'))return;
  stopQuestionTimer();if('speechSynthesis'in window)window.speechSynthesis.cancel();
  if(activeAudioEl){activeAudioEl.pause();activeAudioEl=null;}
  currentUser=null;localStorage.removeItem('currentUserId');
  document.body.classList.add('not-logged-in');document.getElementById('adminModal').classList.remove('open');
  document.getElementById('quizPanel').classList.add('hidden');document.getElementById('resultPanel').classList.add('hidden');document.getElementById('homePanel').classList.remove('hidden');
}

/* ============================================================
   [13] إدارة الأسئلة
   ============================================================ */
function getFilteredQuestions(){
  const search=(document.getElementById('listSearch').value||'').trim().toLowerCase(),cat=document.getElementById('listCategory').value,lvl=document.getElementById('listLevel').value,src=document.getElementById('listSource').value;
  return store.questions.filter(q=>{if(cat!=='all'&&q.category!==cat)return false;if(lvl!=='all'&&q.level!==parseInt(lvl,10))return false;if(src!=='all'&&q.source!==src)return false;if(search&&!(q.question+' '+q.answer).toLowerCase().includes(search))return false;return true;});
}
function updateBulkBar(){const bar=document.getElementById('bulkBar');if(!bar)return;if(selectedIds.size>0){bar.classList.add('show');document.getElementById('selectedCount').textContent=selectedIds.size+' محدد';}else{bar.classList.remove('show');}}
function renderList(){
  const filtered=getFilteredQuestions(),total=filtered.length,maxPage=Math.max(0,Math.ceil(total/LIST_PAGE_SIZE)-1);
  if(listPage>maxPage)listPage=maxPage;if(listPage<0)listPage=0;
  const slice=filtered.slice(listPage*LIST_PAGE_SIZE,(listPage+1)*LIST_PAGE_SIZE);
  document.getElementById('listStats').textContent='عرض '+slice.length+' من '+total.toLocaleString('en-US')+' سؤال';
  document.getElementById('pageInfo').textContent='صفحة '+(listPage+1)+' / '+(maxPage+1);
  document.getElementById('pagePrev').disabled=listPage===0;document.getElementById('pageNext').disabled=listPage>=maxPage;
  const lvlNames={1:'سهل',2:'متوسط',3:'صعب',4:'متفوق'},srcNames={builtin:'أساسي',math:'رياضيات',ext:'موازنة معرفية',user:'مستخدم'};
  const list=document.getElementById('qList');
  list.innerHTML=slice.map(q=>'<div class="q-row"><input type="checkbox" class="q-check" data-id="'+q.id+'" '+(selectedIds.has(q.id)?'checked':'')+'><div><div class="q-title">'+escapeHtml(q.question)+(q.imageCloudKey?' <span style="color:#22c55e;font-size:11px;">☁️🖼️</span>':(q.imageUrl?' <span style="color:#38bdf8;font-size:11px;">🖼️</span>':''))+'</div><div class="q-meta"><span class="chip lvl-'+q.level+'">'+lvlNames[q.level]+'</span><span class="chip">'+escapeHtml(store.categories[q.category]||q.category)+'</span><span class="chip src-'+q.source+'">'+(srcNames[q.source]||q.source)+'</span><span style="color:#86efac;">✅ '+escapeHtml(q.answer)+'</span></div></div><div class="q-actions"><button class="btn-primary" onclick="openEdit(\''+q.id+'\')">✏️</button><button class="btn-danger" onclick="deleteQ(\''+q.id+'\')">🗑️</button></div></div>').join('');
  list.querySelectorAll('.q-check').forEach(cb=>{cb.onchange=()=>{if(cb.checked)selectedIds.add(cb.dataset.id);else selectedIds.delete(cb.dataset.id);updateBulkBar();};});
  updateBulkBar();
}
function renderStats(){
  const qs=store.questions,byLvl={1:0,2:0,3:0,4:0};qs.forEach(q=>byLvl[q.level]=(byLvl[q.level]||0)+1);
  document.getElementById('statsGrid').innerHTML=
    '<div class="stat-card"><div class="n">'+qs.length.toLocaleString('en-US')+'</div><div class="l">الإجمالي</div></div>'+
    '<div class="stat-card"><div class="n">'+byLvl[1].toLocaleString('en-US')+'</div><div class="l">سهل (3-6)</div></div>'+
    '<div class="stat-card"><div class="n">'+byLvl[2].toLocaleString('en-US')+'</div><div class="l">متوسط (7-10)</div></div>'+
    '<div class="stat-card"><div class="n">'+byLvl[3].toLocaleString('en-US')+'</div><div class="l">صعب (11-15)</div></div>'+
    '<div class="stat-card"><div class="n">'+byLvl[4].toLocaleString('en-US')+'</div><div class="l">متفوق (16-22)</div></div>';
  const catCounts={};qs.forEach(q=>{catCounts[q.category]=(catCounts[q.category]||0)+1;});
  const cg=document.getElementById('catStatsGrid');if(cg)cg.innerHTML=Object.entries(store.categories).map(([k,v])=>'<div class="cat-stat"><span class="cn">'+escapeHtml(v)+'</span><span class="cc">'+(catCounts[k]||0).toLocaleString('en-US')+'</span></div>').join('');
}
function clearAddForm(){editingId=null;currentImageCloudKey='';document.getElementById('addTabTitle').textContent='➕ إضافة سؤال جديد';['addQuestion','addAnswer','addWrong1','addWrong2','addWrong3','addExplanation','addImageUrl'].forEach(id=>{const e=document.getElementById(id);if(e)e.value='';});document.getElementById('imageCloudStatus').textContent='';document.getElementById('addLevel').value='1';updateImagePreview();document.getElementById('btnCancelEdit').classList.add('hidden');document.getElementById('btnSaveAndNew').classList.remove('hidden');document.getElementById('btnSaveQuestion').textContent='💾 حفظ السؤال';}
function updateImagePreview(){const url=(document.getElementById('addImageUrl')?.value||'').trim();const prev=document.getElementById('imagePreview');if(!prev)return;prev.innerHTML=url?'<img src="'+escapeHtml(url)+'" alt="معاينة" onerror="this.style.display=\'none\'">':'';}
function saveQuestion(andNew){
  if(!canEdit())return toast('غير مصرح','error');
  const q=document.getElementById('addQuestion').value.trim(),a=document.getElementById('addAnswer').value.trim();
  const w=[document.getElementById('addWrong1').value.trim(),document.getElementById('addWrong2').value.trim(),document.getElementById('addWrong3').value.trim()].filter(Boolean);
  if(!q||!a||w.length<3)return toast('أكمل السؤال والإجابة و3 خيارات خاطئة','error');
  const lvl=parseInt(document.getElementById('addLevel').value,10),cat=document.getElementById('addCategory').value,exp=document.getElementById('addExplanation').value.trim()||('الإجابة: '+a),img=document.getElementById('addImageUrl').value.trim();
  if(editingId){const target=store.questions.find(x=>x.id===editingId);if(target){target.question=q;target.answer=a;target.options=[a,...w];target.level=lvl;target.category=cat;target.explanation=exp;target.imageUrl=img;target.imageCloudKey=currentImageCloudKey||target.imageCloudKey||'';const uTarget=store.userQuestions.find(x=>x.id===editingId);if(uTarget)Object.assign(uTarget,target);}}
  else{const newQ={id:genId('u'),question:q,answer:a,options:[a,...w],level:lvl,category:cat,explanation:exp,source:'user',imageUrl:img,imageCloudKey:currentImageCloudKey||''};store.userQuestions.push(newQ);store.questions.push(newQ);}
  store.userQuestions=strictDeduplicateQuestions(store.userQuestions);store.questions=buildBalancedQuestions(store.userQuestions);
  saveStore();rebuildRounds();renderList();renderStats();toast('✅ تم الحفظ بدون تكرار','success');
  if(andNew&&!editingId){clearAddForm();document.getElementById('addQuestion').focus();}else{clearAddForm();switchTab('list');}
}
function openEdit(id){if(!canEdit())return toast('غير مصرح','error');const q=store.questions.find(x=>x.id===id);if(!q)return;editingId=id;currentImageCloudKey=q.imageCloudKey||'';const wrongs=q.options.filter(o=>o!==q.answer);while(wrongs.length<3)wrongs.push('');document.getElementById('addTabTitle').textContent='✏️ تعديل السؤال';document.getElementById('addQuestion').value=q.question;document.getElementById('addAnswer').value=q.answer;document.getElementById('addWrong1').value=wrongs[0]||'';document.getElementById('addWrong2').value=wrongs[1]||'';document.getElementById('addWrong3').value=wrongs[2]||'';document.getElementById('addLevel').value=q.level;document.getElementById('addCategory').value=q.category;document.getElementById('addExplanation').value=q.explanation||'';document.getElementById('addImageUrl').value=resolveQuestionImage(q);updateImagePreview();document.getElementById('btnCancelEdit').classList.remove('hidden');document.getElementById('btnSaveAndNew').classList.add('hidden');document.getElementById('btnSaveQuestion').textContent='💾 حفظ التعديلات';switchTab('add');}
function deleteQ(id){if(!canEdit())return toast('غير مصرح','error');store.questions=store.questions.filter(x=>x.id!==id);store.userQuestions=store.userQuestions.filter(x=>x.id!==id);selectedIds.delete(id);saveStore();rebuildRounds();renderList();renderStats();toast('تم الحذف','success');}

/* ============================================================
   [14] التصنيفات والمستخدمون
   ============================================================ */
function renderCategoriesList(){
  const box=document.getElementById('categoriesList');if(!box)return;
  box.innerHTML=Object.entries(store.categories).map(([k,v])=>{
    const isCore=(k==='general');
    return '<div class="cat-item"><span><b>'+escapeHtml(v)+'</b> <code>'+escapeHtml(k)+'</code></span><div class="btn-row" style="gap:6px;"><button class="btn-primary" style="padding:6px 10px;font-size:12px;" onclick="editCategory(\''+k+'\')">✏️ تعديل</button><button class="btn-danger" style="padding:6px 10px;font-size:12px;" onclick="deleteCategory(\''+k+'\')" '+(isCore?'disabled':'')+'>🗑️ حذف</button></div></div>';
  }).join('');
}
function editCategory(key){
  if(!canManageUsers())return toast('غير مصرح','error');
  const current=store.categories[key];if(!current)return;
  const next=(prompt('تعديل اسم التصنيف:',current)||'').trim();
  if(!next)return;
  store.categories[key]=next;
  saveStore();refreshCategorySelects();renderCategoriesList();renderStats();renderList();
  toast('✅ تم تعديل التصنيف','success');
}
function deleteCategory(key){
  if(!canManageUsers())return toast('غير مصرح','error');
  if(key==='general')return toast('لا يمكن حذف التصنيف العام','warn');
  if(!confirm('حذف التصنيف ونقل أسئلته إلى «معلومات عامة»؟'))return;
  store.questions.forEach(q=>{if(q.category===key)q.category='general';});
  store.userQuestions.forEach(q=>{if(q.category===key)q.category='general';});
  delete store.categories[key];
  saveStore();refreshCategorySelects();renderCategoriesList();renderStats();renderList();
  toast('🗑️ تم حذف التصنيف','success');
}

function renderUsers(){if(!canManageUsers())return;const list=document.getElementById('usersList');if(!list)return;list.innerHTML=store.users.map(u=>{const roleInfo=ROLES[u.role]||{name:u.role},isSelf=currentUser&&u.id===currentUser.id,isLastAdmin=u.role==='admin'&&store.users.filter(x=>x.role==='admin').length<=1;return'<div class="user-item"><div><div style="font-weight:bold;font-size:14px;">'+escapeHtml(u.displayName||u.username)+'<span class="role-badge '+u.role+'">'+roleInfo.name+'</span>'+(isSelf?'<span style="color:#38bdf8;font-size:11px;">(أنت)</span>':'')+'</div><div style="color:var(--muted);font-size:12px;">اسم المستخدم: <code>'+escapeHtml(u.username)+'</code></div></div><div class="btn-row" style="gap:6px;"><button class="btn-primary" style="padding:6px 10px;font-size:12px;" onclick="editUser(\''+u.id+'\')">✏️ تعديل</button><button class="btn-danger" style="padding:6px 10px;font-size:12px;" onclick="deleteUser(\''+u.id+'\')" '+(isLastAdmin?'disabled':'')+'>🗑️ حذف</button></div></div>';}).join('');}
function addUser(){if(!canManageUsers())return toast('غير مصرح','error');const un=(prompt('اسم المستخدم:')||'').trim();if(!un)return;if(store.users.some(u=>u.username.toLowerCase()===un.toLowerCase()))return toast('❌ موجود مسبقاً','error');const dn=(prompt('الاسم المعروض:',un)||un).trim(),pw=prompt('كلمة المرور:');if(!pw||!pw.trim())return toast('مطلوبة','error');const rlRaw=(prompt('الدور (admin / editor / player):','player')||'player').trim().toLowerCase();const role=['admin','editor','player'].includes(rlRaw)?rlRaw:'player';store.users.push({id:genId('u'),username:un,password:pw.trim(),displayName:dn,role});saveStore();syncUsersToCloud();renderUsers();toast('✅ تمت الإضافة','success');}
function editUser(id){if(!canManageUsers())return toast('غير مصرح','error');const u=store.users.find(x=>x.id===id);if(!u)return;const dn=prompt('الاسم المعروض:',u.displayName||u.username);if(dn===null)return;const roleRaw=prompt('الصلاحية (admin / editor / player):',u.role);if(roleRaw===null)return;const role=roleRaw.trim().toLowerCase();if(!['admin','editor','player'].includes(role))return toast('غير صحيحة','error');const pw=prompt('كلمة مرور جديدة (اختياري):','');u.displayName=dn.trim()||u.username;u.role=role;if(pw&&pw.trim())u.password=pw.trim();saveStore();syncUsersToCloud();renderUsers();toast('✅ تم التحديث','success');}
function deleteUser(id){if(!canManageUsers())return toast('غير مصرح','error');const u=store.users.find(x=>x.id===id);if(!u)return;if(u.role==='admin'&&store.users.filter(x=>x.role==='admin').length<=1)return toast('لا يمكن حذف آخر مدير','error');if(!confirm('حذف المستخدم؟'))return;store.users=store.users.filter(x=>x.id!==id);saveStore();syncUsersToCloud();renderUsers();toast('🗑️ تم الحذف','success');}
window.editUser=editUser;window.deleteUser=deleteUser;window.openEdit=openEdit;window.deleteQ=deleteQ;
window.editCategory=editCategory;window.deleteCategory=deleteCategory;
window.uploadSoundSlot=uploadSoundSlot;window.clearSoundSlot=clearSoundSlot;window.toggleRecordSlot=toggleRecordSlot;window.syncSoundsFromCloudManual=syncSoundsFromCloudManual;
window.uploadAttemptRecord=uploadAttemptRecord;

/* ============================================================
   [15] تبويب الأجهزة
   ============================================================ */
function renderCurrentDeviceSummary(){
  const box=document.getElementById('currentDeviceSummary');
  if(!box) return;
  getClientIP().then(ip=>{
    const fp=getBrowserFingerprint(), token=getDeviceToken();
    box.innerHTML=`
      <div class="box"><b>IP</b><span>${escapeHtml(ip)}</span></div>
      <div class="box"><b>Fingerprint</b><span>${escapeHtml(fp)}</span></div>
      <div class="box"><b>Device Token</b><span>${escapeHtml(token)}</span></div>
      <div class="box"><b>الوضع الحالي</b><span>${escapeHtml(deviceFilter.mode)}</span></div>
    `;
  });
}
function copyCurrentDeviceInfo(){
  getClientIP().then(ip=>{
    const fp=getBrowserFingerprint(), token=getDeviceToken();
    const text=`IP: ${ip}\nFP: ${fp}\nToken: ${token}`;
    navigator.clipboard.writeText(text).then(()=>toast("📋 تم نسخ بيانات الجهاز"));
  });
}
async function addDeviceEntry(){
  const val=document.getElementById("dfNewValue").value.trim();
  const type=document.getElementById("dfNewType").value;
  if(!val) return toast("أدخل قيمة أولاً");
  let entry={};
  if(type==="ip") entry.ip=val;
  else if(type==="fp") entry.fp=val;
  else if(type==="token") entry.token=val;
  else entry={ ip:val };
  const list=deviceFilter.mode==="deny" ? deviceFilter.deny : deviceFilter.allow;
  list.push(entry);
  saveDeviceFilter();
  document.getElementById("dfNewValue").value="";
  renderDevicesList();
  toast("✅ تمت الإضافة");
}
async function addCurrentDevice(){
  const entry={ ip:await getClientIP(), fp:getBrowserFingerprint(), token:getDeviceToken(), addedAt:Date.now() };
  const list=deviceFilter.mode==="deny" ? deviceFilter.deny : deviceFilter.allow;
  list.push(entry);
  saveDeviceFilter();
  renderDevicesList();
  toast("✅ تمت إضافة الجهاز الحالي");
}
function renderDevicesList(){
  const container=document.getElementById("dfList");
  if(!container) return;
  const modeSel=document.getElementById("dfMode");
  if(modeSel) modeSel.value=deviceFilter.mode;
  const list=deviceFilter.mode==="deny" ? deviceFilter.deny : deviceFilter.allow;
  if(!list.length){
    container.innerHTML='<div class="help-text">لا توجد أجهزة مسجّلة.</div>';
    return;
  }
  container.innerHTML=list.map((e,i)=>`
    <div class="list-item" style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;background:var(--card2);border:1px solid var(--border);padding:10px 12px;border-radius:10px;margin-bottom:8px;font-size:12px;">
      <div style="font-size:11px;direction:ltr;text-align:left;">
        ${e.ip?`<div><strong>IP:</strong> ${escapeHtml(e.ip)}</div>`:""}
        ${e.fp?`<div><strong>FP:</strong> ${escapeHtml(e.fp)}</div>`:""}
        ${e.token?`<div><strong>Token:</strong> ${escapeHtml(e.token)}</div>`:""}
        ${e.addedAt?`<div style="color:var(--muted);"><strong>Added:</strong> ${new Date(e.addedAt).toLocaleString("ar")}</div>`:""}
      </div>
      <button class="btn-danger" style="padding:6px 12px;font-size:12px;" data-idx="${i}">🗑️ حذف</button>
    </div>`).join("");
  container.querySelectorAll("button[data-idx]").forEach(btn=>{
    btn.addEventListener("click",()=>{
      list.splice(parseInt(btn.dataset.idx,10),1);
      saveDeviceFilter(); renderDevicesList();
    });
  });
}

/* ============================================================
   [16] نتائج السحابة
   ============================================================ */
async function loadCloudResults(){
  const status=document.getElementById('cloudStatus'),list=document.getElementById('cloudList');
  status.textContent='⏳ جارٍ التحميل...';
  const d=await cloudFetch('/attempts.json');
  let arr=getLocalAttempts();
  if(d&&typeof d==='object'){
    const cloudArr=Object.entries(d).map(([attemptId,v])=>({attemptId,...v}));
    const map=new Map();
    [...cloudArr,...arr].forEach(x=>map.set(x.attemptId||(x.finishedAt+'_'+x.username),x));
    arr=[...map.values()].sort((a,b)=>(b.finishedAt||0)-(a.finishedAt||0));
    status.textContent='✅ تم تحميل '+arr.length+' محاولة (سحابة + محلي)';
  }else{status.textContent='📴 وضع أوفلاين — عرض '+arr.length+' محاولة محفوظة محلياً';}
  const pendingIds=new Set(getPendingAttempts().map(x=>x.attemptId));
  list.innerHTML=arr.map(a=>{
    const dt=a.dateTimeLabel||formatDateTime(a.finishedAt);
    const isPending=pendingIds.has(a.attemptId);
    const encoded=encodeURIComponent(JSON.stringify(a));
    return '<div class="attempt-item"><div><b>👤 '+escapeHtml(a.displayName||a.username)+'</b> — '+a.score+'/'+(a.maxScore||0)+' ('+a.percentage+'%)<div class="help-text">📅 '+escapeHtml(dt)+' • '+(isPending?'⏳ بانتظار الرفع':'☁️ مرفوعة')+'</div></div><button class="btn-warning" style="padding:6px 12px;font-size:12px;" onclick="uploadAttemptRecord(\''+escapeHtml(a.attemptId)+'\',JSON.parse(decodeURIComponent(\''+encoded+'\')))">☁️ رفع النتيجة للاعب</button></div>';
  }).join('');
}

function downloadFile(filename,content,mime){const blob=new Blob([content],{type:mime}),url=URL.createObjectURL(blob),a=document.createElement('a');a.href=url;a.download=filename;document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(url),1000);}
async function openAdmin(){
  document.getElementById('adminModal').classList.add('open');
  renderList();renderStats();
  await fetchSoundsFromCloud();refreshSoundTabUI();
  if(canManageUsers()){
    renderCategoriesList();renderUsers();
    renderCurrentDeviceSummary();renderDevicesList();
    const sm=document.getElementById('setMaxPerRound');
    if(sm) sm.value=store.settings.maxPerRound||50;
  }
}
function closeAdmin(){document.getElementById('adminModal').classList.remove('open');}
async function switchTab(name){
  document.querySelectorAll('.admin-tabs button[data-tab]').forEach(b=>b.classList.toggle('active',b.dataset.tab===name));
  document.querySelectorAll('.tab-pane').forEach(p=>p.classList.toggle('active',p.id==='tab-'+name));
  if(name==='list'){renderList();renderStats();}
  if(name==='sound'){await fetchSoundsFromCloud();refreshSoundTabUI();}
  if(name==='cloud'&&canManageUsers())loadCloudResults();
  if(name==='devices'&&canManageUsers()){renderCurrentDeviceSummary();renderDevicesList();}
}

/* ============================================================
   [17] ربط الأحداث
   ============================================================ */
document.getElementById('chkEnableAnswerSound').onchange=async e=>{const p=getSoundPrefs();p.answerEnabled=e.target.checked;saveSoundPrefs(p);await syncSoundsToCloud();};
document.getElementById('chkSpeakAfterCustom').onchange=async e=>{const p=getSoundPrefs();p.speakAfter=e.target.checked;saveSoundPrefs(p);await syncSoundsToCloud();};
document.getElementById('btnSyncNow').onclick=async()=>{updateNetworkUI();await flushPendingAttempts();await fetchSoundsFromCloud();await fetchImagesFromCloud();toast('🔄 تمت محاولة المزامنة','success');};
document.getElementById('btnLogin').onclick=handleLogin;
document.getElementById('loginPassword').addEventListener('keypress',e=>{if(e.key==='Enter')handleLogin();});
document.getElementById('btnLogout').onclick=handleLogout;
document.getElementById('btnAdmin').onclick=openAdmin;
document.getElementById('btnCloseAdmin').onclick=closeAdmin;
document.querySelectorAll('.admin-tabs button[data-tab]').forEach(b=>b.onclick=()=>switchTab(b.dataset.tab));
document.getElementById('listSearch').oninput=()=>{listPage=0;renderList();};
document.getElementById('listCategory').onchange=()=>{listPage=0;renderList();};
document.getElementById('listLevel').onchange=()=>{listPage=0;renderList();};
document.getElementById('listSource').onchange=()=>{listPage=0;renderList();};
document.getElementById('pagePrev').onclick=()=>{if(listPage>0){listPage--;renderList();}};
document.getElementById('pageNext').onclick=()=>{listPage++;renderList();};
document.getElementById('btnPurgeDuplicates').onclick=()=>{if(!canEdit())return toast('غير مصرح','error');store.userQuestions=strictDeduplicateQuestions(store.userQuestions);store.questions=buildBalancedQuestions(store.userQuestions);saveStore();rebuildRounds();renderList();renderStats();toast('🧹 تم تنظيف المكررات','success');};
document.getElementById('bulkDelete').onclick=()=>{if(!canEdit()||!selectedIds.size)return;if(!confirm('حذف '+selectedIds.size+' سؤالاً؟'))return;store.questions=store.questions.filter(q=>!selectedIds.has(q.id));store.userQuestions=store.userQuestions.filter(q=>!selectedIds.has(q.id));selectedIds.clear();saveStore();rebuildRounds();renderList();renderStats();toast('🗑️ تم الحذف','success');};
document.getElementById('bulkApplyCategory').onclick=()=>{if(!canEdit()||!selectedIds.size)return;const cat=document.getElementById('bulkCategory').value;if(!cat)return;store.questions.forEach(q=>{if(selectedIds.has(q.id))q.category=cat;});store.questions=strictDeduplicateQuestions(store.questions);saveStore();rebuildRounds();renderList();renderStats();toast('📁 تم التحديث','success');};
document.getElementById('bulkApplyLevel').onclick=()=>{if(!canEdit()||!selectedIds.size)return;const lvl=document.getElementById('bulkLevel').value;if(!lvl)return;store.questions.forEach(q=>{if(selectedIds.has(q.id))q.level=parseInt(lvl,10);});saveStore();rebuildRounds();renderList();renderStats();toast('⬆ تم التحديث','success');};
document.getElementById('bulkClear').onclick=()=>{selectedIds.clear();renderList();};
document.getElementById('btnSaveQuestion').onclick=()=>saveQuestion(false);
document.getElementById('btnSaveAndNew').onclick=()=>saveQuestion(true);
document.getElementById('btnCancelEdit').onclick=()=>{clearAddForm();switchTab('list');};
document.getElementById('btnNewCategory').onclick=()=>{if(!canEdit())return toast('غير مصرح','error');const name=prompt('اسم التصنيف:');if(!name||!name.trim())return;const key='cat_'+Date.now().toString(36);store.categories[key]=name.trim();saveStore();refreshCategorySelects();renderCategoriesList();document.getElementById('addCategory').value=key;toast('✅ تمت الإضافة','success');};
document.getElementById('addImageUrl').addEventListener('input',updateImagePreview);
document.getElementById('btnPreviewImg').onclick=updateImagePreview;
document.getElementById('addImageFile').addEventListener('change',async e=>{const f=e.target.files[0];if(!f)return;try{const compressed=await compressImageFile(f,640,0.72);document.getElementById('addImageUrl').value=compressed;updateImagePreview();const savedKey=await syncImageToCloud('img_'+(editingId||genId('q')),compressed,f.name);if(savedKey){document.getElementById('imageCloudStatus').textContent=isOnlineReady()?`☁️ تم رفع ومزامنة الصورة (${savedKey})`:`📴 حُفظت الصورة محلياً (${savedKey})`;toast('✅ تم تجهيز الصورة','success');}}catch(err){toast('❌ تعذّر معالجة الصورة','error');}e.target.value='';});
document.getElementById('btnUploadImgCloud').onclick=async()=>{const url=(document.getElementById('addImageUrl').value||'').trim();if(!url)return toast('أدخل رابط الصورة أو ارفعها أولاً','warn');const key='img_'+Date.now().toString(36);const res=await syncImageToCloud(key,url,'uploaded');document.getElementById('imageCloudStatus').textContent=res?`☁️ المفتاح: ${key}`:'📴 تعذّر الرفع السحابي';};
document.getElementById('btnClearImage').onclick=()=>{document.getElementById('addImageUrl').value='';currentImageCloudKey='';document.getElementById('imageCloudStatus').textContent='';updateImagePreview();};
document.getElementById('btnImportText').onclick=()=>{if(!canEdit())return toast('غير مصرح','error');const txt=document.getElementById('importText').value.trim();if(!txt)return toast('الصق الأسئلة أولاً','warn');const defCat=document.getElementById('importDefaultCat').value,defLvl=parseInt(document.getElementById('importDefaultLvl').value,10);const raw=txt.split('\n').map(l=>l.trim()).filter(Boolean).map(line=>{const p=line.split('|');if(p.length<3)return null;const q=p[0].trim(),a=p[1].trim(),w=(p[2]||'').split(',').map(s=>s.trim()).filter(Boolean);if(!q||!a||w.length<3)return null;return{id:genId('u'),question:q,answer:a,options:[a,...w.slice(0,3)],level:p[3]?Math.min(4,Math.max(1,parseInt(p[3],10)||defLvl)):defLvl,category:defCat,explanation:(p[4]||'').trim()||('الإجابة: '+a),source:'user',imageUrl:'',imageCloudKey:''};}).filter(Boolean);const clean=validateAndNormalizeImportedQuestions(raw);if(clean.length){store.userQuestions=strictDeduplicateQuestions([...store.userQuestions,...clean]);store.questions=buildBalancedQuestions(store.userQuestions);saveStore();rebuildRounds();renderList();renderStats();document.getElementById('importText').value='';toast('✅ تم استيراد '+clean.length+' سؤالاً','success');}else toast('❌ لم يُعثر على أسئلة صالحة','error');};
document.getElementById('btnExportJSON').onclick=()=>{if(!canEdit())return toast('غير مصرح','error');downloadFile('quiz-backup-'+Date.now()+'.json',JSON.stringify({categories:store.categories,users:store.users,questions:store.userQuestions},null,2),'application/json');toast('📤 تم تصدير JSON','success');};
document.getElementById('btnExportCSV').onclick=()=>{if(!canEdit())return toast('غير مصرح','error');const qs=getFilteredQuestions(),lines=['question,answer,level,category',...qs.map(q=>'"'+String(q.question).replace(/"/g,'""')+'","'+String(q.answer).replace(/"/g,'""')+'",'+q.level+','+q.category)];downloadFile('quiz-'+Date.now()+'.csv','\uFEFF'+lines.join('\n'),'text/csv;charset=utf-8');toast('📤 تم تصدير CSV','success');};
document.getElementById('btnAddCategory').onclick=()=>{if(!canManageUsers())return toast('غير مصرح','error');const name=prompt('اسم التصنيف:');if(!name||!name.trim())return;store.categories['cat_'+Date.now().toString(36)]=name.trim();saveStore();refreshCategorySelects();renderCategoriesList();renderStats();toast('✅ تمت الإضافة','success');};
document.getElementById('btnSaveGeneral').onclick=()=>{if(!canManageUsers())return toast('غير مصرح','error');store.settings.maxPerRound=Math.max(10,Math.min(50,parseInt(document.getElementById('setMaxPerRound').value,10)||50));saveStore();rebuildRounds();toast('💾 تم الحفظ','success');};
document.getElementById('btnResetAll').onclick=()=>{
  if(!canManageUsers())return toast('غير مصرح','error');
  if(!confirm('سيتم حفظ نسخة احتياطية من أسئلتك ثم إعادة الإعدادات والتصنيفات للافتراضي. متابعة؟'))return;
  downloadFile('quiz-rescue-'+Date.now()+'.json',JSON.stringify({categories:store.categories,users:store.users,questions:store.userQuestions},null,2),'application/json');
  const preservedUsers=[...store.userQuestions];
  localStorage.removeItem(STORAGE_KEY);
  loadStore();
  store.userQuestions=strictDeduplicateQuestions([...store.userQuestions,...preservedUsers]);
  store.questions=buildBalancedQuestions(store.userQuestions);
  saveStore();rebuildRounds();renderList();renderStats();renderUsers();renderCategoriesList();
  toast('🔄 تمت إعادة التعيين مع حفظ الأسئلة السابقة','success');
};
document.getElementById('btnAddUser').onclick=addUser;
document.getElementById('btnCloudRefresh').onclick=loadCloudResults;
document.getElementById('btnStartSelected').onclick=()=>startRound(currentRoundIdx);
document.getElementById('btnRandomRound').onclick=()=>startRound('random');
document.getElementById('btnNext').onclick=()=>{if(currentQIdx+1<currentQuestions.length){currentQIdx++;renderQuestion();}else finishRound();};
document.getElementById('btn5050').onclick=()=>{if(used5050||answeredCurrent||lifes.fifty<=0)return;used5050=true;lifes.fifty--;const q=currentQuestions[currentQIdx];shuffleArr([...document.querySelectorAll('.option-btn')].filter(b=>b.dataset.value!==q.answer)).slice(0,2).forEach(b=>b.classList.add('dimmed'));document.getElementById('btn5050').disabled=true;document.getElementById('btn5050').textContent='✂️ حذف إجابتين ('+lifes.fifty+')';};
document.getElementById('btnHint').onclick=()=>{if(usedHint||answeredCurrent||lifes.hint<=0)return;usedHint=true;lifes.hint--;const fb=document.getElementById('feedbackBox');fb.className='feedback-box show';fb.style.background='#1e293b';fb.style.border='1px solid #38bdf8';fb.style.color='#e0f2fe';fb.innerHTML='💡 <b>تلميح:</b> '+escapeHtml(currentQuestions[currentQIdx].explanation);document.getElementById('btnHint').disabled=true;document.getElementById('btnHint').textContent='💡 تلميح ('+lifes.hint+')';};
document.getElementById('btnQuit').onclick=()=>{if(confirm('إنهاء الفقرة؟'))finishRound();};
document.getElementById('btnRetrySame').onclick=()=>startRound(currentRoundIdx);
document.getElementById('btnNextRound').onclick=()=>{currentRoundIdx=(currentRoundIdx+1)%ROUNDS.length;renderRoundChips();startRound(currentRoundIdx);};
document.getElementById('btnBackHome').onclick=()=>{stopQuestionTimer();document.getElementById('resultPanel').classList.add('hidden');document.getElementById('homePanel').classList.remove('hidden');};
document.getElementById('btnResend').onclick=()=>{
  if(!lastAttemptRecord)return toast('لا توجد نتيجة حديثة للرفع','warn');
  uploadAttemptRecord(lastAttemptRecord.attemptId,lastAttemptRecord.attempt);
};

/* Device filter events */
document.getElementById('dfCopyCurrentBtn')?.addEventListener('click', copyCurrentDeviceInfo);
document.getElementById('dfAddBtn')?.addEventListener('click', addDeviceEntry);
document.getElementById('dfAddCurrentBtn')?.addEventListener('click', addCurrentDevice);
document.getElementById('dfSaveBtn')?.addEventListener('click', ()=>{
  saveDeviceFilter();
  document.getElementById('dfStatus').textContent="✅ تم الحفظ";
  setTimeout(()=>{const el=document.getElementById('dfStatus');if(el)el.textContent='';},2000);
});
document.getElementById('dfMode')?.addEventListener('change', e=>{
  deviceFilter.mode=e.target.value;
  renderDevicesList();
});

document.getElementById('adminImportJSON').addEventListener('change',e=>{
  const f=e.target.files[0];if(!f)return;const r=new FileReader();
  r.onload=ev=>{
    try{
      const data=JSON.parse(ev.target.result);
      if(Array.isArray(data.users)&&data.users.length){data.users.forEach(u=>{if(u&&u.username){const idx=store.users.findIndex(x=>x.username===u.username);if(idx>=0)store.users[idx]=u;else store.users.push(u);}});}
      if(data.categories)Object.assign(store.categories,data.categories);
      const importedClean=validateAndNormalizeImportedQuestions(data);
      if(importedClean.length){store.userQuestions=strictDeduplicateQuestions([...store.userQuestions,...importedClean]);store.questions=buildBalancedQuestions(store.userQuestions);}
      saveStore();rebuildRounds();renderList();renderStats();if(canManageUsers())renderUsers();
      toast('✅ تم تحميل ملف البيانات بدون تكرار','success');
    }catch(err){toast('❌ ملف JSON غير صالح','error');}
  };
  r.readAsText(f);e.target.value='';
});

window.addEventListener('online',async()=>{updateNetworkUI();await flushPendingAttempts();await fetchSoundsFromCloud();});
window.addEventListener('offline',updateNetworkUI);

/* ============================================================
   [18] نقطة الدخول
   ============================================================ */
(async function initApp(){
  /* 1) فحص فلترة الأجهزة */
  try{
    await requireDeviceAllowed();
  }catch(e){
    return; // تم استبدال الصفحة بشاشة الحظر
  }

  /* 2) تحميل الإعدادات */
  try{
    const df=JSON.parse(localStorage.getItem(DEVICE_FILTER_KEY)||"null");
    if(df && typeof df==="object") deviceFilter={...deviceFilter, ...df};
  }catch(e){}
  try{
    const saved=JSON.parse(localStorage.getItem(STORAGE_KEY)||"null");
    if(saved && saved.version) loadStore();
  }catch(e){ loadStore(); }

  /* 3) تحديث الواجهة */
  refreshSoundTabUI();
  updateNetworkUI();

  /* 4) جلب من السحابة */
  const cu=await fetchUsersFromCloud();
  if(cu&&cu.length){store.users=cu;saveStore();}
  await Promise.all([flushPendingAttempts(),fetchSoundsFromCloud(),fetchImagesFromCloud()]);

  /* 5) استعادة الجلسة */
  const uid=localStorage.getItem('currentUserId'),found=uid?store.users.find(u=>u.id===uid):null;
  if(found){currentUser=found;enterApp();}
  else{document.body.classList.add('not-logged-in');}
})();
</script>
</body>
</html>
