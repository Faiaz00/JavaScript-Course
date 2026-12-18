<div align="center">

# 🟨 JavaScript Fundamentals

**Interactive exercises and mini-projects from learning JavaScript with plain HTML and CSS, without frameworks.**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**[▶ Live demo](https://faiaz00.github.io/JavaScript-Course/)**

</div>

## Contents

| Lesson | Page | Concepts |
| --- | --- | --- |
| 04 | [HTML & CSS Review](lessons/04-html-css-review.html) | CSS classes, styled buttons, inline `onclick` handlers |
| 04 | [Product Buttons](lessons/04-buttons-practice.html) | A product card with Add to cart and Buy now actions |
| 05 | [Variables](lessons/05-variables.html) | `let`, reassignment, increment, arithmetic with variables |
| 05 | [Template Strings](lessons/05-template-strings.html) | `const`, `${}` interpolation, a food receipt with 10% tax |
| 05 | [Cart Quantity](lessons/05-cart-quantity.html) | Page-level state changed by buttons (`+=`, `-=`, reset) |
| 05 | [Calculator](lessons/05-calculator.html) | Building an expression string from button presses and evaluating it |
| 06 | [Booleans](lessons/06-booleans.html) | Comparisons, `==` vs `===`, `typeof`, nested `if`, truthy and falsy values, `NaN` and `undefined`, `||` defaults |
| 06 | [Rock Paper Scissors](lessons/06-rock-paper-scissors.html) | `Math.random()` for the computer's move, conditional game logic |

## Running Locally

No build step and no dependencies:

```bash
git clone https://github.com/Faiaz00/JavaScript-Course.git
cd javascript-course
open index.html        # Windows: start index.html, Linux: xdg-open index.html
```

Most exercises log to the browser console, so open DevTools (`F12`) to see the output.

## Notes

- The calculator uses `eval()` to keep the lesson short. A production calculator should parse the expression instead.
- Rock Paper Scissors repeats its logic in each button on purpose. That is the starting point before refactoring into functions in later lessons.

## Next Steps

- Refactor repeated logic into functions
- Move from inline `onclick` to `addEventListener` and DOM updates instead of `alert`
- Save scores with `localStorage`

## License

Released under the [MIT License](LICENSE).
