# Jeep-Racing-
openworld driving experience 
<script src="https://gist.github.com/Veraticus/5779594.js"></script><!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Simple Snake Game</title>
<style>
  :root{
    --bg:#0f1724;
    --panel:#071026;
    --snake:#4ade80;
    --food:#fb7185;
    --text:#e6edf3;
  }
  html,body{height:100%;margin:0;background:var(--bg);font-family:system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;}
  .wrap{min-height:100%;display:flex;align-items:center;justify-content:center;padding:20px;box-sizing:border-box;}
  .game {
    background:linear-gradient(180deg,var(--panel), #031026);
    border-radius:12px;
    padding:14px;
    box-shadow: 0 8px 30px rgba(2,6,23,0.6);
    display:flex;
    gap:12px;
    align-items:flex-start;
  }
  canvas{background:#071527;border-radius:8px;display:block;}
  .hud{color:var(--text);display:flex;flex-direction:column;gap:10px;min-width:160px;}
  .score{font-size:20px;font-weight:700}
  .hint{font-size:13px;opacity:0.9}
  .controls{display:flex;flex-direction:column;gap:8px;}
  .btn-row{display:flex;gap:8px}
  .btn{background:#062a36;border:1px solid rgba(255,255,255,0.03);padding:8px 10px;border-radius:8px;color:var(--text);cursor:pointer;user-select:none;}
  .btn:active{transform:translateY(1px)}
  .overlay{
    position:fixed;left:0;right:0;top:0;bottom:0;
    display:flex;align-items:center;justify-content:center;
    pointer-events:none;
  }
  .panel{
    background:rgba(2,6,23,0.7);
    color:var(--text);
    padding:18px 22px;border-radius:10px;border:1px solid rgba(255,255,255,0.03);
    text-align:center;pointer-events:auto;
  }
  .small{font-size:13px;opacity:0.9}
  @media (max-width:720px){
    .game{flex-direction:column;align-items:center;}
    .hud{flex-direction:row;gap:12px;min-width:unset;}
    canvas{width:320px;height:320px}
  }
</style>
</head>
<body>
<div class="wrap">
  <div class="game" role="application" aria-label="Snake Game">
    <canvas id="c" width="480" height="480"></canvas>
    <div class="hud">
      <div class="score">Score: <span id="score">0</span></div>
      <div class="hint">Use Arrow keys or WASD. Press Space to restart.</div>
      <div style="height:10px"></div>
      <div class="controls">
        <div class="btn-row">
          <button class="btn" id="upBtn">↑</button>
        </div>
        <div class="btn-row">
          <button class="btn" id="leftBtn">←</button>
          <button class="btn" id="downBtn">↓</button>
          <button class="btn" id="rightBtn">→</button>
        </div>
      </div>
      <div style="height:6px"></div>
      <div class="small">Mobile touch controls available above.</div>
    </div>
  </div>
</div>

<div class="overlay" id="overlay" aria-hidden="true" style="display:none">
  <div class="panel" id="panel">
    <div id="panelText">Game Over</div>
    <div style="height:8px"></div>
    <div class="small">Press Space or Click to Restart</div>
  </div>
</div>

<script>
(() => {
  const canvas = document.getElementById('c');
  const ctx = canvas.getContext('2d');
  const scoreEl = document.getElementById('score');
  const overlay = document.getElementById('overlay');
  const panelText = document.getElementById('panelText');

  // Grid settings
  const COLS = 24;
  const ROWS = 24;
  let blockSize = Math.floor(Math.min(canvas.width / COLS, canvas.height / ROWS));

  // Game state
  let snake = [];
  let dir = {x:1,y:0}; // initial right
  let nextDir = null;
  let food = null;
  let score = 0;
  let running = false;
  let gameInterval = null;
  let speed = 100; // ms per tick

  function reset() {
    snake = [
      {x: Math.floor(COLS/2)-1, y: Math.floor(ROWS/2)},
      {x: Math.floor(COLS/2)-2, y: Math.floor(ROWS/2)},
    ];
    dir = {x:1,y:0};
    nextDir = null;
    placeFood();
    score = 0;
    updateScore();
    running = true;
    overlay.style.display = 'none';
    panelText.textContent = '';
    if (gameInterval) clearInterval(gameInterval);
    gameInterval = setInterval(tick, speed);
    draw();
  }

  function placeFood(){
    let tries = 0;
    while(true){
      const f = {x: Math.floor(Math.random()*COLS), y: Math.floor(Math.random()*ROWS)};
      if (!snake.some(s => s.x===f.x && s.y===f.y)) { food = f; break; }
      if (++tries > 500) break;
    }
  }

  function updateScore(){ scoreEl.textContent = score; }

  function tick(){
    if (nextDir) {
      // prevent reversing directly
      if (!(nextDir.x === -dir.x && nextDir.y === -dir.y)) dir = nextDir;
      nextDir = null;
    }

    const head = {x: snake[0].x + dir.x, y: snake[0].y + dir.y};

    // wrap-around behavior (change to collision with wall if you prefer)
    if (head.x < 0) head.x = COLS - 1;
    if (head.x >= COLS) head.x = 0;
    if (head.y < 0) head.y = ROWS - 1;
    if (head.y >= ROWS) head.y = 0;

    // collision with self
    if (snake.some(s => s.x === head.x && s.y === head.y)) {
      gameOver();
      return;
    }

    snake.unshift(head);

    // eat food?
    if (food && head.x === food.x && head.y === food.y) {
      score += 1;
      updateScore();
      placeFood();
      // every 5 points speed up a bit
      if (score % 5 === 0 && speed > 40) {
        speed = Math.max(40, speed - 8);
        clearInterval(gameInterval);
        gameInterval = setInterval(tick, speed);
      }
    } else {
      snake.pop();
    }

    draw();
  }

  function gameOver(){
    running = false;
    clearInterval(gameInterval);
    overlay.style.display = 'flex';
    panelText.textContent = 'Game Over — Score: ' + score;
  }

  function draw(){
    // clear
    ctx.clearRect(0,0,canvas.width,canvas.height);

    // background tiles (subtle)
    for (let r=0;r<ROWS;r++){
      for (let c=0;c<COLS;c++){
        ctx.fillStyle = (c + r) % 2 === 0 ? '#05232a' : '#042428';
        ctx.fillRect(c*blockSize, r*blockSize, blockSize, blockSize);
      }
    }

    // food
    if (food){
      ctx.fillStyle = '#fb7185';
      roundRect(ctx, food.x*blockSize + 4, food.y*blockSize + 4, blockSize-8, blockSize-8, 6);
      ctx.fill();
    }

    // snake
    for (let i=0;i<snake.length;i++){
      const s = snake[i];
      if (i===0) {
        // head
        ctx.fillStyle = '#a7f3d0';
        roundRect(ctx, s.x*blockSize+1, s.y*blockSize+1, blockSize-2, blockSize-2, 6);
        ctx.fill();
      } else {
        ctx.fillStyle = '#4ade80';
        roundRect(ctx, s.x*blockSize+2, s.y*blockSize+2, blockSize-4, blockSize-4, 6);
        ctx.fill();
      }
    }
  }

  function roundRect(ctx, x, y, w, h, r) {
    ctx.beginPath();
    ctx.moveTo(x+r, y);
    ctx.arcTo(x+w, y, x+w, y+h, r);
    ctx.arcTo(x+w, y+h, x, y+h, r);
    ctx.arcTo(x, y+h, x, y, r);
    ctx.arcTo(x, y, x+w, y, r);
    ctx.closePath();
  }

  // keyboard
  window.addEventListener('keydown', e => {
    const key = e.key;
    if (['ArrowUp','w','W'].includes(key)) { nextDir = {x:0,y:-1}; e.preventDefault(); }
    if (['ArrowDown','s','S'].includes(key)) { nextDir = {x:0,y:1}; e.preventDefault(); }
    if (['ArrowLeft','a','A'].includes(key)) { nextDir = {x:-1,y:0}; e.preventDefault(); }
    if (['ArrowRight','d','D'].includes(key)) { nextDir = {x:1,y:0}; e.preventDefault(); }
    if (key === ' '){ // restart on space
      if (!running) reset();
      e.preventDefault();
    }
  });

  // overlay click restarts
  overlay.addEventListener('click', ()=>{ if (!running) reset(); });

  // touch buttons
  const upBtn = document.getElementById('upBtn');
  const downBtn = document.getElementById('downBtn');
  const leftBtn = document.getElementById('leftBtn');
  const rightBtn = document.getElementById('rightBtn');
  upBtn.addEventListener('touchstart', (e)=>{ nextDir={x:0,y:-1}; e.preventDefault(); });
  downBtn.addEventListener('touchstart', (e)=>{ nextDir={x:0,y:1}; e.preventDefault(); });
  leftBtn.addEventListener('touchstart', (e)=>{ nextDir={x:-1,y:0}; e.preventDefault(); });
  rightBtn.addEventListener('touchstart', (e)=>{ nextDir={x:1,y:0}; e.preventDefault(); });

  // support click for desktop buttons too
  upBtn.addEventListener('click', ()=> nextDir={x:0,y:-1});
  downBtn.addEventListener('click', ()=> nextDir={x:0,y:1});
  leftBtn.addEventListener('click', ()=> nextDir={x:-1,y:0});
  rightBtn.addEventListener('click', ()=> nextDir={x:1,y:0});

  // responsive canvas scaling
  function resizeCanvas(){
    // keep square canvas, scale displayed size but keep internal resolution to 480
    const maxW = Math.min(window.innerWidth - 40, 520);
    canvas.style.width = Math.min(maxW, 480) + 'px';
    canvas.style.height = canvas.style.width;
    blockSize = Math.floor(Math.min(canvas.width / COLS, canvas.height / ROWS));
    draw();
  }
  window.addEventListener('resize', resizeCanvas);

  // initial
  resizeCanvas();
  reset();

  // expose restart on double-click
  canvas.addEventListener('dblclick', ()=>{ if (!running) reset(); });

})();
</script>
</body>
</html>
