# Simple Web Calculator (PHP) 🧮

[![PHP](https://img.shields.io/badge/PHP-7.x%2B-blue.svg)](https://www.php.net/)
[![HTML5](https://img.shields.io/badge/HTML5-Markup-orange.svg)]()
[![CSS3](https://img.shields.io/badge/CSS3-Styling-blue.svg)]()

A straightforward, server-side calculator built using PHP, HTML, and CSS. This project demonstrates basic state management using PHP cookies to handle sequential arithmetic operations.

---

## 🚀 Key Features

- **Basic Arithmetic Operations:** Supports addition (+), subtraction (-), multiplication (*), and division (/).
- **State Management:** Utilizes PHP `setcookie()` to remember the first operand and the operator while the user inputs the second operand.
- **Responsive UI:** Features a sleek, dark-themed user interface styled with pure CSS, including hover effects and rounded buttons.
- **Clear Function:** Includes a "C" button to easily reset the current input and start a new calculation.

---

## 📂 Project Structure

- `simplecalculator.php`: The main script containing the frontend HTML/CSS structure along with the backend PHP logic for processing form submissions and executing calculations.

---

## ⚙️ How to Run

1. **Prerequisites:** You need a local server environment that supports PHP, such as [XAMPP](https://www.apachefriends.org/index.html), [WAMP](https://www.wampserver.com/en/), or [MAMP](https://www.mamp.info/).
2. **Setup:** Place the project folder in your server's root directory (e.g., `htdocs` for XAMPP or `www` for WAMP).
3. **Execution:** Open your web browser and navigate to `http://localhost/Calculator/simplecalculator.php` (adjust the URL depending on your setup).
4. **Usage:** Click the on-screen numbers to input values, select an operator, input the next number, and click `=` to see the result.

---

## 📝 Notes
- Since the logic relies on PHP cookies, ensure your browser has cookies enabled for the calculator to function correctly.
- This is a beginner-friendly project designed to showcase basic HTTP POST handling and cookie management in PHP.
