# Basic Calculator Using Switch Case

## 📌 Project Description
This is a simple JavaScript program that performs basic arithmetic operations on two numbers:
- Addition
- Subtraction
- Multiplication
- Division

The program uses a **switch statement inside a function** to decide which operation to perform.

---

## 🚀 How It Works
- User provides two numbers and an operator.
- The function checks the operator using `switch`.
- Based on the operator, the corresponding calculation is performed.
- Result is returned or displayed.

---

## 💻 JavaScript Code

```javascript
function calculator(a, b, operator) {
    let result;

    switch (operator) {
        case "+":
            result = a + b;
            break;

        case "-":
            result = a - b;
            break;

        case "*":
            result = a * b;
            break;

        case "/":
            result = a / b;
            break;

        default:
            result = "Invalid Operator";
    }

    return result;
}
