# Ex04 Simple Calculator - React Project
## Date:27-11-2026
## Name : BHAVITRA B
## Reg No :212225040047

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
<h1>Calculator.jsx</h1>

```

import React, { useState } from "react";
import "./Calculator.css";

function Calculator() {
  const [display, setDisplay] = useState("0");
  const [firstNumber, setFirstNumber] = useState(null);
  const [operator, setOperator] = useState(null);
  const [waitingForNumber, setWaitingForNumber] = useState(false);

  const handleNumber = (value) => {
    if (display === "Error" || waitingForNumber) {
      setDisplay(value);
      setWaitingForNumber(false);
    } else {
      setDisplay(display === "0" ? value : display + value);
    }
  };

  const handleDecimal = () => {
    if (display === "Error" || waitingForNumber) {
      setDisplay("0.");
      setWaitingForNumber(false);
    } else if (!display.includes(".")) {
      setDisplay(display + ".");
    }
  };

  const calculate = () => {
    if (operator === null || firstNumber === null) return;

    const secondNumber = parseFloat(display);
    let result;

    switch (operator) {
      case "+":
        result = firstNumber + secondNumber;
        break;
      case "-":
        result = firstNumber - secondNumber;
        break;
      case "*":
        result = firstNumber * secondNumber;
        break;
      case "/":
        if (secondNumber === 0) {
          setDisplay("Error");
          setFirstNumber(null);
          setOperator(null);
          setWaitingForNumber(true);
          return;
        }
        result = firstNumber / secondNumber;
        break;
      default:
        return;
    }

    result = Number(result.toPrecision(12));

    setDisplay(String(result));
    setFirstNumber(null);
    setOperator(null);
    setWaitingForNumber(true);
  };

  const handleOperator = (selectedOperator) => {
    if (display === "Error") return;

    const currentNumber = parseFloat(display);

    if (operator !== null && !waitingForNumber) {
      const secondNumber = currentNumber;
      let result;

      switch (operator) {
        case "+":
          result = firstNumber + secondNumber;
          break;
        case "-":
          result = firstNumber - secondNumber;
          break;
        case "*":
          result = firstNumber * secondNumber;
          break;
        case "/":
          if (secondNumber === 0) {
            setDisplay("Error");
            setFirstNumber(null);
            setOperator(null);
            setWaitingForNumber(true);
            return;
          }
          result = firstNumber / secondNumber;
          break;
        default:
          return;
      }

      result = Number(result.toPrecision(12));
      setDisplay(String(result));
      setFirstNumber(result);
    } else {
      setFirstNumber(currentNumber);
    }

    setOperator(selectedOperator);
    setWaitingForNumber(true);
  };

  const clearCalculator = () => {
    setDisplay("0");
    setFirstNumber(null);
    setOperator(null);
    setWaitingForNumber(false);
  };

  const handleDelete = () => {
    if (display === "Error" || waitingForNumber) {
      setDisplay("0");
      setWaitingForNumber(false);
    } else {
      setDisplay(display.length > 1 ? display.slice(0, -1) : "0");
    }
  };

  const buttons = [
    { label: "C", type: "clear", action: clearCalculator },
    { label: "DEL", type: "special", action: handleDelete },
    { label: "/", type: "operator", action: () => handleOperator("/") },
    { label: "*", type: "operator", action: () => handleOperator("*") },

    { label: "7", type: "number", action: () => handleNumber("7") },
    { label: "8", type: "number", action: () => handleNumber("8") },
    { label: "9", type: "number", action: () => handleNumber("9") },
    { label: "-", type: "operator", action: () => handleOperator("-") },

    { label: "4", type: "number", action: () => handleNumber("4") },
    { label: "5", type: "number", action: () => handleNumber("5") },
    { label: "6", type: "number", action: () => handleNumber("6") },
    { label: "+", type: "operator", action: () => handleOperator("+") },

    { label: "1", type: "number", action: () => handleNumber("1") },
    { label: "2", type: "number", action: () => handleNumber("2") },
    { label: "3", type: "number", action: () => handleNumber("3") },
    { label: "=", type: "equal", action: calculate },

    { label: "0", type: "number zero", action: () => handleNumber("0") },
    { label: ".", type: "number", action: handleDecimal },
  ];

  return (
    <div className="calculator-page">
      <div className="calculator">
        <h2>Simple Calculator</h2>

        <div className="display">{display}</div>

        <div className="buttons">
          {buttons.map((button, index) => (
            <button
              key={index}
              className={button.type}
              onClick={button.action}
            >
              {button.label}
            </button>
          ))}
        </div>

        <p className="footer">Designed with React.js</p>
      </div>
    </div>
  );
}

export default Calculator;


```

<h1>Calculator.css</h1>

```

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.calculator-page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #141e30, #243b55);
  font-family: Arial, sans-serif;
  padding: 20px;
}

.calculator {
  width: 340px;
  max-width: 100%;
  padding: 25px;
  border-radius: 20px;
  background: #1e293b;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
}

.calculator h2 {
  color: white;
  text-align: center;
  margin-bottom: 20px;
  font-size: 23px;
}

.display {
  width: 100%;
  height: 75px;
  background: #0f172a;
  color: #ffffff;
  border-radius: 12px;
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  padding: 15px;
  font-size: 30px;
  overflow: hidden;
  word-break: break-all;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

.buttons button {
  height: 60px;
  border: none;
  border-radius: 12px;
  font-size: 21px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.2s;
}

.number {
  background: #334155;
  color: white;
}

.operator {
  background: #f59e0b;
  color: white;
}

.clear {
  background: #ef4444;
  color: white;
}

.special {
  background: #64748b;
  color: white;
  font-size: 16px !important;
}

.equal {
  background: #10b981;
  color: white;
  grid-row: span 2;
  height: 132px !important;
}

.zero {
  grid-column: span 2;
}

.buttons button:hover {
  filter: brightness(1.2);
  transform: scale(1.04);
}

.buttons button:active {
  transform: scale(0.95);
}

.footer {
  color: #94a3b8;
  text-align: center;
  margin-top: 20px;
  font-size: 13px;
}

@media (max-width: 400px) {
  .calculator {
    padding: 18px;
  }

  .buttons {
    gap: 8px;
  }

  .buttons button {
    height: 55px;
  }

  .equal {
    height: 118px !important;
  }
}

```

<h1>src/App.jsx</h1>

```

import React from "react";
import Calculator from "./Calculator";

function App() {
  return (
    <div>
      <Calculator />
    </div>
  );
}

export default App;

```

<h1>src/index.css</h1>

```

body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
}

```


## OUTPUT
![alt text](<Screenshot 2026-11-27 152054.png>)

## RESULT
The program for developing a simple calculator in React.js is executed successfully.
