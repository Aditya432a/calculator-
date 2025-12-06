# calculator-
this is my calculator project
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Calculator</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background: #f0f0f0;
        }
        .calc {
            width: 260px;
            background: #222;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }
        #display {
            width: 100%;
            height: 60px;
            font-size: 32px;
            text-align: right;
            padding: 0 15px;
            margin-bottom: 15px;
            border: none;
            background: #000;
            color: #0f0;
            border-radius: 10px;
            box-sizing: border-box;
        }
        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
        }
        button {
            height: 60px;
            font-size: 22px;
            font-weight: bold;
            border: none;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.2s;
        }
        button:hover {
            transform: scale(0.95);
            opacity: 0.9;
        }
        button:active {
            transform: scale(0.9);
        }
        .num, .dot {
            background: #555;
            color: white;
        }
        .op {
            background: #ff9500;
            color: white;
        }
        .equal {
            background: #ff9500;
            color: white;
        }
        .clear {
            background: #c42b1c;
            color: white;
            grid-column: span 4;
            font-size: 20px;
        }
    </style>
</head>
<body>
    <div class="calc">
        <input type="text" id="display" placeholder="0" disabled>
        <div class="buttons">
            <button class="clear" onclick="clearDisplay()">CLEAR</button>

            <button class="num" onclick="press('7')">7</button>
            <button class="num" onclick="press('8')">8</button>
            <button class="num" onclick="press('9')">9</button>
            <button class="op" onclick="press('/')">÷</button>

            <button class="num" onclick="press('4')">4</button>
            <button class="num" onclick="press('5')">5</button>
            <button class="num" onclick="press('6')">6</button>
            <button class="op" onclick="press('*')">×</button>

            <button class="num" onclick="press('1')">1</button>
            <button class="num" onclick="press('2')">2</button>
            <button class="num" onclick="press('3')">3</button>
            <button class="op" onclick="press('-')">−</button>

            <button class="num" onclick="press('0')">0</button>
            <button class="dot" onclick="press('.')">.</button>
            <button class="equal" onclick="calculate()">=</button>
            <button class="op" onclick="press('+')">+</button>
        </div>
    </div>

    <script>
        const display = document.getElementById('display');

        function press(val) {
            if (display.value === '' || display.value === '0') {
                display.value = val;
            } else {
                display.value += val;
            }
        }

        function clearDisplay() {
            display.value = '';
        }

        function calculate() {
            try {
                let exp = display.value
                    .replace(/×/g, '*')
                    .replace(/÷/g, '/')
                    .replace(/−/g, '-');

                if (exp === '') return;

                const result = Function('"use strict";return (' + exp + ')')();

                display.value = parseFloat(result.toFixed(10));
            } catch (e) {
                display.value = 'Error';
                setTimeout(clearDisplay, 1500);
            }
        }

        // Keyboard support
        document.addEventListener('keydown', (e) => {
            if ('0123456789.'.includes(e.key)) press(e.key);
            if (e.key === '+') press('+');
            if (e.key === '-') press('−');
            if (e.key === '*') press('×');
            if (e.key === '/') { e.preventDefault(); press('÷'); }
            if (e.key === 'Enter' || e.key === '=') calculate();
            if (e.key === 'Escape' || e.key.toLowerCase() === 'c') clearDisplay();
            if (e.key === 'Backspace') {
                display.value = display.value.slice(0, -1);
                if (display.value === '') display.value = '';
            }
        });
    </script>
</body>
</html>
