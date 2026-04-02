<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Advanced Calculator</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
        }
        .calculator {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(20px);
            border-radius: 25px;
            padding: 30px;
            box-shadow: 0 25px 50px rgba(0,0,0,0.3);
            max-width: 400px;
            width: 100%;
        }
        .header {
            text-align: center;
            color: white;
            margin-bottom: 20px;
        }
        .theme-toggle {
            background: rgba(255,255,255,0.2);
            border: none;
            color: white;
            padding: 10px 20px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 14px;
            margin-bottom: 10px;
        }
        .display {
            background: rgba(0,0,0,0.3);
            color: white;
            font-size: 2.5em;
            padding: 25px 20px;
            border-radius: 15px;
            text-align: right;
            margin-bottom: 20px;
            min-height: 80px;
            display: flex;
            align-items: center;
            justify-content: flex-end;
            font-weight: 300;
            box-shadow: inset 0 5px 15px rgba(0,0,0,0.3);
        }
        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px;
        }
        button {
            height: 70px;
            border: none;
            border-radius: 20px;
            font-size: 1.5em;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.2s ease;
            box-shadow: 0 8px 20px rgba(0,0,0,0.2);
        }
        .number { background: rgba(255,255,255,0.2); color: white; }
        .number:hover { background: rgba(255,255,255,0.3); transform: translateY(-2px); }
        .operator { background: #ff9500; color: white; }
        .operator:hover { background: #e68900; transform: translateY(-2px); }
        .equals { background: #00d4aa; color: white; grid-column: span 2; }
        .equals:hover { background: #00b894; transform: translateY(-2px); }
        .clear { background: #ff6b6b; color: white; }
        .clear:hover { background: #ff5252; transform: translateY(-2px); }
        .history {
            margin-top: 20px;
            background: rgba(255,255,255,0.1);
            border-radius: 15px;
            padding: 15px;
            max-height: 150px;
            overflow-y: auto;
            color: white;
            font-size: 14px;
        }
        .history h4 { margin-bottom: 10px; }
        .history-item { margin-bottom: 5px; opacity: 0.8; }
        @media (max-width: 480px) {
            .calculator { padding: 20px; }
            button { height: 60px; font-size: 1.3em; }
        }
        .dark-theme {
            background: linear-gradient(135deg, #0f0f23 0%, #2d1b69 100%);
        }
        .dark-theme .calculator {
            background: rgba(0,0,0,0.4);
        }
        .dark-theme .number { background: rgba(255,255,255,0.1); }
    </style>
</head>
<body>
    <div class="calculator">
        <div class="header">
            <h1>🧮 Calculator</h1>
            <button class="theme-toggle" onclick="toggleTheme()">🌙 Dark Mode</button>
        </div>
        <div class="display" id="display">0</div>
        <div class="buttons">
            <button class="clear" onclick="clearDisplay()">C</button>
            <button class="clear" onclick="deleteLast()">⌫</button>
            <button class="operator" onclick="appendToDisplay('/')">÷</button>
            <button class="operator" onclick="appendToDisplay('*')">×</button>
            
            <button class="number" onclick="appendToDisplay('7')">7</button>
            <button class="number" onclick="appendToDisplay('8')">8</button>
            <button class="number" onclick="appendToDisplay('9')">9</button>
            <button class="operator" onclick="appendToDisplay('-')">-</button>
            
            <button class="number" onclick="appendToDisplay('4')">4</button>
            <button class="number" onclick="appendToDisplay('5')">5</button>
            <button class="number" onclick="appendToDisplay('6')">6</button>
            <button class="operator" onclick="appendToDisplay('+')">+</button>
            
            <button class="number" onclick="appendToDisplay('1')">1</button>
            <button class="number" onclick="appendToDisplay('2')">2</button>
            <button class="number" onclick="appendToDisplay('3')">3</button>
            <button class="equals" onclick="calculate()" rowspan="2">=</button>
            
            <button class="number" onclick="appendToDisplay('0')" style="grid-column: span 2;">0</button>
            <button class="number" onclick="appendToDisplay('.')">.</button>
        </div>
        <div class="history">
            <h4>📜 History</h4>
            <div id="historyList"></div>
        </div>
    </div>

    <script>
        let display = document.getElementById('display');
        let currentInput = '0';
        let shouldResetDisplay = false;
        let history = [];

        function appendToDisplay(value) {
            playClickSound();
            if (shouldResetDisplay) {
                currentInput = '';
                shouldResetDisplay = false;
            }
            if (currentInput === '0' && value !== '.') {
                currentInput = value;
            } else {
                currentInput += value;
            }
            display.textContent = currentInput;
        }

        function clearDisplay() {
            playClickSound();
            currentInput = '0';
            display.textContent = currentInput;
        }

        function deleteLast() {
            playClickSound();
            currentInput = currentInput.slice(0, -1) || '0';
            display.textContent = currentInput;
        }

        function calculate() {
            playClickSound();
            try {
                // Replace × and ÷ with * and /
                let expression = currentInput.replace(/×/g, '*').replace(/÷/g, '/');
                let result = eval(expression);
                
                // Store in history
                history.unshift(`${currentInput} = ${result}`);
                if (history.length > 10) history.pop();
                updateHistory();
                
                currentInput = result.toString();
                display.textContent = currentInput;
                shouldResetDisplay = true;
            } catch (error) {
                display.textContent = 'Error';
                shouldResetDisplay = true;
            }
        }

        function updateHistory() {
            const historyList = document.getElementById('historyList');
            historyList.innerHTML = history.map(item => `<div class="history-item">${item}</div>`).join('');
        }

        function toggleTheme() {
            document.body.classList.toggle('dark-theme');
            const btn = document.querySelector('.theme-toggle');
            btn.textContent = document.body.classList.contains('dark-theme') ? '☀️ Light Mode' : '🌙 Dark Mode';
        }

        function playClickSound() {
            // Simple beep using Web Audio API
            const audioContext = new (window.AudioContext || window.webkitAudioContext)();
            const oscillator = audioContext.createOscillator();
            const gainNode = audioContext.createGain();
            oscillator.connect(gainNode);
            gainNode.connect(audioContext.destination);
            oscillator.frequency.value = 800;
            oscillator.type = 'sine';
            gainNode.gain.setValueAtTime(0.3, audioContext.currentTime);
            gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.1);
            oscillator.start(audioContext.currentTime);
            oscillator.stop(audioContext.currentTime + 0.1);
        }

        // Keyboard support
        document.addEventListener('keydown', (e) => {
            const key = e.key;
            if (key >= '0' && key <= '9' || key === '.') {
                appendToDisplay(key);
            } else if (key === '+' || key === '-') {
                appendToDisplay(key);
            } else if (key === '*') {
                appendToDisplay('*');
            } else if (key === '/') {
                appendToDisplay('/');
            } else if (key === 'Enter' || key === '=') {
                calculate();
            } else if (key === 'Escape' || key === 'c' || key === 'C') {
                clearDisplay();
            } else if (key === 'Backspace') {
                deleteLast();
            }
        });
    </script>
</body>
</html>
