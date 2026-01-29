
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Simple Calculator</title>
    <style>
        body {
            background: #f7f7f7;
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100vh;
            font-family: Arial, sans-serif;
        }
        .calculator {
            background: #fff;
            padding: 20px 20px 25px 20px;
            border-radius: 10px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.12);
            width: 320px;
        }
        .display {
            width: 100%;
            height: 46px;
            font-size: 1.5em;
            text-align: right;
            margin-bottom: 20px;
            padding: 5px 10px;
            border: none;
            background: #ececec;
            border-radius: 5px;
        }
        .keys {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            grid-gap: 10px;
        }
        .keys button {
            height: 48px;
            font-size: 1.2em;
            border: none;
            background: #e6e6e6;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.2s;
        }
        .keys button.operator {
            background: #f7c948;
        }
        .keys button.equal {
            background: #43b581;
            color: #fff;
            grid-column: span 2;
        }
        .keys button.clear {
            background: #f26565;
            color: #fff;
        }
        .keys button:active {
            background: #ddd;
        }
    </style>
</head>
<body>
    <div class="calculator">
        <input type="text" id="display" class="display" readonly>
        <div class="keys">
            <button class="clear" onclick="clearDisplay()">C</button>
            <button onclick="appendToDisplay('(')">(</button>
            <button onclick="appendToDisplay(')')">)</button>
            <button class="operator" onclick="appendToDisplay('/')">÷</button>
            
            <button onclick="appendToDisplay('7')">7</button>
            <button onclick="appendToDisplay('8')">8</button>
            <button onclick="appendToDisplay('9')">9</button>
            <button class="operator" onclick="appendToDisplay('*')">×</button>
            
            <button onclick="appendToDisplay('4')">4</button>
            <button onclick="appendToDisplay('5')">5</button>
            <button onclick="appendToDisplay('6')">6</button>
            <button class="operator" onclick="appendToDisplay('-')">−</button>
            
            <button onclick="appendToDisplay('1')">1</button>
            <button onclick="appendToDisplay('2')">2</button>
            <button onclick="appendToDisplay('3')">3</button>
            <button class="operator" onclick="appendToDisplay('+')">+</button>
            
            <button onclick="appendToDisplay('0')">0</button>
            <button onclick="appendToDisplay('.')">.</button>
            <button class="equal" onclick="calculateResult()">=</button>
        </div>
    </div>

    <script>
        const display = document.getElementById('display');

        function appendToDisplay(value) {
            display.value += value;
        }

        function clearDisplay() {
            display.value = '';
        }

        function calculateResult() {
            try {
                // Prevent evaluating invalid expressions
                display.value = eval(display.value.replace(/÷/g, '/').replace(/×/g, '*'));
            } catch (e) {
                display.value = 'Error';
            }
        }

        // Allow pressing Enter for evaluation and Esc to clear
        document.addEventListener('keydown', function(event) {
            if (event.key === 'Enter') {
                calculateResult();
            }
            if (event.key === 'Escape') {
                clearDisplay();
            }
        });
    </script>
</body>
</html>
