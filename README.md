# ZOMBIE-APOCALYPSEEE
เกมเอาชีวิตรอดจากซอมบี้ กราฟิก 3D พร้อมระบบต่อสู้ สำรวจ และเอาชีวิตรอด
```html
<!doctype html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>ZOMBIE APOCALYPSE</title>
<style>
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
  body{margin:0;overflow:hidden;background:#080d10;color:#eef6f8;font-family:system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif;user-select:none}
  canvas{display:block}
  #damageFlash{position:fixed;inset:0;pointer-events:none;z-index:2;background:radial-gradient(circle,transparent 48%,rgba(195,22,22,.78) 100%);opacity:0;transition:opacity .12s ease-out}
  #hud{position:fixed;inset:0;pointer-events:none;z-index:3}
  .top{display:flex;justify-content:space-between;align-items:flex-start;padding:12px;gap:8px;flex-wrap:wrap}
  .panel{background:rgba(7,16,21,.78);backdrop-filter:blur(6px);border:1px solid rgba(110,145,155,.55);border-radius:10px;padding:7px 12px;font-weight:700;font-size:14px;text-shadow:0 1px 2px #000}
  .hp-wrap{display:flex;align-items:center;gap:8px}
  .bar-bg{height:8px;width:96px;background:#223036;border-radius:6px;overflow:hidden}
  #hpFill{height:100%;width:100%;background:linear-gradient(90deg,#d93d3d,#f2784b);transition:width .12s}
  #msg{position:fixed;top:52px;left:50%;transform:translateX(-50%);z-index:30;text-align:center;max-width:88vw;color:#ffe699;background:rgba(7,16,21,.92);padding:6px 16px;border-radius:999px;border:1px solid rgba(255,220,120,.55);font-size:13px;font-weight:700;transition:opacity .25s;box-shadow:0 6px 18px rgba(0,0,0,.6);pointer-events:none}
  #cross{position:absolute;left:50%;top:50%;width:24px;height:24px;transform:translate(-50%,-50%);transition:transform .08s}
  #cross::before,#cross::after{content:"";position:absolute;background:rgba(255,255,255,.92);border-radius:2px;box-shadow:0 0 3px #000}
  #cross::before{width:2px;height:18px;left:11px;top:3px}
  #cross::after{height:2px;width:18px;top:11px;left:3px}
  #cross.hit::before,#cross.hit::after{background:#ff4d4d;box-shadow:0 0 8px #ff2a2a}
  #cross.kick{transform:translate(-50%,-50%) scale(1.38)}
  #systems{position:fixed;left:12px;top:66px;z-index:4;display:flex;flex-direction:column;gap:6px;pointer-events:auto}
  .sysbtn{background:rgba(14,28,34,.86);color:#eef6f8;border:1px solid rgba(125,155,166,.65);border-radius:8px;padding:7px 11px;font-weight:700;font-size:12px;cursor:pointer;text-align:left;transition:background .12s,transform .08s}
  .sysbtn:hover{background:rgba(28,52,62,.95)}
  .sysbtn:active{transform:scale(.96)}
  .menu-yellow-btn{background:linear-gradient(180deg,#ffea4a 0%,#ffd01a 55%,#f0b000 100%);color:#1b1500;border:2px solid #fff39a;border-radius:6px;padding:7px 20px;font-weight:900;font-size:14px;letter-spacing:.3px;box-shadow:0 3px 0 #8a6000,0 4px 10px rgba(0,0,0,.45);cursor:pointer;text-align:center;line-height:1.1;transition:transform .08s,filter .12s}
  .menu-yellow-btn:hover{filter:brightness(1.06)}
  .menu-yellow-btn:active{transform:translateY(2px);box-shadow:0 1px 0 #8a6000}
  #invOverlay{position:fixed;inset:0;z-index:12;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,.42);padding:10px;pointer-events:auto}
  #inventory{display:flex;align-items:center;max-width:min(94vw,560px);width:100%;max-height:88vh;position:relative}
  .inv-tabs{display:flex;flex-direction:column;gap:3px;background:#232323;border:3px solid #121212;border-right:0;border-radius:10px 0 0 10px;padding:5px 4px;z-index:2;flex-shrink:0}
  .inv-tab{width:54px;height:48px;border:1px solid #3c3c3c;border-radius:7px;background:linear-gradient(180deg,#444 0%,#2d2d2d 100%);color:#eee;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:1px;padding:2px;cursor:pointer;font-size:18px}
  .inv-tab small{font-size:9px;font-weight:700;line-height:1;color:#ddd;margin:0}
  .inv-tab.active{background:linear-gradient(180deg,#ffe94d 0%,#f5c400 100%);border-color:#fff3a1;color:#111;box-shadow:0 0 8px rgba(255,215,0,.45)}
  .inv-tab.active small{color:#1a1300}
  .inv-window{flex:1;min-width:0;display:flex;flex-direction:column;background:#262626;border:3px solid #111;border-radius:10px;overflow:hidden;box-shadow:0 16px 40px rgba(0,0,0,.7);max-height:86vh}
  .inv-header{position:relative;display:flex;align-items:center;justify-content:center;background:linear-gradient(180deg,#ffe23b 0%,#ffbd00 100%);border-bottom:3px solid #111;padding:6px 38px;min-height:36px}
  .inv-header span{font-weight:900;font-size:17px;color:#fff;text-shadow:-1.5px -1.5px 0 #111,1.5px -1.5px 0 #111,-1.5px 1.5px 0 #111,1.5px 1.5px 0 #111,0 2px 3px rgba(0,0,0,.5)}
  #closeInv{position:absolute;right:6px;top:50%;transform:translateY(-50%);width:26px;height:26px;border-radius:6px;border:2px solid #111;background:linear-gradient(180deg,#ff6a5e 0%,#cc281f 100%);color:#fff;font-weight:900;font-size:14px;cursor:pointer;line-height:1;display:grid;place-items:center}
  .inv-body{padding:8px;overflow-y:auto;flex:1;min-height:170px}
  .inv-hidden{display:none!important}
  .inv-toolbar{display:flex;gap:8px;margin-bottom:8px;align-items:center}
  .inv-dd{position:relative;flex-shrink:0}
  .inv-dd-btn{display:flex;align-items:center;justify-content:space-between;gap:10px;background:#121212;color:#fff;border:2px solid #050505;border-radius:6px;padding:6px 10px;font-size:13px;font-weight:700;cursor:pointer;min-width:128px}
  .inv-dd-arrow{font-size:10px;color:#fff}
  .inv-dd-menu{position:absolute;left:0;top:calc(100% + 4px);min-width:100%;background:#151515;border:2px solid #050505;border-radius:7px;box-shadow:0 8px 20px rgba(0,0,0,.65);display:none;flex-direction:column;overflow:hidden;z-index:20}
  .inv-dd-menu.open{display:flex}
  .inv-dd-opt{background:transparent;border:0;color:#e8e8e8;text-align:left;padding:7px 11px;font-size:12px;font-weight:700;cursor:pointer;white-space:nowrap}
  .inv-dd-opt:hover{background:#2a2a2a}
  .inv-dd-opt.active{background:#f5c400;color:#1a1300}
  .inv-search-wrap{flex:1;display:flex;align-items:center;gap:6px;background:#121212;border:2px solid #050505;border-radius:6px;padding:0 8px;min-width:0}
  .inv-search-wrap span{font-size:13px;opacity:.7}
  #invSearch{flex:1;background:transparent;border:0;color:#fff;font-size:13px;padding:6px 0;margin:0;width:100%;outline:none;display:block}
  .inv-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;padding-bottom:4px}
  .inv-card{position:relative;aspect-ratio:1/1;min-height:82px;border-radius:9px;border:2.5px solid #d5d5d5;background:linear-gradient(180deg,#8c8c8c 0%,#5f5f5f 55%,#767676 100%);box-shadow:inset 0 2px 6px rgba(255,255,255,.28),0 3px 6px rgba(0,0,0,.45);display:flex;flex-direction:column;justify-content:flex-end;align-items:center;padding:6px 5px;cursor:pointer;color:#fff;text-align:center;transition:transform .08s,border-color .12s}
  .inv-card:hover{border-color:#ffe34d;transform:translateY(-1px)}
  .inv-card:active{transform:scale(.96)}
  .inv-card.equipped{border-color:#69f0ae;background:linear-gradient(180deg,#4c8c72 0%,#2d5c48 100%)}
  .inv-card>*{pointer-events:none}
  .inv-card-tag{position:absolute;top:5px;left:6px;font-size:9px;font-style:italic;font-weight:700;color:#f5f5f5;text-shadow:0 1px 2px #000}
  .inv-card-qty{position:absolute;top:4px;right:6px;font-size:10px;font-weight:900;background:rgba(0,0,0,.65);color:#ffe46e;border-radius:999px;padding:1px 6px}
  .inv-card-icon{font-size:28px;margin-bottom:2px;filter:drop-shadow(0 2px 3px rgba(0,0,0,.5))}
  .inv-card-name{font-size:13px;font-weight:800;font-style:italic;color:#fff;text-shadow:-1px -1px 0 #111,1px -1px 0 #111,-1px 1px 0 #111,1px 1px 0 #111;line-height:1.1}
  .inv-list{display:flex;flex-direction:column;gap:8px}
  .inv-craft-row{display:flex;align-items:center;justify-content:space-between;gap:10px;background:#191919;border:2px solid #444;border-radius:9px;padding:10px 12px}
  .inv-craft-row b{display:block;font-size:14px;color:#fff}
  .inv-craft-row small{font-size:11px;color:#ccc;margin:2px 0 0}
  .inv-action-btn{background:linear-gradient(180deg,#ffe042 0%,#e6a800 100%);color:#1b1300;border:2px solid #111;border-radius:7px;padding:7px 12px;font-weight:800;font-size:12px;cursor:pointer;flex-shrink:0}
  .inv-action-btn.danger{background:linear-gradient(180deg,#ff6a5e 0%,#c92820 100%);color:#fff}
  .inv-stats{display:grid;grid-template-columns:repeat(2,1fr);gap:8px}
  .inv-stat{background:#181818;border:2px solid #3c3c3c;border-radius:8px;padding:8px 10px;display:flex;justify-content:space-between;align-items:center;font-size:13px}
  .inv-stat b{color:#ffe46e}
  .inv-quest-card{background:#191919;border:2px solid #d4a62a;border-radius:9px;padding:12px;font-size:13px;line-height:1.6}
  .inv-quest-card h4{margin:0 0 6px;color:#ffe46e;font-size:15px}
  .inv-quest-card p{margin:3px 0}
  @media(max-height:520px){
    .menu-yellow-btn{padding:5px 14px;font-size:12px}
    #inventory{max-width:min(94vw,520px)}
    .inv-tab{width:46px;height:40px;font-size:15px}
    .inv-tab small{font-size:8px}
    .inv-header{min-height:30px;padding:4px 34px}
    .inv-header span{font-size:14px}
    .inv-toolbar{margin-bottom:6px;gap:6px}
    .inv-dd-btn{padding:4px 8px;font-size:11px;min-width:108px}
    .inv-dd-opt{padding:5px 9px;font-size:11px}
    #invSearch{padding:4px 0;font-size:11px}
    .inv-grid{gap:6px}
    .inv-card{aspect-ratio:auto;height:74px;min-height:74px;padding:4px 3px}
    .inv-card-icon{font-size:22px;margin-bottom:1px}
    .inv-card-name{font-size:11px}
    .inv-card-tag{font-size:8px;top:3px;left:4px}
    .inv-card-qty{font-size:9px;top:3px;right:4px;padding:0 5px}
    .inv-stats{grid-template-columns:repeat(3,1fr)}
  }
  #quest{position:fixed;left:12px;bottom:164px;z-index:3;background:rgba(7,16,21,.76);border:1px solid rgba(100,130,140,.5);border-radius:10px;padding:9px 11px;font-size:12px;max-width:220px;line-height:1.45}
  #staminaBar{height:6px;background:#24353b;border-radius:5px;overflow:hidden;width:128px;margin-top:4px}
  #staminaFill{height:100%;width:100%;background:linear-gradient(90deg,#e0c04c,#f5e27a)}
  #minimapWrap{position:fixed;right:12px;bottom:164px;z-index:3;background:rgba(7,16,21,.76);border:1px solid rgba(110,145,155,.55);border-radius:50%;padding:4px;pointer-events:none}
  #minimap{display:block;border-radius:50%}
  #lookZone{position:fixed;top:0;right:0;bottom:0;width:52vw;z-index:1;touch-action:none;pointer-events:none}
  @media(pointer:coarse){#lookZone{pointer-events:auto}}
  #controls{position:fixed;inset:auto 0 18px;display:flex;justify-content:space-between;align-items:flex-end;padding:0 18px;z-index:4;pointer-events:none}
  .pad{width:128px;height:128px;border-radius:50%;border:2px solid rgba(255,255,255,.35);background:rgba(20,35,42,.55);position:relative;pointer-events:auto;touch-action:none}
  #stick{width:52px;height:52px;border-radius:50%;background:rgba(208,225,232,.72);position:absolute;left:36px;top:36px;box-shadow:0 2px 10px rgba(0,0,0,.4)}
  .actions{display:flex;gap:12px;align-items:flex-end;pointer-events:auto}
  .action{border:2px solid rgba(255,255,255,.5);background:rgba(32,54,62,.82);color:#fff;border-radius:50%;width:66px;height:66px;font-weight:800;font-size:12px;touch-action:none;cursor:pointer}
  #fire{width:76px;height:76px;background:rgba(168,45,35,.88);border-color:rgba(255,180,170,.7)}
  #start,#gameover{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;overflow-y:auto;background:radial-gradient(circle at top,rgba(18,34,42,.92),rgba(4,9,12,.97));z-index:10;padding:12px}
  #gameover{display:none}
  .card{width:min(94vw,460px);max-height:94vh;overflow-y:auto;background:#101f26;border:1px solid #63808b;border-radius:16px;padding:20px;text-align:center;box-shadow:0 18px 48px rgba(0,0,0,.6)}
  .start-grid{display:flex;flex-direction:column;gap:8px}
  .btn-row{display:flex;justify-content:center;gap:8px;flex-wrap:wrap;margin-top:4px}
  .btn-row .main{flex:1 1 130px;margin:0;padding:11px 12px}
  body.menu-open #hud,body.menu-open #systems,body.menu-open #quest,body.menu-open #minimapWrap,body.menu-open #controls,body.menu-open #invOverlay{display:none!important}
  h1{margin:0 0 8px;color:#b6e1c6;font-size:28px;letter-spacing:.5px}
  .card p{margin:6px 0;color:#d6e3e7}
  .best-badge{display:inline-block;margin:8px 0 4px;padding:4px 12px;border-radius:999px;background:rgba(240,196,76,.14);border:1px solid rgba(240,196,76,.45);color:#f6d976;font-size:13px;font-weight:700}
  .main{background:#9b352c;color:#fff;border:0;border-radius:10px;padding:12px 18px;font-weight:700;font-size:15px;margin:6px 4px;cursor:pointer;transition:background .15s,transform .08s}
  .main:hover{background:#b53f34}
  .main:active{transform:scale(.97)}
  .main.alt{background:#2d657c}
  .main.alt:hover{background:#367892}
  input{width:92%;padding:11px 12px;border-radius:8px;border:1px solid #6f8994;background:#091419;color:#fff;margin:8px auto;font-size:14px;display:block}
  small{color:#b6cbd2;line-height:1.5;display:block;margin-top:6px}
  .stats-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:14px 0}
  .stat-box{background:#0b171d;border:1px solid #354e57;border-radius:10px;padding:10px}
  .stat-box b{display:block;font-size:20px;color:#ffe699}
  @media(min-width:800px){
    #controls{opacity:.42;transition:opacity .2s}
    #controls:hover{opacity:.95}
    .pad{width:104px;height:104px}
    #stick{width:42px;height:42px;left:29px;top:29px}
    #quest{bottom:140px}
    #minimapWrap{bottom:140px}
  }
  @media(max-height:520px){
    .card{width:min(96vw,700px);padding:12px 16px;border-radius:14px}
    .start-grid{flex-direction:row;align-items:center;text-align:left;gap:16px}
    .start-info{flex:1.05;min-width:0}
    .start-form{flex:1;min-width:0;text-align:center}
    h1{font-size:20px;margin:0 0 4px}
    .card p{font-size:12px;margin:3px 0}
    .best-badge{margin:4px 0;padding:2px 10px;font-size:11px}
    .hint{font-size:10px;line-height:1.35;margin-top:4px}
    input{width:100%;padding:8px 10px;margin:5px 0;font-size:13px}
    .btn-row .main{padding:9px 8px;font-size:13px}
    #status{font-size:10px;margin-top:4px}
    .stats-grid{grid-template-columns:repeat(4,1fr);gap:6px;margin:8px 0}
    .stat-box{padding:6px}.stat-box b{font-size:16px}
    .top{padding:6px 10px;gap:5px}
    .panel{padding:4px 8px;font-size:12px;border-radius:8px}
    .bar-bg{width:64px;height:6px}
    #msg{top:44px;font-size:11px;padding:3px 10px;max-width:58vw;pointer-events:none}
    #systems{left:10px;top:44px;flex-direction:row;flex-wrap:wrap;gap:4px;max-width:65vw}
    .sysbtn{padding:5px 7px;font-size:10px}
    #quest{left:10px;bottom:auto;top:76px;padding:5px 8px;font-size:10px;max-width:170px}
    #staminaBar{width:95px;height:5px}
    #minimapWrap{right:10px;top:44px;bottom:auto;padding:2px}
    #minimap{width:76px;height:76px}
    #controls{inset:auto 0 10px;padding:0 14px}
    .pad{width:96px;height:96px}
    #stick{width:38px;height:38px;left:27px;top:27px}
    .action{width:54px;height:54px;font-size:10px}
    #fire{width:66px;height:66px}
  }
  #ePrompt{position:fixed;left:50%;bottom:108px;transform:translateX(-50%);z-index:7;display:none;align-items:center;gap:9px;background:rgba(14,15,18,.84);backdrop-filter:blur(6px);border:1px solid rgba(255,255,255,.16);border-radius:10px;padding:6px 12px 6px 8px;color:#fff;cursor:pointer;box-shadow:0 6px 18px rgba(0,0,0,.5);pointer-events:auto;touch-action:manipulation;text-align:left;transition:transform .08s,background .12s}
  #ePrompt:active{transform:translateX(-50%) scale(.96);background:rgba(30,32,38,.92)}
  .ep-circle{width:32px;height:32px;border-radius:50%;background:rgba(255,255,255,.14);display:grid;place-items:center;flex-shrink:0}
  .ep-key{width:22px;height:22px;border:2px solid #fff;border-radius:5px;display:grid;place-items:center;font-weight:900;font-size:11px;color:#fff;background:rgba(0,0,0,.35)}
  .ep-text{display:flex;flex-direction:column;line-height:1.12}
  .ep-text small{font-size:9.5px;color:#b8c0c4;font-weight:600;margin:0}
  .ep-text b{font-size:12.5px;color:#fff;font-weight:800;white-space:nowrap}
  body.menu-open #ePrompt{display:none!important}
  @media(max-height:520px){#ePrompt{bottom:70px;padding:5px 10px 5px 7px;gap:7px;border-radius:9px}.ep-circle{width:28px;height:28px}.ep-key{width:19px;height:19px;font-size:10px;border-width:1.8px}.ep-text small{font-size:8.5px}.ep-text b{font-size:11px}}
</style>
</head>
<body class="menu-open">
<div id="damageFlash"></div>
<div id="lookZone"></div>
<div id="msg" style="display:none;opacity:0"></div>
<button id="ePrompt" type="button" aria-label="เก็บของ">
  <span class="ep-circle"><span class="ep-key">E</span></span>
  <span class="ep-text">
    <small id="ePromptSub">กล่องกระสุน</small>
    <b id="ePromptAct">เก็บกระสุน</b>
  </span>
</button>


<div id="start">
  <div class="card start-grid">
    <div class="start-info">
      <h1>🧟 ZOMBIE APOCALYPSE</h1>
      <p>เอาชีวิตรอดจากฝูงซอมบี้ในเมืองร้าง</p>
      <div class="best-badge">🏆 สถิติสูงสุด: <span id="startBest">0</span> ตัว</div>
      <small class="hint">คอม: WASD เดิน • Shift วิ่ง • คลิกยิง • R รีโหลด • E เก็บ • C คราฟต์ • H ยา • I กระเป๋า<br>มือถือ: จอยซ้ายเดิน • ปัดขวาหันกล้อง • ยิง/รีโหลด</small>
    </div>
    <div class="start-form">
      <input id="playerName" placeholder="ชื่อผู้รอดชีวิต (เช่น Alex)" maxlength="24">
      <input id="room" placeholder="ชื่อห้องออนไลน์ (เช่น TEAM01)" value="TEAM01" maxlength="32">
      <div class="btn-row">
        <button class="main" id="solo">เล่นคนเดียว</button>
        <button class="main alt" id="online">ออนไลน์กับเพื่อน</button>
      </div>
      <small id="status">โหมดออนไลน์ต้องรันเซิร์ฟเวอร์ Node.js</small>
    </div>
  </div>
</div>

<div id="gameover">
  <div class="card">
    <h1>☠ คุณไม่รอดชีวิต</h1>
    <p>ฝูงซอมบี้บุกประชิดตัวแล้ว ลองอีกครั้ง!</p>
    <div class="stats-grid">
      <div class="stat-box"><span>กำจัดได้</span><b id="goKills">0</b></div>
      <div class="stat-box"><span>สถิติสูงสุด</span><b id="goBest">0</b></div>
      <div class="stat-box"><span>เวฟสูงสุด</span><b id="goWave">1</b></div>
      <div class="stat-box"><span>เลเวล</span><b id="goLevel">1</b></div>
    </div>
    <button class="main" id="restartSolo">เล่นใหม่อีกครั้ง</button>
    <button class="main alt" id="backMenu">กลับหน้าเมนู</button>
  </div>
</div>

<div id="hud">
  <div class="top">
    <div class="panel hp-wrap">❤️ <span id="hp">100</span><div class="bar-bg"><div id="hpFill"></div></div></div>
    <div class="panel">🌊 WAVE <span id="wave">1</span></div>
    <div class="panel">🔫 <span id="ammo">12</span> / <span id="reserveHud">36</span></div>
    <div class="panel">☠ <span id="kills">0</span></div>
    <div class="panel">⭐ Lv.<span id="level">1</span></div>
  </div>
  <div id="cross"></div>
</div>

<div id="systems">
  <button id="invBtn" class="menu-yellow-btn">เมนู</button>
</div>

<div id="invOverlay">
  <div id="inventory">
    <div class="inv-tabs">
      <button class="inv-tab active" data-tab="items"><span>🎒</span><small>ไอเทม</small></button>
      <button class="inv-tab" data-tab="craft"><span>🛠️</span><small>คราฟต์</small></button>
      <button class="inv-tab" data-tab="stats"><span>🧍</span><small>ข้อมูล</small></button>
      <button class="inv-tab" data-tab="quest"><span>🎁</span><small>ภารกิจ</small></button>
      <button class="inv-tab" data-tab="settings"><span>⚙️</span><small>ตั้งค่า</small></button>
    </div>
    <div class="inv-window">
      <div class="inv-header">
        <span id="invTitle">ไอเทม</span>
        <button id="closeInv" aria-label="ปิด">✕</button>
      </div>
      <div class="inv-body" id="invBodyItems">
        <div class="inv-toolbar">
          <div class="inv-dd" id="invDd">
            <button type="button" class="inv-dd-btn" id="invDdBtn">
              <span id="invDdLabel">ทั้งหมด (6)</span>
              <span class="inv-dd-arrow">▼</span>
            </button>
            <div class="inv-dd-menu" id="invDdMenu">
              <button type="button" class="inv-dd-opt active" data-val="all">ทั้งหมด</button>
              <button type="button" class="inv-dd-opt" data-val="weapon">อาวุธ</button>
              <button type="button" class="inv-dd-opt" data-val="heal">ยา</button>
              <button type="button" class="inv-dd-opt" data-val="material">วัสดุ</button>
              <button type="button" class="inv-dd-opt" data-val="ammo">กระสุน</button>
            </div>
          </div>
          <div class="inv-search-wrap">
            <span>🔍</span>
            <input id="invSearch" type="text" placeholder="ค้นหา">
          </div>
        </div>
        <div class="inv-grid" id="invGrid"></div>
      </div>
      <div class="inv-body inv-hidden" id="invBodyCraft">
        <div class="inv-list" id="invCraftList"></div>
      </div>
      <div class="inv-body inv-hidden" id="invBodyStats">
        <div class="inv-stats">
          <div class="inv-stat"><span>ระดับ (Lv.)</span><b id="stLevel">1</b></div>
          <div class="inv-stat"><span>พลังชีวิต</span><b id="stHp">100</b></div>
          <div class="inv-stat"><span>ค่าประสบการณ์</span><b id="xp">0 / 100</b></div>
          <div class="inv-stat"><span>กำจัดซอมบี้</span><b id="stKills">0</b></div>
          <div class="inv-stat"><span>สถิติสูงสุด</span><b id="bestHud">0</b></div>
          <div class="inv-stat"><span>เวฟปัจจุบัน</span><b id="stWave">1</b></div>
        </div>
      </div>
      <div class="inv-body inv-hidden" id="invBodyQuest">
        <div class="inv-quest-card">
          <h4>📜 ภารกิจเอาชีวิตรอด</h4>
          <p>กำจัดซอมบี้ให้ครบ <b>10</b> ตัว</p>
          <p>ความคืบหน้า: <b id="questKills">0 / 10</b></p>
          <p>รางวัล: <b>+10 เศษวัสดุ</b> และ <b>+12 กระสุน</b></p>
        </div>
      </div>
      <div class="inv-body inv-hidden" id="invBodySettings">
        <div class="inv-list">
          <div class="inv-craft-row">
            <div><b>💾 DataStoreService</b><small id="dsStatus">พร้อมบันทึกอัตโนมัติ</small></div>
            <button class="inv-action-btn" id="invSaveBtn">บันทึก</button>
          </div>
          <button class="inv-action-btn" id="invRainBtn">🌧️ ฝนตก: เปิด</button>
          <button class="inv-action-btn" id="invMuteBtn">🔊 เสียง: เปิด</button>
          <button class="inv-action-btn danger" id="invResetSaveBtn">🗑 ล้างข้อมูลเซฟ (Reset)</button>
          <button class="inv-action-btn danger" id="invMenuBtn">🏠 กลับหน้าเมนูหลัก</button>
        </div>
      </div>
      <!-- hidden counters kept in sync for quick reads -->
      <span id="scrap" style="display:none">0</span>
      <span id="medkits" style="display:none">1</span>
      <span id="reserve" style="display:none">36</span>
    </div>
  </div>
</div>



<div id="minimapWrap">
  <canvas id="minimap" width="112" height="112"></canvas>
</div>

<div id="controls">
  <div class="pad" id="pad"><div id="stick"></div></div>
  <div class="actions">
    <button class="action" id="reload">รีโหลด</button>
    <button class="action" id="fire">ยิง</button>
  </div>
</div>


<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';

const $ = id => document.getElementById(id);

let scene, camera, renderer, player, playerRig, gun, knifeMesh, rifleMesh, muzzleLight, muzzleFlash, flashlight;
let skyDome, sunDisc, sunHalo, skyMat;
let playerWalkPhase = 0, knifeSwing = 0;
let rainEnabled = true, rainLines = null, rainPositions = null, rainCount = 240, puddles = [], waterRipples = [], waterMesh = null, waterBasePos = null, rainTime = 0;
const grassWindUniform = { value: 0 };
let hemiLight, dayLight, nightLampMaterials = [], litWindowMaterials = [];
let clock = new THREE.Clock();
let keys = {}, move = { x: 0, y: 0 };
let yaw = 0, pitch = 0;

let health = 100, ammo = 12, reserve = 36, kills = 0, wave = 1;
let game = false, reloading = false, reloadTimer = null;
let stamina = 100, scrap = 0, medkits = 1, xp = 0, level = 1, questKills = 0;
let worldTime = 0, lastShot = 0, spawnTimer = 0, gunRecoil = 0;
let msgTimer = null, hitFlashTimer = 0, damageFlashVal = 0;
let networkSyncTimer = 0, uiSyncTimer = 0;
let muted = false, audioCtx = null;

let zombies = [], loot = [], airdrops = [], rifles = [], colliders = [], tracers = [], particles = [];
let smokePuffs = [];
let remote = {}, socket = null, online = false, room = 'TEAM01', playerName = 'Survivor';
let airdropTimer = 0, ammoSpawnTimer = 0;

// Shared geometry & cached materials for hit particles (prevents GPU memory leak)
const sharedParticleGeo = new THREE.BoxGeometry(0.11, 0.11, 0.11);
const sharedParticleMats = new Map();
function getParticleMat(color) {
  if (!sharedParticleMats.has(color)) {
    sharedParticleMats.set(color, new THREE.MeshBasicMaterial({ color }));
  }
  return sharedParticleMats.get(color);
}

const dayColor = new THREE.Color(0xa6bcc7);
const duskColor = new THREE.Color(0xeb9260);
const nightColor = new THREE.Color(0x223347);
const workColor = new THREE.Color();

const MAP_LIMIT_X = 112;
const MAP_LIMIT_Z_MIN = -112;
const MAP_LIMIT_Z_MAX = 112;
const MAG_SIZE = 12;
const RIFLE_MAG = 30;
const RIFLE_COUNT = 20;
const AIRDROP_INTERVAL = 120; // ทุกๆ 2 นาที
let hasRifle = false, rifleAmmo = 0, rifleReserve = 0;

let memoryBestKills = 0;
function getBestKills() {
  try {
    return Number(localStorage.getItem('zombieBestKills') || memoryBestKills);
  } catch {
    return memoryBestKills;
  }
}
function saveBestKills(val) {
  const best = Math.max(getBestKills(), val);
  memoryBestKills = best;
  try {
    localStorage.setItem('zombieBestKills', String(best));
  } catch {}
  return best;
}

// Roblox-style DataStoreService for persistent player progress
const DataStoreService = {
  _mem: {},
  _key: 'ZombieApocalypseData_v1',
  _dirty: false,
  _lastSaved: null,
  GetAsync(key = this._key) {
    try {
      const raw = localStorage.getItem(key);
      if (raw) return JSON.parse(raw);
    } catch {}
    return this._mem[key] ? JSON.parse(this._mem[key]) : null;
  },
  SetAsync(key, value) {
    const serialized = JSON.stringify(value);
    this._mem[key] = serialized;
    try {
      localStorage.setItem(key, serialized);
    } catch {}
    this._lastSaved = new Date();
    this._dirty = false;
    return true;
  },
  RemoveAsync(key = this._key) {
    delete this._mem[key];
    try {
      localStorage.removeItem(key);
    } catch {}
    this._lastSaved = null;
    return true;
  },
  saveCurrent(silent = true) {
    const data = {
      level,
      xp,
      kills,
      wave,
      scrap,
      medkits,
      reserve,
      ammo,
      questKills,
      bestKills: saveBestKills(kills),
      hasRifle,
      rifleAmmo,
      rifleReserve,
      equippedWeapon,
      flashlightMode,
      muted,
      updatedAt: Date.now()
    };
    this.SetAsync(this._key, data);
    if ($('dsStatus')) {
      const t = this._lastSaved.toLocaleTimeString('th-TH', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
      $('dsStatus').textContent = `บันทึกล่าสุด: ${t}`;
    }
    if (!silent) showMsg('💾 บันทึกข้อมูล DataStore สำเร็จ!', 1800);
  },
  loadIntoGame() {
    const data = this.GetAsync(this._key);
    if (!data) return false;
    level = Math.max(1, Number(data.level) || 1);
    xp = Math.max(0, Number(data.xp) || 0);
    scrap = Math.max(0, Number(data.scrap) || 0);
    medkits = Math.max(0, Number(data.medkits) ?? 1);
    reserve = Math.max(0, Number(data.reserve) ?? 36);
    ammo = Math.max(0, Math.min(MAG_SIZE, Number(data.ammo) ?? MAG_SIZE));
    questKills = Math.max(0, Number(data.questKills) || 0);
    hasRifle = Boolean(data.hasRifle);
    rifleAmmo = Math.max(0, Math.min(RIFLE_MAG, Number(data.rifleAmmo) || 0));
    rifleReserve = Math.max(0, Number(data.rifleReserve) || 0);
    equippedWeapon = ['pistol', 'knife', 'rifle'].includes(data.equippedWeapon) ? data.equippedWeapon : 'pistol';
    if (equippedWeapon === 'rifle' && !hasRifle) equippedWeapon = 'pistol';
    flashlightMode = ['auto', 'on', 'off'].includes(data.flashlightMode) ? data.flashlightMode : 'auto';
    muted = Boolean(data.muted);
    if (data.bestKills) saveBestKills(Number(data.bestKills));
    syncWeaponVisibility();
    if ($('dsStatus')) $('dsStatus').textContent = 'โหลดข้อมูลเซฟแล้ว';
    return true;
  }
};
let autoSaveTimer = 0;

function showMsg(text, duration = 2000) {
  const el = $('msg');
  if (!text) {
    el.style.opacity = '0';
    el.style.display = 'none';
    return;
  }
  el.textContent = text;
  el.style.display = 'block';
  el.style.opacity = '1';
  clearTimeout(msgTimer);
  if (duration > 0) {
    msgTimer = setTimeout(() => {
      el.style.opacity = '0';
      el.style.display = 'none';
    }, duration);
  }
}

function ensureAudio() {
  if (muted) return null;
  if (!audioCtx) {
    const AC = window.AudioContext || window.webkitAudioContext;
    if (AC) audioCtx = new AC();
  }
  if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume().catch(() => {});
  return audioCtx;
}

function playTone(freq, endFreq, dur, type = 'triangle', vol = 0.09) {
  const ctx = ensureAudio();
  if (!ctx) return;
  const now = ctx.currentTime;
  const osc = ctx.createOscillator();
  const gain = ctx.createGain();
  osc.type = type;
  osc.frequency.setValueAtTime(freq, now);
  osc.frequency.exponentialRampToValueAtTime(Math.max(20, endFreq), now + dur);
  gain.gain.setValueAtTime(vol, now);
  gain.gain.exponentialRampToValueAtTime(0.001, now + dur);
  osc.connect(gain);
  gain.connect(ctx.destination);
  osc.start(now);
  osc.stop(now + dur);
}

function playNoise(dur, vol = 0.14) {
  const ctx = ensureAudio();
  if (!ctx) return;
  const bufSize = Math.floor(ctx.sampleRate * dur);
  const buffer = ctx.createBuffer(1, bufSize, ctx.sampleRate);
  const data = buffer.getChannelData(0);
  for (let i = 0; i < bufSize; i++) data[i] = (Math.random() * 2 - 1) * (1 - i / bufSize);
  const src = ctx.createBufferSource();
  src.buffer = buffer;
  const filter = ctx.createBiquadFilter();
  filter.type = 'lowpass';
  filter.frequency.value = 1400;
  const gain = ctx.createGain();
  gain.gain.value = vol;
  src.connect(filter);
  filter.connect(gain);
  gain.connect(ctx.destination);
  src.start();
}

const sfx = {
  shoot: () => { playNoise(0.11, 0.18); playTone(210, 48, 0.1, 'sawtooth', 0.08); },
  empty: () => playTone(520, 320, 0.05, 'square', 0.04),
  reload: () => { playTone(300, 480, 0.12, 'triangle', 0.06); setTimeout(() => playTone(460, 620, 0.1, 'triangle', 0.06), 280); },
  hit: () => playTone(160, 70, 0.09, 'sawtooth', 0.08),
  kill: () => playTone(260, 90, 0.18, 'square', 0.07),
  hurt: () => playTone(130, 55, 0.18, 'sawtooth', 0.1),
  loot: () => { playTone(520, 780, 0.1, 'triangle', 0.07); },
  heal: () => { playTone(440, 660, 0.16, 'sine', 0.08); setTimeout(() => playTone(660, 880, 0.18, 'sine', 0.07), 120); },
  levelUp: () => { playTone(440, 660, 0.12, 'triangle', 0.08); setTimeout(() => playTone(660, 990, 0.24, 'triangle', 0.08), 110); },
  wave: () => playTone(180, 320, 0.35, 'sawtooth', 0.06)
};

function createRifleMesh() {
  const g = new THREE.Group();
  const goldMat = new THREE.MeshStandardMaterial({ color: 0xdba92e, metalness: 0.78, roughness: 0.28, emissive: 0x3b2600, emissiveIntensity: 0.18 });
  const silverMat = new THREE.MeshStandardMaterial({ color: 0xc8d0d6, metalness: 0.72, roughness: 0.32 });
  const darkMat = new THREE.MeshStandardMaterial({ color: 0x22262b, metalness: 0.6, roughness: 0.45 });
  const pinkMat = new THREE.MeshStandardMaterial({ color: 0xff2b8a, emissive: 0x7a0f3e, emissiveIntensity: 0.35, roughness: 0.35 });

  // Receiver (gold body)
  const body = new THREE.Mesh(new THREE.BoxGeometry(0.11, 0.16, 0.66), goldMat);
  g.add(body);
  // Barrel (silver-gold tip)
  const barrel = new THREE.Mesh(new THREE.CylinderGeometry(0.032, 0.038, 0.68, 8), silverMat);
  barrel.rotation.x = Math.PI / 2;
  barrel.position.set(0, 0.025, -0.6);
  g.add(barrel);
  // Handguard
  const guard = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.12, 0.38), goldMat);
  guard.position.set(0, 0.01, -0.38);
  g.add(guard);
  // Magazine (gold ribbed mag)
  const mag = new THREE.Mesh(new THREE.BoxGeometry(0.075, 0.29, 0.12), goldMat);
  mag.position.set(0, -0.18, -0.14);
  mag.rotation.x = 0.24;
  g.add(mag);
  // Silver stock with gold core
  const stock = new THREE.Mesh(new THREE.BoxGeometry(0.095, 0.15, 0.38), silverMat);
  stock.position.set(0, -0.02, 0.45);
  g.add(stock);
  const stockTrim = new THREE.Mesh(new THREE.BoxGeometry(0.105, 0.06, 0.24), goldMat);
  stockTrim.position.set(0, -0.04, 0.42);
  g.add(stockTrim);
  // Pistol grip with pink accent
  const grip = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.18, 0.1), darkMat);
  grip.position.set(0, -0.14, 0.16);
  grip.rotation.x = -0.25;
  g.add(grip);
  const gripDot = new THREE.Mesh(new THREE.BoxGeometry(0.09, 0.06, 0.06), pinkMat);
  gripDot.position.set(0, -0.06, 0.12);
  g.add(gripDot);
  // Top rail
  const rail = new THREE.Mesh(new THREE.BoxGeometry(0.06, 0.055, 0.44), darkMat);
  rail.position.set(0, 0.105, -0.08);
  g.add(rail);
  return g;
}

function syncWeaponVisibility() {
  if (gun) gun.visible = equippedWeapon === 'pistol';
  if (knifeMesh) knifeMesh.visible = equippedWeapon === 'knife';
  if (rifleMesh) rifleMesh.visible = equippedWeapon === 'rifle';
}

function createRobloxFaceTexture() {
  const cv = document.createElement('canvas');
  cv.width = 256;
  cv.height = 256;
  const ctx = cv.getContext('2d');
  // Base pale warm cream skin
  ctx.fillStyle = '#f2dfd1';
  ctx.fillRect(0, 0, 256, 256);

  // Subtle blush
  ctx.fillStyle = 'rgba(240, 145, 145, 0.18)';
  ctx.beginPath(); ctx.ellipse(68, 162, 18, 10, 0, 0, Math.PI * 2); ctx.fill();
  ctx.beginPath(); ctx.ellipse(188, 162, 18, 10, 0, 0, Math.PI * 2); ctx.fill();

  // Eyebrows
  ctx.fillStyle = '#181414';
  ctx.beginPath();
  ctx.roundRect(76, 98, 28, 7, 3);
  ctx.roundRect(152, 98, 28, 7, 3);
  ctx.fill();

  // Big oval cartoon eyes with shine
  for (const ex of [92, 164]) {
    ctx.fillStyle = '#141214';
    ctx.beginPath();
    ctx.ellipse(ex, 134, 15, 22, 0, 0, Math.PI * 2);
    ctx.fill();
    // Upper white highlight
    ctx.fillStyle = '#ffffff';
    ctx.beginPath();
    ctx.ellipse(ex - 4, 124, 5.5, 7.5, -0.2, 0, Math.PI * 2);
    ctx.fill();
    // Lower tiny shine dot
    ctx.beginPath();
    ctx.arc(ex + 5, 144, 3, 0, Math.PI * 2);
    ctx.fill();
  }

  // Slight gentle smile
  ctx.strokeStyle = '#1c1818';
  ctx.lineWidth = 6;
  ctx.lineCap = 'round';
  ctx.beginPath();
  ctx.moveTo(106, 184);
  ctx.quadraticCurveTo(128, 193, 150, 184);
  ctx.stroke();

  const tex = new THREE.CanvasTexture(cv);
  tex.colorSpace = THREE.SRGBColorSpace;
  return tex;
}

const robloxFaceTex = createRobloxFaceTexture();
const toonOutlineMat = new THREE.MeshBasicMaterial({ color: 0x111116, side: THREE.BackSide });

function addOutline(mesh, scale = 1.055) {
  const ol = new THREE.Mesh(mesh.geometry, toonOutlineMat);
  ol.scale.setScalar(scale);
  mesh.add(ol);
}

function createPlayerModel(color = 0x162b8a, isRemote = false) {
  const g = new THREE.Group();
  const bodyRoot = new THREE.Group();
  g.add(bodyRoot);

  const skinMat = new THREE.MeshStandardMaterial({ color: 0xf2dfd1, roughness: 0.72 });
  const shirtColor = isRemote ? color : 0x13267a;
  const jacketMat = new THREE.MeshStandardMaterial({ color: shirtColor, roughness: 0.6, metalness: 0.08 });
  const pinkMat = new THREE.MeshStandardMaterial({ color: 0xff2b8a, roughness: 0.45, emissive: 0x5c092d, emissiveIntensity: 0.2 });
  const pantsMat = new THREE.MeshStandardMaterial({ color: 0x181a21, roughness: 0.8 });
  const shoeMat = new THREE.MeshStandardMaterial({ color: 0x14151a, roughness: 0.82 });
  const soleMat = new THREE.MeshStandardMaterial({ color: 0xf2f4f7, roughness: 0.65 });
  const hairMat = new THREE.MeshStandardMaterial({ color: 0x171414, roughness: 0.88 });
  const cuffMat = new THREE.MeshStandardMaterial({ color: 0x121216, roughness: 0.7 });

  // Blocky Roblox legs (pivot at hip y=0.78)
  const legs = [];
  for (const s of [-1, 1]) {
    const legPivot = new THREE.Group();
    legPivot.position.set(s * 0.21, 0.78, 0);

    // Blocky black pants
    const legMesh = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.58, 0.38), pantsMat);
    legMesh.position.y = -0.29;
    legMesh.castShadow = true;
    addOutline(legMesh, 1.045);
    legPivot.add(legMesh);

    // Hot-pink vertical stripe on outer side
    const pStripe = new THREE.Mesh(new THREE.BoxGeometry(0.035, 0.54, 0.09), pinkMat);
    pStripe.position.set(s * 0.195, -0.28, 0);
    legPivot.add(pStripe);

    // Black sneaker with white sole & horizontal lace bars
    const shoe = new THREE.Mesh(new THREE.BoxGeometry(0.39, 0.18, 0.44), shoeMat);
    shoe.position.set(0, -0.66, -0.03);
    shoe.castShadow = true;
    addOutline(shoe, 1.045);
    legPivot.add(shoe);

    const sole = new THREE.Mesh(new THREE.BoxGeometry(0.41, 0.065, 0.46), soleMat);
    sole.position.set(0, -0.75, -0.03);
    legPivot.add(sole);

    // White lace stripes on front of shoe
    for (let li = 0; li < 2; li++) {
      const lace = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.025, 0.03), soleMat);
      lace.position.set(0, -0.63 - li * 0.055, -0.255);
      legPivot.add(lace);
    }

    bodyRoot.add(legPivot);
    legs.push(legPivot);
  }

  // Wide blocky Roblox torso (deep royal blue)
  const torso = new THREE.Mesh(new THREE.BoxGeometry(0.84, 0.76, 0.44), jacketMat);
  torso.position.y = 1.16;
  torso.castShadow = true;
  addOutline(torso, 1.04);
  bodyRoot.add(torso);

  // Hot-pink collar & chest trim
  const collar = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.08, 0.46), pinkMat);
  collar.position.set(0, 1.54, 0);
  bodyRoot.add(collar);

  const belt = new THREE.Mesh(new THREE.BoxGeometry(0.86, 0.06, 0.46), cuffMat);
  belt.position.set(0, 0.81, 0);
  bodyRoot.add(belt);

  // Blocky Roblox head with cartoon face on front (-Z faces forward)
  const headMats = [
    skinMat, // +X
    skinMat, // -X
    skinMat, // +Y
    skinMat, // -Y
    skinMat, // +Z (back)
    new THREE.MeshStandardMaterial({ map: robloxFaceTex, roughness: 0.72 }) // -Z (front)
  ];
  const head = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.56, 0.54), headMats);
  head.position.y = 1.84;
  head.castShadow = true;
  addOutline(head, 1.045);
  bodyRoot.add(head);

  // Messy spiky black hair covering top, back, and sides
  const hairGroup = new THREE.Group();
  hairGroup.position.set(0, 1.86, 0);
  const hairCap = new THREE.Mesh(new THREE.BoxGeometry(0.64, 0.28, 0.62), hairMat);
  hairCap.position.set(0, 0.22, 0.02);
  hairCap.castShadow = true;
  hairGroup.add(hairCap);

  const hairBack = new THREE.Mesh(new THREE.BoxGeometry(0.62, 0.44, 0.24), hairMat);
  hairBack.position.set(0, 0.06, 0.24);
  hairGroup.add(hairBack);

  for (const s of [-1, 1]) {
    const sideBurn = new THREE.Mesh(new THREE.BoxGeometry(0.11, 0.32, 0.44), hairMat);
    sideBurn.position.set(s * 0.29, 0.08, 0.04);
    hairGroup.add(sideBurn);
  }

  // Bangs & messy hair spikes
  const spikeDefs = [
    [-0.18, 0.22, -0.26, 0.16, 0.16, 0.16, -0.35, 0.2, 0.2],
    [0.0, 0.24, -0.27, 0.18, 0.14, 0.15, -0.4, 0, -0.1],
    [0.18, 0.22, -0.26, 0.16, 0.16, 0.16, -0.32, -0.2, -0.2],
    [-0.24, 0.38, -0.1, 0.15, 0.26, 0.16, 0.2, 0.3, 0.65],
    [0.24, 0.38, -0.08, 0.15, 0.26, 0.16, 0.15, -0.3, -0.62],
    [-0.12, 0.42, 0.04, 0.16, 0.28, 0.16, 0.3, 0.1, 0.38],
    [0.12, 0.42, 0.06, 0.16, 0.28, 0.16, 0.25, -0.1, -0.34],
    [0.0, 0.44, -0.06, 0.17, 0.3, 0.17, -0.25, 0.1, 0.08],
    [-0.31, 0.28, 0.12, 0.14, 0.24, 0.15, 0.35, 0.4, 0.85],
    [0.31, 0.28, 0.12, 0.14, 0.24, 0.15, 0.35, -0.4, -0.85],
    [0.0, 0.32, 0.28, 0.2, 0.24, 0.16, 0.65, 0, 0],
    [-0.19, 0.26, 0.28, 0.16, 0.2, 0.15, 0.6, 0.3, 0.35],
    [0.19, 0.26, 0.28, 0.16, 0.2, 0.15, 0.6, -0.3, -0.35]
  ];
  for (const [x, y, z, w, h, d, rx, ry, rz] of spikeDefs) {
    const sp = new THREE.Mesh(new THREE.ConeGeometry(Math.max(w, d) * 0.55, h, 4), hairMat);
    sp.position.set(x, y, z);
    sp.rotation.set(rx, ry, rz);
    hairGroup.add(sp);
  }
  bodyRoot.add(hairGroup);

  // Blocky Left Arm (blue shoulder sleeve w/ pink trim + dark band + cream forearm)
  const leftArmPivot = new THREE.Group();
  leftArmPivot.position.set(-0.6, 1.44, 0);
  const leftSleeve = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.36, 0.36), jacketMat);
  leftSleeve.position.y = -0.14;
  leftSleeve.castShadow = true;
  addOutline(leftSleeve, 1.05);
  leftArmPivot.add(leftSleeve);
  const leftPink = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.055, 0.38), pinkMat);
  leftPink.position.y = -0.31;
  leftArmPivot.add(leftPink);
  const leftForearm = new THREE.Mesh(new THREE.BoxGeometry(0.33, 0.42, 0.33), skinMat);
  leftForearm.position.y = -0.52;
  leftForearm.castShadow = true;
  addOutline(leftForearm, 1.045);
  leftArmPivot.add(leftForearm);
  const leftBand = new THREE.Mesh(new THREE.BoxGeometry(0.345, 0.05, 0.345), cuffMat);
  leftBand.position.y = -0.54;
  leftArmPivot.add(leftBand);
  bodyRoot.add(leftArmPivot);

  // Blocky Right Arm (raised forward holding gun, knife, or golden rifle)
  const rightArmPivot = new THREE.Group();
  rightArmPivot.position.set(0.6, 1.44, 0);
  rightArmPivot.rotation.x = Math.PI * 0.42;
  const rightSleeve = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.36, 0.36), jacketMat);
  rightSleeve.position.y = -0.14;
  rightSleeve.castShadow = true;
  addOutline(rightSleeve, 1.05);
  rightArmPivot.add(rightSleeve);
  const rightPink = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.055, 0.38), pinkMat);
  rightPink.position.y = -0.31;
  rightArmPivot.add(rightPink);
  const rightForearm = new THREE.Mesh(new THREE.BoxGeometry(0.33, 0.42, 0.33), skinMat);
  rightForearm.position.y = -0.52;
  rightForearm.castShadow = true;
  addOutline(rightForearm, 1.045);
  rightArmPivot.add(rightForearm);
  const rightBand = new THREE.Mesh(new THREE.BoxGeometry(0.345, 0.05, 0.345), cuffMat);
  rightBand.position.y = -0.54;
  rightArmPivot.add(rightBand);

  // Gun attached to right hand
  const weapon = new THREE.Group();
  const barrel = new THREE.Mesh(
    new THREE.BoxGeometry(0.11, 0.14, 0.72),
    new THREE.MeshStandardMaterial({ color: 0x1b2024, metalness: 0.65, roughness: 0.35 })
  );
  weapon.add(barrel);
  const grip = new THREE.Mesh(
    new THREE.BoxGeometry(0.09, 0.22, 0.16),
    new THREE.MeshStandardMaterial({ color: 0x4b3b2c, roughness: 0.8 })
  );
  grip.position.set(0, -0.14, 0.18);
  weapon.add(grip);
  weapon.position.set(0, -0.6, 0.22);
  weapon.rotation.x = -Math.PI * 0.42;
  rightArmPivot.add(weapon);

  // Survival knife attached to right hand (shown when knife equipped)
  const knife = new THREE.Group();
  const kHandle = new THREE.Mesh(
    new THREE.BoxGeometry(0.07, 0.16, 0.08),
    new THREE.MeshStandardMaterial({ color: 0x3b2a1e, roughness: 0.85 })
  );
  knife.add(kHandle);
  const kGuard = new THREE.Mesh(
    new THREE.BoxGeometry(0.16, 0.04, 0.09),
    new THREE.MeshStandardMaterial({ color: 0xb8973d, metalness: 0.6, roughness: 0.4 })
  );
  kGuard.position.y = 0.09;
  knife.add(kGuard);
  const kBlade = new THREE.Mesh(
    new THREE.BoxGeometry(0.045, 0.42, 0.1),
    new THREE.MeshStandardMaterial({ color: 0xd9e3e8, metalness: 0.85, roughness: 0.2 })
  );
  kBlade.position.y = 0.31;
  knife.add(kBlade);
  knife.position.set(0, -0.66, 0.1);
  knife.rotation.x = -Math.PI * 0.5;
  knife.visible = false;
  rightArmPivot.add(knife);

  // Golden assault rifle attached to right hand (shown when rifle equipped)
  const rifle = createRifleMesh();
  rifle.position.set(-0.08, -0.58, 0.2);
  rifle.rotation.x = -Math.PI * 0.42;
  rifle.visible = false;
  rightArmPivot.add(rifle);

  bodyRoot.add(rightArmPivot);

  return { group: g, bodyRoot, legs, leftArmPivot, rightArmPivot, weapon, knife, rifle };
}

function addCollider(cx, cz, w, d) {
  colliders.push({ minX: cx - w / 2, maxX: cx + w / 2, minZ: cz - d / 2, maxZ: cz + d / 2 });
}

function buildCity() {
  const ground = new THREE.Mesh(
    new THREE.PlaneGeometry(340, 340),
    new THREE.MeshStandardMaterial({ color: 0x3b443c, roughness: 1 })
  );
  ground.rotation.x = -Math.PI / 2;
  ground.receiveShadow = true;
  scene.add(ground);

  const roadMat = new THREE.MeshStandardMaterial({ color: 0x1b2226, roughness: 0.28, metalness: 0.35 });
  const dashMat = new THREE.MeshBasicMaterial({ color: 0xd8c673 });
  const sidewalkMat = new THREE.MeshStandardMaterial({ color: 0x5d6466, roughness: 0.95 });

  // Vertical avenues (along Z)
  const vRoads = [-56, 0, 56];
  for (const rx of vRoads) {
    const r = new THREE.Mesh(new THREE.PlaneGeometry(13, 244), roadMat);
    r.rotation.x = -Math.PI / 2;
    r.position.set(rx, 0.02, 0);
    r.receiveShadow = true;
    scene.add(r);
    for (let z = -112; z <= 112; z += 8) {
      const dash = new THREE.Mesh(new THREE.PlaneGeometry(0.26, 3.4), dashMat);
      dash.rotation.x = -Math.PI / 2;
      dash.position.set(rx, 0.035, z);
      scene.add(dash);
    }
  }

  // Horizontal avenues (along X)
  const hRoads = [-56, 0, 56];
  for (const rz of hRoads) {
    const r = new THREE.Mesh(new THREE.PlaneGeometry(244, 13), roadMat);
    r.rotation.x = -Math.PI / 2;
    r.position.set(0, 0.025, rz);
    r.receiveShadow = true;
    scene.add(r);
    for (let x = -112; x <= 112; x += 8) {
      const dash = new THREE.Mesh(new THREE.PlaneGeometry(3.4, 0.26), dashMat);
      dash.rotation.x = -Math.PI / 2;
      dash.position.set(x, 0.038, rz);
      scene.add(dash);
    }
  }

  // Main avenue sidewalks
  for (const s of [-1, 1]) {
    const sw = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.14, 240), sidewalkMat);
    sw.position.set(s * 7.7, 0.07, 0);
    sw.receiveShadow = true;
    scene.add(sw);
  }

  // Procedural cracked & scorched concrete texture for destroyed buildings
  function createDamagedConcreteTexture(hexBase) {
    const cv = document.createElement('canvas');
    cv.width = 256;
    cv.height = 256;
    const ctx = cv.getContext('2d');
    ctx.fillStyle = '#' + hexBase.toString(16).padStart(6, '0');
    ctx.fillRect(0, 0, 256, 256);

    // Blast scorch marks & grime patches
    for (let i = 0; i < 65; i++) {
      const gx = Math.random() * 256;
      const gy = Math.random() * 256;
      const gr = 14 + Math.random() * 38;
      const grad = ctx.createRadialGradient(gx, gy, 2, gx, gy, gr);
      grad.addColorStop(0, i % 3 === 0 ? 'rgba(18,16,15,0.45)' : 'rgba(54,48,42,0.32)');
      grad.addColorStop(1, 'rgba(0,0,0,0)');
      ctx.fillStyle = grad;
      ctx.beginPath();
      ctx.arc(gx, gy, gr, 0, Math.PI * 2);
      ctx.fill();
    }

    // Jagged structural cracks
    ctx.strokeStyle = 'rgba(16,16,18,0.68)';
    for (let c = 0; c < 14; c++) {
      ctx.lineWidth = 1.2 + Math.random() * 2.2;
      let cx = Math.random() * 256;
      let cy = Math.random() * 256;
      ctx.beginPath();
      ctx.moveTo(cx, cy);
      for (let s = 0; s < 5; s++) {
        cx += (Math.random() - 0.5) * 44;
        cy += (Math.random() - 0.3) * 40;
        ctx.lineTo(cx, cy);
      }
      ctx.stroke();
    }
    const tex = new THREE.CanvasTexture(cv);
    tex.colorSpace = THREE.SRGBColorSpace;
    tex.wrapS = THREE.RepeatWrapping;
    tex.wrapT = THREE.RepeatWrapping;
    return tex;
  }

  // Multi-block destroyed buildings across the whole city
  const buildingColors = [0x4c504d, 0x5c534a, 0x3b4244, 0x524942, 0x45494d];
  const dmgMats = buildingColors.map(c => new THREE.MeshStandardMaterial({
    map: createDamagedConcreteTexture(c),
    roughness: 0.96
  }));
  const darkDebrisMat = new THREE.MeshStandardMaterial({ color: 0x2a2927, roughness: 0.98 });
  const rebarMat = new THREE.MeshStandardMaterial({ color: 0x4f3024, metalness: 0.65, roughness: 0.72 });
  const brokenHoleMat = new THREE.MeshBasicMaterial({ color: 0x0c0f12 });
  const vineRuinsMat = new THREE.MeshStandardMaterial({ color: 0x2b4d22, roughness: 0.95 });

  const blockCenters = [-84, -28, 28, 84];
  let bIdx = 0;

  for (const bx of blockCenters) {
    for (const bz of blockCenters) {
      const countInBlock = (Math.abs(bx) === 28 && Math.abs(bz) === 28) ? 2 : 3;
      for (let k = 0; k < countInBlock; k++) {
        bIdx++;
        const w = 7 + (bIdx % 3) * 2.2;
        const d = 6.5 + ((bIdx + 1) % 3) * 2.0;
        const h = 6 + ((bIdx * 5) % 15);
        const ox = (k - (countInBlock - 1) / 2) * 11.5;
        const oz = ((k % 2) * 2 - 1) * 9.5;
        const x = bx + ox;
        const z = bz + oz;

        const grp = new THREE.Group();
        const bMat = dmgMats[bIdx % dmgMats.length];

        // Main cracked concrete body
        const b = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), bMat);
        b.position.y = h / 2;
        b.castShadow = true;
        b.receiveShadow = true;
        grp.add(b);

        // Dark collapsed roof cavity on top
        const cavity = new THREE.Mesh(new THREE.BoxGeometry(w * 0.78, 0.5, d * 0.78), brokenHoleMat);
        cavity.position.y = h - 0.1;
        grp.add(cavity);

        // Jagged broken parapet chunks around the ruined top (irregular silhouette)
        const chunkCount = 4 + (bIdx % 3);
        for (let ci = 0; ci < chunkCount; ci++) {
          const cw = 1.6 + Math.random() * (w * 0.35);
          const ch = 0.8 + Math.random() * 2.6;
          const cd = 1.4 + Math.random() * 2.2;
          const side = ci % 2 === 0 ? -1 : 1;
          const chunk = new THREE.Mesh(new THREE.BoxGeometry(cw, ch, cd), bMat);
          chunk.position.set(
            side * (w * 0.36 - Math.random() * 0.8),
            h + ch * 0.35,
            (Math.random() - 0.5) * (d * 0.72)
          );
          chunk.rotation.z = (Math.random() - 0.5) * 0.25;
          grp.add(chunk);
        }

        // Slanted collapsed floor slab resting off the broken roof edge
        if (bIdx % 2 === 0) {
          const slab = new THREE.Mesh(new THREE.BoxGeometry(w * 0.55, 0.38, d * 0.5), darkDebrisMat);
          slab.position.set((bIdx % 4 === 0 ? 1 : -1) * w * 0.18, h + 0.45, 0);
          slab.rotation.z = (bIdx % 4 === 0 ? -1 : 1) * 0.38;
          slab.rotation.x = 0.12;
          grp.add(slab);
        }

        // Protruding bent rusted steel rebar rods from destroyed top
        for (let ri = 0; ri < 3; ri++) {
          const rod = new THREE.Mesh(new THREE.CylinderGeometry(0.055, 0.06, 1.4 + Math.random() * 1.4, 5), rebarMat);
          rod.position.set((Math.random() - 0.5) * w * 0.65, h + 0.75, (Math.random() - 0.5) * d * 0.65);
          rod.rotation.set((Math.random() - 0.5) * 0.65, 0, (Math.random() - 0.5) * 0.65);
          grp.add(rod);
        }

        // Rubble mound slumped against base of the building
        for (let rb = 0; rb < 3; rb++) {
          const rock = new THREE.Mesh(new THREE.DodecahedronGeometry(0.8 + Math.random() * 0.75, 0), darkDebrisMat);
          const sideSign = x >= 0 ? -1 : 1;
          rock.position.set(sideSign * (w / 2 + 0.45), 0.35, (rb - 1) * (d * 0.32));
          rock.scale.set(1.2, 0.55, 1.1);
          rock.rotation.set(Math.random(), Math.random(), Math.random());
          grp.add(rock);
        }

        // Blown-out dark windows (mostly shattered, rare faint warm flicker)
        const rows = Math.max(1, Math.min(4, Math.floor(h / 3.8)));
        const sideSign = x >= 0 ? -1 : 1;
        const faceX = sideSign * (w / 2 + 0.04);
        for (let r = 0; r < rows; r++) {
          for (let c = -1; c <= 1; c++) {
            const isLit = Math.random() < 0.06;
            const winMat = isLit
              ? new THREE.MeshStandardMaterial({ color: 0x3b2c1d, emissive: 0xff8833, emissiveIntensity: 0.25, roughness: 0.4 })
              : brokenHoleMat;
            if (isLit) litWindowMaterials.push(winMat);
            const win = new THREE.Mesh(new THREE.BoxGeometry(0.08, 1.15 + Math.random() * 0.35, 1.05), winMat);
            const wy = 2.2 + r * 3.1;
            if (wy < h - 1.4) {
              win.position.set(faceX, wy, c * 2.1);
              grp.add(win);
            }
          }
        }

        // Occasional overgrown vine strip draped down broken edge
        if (bIdx % 3 === 0) {
          const vLen = Math.min(h - 1, 3 + Math.random() * 5);
          const vine = new THREE.Mesh(new THREE.BoxGeometry(0.28, vLen, 0.55), vineRuinsMat);
          vine.position.set(sideSign * (w / 2 + 0.08), h - vLen / 2, (Math.random() - 0.5) * d * 0.6);
          grp.add(vine);
        }

        // Slight structural tilt on select collapsed buildings
        grp.position.set(x, 0, z);
        if (bIdx % 5 === 0) {
          grp.rotation.z = (bIdx % 2 === 0 ? 1 : -1) * 0.055;
        }
        scene.add(grp);
        addCollider(x, z, w, d);
      }
    }
  }

  // Dark blast craters & scorch marks along the roads
  const craterMat = new THREE.MeshBasicMaterial({ color: 0x0d0e0f, transparent: true, opacity: 0.62, depthWrite: false });
  const craterSpots = [
    [-1.8, -20, 2.2], [2.4, -36, 1.9], [-2.2, 26, 2.0], [1.6, -64, 2.4],
    [-55, -8, 2.1], [57, 14, 2.3], [-28, 56, 2.0], [32, -56, 2.2]
  ];
  for (const [cx, cz, cr] of craterSpots) {
    const crMesh = new THREE.Mesh(new THREE.CircleGeometry(cr, 14), craterMat);
    crMesh.rotation.x = -Math.PI / 2;
    crMesh.position.set(cx, 0.042, cz);
    scene.add(crMesh);
  }

  // Soft dark smoke plumes slowly rising from ruined buildings
  const smokeMat = new THREE.MeshBasicMaterial({ color: 0x292625, transparent: true, opacity: 0.24, depthWrite: false });
  const smokeOrigins = [
    [-14, 13.5, -6], [15, 7.5, -10], [-28, 15, -36], [28, 14, -22], [0, 10.5, -46]
  ];
  for (const [sx, sy, sz] of smokeOrigins) {
    for (let pi = 0; pi < 3; pi++) {
      const puff = new THREE.Mesh(new THREE.SphereGeometry(2.1 + pi * 0.9, 8, 6), smokeMat);
      puff.position.set(sx + (Math.random() - 0.5) * 2, sy + pi * 3.8, sz + (Math.random() - 0.5) * 2);
      puff.userData = { baseX: sx, baseY: sy, baseZ: sz, phase: pi * 0.33 + Math.random() * 0.2 };
      scene.add(puff);
      smokePuffs.push(puff);
    }
  }

  // Streetlamps along main avenues
  const poleMat = new THREE.MeshStandardMaterial({ color: 0x2f383b, metalness: 0.6, roughness: 0.5 });
  for (const rx of vRoads) {
    for (let z = -96; z <= 96; z += 28) {
      if (Math.abs(z) % 56 < 9) continue;
      for (const s of [-1, 1]) {
        const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.12, 5.2, 6), poleMat);
        pole.position.set(rx + s * 7.2, 2.6, z);
        scene.add(pole);

        const arm = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.1, 0.1), poleMat);
        arm.position.set(rx + s * 6.5, 5.15, z);
        scene.add(arm);

        const bulbMat = new THREE.MeshStandardMaterial({
          color: 0xffe4b5,
          emissive: 0xffc86b,
          emissiveIntensity: 0.25
        });
        nightLampMaterials.push(bulbMat);
        const bulb = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.14, 0.24), bulbMat);
        bulb.position.set(rx + s * 5.85, 5.06, z);
        scene.add(bulb);

      }
    }
  }

  // Abandoned cars scattered across avenues
  const carPositions = [
    { x: -3.2, z: -14, rot: 0.22, color: 0x6e3531 },
    { x: 3.1, z: -34, rot: -0.35, color: 0x3a5261 },
    { x: -2.8, z: -72, rot: 0.08, color: 0x686958 },
    { x: 3.2, z: 32, rot: -0.18, color: 0x5c3e32 },
    { x: -53, z: -20, rot: 0.15, color: 0x3e545c },
    { x: 59, z: 18, rot: -0.25, color: 0x66403a },
    { x: -24, z: 53, rot: 1.45, color: 0x4b5c49 },
    { x: 26, z: -59, rot: 1.68, color: 0x574c3f }
  ];
  for (const cp of carPositions) {
    const car = new THREE.Group();
    const chassis = new THREE.Mesh(
      new THREE.BoxGeometry(1.9, 0.72, 3.8),
      new THREE.MeshStandardMaterial({ color: cp.color, roughness: 0.75, metalness: 0.25 })
    );
    chassis.position.y = 0.56;
    chassis.castShadow = true;
    chassis.receiveShadow = true;
    car.add(chassis);
    const cabin = new THREE.Mesh(
      new THREE.BoxGeometry(1.65, 0.62, 1.9),
      new THREE.MeshStandardMaterial({ color: 0x222b2e, roughness: 0.5, metalness: 0.3 })
    );
    cabin.position.set(0, 1.18, -0.15);
    car.add(cabin);
    car.position.set(cp.x, 0, cp.z);
    car.rotation.y = cp.rot;
    if (Math.abs(cp.z) > 25) car.rotation.z = cp.rot > 0 ? 0.14 : -0.14;
    scene.add(car);
    addCollider(cp.x, cp.z, 2.0, 3.6);
  }
}

function isClearSpawn(x, z, radius = 1.1) {
  for (const c of colliders) {
    if (x > c.minX - radius && x < c.maxX + radius && z > c.minZ - radius && z < c.maxZ + radius) return false;
  }
  return true;
}

function getRandomRoadPoint(nearPlayer = false, maxDist = 75) {
  const roads = [-56, 0, 56];
  for (let attempt = 0; attempt < 25; attempt++) {
    let x, z;
    if (Math.random() < 0.5) {
      x = roads[Math.floor(Math.random() * roads.length)] + (Math.random() - 0.5) * 10;
      z = nearPlayer
        ? THREE.MathUtils.clamp(player.position.z + (Math.random() - 0.5) * maxDist * 2, MAP_LIMIT_Z_MIN + 8, MAP_LIMIT_Z_MAX - 8)
        : (Math.random() * 2 - 1) * (MAP_LIMIT_Z_MAX - 10);
    } else {
      z = roads[Math.floor(Math.random() * roads.length)] + (Math.random() - 0.5) * 10;
      x = nearPlayer
        ? THREE.MathUtils.clamp(player.position.x + (Math.random() - 0.5) * maxDist * 2, -MAP_LIMIT_X + 8, MAP_LIMIT_X - 8)
        : (Math.random() * 2 - 1) * (MAP_LIMIT_X - 10);
    }
    if (isClearSpawn(x, z, 1.3)) return { x, z };
  }
  return { x: (Math.random() - 0.5) * 8, z: (Math.random() - 0.5) * 8 };
}

function createHotelSignTexture() {
  const cv = document.createElement('canvas');
  cv.width = 512;
  cv.height = 160;
  const ctx = cv.getContext('2d');
  // Rusted faded red background
  ctx.fillStyle = '#6e2820';
  ctx.fillRect(0, 0, 512, 160);
  // Grime & rust blotches
  for (let i = 0; i < 160; i++) {
    ctx.fillStyle = i % 2 === 0 ? 'rgba(35,18,12,0.32)' : 'rgba(130,68,36,0.28)';
    ctx.fillRect(Math.random() * 512, Math.random() * 160, 8 + Math.random() * 34, 6 + Math.random() * 24);
  }
  // Dark rusted border
  ctx.strokeStyle = '#2d1c16';
  ctx.lineWidth = 10;
  ctx.strokeRect(5, 5, 502, 150);
  // Weathered white HOTEL lettering
  ctx.font = '900 104px system-ui, Arial, sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillStyle = '#e8dfd5';
  ctx.fillText('HOTEL', 256, 86);
  // Scratch/rust streaks over text
  for (let i = 0; i < 45; i++) {
    ctx.fillStyle = 'rgba(72,26,20,0.45)';
    ctx.fillRect(Math.random() * 512, Math.random() * 160, 4 + Math.random() * 14, 18 + Math.random() * 48);
  }
  const tex = new THREE.CanvasTexture(cv);
  tex.colorSpace = THREE.SRGBColorSpace;
  return tex;
}

function createRadiationSignTexture() {
  const cv = document.createElement('canvas');
  cv.width = 384;
  cv.height = 256;
  const ctx = cv.getContext('2d');
  ctx.fillStyle = '#b59226';
  ctx.fillRect(0, 0, 384, 256);
  for (let i = 0; i < 140; i++) {
    ctx.fillStyle = i % 2 === 0 ? 'rgba(42,30,12,0.3)' : 'rgba(92,62,22,0.25)';
    ctx.fillRect(Math.random() * 384, Math.random() * 256, 10 + Math.random() * 30, 8 + Math.random() * 28);
  }
  ctx.strokeStyle = '#1f1c14';
  ctx.lineWidth = 12;
  ctx.strokeRect(6, 6, 372, 244);

  // Radiation trefoil symbol
  const cx = 192, cy = 128;
  ctx.fillStyle = '#1a1914';
  for (let i = 0; i < 3; i++) {
    const start = (i * Math.PI * 2) / 3 - Math.PI / 6;
    ctx.beginPath();
    ctx.moveTo(cx, cy);
    ctx.arc(cx, cy, 88, start, start + Math.PI / 3);
    ctx.closePath();
    ctx.fill();
  }
  ctx.fillStyle = '#b59226';
  ctx.beginPath();
  ctx.arc(cx, cy, 28, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = '#1a1914';
  ctx.beginPath();
  ctx.arc(cx, cy, 15, 0, Math.PI * 2);
  ctx.fill();

  const tex = new THREE.CanvasTexture(cv);
  tex.colorSpace = THREE.SRGBColorSpace;
  return tex;
}

function buildAbandonedCityProps() {
  const concreteMat = new THREE.MeshStandardMaterial({ color: 0x5c5852, roughness: 0.96 });
  const darkConcreteMat = new THREE.MeshStandardMaterial({ color: 0x3b3835, roughness: 0.98 });
  const rustMetalMat = new THREE.MeshStandardMaterial({ color: 0x5a3426, metalness: 0.55, roughness: 0.78 });
  const vineMat = new THREE.MeshStandardMaterial({ color: 0x2f5425, roughness: 0.95 });
  const holeMat = new THREE.MeshBasicMaterial({ color: 0x101316 });

  function addVines(parent, x, y, z, width, count) {
    for (let i = 0; i < count; i++) {
      const len = 1.6 + Math.random() * 3.8;
      const v = new THREE.Mesh(new THREE.BoxGeometry(0.42 + Math.random() * 0.4, len, 0.24), vineMat);
      v.position.set(x + (Math.random() - 0.5) * width, y - len * 0.45, z);
      parent.add(v);
    }
  }

  // 1) Ruined HOTEL building (left side of central avenue, facing spawn)
  const hotel = new THREE.Group();
  const hBody = new THREE.Mesh(new THREE.BoxGeometry(11, 13.5, 16), concreteMat);
  hBody.position.y = 6.75;
  hBody.castShadow = true;
  hBody.receiveShadow = true;
  hotel.add(hBody);
  // Broken top parapet blocks
  for (let i = 0; i < 4; i++) {
    const chunk = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.8 + Math.random() * 1.1, 2.6), darkConcreteMat);
    chunk.position.set(3.8 - i * 2.1, 13.7, -5.5 + i * 3.4);
    hotel.add(chunk);
  }
  // Dark hollow window openings facing avenue (+X)
  for (let row = 0; row < 3; row++) {
    for (let col = 0; col < 3; col++) {
      const win = new THREE.Mesh(new THREE.BoxGeometry(0.14, 1.85, 2.6), holeMat);
      win.position.set(5.53, 3.2 + row * 3.4, -4.6 + col * 4.6);
      hotel.add(win);
    }
  }
  // Rusty HOTEL sign mounted across the front facing street (+X)
  const hotelSign = new THREE.Mesh(
    new THREE.BoxGeometry(0.28, 2.5, 8.2),
    new THREE.MeshStandardMaterial({ map: createHotelSignTexture(), roughness: 0.85, metalness: 0.15 })
  );
  hotelSign.position.set(5.68, 5.1, 0.2);
  hotel.add(hotelSign);
  addVines(hotel, 5.55, 13.3, 0, 11, 7);
  addVines(hotel, 5.65, 6.2, -3.5, 5, 4);
  hotel.position.set(-14.2, 0, -4);
  scene.add(hotel);
  addCollider(-14.2, -4, 11, 16);

  // 2) Abandoned corner building with yellow Radiation billboard (right side of central avenue)
  const radBldg = new THREE.Group();
  const rBody = new THREE.Mesh(new THREE.BoxGeometry(11, 6.8, 14), concreteMat);
  rBody.position.y = 3.4;
  rBody.castShadow = true;
  rBody.receiveShadow = true;
  radBldg.add(rBody);
  // Roof overhang
  const overhang = new THREE.Mesh(new THREE.BoxGeometry(12.2, 0.55, 14.8), darkConcreteMat);
  overhang.position.set(-0.3, 6.95, 0);
  radBldg.add(overhang);
  // Dark shattered storefront openings facing avenue (-X)
  for (let col = 0; col < 3; col++) {
    const sf = new THREE.Mesh(new THREE.BoxGeometry(0.14, 3.2, 3.2), holeMat);
    sf.position.set(-5.53, 2.1, -4.1 + col * 4.1);
    radBldg.add(sf);
  }
  // Yellow radiation billboard on steel frame atop right building
  for (const bz of [-3.2, 3.2]) {
    const post = new THREE.Mesh(new THREE.BoxGeometry(0.22, 4.6, 0.22), rustMetalMat);
    post.position.set(-3.2, 9.2, bz);
    radBldg.add(post);
  }
  const radSign = new THREE.Mesh(
    new THREE.BoxGeometry(0.28, 4.2, 6.6),
    new THREE.MeshStandardMaterial({ map: createRadiationSignTexture(), roughness: 0.85, metalness: 0.15 })
  );
  radSign.position.set(-3.45, 9.8, 0);
  radSign.rotation.y = 0.08;
  radBldg.add(radSign);
  addVines(radBldg, -5.65, 7.1, 0, 10, 8);
  radBldg.position.set(14.2, 0, -5);
  scene.add(radBldg);
  addCollider(14.2, -5, 11, 14);

  // 3) Ruined Highway Overpass spanning central avenue (frames the sunset!)
  const overpass = new THREE.Group();
  const deck = new THREE.Mesh(new THREE.BoxGeometry(52, 1.85, 7.2), concreteMat);
  deck.position.set(0, 9.2, 0);
  deck.castShadow = true;
  deck.receiveShadow = true;
  overpass.add(deck);
  for (const side of [-1, 1]) {
    const rail = new THREE.Mesh(new THREE.BoxGeometry(52, 0.85, 0.45), darkConcreteMat);
    rail.position.set(0, 10.45, side * 3.35);
    overpass.add(rail);
  }
  for (const px of [-16, -7.8, 7.8, 16]) {
    const pillar = new THREE.Mesh(new THREE.BoxGeometry(1.55, 9.2, 2.2), darkConcreteMat);
    pillar.position.set(px, 4.6, 0);
    pillar.castShadow = true;
    pillar.receiveShadow = true;
    overpass.add(pillar);
    addCollider(px, -46, 1.6, 2.2);
  }
  addVines(overpass, 0, 10.1, 3.6, 24, 9);
  overpass.position.set(0, 0, -46);
  scene.add(overpass);

  // 4) Overgrown leaning streetlight near the spawn street
  const leanLamp = new THREE.Group();
  const lPole = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.14, 7.8, 6), rustMetalMat);
  lPole.position.y = 3.9;
  leanLamp.add(lPole);
  const lArm = new THREE.Mesh(new THREE.BoxGeometry(2.6, 0.14, 0.14), rustMetalMat);
  lArm.position.set(1.2, 7.7, 0);
  leanLamp.add(lArm);
  const lHead = new THREE.Mesh(new THREE.BoxGeometry(0.62, 0.22, 0.34), darkConcreteMat);
  lHead.position.set(2.35, 7.56, 0);
  leanLamp.add(lHead);
  addVines(leanLamp, 0.8, 7.6, 0.1, 1.8, 3);
  leanLamp.position.set(-6.3, 0, -2.5);
  leanLamp.rotation.z = -0.22;
  scene.add(leanLamp);

  // 5) Rusted red/white striped oil barrels along sidewalks
  const barrelCv = document.createElement('canvas');
  barrelCv.width = 64;
  barrelCv.height = 64;
  const bCtx = barrelCv.getContext('2d');
  bCtx.fillStyle = '#75291e';
  bCtx.fillRect(0, 0, 64, 64);
  bCtx.fillStyle = '#c4bab0';
  bCtx.fillRect(0, 24, 64, 14);
  for (let i = 0; i < 40; i++) {
    bCtx.fillStyle = 'rgba(35,18,12,0.35)';
    bCtx.fillRect(Math.random() * 64, Math.random() * 64, 6, 8);
  }
  const barrelTex = new THREE.CanvasTexture(barrelCv);
  barrelTex.colorSpace = THREE.SRGBColorSpace;
  const barrelMat = new THREE.MeshStandardMaterial({ map: barrelTex, roughness: 0.78, metalness: 0.4 });
  const barrelSpots = [
    [6.9, 1.8], [7.2, -3.5], [-7.1, 2.2], [-6.8, -11.5],
    [6.8, -22], [-7.2, -26], [7.0, 16], [-7.4, 24],
    [52, -14], [-52, 12], [18, -52], [-18, 52]
  ];
  for (const [bx, bz] of barrelSpots) {
    const b = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.42, 1.15, 10), barrelMat);
    b.position.set(bx, 0.575, bz);
    b.castShadow = true;
    b.receiveShadow = true;
    scene.add(b);
    addCollider(bx, bz, 0.85, 0.85);
  }

  // 6) Rusty perimeter chain-link style fences along main avenue curbs
  const fenceMeshMat = new THREE.MeshStandardMaterial({
    color: 0x3b3530,
    wireframe: true,
    transparent: true,
    opacity: 0.55
  });
  for (const side of [-1, 1]) {
    for (const fz of [-16, -24, -32, 6]) {
      const fPost = new THREE.Mesh(new THREE.BoxGeometry(0.12, 2.1, 0.12), rustMetalMat);
      fPost.position.set(side * 8.4, 1.05, fz - 3);
      scene.add(fPost);
      const panel = new THREE.Mesh(new THREE.PlaneGeometry(6.0, 1.85, 8, 3), fenceMeshMat);
      panel.rotation.y = Math.PI / 2;
      panel.position.set(side * 8.4, 1.0, fz);
      scene.add(panel);
    }
  }

  // 7) Broken concrete rubble chunks scattered near curbs & buildings (InstancedMesh)
  const rubbleCount = 140;
  const rubbleGeo = new THREE.DodecahedronGeometry(0.28, 0);
  const rubbleInst = new THREE.InstancedMesh(rubbleGeo, darkConcreteMat, rubbleCount);
  const dummy = new THREE.Object3D();
  for (let i = 0; i < rubbleCount; i++) {
    const onSide = Math.random() < 0.72;
    const rx = onSide
      ? (Math.random() < 0.5 ? -1 : 1) * (5.2 + Math.random() * 4.5)
      : (Math.random() * 2 - 1) * 90;
    const rz = onSide
      ? -44 + Math.random() * 72
      : (Math.random() * 2 - 1) * 90;
    const s = 0.55 + Math.random() * 1.45;
    dummy.position.set(rx, 0.08 * s, rz);
    dummy.rotation.set(Math.random() * Math.PI, Math.random() * Math.PI, Math.random() * Math.PI);
    dummy.scale.set(s * 1.2, s * 0.55, s);
    dummy.updateMatrix();
    rubbleInst.setMatrixAt(i, dummy.matrix);
  }
  rubbleInst.instanceMatrix.needsUpdate = true;
  scene.add(rubbleInst);
}

function buildEveningSky() {
  // Gradient evening/sunset sky dome
  const cv = document.createElement('canvas');
  cv.width = 4;
  cv.height = 256;
  const ctx = cv.getContext('2d');
  const grad = ctx.createLinearGradient(0, 0, 0, 256);
  grad.addColorStop(0.0, '#1e2246');
  grad.addColorStop(0.28, '#4a3562');
  grad.addColorStop(0.46, '#b85a52');
  grad.addColorStop(0.56, '#f29559');
  grad.addColorStop(0.64, '#ffca7a');
  grad.addColorStop(0.74, '#7d4b3a');
  grad.addColorStop(1.0, '#2a2220');
  ctx.fillStyle = grad;
  ctx.fillRect(0, 0, 4, 256);
  const skyTex = new THREE.CanvasTexture(cv);
  skyTex.colorSpace = THREE.SRGBColorSpace;
  skyMat = new THREE.MeshBasicMaterial({
    map: skyTex,
    side: THREE.BackSide,
    depthWrite: false,
    fog: false,
    transparent: true,
    opacity: 0.95
  });
  skyDome = new THREE.Mesh(new THREE.SphereGeometry(195, 24, 16), skyMat);
  scene.add(skyDome);

  // Glowing sunset sun disc & halo on the horizon
  sunDisc = new THREE.Mesh(
    new THREE.CircleGeometry(14, 28),
    new THREE.MeshBasicMaterial({ color: 0xffe49e, fog: false, transparent: true, opacity: 0.95 })
  );
  sunDisc.position.set(-34, 24, -155);
  scene.add(sunDisc);

  sunHalo = new THREE.Mesh(
    new THREE.CircleGeometry(28, 28),
    new THREE.MeshBasicMaterial({ color: 0xff8c42, fog: false, transparent: true, opacity: 0.3, depthWrite: false })
  );
  sunHalo.position.set(-34, 24, -156);
  scene.add(sunHalo);
}

function isOnRoad(x, z, margin = 7.8) {
  const roads = [-56, 0, 56];
  for (const r of roads) {
    if (Math.abs(x - r) < margin || Math.abs(z - r) < margin) return true;
  }
  return false;
}

function buildNature() {
  // Procedural lush grass tuft texture (curved slender blades, dark roots -> sunlit tips)
  function createGrassClumpTexture() {
    const cv = document.createElement('canvas');
    cv.width = 256;
    cv.height = 256;
    const ctx = cv.getContext('2d');
    ctx.clearRect(0, 0, 256, 256);

    const blades = 26;
    for (let i = 0; i < blades; i++) {
      const t = i / (blades - 1);
      const baseX = 24 + t * 208 + (Math.random() - 0.5) * 14;
      const baseY = 256;
      const h = 110 + Math.random() * 128;
      const bend = (t - 0.5) * 78 + (Math.random() - 0.5) * 60;
      const tipX = baseX + bend;
      const tipY = Math.max(8, baseY - h);
      const ctrlX = baseX + bend * 0.32;
      const ctrlY = baseY - h * 0.58;
      const halfW = 4.2 + Math.random() * 4.5;

      const grad = ctx.createLinearGradient(baseX, baseY, tipX, tipY);
      grad.addColorStop(0.0, i % 3 === 0 ? '#122911' : '#1b3816');
      grad.addColorStop(0.45, i % 2 === 0 ? '#2f6324' : '#3d782b');
      grad.addColorStop(0.82, i % 3 === 0 ? '#5c9c35' : '#6bab3c');
      grad.addColorStop(1.0, i % 4 === 0 ? '#a4cf5d' : '#85bf48');

      ctx.fillStyle = grad;
      ctx.beginPath();
      ctx.moveTo(baseX - halfW, baseY);
      ctx.quadraticCurveTo(ctrlX - halfW * 0.45, ctrlY, tipX, tipY);
      ctx.quadraticCurveTo(ctrlX + halfW * 0.45, ctrlY, baseX + halfW, baseY);
      ctx.closePath();
      ctx.fill();
    }
    const tex = new THREE.CanvasTexture(cv);
    tex.colorSpace = THREE.SRGBColorSpace;
    return tex;
  }

  // Procedural delicate white wildflower texture (thin stems, tiny leaves, white/lavender petals)
  function createWildflowerTexture() {
    const cv = document.createElement('canvas');
    cv.width = 160;
    cv.height = 192;
    const ctx = cv.getContext('2d');
    ctx.clearRect(0, 0, 160, 192);

    const stems = [
      { bx: 52, tx: 34, ty: 54 },
      { bx: 80, tx: 86, ty: 32 },
      { bx: 108, tx: 126, ty: 68 }
    ];
    for (const s of stems) {
      const cx = (s.bx + s.tx) * 0.5 + (Math.random() - 0.5) * 14;
      const cy = (192 + s.ty) * 0.5;
      // Stem
      ctx.strokeStyle = '#5c9436';
      ctx.lineWidth = 4;
      ctx.lineCap = 'round';
      ctx.beginPath();
      ctx.moveTo(s.bx, 192);
      ctx.quadraticCurveTo(cx, cy, s.tx, s.ty);
      ctx.stroke();

      // Small yellow-green leaves along stem
      for (const frac of [0.35, 0.62]) {
        const lx = s.bx + (s.tx - s.bx) * frac;
        const ly = 192 + (s.ty - 192) * frac;
        const dir = frac < 0.5 ? -1 : 1;
        ctx.fillStyle = frac < 0.5 ? '#75a838' : '#8ec445';
        ctx.beginPath();
        ctx.ellipse(lx + dir * 10, ly, 12, 5, dir * -0.45, 0, Math.PI * 2);
        ctx.fill();
      }

      // Delicate 5-petal white/pale-lilac flower head
      for (let p = 0; p < 5; p++) {
        const ang = (p / 5) * Math.PI * 2 - Math.PI / 2;
        const px = s.tx + Math.cos(ang) * 11;
        const py = s.ty + Math.sin(ang) * 9;
        ctx.fillStyle = p % 2 === 0 ? '#f7f4fb' : '#e8dff0';
        ctx.beginPath();
        ctx.ellipse(px, py, 9, 6.5, ang, 0, Math.PI * 2);
        ctx.fill();
      }
      // Soft yellow-green center
      ctx.fillStyle = '#e8d87a';
      ctx.beginPath();
      ctx.arc(s.tx, s.ty, 4.5, 0, Math.PI * 2);
      ctx.fill();
    }
    const tex = new THREE.CanvasTexture(cv);
    tex.colorSpace = THREE.SRGBColorSpace;
    return tex;
  }

  // Build crossed-plane tuft geometry (3 intersecting planes for lush look from every angle)
  function createCrossTuftGeo(w, h) {
    const positions = [];
    const normals = [];
    const uvs = [];
    const indices = [];
    const angles = [0, Math.PI / 3, (2 * Math.PI) / 3];
    for (let a = 0; a < angles.length; a++) {
      const cos = Math.cos(angles[a]);
      const sin = Math.sin(angles[a]);
      const hw = w * 0.5;
      const base = a * 4;
      positions.push(
        -hw * cos, 0, -hw * sin,
         hw * cos, 0,  hw * sin,
         hw * cos, h,  hw * sin,
        -hw * cos, h, -hw * sin
      );
      for (let k = 0; k < 4; k++) normals.push(0, 1, 0);
      uvs.push(0, 0, 1, 0, 1, 1, 0, 1);
      indices.push(base, base + 1, base + 2, base, base + 2, base + 3);
    }
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(positions, 3));
    geo.setAttribute('normal', new THREE.Float32BufferAttribute(normals, 3));
    geo.setAttribute('uv', new THREE.Float32BufferAttribute(uvs, 2));
    geo.setIndex(indices);
    return geo;
  }

  function applyWindSway(mat, strength) {
    mat.onBeforeCompile = shader => {
      shader.uniforms.uWindTime = grassWindUniform;
      shader.vertexShader = 'uniform float uWindTime;\n' + shader.vertexShader;
      shader.vertexShader = shader.vertexShader.replace(
        '#include <begin_vertex>',
        `#include <begin_vertex>
        float wPhase = instanceMatrix[3].x * 0.42 + instanceMatrix[3].z * 0.36;
        float wAmt = sin(uWindTime * 1.9 + wPhase) * ${strength.toFixed(3)} * position.y;
        transformed.x += wAmt;
        transformed.z += wAmt * 0.45;`
      );
    };
  }

  const grassCount = 680;
  const grassGeo = createCrossTuftGeo(1.45, 0.92);
  const grassMat = new THREE.MeshStandardMaterial({
    map: createGrassClumpTexture(),
    alphaTest: 0.35,
    side: THREE.DoubleSide,
    roughness: 0.9,
    metalness: 0.0
  });
  applyWindSway(grassMat, 0.14);

  const grassInst = new THREE.InstancedMesh(grassGeo, grassMat, grassCount);
  const dummy = new THREE.Object3D();
  const grassColor = new THREE.Color();
  const tints = [0xd6ebc8, 0xe8f5d8, 0xc3e0b5, 0xf2f7e4, 0xb8d9a8];

  const validSpots = [];
  let placed = 0;
  let guard = 0;
  while (placed < grassCount && guard < 4500) {
    guard++;
    const x = (Math.random() * 2 - 1) * 110;
    const z = (Math.random() * 2 - 1) * 110;
    if (isOnRoad(x, z, 7.1)) continue;
    if (!isClearSpawn(x, z, 0.65)) continue;
    const s = 0.8 + Math.random() * 0.85;
    const sy = 0.75 + Math.random() * 0.9;
    dummy.position.set(x, -0.04, z);
    dummy.rotation.set(0, Math.random() * Math.PI * 2, 0);
    dummy.scale.set(s, sy, s);
    dummy.updateMatrix();
    grassInst.setMatrixAt(placed, dummy.matrix);
    grassColor.setHex(tints[placed % tints.length]);
    grassInst.setColorAt(placed, grassColor);
    if (placed % 2 === 0) validSpots.push([x, z]);
    placed++;
  }
  grassInst.count = placed;
  grassInst.instanceMatrix.needsUpdate = true;
  if (grassInst.instanceColor) grassInst.instanceColor.needsUpdate = true;
  scene.add(grassInst);

  // Delicate white wildflowers nestled among the tall grass
  const flowerCount = Math.min(220, validSpots.length);
  const flowerGeo = createCrossTuftGeo(0.95, 1.05);
  const flowerMat = new THREE.MeshStandardMaterial({
    map: createWildflowerTexture(),
    alphaTest: 0.35,
    side: THREE.DoubleSide,
    roughness: 0.8
  });
  applyWindSway(flowerMat, 0.18);
  const flowerInst = new THREE.InstancedMesh(flowerGeo, flowerMat, flowerCount);
  for (let i = 0; i < flowerCount; i++) {
    const [fx, fz] = validSpots[i];
    const s = 0.72 + Math.random() * 0.58;
    dummy.position.set(fx + (Math.random() - 0.5) * 0.7, -0.02, fz + (Math.random() - 0.5) * 0.7);
    dummy.rotation.set(0, Math.random() * Math.PI * 2, 0);
    dummy.scale.set(s, s, s);
    dummy.updateMatrix();
    flowerInst.setMatrixAt(i, dummy.matrix);
  }
  flowerInst.count = flowerCount;
  flowerInst.instanceMatrix.needsUpdate = true;
  scene.add(flowerInst);

  // Stylized multi-tier trees around blocks, sidewalks & city outskirts
  const trunkMat = new THREE.MeshStandardMaterial({ color: 0x5c402c, roughness: 0.95 });
  const foliageMats = [
    new THREE.MeshStandardMaterial({ color: 0x2f5e32, roughness: 0.92 }),
    new THREE.MeshStandardMaterial({ color: 0x3c6e38, roughness: 0.92 }),
    new THREE.MeshStandardMaterial({ color: 0x4d7335, roughness: 0.92 })
  ];
  const treeTarget = 52;
  let tPlaced = 0;
  let tGuard = 0;
  while (tPlaced < treeTarget && tGuard < 1500) {
    tGuard++;
    const x = (Math.random() * 2 - 1) * 108;
    const z = (Math.random() * 2 - 1) * 108;
    if (isOnRoad(x, z, 9.2)) continue;
    if (Math.hypot(x, z - 12) < 9) continue;
    if (!isClearSpawn(x, z, 2.2)) continue;

    const tree = new THREE.Group();
    const scale = 0.85 + Math.random() * 0.65;
    const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.28, 2.5, 6), trunkMat);
    trunk.position.y = 1.25;
    trunk.castShadow = true;
    trunk.receiveShadow = true;
    tree.add(trunk);

    const fMat = foliageMats[tPlaced % foliageMats.length];
    const crown1 = new THREE.Mesh(new THREE.ConeGeometry(1.75, 3.0, 7), fMat);
    crown1.position.y = 3.2;
    crown1.castShadow = true;
    tree.add(crown1);

    const crown2 = new THREE.Mesh(new THREE.ConeGeometry(1.3, 2.5, 7), fMat);
    crown2.position.y = 4.6;
    crown2.castShadow = true;
    tree.add(crown2);

    const crown3 = new THREE.Mesh(new THREE.ConeGeometry(0.82, 1.8, 7), fMat);
    crown3.position.y = 5.7;
    crown3.castShadow = true;
    tree.add(crown3);

    tree.position.set(x, 0, z);
    tree.scale.setScalar(scale);
    tree.rotation.y = Math.random() * Math.PI * 2;
    scene.add(tree);
    addCollider(x, z, 0.75 * scale, 0.75 * scale);
    tPlaced++;
  }
}

function createGroundRifle(x, z) {
  const g = new THREE.Group();
  const rModel = createRifleMesh();
  rModel.position.set(0, 0.38, 0);
  rModel.rotation.set(0.12, 0.4, Math.PI * 0.08);
  rModel.scale.setScalar(1.35);
  g.add(rModel);

  const ring = new THREE.Mesh(
    new THREE.RingGeometry(0.55, 0.72, 22),
    new THREE.MeshBasicMaterial({ color: 0xffa64d, side: THREE.DoubleSide, transparent: true, opacity: 0.78 })
  );
  ring.rotation.x = -Math.PI / 2;
  ring.position.y = 0.055;
  g.add(ring);

  g.position.set(x, 0, z);
  g.userData = { rifle: true, phase: Math.random() * Math.PI * 2, model: rModel };
  scene.add(g);
  rifles.push(g);
}

function scatterGroundRifles() {
  // Guarantee 1 rifle nearby so the player can spot & test it right away
  createGroundRifle(-2.6, 5.5);
  for (let i = 1; i < RIFLE_COUNT; i++) {
    const pt = getRandomRoadPoint(false);
    createGroundRifle(pt.x, pt.z);
  }
}

function pickupGroundRifle(rObj) {
  sfx.loot();
  scene.remove(rObj);
  rifles = rifles.filter(x => x !== rObj);
  if (!hasRifle) {
    hasRifle = true;
    rifleAmmo = RIFLE_MAG;
    rifleReserve += 30;
    equippedWeapon = 'rifle';
    syncWeaponVisibility();
    showMsg('🔫 เก็บปืนไรเฟิลแล้ว! กระสุน 30 / 30', 2400);
  } else {
    rifleReserve += 30;
    showMsg('🔫 เก็บปืนไรเฟิล! กระสุนไรเฟิล +30 นัด', 1800);
  }
  ui();
}

function buildRainAndWater() {
  // 1) Falling 3D rain streaks following player
  rainPositions = new Float32Array(rainCount * 6);
  for (let i = 0; i < rainCount; i++) {
    const x = (Math.random() - 0.5) * 64;
    const y = Math.random() * 28;
    const z = (Math.random() - 0.5) * 64;
    const idx = i * 6;
    rainPositions[idx] = x;
    rainPositions[idx + 1] = y;
    rainPositions[idx + 2] = z;
    rainPositions[idx + 3] = x - 0.12;
    rainPositions[idx + 4] = y - 1.35;
    rainPositions[idx + 5] = z;
  }
  const rainGeo = new THREE.BufferGeometry();
  rainGeo.setAttribute('position', new THREE.BufferAttribute(rainPositions, 3));
  const rainMat = new THREE.LineBasicMaterial({
    color: 0xc2e2f5,
    transparent: true,
    opacity: 0.42,
    depthWrite: false
  });
  rainLines = new THREE.LineSegments(rainGeo, rainMat);
  rainLines.frustumCulled = false;
  scene.add(rainLines);

  // 2) Simulated animated water puddle/canal zone near central street plaza
  const waterGeo = new THREE.PlaneGeometry(11.5, 18, 10, 12);
  waterGeo.rotateX(-Math.PI / 2);
  waterBasePos = Float32Array.from(waterGeo.attributes.position.array);
  const waterMat = new THREE.MeshStandardMaterial({
    color: 0x265f7a,
    emissive: 0x0b2230,
    emissiveIntensity: 0.35,
    roughness: 0.12,
    metalness: 0.72,
    transparent: true,
    opacity: 0.72
  });
  waterMesh = new THREE.Mesh(waterGeo, waterMat);
  waterMesh.position.set(0, 0.055, -8);
  waterMesh.receiveShadow = true;
  scene.add(waterMesh);

  // 3) Wet reflective puddles along roads with expanding raindrop ripples
  const puddleMat = new THREE.MeshStandardMaterial({
    color: 0x2b5064,
    roughness: 0.1,
    metalness: 0.78,
    transparent: true,
    opacity: 0.58
  });
  const puddleSpots = [
    [-2.8, 4, 2.2], [3.1, -24, 2.5], [-3.4, -40, 2.0], [2.4, 22, 2.3],
    [-56, -12, 2.8], [56, 8, 2.6], [-22, 56, 2.4], [24, -56, 2.5],
    [1.8, -58, 2.2], [-2.5, 36, 2.1]
  ];
  for (const [px, pz, r] of puddleSpots) {
    const p = new THREE.Mesh(new THREE.CircleGeometry(r, 18), puddleMat);
    p.rotation.x = -Math.PI / 2;
    p.position.set(px, 0.046, pz);
    scene.add(p);
    puddles.push(p);

    const ripMat = new THREE.MeshBasicMaterial({
      color: 0xbce6ff,
      transparent: true,
      opacity: 0.45,
      side: THREE.DoubleSide,
      depthWrite: false
    });
    const rip = new THREE.Mesh(new THREE.RingGeometry(0.18, 0.25, 18), ripMat);
    rip.rotation.x = -Math.PI / 2;
    rip.position.set(px + (Math.random() - 0.5) * r * 0.6, 0.052, pz + (Math.random() - 0.5) * r * 0.6);
    rip.userData = { t: Math.random(), px, pz, r };
    scene.add(rip);
    waterRipples.push(rip);
  }
}

function toggleRain() {
  rainEnabled = !rainEnabled;
  if (rainLines) rainLines.visible = rainEnabled;
  for (const rip of waterRipples) rip.visible = rainEnabled;
  if ($('invRainBtn')) $('invRainBtn').textContent = rainEnabled ? '🌧️ ฝนตก: เปิด' : '☀️ ฝนตก: ปิด';
  showMsg(rainEnabled ? '🌧️ เปิดเอฟเฟกต์ฝนตกแล้ว' : '☀️ ปิดเอฟเฟกต์ฝนตกแล้ว', 1400);
}

function createLootBox(x, z, type = null) {
  const isAmmo = type === 'ammo';
  const g = new THREE.Group();
  const box = new THREE.Mesh(
    new THREE.BoxGeometry(isAmmo ? 0.62 : 0.68, isAmmo ? 0.4 : 0.52, isAmmo ? 0.46 : 0.68),
    new THREE.MeshStandardMaterial({
      color: isAmmo ? 0x4b6e3c : 0xaa7b36,
      roughness: 0.72,
      emissive: isAmmo ? 0x1e3814 : 0x452d0a,
      emissiveIntensity: 0.45
    })
  );
  box.position.y = isAmmo ? 0.22 : 0.28;
  box.castShadow = true;
  g.add(box);

  if (isAmmo) {
    const stripe = new THREE.Mesh(
      new THREE.BoxGeometry(0.64, 0.08, 0.16),
      new THREE.MeshBasicMaterial({ color: 0xffe04a })
    );
    stripe.position.y = 0.28;
    g.add(stripe);
  }

  const ring = new THREE.Mesh(
    new THREE.RingGeometry(0.42, 0.54, 20),
    new THREE.MeshBasicMaterial({ color: isAmmo ? 0x8ef58a : 0xf5d46e, side: THREE.DoubleSide, transparent: true, opacity: 0.7 })
  );
  ring.rotation.x = -Math.PI / 2;
  ring.position.y = 0.05;
  g.add(ring);

  g.position.set(x, 0, z);
  g.userData = { loot: true, phase: Math.random() * Math.PI * 2, type };
  scene.add(g);
  loot.push(g);
}

function spawnGroundAmmo(nearPlayer = false) {
  const pt = getRandomRoadPoint(nearPlayer, 52);
  createLootBox(pt.x, pt.z, 'ammo');
}

function spawnAirdrop() {
  const pt = getRandomRoadPoint(true, 42);
  const g = new THREE.Group();

  const crate = new THREE.Mesh(
    new THREE.BoxGeometry(1.4, 1.15, 1.4),
    new THREE.MeshStandardMaterial({ color: 0xd9483b, roughness: 0.65, emissive: 0x4a120d, emissiveIntensity: 0.4 })
  );
  crate.position.y = 0.6;
  crate.castShadow = true;
  g.add(crate);

  const crossMat = new THREE.MeshBasicMaterial({ color: 0xffe88a });
  const band1 = new THREE.Mesh(new THREE.BoxGeometry(1.44, 0.22, 0.28), crossMat);
  band1.position.y = 0.6;
  g.add(band1);
  const band2 = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.22, 1.44), crossMat);
  band2.position.y = 0.6;
  g.add(band2);

  // Parachute dome
  const chute = new THREE.Group();
  const dome = new THREE.Mesh(
    new THREE.SphereGeometry(2.1, 14, 8, 0, Math.PI * 2, 0, Math.PI * 0.52),
    new THREE.MeshStandardMaterial({ color: 0xf4f7f8, side: THREE.DoubleSide, roughness: 0.85 })
  );
  dome.position.y = 3.2;
  chute.add(dome);
  const lineMat = new THREE.LineBasicMaterial({ color: 0xffffff, transparent: true, opacity: 0.75 });
  for (const [lx, lz] of [[-0.65, -0.65], [0.65, -0.65], [-0.65, 0.65], [0.65, 0.65]]) {
    const geo = new THREE.BufferGeometry().setFromPoints([
      new THREE.Vector3(lx, 1.15, lz),
      new THREE.Vector3(lx * 2.5, 3.2, lz * 2.5)
    ]);
    chute.add(new THREE.Line(geo, lineMat));
  }
  g.add(chute);

  // Tall beacon light beam (visible once falling/landed)
  const beam = new THREE.Mesh(
    new THREE.CylinderGeometry(0.28, 0.55, 65, 10, 1, true),
    new THREE.MeshBasicMaterial({ color: 0x55e6ff, transparent: true, opacity: 0.24, side: THREE.DoubleSide, depthWrite: false })
  );
  beam.position.y = 32;
  g.add(beam);

  g.position.set(pt.x, 48, pt.z);
  g.userData = { chute, beam, landed: false, phase: 0 };
  scene.add(g);
  airdrops.push(g);
  sfx.wave();
  showMsg('🪂 กล่องเสบียงตกจากฟ้าแล้ว! ดูจุดสีฟ้าบนเรดาร์', 3500);
}

function scatterInitialLoot() {
  for (let i = 0; i < 16; i++) spawnGroundAmmo(false);
  for (let i = 0; i < 10; i++) {
    const pt = getRandomRoadPoint(false);
    createLootBox(pt.x, pt.z, null);
  }
}

function resolveCollision(pos, radius = 0.55) {
  for (const c of colliders) {
    const closestX = Math.max(c.minX, Math.min(pos.x, c.maxX));
    const closestZ = Math.max(c.minZ, Math.min(pos.z, c.maxZ));
    const dx = pos.x - closestX;
    const dz = pos.z - closestZ;
    const distSq = dx * dx + dz * dz;
    if (distSq < radius * radius) {
      if (distSq > 0.0001) {
        const dist = Math.sqrt(distSq);
        const push = radius - dist;
        pos.x += (dx / dist) * push;
        pos.z += (dz / dist) * push;
      } else {
        pos.x += radius;
      }
    }
  }
  pos.x = THREE.MathUtils.clamp(pos.x, -MAP_LIMIT_X, MAP_LIMIT_X);
  pos.z = THREE.MathUtils.clamp(pos.z, MAP_LIMIT_Z_MIN, MAP_LIMIT_Z_MAX);
}

function findZombieSpawnPos() {
  for (let attempt = 0; attempt < 20; attempt++) {
    const angle = Math.random() * Math.PI * 2;
    const dist = 18 + Math.random() * 24;
    const x = THREE.MathUtils.clamp(player.position.x + Math.cos(angle) * dist, -MAP_LIMIT_X + 4, MAP_LIMIT_X - 4);
    const z = THREE.MathUtils.clamp(player.position.z + Math.sin(angle) * dist, MAP_LIMIT_Z_MIN + 4, MAP_LIMIT_Z_MAX - 4);
    if (isClearSpawn(x, z, 1.0) && Math.hypot(x - player.position.x, z - player.position.z) >= 12) {
      return { x, z };
    }
  }
  return getRandomRoadPoint(true, 45);
}

function spawnZombie() {
  const runner = wave >= 2 && Math.random() < Math.min(0.38, 0.12 + wave * 0.04);
  const g = new THREE.Group();
  const skinColor = runner ? 0x8f4e45 : (Math.random() > 0.5 ? 0x627a50 : 0x76614d);
  const skin = new THREE.MeshStandardMaterial({ color: skinColor, roughness: 0.95 });

  const torso = new THREE.Mesh(new THREE.BoxGeometry(0.68, 0.96, 0.38), skin);
  torso.position.y = 1.05;
  torso.castShadow = true;
  g.add(torso);

  const head = new THREE.Mesh(new THREE.SphereGeometry(0.28, 12, 10), skin);
  head.position.y = 1.74;
  head.castShadow = true;
  g.add(head);

  const eyeMat = new THREE.MeshBasicMaterial({ color: runner ? 0xff3b30 : 0xd8f078 });
  for (const s of [-1, 1]) {
    const eye = new THREE.Mesh(new THREE.BoxGeometry(0.06, 0.05, 0.05), eyeMat);
    eye.position.set(s * 0.1, 1.76, 0.25);
    g.add(eye);
  }

  const arms = [];
  for (const s of [-1, 1]) {
    const arm = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.65, 0.18), skin);
    arm.position.set(s * 0.45, 1.24, 0.26);
    arm.rotation.x = -Math.PI * 0.42;
    arm.castShadow = true;
    g.add(arm);
    arms.push(arm);
  }

  const legs = [];
  for (const s of [-1, 1]) {
    const leg = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.64, 0.22), skin);
    leg.position.set(s * 0.2, 0.32, 0);
    leg.castShadow = true;
    g.add(leg);
    legs.push(leg);
  }

  // Floating HP bar above zombie (hidden until damaged)
  const hpBg = new THREE.Mesh(
    new THREE.PlaneGeometry(0.86, 0.1),
    new THREE.MeshBasicMaterial({ color: 0x111111, side: THREE.DoubleSide })
  );
  hpBg.position.set(0, 2.28, 0);
  hpBg.visible = false;
  g.add(hpBg);

  const hpBar = new THREE.Mesh(
    new THREE.PlaneGeometry(0.82, 0.07),
    new THREE.MeshBasicMaterial({ color: 0xe8483c, side: THREE.DoubleSide })
  );
  hpBar.position.set(0, 2.28, 0.01);
  hpBar.visible = false;
  g.add(hpBar);

  // Spawn around player on clear ground (works on any avenue without overlapping buildings/cars)
  const sp = findZombieSpawnPos();
  g.position.set(sp.x, 0, sp.z);

  const maxHp = runner ? 2 : 3 + Math.floor(wave / 3);
  g.userData = {
    hp: maxHp,
    maxHp,
    speed: runner ? (2.25 + wave * 0.08) : (1.15 + wave * 0.05),
    skin,
    baseColor: skinColor,
    arms,
    legs,
    hpBg,
    hpBar,
    walkPhase: Math.random() * Math.PI * 2,
    hurtTimer: 0
  };
  scene.add(g);
  zombies.push(g);
}

function spawnHitParticles(pos, color = 0xb82924, count = 7) {
  const mat = getParticleMat(color);
  for (let i = 0; i < count; i++) {
    const m = new THREE.Mesh(sharedParticleGeo, mat);
    m.position.copy(pos);
    m.userData = {
      vel: new THREE.Vector3((Math.random() - 0.5) * 4.5, 1.5 + Math.random() * 2.5, (Math.random() - 0.5) * 4.5),
      life: 0.35 + Math.random() * 0.2
    };
    scene.add(m);
    particles.push(m);
  }
}

function spawnTracer(start, end) {
  const geo = new THREE.BufferGeometry().setFromPoints([start, end]);
  const mat = new THREE.LineBasicMaterial({ color: 0xffe48f, transparent: true, opacity: 0.9 });
  const line = new THREE.Line(geo, mat);
  line.userData = { life: 0.09 };
  scene.add(line);
  tracers.push(line);
}

function shoot() {
  if (!game) return;
  if (equippedWeapon === 'rifle') {
    if (reloading) return;
    if (Date.now() - lastShot < 115) return;
    if (rifleAmmo <= 0) {
      sfx.empty();
      showMsg('กระสุนไรเฟิลหมด! กด R เพื่อรีโหลด', 1400);
      return;
    }
    lastShot = Date.now();
    rifleAmmo--;
    gunRecoil = 0.72;
    sfx.shoot();
    muzzleFlash.visible = true;
    muzzleLight.intensity = 4.2;
    setTimeout(() => { muzzleFlash.visible = false; muzzleLight.intensity = 0; }, 45);
    const cross = $('cross');
    cross.classList.add('kick');
    setTimeout(() => cross.classList.remove('kick'), 65);
    const dir = new THREE.Vector3(-Math.sin(yaw), 0, -Math.cos(yaw)).normalize();
    const origin = player.position.clone().add(new THREE.Vector3(0, 1.28, 0));
    let best = null, bestDist = 66;
    for (const z of zombies) {
      const toZ = z.position.clone().sub(origin);
      toZ.y = 0;
      const along = toZ.dot(dir);
      if (along <= 0 || along >= bestDist) continue;
      const side = toZ.clone().addScaledVector(dir, -along).length();
      if (side < 1.05) { best = z; bestDist = along; }
    }
    const tracerStart = player.position.clone().add(new THREE.Vector3(Math.cos(yaw) * 0.36 - Math.sin(yaw) * 1.15, 1.22, -Math.sin(yaw) * 0.36 - Math.cos(yaw) * 1.15));
    const tracerEnd = best ? best.position.clone().add(new THREE.Vector3(0, 1.25, 0)) : origin.clone().addScaledVector(dir, 48);
    spawnTracer(tracerStart, tracerEnd);
    if (best) {
      best.userData.hp -= 2;
      best.userData.hurtTimer = 0.14;
      best.userData.skin.color.setHex(0xff3b30);
      best.userData.hpBg.visible = true;
      best.userData.hpBar.visible = true;
      best.userData.hpBar.scale.x = Math.max(0.01, Math.max(0, best.userData.hp / best.userData.maxHp));
      best.position.addScaledVector(dir, 0.55);
      spawnHitParticles(best.position.clone().add(new THREE.Vector3(0, 1.2, 0)));
      cross.classList.add('hit');
      setTimeout(() => cross.classList.remove('hit'), 100);
      if (best.userData.hp <= 0) {
        sfx.kill();
        scene.remove(best);
        zombies = zombies.filter(x => x !== best);
        kills++;
        questKills++;
        gainXP(25);
        if (Math.random() < 0.42) createLootBox(best.position.x, best.position.z);
        if (questKills >= 10) { scrap += 10; reserve += 12; rifleReserve += 30; questKills = 0; showMsg('🎉 ภารกิจสำเร็จ! +10 เศษวัสดุ และกระสุนเพิ่ม', 2800); }
        if (kills >= wave * 8) { wave++; sfx.wave(); showMsg(`🌊 WAVE ${wave} เริ่มแล้ว!`, 2600); }
      } else {
        sfx.hit();
      }
    }
    if (online && socket?.connected) socket.emit('shot');
    ui();
    return;
  }
  if (equippedWeapon === 'knife') {
    if (Date.now() - lastShot < 360) return;
    lastShot = Date.now();
    knifeSwing = 1;
    sfx.hit();
    let hitAny = false;
    const dir = new THREE.Vector3(-Math.sin(yaw), 0, -Math.cos(yaw)).normalize();
    for (const z of [...zombies]) {
      const toZ = z.position.clone().sub(player.position);
      toZ.y = 0;
      const dist = toZ.length();
      if (dist < 3.6 && toZ.normalize().dot(dir) > 0.25) {
        hitAny = true;
        z.userData.hp -= 2;
        z.userData.hurtTimer = 0.14;
        z.userData.skin.color.setHex(0xff3b30);
        z.userData.hpBg.visible = true;
        z.userData.hpBar.visible = true;
        z.userData.hpBar.scale.x = Math.max(0.01, Math.max(0, z.userData.hp / z.userData.maxHp));
        z.position.addScaledVector(dir, 0.9);
        spawnHitParticles(z.position.clone().add(new THREE.Vector3(0, 1.2, 0)));
        if (z.userData.hp <= 0) {
          sfx.kill();
          scene.remove(z);
          zombies = zombies.filter(x => x !== z);
          kills++;
          questKills++;
          gainXP(25);
          if (Math.random() < 0.42) createLootBox(z.position.x, z.position.z, 'ammo');
          if (questKills >= 10) { scrap += 10; reserve += 12; questKills = 0; showMsg('🎉 ภารกิจสำเร็จ! +10 เศษวัสดุ และ +12 กระสุน', 2800); }
          if (kills >= wave * 8) { wave++; sfx.wave(); showMsg(`🌊 WAVE ${wave} เริ่มแล้ว!`, 2600); }
        }
      }
    }
    if (hitAny) showMsg('ฟันซอมบี้!', 600);
    ui();
    return;
  }
  if (reloading) return;
  if (Date.now() - lastShot < 220) return;
  if (ammo <= 0) {
    sfx.empty();
    showMsg('กระสุนหมด! กด R เพื่อรีโหลด', 1400);
    return;
  }

  lastShot = Date.now();
  ammo--;
  gunRecoil = 1;
  sfx.shoot();

  // Muzzle flash
  muzzleFlash.visible = true;
  muzzleLight.intensity = 3.5;
  setTimeout(() => { muzzleFlash.visible = false; muzzleLight.intensity = 0; }, 55);

  // Crosshair kick
  const cross = $('cross');
  cross.classList.add('kick');
  setTimeout(() => cross.classList.remove('kick'), 85);

  // Correct forward vector matching player.rotation.y = yaw
  const dir = new THREE.Vector3(-Math.sin(yaw), 0, -Math.cos(yaw)).normalize();
  const origin = player.position.clone().add(new THREE.Vector3(0, 1.28, 0));

  let best = null, bestDist = 48;
  for (const z of zombies) {
    const toZ = z.position.clone().sub(origin);
    toZ.y = 0;
    const along = toZ.dot(dir);
    if (along <= 0 || along >= bestDist) continue;
    const side = toZ.clone().addScaledVector(dir, -along).length();
    if (side < 0.98) {
      best = z;
      bestDist = along;
    }
  }

  const tracerStart = player.position.clone().add(new THREE.Vector3(Math.cos(yaw) * 0.36 - Math.sin(yaw) * 0.85, 1.2, -Math.sin(yaw) * 0.36 - Math.cos(yaw) * 0.85));
  const tracerEnd = best
    ? best.position.clone().add(new THREE.Vector3(0, 1.25, 0))
    : origin.clone().addScaledVector(dir, 36);
  spawnTracer(tracerStart, tracerEnd);

  if (best) {
    best.userData.hp--;
    best.userData.hurtTimer = 0.14;
    best.userData.skin.color.setHex(0xff3b30);
    best.userData.hpBg.visible = true;
    best.userData.hpBar.visible = true;
    const ratio = Math.max(0, best.userData.hp / best.userData.maxHp);
    best.userData.hpBar.scale.x = Math.max(0.01, ratio);
    best.position.addScaledVector(dir, 0.35);

    spawnHitParticles(best.position.clone().add(new THREE.Vector3(0, 1.2, 0)));
    cross.classList.add('hit');
    setTimeout(() => cross.classList.remove('hit'), 120);

    if (best.userData.hp <= 0) {
      sfx.kill();
      scene.remove(best);
      zombies = zombies.filter(x => x !== best);
      kills++;
      questKills++;
      gainXP(25);
      if (Math.random() < 0.42) {
        createLootBox(best.position.x, best.position.z);
      }
      if (questKills >= 10) {
        scrap += 10;
        reserve += 12;
        questKills = 0;
        showMsg('🎉 ภารกิจสำเร็จ! +10 เศษวัสดุ และ +12 กระสุน', 2800);
      }
      if (kills >= wave * 8) {
        wave++;
        sfx.wave();
        showMsg(`🌊 WAVE ${wave} เริ่มแล้ว!`, 2600);
      }
    } else {
      sfx.hit();
    }
  }

  if (online && socket?.connected) socket.emit('shot');
  ui();
}

let reloadInterval = null;
function cancelReloadUI() {
  clearTimeout(reloadTimer);
  clearInterval(reloadInterval);
  reloadTimer = null;
  reloadInterval = null;
  reloading = false;
  if ($('reload')) {
    $('reload').textContent = 'รีโหลด';
    $('reload').style.opacity = '';
  }
}

function reload() {
  const isRifle = equippedWeapon === 'rifle';
  if (!game || reloading || equippedWeapon === 'knife') return;
  const curMag = isRifle ? RIFLE_MAG : MAG_SIZE;
  const curAmmo = isRifle ? rifleAmmo : ammo;
  const curRes = isRifle ? rifleReserve : reserve;
  if (curAmmo === curMag) return;
  if (curRes <= 0) {
    sfx.empty();
    showMsg(isRifle ? 'ไม่มีกระสุนไรเฟิลสำรอง! เก็บปืนไรเฟิลหรือกล่องกระสุนเพิ่ม' : 'ไม่มีกระสุนสำรอง! เก็บกล่องเสบียงเพิ่ม', 1800);
    return;
  }
  reloading = true;
  const weaponAtStart = equippedWeapon;
  let remain = isRifle ? 3 : 5;
  sfx.reload();
  const rBtn = $('reload');
  if (rBtn) {
    rBtn.textContent = `${remain}วิ`;
    rBtn.style.opacity = '0.65';
  }
  showMsg(`กำลังรีโหลด... ${remain} วิ`, 1100);
  clearTimeout(reloadTimer);
  clearInterval(reloadInterval);
  reloadInterval = setInterval(() => {
    if (!game || equippedWeapon !== weaponAtStart) {
      cancelReloadUI();
      return;
    }
    remain--;
    if (remain > 0) {
      if (rBtn) rBtn.textContent = `${remain}วิ`;
      showMsg(`กำลังรีโหลด... ${remain} วิ`, 1100);
    }
  }, 1000);
  reloadTimer = setTimeout(() => {
    if (!game || equippedWeapon !== weaponAtStart) {
      cancelReloadUI();
      return;
    }
    if (isRifle) {
      const need = RIFLE_MAG - rifleAmmo;
      const take = Math.min(need, rifleReserve);
      rifleAmmo += take;
      rifleReserve -= take;
    } else {
      const need = MAG_SIZE - ammo;
      const take = Math.min(need, reserve);
      ammo += take;
      reserve -= take;
    }
    cancelReloadUI();
    showMsg('รีโหลดเสร็จแล้ว!', 1200);
    ui();
  }, remain * 1000);
}

function pickupLootBox(box) {
  sfx.loot();
  scene.remove(box);
  loot = loot.filter(x => x !== box);
  if (box.userData.type === 'ammo') {
    reserve += 12;
 
