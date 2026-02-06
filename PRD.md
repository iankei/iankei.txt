一、專案概述
專案名稱：貪食蛇多平台控制優化

一句話描述：在現有貪食蛇遊戲基礎上，新增WASD虛擬按鍵並優化多平台控制體驗

版本：V1.1

二、問題與目標
問題陳述
行動裝置用戶無法使用鍵盤WASD控制

平板外接鍵盤時虛擬按鍵仍顯示，造成畫面擁擠

缺乏操作反饋和多語言提示，新手體驗不佳

目標
提供跨平台一致的遊戲控制體驗

智能偵測輸入設備，自動切換控制介面

增強操作反饋，提升遊戲沉浸感

三、目標用戶
用戶特徵
手機玩家：單手或雙手觸控操作，需要直觀的虛擬按鍵

平板玩家：觸控操作或外接鍵盤，需要適應不同使用場景

桌面玩家：習慣使用鍵盤WASD或方向鍵控制

用戶需求
行動裝置上也能享受類似鍵盤的操作體驗

外接鍵盤時自動隱藏虛擬按鍵

明確的操作指引和即時反饋

四、用戶故事
用戶故事1：作為手機玩家，我想要有WASD虛擬按鍵，以便用熟悉的方式控制貪食蛇

用戶故事2：作為平板用戶，當我外接鍵盤時，希望虛擬按鍵自動隱藏，避免畫面遮擋

用戶故事3：作為新手玩家，我想要看到清晰的操作提示和操作反饋，以便快速上手遊戲

用戶故事4：作為國際玩家，我希望有語言選擇功能，以便用母語理解遊戲操作

五、功能需求與驗收標準
功能1：WASD虛擬按鍵
描述：在現有方向鍵旁新增WASD虛擬按鍵，樣式與方向鍵一致

驗收標準：

Given 用戶在觸控設備上打開遊戲

When 查看遊戲介面底部

Then 應該看到方向鍵和WASD按鍵並排顯示

功能2：智能控制模式偵測
描述：自動偵測設備類型，外接鍵盤時隱藏虛擬按鍵

驗收標準：

Given 平板連接了外接鍵盤

When 打開遊戲

Then 虛擬按鍵區域應該隱藏

And 可以使用鍵盤WASD或方向鍵控制

功能3：多語言控制提示
描述：根據用戶語言顯示相應的控制方式提示

驗收標準：

Given 用戶首次打開遊戲

When 遊戲載入完成

Then 應該看到「使用方向鍵或WASD控制」的提示

And 提示語言應匹配瀏覽器語言設定

功能4：增強操作反饋
描述：虛擬按鍵按下時有視覺和音效反饋

驗收標準：

Given 用戶點擊虛擬按鍵

When 按鍵被按下

Then 按鍵顏色應該變深並輕微放大

And 應該播放輕快的點擊音效

六、技術約束
必須遵守
保持現有遊戲邏輯不變

確保60fps遊戲流暢度

檔案大小不超過500KB

兼容性要求
支援 Chrome 60+, Firefox 55+, Safari 11+

支援 iOS 12+, Android 8+

響應式設計適配320px-1024px螢幕

不要做
不要使用外部框架或庫

不要影響現有鍵盤控制邏輯

不要過度複雜化音效系統

七、現有代碼
（完整代碼見下方，包含HTML、CSS和JavaScript）

html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>經典貪食蛇</title>
    <style>
        :root {
            --bg-color: #1a1a2e;
            --game-bg: #16213e;
            --snake-color: #0f3460;
            --snake-head: #4cc9f0;
            --food-color: #e94560;
            --text-color: #ffffff;
            --accent-color: #4cc9f0;
            --font-main: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        * {
            box-sizing: border-box;
            touch-action: manipulation;
        }
        body {
            margin: 0;
            padding: 0;
            background-color: var(--bg-color);
            color: var(--text-color);
            font-family: var(--font-main);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            overflow: hidden;
        }
        header {
            text-align: center;
            margin-bottom: 10px;
        }
        h1 {
            margin: 0;
            font-size: 1.8rem;
            text-shadow: 0 0 10px rgba(76, 201, 240, 0.5);
        }
        .score-board {
            display: flex;
            gap: 20px;
            font-size: 1.2rem;
            margin-top: 5px;
        }
        .score-item span {
            font-weight: bold;
            color: var(--accent-color);
        }
        #game-container {
            position: relative;
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.5);
            border-radius: 8px;
            overflow: hidden;
            border: 2px solid #333;
        }
        canvas {
            background-color: var(--game-bg);
            display: block;
        }
        #overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(26, 26, 46, 0.85);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            backdrop-filter: blur(2px);
            z-index: 10;
            transition: opacity 0.3s ease;
        }
        #overlay.hidden {
            opacity: 0;
            pointer-events: none;
        }
        #overlay h2 {
            font-size: 2rem;
            margin-bottom: 10px;
            color: var(--accent-color);
        }
        #overlay p {
            font-size: 1rem;
            margin-bottom: 20px;
            color: #ccc;
            max-width: 80%;
            line-height: 1.5;
        }
        button.btn-primary {
            background-color: var(--accent-color);
            color: var(--bg-color);
            border: none;
            padding: 12px 30px;
            font-size: 1.2rem;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            box-shadow: 0 0 15px rgba(76, 201, 240, 0.6);
            transition: transform 0.1s, box-shadow 0.1s;
        }
        button.btn-primary:active {
            transform: scale(0.95);
            box-shadow: 0 0 5px rgba(76, 201, 240, 0.6);
        }
        /* 虛擬控制器 */
        #controls {
            margin-top: 20px;
            display: flex;
            gap: 30px;
            justify-content: center;
            flex-wrap: wrap;
        }
        .control-group {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 5px;
        }
        .control-label {
            font-size: 0.9rem;
            color: #aaa;
            margin-bottom: 5px;
        }
        .control-grid {
            display: grid;
            grid-template-columns: 60px 60px 60px;
            grid-template-rows: 60px 60px;
            gap: 10px;
        }
        .wasd-grid {
            display: grid;
            grid-template-columns: 60px 60px 60px;
            grid-template-rows: 60px 60px;
            gap: 10px;
        }
        .control-btn {
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 12px;
            color: white;
            font-size: 24px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            user-select: none;
            transition: all 0.1s ease;
        }
        .control-btn:active {
            background: rgba(76, 201, 240, 0.3);
            transform: scale(1.1);
        }
        .up { grid-column: 2; grid-row: 1; }
        .left { grid-column: 1; grid-row: 2; }
        .down { grid-column: 2; grid-row: 2; }
        .right { grid-column: 3; grid-row: 2; }
        .w-btn { grid-column: 2; grid-row: 1; }
        .a-btn { grid-column: 1; grid-row: 2; }
        .s-btn { grid-column: 2; grid-row: 2; }
        .d-btn { grid-column: 3; grid-row: 2; }
        /* 控制提示 */
        .control-hint {
            text-align: center;
            margin-top: 10px;
            font-size: 0.9rem;
            color: #aaa;
            height: 20px;
            transition: opacity 0.3s;
        }
        /* 響應式設計 */
        @media (max-width: 480px) {
            .control-grid, .wasd-grid {
                grid-template-columns: 50px 50px 50px;
                grid-template-rows: 50px 50px;
                gap: 8px;
            }
            .control-btn {
                font-size: 20px;
            }
            #controls {
                gap: 20px;
            }
        }
        @media (min-width: 769px) {
            #controls {
                display: none;
            }
            .control-hint {
                display: none;
            }
        }
        .controls-hidden #controls,
        .controls-hidden .control-hint {
            display: none;
        }
    </style>
</head>
<body>
    <header>
        <h1>貪食蛇大作戰</h1>
        <div class="score-board">
            <div class="score-item">分數: <span id="score">0</span></div>
            <div class="score-item">最高分: <span id="high-score">0</span></div>
        </div>
    </header>
    <main>
        <div id="game-container">
            <canvas id="gameCanvas" width="400" height="400"></canvas>
            <div id="overlay">
                <h2 id="overlay-title">準備開始</h2>
                <p id="overlay-msg">使用方向鍵或 WASD 控制蛇移動<br>吃到紅色食物得分</p>
                <button class="btn-primary" id="start-btn">開始遊戲</button>
            </div>
        </div>
        <!-- 控制提示 -->
        <div class="control-hint" id="control-hint">使用方向鍵或 WASD 控制</div>
        <!-- 虛擬控制器 -->
        <div id="controls">
            <!-- 方向鍵 -->
            <div class="control-group">
                <div class="control-label">方向鍵</div>
                <div class="control-grid">
                    <div class="control-btn up" data-dir="up">▲</div>
                    <div class="control-btn left" data-dir="left">◀</div>
                    <div class="control-btn down" data-dir="down">▼</div>
                    <div class="control-btn right" data-dir="right">▶</div>
                </div>
            </div>
            <!-- WASD鍵 -->
            <div class="control-group">
                <div class="control-label">WASD</div>
                <div class="wasd-grid">
                    <div class="control-btn w-btn" data-dir="up">W</div>
                    <div class="control-btn a-btn" data-dir="left">A</div>
                    <div class="control-btn s-btn" data-dir="down">S</div>
                    <div class="control-btn d-btn" data-dir="right">D</div>
                </div>
            </div>
        </div>
    </main>
    <script>
        // --- 遊戲配置變數 ---
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreEl = document.getElementById('score');
        const highScoreEl = document.getElementById('high-score');
        const overlay = document.getElementById('overlay');
        const overlayTitle = document.getElementById('overlay-title');
        const overlayMsg = document.getElementById('overlay-msg');
        const startBtn = document.getElementById('start-btn');
        const controlHint = document.getElementById('control-hint');
        const controlsContainer = document.getElementById('controls');
        // 格子設定
        const TILE_SIZE = 20;
        const TILE_COUNT = canvas.width / TILE_SIZE;
        // 遊戲狀態
        let snake = [];
        let food = { x: 0, y: 0 };
        let velocity = { x: 0, y: 0 };
        let nextVelocity = { x: 0, y: 0 };
        let score = 0;
        let highScore = localStorage.getItem('snakeHighScore') || 0;
        let gameInterval = null;
        let isGameRunning = false;
        let gameSpeed = 120;
        let hasExternalKeyboard = false;
        let currentLanguage = navigator.language.startsWith('zh') ? 'zh' : 'en';
        // 多語言文本
        const translations = {
            zh: {
                title: "準備開始",
                instructions: "使用方向鍵或 WASD 控制蛇移動<br>吃到紅色食物得分",
                gameOver: "遊戲結束",
                score: "分數",
                highScore: "最高分",
                start: "開始遊戲",
                restart: "重新開始",
                controlHint: "使用方向鍵或 WASD 控制",
                yourScore: "你的得分"
            },
            en: {
                title: "Ready to Start",
                instructions: "Use arrow keys or WASD to control the snake<br>Eat red food to score points",
                gameOver: "Game Over",
                score: "Score",
                highScore: "High Score",
                start: "Start Game",
                restart: "Play Again",
                controlHint: "Use arrow keys or WASD",
                yourScore: "Your Score"
            }
        };
        // 音效（簡單的Web Audio實現）
        const audioContext = new (window.AudioContext || window.webkitAudioContext)();
        function playBeep(frequency = 800, duration = 0.1) {
            if (audioContext.state === 'suspended') {
                audioContext.resume();
            }
            const oscillator = audioContext.createOscillator();
            const gainNode = audioContext.createGain();
            oscillator.connect(gainNode);
            gainNode.connect(audioContext.destination);
            oscillator.frequency.value = frequency;
            oscillator.type = 'sine';
            gainNode.gain.setValueAtTime(0.3, audioContext.currentTime);
            gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + duration);
            oscillator.start(audioContext.currentTime);
            oscillator.stop(audioContext.currentTime + duration);
        }
        // 初始化
        function init() {
            highScoreEl.textContent = highScore;
            updateLanguage();
            detectInputMethod();
            // 監聽設備變化
            window.addEventListener('resize', detectInputMethod);
            window.addEventListener('orientationchange', detectInputMethod);
        }
        // 檢測輸入方法
        function detectInputMethod() {
            // 簡單檢測：寬度大於768且非觸控優先設備
            const isWideScreen = window.innerWidth >= 769;
            const isTouchDevice = 'ontouchstart' in window || navigator.maxTouchPoints > 0;
            hasExternalKeyboard = isWideScreen && !isTouchDevice;
            if (hasExternalKeyboard) {
                document.body.classList.add('controls-hidden');
                controlHint.textContent = translations[currentLanguage].controlHint;
            } else {
                document.body.classList.remove('controls-hidden');
                controlHint.textContent = translations[currentLanguage].controlHint;
            }
        }
        // 更新語言
        function updateLanguage() {
            const t = translations[currentLanguage];
            overlayTitle.textContent = t.title;
            overlayMsg.innerHTML = t.instructions;
            startBtn.textContent = t.start;
            document.querySelector('.score-item:nth-child(1)').innerHTML = `${t.score}: <span id="score">0</span>`;
            document.querySelector('.score-item:nth-child(2)').innerHTML = `${t.highScore}: <span id="high-score">${highScore}</span>`;
            controlHint.textContent = t.controlHint;
        }
        // 遊戲初始化
        function initGame() {
            const startX = 10;
            const startY = 10;
            snake = [
                { x: startX, y: startY },
                { x: startX, y: startY + 1 },
                { x: startX, y: startY + 2 }
            ];
            score = 0;
            scoreEl.textContent = score;
            velocity = { x: 0, y: -1 };
            nextVelocity = { x: 0, y: -1 };
            placeFood();
            isGameRunning = true;
            overlay.classList.add('hidden');
            if (gameInterval) clearInterval(gameInterval);
            gameInterval = setInterval(gameLoop, gameSpeed);
        }
        function gameLoop() {
            update();
            draw();
        }
        function update() {
            velocity = { ...nextVelocity };
            const head = { x: snake[0].x + velocity.x, y: snake[0].y + velocity.y };
            // 檢查撞牆
            if (head.x < 0 || head.x >= TILE_COUNT || head.y < 0 || head.y >= TILE_COUNT) {
                gameOver();
                return;
            }
            // 檢查撞自己
            for (let i = 0; i < snake.length; i++) {
                if (head.x === snake[i].x && head.y === snake[i].y) {
                    gameOver();
                    return;
                }
            }
            snake.unshift(head);
            // 檢查吃到食物
            if (head.x === food.x && head.y === food.y) {
                score += 10;
                scoreEl.textContent = score;
                playBeep(1200, 0.2); // 吃到食物的音效
                if (score % 50 === 0 && gameSpeed > 60) {
                    clearInterval(gameInterval);
                    gameSpeed -= 5;
                    gameInterval = setInterval(gameLoop, gameSpeed);
                }
                placeFood();
            } else {
                snake.pop();
            }
        }
        function draw() {
            ctx.fillStyle = '#16213e';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            // 繪製食物
            ctx.fillStyle = '#e94560';
            ctx.shadowColor = '#e94560';
            ctx.shadowBlur = 15;
            const foodX = food.x * TILE_SIZE + TILE_SIZE / 2;
            const foodY = food.y * TILE_SIZE + TILE_SIZE / 2;
            const radius = TILE_SIZE / 2 - 2;
            ctx.beginPath();
            ctx.arc(foodX, foodY, radius, 0, Math.PI * 2);
            ctx.fill();
            // 繪製蛇
            ctx.shadowBlur = 0;
            snake.forEach((segment, index) => {
                const x = segment.x * TILE_SIZE;
                const y = segment.y * TILE_SIZE;
                if (index === 0) {
                    ctx.fillStyle = '#4cc9f0';
                    ctx.shadowColor = '#4cc9f0';
                    ctx.shadowBlur = 10;
                } else {
                    ctx.fillStyle = '#0f3460';
                    ctx.shadowBlur = 0;
                }
                ctx.fillRect(x + 1, y + 1, TILE_SIZE - 2, TILE_SIZE - 2);
                if (index === 0) {
                    ctx.fillStyle = '#1a1a2e';
                    ctx.fillRect(x + 5, y + 5, 4, 4);
                    ctx.fillRect(x + 11, y + 5, 4, 4);
                }
            });
            ctx.shadowBlur = 0;
        }
        function placeFood() {
            let valid = false;
            while (!valid) {
                food.x = Math.floor(Math.random() * TILE_COUNT);
                food.y = Math.floor(Math.random() * TILE_COUNT);
                valid = true;
                for (let part of snake) {
                    if (part.x === food.x && part.y === food.y) {
                        valid = false;
                        break;
                    }
                }
            }
        }
        function gameOver() {
            isGameRunning = false;
            clearInterval(gameInterval);
            playBeep(300, 0.3); // 遊戲結束音效
            if (score > highScore) {
                highScore = score;
                localStorage.setItem('snakeHighScore', highScore);
                highScoreEl.textContent = highScore;
            }
            const t = translations[currentLanguage];
            overlayTitle.textContent = t.gameOver;
            overlayMsg.innerHTML = `${t.yourScore}: <span style="color:#4cc9f0;font-weight:bold">${score}</span><br>${t.restart}？`;
            startBtn.textContent = t.restart;
            overlay.classList.remove('hidden');
        }
        // --- 輸入控制 ---
        function handleInput(direction) {
            if (!isGameRunning) return;
            playBeep(600, 0.05); // 按鍵音效
            switch (direction) {
                case 'up':
                    if (velocity.y === 0) nextVelocity = { x: 0, y: -1 };
                    break;
                case 'down':
                    if (velocity.y === 0) nextVelocity = { x: 0, y: 1 };
                    break;
                case 'left':
                    if (velocity.x === 0) nextVelocity = { x: -1, y: 0 };
                    break;
                case 'right':
                    if (velocity.x === 0) nextVelocity = { x: 1, y: 0 };
                    break;
            }
        }
        // 鍵盤監聽
        document.addEventListener('keydown', (e) => {
            if(["ArrowUp","ArrowDown","ArrowLeft","ArrowRight"].indexOf(e.code) > -1) {
                e.preventDefault();
            }
            switch(e.key.toLowerCase()) {
                case 'arrowup':
                case 'w':
                    handleInput('up');
                    break;
                case 'arrowdown':
                case 's':
                    handleInput('down');
                    break;
                case 'arrowleft':
                case 'a':
                    handleInput('left');
                    break;
                case 'arrowright':
                case 'd':
                    handleInput('right');
                    break;
            }
        });
        // 按鈕監聽
        startBtn.addEventListener('click', initGame);
        // 虛擬按鍵監聽
        const controlBtns = document.querySelectorAll('.control-btn');
        controlBtns.forEach(btn => {
            const dir = btn.dataset.dir;
            // 觸控事件
            btn.addEventListener('touchstart', (e) => {
                e.preventDefault();
                handleInput(dir);
                btn.style.background = 'rgba(76, 201, 240, 0.3)';
                btn.style.transform = 'scale(1.1)';
            }, { passive: false });
            btn.addEventListener('touchend', (e) => {
                e.preventDefault();
                btn.style.background = '';
                btn.style.transform = '';
            });
            btn.addEventListener('touchcancel', (e) => {
                e.preventDefault();
                btn.style.background = '';
                btn.style.transform = '';
            });
            // 滑鼠事件
            btn.addEventListener('mousedown', () => {
                handleInput(dir);
                btn.style.background = 'rgba(76, 201, 240, 0.3)';
                btn.style.transform = 'scale(1.1)';
            });
            btn.addEventListener('mouseup', () => {
                btn.style.background = '';
                btn.style.transform = '';
            });
            btn.addEventListener('mouseleave', () => {
                btn.style.background = '';
                btn.style.transform = '';
            });
        });
        // 初始化遊戲
        init();
    </script>
</body>
</html>
