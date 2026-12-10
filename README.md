можно запустить через https://www.online-compiler.com/ru/editor/html
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Подземелье Меча — Бесконечное Подземелье</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; user-select:none; -webkit-user-select:none; -webkit-tap-highlight-color:transparent; }
  html,body { width:100%; height:100%; overflow:hidden; background:#000; font-family:'Courier New',monospace; touch-action:none; }

  #rotate-hint {
    position:fixed; inset:0; background:#0a0a10; z-index:999;
    display:none; flex-direction:column; justify-content:center; align-items:center;
    color:#fa0; font-size:20px; text-align:center; padding:30px;
  }
  #rotate-hint .icon { font-size:60px; margin-bottom:20px; }
  @media (orientation: portrait) { #rotate-hint { display:flex; } }

  #game { width:100vw; height:100vh; position:relative; overflow:hidden; background:#0d0d12; }
  canvas { display:block; width:100%; height:100%; touch-action:none; }

  #loading-screen {
    position:absolute; inset:0; z-index:200; background:radial-gradient(circle at 50% 40%,#1a1a2e,#050508);
    display:flex; flex-direction:column; align-items:center; justify-content:center;
  }
  #loading-screen .title {
    color:#fa0; font-size:clamp(24px,5vw,44px); text-shadow:0 0 30px #f80,0 0 60px #f40;
    letter-spacing:3px; margin-bottom:30px;
  }
  .loadbar { width:min(70vw,320px); height:20px; background:#222; border:2px solid #555; border-radius:10px; overflow:hidden; }
  .loadfill { height:100%; width:0%; background:linear-gradient(90deg,#f80,#fa0,#ff0); transition:width .15s; }
  #loadtext { color:#9a9; margin-top:12px; font-size:14px; }

  .ui {
    position:absolute; top:0; left:0; width:100%; padding:6px;
    pointer-events:none; font-size:12px;
    display:flex; justify-content:space-between; align-items:flex-start;
    z-index:20;
  }
  #hud-left {
    background:rgba(0,0,0,.65); padding:5px 8px; border-radius:7px;
    border:1px solid #555; max-width:48%; font-size:11px; line-height:1.25;
    color:#fff;
  }
  #hud-left b { font-size:12px; color:#fff; }
  #hud-left div { color:#fff; }
  #hud-left span { color:#fff; }
  #hud-right { display:flex; gap:3px; pointer-events:auto; }
  .btn {
    background:rgba(42,42,53,.9); color:#ddd; border:1px solid #666;
    padding:6px 10px; border-radius:6px; cursor:pointer;
    font-family:inherit; font-size:12px; transition:.15s;
  }
  .btn:active { background:#3a3a4a; border-color:#fa0; }
  #hud-right .btn {
    width:30px; height:30px; padding:0; font-size:15px;
    display:flex; align-items:center; justify-content:center;
  }
  .hpbar { width:100%; min-width:110px; height:11px; background:#400; border:1px solid #a00; border-radius:3px; overflow:hidden; margin-top:2px; }
  .hpfill { height:100%; background:linear-gradient(#f44,#900); transition:width .2s; }
  .stbar { width:100%; min-width:110px; height:8px; background:#034; border:1px solid #06a; border-radius:3px; overflow:hidden; margin-top:2px; }
  .stfill { height:100%; background:linear-gradient(#4cf,#08a); transition:width .1s; }
  #weaponLine { margin-top:3px; font-size:10px; color:#fff; max-width:220px; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }

  #mobile-controls { position:absolute; inset:0; pointer-events:none; z-index:15; display:none; }
  #joystick {
    position:absolute; left:20px; bottom:20px; width:130px; height:130px; border-radius:50%;
    background:rgba(80,80,120,.25); border:2px solid rgba(180,180,220,.4);
    pointer-events:auto; touch-action:none;
  }
  #joystick-base {
    position:absolute; top:50%; left:50%; width:60px; height:60px; margin:-30px 0 0 -30px;
    border-radius:50%; background:rgba(120,120,180,.5);
    border:2px solid rgba(200,200,255,.6);
  }
  #attack-btn {
    position:absolute; right:25px; bottom:35px; width:100px; height:100px; border-radius:50%;
    background:radial-gradient(circle,#a33,#600); border:3px solid #fa0; color:#fff; font-size:30px;
    display:flex; align-items:center; justify-content:center;
    pointer-events:auto; touch-action:none; box-shadow:0 0 20px rgba(255,120,0,.5);
  }
  #attack-btn:active { transform:scale(.92); }
  #sprint-btn {
    position:absolute; right:145px; bottom:35px; width:70px; height:70px; border-radius:50%;
    background:radial-gradient(circle,#26a,#036); border:3px solid #4af; color:#fff; font-size:22px;
    display:flex; align-items:center; justify-content:center;
    pointer-events:auto; touch-action:none; box-shadow:0 0 15px rgba(80,180,255,.5);
  }
  #sprint-btn:active { transform:scale(.92); }
  #dash-btn {
    position:absolute; right:25px; bottom:150px; width:70px; height:70px; border-radius:50%;
    background:radial-gradient(circle,#a6a,#303); border:3px solid #f0f; color:#fff; font-size:20px;
    display:flex; align-items:center; justify-content:center;
    pointer-events:auto; touch-action:none; box-shadow:0 0 15px rgba(255,80,255,.5);
  }
  #dash-btn:active { transform:scale(.92); }
  #mega-btn {
    position:absolute; right:145px; bottom:150px; width:70px; height:70px; border-radius:50%;
    background:radial-gradient(circle,#fa0,#a60); border:3px solid #ff0; color:#fff; font-size:20px;
    display:flex; align-items:center; justify-content:center;
    pointer-events:auto; touch-action:none; box-shadow:0 0 15px rgba(255,200,0,.5);
  }
  #mega-btn:active { transform:scale(.92); }

  .panel {
    position:absolute; top:50%; left:50%; transform:translate(-50%,-50%);
    background:#181820; border:2px solid #666; border-radius:12px;
    padding:14px; width:min(92vw,520px); max-height:86vh; overflow-y:auto;
    display:none; z-index:60; box-shadow:0 0 30px #000;
  }
  .panel h2 { color:#fa0; margin-bottom:8px; text-align:center; font-size:16px; padding-right:24px; }
  .panel-close {
    position:absolute; top:8px; right:8px;
    width:26px; height:26px; border-radius:50%;
    background:#333; border:1px solid #666; color:#f88;
    font-size:16px; font-weight:bold; line-height:1;
    display:flex; align-items:center; justify-content:center;
    cursor:pointer; z-index:5;
  }
  .panel-close:active { background:#a33; color:#fff; }
  .slot {
    background:#222; border:1px solid #555; padding:7px; margin:3px 0;
    border-radius:6px; cursor:pointer; font-size:12px; position:relative;
  }
  .slot:active { border-color:#fa0; background:#2a2a35; }
  .slot.empty { color:#555; font-style:italic; }
  .slot-btns { display:flex; gap:4px; margin-top:5px; }
  .slot-btns button { flex:1; font-size:10px; padding:2px 5px; }
  .rar-common{color:#aaa} .rar-rare{color:#4af} .rar-epic{color:#c6f} .rar-legend{color:#fa0}
  .rar-god{color:#fff; text-shadow:0 0 8px #ff0,0 0 16px #f80}

  .overlay-msg {
    position:absolute; top:35%; left:50%; transform:translate(-50%,-50%);
    font-size:clamp(18px,4vw,28px); color:#fa0; text-shadow:0 0 20px #f80;
    text-align:center; display:none; z-index:40; pointer-events:none; width:90%;
  }
  #log {
    position:absolute; bottom:160px; left:10px; font-size:11px; color:#9a9;
    max-width:55%; pointer-events:none; z-index:12;
  }
  #log div { opacity:.85; text-shadow:0 0 4px #000; }

  @media (hover:none) and (pointer:coarse) { #mobile-controls.mobile-on { display:block; } }
  @media (hover:hover) { #log { bottom:10px; } }

  #main-menu {
    position:absolute; inset:0; z-index:100;
    background:linear-gradient(160deg,#0a0a14 0%,#151528 40%,#0a0a18 100%);
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    padding:14px; overflow-y:auto;
  }
  #main-menu::before {
    content:''; position:absolute; inset:0;
    background:
      radial-gradient(circle at 20% 30%, rgba(255,120,0,.06) 0%, transparent 40%),
      radial-gradient(circle at 80% 70%, rgba(120,80,255,.06) 0%, transparent 40%);
    pointer-events:none;
  }
  #menu-title {
    font-size:clamp(24px,6vw,44px); text-align:center; letter-spacing:2px;
    background:linear-gradient(180deg,#ff0,#fa0,#f40);
    -webkit-background-clip:text; background-clip:text;
    -webkit-text-fill-color:transparent; color:#fa0;
    margin-bottom:2px; font-weight:bold; position:relative; z-index:2;
  }
  .menu-sub { color:#8a8a9a; margin-bottom:12px; font-size:12px; text-align:center; z-index:2; position:relative; }
  .avatar-compact {
    display:flex; align-items:center; justify-content:center; gap:10px;
    margin:6px 0 10px; z-index:2; position:relative;
  }
  #avatar-preview {
    width:56px; height:56px; border-radius:50%; border:2px solid #fa0;
    display:flex; align-items:center; justify-content:center; font-size:30px;
    background:#222; background-size:cover; background-position:center;
  }
  .arrow-btn {
    background:#2a2a35; color:#fa0; border:1px solid #666; width:32px; height:32px;
    border-radius:50%; font-size:16px; cursor:pointer;
    display:flex; align-items:center; justify-content:center;
  }
  .arrow-btn:active { background:#3a3a4a; }
  #color-preview { width:26px; height:26px; border-radius:6px; border:2px solid #666; }
  .menu-btns { display:flex; flex-direction:column; gap:6px; width:min(88vw,290px); z-index:2; position:relative; }
  .menu-btns .btn {
    font-size:13px; padding:9px; text-align:center;
    background:linear-gradient(#2a2a3a,#1a1a25); border:2px solid #555;
  }
  .menu-btns .btn:active { border-color:#fa0; background:linear-gradient(#3a3a4a,#252535); }
  .menu-btns .btn.primary { border-color:#f80; background:linear-gradient(#3a2010,#2a1508); color:#ffd; }
  .menu-btns .btn:disabled { opacity:.35; pointer-events:none; }

  #pause-menu {
    position:absolute; top:50%; left:50%; transform:translate(-50%,-50%);
    z-index:80; background:#181820; border:2px solid #666; border-radius:12px;
    padding:14px; width:min(88vw,300px);
    display:none; flex-direction:column; align-items:stretch; gap:6px;
    box-shadow:0 0 30px #000;
  }
  #pause-menu h2 { color:#fa0; text-align:center; font-size:16px; margin-bottom:4px; }
  #pause-menu .btn { font-size:13px; padding:8px 16px; }
  #pause-menu .panel-close { top:8px; right:8px; width:26px; height:26px; font-size:16px; }
  #pause-overlay { position:absolute; inset:0; z-index:79; background:rgba(0,0,0,.7); display:none; }

  .shop-item {
    background:#222; border:1px solid #555; padding:8px; margin:5px 0;
    border-radius:6px; cursor:pointer; font-size:12px;
  }
  .shop-item:active { border-color:#fa0; }
  .shop-item.maxed { opacity:.5; pointer-events:none; }
  .gold-line { text-align:center; font-size:14px; color:#fc0; margin-bottom:8px; }

  .settings-row {
    display:flex; align-items:center; justify-content:space-between;
    padding:8px; margin:5px 0; background:#222; border:1px solid #444; border-radius:8px;
    font-size:12px;
  }
  .settings-row label { color:#ccc; font-size:12px; }
  .settings-row select {
    background:#333; color:#fa0; border:1px solid #666; padding:4px; border-radius:5px;
    font-family:inherit; font-size:12px;
  }

  /* Ползунки громкости */
  .vol-row {
    display:flex; align-items:center; justify-content:space-between;
    padding:8px; margin:5px 0; background:#222; border:1px solid #444; border-radius:8px;
    font-size:12px; gap:8px;
  }
  .vol-row label { color:#ccc; min-width:110px; }
  .vol-row input[type=range] {
    flex:1; height:6px; -webkit-appearance:none; appearance:none;
    background:#333; border-radius:3px; outline:none;
  }
  .vol-row input[type=range]::-webkit-slider-thumb {
    -webkit-appearance:none; width:16px; height:16px; border-radius:50%;
    background:#fa0; border:2px solid #a80; cursor:pointer;
  }
  .vol-row input[type=range]::-moz-range-thumb {
    width:16px; height:16px; border-radius:50%;
    background:#fa0; border:2px solid #a80; cursor:pointer;
  }
  .vol-val { color:#fa0; font-size:11px; min-width:32px; text-align:right; }

  .ability-item {
    background:#222; border:1px solid #555; padding:8px; margin:5px 0;
    border-radius:6px; font-size:12px;
  }
  .ability-item.maxed { opacity:.6; }
  .ability-item .btn { font-size:10px; padding:3px 8px; margin-top:4px; }

  .quest-item {
    background:#222; border:1px solid #555; padding:8px; margin:5px 0;
    border-radius:6px; font-size:12px;
  }
  .quest-item.done { border-color:#4d4; background:#1a2a1a; }
  .quest-item .claim { background:#2a2a35; color:#4d4; border:1px solid #4d4; padding:3px 8px; font-size:10px; border-radius:4px; cursor:pointer; margin-top:4px; }
  .quest-item .claim:active { background:#3a4a3a; }

  .controls-section { margin-top:10px; border-top:1px solid #444; padding-top:8px; }
  .controls-section h3 { color:#fa0; font-size:13px; margin-bottom:6px; text-align:center; }
  .control-row {
    display:flex; align-items:center; justify-content:space-between;
    padding:6px 8px; margin:3px 0; background:#222; border:1px solid #444; border-radius:6px;
    font-size:12px;
  }
  .control-row label { color:#ccc; }
  .key-btn {
    background:#333; color:#fa0; border:1px solid #666;
    padding:5px 12px; border-radius:5px; cursor:pointer;
    font-family:inherit; font-size:12px; min-width:80px; text-align:center;
  }
  .key-btn:active { background:#4a4a5a; }
  .key-btn.listening { background:#a33; color:#fff; border-color:#f44; }
</style>
</head>
<body>
<div id="rotate-hint">
  <div class="icon">📱</div>
  <div>Поверните устройство в<br><b>альбомный режим</b></div>
</div>

<div id="game">
  <canvas id="cv"></canvas>

  <div id="loading-screen">
    <div class="title">⚔ ПОДЗЕМЕЛЬЕ МЕЧА ⚔</div>
    <div class="loadbar"><div class="loadfill" id="loadfill"></div></div>
    <div id="loadtext">Загрузка подземелья...</div>
  </div>

  <div class="ui">
    <div id="hud-left">
      <div><b>Этаж: <span id="floor">1</span></b> &nbsp; 💰 <span id="goldTxt">0</span></div>
      <div>HP: <span id="hpTxt">100/100</span></div>
      <div class="hpbar"><div class="hpfill" id="hpFill" style="width:100%"></div></div>
      <div>ST: <span id="stTxt">100/100</span></div>
      <div class="stbar"><div class="stfill" id="stFill" style="width:100%"></div></div>
      <div id="weaponLine">Меч: Ржавый клинок (5)</div>
    </div>
    <div id="hud-right">
      <button class="btn" id="btnInv">🎒</button>
      <button class="btn" id="btnShop">🛒</button>
      <button class="btn" id="btnAbilities">⚡</button>
      <button class="btn" id="btnQuests">📋</button>
      <button class="btn" id="btnSave">💾</button>
      <button class="btn" id="btnPause">⏸</button>
    </div>
  </div>

  <div id="mobile-controls">
    <div id="joystick"><div id="joystick-base"></div></div>
    <div id="sprint-btn">🏃</div>
    <div id="dash-btn">💨</div>
    <div id="mega-btn">💥</div>
    <div id="attack-btn">⚔</div>
  </div>

  <div id="log"></div>
  <div class="overlay-msg" id="overlayMsg"></div>

  <div class="panel" id="panelInv">
    <button class="panel-close" onclick="closePanels()">✕</button>
    <h2>🎒 Инвентарь</h2>
    <div id="invList"></div>
  </div>

  <div class="panel" id="panelShop">
    <button class="panel-close" onclick="closePanels()">✕</button>
    <h2>🛒 Магазин бафов</h2>
    <div class="gold-line">💰 Золото: <span id="shopGold">0</span></div>
    <div id="shopList"></div>
  </div>

  <div class="panel" id="panelAbilities">
    <button class="panel-close" onclick="closePanels()">✕</button>
    <h2>⚡ Способности</h2>
    <div id="abilitiesList"></div>
  </div>

  <div class="panel" id="panelQuests">
    <button class="panel-close" onclick="closePanels()">✕</button>
    <h2>📋 Ежедневные задания</h2>
    <div id="questsList"></div>
  </div>

  <div class="panel" id="panelSave">
    <button class="panel-close" onclick="closePanels()">✕</button>
    <h2>💾 Слоты сохранения</h2>
    <div id="saveList"></div>
  </div>

  <div class="panel" id="panelSettings">
    <button class="panel-close" onclick="closePanels()">✕</button>
    <h2>⚙ Настройки</h2>
    <div class="settings-row">
      <label>Целевой FPS</label>
      <select id="setFps">
        <option value="30">30</option>
        <option value="60" selected>60</option>
        <option value="90">90</option>
        <option value="120">120</option>
      </select>
    </div>
    <div class="settings-row">
      <label>Управление</label>
      <select id="setMode">
        <option value="auto" selected>Авто</option>
        <option value="pc">ПК</option>
        <option value="mobile">Телефон</option>
      </select>
    </div>
    <div class="settings-row">
      <label>Музыка</label>
      <select id="setMusic">
        <option value="on" selected>Вкл</option>
        <option value="off">Выкл</option>
      </select>
    </div>
    <div class="settings-row">
      <label>Звуки ударов</label>
      <select id="setSfx">
        <option value="on" selected>Вкл</option>
        <option value="off">Выкл</option>
      </select>
    </div>

    <!-- Громкость музыки -->
    <div class="vol-row">
      <label>🎵 Меню</label>
      <input type="range" id="volMenu" min="0" max="100" value="40">
      <span class="vol-val" id="volMenuVal">40%</span>
    </div>
    <div class="vol-row">
      <label>🏰 Подземелье</label>
      <input type="range" id="volDungeon" min="0" max="100" value="30">
      <span class="vol-val" id="volDungeonVal">30%</span>
    </div>
    <div class="vol-row">
      <label>👹 Босс</label>
      <input type="range" id="volBoss" min="0" max="100" value="35">
      <span class="vol-val" id="volBossVal">35%</span>
    </div>

    <div class="settings-row" style="flex-direction:column;align-items:stretch;gap:6px">
      <label style="text-align:center">Вид персонажа</label>
      <button class="btn" id="btnUploadAvatar">📷 Загрузить фото из галереи</button>
      <button class="btn" id="btnClearAvatar" style="border-color:#a44;color:#f88">✕ Сбросить фото</button>
      <input type="file" id="avatarFile" accept="image/*" style="display:none">
    </div>

    <div class="controls-section">
      <h3>⌨ Управление (ПК)</h3>
      <div class="control-row"><label>Вверх</label><button class="key-btn" data-action="up">W</button></div>
      <div class="control-row"><label>Вниз</label><button class="key-btn" data-action="down">S</button></div>
      <div class="control-row"><label>Влево</label><button class="key-btn" data-action="left">A</button></div>
      <div class="control-row"><label>Вправо</label><button class="key-btn" data-action="right">D</button></div>
      <div class="control-row"><label>Атака</label><button class="key-btn" data-action="attack">Space</button></div>
      <div class="control-row"><label>Бег</label><button class="key-btn" data-action="sprint">Shift</button></div>
      <div class="control-row"><label>Рывок</label><button class="key-btn" data-action="dash">E</button></div>
      <div class="control-row"><label>Мега удар</label><button class="key-btn" data-action="mega">R</button></div>
      <div class="control-row"><label>Инвентарь</label><button class="key-btn" data-action="inv">I</button></div>
      <div class="control-row"><label>Магазин</label><button class="key-btn" data-action="shop">B</button></div>
      <div class="control-row"><label>Задания</label><button class="key-btn" data-action="quests">Q</button></div>
      <div class="control-row"><label>Пауза</label><button class="key-btn" data-action="pause">Escape</button></div>
      <div style="text-align:center;margin-top:8px">
        <button class="btn" id="btnResetKeys" style="border-color:#a44;color:#f88;font-size:11px">↺ Сбросить клавиши</button>
      </div>
    </div>
  </div>

  <div id="main-menu">
    <div id="menu-title">⚔ ПОДЗЕМЕЛЬЕ МЕЧА ⚔</div>
    <div class="menu-sub">Бесконечное подземелье • 10 боссов • Лут и ловушки</div>

    <div class="avatar-compact">
      <button class="arrow-btn" id="av-prev">◀</button>
      <div id="avatar-preview">🗡️</div>
      <button class="arrow-btn" id="av-next">▶</button>
      <div id="color-preview" style="background:#4af"></div>
      <button class="arrow-btn" id="col-prev">◀</button>
      <button class="arrow-btn" id="col-next">▶</button>
    </div>

    <div class="menu-btns">
      <button class="btn primary" id="btn-continue" disabled>▶ ПРОДОЛЖИТЬ</button>
      <button class="btn" id="btn-newgame">🆕 НОВАЯ ИГРА</button>
      <button class="btn" id="btn-loadslot-menu">💾 СОХРАНЕНИЯ</button>
      <button class="btn" id="btn-shop-menu">🛒 МАГАЗИН</button>
      <button class="btn" id="btn-abilities-menu">⚡ СПОСОБНОСТИ</button>
      <button class="btn" id="btn-quests-menu">📋 ЕЖЕДНЕВНЫЕ ЗАДАНИЯ</button>
      <button class="btn" id="btn-settings-menu">⚙ НАСТРОЙКИ</button>
    </div>
  </div>

  <div id="pause-overlay"></div>
  <div id="pause-menu">
    <button class="panel-close" onclick="togglePause()">✕</button>
    <h2>⏸ ПАУЗА</h2>
    <button class="btn" id="btn-resume">▶ Продолжить</button>
    <button class="btn" id="btn-inv-pause">🎒 Инвентарь</button>
    <button class="btn" id="btn-shop-pause">🛒 Магазин</button>
    <button class="btn" id="btn-abilities-pause">⚡ Способности</button>
    <button class="btn" id="btn-quests-pause">📋 Задания</button>
    <button class="btn" id="btn-settings-pause">⚙ Настройки</button>
    <button class="btn" id="btn-save-pause">💾 Сохранить</button>
    <button class="btn" id="btn-tomenu">🏠 В главное меню</button>
  </div>
</div>

<script>
// ================== УТИЛИТЫ ==================
const $ = id => document.getElementById(id);
const rand = (a,b) => Math.random()*(b-a)+a;
const randi = (a,b) => Math.floor(rand(a,b+1));
const choice = arr => arr[randi(0,arr.length-1)];
const clamp = (v,a,b) => Math.max(a,Math.min(b,v));
const today = () => new Date().toISOString().split('T')[0];

// ================== ДАННЫЕ ==================
const RARITY = {
  common:  {name:'Обычное', mult:1,   color:'rar-common', weight:50},
  rare:    {name:'Редкое',  mult:1.5, color:'rar-rare',   weight:30},
  epic:    {name:'Эпик',    mult:2.2, color:'rar-epic',   weight:15},
  legend:  {name:'Легенда', mult:3.5, color:'rar-legend', weight:5},
  god:     {name:'Божественное', mult:8, color:'rar-god',  weight:0.3}
};
const WEAPONS = [
  {name:'Ржавый клинок', dmg:5}, {name:'Короткий меч', dmg:9},
  {name:'Стальной меч', dmg:14}, {name:'Клинок теней', dmg:20},
  {name:'Кровавый тесак', dmg:27}, {name:'Меч дракона', dmg:36},
  {name:'Клинок бездны', dmg:48}, {name:'Экскалибур', dmg:65}
];
const ENCHANTS = [
  {name:'Огня',   type:'dmg', val:0.20, element:'fire'},
  {name:'Льда',   type:'dmg', val:0.15, element:'ice'},
  {name:'Вампиризма', type:'lifesteal', val:0.15},
  {name:'Скорости',   type:'atkspd', val:0.25},
  {name:'Ярости',     type:'dmg', val:0.30},
  {name:'Мудрости',   type:'gold', val:0.25},
  {name:'Защиты',     type:'armor', val:3}
];
const TRAPS = ['Стрелы','Спавн монстров'];
const BOSSES = [
  {name:'Леший',             hp:180,  dmg:12, color:'#3a7'},
  {name:'Медуза',            hp:260,  dmg:16, color:'#4a6'},
  {name:'Золотой дракон',    hp:380,  dmg:22, color:'#fa3'},
  {name:'Тёмный дракон',     hp:520,  dmg:28, color:'#426'},
  {name:'Повелитель',        hp:700,  dmg:35, color:'#a33'},
  {name:'Призрачный рыцарь', hp:900,  dmg:44, color:'#88a'},
  {name:'Демон',             hp:1150, dmg:54, color:'#d42'},
  {name:'Химера',            hp:1450, dmg:66, color:'#b6a'},
  {name:'Король Бездны',     hp:1800, dmg:80, color:'#60c'},
  {name:'Древний Ужас',      hp:2300, dmg:98, color:'#f0f'}
];
const AVATARS = ['🗡️','🛡️','🏹','🧙','⚔️','🐉','👑','💀'];
const AVATAR_COLORS = ['#4af','#f44','#4d4','#c6f','#fa0','#0cf','#f0f','#fff'];

const HEAL_ITEMS = [
  {name:'Малое зелье', heal:25, rarity:'common', icon:'🧪'},
  {name:'Среднее зелье', heal:50, rarity:'rare', icon:'🧪'},
  {name:'Большое зелье', heal:100, rarity:'epic', icon:'🧪'},
  {name:'Эликсир жизни', heal:200, rarity:'legend', icon:'⚗️'},
  {name:'Целебная трава', heal:15, rarity:'common', icon:'🌿'},
  {name:'Сердце монстра', heal:35, rarity:'rare', icon:'❤️'}
];
const ARMOR_TYPES = [
  {name:'Кожаный доспех',   def:3,  rarity:'common', icon:'🛡️'},
  {name:'Железный доспех',  def:6,  rarity:'rare',   icon:'🛡️'},
  {name:'Стальной панцирь', def:10, rarity:'epic',   icon:'🛡️'},
  {name:'Броня дракона',    def:15, rarity:'legend', icon:'🛡️'}
];
const GOD_ITEM = {name:'✨ Божественный клинок', dmg:600, rarity:'god', icon:'✨'};

const MAX_ENEMIES = 25;
const MAX_BONUS_HP = 100;
const MAX_PLAYER_DMG = 600;
const MAX_ENEMY_DMG = 500;
const ENEMY_DMG_GROWTH = 2;
const BOSS_THROW_ITEMS = ['меч','топор','старый скелет'];
const DECOR_TYPES = ['bones','liana','broken_sword','skull'];
const LOOT_DESPAWN_TIME = 30;
const MAX_ENCHANTS = 5;

const ABILITIES = [
  {id:'dash', name:'💨 Рывок', desc:'Мгновенный рывок вперёд. Уклонение от атак.',
   maxLevel:5, baseCost:100, costMult:1.6,
   effect: lvl=>`Дистанция: ${100+lvl*30}px, КД: ${(5-lvl*0.6).toFixed(1)}с`},
  {id:'mega', name:'💥 Мега удар', desc:'Мощный удар, наносящий огромный урон по площади.',
   maxLevel:5, baseCost:200, costMult:1.8,
   effect: lvl=>`Урон: ${500+lvl*100} (макс 1000), КД: ${(15-lvl*2).toFixed(0)}с`},
  {id:'regen', name:'💚 Усиленная регенерация', desc:'Пассивно ускоряет восстановление HP.',
   maxLevel:5, baseCost:150, costMult:1.5,
   effect: lvl=>`+${lvl*10}% к скорости регенерации`},
  {id:'crit', name:'🎯 Критический удар', desc:'Шанс нанести двойной урон.',
   maxLevel:5, baseCost:120, costMult:1.5,
   effect: lvl=>`Шанс крита: ${lvl*8}%`}
];

// ================== НАСТРОЙКИ ==================
const DEFAULT_KEYS = {
  up: 'w', down: 's', left: 'a', right: 'd',
  attack: ' ', sprint: 'shift', dash: 'e', mega: 'r',
  inv: 'i', shop: 'b', quests: 'q', pause: 'escape'
};
let settings = {
  fps: 60, controlMode: 'auto', music: true, sfx: true, customAvatar: null,
  keys: {...DEFAULT_KEYS},
  volumes: { menu: 40, dungeon: 30, boss: 35 }  // громкости в процентах
};
function loadSettings(){
  try {
    const s = JSON.parse(localStorage.getItem('dungeon_settings')||'null');
    if(s){
      settings = {...settings, ...s};
      if(!settings.keys) settings.keys = {...DEFAULT_KEYS};
      else settings.keys = {...DEFAULT_KEYS, ...settings.keys};
      if(!settings.volumes) settings.volumes = { menu: 40, dungeon: 30, boss: 35 };
      else settings.volumes = { menu: 40, dungeon: 30, boss: 35, ...settings.volumes };
    }
  } catch(e){}
}
function saveSettings(){ localStorage.setItem('dungeon_settings', JSON.stringify(settings)); }
loadSettings();

function keyFor(action){ return settings.keys[action]; }
function formatKey(k){
  if(k === ' ') return 'Space';
  if(k === 'escape') return 'Esc';
  if(k === 'shift') return 'Shift';
  if(k === 'ctrl') return 'Ctrl';
  if(k === 'alt') return 'Alt';
  if(k === 'arrowup') return '↑';
  if(k === 'arrowdown') return '↓';
  if(k === 'arrowleft') return '←';
  if(k === 'arrowright') return '→';
  return k.toUpperCase();
}

let state = {
  floor:1, hero:{x:0,y:0,hp:100,maxHp:100, w:32,h:32},
  stamina:{cur:100, max:100},
  weapon:{name:'Ржавый клинок', dmg:5, enchant:null, enchants:[]},
  armor:null,
  inventory:[], backpackSlots:10,
  gold:0,
  buffs:{regenLevel:0},
  abilities:{dash:0, mega:0, regen:0, crit:0},
  abilityCooldowns:{dash:0, mega:0},
  enemies:[], chests:[], traps:[], stairs:null, groundItems:[],
  decor:[], projectiles:[],
  boss:null, roomCleared:false,
  keys:{}, lastAtk:0, swing:0, log:[], msgTimer:0,
  joystick:{active:false, dx:0, dy:0},
  sprintHeld:false,
  avatar:0, avatarColor:0,
  worldW:0, worldH:0, map:null,
  regenTimer:0, gameActive:false, paused:false,
  facing:{x:0,y:1},
  swordAngle: Math.PI/2,
  unstickTimer:0,
  swordTargetCache:{enemy:null, timer:0},
  loading: true,
  dashAnim: 0,
  megaAnim: 0,
  quests: [],
  questDate: null,
  questKills: 0,
  questFloors: 0,
  questGold: 0,
  questBosses: 0,
  questChests: 0
};

const camera = { x:0, y:0 };

// ================== ЗВУК ==================
let audioCtx = null;
let musicState = { nodes:[], type:'off', playing:false, master:null, intervalId:null };
let sfxState = { hit:0, damage:0 };

function initAudio(){
  if(audioCtx) return;
  try { audioCtx = new (window.AudioContext||window.webkitAudioContext)(); } catch(e){}
}
function ensureAudio(){
  if(!audioCtx) initAudio();
  if(audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
  return audioCtx;
}

// Базовая громкость трека по типу
function getMusicBaseGain(type){
  if(type === 'menu') return 0.12 * (settings.volumes.menu / 40);
  if(type === 'dungeon') return 0.06 * (settings.volumes.dungeon / 30);
  if(type === 'boss') return 0.08 * (settings.volumes.boss / 35);
  return 0;
}

// ---- Звук удара ----
function playHitSound(tone){
  if(!settings.sfx) return;
  const ctxA = ensureAudio(); if(!ctxA) return;
  const now = ctxA.currentTime;
  if(now - sfxState.hit < 0.03) return;
  sfxState.hit = now;
  const isPlayer = tone === 'player';
  const isBoss = tone === 'boss';
  let baseFreq = isPlayer ? 520 : (isBoss ? 110 : 260);
  let noiseAmt = isPlayer ? 0.5 : 0.7;
  const osc = ctxA.createOscillator();
  osc.type = isPlayer ? 'square' : 'sawtooth';
  osc.frequency.setValueAtTime(baseFreq, now);
  osc.frequency.exponentialRampToValueAtTime(baseFreq * 0.25, now + 0.12);
  const oscGain = ctxA.createGain();
  oscGain.gain.setValueAtTime(0.18, now);
  oscGain.gain.exponentialRampToValueAtTime(0.001, now + 0.13);
  osc.connect(oscGain);
  const bufferSize = Math.floor(ctxA.sampleRate * 0.08);
  const noiseBuf = ctxA.createBuffer(1, bufferSize, ctxA.sampleRate);
  const data = noiseBuf.getChannelData(0);
  for(let i=0;i<bufferSize;i++) data[i] = (Math.random()*2-1) * (1 - i/bufferSize) * noiseAmt;
  const noise = ctxA.createBufferSource();
  noise.buffer = noiseBuf;
  const noiseFilter = ctxA.createBiquadFilter();
  noiseFilter.type = 'bandpass';
  noiseFilter.frequency.value = isPlayer ? 2000 : 800;
  noiseFilter.Q.value = 2;
  const noiseGain = ctxA.createGain();
  noiseGain.gain.setValueAtTime(0.25, now);
  noiseGain.gain.exponentialRampToValueAtTime(0.001, now + 0.09);
  noise.connect(noiseFilter); noiseFilter.connect(noiseGain);
  const master = ctxA.createGain();
  master.gain.value = 0.9;
  oscGain.connect(master); noiseGain.connect(master); master.connect(ctxA.destination);
  osc.start(now); osc.stop(now + 0.15);
  noise.start(now); noise.stop(now + 0.1);
}

// ---- Звук урона ----
function playDamageSound(tone){
  if(!settings.sfx) return;
  const ctxA = ensureAudio(); if(!ctxA) return;
  const now = ctxA.currentTime;
  if(now - sfxState.damage < 0.04) return;
  sfxState.damage = now;
  const isPlayer = tone === 'player';
  const isBoss = tone === 'boss';
  let startFreq, endFreq, dur, waveType;
  if(isPlayer){ startFreq = 180; endFreq = 70; dur = 0.22; waveType = 'triangle'; }
  else if(isBoss){ startFreq = 90; endFreq = 40; dur = 0.35; waveType = 'sawtooth'; }
  else { startFreq = 320; endFreq = 140; dur = 0.12; waveType = 'square'; }
  const osc = ctxA.createOscillator();
  osc.type = waveType;
  osc.frequency.setValueAtTime(startFreq, now);
  osc.frequency.exponentialRampToValueAtTime(endFreq, now + dur);
  const gain = ctxA.createGain();
  gain.gain.setValueAtTime(0.0, now);
  gain.gain.linearRampToValueAtTime(isPlayer ? 0.22 : (isBoss ? 0.2 : 0.15), now + 0.01);
  gain.gain.exponentialRampToValueAtTime(0.001, now + dur);
  osc.connect(gain); gain.connect(ctxA.destination);
  osc.start(now); osc.stop(now + dur + 0.05);
  const bufferSize = Math.floor(ctxA.sampleRate * 0.05);
  const noiseBuf = ctxA.createBuffer(1, bufferSize, ctxA.sampleRate);
  const data = noiseBuf.getChannelData(0);
  for(let i=0;i<bufferSize;i++) data[i] = (Math.random()*2-1) * (1 - i/bufferSize) * 0.4;
  const noise = ctxA.createBufferSource();
  noise.buffer = noiseBuf;
  const nf = ctxA.createBiquadFilter();
  nf.type = 'lowpass'; nf.frequency.value = isPlayer ? 400 : 1200;
  const ng = ctxA.createGain(); ng.gain.value = 0.12;
  noise.connect(nf); nf.connect(ng); ng.connect(ctxA.destination);
  noise.start(now); noise.stop(now + 0.06);
}

// ================== МУЗЫКА ==================
// type: 'menu' | 'dungeon' | 'boss' | 'off'
function playMusic(type){
  if(!settings.music){ stopMusic(); return; }
  const ctxA = ensureAudio(); if(!ctxA) return;
  if(musicState.type === type && musicState.playing) return;
  stopMusic();
  if(type === 'off') return;

  const now = ctxA.currentTime;
  const nodes = [];
  const master = ctxA.createGain();
  const baseGain = getMusicBaseGain(type);
  master.gain.setValueAtTime(0, now);
  master.connect(ctxA.destination);

  if(type === 'menu'){
    // ===== СПОКОЙНАЯ МУЗЫКА МЕНЮ =====
    master.gain.linearRampToValueAtTime(baseGain, now + 2);

    const drone = ctxA.createOscillator();
    drone.type = 'sine';
    drone.frequency.value = 110;
    const droneGain = ctxA.createGain();
    droneGain.gain.setValueAtTime(0.06, now);
    const droneLfo = ctxA.createOscillator();
    droneLfo.frequency.value = 0.08;
    const droneLfoGain = ctxA.createGain();
    droneLfoGain.gain.value = 0.02;
    droneLfo.connect(droneLfoGain);
    droneLfoGain.connect(droneGain.gain);
    drone.connect(droneGain);
    droneGain.connect(master);

    const drone2 = ctxA.createOscillator();
    drone2.type = 'sine';
    drone2.frequency.value = 164.81;
    const drone2Gain = ctxA.createGain();
    drone2Gain.gain.setValueAtTime(0.03, now);
    drone2.connect(drone2Gain);
    drone2Gain.connect(master);

    const arpNotes = [220, 261.63, 329.63, 392.00, 440.00, 523.25];
    let arpIndex = 0;
    const arpInterval = setInterval(() => {
      if(!musicState.playing) return;
      const c = ensureAudio(); if(!c) return;
      const t = c.currentTime;
      const freq = arpNotes[arpIndex % arpNotes.length];
      arpIndex++;
      const osc = c.createOscillator();
      osc.type = 'triangle';
      osc.frequency.value = freq;
      const g = c.createGain();
      g.gain.setValueAtTime(0, t);
      g.gain.linearRampToValueAtTime(0.035, t + 0.15);
      g.gain.exponentialRampToValueAtTime(0.001, t + 1.5);
      const pan = c.createStereoPanner ? c.createStereoPanner() : null;
      if(pan){
        pan.pan.value = Math.sin(arpIndex * 0.7) * 0.5;
        osc.connect(g); g.connect(pan); pan.connect(master);
      } else {
        osc.connect(g); g.connect(master);
      }
      osc.start(t); osc.stop(t + 1.6);
    }, 1400);

    const bufSize = ctxA.sampleRate * 4;
    const noiseBuf = ctxA.createBuffer(1, bufSize, ctxA.sampleRate);
    const nd = noiseBuf.getChannelData(0);
    for(let i=0;i<bufSize;i++) nd[i] = (Math.random()*2-1) * 0.08;
    const noise = ctxA.createBufferSource();
    noise.buffer = noiseBuf;
    noise.loop = true;
    const nf = ctxA.createBiquadFilter();
    nf.type = 'lowpass';
    nf.frequency.value = 400;
    nf.Q.value = 1;
    const noiseGain = ctxA.createGain();
    noiseGain.gain.value = 0.02;
    noise.connect(nf); nf.connect(noiseGain); noiseGain.connect(master);
    const noiseLfo = ctxA.createOscillator();
    noiseLfo.frequency.value = 0.1;
    const noiseLfoGain = ctxA.createGain();
    noiseLfoGain.gain.value = 0.01;
    noiseLfo.connect(noiseLfoGain); noiseLfoGain.connect(noiseGain.gain);

    drone.start(); droneLfo.start();
    drone2.start();
    noise.start(); noiseLfo.start();

    nodes.push({osc:drone}, {osc:droneLfo}, {osc:drone2}, {osc:noise}, {osc:noiseLfo});
    musicState = { nodes, type, playing:true, master, intervalId: arpInterval };
  }
  else if(type === 'boss'){
    // ===== МУЗЫКА БОССА =====
    master.gain.linearRampToValueAtTime(baseGain, now + 1);
    const osc = ctxA.createOscillator();
    osc.type = 'sawtooth'; osc.frequency.value = 65;
    const gain = ctxA.createGain(); gain.gain.value = 0.05;
    const lfo = ctxA.createOscillator();
    lfo.frequency.value = 3;
    const lfoGain = ctxA.createGain(); lfoGain.gain.value = 8;
    lfo.connect(lfoGain); lfoGain.connect(osc.frequency);
    osc.connect(gain); gain.connect(master);
    const pulse = ctxA.createOscillator();
    pulse.type = 'square'; pulse.frequency.value = 2.5;
    const pulseGain = ctxA.createGain(); pulseGain.gain.value = 0.02;
    pulse.connect(pulseGain); pulseGain.connect(master);
    osc.start(); lfo.start(); pulse.start();
    nodes.push({osc}, {osc:lfo}, {osc:pulse});
    musicState = { nodes, type, playing:true, master };
  }
  else {
    // ===== МУЗЫКА ПОДЗЕМЕЛЬЯ =====
    master.gain.linearRampToValueAtTime(baseGain, now + 1.5);
    const osc = ctxA.createOscillator();
    osc.type = 'sine'; osc.frequency.value = 55;
    const gain = ctxA.createGain(); gain.gain.value = 0.03;
    const lfo = ctxA.createOscillator();
    lfo.frequency.value = 0.5;
    const lfoGain = ctxA.createGain(); lfoGain.gain.value = 5;
    lfo.connect(lfoGain); lfoGain.connect(osc.frequency);
    osc.connect(gain); gain.connect(master);
    const osc2 = ctxA.createOscillator();
    osc2.type = 'sine'; osc2.frequency.value = 65.41;
    const gain2 = ctxA.createGain(); gain2.gain.value = 0.015;
    osc2.connect(gain2); gain2.connect(master);
    osc.start(); lfo.start(); osc2.start();
    nodes.push({osc}, {osc:lfo}, {osc:osc2});
    musicState = { nodes, type, playing:true, master };
  }
}

function stopMusic(){
  if(musicState.intervalId){ clearInterval(musicState.intervalId); }
  if(musicState.master){
    try {
      const ctxA = audioCtx;
      const now = ctxA.currentTime;
      musicState.master.gain.cancelScheduledValues(now);
      musicState.master.gain.setValueAtTime(musicState.master.gain.value, now);
      musicState.master.gain.linearRampToValueAtTime(0, now + 0.5);
    } catch(e){}
  }
  if(musicState.nodes){
    setTimeout(()=>{
      for(const n of musicState.nodes){ try { n.osc.stop(); } catch(e){} }
    }, 600);
  }
  musicState = { nodes:[], type:'off', playing:false, master:null, intervalId:null };
}

// Применение громкости на лету (если музыка играет — плавно меняем master.gain)
function applyMusicVolume(type, value){
  settings.volumes[type] = value;
  saveSettings();
  if(musicState.playing && musicState.type === type && musicState.master){
    const ctxA = audioCtx;
    if(ctxA){
      const now = ctxA.currentTime;
      const target = getMusicBaseGain(type);
      musicState.master.gain.cancelScheduledValues(now);
      musicState.master.gain.setValueAtTime(musicState.master.gain.value, now);
      musicState.master.gain.linearRampToValueAtTime(target, now + 0.2);
    }
  }
}

// ================== РАЗМЕРЫ ==================
let W = 900, H = 600;
const cv = $('cv'), ctx = cv.getContext('2d');
function resizeCanvas(){
  const rect = $('game').getBoundingClientRect();
  const dpr = window.devicePixelRatio || 1;
  W = rect.width; H = rect.height;
  cv.width = Math.floor(W*dpr); cv.height = Math.floor(H*dpr);
  cv.style.width = W+'px'; cv.style.height = H+'px';
  ctx.setTransform(dpr,0,0,dpr,0,0);
}
window.addEventListener('resize', resizeCanvas);
window.addEventListener('orientationchange', ()=>setTimeout(resizeCanvas,200));

// ================== ЕЖЕДНЕВНЫЕ ЗАДАНИЯ ==================
const QUEST_TEMPLATES = [
  {id:'kill', text:'Убей {n} монстров', minN:5, maxN:20, reward:40, rewardPerN:5},
  {id:'floor', text:'Спустись на {n} этажей', minN:2, maxN:8, reward:30, rewardPerN:15},
  {id:'gold', text:'Собери {n} золота', minN:30, maxN:150, reward:50, rewardPerN:1.5},
  {id:'boss', text:'Убей {n} боссов', minN:1, maxN:2, reward:150, rewardPerN:100},
  {id:'chest', text:'Открой {n} сундуков', minN:2, maxN:6, reward:40, rewardPerN:15}
];
function generateQuests(){
  state.questKills = 0; state.questFloors = 0; state.questGold = 0;
  state.questBosses = 0; state.questChests = 0;
  const count = 3;
  const pool = [...QUEST_TEMPLATES];
  state.quests = [];
  for(let i=0;i<count && pool.length>0;i++){
    const idx = randi(0, pool.length-1);
    const tmpl = pool.splice(idx,1)[0];
    const n = randi(tmpl.minN, tmpl.maxN);
    const reward = Math.floor(tmpl.reward + tmpl.rewardPerN * n);
    state.quests.push({
      id: tmpl.id, text: tmpl.text.replace('{n}', n),
      target: n, progress: 0, reward: reward, claimed: false
    });
  }
  state.questDate = today();
  saveQuests();
}
function getQuestProgress(quest){
  switch(quest.id){
    case 'kill': return state.questKills;
    case 'floor': return state.questFloors;
    case 'gold': return state.questGold;
    case 'boss': return state.questBosses;
    case 'chest': return state.questChests || 0;
    default: return 0;
  }
}
function checkQuests(){
  let changed = false;
  for(const q of state.quests){
    const prog = Math.min(q.target, getQuestProgress(q));
    if(prog !== q.progress){ q.progress = prog; changed = true; }
  }
  if(changed) saveQuests();
}
function saveQuests(){
  const data = {
    date: state.questDate, quests: state.quests,
    kills: state.questKills, floors: state.questFloors,
    gold: state.questGold, bosses: state.questBosses, chests: state.questChests || 0
  };
  localStorage.setItem('dungeon_quests', JSON.stringify(data));
}
function loadQuests(){
  try {
    const data = JSON.parse(localStorage.getItem('dungeon_quests')||'null');
    if(data && data.date === today()){
      state.questDate = data.date; state.quests = data.quests;
      state.questKills = data.kills||0; state.questFloors = data.floors||0;
      state.questGold = data.gold||0; state.questBosses = data.bosses||0;
      state.questChests = data.chests||0;
      checkQuests();
      return;
    }
  } catch(e){}
  generateQuests();
}
function claimQuest(index){
  const q = state.quests[index];
  if(!q || q.claimed) return;
  if(getQuestProgress(q) < q.target){ flash('Задание не выполнено!'); return; }
  q.claimed = true;
  state.gold += q.reward;
  flash('+'+q.reward+' золота за задание!');
  logMsg('📋 Задание выполнено: +'+q.reward+' золота');
  saveQuests(); renderQuests(); updateHUD(); autoSave();
}
function renderQuests(){
  let html = '';
  for(let i=0;i<state.quests.length;i++){
    const q = state.quests[i];
    const prog = getQuestProgress(q);
    const done = prog >= q.target;
    const claimed = q.claimed;
    html += `<div class="quest-item ${done?'done':''}">
      <b>${q.text}</b>
      <div style="color:#9a9;font-size:11px;margin-top:3px">Прогресс: ${Math.min(prog,q.target)}/${q.target}</div>
      <div style="color:#fc0;font-size:12px;margin-top:3px">💰 Награда: ${q.reward}</div>
      ${done && !claimed ? `<button class="claim" onclick="claimQuest(${i})">✅ Забрать награду</button>` : ''}
      ${claimed ? '<div style="color:#4d4;font-size:11px;margin-top:3px">✅ Получено</div>' : ''}
    </div>`;
  }
  if(state.quests.length === 0) html = '<div style="text-align:center;color:#777">Задания появятся завтра</div>';
  html += `<div style="text-align:center;color:#666;font-size:10px;margin-top:10px">Обновление: ${state.questDate||today()}</div>`;
  $('questsList').innerHTML = html;
}

// ================== СОХРАНЕНИЯ ==================
function getSave(i){ return JSON.parse(localStorage.getItem('dungeon_save_'+i)||'null'); }
function setSave(i,d){ localStorage.setItem('dungeon_save_'+i, JSON.stringify(d)); }
function latestSave(){ let best=null, idx=0; for(let i=1;i<=5;i++){ const d=getSave(i); if(d && (!best||d.ts>best.ts)){best=d;idx=i;} } return best?{data:best,slot:idx}:null; }

function saveGame(i){
  const data = {
    floor: state.floor, hp: state.hero.hp, maxHp: state.hero.maxHp,
    weapon: state.weapon, armor: state.armor, inventory: state.inventory,
    backpackSlots: state.backpackSlots, gold: state.gold, buffs: state.buffs,
    abilities: state.abilities, stamina: state.stamina,
    avatar: state.avatar, avatarColor: state.avatarColor,
    customAvatar: settings.customAvatar, ts: Date.now()
  };
  setSave(i,data); renderSaves(); flash('Сохранено в слот '+i); updateContinueBtn();
}
function loadGame(i){
  const d = getSave(i); if(!d) return;
  state.floor = d.floor; state.hero.hp = d.hp; state.hero.maxHp = d.maxHp;
  state.weapon = d.weapon; state.armor = d.armor||null; state.inventory = d.inventory;
  state.backpackSlots = d.backpackSlots||10; state.gold = d.gold||0;
  state.buffs = d.buffs||{regenLevel:0};
  state.abilities = d.abilities||{dash:0, mega:0, regen:0, crit:0};
  state.stamina = d.stamina||{cur:100,max:100};
  state.avatar = d.avatar||0; state.avatarColor = d.avatarColor||0;
  if(d.customAvatar) settings.customAvatar = d.customAvatar;
  if(!state.weapon.enchants){
    state.weapon.enchants = state.weapon.enchant ? [state.weapon.enchant] : [];
  }
  startGame();
  closePanels(); closeMainMenu();
  flash('Загружено из слота '+i);
}
function deleteSave(i){ localStorage.removeItem('dungeon_save_'+i); renderSaves(); updateContinueBtn(); }
function renderSaves(){
  let html='';
  for(let i=1;i<=5;i++){
    const d = getSave(i);
    if(d){
      const dt = new Date(d.ts).toLocaleString();
      html += `<div class="slot" onclick="loadGame(${i})">💾 Слот ${i}: Этаж ${d.floor}, HP ${Math.round(d.hp)}/${d.maxHp}
        <span style="float:right;font-size:10px;color:#777">${dt}</span><br>
        <button class="btn" style="margin-top:5px;padding:2px 6px;font-size:10px" onclick="event.stopPropagation();deleteSave(${i})">Удалить</button></div>`;
    } else {
      html += `<div class="slot empty" onclick="saveGame(${i})">➕ Слот ${i} — пусто (нажмите, чтобы сохранить)</div>`;
    }
  }
  $('saveList').innerHTML = html;
}

// ================== ИНВЕНТАРЬ ==================
function addItem(item){
  if(state.inventory.length >= state.backpackSlots){ flash('Инвентарь полон!'); return false; }
  state.inventory.push(item); return true;
}
function renderInventory(){
  let html='';
  for(let i=0;i<state.backpackSlots;i++){
    const it = state.inventory[i];
    if(it){
      const r = RARITY[it.rarity]||RARITY.common;
      let desc='';
      if(it.type==='weapon'){
        desc = `⚔ Урон: ${it.dmg}`;
        if(it.enchants && it.enchants.length){
          desc += `<br><span style="color:#c6f">✦ ${it.enchants.map(e=>e.name).join(', ')}</span>`;
        }
      }
      else if(it.type==='armor') desc=`🛡️ Защита: ${it.def}`;
      else if(it.type==='enchant') desc=`✨ Зачарование (${it.enchant.name})`;
      else if(it.type==='backpack') desc=`🎒 +${it.extra} слотов`;
      else if(it.type==='valuable') desc=`💰 Стоимость: ${it.value}`;
      else if(it.type==='heal') desc=`❤️ Восстанавливает ${it.heal} HP`;
      html += `<div class="slot">
        <span class="rar ${r.color}">${it.name}</span> <span style="color:#777;font-size:10px">[${r.name}]</span>
        <div style="font-size:11px;color:#9a9">${desc}</div>
        <div class="slot-btns">
          <button class="btn" onclick="useItem(${i})">Использовать</button>
          <button class="btn" style="border-color:#a44;color:#f88" onclick="dropItem(${i})">Выбросить</button>
          ${it.type==='valuable'||it.type==='weapon'||it.type==='armor'||it.type==='enchant'?
            `<button class="btn" style="border-color:#a80;color:#fc0" onclick="sellItem(${i})">Продать (${getSellPrice(it)})</button>`:''}
        </div>
      </div>`;
    } else html += `<div class="slot empty">Пустой слот ${i+1}</div>`;
  }
  $('invList').innerHTML = html;
}
function getSellPrice(it){
  const mult = {common:5, rare:15, epic:40, legend:100, god:500}[it.rarity]||5;
  if(it.type==='valuable') return Math.floor(it.value*0.6);
  if(it.type==='weapon') return Math.floor(it.dmg * mult * 0.5);
  if(it.type==='armor') return Math.floor(it.def * mult);
  if(it.type==='enchant') return mult * 2;
  if(it.type==='heal') return Math.floor(it.heal * 0.5);
  return mult;
}
function dropItem(i){
  const it = state.inventory[i]; if(!it) return;
  state.groundItems.push({
    x: state.hero.x + rand(-30,30), y: state.hero.y + rand(-30,30),
    w: 28, h: 28, type: it.type, name: it.name, rarity: it.rarity,
    dmg: it.dmg, def: it.def, heal: it.heal, value: it.value,
    enchant: it.enchant, enchants: it.enchants, extra: it.extra,
    icon: it.icon || getIconForType(it.type), bob: 0, life: LOOT_DESPAWN_TIME
  });
  state.inventory.splice(i,1);
  renderInventory(); flash('Выброшено: '+it.name); autoSave();
}
function sellItem(i){
  const it = state.inventory[i]; if(!it) return;
  const price = getSellPrice(it);
  state.gold += price; state.questGold += price;
  state.inventory.splice(i,1);
  renderInventory(); updateHUD(); flash('Продано за '+price+' золота'); checkQuests(); autoSave();
}
function getIconForType(t){
  return {weapon:'⚔', armor:'🛡️', enchant:'✨', heal:'🧪', valuable:'💎', backpack:'🎒'}[t]||'📦';
}
function useItem(i){
  const it = state.inventory[i]; if(!it) return;
  if(it.type==='weapon'){
    if(it.dmg > state.weapon.dmg){
      state.inventory[i] = null;
      if(state.weapon) addItem({...state.weapon, type:'weapon', rarity: state.weapon.rarity||'common'});
      if(!it.enchants) it.enchants = [];
      state.weapon = it; flash('Экипировано: '+it.name); compactInventory();
    } else flash('Текущее оружие сильнее!');
  } else if(it.type==='armor'){
    if(!state.armor || it.def > state.armor.def){
      state.inventory[i] = null;
      if(state.armor) addItem({...state.armor, type:'armor', rarity: state.armor.rarity||'common'});
      state.armor = it; flash('Экипировано: '+it.name); compactInventory();
    } else flash('Текущая броня прочнее!');
  } else if(it.type==='enchant'){
    if(!state.weapon.enchants) state.weapon.enchants = [];
    if(state.weapon.enchants.length >= MAX_ENCHANTS){
      flash('Максимум '+MAX_ENCHANTS+' зачарований!'); return;
    }
    const newElem = it.enchant.element;
    if(newElem && state.weapon.enchants.some(e => e.element === newElem)){
      flash('Огонь и лёд не совместимы на одном мече!'); return;
    }
    state.weapon.enchants.push(it.enchant);
    state.inventory[i]=null; compactInventory();
    flash('Зачарование "'+it.enchant.name+'" применено ('+state.weapon.enchants.length+'/'+MAX_ENCHANTS+')');
  } else if(it.type==='backpack'){
    state.backpackSlots = Math.min(12, state.backpackSlots + it.extra);
    state.inventory[i]=null; compactInventory(); flash('Рюкзак расширен до '+state.backpackSlots);
  } else if(it.type==='heal'){
    const cap = state.hero.maxHp + MAX_BONUS_HP;
    const newHp = Math.min(cap, state.hero.hp + it.heal);
    const actualHeal = newHp - state.hero.hp;
    state.hero.hp = newHp;
    state.inventory[i] = null; compactInventory();
    flash('+'+Math.round(actualHeal)+' HP ('+Math.round(state.hero.hp)+')');
  } else if(it.type==='valuable'){
    state.gold += it.value; state.questGold += it.value;
    state.inventory[i]=null; compactInventory();
    flash('+'+it.value+' золота'); checkQuests();
  }
  renderInventory(); updateHUD(); autoSave();
}
function compactInventory(){ state.inventory = state.inventory.filter(x=>x); }

// ================== ЛОГ ==================
function logMsg(s){ state.log.push({t:Date.now(), s}); if(state.log.length>4) state.log.shift(); renderLog(); }
function flash(s){ state.msgTimer = 100; $('overlayMsg').textContent = s; $('overlayMsg').style.display='block'; }
function renderLog(){ $('log').innerHTML = state.log.map(l=>`<div>${l.s}</div>`).join(''); }

// ================== HUD ==================
function getWeaponDamage(){
  let d = state.weapon.dmg;
  if(state.weapon.enchants){
    for(const e of state.weapon.enchants){
      if(e.type==='dmg') d *= (1+e.val);
    }
  } else if(state.weapon.enchant && state.weapon.enchant.type==='dmg'){
    d *= (1+state.weapon.enchant.val);
  }
  return Math.min(MAX_PLAYER_DMG, d);
}
function getArmorDef(){
  let def = state.armor ? state.armor.def : 0;
  if(state.weapon && state.weapon.enchants){
    for(const e of state.weapon.enchants){
      if(e.type==='armor') def += e.val;
    }
  }
  return def;
}
function getWeaponLifesteal(){
  let ls = 0;
  if(state.weapon.enchants){
    for(const e of state.weapon.enchants) if(e.type==='lifesteal') ls += e.val;
  } else if(state.weapon.enchant && state.weapon.enchant.type==='lifesteal') ls = state.weapon.enchant.val;
  return ls;
}
function getWeaponAtkSpeed(){
  let sp = 0;
  if(state.weapon.enchants){
    for(const e of state.weapon.enchants) if(e.type==='atkspd') sp += e.val;
  }
  return sp;
}
function getWeaponGoldBonus(){
  let g = 0;
  if(state.weapon.enchants){
    for(const e of state.weapon.enchants) if(e.type==='gold') g += e.val;
  }
  return g;
}
function updateHUD(){
  $('floor').textContent = state.floor;
  $('goldTxt').textContent = state.gold;
  $('hpTxt').textContent = Math.max(0,Math.round(state.hero.hp))+'/'+state.hero.maxHp;
  $('hpFill').style.width = clamp(state.hero.hp/state.hero.maxHp*100,0,100)+'%';
  $('stTxt').textContent = Math.round(state.stamina.cur)+'/'+state.stamina.max;
  $('stFill').style.width = clamp(state.stamina.cur/state.stamina.max*100,0,100)+'%';
  let enchNames = '';
  if(state.weapon.enchants && state.weapon.enchants.length){
    enchNames = ' ✦'+state.weapon.enchants.map(e=>e.name).join('/');
  }
  $('weaponLine').textContent = `Меч: ${state.weapon.name} (${Math.round(getWeaponDamage())})${enchNames}`;
}

// ================== КАРТА ==================
const TILE = 48;
function generateMap(){
  const cols = 40, rows = 40;
  const map = [];
  for(let y=0;y<rows;y++){ map[y]=[]; for(let x=0;x<cols;x++) map[y][x]=0; }
  const rooms = [];
  const roomCount = randi(5,8);
  let attempts = 0;
  while(rooms.length < roomCount && attempts < 200){
    attempts++;
    const rw = randi(4,8), rh = randi(4,7);
    const rx = randi(1, cols-rw-2), ry = randi(1, rows-rh-2);
    let overlap = false;
    for(const r of rooms){
      if(rx < r.x+r.w+2 && rx+rw+2 > r.x && ry < r.y+r.h+2 && ry+rh+2 > r.y){ overlap=true; break; }
    }
    if(overlap) continue;
    rooms.push({x:rx, y:ry, w:rw, h:rh});
    for(let y=ry;y<ry+rh;y++) for(let x=rx;x<rx+rw;x++) map[y][x]=1;
  }
  for(let i=1;i<rooms.length;i++){
    const a = rooms[i-1], b = rooms[i];
    const ax = Math.floor(a.x + a.w/2), ay = Math.floor(a.y + a.h/2);
    const bx = Math.floor(b.x + b.w/2), by = Math.floor(b.y + b.h/2);
    let cx = ax, cy = ay;
    while(cx !== bx){ cx += cx<bx?1:-1; if(map[cy] && map[cy][cx]!==undefined) map[cy][cx]=1; }
    while(cy !== by){ cy += cy<by?1:-1; if(map[cy] && map[cy][cx]!==undefined) map[cy][cx]=1; }
  }
  for(let k=0;k<2 && rooms.length>2;k++){
    const a = choice(rooms), b = choice(rooms);
    if(a===b) continue;
    const ax = Math.floor(a.x + a.w/2), ay = Math.floor(a.y + a.h/2);
    const bx = Math.floor(b.x + b.w/2), by = Math.floor(b.y + b.h/2);
    let cx = ax, cy = ay;
    while(cx !== bx){ cx += cx<bx?1:-1; if(map[cy]) map[cy][cx]=1; }
    while(cy !== by){ cy += cy<by?1:-1; if(map[cy]) map[cy][cx]=1; }
  }
  const startRoom = rooms[0];
  let farRoom = rooms[rooms.length-1], farDist = -1;
  for(const r of rooms){
    const d = Math.hypot(r.x-startRoom.x, r.y-startRoom.y);
    if(d>farDist){ farDist=d; farRoom=r; }
  }
  const stairsX = Math.floor(farRoom.x + farRoom.w/2);
  const stairsY = Math.floor(farRoom.y + farRoom.h/2);
  const decor = [];
  for(let i=0;i<randi(8,15);i++){
    const r = choice(rooms);
    const tx = randi(r.x, r.x+r.w-1);
    const ty = randi(r.y, r.y+r.h-1);
    const pos = tileToWorld(tx,ty);
    decor.push({
      x: pos.x + rand(-15,15), y: pos.y + rand(-15,15),
      type: choice(DECOR_TYPES), angle: rand(-0.6,0.6), size: rand(14,24)
    });
  }
  return {
    cols, rows, map, rooms, startRoom, stairsX, stairsY, decor,
    startX: Math.floor(startRoom.x + startRoom.w/2),
    startY: Math.floor(startRoom.y + startRoom.h/2)
  };
}
function tileToWorld(tx,ty){ return {x: tx*TILE + TILE/2, y: ty*TILE + TILE/2}; }
function worldToTile(wx,wy){ return {tx: Math.floor(wx/TILE), ty: Math.floor(wy/TILE)}; }
function isWallAt(wx,wy){
  const {tx,ty} = worldToTile(wx,wy);
  const m = state.map;
  if(!m) return true;
  if(tx<0||ty<0||tx>=m.cols||ty>=m.rows) return true;
  return m.map[ty][tx]===0;
}
function canEntityMoveTo(x,y,w,h){
  const pad = 2;
  return !isWallAt(x+pad,y+pad) && !isWallAt(x+w-pad,y+pad) &&
         !isWallAt(x+pad,y+h-pad) && !isWallAt(x+w-pad,y+h-pad);
}
function isEntityInWall(e){ return isWallAt(e.x + e.w/2, e.y + e.h/2); }
function unstickEntity(e){
  if(!isEntityInWall(e)) return false;
  const {tx,ty} = worldToTile(e.x + e.w/2, e.y + e.h/2);
  for(let r=1;r<=5;r++){
    for(let dy=-r;dy<=r;dy++){
      for(let dx=-r;dx<=r;dx++){
        if(Math.abs(dx)!==r && Math.abs(dy)!==r) continue;
        const nx = tx+dx, ny = ty+dy;
        if(state.map.map[ny] && state.map.map[ny][nx]===1){
          const pos = tileToWorld(nx,ny);
          e.x = pos.x - e.w/2;
          e.y = pos.y - e.h/2;
          return true;
        }
      }
    }
  }
  return false;
}
function tryMove(e, dx, dy){
  let moved = false;
  const nx = e.x + dx;
  if(canEntityMoveTo(nx, e.y, e.w, e.h)){ e.x = nx; moved = true; }
  const ny = e.y + dy;
  if(canEntityMoveTo(e.x, ny, e.w, e.h)){ e.y = ny; moved = true; }
  return moved;
}
function getEnemyDmgMultiplier(){
  const tens = Math.floor(state.floor / 10);
  return Math.pow(ENEMY_DMG_GROWTH, tens);
}

// ================== ЗАПУСК ЭТАЖА ==================
function startFloor(){
  const m = generateMap();
  state.map = m;
  state.worldW = m.cols*TILE;
  state.worldH = m.rows*TILE;
  state.enemies=[]; state.chests=[]; state.traps=[]; state.boss=null;
  state.groundItems=[]; state.projectiles=[];
  state.decor = m.decor || [];
  state.roomCleared=false;
  state.unstickTimer=0;
  state.swordTargetCache={enemy:null, timer:0};

  const sp = tileToWorld(m.startX, m.startY);
  state.hero.x = sp.x - state.hero.w/2;
  state.hero.y = sp.y - state.hero.h/2;
  state.facing = {x:0,y:1};
  state.swordAngle = Math.PI/2;

  const st = tileToWorld(m.stairsX, m.stairsY);
  state.stairs = {x: st.x - 24, y: st.y - 24, w: 48, h: 48};

  const isBoss = state.floor % 10 === 0;
  const dmgMult = getEnemyDmgMultiplier();

  if(isBoss){
    const idx = clamp(Math.floor(state.floor/10)-1, 0, BOSSES.length-1);
    const b = BOSSES[idx];
    const mult = 1 + (state.floor-10)*0.03;
    state.boss = {
      x: st.x - 35, y: st.y - 100, w: 70, h: 70,
      hp: b.hp*mult, maxHp: b.hp*mult,
      dmg: Math.min(MAX_ENEMY_DMG, b.dmg*mult*dmgMult),
      name: b.name, color: b.color, boss: true, hitFlash: 0, atkTimer:0, atkDelay:0.4,
      throwTimer: 3, throwCooldown: 3
    };
    logMsg('⚠ БОСС: '+b.name); flash('БОСС: '+b.name);
    playMusic('boss');
  } else {
    const roomsForSpawn = m.rooms.slice(1);
    const perRoom = 1 + Math.floor(state.floor/8);
    for(const r of roomsForSpawn){
      const cnt = randi(1, Math.min(3, perRoom));
      for(let i=0;i<cnt;i++){
        if(state.enemies.length >= MAX_ENEMIES) break;
        const tx = randi(r.x+1, r.x+r.w-2);
        const ty = randi(r.y+1, r.y+r.h-2);
        const pos = tileToWorld(tx,ty);
        const tier = 1 + state.floor*0.15;
        state.enemies.push({
          x: pos.x - 15, y: pos.y - 15, w: 30, h: 30,
          hp: (18 + state.floor*4)*tier*0.5,
          maxHp: (18 + state.floor*4)*tier*0.5,
          dmg: Math.min(MAX_ENEMY_DMG, (5 + state.floor*1.5) * dmgMult),
          speed: 40 + Math.min(120, state.floor*1.5),
          color: choice(['#a44','#4a4','#44a','#a4a','#aa4']),
          boss: false, hitFlash: 0, atkTimer:0, atkDelay:0.4
        });
      }
    }
    const chestRooms = m.rooms.slice(1);
    const chestCount = randi(1, Math.min(3, chestRooms.length));
    for(let i=0;i<chestCount;i++){
      const r = chestRooms[i % chestRooms.length];
      const tx = randi(r.x+1, r.x+r.w-2), ty = randi(r.y+1, r.y+r.h-2);
      const pos = tileToWorld(tx,ty);
      state.chests.push({x:pos.x-17, y:pos.y-15, w:34, h:30, opened:false});
    }
    if(Math.random()<0.75){
      const tcount = randi(1,3);
      for(let i=0;i<tcount;i++){
        for(let tries=0;tries<50;tries++){
          const tx = randi(1,m.cols-2), ty = randi(1,m.rows-2);
          if(m.map[ty][tx]!==1) continue;
          let inRoom = false;
          for(const r of m.rooms) if(tx>=r.x&&tx<r.x+r.w&&ty>=r.y&&ty<r.y+r.h){ inRoom=true; break; }
          if(inRoom) continue;
          const pos = tileToWorld(tx,ty);
          state.traps.push({x:pos.x-18, y:pos.y-15, w:36, h:30, type:choice(TRAPS), triggered:false});
          break;
        }
      }
    }
    playMusic('dungeon');
  }
  updateHUD();
  autoSave();
}

// ================== ЛУТ ==================
function rollRarity(){
  const total = Object.values(RARITY).reduce((s,r)=>s+r.weight,0);
  let n = Math.random()*total;
  for(const k in RARITY){ n -= RARITY[k].weight; if(n<=0) return k; }
  return 'common';
}
function openChest(chest){
  chest.opened = true;
  state.questChests = (state.questChests||0) + 1;
  const roll = Math.random(); let got = [];
  const rar = rollRarity(); const rm = RARITY[rar].mult;

  if(Math.random() < 0.01){
    const it = {type:'weapon', name:GOD_ITEM.name, dmg:GOD_ITEM.dmg, rarity:'god', icon:'✨', enchants:[]};
    if(addItem(it)) got.push('✨ БОЖЕСТВЕННЫЙ КЛИНОК!');
    flash('✨✨ БОЖЕСТВЕННЫЙ КЛИНОК! ✨✨');
    logMsg('✨ ВЫ НАШЛИ БОЖЕСТВЕННЫЙ КЛИНОК!');
  } else if(roll < 0.30){
    const base = choice(WEAPONS);
    const dmg = Math.min(MAX_PLAYER_DMG, Math.round(base.dmg * (0.7 + state.floor*0.06) * rm));
    const w = {type:'weapon', name: base.name + (rar!=='common'?` [${RARITY[rar].name}]`:''), dmg, rarity: rar, enchants:[]};
    if(addItem(w)) got.push('⚔ '+w.name); else got.push('(инвентарь полон)');
  } else if(roll < 0.45){
    const base = choice(ARMOR_TYPES);
    const def = Math.round(base.def * (0.8 + state.floor*0.05) * rm);
    const it = {type:'armor', name: base.name + (rar!=='common'?` [${RARITY[rar].name}]`:''), def, rarity: rar, icon:'🛡️'};
    if(addItem(it)) got.push('🛡️ '+it.name);
  } else if(roll < 0.60){
    const e = choice(ENCHANTS);
    const it = {type:'enchant', name:'Свиток: '+e.name, rarity: rar, enchant:e};
    if(addItem(it)) got.push('✨ '+it.name);
  } else if(roll < 0.70){
    const extra = randi(1,2);
    const it = {type:'backpack', name:'Рюкзак (+'+extra+')', rarity: rar, extra};
    if(addItem(it)) got.push('🎒 '+it.name);
  } else if(roll < 0.90){
    const healBase = choice(HEAL_ITEMS);
    const healAmt = Math.round(healBase.heal * (1 + state.floor*0.04));
    const it = {type:'heal', name:healBase.name, heal: healAmt, rarity: rar, icon: healBase.icon};
    if(addItem(it)) got.push(healBase.icon+' '+it.name+' (+'+healAmt+')');
  } else {
    const val = Math.round(randi(15,40) * (1+state.floor*0.1));
    const it = {type:'valuable', name:'Драгоценность', rarity: rar, value: val, icon:'💎'};
    if(addItem(it)) got.push('💎 '+it.name);
  }
  flash('Сундук: '+got.join(', ')); logMsg('Сундук: '+got.join(', '));
  renderInventory(); checkQuests(); autoSave();
}
function dropFromEnemy(enemy){
  const r = Math.random();
  const goldBonus = 1 + getWeaponGoldBonus();
  if(r < 0.30){
    const healBase = choice(HEAL_ITEMS);
    const healAmt = Math.round(healBase.heal * (1 + state.floor*0.03));
    state.groundItems.push({
      x: enemy.x + enemy.w/2 - 14, y: enemy.y + enemy.h/2 - 14,
      w: 28, h: 28, type:'heal', name: healBase.name,
      heal: healAmt, rarity: healBase.rarity, icon: healBase.icon, bob: 0, life: LOOT_DESPAWN_TIME
    });
  } else if(r < 0.42){
    const e = choice(ENCHANTS);
    state.groundItems.push({
      x: enemy.x + enemy.w/2 - 14, y: enemy.y + enemy.h/2 - 14,
      w: 28, h: 28, type:'enchant', name:'Свиток: '+e.name,
      rarity: 'rare', enchant: e, icon:'✨', bob: 0, life: LOOT_DESPAWN_TIME
    });
  } else if(r < 0.50){
    const g = Math.round(randi(2,8) * goldBonus);
    state.gold += g; state.questGold += g;
  }
}

// ================== БОЙ ==================
function hasLineOfSight(x1,y1,x2,y2){
  const steps = Math.ceil(Math.hypot(x2-x1, y2-y1) / (TILE/2));
  if(steps <= 0) return true;
  for(let i=1;i<steps;i++){
    const t = i/steps;
    if(isWallAt(x1 + (x2-x1)*t, y1 + (y2-y1)*t)) return false;
  }
  return true;
}
function rollCrit(){
  const lvl = state.abilities.crit||0;
  if(lvl <= 0) return false;
  return Math.random() < lvl * 0.08;
}
function attack(){
  if(!state.gameActive || state.paused) return;
  const now = performance.now();
  let cooldown = 400;
  const atkSpdBonus = getWeaponAtkSpeed();
  if(atkSpdBonus > 0) cooldown *= (1-atkSpdBonus);
  if(now - state.lastAtk < cooldown) return;
  state.lastAtk = now; state.swing = 8;

  const range = 78;
  const hx = state.hero.x + state.hero.w/2;
  const hy = state.hero.y + state.hero.h/2;

  let target = null, best = Infinity;
  const allEnemies = state.boss ? [state.boss, ...state.enemies] : state.enemies;
  for(const e of allEnemies){
    const dx = (e.x + e.w/2) - hx;
    const dy = (e.y + e.h/2) - hy;
    const d = Math.hypot(dx,dy);
    if(d < range + (e.w/2) && d < best){
      if(hasLineOfSight(hx, hy, e.x + e.w/2, e.y + e.h/2)){ best = d; target = e; }
    }
  }
  playHitSound('player');
  if(target){
    let dmg = getWeaponDamage() * rand(0.85,1.15);
    const isCrit = rollCrit();
    if(isCrit) dmg *= 2;
    dmg = Math.min(MAX_PLAYER_DMG, dmg);
    target.hp -= dmg; target.hitFlash = 10;
    logMsg((isCrit?'КРИТ! ':'Удар: ')+Math.round(dmg));
    playDamageSound(target.boss ? 'boss' : 'enemy');
    const ls = getWeaponLifesteal();
    if(ls > 0){
      const cap = state.hero.maxHp + MAX_BONUS_HP;
      state.hero.hp = Math.min(cap, state.hero.hp + dmg * ls);
    }
    if(target.hp <= 0){
      handleEnemyDeath(target);
    }
  }
}
function handleEnemyDeath(target){
  if(target.boss){
    logMsg('🏆 БОСС ПОВЕРЖЕН: '+target.name); flash('БОСС ПОВЕРЖЕН!');
    state.boss = null; state.roomCleared = true;
    state.questBosses++;
    for(let k=0;k<3;k++) giveBossLoot();
    state.gold += Math.round((50 + state.floor*5) * (1+getWeaponGoldBonus()));
    checkQuests();
    setTimeout(()=>{ state.floor++; state.questFloors++; checkQuests(); startFloor(); }, 1300);
  } else {
    const deadEnemy = target;
    state.enemies = state.enemies.filter(e=>e!==target);
    state.questKills++;
    const g = Math.round(randi(1,4) * (1+getWeaponGoldBonus()));
    state.gold += g; state.questGold += g;
    dropFromEnemy(deadEnemy);
    checkQuests();
  }
}
function giveBossLoot(){
  const rar = Math.random()<0.5 ? 'epic' : (Math.random()<0.5?'legend':'rare');
  const rm = RARITY[rar].mult;
  const roll = Math.random();
  if(roll<0.35){
    const base = choice(WEAPONS);
    const dmg = Math.min(MAX_PLAYER_DMG, Math.round(base.dmg * (1+state.floor*0.08) * rm));
    const w = {type:'weapon', name: base.name + ` [${RARITY[rar].name}]`, dmg, rarity:rar, enchants:[]};
    if(addItem(w)) flash('Награда: '+w.name);
  } else if(roll<0.60){
    const base = choice(ARMOR_TYPES);
    const def = Math.round(base.def * (1+state.floor*0.05) * rm);
    const it = {type:'armor', name: base.name + ` [${RARITY[rar].name}]`, def, rarity:rar, icon:'🛡️'};
    if(addItem(it)) flash('Награда: '+it.name);
  } else if(roll<0.75){
    const e = choice(ENCHANTS);
    const it = {type:'enchant', name:'Свиток: '+e.name, rarity:rar, enchant:e};
    if(addItem(it)) flash('Награда: '+it.name);
  } else {
    const healBase = choice(HEAL_ITEMS);
    const healAmt = Math.round(healBase.heal * (1+state.floor*0.06) * 2);
    const it = {type:'heal', name:healBase.name, heal:healAmt, rarity:'legend', icon:healBase.icon};
    if(addItem(it)) flash('Награда: '+it.name+' (+'+healAmt+')');
  }
  renderInventory();
}

// ================== СПОСОБНОСТИ ==================
function getAbilityCost(ability){
  const lvl = state.abilities[ability.id]||0;
  return Math.floor(ability.baseCost * Math.pow(ability.costMult, lvl));
}
function renderAbilities(){
  let html='';
  for(const ab of ABILITIES){
    const lvl = state.abilities[ab.id]||0;
    const maxed = lvl >= ab.maxLevel;
    const cost = getAbilityCost(ab);
    html += `<div class="ability-item ${maxed?'maxed':''}">
      <b>${ab.name}</b> <span style="float:right;color:#fa0">ур. ${lvl}/${ab.maxLevel}</span>
      <div style="color:#9a9;font-size:11px;margin-top:3px">${ab.desc}</div>
      <div style="color:#c6f;font-size:11px;margin-top:3px">${lvl>0?ab.effect(lvl):'не изучено'}</div>
      ${!maxed ? `<button class="btn" style="border-color:#a80;color:#fc0" onclick="upgradeAbility('${ab.id}')">💰 Улучшить (${cost})</button>` : '<div style="color:#4d4;font-size:11px;margin-top:3px">✅ МАКС</div>'}
    </div>`;
  }
  $('abilitiesList').innerHTML = html;
}
function upgradeAbility(id){
  const ab = ABILITIES.find(a=>a.id===id); if(!ab) return;
  const lvl = state.abilities[id]||0;
  if(lvl >= ab.maxLevel){ flash('Максимальный уровень!'); return; }
  const cost = getAbilityCost(ab);
  if(state.gold < cost){ flash('Не хватает золота!'); return; }
  state.gold -= cost;
  state.abilities[id] = lvl + 1;
  flash('Способность улучшена: '+ab.name+' ур.'+(lvl+1));
  renderAbilities(); updateHUD(); autoSave();
}
function useDash(){
  if(!state.gameActive || state.paused) return;
  const lvl = state.abilities.dash||0;
  if(lvl <= 0){ flash('Рывок не изучен!'); return; }
  if(state.abilityCooldowns.dash > 0){ flash('Рывок на перезарядке!'); return; }
  const dist = 100 + lvl*30;
  const cd = 5 - lvl*0.6;
  const dx = state.facing.x || 0;
  const dy = state.facing.y || 0;
  const len = Math.hypot(dx,dy) || 1;
  const step = 8;
  const steps = Math.floor(dist/step);
  for(let i=0;i<steps;i++){
    if(!tryMove(state.hero, dx/len*step, dy/len*step)) break;
  }
  state.abilityCooldowns.dash = cd;
  state.dashAnim = 0.3;
  playHitSound('player');
  flash('💨 Рывок!');
}
function useMega(){
  if(!state.gameActive || state.paused) return;
  const lvl = state.abilities.mega||0;
  if(lvl <= 0){ flash('Мега удар не изучен!'); return; }
  if(state.abilityCooldowns.mega > 0){ flash('Мега удар на перезарядке!'); return; }
  const dmg = Math.min(1000, 500 + lvl*100);
  const cd = Math.max(5, 15 - lvl*2);
  const hx = state.hero.x + state.hero.w/2;
  const hy = state.hero.y + state.hero.h/2;
  const radius = 150;
  const allEnemies = state.boss ? [state.boss, ...state.enemies] : state.enemies;
  let hitCount = 0;
  for(const e of [...allEnemies]){
    const d = Math.hypot((e.x+e.w/2)-hx, (e.y+e.h/2)-hy);
    if(d < radius){
      e.hp -= dmg;
      e.hitFlash = 15;
      hitCount++;
      if(e.hp <= 0) handleEnemyDeath(e);
    }
  }
  state.abilityCooldowns.mega = cd;
  state.megaAnim = 0.5;
  playDamageSound('boss');
  flash('💥 МЕГА УДАР! Попало: '+hitCount);
  logMsg('💥 Мега удар: '+Math.round(dmg)+' урона по '+hitCount+' врагам');
  autoSave();
}

// ================== МАГАЗИН ==================
const SHOP_ITEMS = [
  {id:'regen', name:'Регенерация +1 HP/30с', max:10, baseCost:50, desc:'+1 HP каждые 30 сек'},
  {id:'maxhp', name:'Макс. HP +20', max:5, baseCost:80, desc:'+20 к максимальному HP (макс +100)'},
  {id:'stamina', name:'Макс. стамина +20', max:5, baseCost:60, desc:'+20 к стамине'},
  {id:'regenburst', name:'Быстрая регенерация', max:3, baseCost:150, desc:'Снижает интервал регенерации'},
];
function getShopCost(item){
  const lvl = getShopLevel(item.id);
  return Math.floor(item.baseCost * Math.pow(1.5, lvl));
}
function getShopLevel(id){
  if(id==='regen') return state.buffs.regenLevel||0;
  if(id==='maxhp') return state.buffs.maxhpLevel||0;
  if(id==='stamina') return state.buffs.staminaLevel||0;
  if(id==='regenburst') return state.buffs.regenburstLevel||0;
  return 0;
}
function renderShop(){
  $('shopGold').textContent = state.gold;
  let html='';
  for(const item of SHOP_ITEMS){
    const lvl = getShopLevel(item.id);
    const cost = getShopCost(item);
    const maxed = lvl >= item.max;
    html += `<div class="shop-item ${maxed?'maxed':''}" onclick="buyShop('${item.id}')">
      <b>${item.name}</b> <span style="float:right;color:#fa0">ур. ${lvl}/${item.max}</span>
      <div style="font-size:10px;color:#9a9;margin-top:2px">${item.desc}</div>
      <div style="margin-top:3px;color:#fc0">💰 ${maxed?'МАКС':cost+' золота'}</div>
    </div>`;
  }
  $('shopList').innerHTML = html;
}
function buyShop(id){
  const item = SHOP_ITEMS.find(i=>i.id===id); if(!item) return;
  const lvl = getShopLevel(id);
  if(lvl >= item.max){ flash('Максимальный уровень!'); return; }
  const cost = getShopCost(item);
  if(state.gold < cost){ flash('Не хватает золота!'); return; }
  state.gold -= cost;
  if(id==='regen') state.buffs.regenLevel = lvl+1;
  else if(id==='maxhp'){ state.buffs.maxhpLevel = lvl+1; state.hero.maxHp += 20; state.hero.hp += 20; }
  else if(id==='stamina'){ state.buffs.staminaLevel = lvl+1; state.stamina.max += 20; state.stamina.cur += 20; }
  else if(id==='regenburst') state.buffs.regenburstLevel = lvl+1;
  flash('Куплено: '+item.name);
  renderShop(); updateHUD(); autoSave();
}

// ================== ОБНОВЛЕНИЕ ==================
let lastFrame = performance.now();
function update(dt){
  if(!state.gameActive || state.paused || state.loading) return;

  if(state.abilityCooldowns.dash > 0) state.abilityCooldowns.dash -= dt;
  if(state.abilityCooldowns.mega > 0) state.abilityCooldowns.mega -= dt;
  if(state.dashAnim > 0) state.dashAnim -= dt;
  if(state.megaAnim > 0) state.megaAnim -= dt;

  let regenInterval = 30;
  const burstLvl = state.buffs.regenburstLevel||0;
  if(burstLvl > 0) regenInterval = 30 / (1 + burstLvl*0.5);
  const regenAbilityLvl = state.abilities.regen||0;
  if(regenAbilityLvl > 0) regenInterval *= (1 - regenAbilityLvl*0.10);
  const regenAmount = 1 + (state.buffs.regenLevel||0);
  if(state.hero.hp < state.hero.maxHp){
    state.regenTimer += dt;
    if(state.regenTimer >= regenInterval){
      state.regenTimer -= regenInterval;
      state.hero.hp = Math.min(state.hero.maxHp, state.hero.hp + regenAmount);
    }
  } else state.regenTimer = 0;

  const baseSpeed = 130;
  const sprintMult = 1.8;
  let dx=0, dy=0;
  if(state.keys[keyFor('left')]||state.keys['arrowleft']) dx-=1;
  if(state.keys[keyFor('right')]||state.keys['arrowright']) dx+=1;
  if(state.keys[keyFor('up')]||state.keys['arrowup']) dy-=1;
  if(state.keys[keyFor('down')]||state.keys['arrowdown']) dy+=1;
  if(state.joystick.active){ dx += state.joystick.dx; dy += state.joystick.dy; }

  const wantSprint = state.keys[keyFor('sprint')] || state.sprintHeld;
  const moving = (dx||dy);
  let isSprinting = false;
  if(wantSprint && moving && state.stamina.cur > 0){
    isSprinting = true;
    state.stamina.cur = Math.max(0, state.stamina.cur - 25*dt);
  } else if(!wantSprint){
    state.stamina.cur = Math.min(state.stamina.max, state.stamina.cur + 15*dt);
  }
  const speed = isSprinting ? baseSpeed * sprintMult : baseSpeed;

  if(moving){
    const len = Math.hypot(dx,dy);
    if(len>1){ dx/=len; dy/=len; }
    state.facing.x = dx; state.facing.y = dy;
    tryMove(state.hero, dx*speed*dt, dy*speed*dt);
  }

  state.unstickTimer += dt;
  if(state.unstickTimer > 0.5){
    state.unstickTimer = 0;
    if(isEntityInWall(state.hero)) unstickEntity(state.hero);
  }

  if(state.keys[keyFor('attack')]) attack();

  if(state.msgTimer>0){ state.msgTimer-=dt*60; if(state.msgTimer<=0) $('overlayMsg').style.display='none'; }
  if(state.swing>0) state.swing -= dt*60;

  const targetCamX = state.hero.x + state.hero.w/2 - W/2;
  const targetCamY = state.hero.y + state.hero.h/2 - H/2;
  camera.x += (targetCamX - camera.x) * Math.min(1, dt*8);
  camera.y += (targetCamY - camera.y) * Math.min(1, dt*8);
  camera.x = clamp(camera.x, 0, Math.max(0, state.worldW - W));
  camera.y = clamp(camera.y, 0, Math.max(0, state.worldH - H));

  const allEnemies = state.boss ? [state.boss, ...state.enemies] : state.enemies;
  for(const e of allEnemies){
    if(e.hitFlash>0) e.hitFlash--;
    const edx = (state.hero.x + state.hero.w/2) - (e.x + e.w/2);
    const edy = (state.hero.y + state.hero.h/2) - (e.y + e.h/2);
    const dist = Math.hypot(edx,edy);
    if(dist < 600 && dist > 5){
      const sp = e.speed||60;
      const step = sp * dt;
      tryMove(e, edx/dist*step, edy/dist*step);
    }
    if(dist < 45 && !e.boss){
      if(!e.atkTimer) e.atkTimer=0;
      e.atkTimer -= dt;
      if(e.atkTimer<=0){
        e.atkTimer = e.atkDelay || 0.4;
        let dmg = e.dmg * rand(0.85,1.15);
        const def = getArmorDef();
        dmg = Math.max(1, dmg - def);
        dmg = Math.min(MAX_ENEMY_DMG, dmg);
        state.hero.hp -= dmg;
        logMsg('Враг бьёт: '+Math.round(dmg));
        playDamageSound('player');
        if(state.hero.hp <= 0){ heroDie(); return; }
      }
    }
  }

  if(state.boss){
    const b = state.boss;
    if(b.hitFlash>0) b.hitFlash--;
    const bdx = (state.hero.x + state.hero.w/2) - (b.x + b.w/2);
    const bdy = (state.hero.y + state.hero.h/2) - (b.y + b.h/2);
    const bdist = Math.hypot(bdx,bdy);
    if(bdist > 80){
      const sp = 60;
      tryMove(b, bdx/bdist*sp*dt, bdy/bdist*sp*dt);
    }
    if(bdist < 70){
      if(!b.atkTimer) b.atkTimer=0;
      b.atkTimer -= dt;
      if(b.atkTimer<=0){
        b.atkTimer = 0.4;
        let dmg = b.dmg * rand(0.85,1.15);
        dmg = Math.max(1, dmg - getArmorDef());
        dmg = Math.min(MAX_ENEMY_DMG, dmg);
        state.hero.hp -= dmg;
        logMsg('БОСС бьёт: '+Math.round(dmg));
        playDamageSound('player');
        if(state.hero.hp <= 0){ heroDie(); return; }
      }
    }
    b.throwTimer -= dt;
    if(b.throwTimer <= 0 && bdist > 100 && bdist < 500){
      b.throwTimer = b.throwCooldown || 3;
      const item = choice(BOSS_THROW_ITEMS);
      state.projectiles.push({
        x: b.x + b.w/2, y: b.y + b.h/2,
        vx: bdx/bdist * 280, vy: bdy/bdist * 280,
        w: 24, h: 24, life: 3, item: item,
        icon: item==='меч'?'⚔':item==='топор'?'🪓':'💀',
        dmg: b.dmg * 0.8
      });
      logMsg('БОСС бросает: '+item+'!');
    }
  }

  for(let i=state.projectiles.length-1;i>=0;i--){
    const p = state.projectiles[i];
    p.x += p.vx * dt;
    p.y += p.vy * dt;
    p.life -= dt;
    if(p.life <= 0 || isWallAt(p.x, p.y)){
      state.projectiles.splice(i,1); continue;
    }
    const hx = state.hero.x + state.hero.w/2;
    const hy = state.hero.y + state.hero.h/2;
    if(Math.hypot(hx - p.x, hy - p.y) < 28){
      const raw = p.dmg || 10;
      const dmg = Math.min(MAX_ENEMY_DMG, Math.max(1, raw - getArmorDef()));
      state.hero.hp -= dmg;
      logMsg('Снаряд босса: -'+Math.round(dmg));
      flash('💥 -'+Math.round(dmg));
      playDamageSound('player');
      state.projectiles.splice(i,1);
      if(state.hero.hp <= 0){ heroDie(); return; }
    }
  }

  if(state.unstickTimer === 0){
    for(const e of allEnemies){
      if(e.x > camera.x-100 && e.x < camera.x+W+100 && e.y > camera.y-100 && e.y < camera.y+H+100){
        if(isEntityInWall(e)) unstickEntity(e);
      }
    }
  }

  for(const c of state.chests){
    if(c.opened) continue;
    const cdx = (state.hero.x+state.hero.w/2)-(c.x+c.w/2);
    const cdy = (state.hero.y+state.hero.h/2)-(c.y+c.h/2);
    if(Math.hypot(cdx,cdy) < 42) openChest(c);
  }

  for(let i=state.groundItems.length-1;i>=0;i--){
    const g = state.groundItems[i];
    g.bob += dt*4;
    if(g.life !== undefined){
      g.life -= dt;
      if(g.life <= 0){ state.groundItems.splice(i,1); continue; }
    }
    const gdx = (state.hero.x+state.hero.w/2)-(g.x+g.w/2);
    const gdy = (state.hero.y+state.hero.h/2)-(g.y+g.h/2);
    if(Math.hypot(gdx,gdy) < 36){
      if(g.type==='heal'){
        const cap = state.hero.maxHp + MAX_BONUS_HP;
        state.hero.hp = Math.min(cap, state.hero.hp + g.heal);
        flash('+'+g.heal+' HP');
        state.groundItems.splice(i,1); autoSave();
      } else {
        if(state.inventory.length >= state.backpackSlots) continue;
        const asItem = {...g}; delete asItem.bob; delete asItem.life;
        if(addItem(asItem)){
          flash('Подобрано: '+g.name);
          state.groundItems.splice(i,1);
          renderInventory(); autoSave();
        }
      }
    }
  }

  for(const t of state.traps){
    if(t.triggered) continue;
    const tdx = (state.hero.x+state.hero.w/2)-(t.x+t.w/2);
    const tdy = (state.hero.y+state.hero.h/2)-(t.y+t.h/2);
    if(Math.hypot(tdx,tdy) < 38){
      t.triggered = true;
      if(t.type==='Стрелы'){
        let dmg = 8 + state.floor*2;
        dmg = Math.max(1, dmg - getArmorDef());
        dmg = Math.min(MAX_ENEMY_DMG, dmg);
        state.hero.hp -= dmg;
        logMsg('Ловушка: стрелы! -'+Math.round(dmg)); flash('💥 Стрелы! -'+Math.round(dmg));
        playDamageSound('player');
        if(state.hero.hp<=0){ heroDie(); return; }
      } else {
        const n = Math.min(2, MAX_ENEMIES - state.enemies.length);
        let spawnedCount = 0;
        for(let i=0;i<n;i++){
          for(let tries=0;tries<10;tries++){
            const ox = t.x + rand(-60,60), oy = t.y + rand(-60,60);
            if(canEntityMoveTo(ox, oy, 30, 30)){
              state.enemies.push({
                x:ox, y:oy, w:30, h:30,
                hp: 15+state.floor*3, maxHp:15+state.floor*3,
                dmg: Math.min(MAX_ENEMY_DMG, (4+state.floor*1.2) * getEnemyDmgMultiplier()),
                speed:50+Math.min(120,state.floor),
                color:'#c55', boss:false, hitFlash:0, atkTimer:0, atkDelay:0.4
              });
              spawnedCount++;
              break;
            }
          }
        }
        logMsg('Ловушка: '+spawnedCount+' монстров!'); flash('👹 Монстры!');
      }
    }
  }

  if(state.stairs && !state.boss){
    const sdx = (state.hero.x+state.hero.w/2)-(state.stairs.x+state.stairs.w/2);
    const sdy = (state.hero.y+state.hero.h/2)-(state.stairs.y+state.stairs.h/2);
    if(Math.hypot(sdx,sdy) < 40){
      state.floor++;
      state.questFloors++;
      checkQuests();
      startFloor();
      flash('Спуск на этаж '+state.floor);
    }
  }

  updateSwordAngle();
  updateHUD();
}

function updateSwordAngle(){
  const hx = state.hero.x + state.hero.w/2;
  const hy = state.hero.y + state.hero.h/2;
  const sightRange = 280;
  state.swordTargetCache.timer -= 1/60;
  let nearestVisible = state.swordTargetCache.enemy;
  if(state.swordTargetCache.timer <= 0){
    state.swordTargetCache.timer = 0.3;
    nearestVisible = null;
    let best = Infinity;
    const allEnemies = state.boss ? [state.boss, ...state.enemies] : state.enemies;
    const candidates = [];
    for(const e of allEnemies){
      const ex = e.x + e.w/2, ey = e.y + e.h/2;
      const d = Math.hypot(ex-hx, ey-hy);
      if(d < sightRange) candidates.push({e, d});
    }
    candidates.sort((a,b)=>a.d-b.d);
    for(let i=0;i<Math.min(3, candidates.length);i++){
      const c = candidates[i];
      if(hasLineOfSight(hx, hy, c.e.x+c.e.w/2, c.e.y+c.e.h/2)){
        nearestVisible = c.e;
        break;
      }
    }
    state.swordTargetCache.enemy = nearestVisible;
  }
  let targetAngle;
  if(nearestVisible){
    targetAngle = Math.atan2((nearestVisible.y+nearestVisible.h/2)-hy, (nearestVisible.x+nearestVisible.w/2)-hx);
  } else if(state.facing.x !== 0 || state.facing.y !== 0){
    targetAngle = Math.atan2(state.facing.y, state.facing.x);
  } else {
    targetAngle = state.swordAngle;
  }
  let diff = targetAngle - state.swordAngle;
  while(diff > Math.PI) diff -= Math.PI*2;
  while(diff < -Math.PI) diff += Math.PI*2;
  state.swordAngle += diff * 0.25;
}

function heroDie(){
  flash('💀 ВЫ ПОГИБЛИ...'); logMsg('Герой погиб');
  state.hero.hp = 0; updateHUD();
  setTimeout(()=>{
    state.floor = 1;
    state.hero.maxHp = 100; state.hero.hp = 100;
    state.weapon = {name:'Ржавый клинок', dmg:5, enchant:null, enchants:[]};
    state.armor = null;
    state.inventory = []; state.backpackSlots = 10;
    state.gold = 0;
    state.stamina = {cur:100,max:100};
    state.buffs = {regenLevel: state.buffs.regenLevel||0, regenburstLevel: state.buffs.regenburstLevel||0, maxhpLevel:0, staminaLevel:0};
    state.abilityCooldowns = {dash:0, mega:0};
    startFloor(); flash('Возрождение. Бафы и способности сохранены!');
  }, 1800);
}

// ================== РЕНДЕР ==================
function draw(){
  ctx.clearRect(0,0,W,H);
  const g = ctx.createLinearGradient(0,0,0,H);
  g.addColorStop(0,'#151520'); g.addColorStop(1,'#0a0a10');
  ctx.fillStyle = g; ctx.fillRect(0,0,W,H);

  if(!state.map || !state.gameActive || state.loading){ return; }

  ctx.save();
  ctx.translate(-camera.x, -camera.y);

  const m = state.map;
  const c0x = Math.max(0, Math.floor(camera.x/TILE)-1);
  const c0y = Math.max(0, Math.floor(camera.y/TILE)-1);
  const c1x = Math.min(m.cols, Math.ceil((camera.x+W)/TILE)+1);
  const c1y = Math.min(m.rows, Math.ceil((camera.y+H)/TILE)+1);

  for(let y=c0y;y<c1y;y++){
    for(let x=c0x;x<c1x;x++){
      const t = m.map[y][x];
      const px = x*TILE, py = y*TILE;
      if(t===0){
        ctx.fillStyle = '#1a1a24'; ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle = '#2a2a38'; ctx.fillRect(px+2,py+2,TILE-4,TILE-4);
        ctx.strokeStyle = '#0a0a12'; ctx.strokeRect(px,py,TILE,TILE);
        ctx.strokeStyle = 'rgba(0,0,0,.4)';
        ctx.beginPath();
        ctx.moveTo(px, py+TILE/2); ctx.lineTo(px+TILE, py+TILE/2);
        ctx.moveTo(px+TILE/2, py); ctx.lineTo(px+TILE/2, py+TILE/2);
        ctx.moveTo(px+TILE/4, py+TILE/2); ctx.lineTo(px+TILE/4, py+TILE);
        ctx.moveTo(px+TILE*0.75, py+TILE/2); ctx.lineTo(px+TILE*0.75, py+TILE);
        ctx.stroke();
      } else {
        ctx.fillStyle = (x+y)%2===0 ? '#24242e' : '#20202a';
        ctx.fillRect(px,py,TILE,TILE);
        ctx.strokeStyle = 'rgba(80,60,120,.12)';
        ctx.strokeRect(px,py,TILE,TILE);
      }
    }
  }

  for(const d of (state.decor||[])){
    if(d.x < camera.x - 30 || d.x > camera.x + W + 30 ||
       d.y < camera.y - 30 || d.y > camera.y + H + 30) continue;
    ctx.save();
    ctx.translate(d.x, d.y);
    ctx.rotate(d.angle);
    if(d.type === 'bones'){
      ctx.strokeStyle = '#c8c0a0'; ctx.lineWidth = 2.5;
      ctx.beginPath(); ctx.moveTo(-d.size/2,0); ctx.lineTo(d.size/2,0);
      ctx.moveTo(-d.size/2, -3); ctx.lineTo(-d.size/2, 3);
      ctx.moveTo(d.size/2, -3); ctx.lineTo(d.size/2, 3);
      ctx.stroke();
    } else if(d.type === 'liana'){
      ctx.strokeStyle = '#3a6'; ctx.lineWidth = 2;
      ctx.beginPath();
      for(let i=0;i<=d.size;i+=4) ctx.lineTo(Math.sin(i/4)*3, i);
      ctx.stroke();
      ctx.fillStyle = '#4a7';
      ctx.beginPath(); ctx.arc(Math.sin(d.size/4)*3, d.size, 3, 0, Math.PI*2); ctx.fill();
    } else if(d.type === 'broken_sword'){
      ctx.strokeStyle = '#888'; ctx.lineWidth = 2.5;
      ctx.beginPath(); ctx.moveTo(-d.size/2, 0); ctx.lineTo(d.size/2*0.6, 0); ctx.stroke();
      ctx.fillStyle = '#a80';
      ctx.fillRect(-d.size/2 - 2, -2, 6, 4);
    } else if(d.type === 'skull'){
      ctx.fillStyle = '#ddd';
      ctx.beginPath(); ctx.arc(0, 0, d.size/2, 0, Math.PI*2); ctx.fill();
      ctx.fillStyle = '#333';
      ctx.beginPath(); ctx.arc(-d.size/5, -2, d.size/8, 0, Math.PI*2); ctx.fill();
      ctx.beginPath(); ctx.arc(d.size/5, -2, d.size/8, 0, Math.PI*2); ctx.fill();
    }
    ctx.restore();
  }

  if(state.stairs){
    const s = state.stairs;
    const pulse = 0.5+Math.sin(performance.now()/300)*0.5;
    ctx.fillStyle = `rgba(80,220,120,${0.2+pulse*0.3})`;
    ctx.beginPath(); ctx.arc(s.x+s.w/2, s.y+s.h/2, 40+pulse*10, 0, Math.PI*2); ctx.fill();
    ctx.fillStyle = '#151520';
    ctx.beginPath();
    ctx.moveTo(s.x, s.y+s.h); ctx.lineTo(s.x+s.w, s.y+s.h);
    ctx.lineTo(s.x+s.w*0.6, s.y); ctx.lineTo(s.x+s.w*0.4, s.y);
    ctx.closePath(); ctx.fill();
    ctx.strokeStyle = '#4d8'; ctx.lineWidth = 2; ctx.stroke();
    ctx.fillStyle = '#4d8'; ctx.font = 'bold 12px monospace'; ctx.textAlign = 'center';
    ctx.fillText('▼ ВНИЗ', s.x+s.w/2, s.y-8);
  }

  for(const c of state.chests){
    if(c.opened){
      ctx.fillStyle='#3a2a1a'; ctx.fillRect(c.x,c.y,c.w,c.h);
      ctx.strokeStyle='#666'; ctx.strokeRect(c.x,c.y,c.w,c.h);
    } else {
      ctx.fillStyle='#8a5a2a'; ctx.fillRect(c.x,c.y,c.w,c.h);
      ctx.strokeStyle='#fc0'; ctx.strokeRect(c.x,c.y,c.w,c.h);
      ctx.fillStyle='#fc0'; ctx.fillRect(c.x+c.w/2-3,c.y+c.h/2-4,6,8);
    }
  }

  for(const gitem of state.groundItems){
    const bobY = Math.sin(gitem.bob) * 4;
    ctx.save();
    ctx.translate(gitem.x + gitem.w/2, gitem.y + gitem.h/2 + bobY);
    let glowColor = '#aaa';
    if(gitem.rarity==='rare') glowColor='#4af';
    else if(gitem.rarity==='epic') glowColor='#c6f';
    else if(gitem.rarity==='legend') glowColor='#fa0';
    else if(gitem.rarity==='god') glowColor='#ff0';
    ctx.fillStyle = glowColor + '44';
    ctx.beginPath(); ctx.arc(0,0,20,0,Math.PI*2); ctx.fill();
    ctx.font = '20px sans-serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
    ctx.fillStyle = gitem.rarity==='god'?'#ff0':'#fff';
    ctx.fillText(gitem.icon || '📦', 0, 0);
    if(gitem.life !== undefined && gitem.life < 10){
      ctx.fillStyle = '#f44'; ctx.font = 'bold 10px monospace';
      ctx.fillText(Math.ceil(gitem.life)+'с', 0, 20);
    }
    ctx.restore();
  }

  for(const t of state.traps){
    if(t.triggered){ ctx.fillStyle='rgba(80,80,80,.3)'; ctx.fillRect(t.x,t.y,t.w,t.h); continue; }
    ctx.fillStyle='#442'; ctx.fillRect(t.x,t.y,t.w,t.h);
    ctx.strokeStyle = t.type==='Стрелы'?'#c66':'#6a6';
    ctx.strokeRect(t.x,t.y,t.w,t.h);
    ctx.fillStyle = t.type==='Стрелы'?'#c66':'#6a6';
    ctx.font='14px monospace'; ctx.textAlign='center';
    ctx.fillText(t.type==='Стрелы'?'➜':'☠', t.x+t.w/2, t.y+t.h/2+5);
  }

  for(const p of state.projectiles){
    ctx.save();
    ctx.translate(p.x, p.y);
    ctx.font = '24px sans-serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
    ctx.fillStyle = '#fff';
    ctx.fillText(p.icon || '⚔', 0, 0);
    ctx.restore();
  }

  const allEnemies = state.boss ? [state.boss, ...state.enemies] : state.enemies;
  for(const e of allEnemies){
    if(e.x + e.w < camera.x - 20 || e.x > camera.x + W + 20 ||
       e.y + e.h < camera.y - 20 || e.y > camera.y + H + 20) continue;
    ctx.save();
    const shakeX = e.hitFlash>0 ? rand(-3,3) : 0;
    ctx.translate(shakeX,0);
    ctx.fillStyle='rgba(0,0,0,.4)';
    ctx.beginPath(); ctx.ellipse(e.x+e.w/2, e.y+e.h+3, e.w/2, 6, 0,0,Math.PI*2); ctx.fill();
    ctx.fillStyle = e.hitFlash>0 ? '#fff' : (e.color||'#a44');
    if(e.boss){
      ctx.beginPath(); ctx.arc(e.x+e.w/2, e.y+e.h/2, e.w/2, 0, Math.PI*2); ctx.fill();
      ctx.strokeStyle='#fa0'; ctx.lineWidth=3; ctx.stroke();
      ctx.fillStyle='#f00';
      ctx.beginPath(); ctx.arc(e.x+e.w*0.35, e.y+e.h*0.4, 5,0,Math.PI*2); ctx.fill();
      ctx.beginPath(); ctx.arc(e.x+e.w*0.65, e.y+e.h*0.4, 5,0,Math.PI*2); ctx.fill();
    } else {
      ctx.fillRect(e.x, e.y, e.w, e.h);
      ctx.strokeStyle='#000'; ctx.lineWidth=2; ctx.strokeRect(e.x, e.y, e.w, e.h);
      ctx.fillStyle='#f00';
      ctx.fillRect(e.x+6, e.y+8, 5,5); ctx.fillRect(e.x+e.w-11, e.y+8, 5,5);
    }
    const hpPct = e.hp/e.maxHp;
    ctx.fillStyle='#300'; ctx.fillRect(e.x-5, e.y-12, e.w+10, 6);
    ctx.fillStyle = hpPct>0.5?'#4d4':(hpPct>0.25?'#dd4':'#d44');
    ctx.fillRect(e.x-5, e.y-12, (e.w+10)*hpPct, 6);
    if(e.atkTimer > 0 && e.atkTimer < 0.4){
      ctx.fillStyle='#fa0'; ctx.fillRect(e.x-5, e.y-18, (e.w+10)*(1-e.atkTimer/0.4), 3);
    }
    if(e.boss){
      ctx.fillStyle='#fa0'; ctx.font='bold 13px monospace'; ctx.textAlign='center';
      ctx.fillText(e.name, e.x+e.w/2, e.y-22);
    }
    ctx.restore();
  }

  const h = state.hero;
  ctx.fillStyle='rgba(0,0,0,.4)';
  ctx.beginPath(); ctx.ellipse(h.x+h.w/2, h.y+h.h+3, h.w/2, 6,0,0,Math.PI*2); ctx.fill();
  if(settings.customAvatar){
    const img = getCustomAvatarImage();
    if(img && img.complete){
      ctx.save();
      ctx.beginPath();
      ctx.arc(h.x+h.w/2, h.y+h.h/2, h.w/2+3, 0, Math.PI*2);
      ctx.clip();
      ctx.drawImage(img, h.x-3, h.y-3, h.w+6, h.h+6);
      ctx.restore();
      ctx.strokeStyle = '#fa0'; ctx.lineWidth = 2;
      ctx.beginPath(); ctx.arc(h.x+h.w/2, h.y+h.h/2, h.w/2+3, 0, Math.PI*2); ctx.stroke();
    }
  } else {
    const heroColor = AVATAR_COLORS[state.avatarColor] || '#4af';
    ctx.fillStyle = heroColor;
    ctx.fillRect(h.x, h.y, h.w, h.h);
    if(state.armor){
      ctx.strokeStyle = '#aaa'; ctx.lineWidth = 2.5; ctx.strokeRect(h.x, h.y, h.w, h.h);
      ctx.fillStyle = 'rgba(180,180,200,.25)'; ctx.fillRect(h.x+4, h.y+h.h-12, h.w-8, 8);
    } else {
      ctx.strokeStyle = '#fff'; ctx.lineWidth = 1.5; ctx.strokeRect(h.x, h.y, h.w, h.h);
    }
    ctx.fillStyle='#fff';
    ctx.fillRect(h.x+7, h.y+8, 5,6); ctx.fillRect(h.x+h.w-12, h.y+8, 5,6);
    ctx.fillStyle='#000';
    ctx.fillRect(h.x+9, h.y+10, 2,3); ctx.fillRect(h.x+h.w-10, h.y+10, 2,3);
  }

  if(state.dashAnim > 0){
    ctx.fillStyle = `rgba(200,100,255,${state.dashAnim})`;
    ctx.beginPath(); ctx.arc(h.x+h.w/2, h.y+h.h/2, 30, 0, Math.PI*2); ctx.fill();
  }
  if(state.megaAnim > 0){
    const r = (0.5 - state.megaAnim) * 400;
    ctx.strokeStyle = `rgba(255,200,0,${state.megaAnim*2})`;
    ctx.lineWidth = 5;
    ctx.beginPath(); ctx.arc(h.x+h.w/2, h.y+h.h/2, r, 0, Math.PI*2); ctx.stroke();
  }

  ctx.save();
  ctx.translate(h.x+h.w/2, h.y+h.h/2);
  let finalAngle = state.swordAngle;
  if(state.swing>0) finalAngle += -0.6 * (state.swing/8);
  ctx.rotate(finalAngle);
  const hasFire = state.weapon.enchants && state.weapon.enchants.some(e=>e.element==='fire');
  const hasIce = state.weapon.enchants && state.weapon.enchants.some(e=>e.element==='ice');
  if(state.weapon.rarity==='god' || (state.weapon.enchants && state.weapon.enchants.length >= 5)){
    ctx.fillStyle='rgba(255,255,0,.3)'; ctx.fillRect(8, -6, 54, 12);
    ctx.fillStyle='#ff0'; ctx.fillRect(10, -4, 50, 8);
    ctx.fillStyle='#fff'; ctx.fillRect(12, -2, 46, 4);
  } else {
    ctx.fillStyle='#ccc'; ctx.fillRect(10, -3, 40, 6);
    ctx.fillStyle='#a80'; ctx.fillRect(0, -5, 10, 10);
    ctx.fillStyle='rgba(255,255,255,.6)'; ctx.fillRect(12, -2, 36, 2);
    if(hasFire){ ctx.fillStyle='rgba(255,100,0,.5)'; ctx.fillRect(10, -3, 40, 6); }
    if(hasIce){ ctx.fillStyle='rgba(100,200,255,.5)'; ctx.fillRect(10, -3, 40, 6); }
  }
  ctx.restore();

  ctx.restore();

  drawMinimap();

  if(state.floor%10===0 && state.boss){
    ctx.fillStyle='rgba(255,50,50,.06)';
    ctx.fillRect(0,0,W,H);
  }
}

let customAvatarImg = null;
function getCustomAvatarImage(){
  if(!customAvatarImg && settings.customAvatar){
    customAvatarImg = new Image();
    customAvatarImg.src = settings.customAvatar;
  }
  return customAvatarImg;
}

function drawMinimap(){
  const mmW = 110, mmH = 110, pad = 8;
  const x0 = W - mmW - pad;
  const y0 = pad + 44;
  ctx.save();
  ctx.globalAlpha = 0.85;
  ctx.fillStyle = 'rgba(0,0,0,.6)';
  ctx.fillRect(x0, y0, mmW, mmH);
  ctx.strokeStyle = '#555'; ctx.strokeRect(x0, y0, mmW, mmH);
  const m = state.map;
  if(!m){ ctx.restore(); return; }
  const sx = mmW / m.cols, sy = mmH / m.rows;
  for(let y=0;y<m.rows;y++) for(let x=0;x<m.cols;x++){
    if(m.map[y][x]===1){
      ctx.fillStyle = '#445';
      ctx.fillRect(x0+x*sx, y0+y*sy, sx+0.5, sy+0.5);
    }
  }
  if(state.stairs){
    const stx = (state.stairs.x+state.stairs.w/2)/TILE;
    const sty = (state.stairs.y+state.stairs.h/2)/TILE;
    ctx.fillStyle='#4d8';
    ctx.beginPath(); ctx.arc(x0+stx*sx, y0+sty*sy, 3,0,Math.PI*2); ctx.fill();
  }
  const htx = (state.hero.x+state.hero.w/2)/TILE;
  const hty = (state.hero.y+state.hero.h/2)/TILE;
  ctx.fillStyle = AVATAR_COLORS[state.avatarColor]||'#4af';
  ctx.beginPath(); ctx.arc(x0+htx*sx, y0+hty*sy, 3,0,Math.PI*2); ctx.fill();
  const all = state.boss?[state.boss,...state.enemies]:state.enemies;
  ctx.fillStyle='#f44';
  for(const e of all){
    const ex = (e.x+e.w/2)/TILE, ey = (e.y+e.h/2)/TILE;
    if(ex>=0&&ey>=0&&ex<m.cols&&ey<m.rows){
      ctx.beginPath(); ctx.arc(x0+ex*sx, y0+ey*sy, 2,0,Math.PI*2); ctx.fill();
    }
  }
  ctx.restore();
}

let lastRenderTime = 0;
let frameInterval = 1000/60;
function loop(now){
  if(settings.fps > 0) frameInterval = 1000/settings.fps;
  if(now - lastRenderTime >= frameInterval){
    const dt = Math.min(0.05, (now-lastFrame)/1000);
    lastFrame = now;
    if(!document.hidden){ update(dt); draw(); }
    lastRenderTime = now;
  }
  requestAnimationFrame(loop);
}

// ================== ПЕРЕНАЗНАЧЕНИЕ КЛАВИШ ==================
let listeningAction = null;
function startKeyListen(action, btnEl){
  document.querySelectorAll('.key-btn').forEach(b=>b.classList.remove('listening'));
  listeningAction = action;
  btnEl.classList.add('listening');
  btnEl.textContent = '...';
}
function handleKeyCapture(e){
  if(!listeningAction) return false;
  e.preventDefault();
  e.stopPropagation();
  let k = e.key.toLowerCase();
  if(k === 'tab' || k === 'control' || k === 'meta' || k === 'alt') return true;
  for(const action in settings.keys){
    if(action !== listeningAction && settings.keys[action] === k){
      settings.keys[action] = '';
    }
  }
  settings.keys[listeningAction] = k;
  saveSettings();
  updateKeyButtons();
  listeningAction = null;
  return true;
}
function updateKeyButtons(){
  document.querySelectorAll('.key-btn').forEach(btn=>{
    const action = btn.dataset.action;
    if(action){
      btn.classList.remove('listening');
      btn.textContent = formatKey(settings.keys[action] || '?');
    }
  });
}
function setupKeyButtons(){
  document.querySelectorAll('.key-btn').forEach(btn=>{
    btn.addEventListener('click', ()=>{ startKeyListen(btn.dataset.action, btn); });
  });
  updateKeyButtons();
}
$('btnResetKeys').onclick = ()=>{
  settings.keys = {...DEFAULT_KEYS};
  saveSettings();
  updateKeyButtons();
  flash('Клавиши сброшены');
};
window.addEventListener('keydown', e=>{
  if(listeningAction){ handleKeyCapture(e); return; }
  const k = e.key.toLowerCase();
  state.keys[k]=true;
  if(k === settings.keys.inv){ togglePanel('panelInv'); e.preventDefault(); }
  if(k === settings.keys.shop){ togglePanel('panelShop'); e.preventDefault(); }
  if(k === settings.keys.quests){ togglePanel('panelQuests'); e.preventDefault(); }
  if(k === settings.keys.dash){ useDash(); e.preventDefault(); }
  if(k === settings.keys.mega){ useMega(); e.preventDefault(); }
  if(k === settings.keys.attack){ e.preventDefault(); }
  if(k === settings.keys.pause){
    if(state.gameActive){ if(anyPanelOpen()) closePanels(); else togglePause(); }
  }
}, true);
window.addEventListener('keyup', e=>{ state.keys[e.key.toLowerCase()]=false; });

// ================== МОБИЛЬНОЕ УПРАВЛЕНИЕ ==================
const joy = $('joystick'), joyBase = $('joystick-base');
let joyId = null, joyCenter = {x:0,y:0};
function joyStart(e){
  const touch = e.changedTouches ? e.changedTouches[0] : e;
  const rect = joy.getBoundingClientRect();
  joyCenter.x = rect.left + rect.width/2;
  joyCenter.y = rect.top + rect.height/2;
  joyId = e.changedTouches ? touch.identifier : 'mouse';
  state.joystick.active = true; joyMove(e); e.preventDefault();
}
function joyMove(e){
  if(!state.joystick.active) return;
  let touch = null;
  if(e.changedTouches){ for(const t of e.changedTouches) if(t.identifier===joyId) touch=t; if(!touch) return; }
  else touch = e;
  const rect = joy.getBoundingClientRect();
  const maxR = rect.width/2 - 10;
  let dx = touch.clientX - joyCenter.x, dy = touch.clientY - joyCenter.y;
  const d = Math.hypot(dx,dy);
  if(d>maxR){ dx=dx/d*maxR; dy=dy/d*maxR; }
  state.joystick.dx = dx/maxR; state.joystick.dy = dy/maxR;
  joyBase.style.transform = `translate(${dx}px,${dy}px)`;
  e.preventDefault();
}
function joyEnd(){ state.joystick.active=false; state.joystick.dx=0; state.joystick.dy=0; joyBase.style.transform=''; joyId=null; }
joy.addEventListener('touchstart', joyStart, {passive:false});
joy.addEventListener('touchmove', joyMove, {passive:false});
joy.addEventListener('touchend', joyEnd);
joy.addEventListener('touchcancel', joyEnd);
joy.addEventListener('mousedown', e=>{ joyStart(e); window.addEventListener('mousemove', joyMove); window.addEventListener('mouseup', ()=>{ joyEnd(); window.removeEventListener('mousemove', joyMove); }, {once:true}); });

const atkBtn = $('attack-btn');
atkBtn.addEventListener('touchstart', e=>{ attack(); e.preventDefault(); }, {passive:false});
atkBtn.addEventListener('mousedown', e=>{ attack(); e.preventDefault(); });

const sprintBtn = $('sprint-btn');
sprintBtn.addEventListener('touchstart', e=>{ state.sprintHeld=true; e.preventDefault(); }, {passive:false});
sprintBtn.addEventListener('touchend', ()=>{ state.sprintHeld=false; });
sprintBtn.addEventListener('touchcancel', ()=>{ state.sprintHeld=false; });
sprintBtn.addEventListener('mousedown', e=>{ state.sprintHeld=true; e.preventDefault(); });
window.addEventListener('mouseup', ()=>{ state.sprintHeld=false; });

const dashBtn = $('dash-btn');
dashBtn.addEventListener('touchstart', e=>{ useDash(); e.preventDefault(); }, {passive:false});
dashBtn.addEventListener('mousedown', e=>{ useDash(); e.preventDefault(); });

const megaBtn = $('mega-btn');
megaBtn.addEventListener('touchstart', e=>{ useMega(); e.preventDefault(); }, {passive:false});
megaBtn.addEventListener('mousedown', e=>{ useMega(); e.preventDefault(); });

// ================== ПАНЕЛИ ==================
$('btnInv').onclick = ()=>togglePanel('panelInv');
$('btnShop').onclick = ()=>togglePanel('panelShop');
$('btnAbilities').onclick = ()=>togglePanel('panelAbilities');
$('btnQuests').onclick = ()=>togglePanel('panelQuests');
$('btnSave').onclick = ()=>togglePanel('panelSave');
$('btnPause').onclick = ()=>togglePause();
$('btn-settings-menu').onclick = ()=>togglePanel('panelSettings');
$('btn-settings-pause').onclick = ()=>{ togglePause(); togglePanel('panelSettings'); };
$('btn-loadslot-menu').onclick = ()=>{ renderSaves(); togglePanel('panelSave'); };
$('btn-shop-menu').onclick = ()=>{ renderShop(); togglePanel('panelShop'); };
$('btn-abilities-menu').onclick = ()=>{ renderAbilities(); togglePanel('panelAbilities'); };
$('btn-quests-menu').onclick = ()=>{ renderQuests(); togglePanel('panelQuests'); };
$('btn-abilities-pause').onclick = ()=>{ togglePause(); togglePanel('panelAbilities'); };
$('btn-quests-pause').onclick = ()=>{ togglePause(); togglePanel('panelQuests'); };

function anyPanelOpen(){
  return $('panelInv').style.display==='block' ||
         $('panelShop').style.display==='block' ||
         $('panelAbilities').style.display==='block' ||
         $('panelQuests').style.display==='block' ||
         $('panelSave').style.display==='block' ||
         $('panelSettings').style.display==='block' ||
         $('pause-menu').style.display==='flex';
}
function togglePanel(id){
  const cur = $(id).style.display === 'block';
  closePanels();
  if(cur) return;
  if(id==='panelInv') renderInventory();
  if(id==='panelShop') renderShop();
  if(id==='panelAbilities') renderAbilities();
  if(id==='panelQuests') renderQuests();
  if(id==='panelSave') renderSaves();
  if(id==='panelSettings') renderSettings();
  $(id).style.display = 'block';
}
function closePanels(){
  $('panelInv').style.display='none';
  $('panelShop').style.display='none';
  $('panelAbilities').style.display='none';
  $('panelQuests').style.display='none';
  $('panelSave').style.display='none';
  $('panelSettings').style.display='none';
}
function togglePause(){
  if(!state.gameActive) return;
  state.paused = !state.paused;
  $('pause-menu').style.display = state.paused ? 'flex' : 'none';
  $('pause-overlay').style.display = state.paused ? 'block' : 'none';
  if(state.paused) stopMusic();
  else if(state.floor%10===0 && state.boss) playMusic('boss');
  else playMusic('dungeon');
}
$('btn-resume').onclick = ()=>togglePause();
$('btn-inv-pause').onclick = ()=>{ togglePause(); togglePanel('panelInv'); };
$('btn-shop-pause').onclick = ()=>{ togglePause(); togglePanel('panelShop'); };
$('btn-save-pause').onclick = ()=>{ saveGame(currentSlot); };
$('btn-tomenu').onclick = ()=>{ state.gameActive=false; state.paused=false; $('pause-menu').style.display='none'; $('pause-overlay').style.display='none'; stopMusic(); showMainMenu(); };

// ================== НАСТРОЙКИ ==================
function renderSettings(){
  $('setFps').value = settings.fps;
  $('setMode').value = settings.controlMode;
  $('setMusic').value = settings.music ? 'on' : 'off';
  $('setSfx').value = settings.sfx ? 'on' : 'off';
  $('volMenu').value = settings.volumes.menu;
  $('volMenuVal').textContent = settings.volumes.menu + '%';
  $('volDungeon').value = settings.volumes.dungeon;
  $('volDungeonVal').textContent = settings.volumes.dungeon + '%';
  $('volBoss').value = settings.volumes.boss;
  $('volBossVal').textContent = settings.volumes.boss + '%';
  updateKeyButtons();
}
$('setFps').onchange = e=>{ settings.fps = parseInt(e.target.value); saveSettings(); };
$('setMode').onchange = e=>{ settings.controlMode = e.target.value; saveSettings(); applyControlMode(); };
$('setMusic').onchange = e=>{
  settings.music = e.target.value==='on';
  saveSettings();
  if(!settings.music) stopMusic();
  else if(state.gameActive) playMusic(state.boss?'boss':'dungeon');
  else if($('main-menu').style.display === 'flex') playMusic('menu');
};
$('setSfx').onchange = e=>{ settings.sfx = e.target.value==='on'; saveSettings(); };

// Ползунки громкости
$('volMenu').oninput = e=>{
  const v = parseInt(e.target.value);
  $('volMenuVal').textContent = v + '%';
  applyMusicVolume('menu', v);
};
$('volDungeon').oninput = e=>{
  const v = parseInt(e.target.value);
  $('volDungeonVal').textContent = v + '%';
  applyMusicVolume('dungeon', v);
};
$('volBoss').oninput = e=>{
  const v = parseInt(e.target.value);
  $('volBossVal').textContent = v + '%';
  applyMusicVolume('boss', v);
};

$('btnUploadAvatar').onclick = ()=>$('avatarFile').click();
$('btnClearAvatar').onclick = ()=>{
  settings.customAvatar = null; customAvatarImg = null; saveSettings(); updateAvatarPreview(); flash('Фото сброшено');
  if(state.gameActive) autoSave();
};
$('avatarFile').onchange = e=>{
  const file = e.target.files[0]; if(!file) return;
  const reader = new FileReader();
  reader.onload = ev=>{
    settings.customAvatar = ev.target.result; customAvatarImg = null; saveSettings();
    updateAvatarPreview(); flash('Аватар обновлён!');
    if(state.gameActive) autoSave();
  };
  reader.readAsDataURL(file);
};
function applyControlMode(){
  const mc = $('mobile-controls');
  if(settings.controlMode === 'mobile'){ mc.classList.add('mobile-on'); mc.style.display = 'block'; }
  else if(settings.controlMode === 'pc'){ mc.classList.remove('mobile-on'); mc.style.display = 'none'; }
  else {
    const isTouch = ('ontouchstart' in window) || (navigator.maxTouchPoints > 0);
    if(isTouch){ mc.classList.add('mobile-on'); mc.style.display = 'block'; }
    else { mc.classList.remove('mobile-on'); mc.style.display = 'none'; }
  }
}

// ================== АВТОСОХРАНЕНИЕ ==================
let currentSlot = 1;
function autoSave(){
  const data = {
    floor: state.floor, hp: state.hero.hp, maxHp: state.hero.maxHp,
    weapon: state.weapon, armor: state.armor, inventory: state.inventory,
    backpackSlots: state.backpackSlots, gold: state.gold, buffs: state.buffs,
    abilities: state.abilities, stamina: state.stamina,
    avatar: state.avatar, avatarColor: state.avatarColor,
    customAvatar: settings.customAvatar, ts: Date.now()
  };
  if(!getSave(currentSlot)){
    for(let i=1;i<=5;i++){ if(!getSave(i)){ currentSlot=i; break; } }
  }
  setSave(currentSlot, data);
  updateContinueBtn();
}
function updateContinueBtn(){
  const btn = $('btn-continue');
  const latest = latestSave();
  if(latest){ btn.disabled = false; btn.textContent = '▶ ПРОДОЛЖИТЬ (этаж '+latest.data.floor+')'; }
  else { btn.disabled = true; btn.textContent = '▶ ПРОДОЛЖИТЬ'; }
}

// ================== МЕНЮ ==================
function showMainMenu(){
  $('main-menu').style.display = 'flex';
  updateContinueBtn();
  updateAvatarPreview();
  loadQuests();
  state.gameActive = false; state.paused = false;
  if(settings.music) playMusic('menu');
  else stopMusic();
}
function closeMainMenu(){ $('main-menu').style.display = 'none'; }
function updateAvatarPreview(){
  const el = $('avatar-preview');
  if(settings.customAvatar){
    el.textContent = ''; el.style.backgroundImage = `url(${settings.customAvatar})`;
  } else {
    el.textContent = AVATARS[state.avatar]; el.style.backgroundImage = 'none';
  }
  $('color-preview').style.background = AVATAR_COLORS[state.avatarColor];
}
$('av-prev').onclick = ()=>{ state.avatar = (state.avatar - 1 + AVATARS.length) % AVATARS.length; settings.customAvatar = null; saveSettings(); updateAvatarPreview(); };
$('av-next').onclick = ()=>{ state.avatar = (state.avatar + 1) % AVATARS.length; settings.customAvatar = null; saveSettings(); updateAvatarPreview(); };
$('col-prev').onclick = ()=>{ state.avatarColor = (state.avatarColor - 1 + AVATAR_COLORS.length) % AVATAR_COLORS.length; updateAvatarPreview(); };
$('col-next').onclick = ()=>{ state.avatarColor = (state.avatarColor + 1) % AVATAR_COLORS.length; updateAvatarPreview(); };

$('btn-newgame').onclick = ()=>{
  state.floor = 1;
  state.hero.maxHp = 100; state.hero.hp = 100;
  state.stamina = {cur:100, max:100};
  state.weapon = {name:'Ржавый клинок', dmg:5, enchant:null, enchants:[]};
  state.armor = null;
  state.inventory = []; state.backpackSlots = 10;
  state.gold = 0;
  state.buffs = {regenLevel:0, maxhpLevel:0, staminaLevel:0, regenburstLevel:0};
  state.abilities = {dash:0, mega:0, regen:0, crit:0};
  state.abilityCooldowns = {dash:0, mega:0};
  state.regenTimer = 0;
  currentSlot = 1;
  const anyFree = [1,2,3,4,5].find(i=>!getSave(i));
  if(anyFree) currentSlot = anyFree;
  startGame();
  autoSave();
  closeMainMenu();
};
$('btn-continue').onclick = ()=>{
  const latest = latestSave();
  if(latest){ currentSlot = latest.slot; loadGame(latest.slot); }
};

// ================== СТАРТ ==================
function startGame(){
  ensureAudio();
  state.gameActive = true;
  state.paused = false;
  state.regenTimer = 0;
  state.lastAtk = 0;
  camera.x = 0; camera.y = 0;
  if(!state.weapon.enchants) state.weapon.enchants = [];
  startFloor();
  updateHUD();
  updateContinueBtn();
  applyControlMode();
  loadQuests();
  if(settings.music){
    if(state.boss) playMusic('boss'); else playMusic('dungeon');
  }
}

// ================== ЗАГРУЗКА ==================
function runLoadingScreen(callback){
  const fill = $('loadfill');
  const text = $('loadtext');
  const steps = [
    {p:20, t:'Пробуждение героя...'},
    {p:45, t:'Генерация подземелья...'},
    {p:70, t:'Расстановка ловушек...'},
    {p:90, t:'Загрузка сохранений...'},
    {p:100, t:'Готово!'}
  ];
  let i = 0;
  const tick = ()=>{
    if(i >= steps.length){
      setTimeout(()=>{
        $('loading-screen').style.display = 'none';
        state.loading = false;
        callback();
      }, 250);
      return;
    }
    fill.style.width = steps[i].p + '%';
    text.textContent = steps[i].t;
    i++;
    setTimeout(tick, 220 + Math.random()*180);
  };
  tick();
}

// ================== ИНИЦИАЛИЗАЦИЯ ==================
resizeCanvas();
state.log = [];
updateContinueBtn();
showMainMenu();
applyControlMode();
loadQuests();
setupKeyButtons();

runLoadingScreen(()=>{
  requestAnimationFrame(loop);
});

document.addEventListener('click', ()=>{ ensureAudio(); }, {once:true});
document.addEventListener('touchstart', ()=>{ ensureAudio(); }, {once:true});
</script>
</body>
</html>
