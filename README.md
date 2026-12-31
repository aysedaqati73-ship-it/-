<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>رانندگی ارومیه به تبریز</title>
  <style>
    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100dvh;
      background: #0d1117;
      color: #fff;
      font-family: Tahoma, Arial, sans-serif;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      overscroll-behavior: none;
    }
    #game-wrap {
      position: relative;
      width: 100%;
      max-width: 480px;
      height: 100dvh;
      max-height: 860px;
      background: #1a2634;
      overflow: hidden;
      box-shadow: 0 0 40px rgba(0,0,0,0.7);
    }
    canvas { display: block; width: 100%; height: 100%; }
    #hud {
      position: absolute;
      top: 10px;
      left: 10px;
      right: 10px;
      display: flex;
      justify-content: space-between;
      pointer-events: none;
      gap: 8px;
    }
    .badge {
      background: rgba(10, 15, 25, 0.78);
      border: 1px solid rgba(255,255,255,0.2);
      border-radius: 10px;
      padding: 6px 10px;
      font-size: 12.5px;
      line-height: 1.4;
      backdrop-filter: blur(4px);
    }
    #progress-wrap {
      position: absolute;
      top: 62px;
      left: 14px;
      right: 14px;
      pointer-events: none;
    }
    #progress-labels {
      display: flex;
      justify-content: space-between;
      font-size: 11px;
      color: #e6edf3;
      margin-bottom: 4px;
      text-shadow: 0 1px 2px #000;
    }
    #progress-bar {
      width: 100%;
      height: 8px;
      background: rgba(0,0,0,0.55);
      border-radius: 99px;
      overflow: hidden;
      border: 1px solid rgba(255,255,255,0.25);
    }
    #progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #2ea043, #f0c674);
    }
    #overlay {
      position: absolute;
      inset: 0;
      background: rgba(8, 12, 20, 0.85);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
      z-index: 10;
    }
    #overlay h1 { margin: 0 0 10px; font-size: 25px; color: #ffd166; }
    #overlay p { margin: 0 0 18px; font-size: 14px; color: #d0d7de; line-height: 1.7; }
    button.btn {
      background: linear-gradient(135deg, #2ea043, #238636);
      color: #fff;
      border: none;
      border-radius: 12px;
      padding: 12px 28px;
      font-size: 16px;
      font-weight: bold;
      font-family: inherit;
      cursor: pointer;
    }
    #touch-controls {
      position: absolute;
      bottom: 14px;
      left: 14px;
      right: 14px;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      pointer-events: none;
      z-index: 5;
    }
    .touch-group { display: flex; gap: 10px; pointer-events: auto; }
    .ctrl-btn {
      width: 58px;
      height: 58px;
      border-radius: 50%;
      background: rgba(255,255,255,0.18);
      border: 1.5px solid rgba(255,255,255,0.45);
      color: #fff;
      font-size: 22px;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }
    .ctrl-btn.active { background: rgba(255,209,102,0.55); border-color: #ffd166; }
    .hidden { display: none !important; }
  </style>
</head>
<body>
  <div id="game-wrap">
    <canvas id="game"></canvas>
    <div id="hud">
      <div class="badge">
        <div>سرعت: <b id="speed">0</b> km/h</div>
        <div>منطقه: <b id="zone">خروجی ارومیه</b></div>
      </div>
      <div class="badge" style="text-align:left">
        <div>مانده: <b id="distLeft">135.0</b> km</div>
        <div>سلامت: <b id="hp">❤️❤️❤️</b></div>
      </div>
    </div>
    <div id="progress-wrap">
      <div id="progress-labels"><span>ارومیه</span><span>دریاچه ارومیه</span><span>تبریز</span></div>
      <div id="progress-bar"><div id="progress-fill"></div></div>
    </div>
    <div id="touch-controls">
      <div class="touch-group">
        <div class="ctrl-btn" id="btn-right">▶</div>
        <div class="ctrl-btn" id="btn-left">◀</div>
      </div>
      <div class="touch-group">
        <div class="ctrl-btn" id="btn-down">▼</div>
        <div class="ctrl-btn" id="btn-up">▲</div>
      </div>
    </div>
    <div id="overlay">
      <h1 id="ov-title">سفر ارومیه به تبریز</h1>
      <p id="ov-desc">مسیر ۱۳۵ کیلومتری ارومیه تا تبریز با عبور از پل میان‌گذر.<br>از دکمه‌های لمسی یا کلیدهای جهت‌نما استفاده کنید.</p>
      <button class="btn" id="start-btn">شروع حرکت</button>
    </div>
  </div>
  <script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');
    const wrap = document.getElementById('game-wrap');
    function resize() { canvas.width = wrap.clientWidth; canvas.height = wrap.clientHeight; }
    window.addEventListener('resize', resize); resize();

    const speedEl = document.getElementById('speed');
    const zoneEl = document.getElementById('zone');
    const distLeftEl = document.getElementById('distLeft');
    const hpEl = document.getElementById('hp');
    const progressFill = document.getElementById('progress-fill');
    const overlay = document.getElementById('overlay');
    const ovTitle = document.getElementById('ov-title');
    const ovDesc = document.getElementById('ov-desc');
    const startBtn = document.getElementById('start-btn');

    const keys = { left: false, right: false, up: false, down: false };
    window.addEventListener('keydown', e => {
      if (['ArrowLeft','a','A'].includes(e.key)) keys.left = true;
      if (['ArrowRight','d','D'].includes(e.key)) keys.right = true;
      if (['ArrowUp','w','W'].includes(e.key)) keys.up = true;
      if (['ArrowDown','s','S'].includes(e.key)) keys.down = true;
    });
    window.addEventListener('keyup', e => {
      if (['ArrowLeft','a','A'].includes(e.key)) keys.left = false;
      if (['ArrowRight','d','D'].includes(e.key)) keys.right = false;
      if (['ArrowUp','w','W'].includes(e.key)) keys.up = false;
      if (['ArrowDown','s','S'].includes(e.key)) keys.down = false;
    });

    function bindTouch(id, key) {
      const el = document.getElementById(id);
      const start = e => { e.preventDefault(); keys[key] = true; el.classList.add('active'); };
      const end = e => { e.preventDefault(); keys[key] = false; el.classList.remove('active'); };
      el.addEventListener('touchstart', start, { passive: false });
      el.addEventListener('touchend', end, { passive: false });
      el.addEventListener('touchcancel', end, { passive: false });
      el.addEventListener('mousedown', start);
      el.addEventListener('mouseup', end);
      el.addEventListener('mouseleave', end);
    }
    bindTouch('btn-left', 'left'); bindTouch('btn-right', 'right');
    bindTouch('btn-up', 'up'); bindTouch('btn-down', 'down');

    const TOTAL_KM = 135;
    let running = false, distKm = 0, roadOffset = 0, speed = 0, hp = 3, invuln = 0, traffic = [], spawnTimer = 0, timeSec = 0;
    const player = { x: 0.65, y: 0.76, w: 38, h: 66 };
    const carColors = ['#e63946', '#457b9d', '#f4a261', '#2a9d8f', '#e9c46a', '#f1faee', '#6d597a'];

    function getZone(km) {
      if (km < 22) return { name: 'خروجی ارومیه', type: 'plain' };
      if (km < 58) return { name: 'پل میان‌گذر دریاچه ارومیه', type: 'lake' };
      if (km < 92) return { name: 'ساحل شرقی', type: 'desert' };
      if (km < 122) return { name: 'جاده آذرشهر', type: 'hill' };
      return { name: 'ورودی تبریز', type: 'city' };
    }

    function resetGame() {
      distKm = 0; roadOffset = 0; speed = 65; hp = 3; invuln = 0; traffic = []; spawnTimer = 0; timeSec = 0;
      player.x = 0.65; running = true; overlay.classList.add('hidden');
    }
    startBtn.addEventListener('click', resetGame);

    function drawCar(x, y, w, h, color, isPlayer) {
      ctx.save(); ctx.translate(x, y);
      ctx.fillStyle = 'rgba(0,0,0,0.4)';
      ctx.beginPath(); ctx.roundRect(-w/2 + 4, -h/2 + 5, w, h, 8); ctx.fill();
      ctx.fillStyle = color;
      ctx.beginPath(); ctx.roundRect(-w/2, -h/2, w, h, 8); ctx.fill();
      ctx.fillStyle = '#1d3557';
      ctx.beginPath(); ctx.roundRect(-w/2 + 5, -h/2 + 12, w - 10, 14, 4); ctx.fill();
      ctx.fillStyle = isPlayer ? '#fff3b0' : '#ef233c';
      ctx.fillRect(-w/2 + 4, -h/2 + 1, 8, 4); ctx.fillRect(w/2 - 12, -h/2 + 1, 8, 4);
      ctx.restore();
    }

    function update(dt) {
      if (!running) return;
      timeSec += dt;
      if (keys.up) speed += 75 * dt;
      else if (keys.down) speed -= 110 * dt;
      else speed += (95 - speed) * 0.4 * dt;
      speed = Math.max(25, Math.min(165, speed));

      const steer = 0.85 * (0.6 + speed / 220);
      if (keys.left) player.x -= steer * dt;
      if (keys.right) player.x += steer * dt;
      player.x = Math.max(0.08, Math.min(0.92, player.x));

      roadOffset = (roadOffset + speed * 4.5 * dt) % 80;
      distKm += (speed / 3600) * dt * 280;
      if (invuln > 0) invuln -= dt;

      spawnTimer -= dt;
      if (spawnTimer <= 0) {
        const lane = Math.floor(Math.random() * 4);
        const isTruck = Math.random() < 0.2;
        traffic.push({
          laneX: (lane + 0.5) / 4, y: -120,
          w: isTruck ? 44 : 36, h: isTruck ? 95 : 64,
          color: carColors[Math.floor(Math.random() * carColors.length)],
          spd: 35 + Math.random() * 40
        });
        spawnTimer = Math.max(0.42, 1.15 - (speed / 280));
      }

      const W = canvas.width, H = canvas.height;
      const roadW = Math.min(W * 0.72, 340), roadLeft = (W - roadW) / 2;
      const px = roadLeft + player.x * roadW, py = H * player.y;

      for (let i = traffic.length - 1; i >= 0; i--) {
        const c = traffic[i];
        c.y += (speed - c.spd * 0.45) * 3.8 * dt;
        const cx = roadLeft + c.laneX * roadW;
        if (invuln <= 0 && Math.abs(px - cx) < (player.w + c.w) * 0.42 && Math.abs(py - c.y) < (player.h + c.h) * 0.42) {
          hp--; invuln = 1.4; speed = Math.max(30, speed - 45); traffic.splice(i, 1);
          if (hp <= 0) {
            running = false; ovTitle.textContent = 'تصادف کردید!';
            ovDesc.innerHTML = `در کیلومتر <b>${distKm.toFixed(1)}</b> متوقف شدید.`;
            startBtn.textContent = 'تلاش مجدد'; overlay.classList.remove('hidden'); return;
          }
          continue;
        }
        if (c.y > H + 120) traffic.splice(i, 1);
      }

      if (distKm >= TOTAL_KM) {
        distKm = TOTAL_KM; running = false; ovTitle.textContent = 'به تبریز خوش آمدید!';
        ovDesc.innerHTML = `مسیر را در <b>${Math.round(timeSec)}</b> ثانیه تمام کردید.`;
        startBtn.textContent = 'سفر دوباره'; overlay.classList.remove('hidden');
      }

      speedEl.textContent = Math.round(speed);
      zoneEl.textContent = getZone(distKm).name;
      distLeftEl.textContent = Math.max(0, TOTAL_KM - distKm).toFixed(1);
      hpEl.textContent = '❤️'.repeat(hp) + '🖤'.repeat(3 - hp);
      progressFill.style.width = `${(distKm / TOTAL_KM) * 100}%`;
    }

    function draw() {
      const W = canvas.width, H = canvas.height, zone = getZone(distKm);
      const bgMap = { plain: '#3d6e43', lake: '#1b6ca8', desert: '#b59e7a', hill: '#6c7558', city: '#4a4e57' };
      ctx.fillStyle = bgMap[zone.type]; ctx.fillRect(0, 0, W, H);

      const roadW = Math.min(W * 0.72, 340), roadLeft = (W - roadW) / 2;
      ctx.fillStyle = '#2b2d30'; ctx.fillRect(roadLeft, 0, roadW, H);
      ctx.fillStyle = '#f8f9fa'; ctx.fillRect(roadLeft + 4, 0, 4, H); ctx.fillRect(roadLeft + roadW - 8, 0, 4, H);
      ctx.fillStyle = '#ffd166';
      for (let lane = 1; lane < 4; lane++) {
        const lx = roadLeft + (roadW / 4) * lane - 2;
        for (let y = -80; y < H + 80; y += 80) ctx.fillRect(lx, y + roadOffset, 4, 42);
      }
      for (const c of traffic) drawCar(roadLeft + c.laneX * roadW, c.y, c.w, c.h, c.color, false);
      if (invuln <= 0 || Math.floor(invuln * 10) % 2 === 0) drawCar(roadLeft + player.x * roadW, H * player.y, player.w, player.h, '#00b4d8', true);
    }

    let lastTime = performance.now();
    function loop(now) {
      const dt = Math.min(0.05, (now - lastTime) / 1000); lastTime = now;
      update(dt); draw(); requestAnimationFrame(loop);
    }
    requestAnimationFrame(loop);
  </script>
</body>
</html>
