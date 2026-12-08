# Ex.06 Design of a Standard Calculator
## Date:01-12-26

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f3efe6">
  <title>Standard Calculator</title>
  <style>
    :root {
      color-scheme: light;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #f3efe6;
      color: #20352c;
      font-synthesis: none;
    }

    * { box-sizing: border-box; }

    body {
      min-height: 100vh;
      margin: 0;
      padding: 32px;
      background:
        radial-gradient(ellipse at 12% 18%, rgba(223, 112, 78, .09), transparent 28%),
        radial-gradient(ellipse at 88% 82%, rgba(75, 111, 84, .10), transparent 32%),
        #f3efe6;
    }

    .page-shell {
      width: min(100%, 1120px);
      margin: 0 auto;
    }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 8px 0 34px;
      border-bottom: 1px solid rgba(32, 53, 44, .14);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-mark {
      display: grid;
      width: 38px;
      height: 38px;
      place-items: center;
      border-radius: 12px;
      background: #d96f4d;
      color: white;
      font-family: Georgia, serif;
      font-size: 23px;
    }

    .brand-name {
      font-size: 14px;
      font-weight: 750;
      letter-spacing: .08em;
      text-transform: uppercase;
    }

    .top-note {
      color: #778078;
      font-size: 12px;
      letter-spacing: .08em;
      text-transform: uppercase;
    }

    .layout {
      display: grid;
      grid-template-columns: minmax(0, 1fr) 410px;
      align-items: center;
      gap: clamp(44px, 8vw, 112px);
      padding: 72px 5.5% 48px;
    }

    .intro { max-width: 520px; }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 9px;
      margin: 0 0 24px;
      color: #b65b40;
      font-size: 12px;
      font-weight: 750;
      letter-spacing: .14em;
      text-transform: uppercase;
    }

    .eyebrow::before {
      width: 25px;
      height: 1px;
      background: currentColor;
      content: "";
    }

    .intro h1 {
      margin: 0;
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(48px, 6vw, 76px);
      font-weight: 400;
      letter-spacing: -.065em;
      line-height: .99;
    }

    .intro h1 em {
      color: #d96f4d;
      font-weight: 400;
    }

    .intro-copy {
      max-width: 390px;
      margin: 25px 0 0;
      color: #717970;
      font-size: 15px;
      line-height: 1.75;
    }

    .detail {
      display: flex;
      align-items: center;
      gap: 11px;
      margin-top: 40px;
      color: #536157;
      font-size: 12px;
    }

    .detail-mark {
      display: grid;
      width: 30px;
      height: 30px;
      place-items: center;
      border: 1px solid rgba(32, 53, 44, .18);
      border-radius: 50%;
      font-size: 14px;
    }

    .calculator {
      width: 100%;
      padding: 26px;
      border: 1px solid rgba(32, 53, 44, .08);
      border-radius: 25px;
      background: #fffdf8;
      box-shadow: 0 24px 70px rgba(62, 54, 39, .12);
    }

    .calc-heading {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 17px;
      color: #69756b;
      font-size: 10px;
      font-weight: 750;
      letter-spacing: .13em;
      text-transform: uppercase;
    }

    .ready {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      letter-spacing: .04em;
    }

    .ready::before {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: #83a47b;
      content: "";
    }

    .screen {
      min-height: 122px;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      align-items: flex-end;
      overflow: hidden;
      margin-bottom: 18px;
      padding: 16px 18px 19px;
      border-radius: 16px;
      background: #f1f3eb;
      text-align: right;
    }

    .expression {
      min-height: 19px;
      max-width: 100%;
      overflow: hidden;
      color: #8b948a;
      font-size: 13px;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .display {
      max-width: 100%;
      overflow: hidden;
      color: #20352c;
      font-size: clamp(36px, 10vw, 48px);
      font-variant-numeric: tabular-nums;
      font-weight: 450;
      letter-spacing: -.055em;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .keys {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 9px;
    }

    button {
      min-height: 58px;
      border: 0;
      border-radius: 14px;
      background: #f3f0e9;
      color: #293a31;
      cursor: pointer;
      font: inherit;
      font-size: 18px;
      font-weight: 600;
      transition: background .15s ease, color .15s ease, transform .15s ease;
    }

    button:hover { background: #e7e4da; }
    button:active { transform: scale(.96); }
    button:focus-visible { outline: 2px solid #d96f4d; outline-offset: 2px; }
    button.utility { background: #f8e9df; color: #b65b40; }
    button.utility:hover { background: #f3dbce; }
    button.operator { background: #e7eee5; color: #476b4e; font-size: 21px; }
    button.operator:hover { background: #d8e5d6; }
    button.equals { background: #d96f4d; color: white; font-size: 22px; }
    button.equals:hover { background: #c85e3d; }
    button.zero { grid-column: span 2; }

    .hint {
      margin: 17px 0 0;
      color: #8a9188;
      font-size: 10px;
      letter-spacing: .04em;
      text-align: center;
    }

    @media (max-width: 800px) {
      body { padding: 24px; }
      .layout {
        grid-template-columns: 1fr;
        justify-items: center;
        gap: 42px;
        padding: 52px 0 24px;
      }
      .intro { width: min(100%, 500px); }
      .intro h1 { font-size: clamp(48px, 11vw, 68px); }
      .calculator { width: min(100%, 410px); }
    }

    @media (max-width: 480px) {
      body { padding: 18px; }
      .topbar { padding-bottom: 22px; }
      .top-note { font-size: 9px; }
      .layout { gap: 32px; padding-top: 38px; }
      .intro h1 { font-size: 50px; }
      .intro-copy { margin-top: 18px; font-size: 14px; }
      .detail { margin-top: 25px; }
      .calculator { padding: 19px; border-radius: 21px; }
      .keys { gap: 8px; }
      button { min-height: 54px; }
    }
  </style>
</head>
<body>
  <main class="page-shell">
    <header class="topbar">
      <div class="brand">
        <div class="brand-mark" aria-hidden="true">+</div>
        <span class="brand-name">Good Measure</span>
      </div>
      <span class="top-note">A little clarity, by the numbers</span>
    </header>

    <div class="layout">
      <section class="intro" aria-labelledby="page-title">
        <p class="eyebrow">Your everyday calculator</p>
        <h1 id="page-title">Numbers,<br>made <em>simple.</em></h1>
        <p class="intro-copy">A calm little space for quick sums, clear answers, and getting on with your day.</p>
        <div class="detail">
          <span class="detail-mark" aria-hidden="true">⌘</span>
          <span>Works with your keyboard, too</span>
        </div>
      </section>

      <section class="calculator" aria-label="Calculator">
        <div class="calc-heading">
          <span>Quick calc</span>
          <span class="ready">Ready</span>
        </div>
        <section class="screen" aria-live="polite" aria-atomic="true">
          <div class="expression" id="expression"></div>
          <output class="display" id="display" aria-label="Result">0</output>
        </section>

        <section class="keys" aria-label="Calculator keys">
          <button class="utility" data-action="clear" aria-label="Clear">AC</button>
          <button class="utility" data-action="sqrt" aria-label="Square root">√</button>
          <button class="utility" data-action="percent" aria-label="Percent">%</button>
          <button class="operator" data-operator="/" aria-label="Divide">÷</button>

          <button data-digit="7">7</button>
          <button data-digit="8">8</button>
          <button data-digit="9">9</button>
          <button class="operator" data-operator="*" aria-label="Multiply">×</button>

          <button data-digit="4">4</button>
          <button data-digit="5">5</button>
          <button data-digit="6">6</button>
          <button class="operator" data-operator="-" aria-label="Subtract">−</button>

          <button data-digit="1">1</button>
          <button data-digit="2">2</button>
          <button data-digit="3">3</button>
          <button class="operator" data-operator="+" aria-label="Add">+</button>

          <button class="utility" data-action="sign" aria-label="Change sign">±</button>
          <button class="zero" data-digit="0">0</button>
          <button data-action="decimal" aria-label="Decimal point">.</button>
          <button class="equals" data-action="equals" aria-label="Equals">=</button>
        </section>
        <p class="hint">Use your keyboard or click the keys</p>
      </section>
    </div>
  </main>

  <script>
    const display = document.querySelector("#display");
    const expression = document.querySelector("#expression");
    let currentValue = "0";
    let storedValue = null;
    let pendingOperator = null;
    let replaceCurrent = false;

    const symbols = { "+": "+", "-": "−", "*": "×", "/": "÷" };

    function render() {
      display.textContent = currentValue;
    }

    function formatResult(value) {
      if (!Number.isFinite(value)) {
        throw new Error("Result is outside the supported range.");
      }
      return String(Number(value.toPrecision(12)));
    }

    function calculate(left, right, operator) {
      if (operator === "/" && right === 0) {
        throw new Error("Cannot divide by zero");
      }
      const operations = {
        "+": () => left + right,
        "-": () => left - right,
        "*": () => left * right,
        "/": () => left / right
      };
      return formatResult(operations[operator]());
    }

    function showError(message) {
      currentValue = message;
      storedValue = null;
      pendingOperator = null;
      replaceCurrent = true;
      expression.textContent = "";
      render();
    }

    function inputDigit(digit) {
      if (replaceCurrent || currentValue === "0") {
        currentValue = digit;
        replaceCurrent = false;
      } else if (currentValue.length < 14) {
        currentValue += digit;
      }
      render();
    }

    function inputDecimal() {
      if (replaceCurrent) {
        currentValue = "0";
        replaceCurrent = false;
      }
      if (!currentValue.includes(".")) {
        currentValue += ".";
      }
      render();
    }

    function chooseOperator(operator) {
      if (pendingOperator && !replaceCurrent) {
        try {
          currentValue = calculate(storedValue, Number(currentValue), pendingOperator);
        } catch (error) {
          showError(error.message);
          return;
        }
      }
      storedValue = Number(currentValue);
      pendingOperator = operator;
      replaceCurrent = true;
      expression.textContent = `${currentValue} ${symbols[operator]}`;
      render();
    }

    function evaluate() {
      if (!pendingOperator || storedValue === null || replaceCurrent) return;
      const left = storedValue;
      const right = Number(currentValue);
      const operator = pendingOperator;
      try {
        currentValue = calculate(left, right, operator);
        expression.textContent = `${left} ${symbols[operator]} ${right} =`;
        storedValue = null;
        pendingOperator = null;
        replaceCurrent = true;
        render();
      } catch (error) {
        showError(error.message);
      }
    }

    function performAction(action) {
      if (action === "clear") {
        currentValue = "0";
        storedValue = null;
        pendingOperator = null;
        replaceCurrent = false;
        expression.textContent = "";
      } else if (action === "backspace") {
        if (replaceCurrent || currentValue.startsWith("Cannot")) return;
        currentValue = currentValue.length > 1 ? currentValue.slice(0, -1) : "0";
        if (currentValue === "-") currentValue = "0";
      } else if (action === "sign") {
        if (currentValue !== "0" && !currentValue.startsWith("Cannot")) {
          currentValue = String(-Number(currentValue));
        }
      } else if (action === "percent") {
        if (!currentValue.startsWith("Cannot")) {
          currentValue = formatResult(Number(currentValue) / 100);
        }
      } else if (action === "sqrt") {
        if (Number(currentValue) < 0) {
          showError("Invalid input");
          return;
        }
        expression.textContent = `√(${currentValue})`;
        currentValue = formatResult(Math.sqrt(Number(currentValue)));
        replaceCurrent = true;
      } else if (action === "decimal") {
        inputDecimal();
        return;
      } else if (action === "equals") {
        evaluate();
        return;
      }
      render();
    }

    document.querySelector(".keys").addEventListener("click", (event) => {
      const button = event.target.closest("button");
      if (!button) return;
      if (button.dataset.digit !== undefined) inputDigit(button.dataset.digit);
      else if (button.dataset.operator) chooseOperator(button.dataset.operator);
      else if (button.dataset.action) performAction(button.dataset.action);
    });

    document.addEventListener("keydown", (event) => {
      if (/^\d$/.test(event.key)) inputDigit(event.key);
      else if (event.key === ".") inputDecimal();
      else if (["+", "-", "*", "/"].includes(event.key)) chooseOperator(event.key);
      else if (event.key === "Enter" || event.key === "=") evaluate();
      else if (event.key === "Backspace") performAction("backspace");
      else if (event.key === "Escape") performAction("clear");
      else return;
      event.preventDefault();
    });

    render();
  </script>
</body>
</html>

```
## OUTPUT:
![alt text](image.png)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
