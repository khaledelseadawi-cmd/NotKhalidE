<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Game Generator</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Game Generator: Play Snake, Tic Tac Toe, Memory Game, and Space Waves! Enter the secret code to unlock these games.">
  <meta name="robots" content="index, follow">
  <style>
    :root {
      --primary: #0b1120;
      --secondary: #222b3a;
      --accent: #5377f5;
      --accent-bright: #7cfbe2;
      --loss: #ff6f3c;
      --win: #66ff6a;
      --text: #f4f4f5;
      --muted: #c9cdda;
      --card: #192133;
      --enemy: #fe5388;
      --player: #7cfbe2;
      --bullet: #ffeb49;
      --wave: #41e0ff;
      --wave-bg: #102838;
    }
    html, body {
      background: var(--primary);
      color: var(--text);
      font-family: 'Segoe UI', Arial, sans-serif;
      min-height: 100vh;
      margin: 0;
      padding: 0;
    }
    #container {
      background: var(--secondary);
      border-radius: 14px;
      padding: 40px 30px;
      box-shadow: 0 8px 32px rgba(0,0,0,0.24);
      min-width: 340px;
      max-width: 420px;
      margin: 40px auto;
    }
    h1, h2 {
      text-align: center;
      margin-bottom: 12px;
      font-weight: 500;
    }
    h1 {
      letter-spacing: 2px;
      color: var(--accent);
      text-shadow: 0 2px 8px #1113;
    }
    input[type="text"] {
      font-size: 1.07rem;
      padding: 10px;
      margin-bottom: 12px;
      border-radius: 7px;
      border: 1px solid var(--muted);
      background: var(--secondary);
      color: var(--text);
      width: 180px;
      display: block;
      margin: 0 auto 12px auto;
      outline: none;
    }
    input[type="text"]:focus {
      border-color: var(--accent-bright);
    }
    button {
      padding: 10px 22px;
      font-size: 1rem;
      border-radius: 8px;
      border: none;
      background: var(--accent);
      color: var(--text);
      cursor: pointer;
      margin-top: 7px;
      transition: background 0.2s;
      font-weight: 500;
      box-shadow: 0 0px 9px #0003;
      outline: none;
    }
    button:hover, button:focus {
      background: var(--accent-bright);
      color: var(--primary);
    }
    ul {
      list-style: none;
      padding-left: 0;
      margin: 28px auto 0 auto;
      max-width: 260px;
      text-align: center;
    }
    li {
      margin-bottom: 18px;
      display: flex;
      justify-content: center;
    }
    .hidden { display: none !important; }
    .active { display: block; }
    .error {
      color: var(--loss);
      margin-top: 8px;
      font-size: 0.99em;
      text-align: center;
      min-height: 20px;
    }
    #selected-game { margin-top: 30px; }
    .score {
      color: var(--accent-bright);
      font-size: 1.08em;
      text-align: center;
      margin-bottom: 10px;
      letter-spacing: 1px;
      font-weight: 500;
    }
    .snake-info, .ttt-info, .memory-info, .spacewaves-info {
      text-align: center;
      font-size: 0.97em;
      color: var(--muted);
      margin-bottom: 8px;
    }
    canvas {
      background: var(--card);
      border: 2px solid var(--accent);
      display: block;
      margin: 0 auto;
    }
    .spacewaves-panel {
      text-align: center;
      margin-bottom: 8px;
    }
    .spacewaves-select {
      text-align: center;
      margin: 16px auto;
      color: var(--accent-bright);
      font-weight: 700;
      font-size: 1em;
    }
    .spacewaves-level-btn {
      display: inline-block;
      margin: 6px 8px;
      background: var(--card);
      color: var(--accent);
      border: 2px solid var(--accent-bright);
      border-radius: 6px;
      padding: 8px 16px;
      font-size: 1em;
      cursor: pointer;
      font-weight: 500;
      transition: background 0.2s, color 0.2s, border 0.2s;
    }
    .spacewaves-level-btn:hover, .spacewaves-level-btn:focus {
      background: var(--accent);
      color: var(--card);
      border-color: var(--accent);
    }
    .ttt-board, .ttt-status, .ttt-info, .memory-board {
      margin: 0 auto;
      text-align: center;
    }
    .ttt-board {
      display: grid;
      grid-template-columns: repeat(3, 65px);
      grid-template-rows: repeat(3, 65px);
      gap: 10px;
      margin:18px auto 10px auto;
      user-select: none;
    }
    .ttt-cell {
      background: var(--card);
      color: var(--accent-bright);
      font-size: 2.6em;
      font-weight: 700;
      border: 2px solid var(--accent);
      border-radius: 8px;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: background 0.18s, box-shadow 0.18s;
      box-shadow: 0 1px 5px #0002;
      min-height: 65px;
      min-width: 65px;
      outline: none;
    }
    .ttt-cell:hover, .ttt-cell:focus {
      background: var(--accent);
      color: var(--primary);
      box-shadow: 0 0px 12px var(--accent);
    }
    .ttt-win {
      background: var(--win) !important;
      color: var(--primary) !important;
      animation: win-glow 0.7s alternate 3;
    }
    @keyframes win-glow {
      from {box-shadow:0 0px 12px var(--accent);}
      to {box-shadow:0 0px 22px var(--win);}
    }
    .ttt-loss {
      background: var(--loss) !important;
      color: var(--primary) !important;
    }
    .ttt-status {
      font-size: 1.15em;
      margin-bottom: 14px;
      color: var(--accent-bright);
      font-weight: 600;
      letter-spacing: 1px;
      text-shadow: 0 2px 8px #0003;
    }
    .restart-btn {
      background: var(--accent-bright);
      color: var(--primary);
      padding: 9px 20px;
      margin-top: 16px;
      border-radius: 8px;
      font-size: 1em;
      border: none;
      font-weight: 600;
      box-shadow: 0 0px 8px #0002;
      cursor: pointer;
      transition: background 0.2s;
    }
    .restart-btn:hover { background: var(--accent); color: var(--text);}
    .memory-board {
      display: grid;
      grid-template-columns: repeat(4, 55px);
      grid-template-rows: repeat(4, 55px);
      gap: 12px;
      margin:16px auto 8px auto;
      justify-content: center;
      user-select: none;
    }
    .memory-card {
      background: var(--card);
      border: 2px solid var(--accent);
      border-radius: 7px;
      position: relative;
      width: 55px;
      height: 55px;
      cursor: pointer;
      font-size: 2.0em;
      color: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      transition: box-shadow 0.2s, background 0.2s, transform 0.3s;
      box-shadow: 0 1px 7px #0002;
      will-change: transform;
      overflow: hidden;
      outline: none;
    }
    .memory-card.flipped, .memory-card.matched {
      color: var(--accent-bright);
      background: var(--accent);
      transform: scale(1.07) rotateY(180deg);
      z-index: 2;
      box-shadow: 0 0px 16px var(--accent-bright);
    }
    .memory-card.matched {
      background: var(--win) !important;
      color: var(--primary) !important;
      cursor: default;
      animation: win-glow 0.9s alternate 2;
    }
    .memory-card.finished {
      animation: win-glow 1s alternate 3;
    }
    .memory-info {
      margin-bottom: 6px;
      font-size: 0.97em;
      letter-spacing: 1px;
    }
    .memory-score {
      color: var(--accent-bright);
      font-size: 1em;
      letter-spacing: 2px;
      text-align: center;
      font-weight: 600;
      margin-top: 0px;
      margin-bottom: 7px;
    }
    .memory-status {
      text-align: center;
      font-size: 1.03em;
      color: var(--accent-bright);
      margin-top: 10px;
      font-weight: 600;
      text-shadow: 0 0px 12px var(--win);
    }
    .memory-status.loss {
      color: var(--loss);
      text-shadow: 0 0px 12px var(--loss);
    }
    @media (max-width:700px) {
      #container {padding: 18px 2vw;}
      .ttt-board { grid-template-columns: repeat(3, 18vw); }
      .ttt-cell { min-width:18vw; min-height:18vw; font-size:2em;}
      .memory-board { grid-template-columns: repeat(4,15vw); }
      .memory-card { width:15vw; height:15vw;}
      .spacewaves-panel { padding: 0 2vw;}
    }
  </style>
</head>
<body>
  <div id="container">
    <div id="code-page" class="active">
      <h1>Game Generator</h1>
      <h2>Enter Code to Play</h2>
      <input type="text" id="code-input" placeholder="Enter code..." maxlength="7" />
      <button id="code-submit">Submit</button>
      <p id="code-error" class="error"></p>
    </div>
    <div id="game-choice-page" class="hidden">
      <h1>Game Generator</h1>
      <h2>Choose a Game</h2>
      <ul>
        <li><button class="game-btn" data-game="tictactoe">Tic Tac Toe</button></li>
        <li><button class="game-btn" data-game="snake">Snake</button></li>
        <li><button class="game-btn" data-game="memory">Memory Game</button></li>
        <li><button class="game-btn" data-game="spacewaves">Space Waves</button></li>
      </ul>
      <div id="selected-game"></div>
    </div>
  </div>
  <script>
    // Code validation logic
    document.getElementById('code-submit').onclick = function () {
      const code = document.getElementById('code-input').value.trim();
      const error = document.getElementById('code-error');
      if (code === '116') {
        document.getElementById('code-page').classList.remove('active');
        document.getElementById('code-page').classList.add('hidden');
        document.getElementById('game-choice-page').classList.remove('hidden');
        document.getElementById('game-choice-page').classList.add('active');
        error.textContent = '';
        document.getElementById('code-input').value = '';
      } else {
        error.textContent = 'Invalid code. Try again!';
      }
    };

    // Game selection logic
    document.querySelectorAll('.game-btn').forEach(btn => {
      btn.onclick = function () {
        const game = btn.getAttribute('data-game');
        const display = document.getElementById('selected-game');
        if (game === 'tictactoe') {
          display.innerHTML = tttGameHTML();
          launchTicTacToe();
        } else if (game === 'snake') {
          display.innerHTML = snakeGameHTML();
          launchSnakeGame();
        } else if (game === 'memory') {
          display.innerHTML = memoryGameHTML();
          launchMemoryGame();
        } else if (game === 'spacewaves') {
          display.innerHTML = spacewavesHTML();
          launchSpaceWaves();
        }
      };
    });

    //--- Tic Tac Toe ---
    function tttGameHTML() {
      return `
        <h2>Tic Tac Toe</h2>
        <div class="ttt-info">Play against a friend. X always starts. Click a cell to play.</div>
        <div class="ttt-board" id="ttt-board"></div>
        <div class="ttt-status" id="ttt-status">X's turn!</div>
        <button class="restart-btn" id="ttt-restart">Restart</button>
      `;
    }
    function launchTicTacToe() {
      const board = document.getElementById('ttt-board');
      const status = document.getElementById('ttt-status');
      const restartBtn = document.getElementById('ttt-restart');
      let cells = Array(9).fill('');
      let current = 'X';
      let finished = false;
      let winCombo = [];
      function render() {
        board.innerHTML = '';
        for (let i = 0; i < 9; i++) {
          const cell = document.createElement('div');
          cell.className = 'ttt-cell';
          cell.tabIndex = 0;
          if (cells[i]) cell.textContent = cells[i];
          if (winCombo.includes(i)) cell.classList.add('ttt-win');
          cell.onclick = () => {
            if (cells[i] || finished) return;
            cells[i] = current;
            checkWin();
            current = current === 'X' ? 'O' : 'X';
            render();
          };
          cell.onkeydown = e => {
            if ((e.key === 'Enter' || e.key === ' ') && !cells[i] && !finished) {
              cells[i] = current;
              checkWin();
              current = current === 'X' ? 'O' : 'X';
              render();
            }
          };
          board.appendChild(cell);
        }
        if (!finished) status.textContent = `${current}'s turn!`;
      }
      function checkWin() {
        const combos = [
          [0,1,2],[3,4,5],[6,7,8],
          [0,3,6],[1,4,7],[2,5,8],
          [0,4,8],[2,4,6],
        ];
        for (const combo of combos) {
          const [a,b,c] = combo;
          if (cells[a] && cells[a] === cells[b] && cells[a] === cells[c]) {
            status.textContent = `${cells[a]} wins! 🎉`;
            winCombo = combo;
            finished = true;
            return;
          }
        }
        if (cells.every(v => v)) {
          status.textContent = "It's a draw!";
          finished = true;
        }
      }
      restartBtn.onclick = () => {
        cells = Array(9).fill(''); current='X'; finished=false; winCombo=[];
        render(); status.textContent = `${current}'s turn!`;
      };
      render();
    }

    //--- Snake ---
    function snakeGameHTML() {
      return `
        <h2>Snake Game</h2>
        <div class="score" id="snake-score">Score: 0</div>
        <div class="snake-info">Use arrow keys to control the snake. Game speeds up as you eat food. Restart anytime.</div>
        <canvas id="snake-canvas" width="400" height="400"></canvas>
        <div id="snake-msg"></div>
        <button class="restart-btn" id="snake-restart" style="margin-top:12px;">Restart</button>
      `;
    }
    function launchSnakeGame() {
      const canvas = document.getElementById('snake-canvas');
      const ctx = canvas.getContext('2d');
      const box = 20;
      let snake = []; let direction = 'RIGHT'; let score = 0;
      let food = {}; let gameInterval = null; let gameOver = false;
      let baseSpeed = 200; let minSpeed = 60;
      function resetGame() {
        snake = [];
        for (let i = 4; i >= 0; i--) snake.push({x: i, y: 10});
        direction = 'RIGHT';
        score = 0;
        food = {}; gameOver = false;
        baseSpeed = 200;
        document.getElementById('snake-score').textContent = 'Score: 0';
        document.getElementById('snake-msg').textContent = '';
        placeFood(); startGameInterval(baseSpeed);
      }
      function placeFood() {
        food = {
          x: Math.floor(Math.random() * (canvas.width / box)),
          y: Math.floor(Math.random() * (canvas.height / box))
        };
        for (let s of snake) if (s.x === food.x && s.y === food.y) return placeFood();
      }
      function startGameInterval(speed) {
        if (gameInterval) clearInterval(gameInterval);
        gameInterval = setInterval(draw, speed);
      }
      function draw() {
        ctx.fillStyle = "#192133";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        for (let i = 0; i < snake.length; i++) {
          ctx.fillStyle = i === 0 ? "#5377f5" : "#7cfbe2";
          ctx.fillRect(snake[i].x * box, snake[i].y * box, box, box);
          ctx.strokeStyle = "#192133";
          ctx.strokeRect(snake[i].x * box, snake[i].y * box, box, box);
        }
        ctx.fillStyle = "#ff6f3c";
        ctx.fillRect(food.x * box, food.y * box, box, box);
        document.getElementById('snake-score').textContent = 'Score: ' + score;
        let headX = snake[0].x, headY = snake[0].y;
        if (direction === 'LEFT') headX--;
        else if (direction === 'UP') headY--;
        else if (direction === 'RIGHT') headX++;
        else if (direction === 'DOWN') headY++;
        if (headX < 0 || headY < 0 || headX >= canvas.width / box || headY >= canvas.height / box) {
          finishGame('Game Over! You hit the border.');
          return;
        }
        for (let s of snake) {
          if (headX === s.x && headY === s.y) {
            finishGame('Game Over! You ran into yourself.');
            return;
          }
        }
        if (headX === food.x && headY === food.y) {
          score++;
          placeFood();
          baseSpeed = Math.max(minSpeed, baseSpeed - 8);
          startGameInterval(baseSpeed);
        } else {
          snake.pop();
        }
        snake.unshift({x: headX, y: headY});
      }
      function finishGame(msg) {
        clearInterval(gameInterval);
        gameOver = true;
        document.getElementById('snake-msg').textContent = msg + ' Final score: ' + score;
      }
      document.onkeydown = function(e) {
        if (gameOver) return;
        let key = e.key;
        if (key === 'ArrowLeft' && direction !== 'RIGHT') direction = 'LEFT';
        else if (key === 'ArrowUp' && direction !== 'DOWN') direction = 'UP';
        else if (key === 'ArrowRight' && direction !== 'LEFT') direction = 'RIGHT';
        else if (key === 'ArrowDown' && direction !== 'UP') direction = 'DOWN';
      };
      document.getElementById('snake-restart').onclick = () => resetGame();
      resetGame();
    }

    //--- Memory Game ---
    function memoryGameHTML() {
      return `
        <h2>Memory Game</h2>
        <div class="memory-info">Find all pairs! Flip two cards at a time. Fewer moves is better.</div>
        <div class="memory-score" id="memory-score">Moves: 0</div>
        <div class="memory-board" id="memory-board"></div>
        <div class="memory-status" id="memory-status"></div>
        <button class="restart-btn" id="memory-restart">Restart</button>
      `;
    }
    function launchMemoryGame(){
      const boardDiv = document.getElementById('memory-board');
      const scoreDiv = document.getElementById('memory-score');
      const statusDiv = document.getElementById('memory-status');
      const restartBtn = document.getElementById('memory-restart');
      const emojis = ["🍕","🍔","🍟","🌭","🍩","🍦","🍒","🍉","🍇","🍎","🍊","🍋","🍌","🍓","🍑","🥥"];
      let deck = [];
      let flipped = [];
      let matched = [];
      let moves = 0;
      let lockBoard = false;
      let finished = false;
      function shuffle(a) {
        for (let i = a.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [a[i], a[j]] = [a[j], a[i]];
        }
        return a;
      }
      function initGame() {
        let items = shuffle([...emojis, ...emojis]);
        deck = [];
        for (let i = 0; i < items.length; i++) {
          deck.push({id: i, value: items[i], flipped: false, matched: false});
        }
        flipped = [];
        matched = [];
        moves = 0;
        lockBoard = false;
        finished = false;
        boardDiv.innerHTML = '';
        scoreDiv.textContent = 'Moves: 0';
        statusDiv.textContent = '';
        renderBoard();
      }
      function renderBoard(){
        boardDiv.innerHTML = '';
        deck.forEach((card, idx)=>{
          const el = document.createElement('div');
          el.className = 'memory-card';
          if (card.flipped || card.matched) el.classList.add('flipped');
          if (card.matched) el.classList.add('matched');
          el.innerHTML = card.flipped || card.matched ? card.value : '';
          el.tabIndex = card.matched ? -1 : 0;
          if (!card.matched) {
            el.onclick = () => flipCard(idx);
            el.onkeydown = (e) => {
              if((e.key === 'Enter' || e.key === ' ') && !lockBoard) flipCard(idx);
            }
          }
          boardDiv.appendChild(el);
        });
      }
      function flipCard(idx){
        if(lockBoard || deck[idx].flipped || deck[idx].matched) return;
        deck[idx].flipped = true; flipped.push(idx); renderBoard();
        if(flipped.length === 2){
          lockBoard = true; moves++;
          scoreDiv.textContent = 'Moves: ' + moves; checkMatch();
        }
      }
      function checkMatch(){
        setTimeout(()=>{
          const [i1,i2] = flipped;
          if(deck[i1].value === deck[i2].value){
            deck[i1].matched = true; deck[i2].matched = true;
            matched.push(i1,i2);
          }
          deck[i1].flipped = deck[i2].flipped = false;
          flipped = [];
          renderBoard();
          lockBoard = false;
          if(matched.length === deck.length){
            finished = true;
            statusDiv.textContent = "Congrats! You matched all pairs 🎉";
            setTimeout(()=>{
              let cards = document.querySelectorAll('.memory-card');
              cards.forEach(c=>c.classList.add("finished"));
            },200);
          }
        }, 800);
      }
      restartBtn.onclick = () => initGame();
      initGame();
    }

    //--- Space Waves ---
    function spacewavesHTML() {
      // Level select plus main game canvas/status.
      return `
        <h2>Space Waves</h2>
        <div class="spacewaves-info">Hold Space, mouse, or touch to glide up. Release to fall. Dodge neon walls.<br>
        Score by surviving long and reaching farther levels.</div>
        <div class="spacewaves-select" id="spacewaves-select">
          <button class="spacewaves-level-btn" data-level="endless">Endless</button>
          <button class="spacewaves-level-btn" data-level="1">Level 1</button>
          <button class="spacewaves-level-btn" data-level="2">Level 2</button>
          <button class="spacewaves-level-btn" data-level="3">Level 3</button>
        </div>
        <div class="score" id="spacewaves-score"></div>
        <div class="spacewaves-panel">
          <canvas id="spacewaves-canvas" width="320" height="360" style="background:#102838;display:none"></canvas>
        </div>
        <div id="spacewaves-status" class="spacewaves-status"></div>
        <button class="restart-btn" id="spacewaves-restart" style="display:none;">Restart</button>
      `;
    }

    function launchSpaceWaves(){
      const selectDiv = document.getElementById('spacewaves-select');
      const scoreDiv = document.getElementById('spacewaves-score');
      const statusDiv = document.getElementById('spacewaves-status');
      const canvas = document.getElementById('spacewaves-canvas');
      const restartBtn = document.getElementById('spacewaves-restart');
      let gameActive = false, gameLoop = null;
      let player, obstacles, score, tick, holdInput, currentLevel, speed, waveColor;

      function showSelect() {
        canvas.style.display = "none";
        restartBtn.style.display = "none";
        selectDiv.style.display = "block";
        scoreDiv.textContent = "";
        statusDiv.textContent = "";
      }

      function startGame(level) {
        currentLevel = level;
        selectDiv.style.display = "none";
        restartBtn.style.display = "none";
        canvas.style.display = "block";
        gameActive = true;
        score = 0;
        tick = 0;
        speed = 2 + (level === "endless" ? 0 : Number(level));
        waveColor = ["#41e0ff","#e634f5","#ffeb49","#ff3976"][parseInt(level)-1]||"#41e0ff";
        player = {x: 52, y: canvas.height/2, r: 8, vy: 0, alive:true};
        obstacles = [];
        statusDiv.textContent = "";
        scoreDiv.textContent = "Score: 0";
        canvas.getContext("2d").clearRect(0,0,canvas.width,canvas.height);
        requestAnimationFrame(gameFrame);
      }

      function endGame(msg) {
        gameActive = false;
        statusDiv.textContent = msg + " Final score: " + score;
        restartBtn.style.display = "block";
      }

      function genObstaclePattern(t) {
        // Patterns: waves, spikes, blocks, shifting gates
        let arr = [];
        let gate = Math.floor(Math.sin(t/60)*60+90);
        let opening = Math.max(56, 98-(currentLevel==="endless"?tick/240:currentLevel*15));
        // Spikes randomly for higher levels
        if(currentLevel==="endless" && Math.random()>0.96 && tick>450) arr.push({x:canvas.width+12, y:Math.random()*canvas.height, w:12, h:28, type:"spike"});

        arr.push({x:canvas.width+12, y:gate-opening/2, w:14, h:gate-opening/2, type:"wall"});
        arr.push({x:canvas.width+12, y:gate+opening/2, w:14, h:canvas.height-gate-opening/2, type:"wall"});
        return arr;
      }

      function gameFrame(){
        if(!gameActive) return;
        const ctx = canvas.getContext("2d");
        ctx.clearRect(0,0,canvas.width,canvas.height);
        tick += 1;
        // input (space or mouse or touch)
        let rising = holdInput;
        player.vy += rising ? -0.28 : 0.19;
        player.vy = Math.max(Math.min(player.vy,2.1),-2);
        player.y += player.vy;
        player.y = Math.max(player.r,Math.min(canvas.height-player.r,player.y));
        // obstacles gen & move
        if(tick%36===0){ obstacles = obstacles.concat(genObstaclePattern(tick)); }
        obstacles = obstacles.filter(o=>o.x>-30);
        for(let o of obstacles){ o.x -= speed; }
        // draw wave/tunnel fx
        ctx.save(); ctx.strokeStyle=waveColor; ctx.lineWidth=2.3;
        for(let y=70;y<=canvas.height-70;y+=16){
          ctx.beginPath(); ctx.moveTo(0,y);
          ctx.bezierCurveTo(canvas.width/4,Math.sin((tick+y)/34)*12+y, canvas.width/2,Math.sin((tick+y)/22)*10+y, canvas.width, y);
          ctx.stroke();
        }
        ctx.restore();
        // draw player
        ctx.save();
        ctx.shadowBlur=10; ctx.shadowColor=waveColor;
        ctx.beginPath(); ctx.arc(player.x,player.y,player.r,0,2*Math.PI);
        ctx.fillStyle=waveColor;
        ctx.globalAlpha=0.9; ctx.fill(); ctx.globalAlpha=1;
        ctx.restore();
        // draw obstacles
        for(let o of obstacles){
          if(o.type=="wall"){
            ctx.beginPath();
            ctx.rect(o.x-6,o.y,o.w,o.h);
            ctx.fillStyle="#2d395a";
            ctx.globalAlpha=0.76;
            ctx.fill(); ctx.globalAlpha=1;
            ctx.strokeStyle=waveColor; ctx.stroke();
          } else if(o.type=="spike"){
            ctx.save();
            ctx.translate(o.x,o.y);
            ctx.rotate(Math.sin(tick/18)*0.5);
            ctx.beginPath();
            ctx.moveTo(0,-14); ctx.lineTo(11,13); ctx.lineTo(-11,13); ctx.closePath();
            ctx.fillStyle="#ff3976"; ctx.fill();
            ctx.restore();
          }
        }
        // collisions
        for(const o of obstacles){
          if(o.type=="wall"){
            if(player.x+player.r > o.x-2 && player.x-player.r < o.x+o.w+2){
              if((player.y-player.r < o.y+o.h) && (player.y+player.r > o.y) ){
                player.alive = false;
              }
            }
          } else if(o.type=="spike") {
            if(Math.abs(player.x-o.x)<player.r+8 && Math.abs(player.y-o.y)<player.r+12){
              player.alive = false;
            }
          }
        }
        score++;
        scoreDiv.textContent = "Score: "+score;

        // game over
        if(!player.alive){
          endGame("Game Over!");
          return;
        }
        // win condition (for levels)
        if(currentLevel!=="endless" && tick > 1250+currentLevel*320){
          endGame("Level Complete!");
          return;
        }
        requestAnimationFrame(gameFrame);
      }

      // Controls setup
      holdInput = false;
      // Keyboard
      document.onkeydown = e => {
        if([' ','ArrowUp','w','W'].includes(e.key)) holdInput = true;
      };
      document.onkeyup = e => {
        if([' ','ArrowUp','w','W'].includes(e.key)) holdInput = false;
      };
      // Mouse
      canvas.onmousedown = ()=>holdInput=true;
      canvas.onmouseup = ()=>holdInput=false;
      canvas.onmouseleave = ()=>holdInput=false;
      // Touch
      canvas.ontouchstart = ()=>holdInput=true;
      canvas.ontouchend = ()=>holdInput=false;
      // Level selector
      document.querySelectorAll('.spacewaves-level-btn').forEach(btn=>{
        btn.onclick = ()=>startGame(btn.getAttribute('data-level'));
      });
      restartBtn.onclick = ()=>{ showSelect(); };

      showSelect();
    }
  </script>
</body>
</html>
