# JavaScript, HTML & CSS Quick Reference

Line-by-line answers to common interview questions, spanning HTML5, CSS fundamentals and advanced techniques, JavaScript fundamentals, async patterns, CSS/LESS/SASS essentials, React, Next.js, and rapid-fire practical snippets.

## JavaScript — Q → A

1. **What is global scope?** → Variables declared outside any function/block are in global scope and accessible anywhere.

   ```javascript
   let globalVar = 1;
   function test() {
     console.log(globalVar);
   }
   test(); // 1
   ```

2. **What is function scope?** → Variables declared with `var` or inside a function are scoped to that function.

   ```javascript
   function test() {
     var x = 1;
   }
   console.log(x); // ReferenceError: x is not defined
   ```

3. **What is block scope?** → `let` and `const` are scoped to the nearest `{}` block.

   ```javascript
   if (true) {
     let x = 1;
   }
   console.log(x); // ReferenceError: x is not defined
   ```

4. **Difference between `var`, `let`, `const`?** → `var` = function-scoped, hoisted (initialized `undefined`); `let`/`const` = block-scoped, hoisted but in TDZ; `const` must be initialized and cannot be reassigned.

   ```javascript
   var a = 1;
   let b = 2;
   const c = 3;
   a = 10;
   b = 20;
   c = 30; // TypeError: Assignment to constant variable
   ```

5. **What is the scope chain?** → When resolving an identifier, JS looks in the current scope, then parent scopes up to global.

   ```javascript
   let x = 1;
   function outer() {
     let y = 2;
     function inner() {
       console.log(x, y); // 1, 2 - accesses outer scopes
     }
     inner();
   }
   outer();
   ```

6. **What is a closure?** → A function that retains access to variables from its outer (lexical) scope, even after that outer function has returned.

   ```javascript
   function outer() {
     let count = 0;
     return () => ++count;
   }
   const inc = outer();
   inc(); // 1
   inc(); // 2
   ```

7. **Why do closures cause memory retention?** → Because referenced outer variables cannot be garbage-collected while closures still reference them.
8. **What is hoisting?** → JS moves declarations (not initializations) to the top of their scope during the compile phase.

   ```javascript
   console.log(a); // undefined (not ReferenceError)
   var a = 1;
   ```

9. **Are function declarations hoisted?** → Yes — function declarations are hoisted with their body and can be called before they appear.

   ```javascript
   foo(); // 'bar'
   function foo() {
     console.log('bar');
   }
   ```

10. **Are function expressions hoisted?** → Function expressions assigned to variables are hoisted only as variable declarations (not the function value), resulting in `undefined` if used before assignment.

    ```javascript
    bar(); // TypeError: bar is not a function
    var bar = () => console.log('baz');
    ```

11. **What is the Temporal Dead Zone (TDZ)?** → Period between entering scope and the `let`/`const` variable's initialization where access throws a `ReferenceError`.

    ```javascript
    console.log(x); // ReferenceError: Cannot access 'x' before initialization
    let x = 1;
    ```

12. **What is a callback?** → A function passed as an argument to be executed later (sync or async).

    ```javascript
    [1, 2, 3].map((x) => x * 2); // [2, 4, 6]
    setTimeout(() => console.log('done'), 1000);
    ```

13. **Why use callbacks?** → To run code after some operation completes (e.g., I/O, timers, events).

    ```javascript
    fs.readFile('file.txt', (err, data) => {
      if (err) throw err;
      console.log(data);
    });
    ```

14. **What is callback hell?** → Deeply nested callbacks that are hard to read and maintain; solved by Promises/async-await or modularization.

    ```javascript
    getData((a) => {
      getMoreData(a, (b) => {
        getEvenMore(b, (c) => {
          console.log(c);
        });
      });
    });
    ```

15. **What is a Promise?** → An object representing eventual completion/failure of an async operation, with states: pending → fulfilled/rejected.

    ```javascript
    const p = new Promise((resolve, reject) => {
      setTimeout(() => resolve('done'), 1000);
    });
    ```

16. **How do `.then()`, `.catch()`, `.finally()` work?** → `.then()` handles fulfillment, `.catch()` handles rejection, `.finally()` runs regardless of outcome.

    ```javascript
    Promise.resolve(1)
      .then((v) => v * 2) // 2
      .catch((e) => 0)
      .finally(() => console.log('done'));
    ```

17. **What is async/await?** → Syntax sugar over Promises that lets you write asynchronous code in a synchronous style; `await` pauses until the Promise resolves.

    ```javascript
    async function f() {
      const result = await fetch('/api');
      return result.json();
    }
    ```

18. **How to convert a callback to a Promise?** → Wrap the async work in `new Promise((resolve, reject) => { ... })` and call resolve/reject instead of the callback.

    ```javascript
    const readFile = (path) =>
      new Promise((res, rej) => fs.readFile(path, (err, data) => (err ? rej(err) : res(data))));
    ```

19. **What is `Promise.all()`?** → Waits for all promises to fulfill; rejects on first rejection.

    ```javascript
    Promise.all([p1, p2, p3]).then(([a, b, c]) => console.log(a, b, c));
    ```

20. **What is `Promise.race()`?** → Resolves/rejects as soon as the first promise settles.

    ```javascript
    Promise.race([slowPromise, fastPromise]).then((first) => console.log(first)); // fastPromise wins
    ```

21. **What is `Promise.any()`?** → Resolves with the first fulfilled promise; rejects only if all reject.

    ```javascript
    Promise.any([p1, p2]).then((first) => first); // returns first success, or AggregateError if all fail
    ```

22. **What is `Promise.allSettled()`?** → Waits until all settle and returns their outcomes (fulfilled/rejected) without throwing.

    ```javascript
    Promise.allSettled([p1, p2]).then((results) => results.forEach((r) => console.log(r.status)));
    ```

23. **What are microtasks and macrotasks?** → Microtasks (e.g., Promise callbacks, `queueMicrotask`) run before the next rendering and before macrotasks (e.g., `setTimeout`, I/O).
24. **Why does `Promise.then()` run before `setTimeout()`?** → Because Promise callbacks are queued as microtasks which run before macrotasks like `setTimeout`.
25. **What is the Event Loop?** → The runtime loop that picks tasks from queues, runs them, updates rendering, and repeats—coordinating JS concurrency.
26. **What is `this` in JS?** → Determined by call-site: object method → object, plain function → global/`undefined` (strict), constructor (`new`) → new instance, arrow function → lexical `this`.

    ```javascript
    const obj = {
      name: 'test',
      fn() {
        return this.name;
      },
    };
    obj.fn(); // 'test'
    ```

27. **Difference between `call`, `apply`, `bind`?** → `call(thisArg, ...args)` and `apply(thisArg, argsArray)` invoke immediately with `this`; `bind(thisArg, ...args)` returns a new function with `this` permanently set.

    ```javascript
    fn.call(obj, 1, 2);
    fn.apply(obj, [1, 2]);
    const bound = fn.bind(obj);
    bound();
    ```

28. **What is prototype and prototype chain?** → Objects have an internal `[[Prototype]]` linking to another object; property lookups traverse that chain until found or `null`.

    ```javascript
    function Parent() {}
    Parent.prototype.value = 1;
    const child = new Parent();
    child.value; // 1 (via prototype)
    ```

29. **What is `Object.create()` used for?** → To create a new object with a specified prototype object and optional properties.

    ```javascript
    const parent = { x: 1 };
    const child = Object.create(parent);
    child.x; // 1
    ```

30. **Explain currying.** → Transforming `f(a, b)` into `f(a)(b)` so functions can be partially applied.

    ```javascript
    const add = (a) => (b) => a + b;
    add(1)(2); // 3
    const addOne = add(1);
    addOne(2); // 3
    ```

31. **What is memoization?** → Caching function results for given inputs to avoid recomputation.

    ```javascript
    const memo = (fn) => {
      const cache = {};
      return (x) => (cache[x] ??= fn(x));
    };
    ```

32. **What are pure functions?** → Functions that always return the same output for the same inputs and have no side effects.

    ```javascript
    // Pure
    const pure = (a, b) => a + b;

    // Impure
    let x = 0;
    const impure = (a) => {
      x++;
      return a + x;
    };
    ```

33. **What is immutability and why use it?** → Keeping data structures unchanged and returning new copies helps avoid unintended side effects and simplifies reasoning.
34. **`==` vs `===`?** → `==` coerces types before comparison; `===` compares value and type strictly (no coercion).

    ```javascript
    '1' == 1; // true
    '1' === 1; // false
    ```

35. **`null` vs `undefined`?** → `undefined` = variable declared but not assigned (or missing property), `null` = explicit intentional absence of value.

    ```javascript
    let x;
    console.log(x); // undefined
    let y = null;
    console.log(y); // null
    ```

36. **What causes memory leaks in JS?** → Forgotten timers/intervals, dangling DOM references, large caches, closures that retain large objects.

    ```javascript
    // Memory leak: never cleared
    setInterval(() => {}, 1000);

    // Memory leak: DOM reference retained
    const el = document.getElementById('old');
    el = null; // DOM reference still in memory
    ```

37. **How to handle async errors with async/await?** → Use `try/catch` around `await` or attach `.catch()` to the Promise to avoid unhandled rejections.

    ```javascript
    // Using try/catch
    try {
      await asyncFn();
    } catch (e) {
      console.error(e);
    }

    // Using .catch()
    asyncFn().catch((e) => console.error(e));
    ```

38. **What is event delegation?** → Attach a single event listener to a parent and use event bubbling to handle events for many child elements efficiently.

    ```javascript
    document.querySelector('#parent').addEventListener('click', (e) => {
      if (e.target.matches('.child')) {
        handleClick(e.target);
      }
    });
    ```

39. **What is debouncing?** → Group rapid events and only run the function after the events stop for a specified delay.

    ```javascript
    const debounce = (fn, delay) => {
      let id;
      return (...args) => {
        clearTimeout(id);
        id = setTimeout(() => fn(...args), delay);
      };
    };
    ```

40. **What is throttling?** → Ensure a function runs at most once in a specified period regardless of how often it's triggered.

    ```javascript
    const throttle = (fn, limit) => {
      let inThrottle;
      return (...args) => {
        if (!inThrottle) {
          fn(...args);
          inThrottle = true;
          setTimeout(() => (inThrottle = false), limit);
        }
      };
    };
    ```

41. **Explain `setTimeout(fn, 0)` behavior.** → Schedules `fn` as a macrotask to run after current call stack and microtasks complete; not immediate.
42. **How to deep clone objects?** → Use `structuredClone` (modern), `JSON.parse(JSON.stringify(obj))` (limitations), or library/recursive custom functions for functions/circular refs.

    ```javascript
    const clone1 = structuredClone(obj);
    const clone2 = JSON.parse(JSON.stringify(obj)); // loses functions
    ```

43. **What is CORS?** → Browser security that restricts cross-origin HTTP requests unless server provides appropriate headers.

    ```javascript
    // Server must send:
    // Access-Control-Allow-Origin: *
    // or specific domain header
    ```

44. **What is event bubbling vs capturing?** → Capturing runs top-down (rare), bubbling runs bottom-up; most listeners default to bubbling phase.

    ```javascript
    // Capturing (top-down)
    el.addEventListener('click', handler, true);

    // Bubbling (default, bottom-up)
    el.addEventListener('click', handler);
    ```

45. **How to prevent default behavior of an event?** → Call `event.preventDefault()` inside the event handler.

```javascript
form.addEventListener('submit', (e) => {
  e.preventDefault();
  // custom logic
});
```

## HTML — Q → A

89. **What is the HTML5 doctype?** → `<!DOCTYPE html>` declares HTML5 document type, enabling modern browser features and standards mode.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Document</title>
  </head>
</html>
```

90. **Difference between `<script>`, `<script async>`, and `<script defer>`?** → `<script>` blocks parsing; `async` downloads in parallel and executes immediately when ready; `defer` downloads in parallel and executes after parsing completes.

```html
<script src="app.js"></script>
<!-- Blocks parsing -->

<script async src="app.js"></script>
<!-- Downloads parallel, executes when ready -->

<script defer src="app.js"></script>
<!-- Downloads parallel, executes after parsing -->
```

91. **What are semantic HTML elements?** → Elements that convey meaning (e.g., `<header>`, `<nav>`, `<article>`, `<section>`, `<footer>`) improving accessibility and SEO.

```html
<header>
  <nav>
    <ul>
      <li><a href="/">Home</a></li>
    </ul>
  </nav>
</header>
<article>
  <section>
    <h1>Title</h1>
    <p>Content</p>
  </section>
</article>
<footer>Footer</footer>
```

92. **What is the difference between `<div>` and `<span>`?** → `<div>` is a block-level element (starts new line), `<span>` is inline (stays on same line).

```html
<div>Block element</div>
<!-- Takes full width, new line -->

<span>Inline element</span>
<!-- Only takes needed width, same line -->
```

93. **What are HTML5 form validation attributes?** → `required`, `pattern`, `min`, `max`, `type="email"`, `type="url"` enable browser-native validation.

```html
<input type="email" required />
<input type="text" pattern="[A-Za-z]{3}" />
<input type="number" min="1" max="100" />
```

94. **What is the `<meta>` viewport tag?** → Controls page dimensions and scaling on mobile devices.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

95. **Difference between `<strong>` and `<b>`?** → `<strong>` indicates importance (semantic), `<b>` is visual bold (presentational); use `<strong>` for accessibility.

```html
<strong>Important text</strong>
<!-- Semantic, screen readers emphasize -->

<b>Bold text</b>
<!-- Visual only, no semantic meaning -->
```

96. **What is the purpose of `<label>` element?** → Associates text with form controls, improving accessibility and enabling clicking label to focus input.

```html
<label for="email">Email:</label>
<input type="email" id="email" name="email" />

<!-- Or nested -->
<label>
  Email:
  <input type="email" name="email" />
</label>
```

97. **What are data attributes?** → Custom attributes prefixed with `data-` store extra information without affecting presentation.

```html
<div data-id="123" data-status="active">Item</div>

<script>
  const el = document.querySelector('div');
  el.dataset.id; // "123"
  el.dataset.status; // "active"
</script>
```

98. **What is the difference between `id` and `class`?** → `id` must be unique (one per page), used for JavaScript/DOM; `class` can repeat, used for styling multiple elements.

```html
<div id="unique-element">Only one</div>
<div class="shared-style">Multiple</div>
<div class="shared-style">Multiple</div>
```

99. **What are HTML5 input types?** → `email`, `url`, `tel`, `date`, `time`, `number`, `range`, `color`, `search` provide native validation and specialized keyboards.

```html
<input type="email" />
<input type="url" />
<input type="tel" />
<input type="date" />
<input type="number" />
<input type="range" min="0" max="100" />
```

100. **What is the `<picture>` element?** → Provides multiple image sources for responsive images, allowing browser to choose based on viewport/media queries.

```html
<picture>
  <source media="(min-width: 800px)" srcset="large.jpg" />
  <source media="(min-width: 400px)" srcset="medium.jpg" />
  <img src="small.jpg" alt="Description" />
</picture>
```

101. **What is the difference between `<ol>` and `<ul>`?** → `<ol>` creates ordered lists (numbered), `<ul>` creates unordered lists (bulleted).

```html
<ol>
  <li>First</li>
  <li>Second</li>
</ol>

<ul>
  <li>Item</li>
  <li>Item</li>
</ul>
```

102. **What is the `<iframe>` element?** → Embeds another HTML document within the current page, often used for videos, maps, or third-party content.

```html
<iframe src="https://example.com" width="800" height="600" title="Embedded content"></iframe>
```

103. **What is the `<canvas>` element?** → Provides a drawing surface for JavaScript-rendered graphics, animations, or games.

```html
<canvas id="myCanvas" width="200" height="100"></canvas>
<script>
  const canvas = document.getElementById('myCanvas');
  const ctx = canvas.getContext('2d');
  ctx.fillStyle = 'red';
  ctx.fillRect(10, 10, 50, 50);
</script>
```

104. **What is the `<svg>` element?** → Scalable Vector Graphics for vector-based graphics that scale without quality loss.

```html
<svg width="100" height="100">
  <circle cx="50" cy="50" r="40" stroke="black" fill="red" />
</svg>
```

105. **What is the purpose of `alt` attribute in images?** → Provides alternative text for screen readers and displays when image fails to load; essential for accessibility.

```html
<img src="photo.jpg" alt="A beautiful sunset over the ocean" />
```

106. **What is the difference between GET and POST methods?** → GET requests data (visible in URL, cacheable, idempotent); POST submits data (body, not cacheable, not idempotent).

```html
<!-- GET -->
<form method="GET" action="/search">
  <input name="q" type="text" />
</form>
<!-- URL: /search?q=term -->

<!-- POST -->
<form method="POST" action="/submit">
  <input name="data" type="text" />
</form>
<!-- Data in request body -->
```

107. **What is the `<figure>` and `<figcaption>` elements?** → `<figure>` groups media with caption; `<figcaption>` provides caption, improving semantics and accessibility.

```html
<figure>
  <img src="chart.jpg" alt="Sales chart" />
  <figcaption>Q1 Sales Performance</figcaption>
</figure>
```

108. **What is the purpose of `lang` attribute?** → Specifies the language of the element content, improving accessibility, SEO, and browser behavior.

```html
<html lang="en">
  <p lang="es">Hola mundo</p>
</html>
```

## CSS (LESS / SASS) — Q → A

46. **What is CSS specificity?** → Specificity order: inline styles > IDs > classes/attributes/pseudo-classes > elements/pseudo-elements; ties resolved by order of appearance.

    ```css
    #id {
    } /* (100) beats */
    .class {
    } /* (10) beats */
    div {
    } /* (1) */
    ```

47. **What is the cascade?** → Conflicting CSS rules are resolved by origin, specificity, and order (later rules override earlier ones with same specificity).

    ```css
    .btn {
      color: red;
    }
    .btn {
      color: blue; /* blue wins (same specificity, later rule) */
    }
    ```

48. **What is Flexbox?** → A 1-dimensional layout model (row or column) useful for distributing space among items in a container.

    ```css
    .container {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    ```

49. **What is Grid?** → A 2-dimensional layout system for rows and columns, enabling complex layouts with explicit grid tracks and areas.

    ```css
    .container {
      display: grid;
      grid-template-columns: 1fr 2fr;
      grid-template-rows: auto;
      gap: 16px;
    }
    ```

50. **Flexbox vs Grid: when to use which?** → Use Flexbox for linear layouts and alignment; Grid for overall page layout or two-dimensional needs.

    ```css
    /* Flexbox for nav bar */
    .nav {
      display: flex;
    }

    /* Grid for page layout with sidebar/header/footer */
    .layout {
      display: grid;
      grid-template-areas: 'header header' 'sidebar main';
    }
    ```

51. **`position: static`?** → Default — normal document flow.
52. **`position: relative`?** → Positioned relative to its normal position; offsets shift it but still reserve original space.
53. **`position: absolute`?** → Removed from flow and positioned relative to nearest positioned ancestor.
54. **`position: fixed`?** → Fixed relative to viewport; stays during scroll.
55. **`position: sticky`?** → Acts like relative until a threshold, then becomes fixed within its scrolling container.
56. **`display: none` vs `visibility: hidden`?** → `display: none` removes element from layout and rendering; `visibility: hidden` hides it but preserves layout space.

    ```css
    .hidden {
      display: none; /* no space */
    }
    .invisible {
      visibility: hidden; /* keeps space */
    }
    ```

57. **What is reflow vs repaint?** → Reflow (layout) recalculates geometry; repaint only redraws pixels; reflow is more expensive.

    ```css
    /* Triggers reflow */
    .box {
      width: 100px;
    }

    /* Only triggers repaint */
    .box {
      color: red;
    }
    ```

58. **What are CSS custom properties (variables)?** → `--varName: value;` usable with `var(--varName)` and scoped to elements; dynamic and can be updated at runtime.

    ```css
    :root {
      --primary: #3498db;
    }
    .btn {
      background: var(--primary);
    }
    ```

59. **How to center with Flexbox?** → Parent: `display: flex; justify-content: center; align-items: center;`.

    ```css
    .centered {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    ```

60. **What is BEM?** → Block\_\_Element–Modifier naming convention to create predictable, low-specificity CSS.

    ```css
    .card {
    }
    .card__header {
    }
    .card__header--highlighted {
    }
    ```

61. **What are media queries?** → CSS rules that apply conditionally based on viewport/device characteristics (e.g., `@media (max-width: 768px) { ... }`).

    ```css
    @media (max-width: 768px) {
      .sidebar {
        display: none;
      }
    }
    ```

62. **What is critical CSS?** → Minimal CSS needed to render above-the-fold content to speed up first paint.

```html
<head>
  <style>
    /* Inline critical styles */
    .header {
      display: flex;
    }
  </style>
  <!-- Load rest asynchronously -->
  <link rel="preload" href="styles.css" as="style" />
</head>
```

63. **What is the box model?** → Every element is a box with content, padding, border, and margin. `box-sizing: border-box` includes padding and border in width/height.

```css
/* Default (content-box) */
.box {
  width: 200px;
  padding: 20px;
  /* Total width: 240px */
}

/* border-box */
.box {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  /* Total width: 200px */
}
```

64. **What are CSS selectors?** → Patterns to target elements: element, class (`.`), id (`#`), attribute (`[attr]`), descendant, child (`>`), adjacent (`+`), sibling (`~`).

```css
div {
} /* Element */
.class {
} /* Class */
#id {
} /* ID */
[type='text'] {
} /* Attribute */
div p {
} /* Descendant */
div > p {
} /* Child */
h1 + p {
} /* Adjacent sibling */
h1 ~ p {
} /* General sibling */
```

65. **What are pseudo-classes vs pseudo-elements?** → Pseudo-classes (`:hover`, `:focus`, `:first-child`) target element states; pseudo-elements (`::before`, `::after`, `::first-line`) create virtual elements.

```css
/* Pseudo-class */
a:hover {
  color: red;
}
li:first-child {
  font-weight: bold;
}

/* Pseudo-element */
p::before {
  content: '→ ';
}
p::first-line {
  font-size: 1.2em;
}
```

66. **What is `z-index`?** → Controls stacking order of positioned elements; higher values appear on top; only works with `position` other than `static`.

```css
.layer1 {
  position: relative;
  z-index: 1;
}
.layer2 {
  position: relative;
  z-index: 2; /* Appears above layer1 */
}
```

67. **What is `float` and how does it work?** → Removes element from normal flow, allowing text/inline elements to wrap around it; often replaced by Flexbox/Grid.

```css
.sidebar {
  float: left;
  width: 200px;
}
.content {
  margin-left: 220px; /* Clear float */
}
```

68. **What is `clear` property?** → Prevents floated elements from appearing on specified side; `clear: both` clears both sides.

```css
.footer {
  clear: both; /* No floats on left or right */
}
```

69. **What is CSS inheritance?** → Some properties (color, font-family, font-size) inherit from parent; others (margin, padding, border) don't.

```css
body {
  color: blue; /* Inherited by children */
  padding: 20px; /* Not inherited */
}
```

70. **What is `!important`?** → Overrides all other declarations; avoid overuse as it breaks cascade and makes CSS hard to maintain.

```css
.text {
  color: red !important; /* Overrides other color rules */
}
```

71. **What are CSS units?** → Absolute (`px`, `pt`, `cm`) vs relative (`em`, `rem`, `%`, `vw`, `vh`). `rem` is relative to root, `em` to parent.

```css
.container {
  font-size: 16px; /* Absolute */
}
.text {
  font-size: 1.5rem; /* 24px (relative to root) */
  padding: 2em; /* Relative to parent font-size */
  width: 50%; /* Relative to parent width */
}
```

72. **What is `transform` property?** → Applies 2D/3D transformations (translate, rotate, scale, skew) without affecting document flow.

```css
.box {
  transform: translate(50px, 20px) rotate(45deg) scale(1.2);
}
```

119. **What is `transition`?** → Animates property changes over specified duration, easing function, and delay.

```css
.button {
  background: blue;
  transition: background 0.3s ease-in-out;
}
.button:hover {
  background: red; /* Smooth transition */
}
```

120. **What is `animation`?** → More complex than transitions, uses keyframes for multi-step animations with iteration, direction control.

```css
@keyframes slide {
  from {
    transform: translateX(0);
  }
  to {
    transform: translateX(100px);
  }
}
.element {
  animation: slide 2s infinite;
}
```

121. **What is `overflow` property?** → Controls content that exceeds container: `visible`, `hidden`, `scroll`, `auto`.

```css
.container {
  overflow: hidden; /* Clips content */
}
.scrollable {
  overflow-y: auto; /* Scrollbar if needed */
}
```

122. **What are CSS variables (custom properties)?** → `--name: value` defined in scope, accessed via `var(--name)`; can be updated at runtime.

```css
:root {
  --primary: #3498db;
  --spacing: 16px;
}
.btn {
  background: var(--primary);
  padding: var(--spacing);
}
```

123. **What is `background-size`?** → Controls background image size: `cover` (fills, may crop), `contain` (fits, may show gaps), or specific dimensions.

```css
.hero {
  background-image: url('image.jpg');
  background-size: cover; /* Fills container */
  background-position: center;
}
```

124. **What is `object-fit`?** → Controls how replaced elements (img, video) fit within container: `fill`, `contain`, `cover`, `none`, `scale-down`.

```css
img {
  width: 200px;
  height: 200px;
  object-fit: cover; /* Fills, may crop */
}
```

125. **What is `text-overflow`?** → Controls text that overflows container: `clip` (cuts off), `ellipsis` (shows `...`).

```css
.truncate {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

126. **What is `flex-grow`, `flex-shrink`, `flex-basis`?** → `flex-grow` expands item proportionally; `flex-shrink` contracts when space is tight; `flex-basis` sets initial size.

```css
.item {
  flex: 1 1 200px; /* grow shrink basis */
}
.item-large {
  flex-grow: 2; /* Takes 2x space of flex: 1 items */
}
```

127. **What is `grid-template-areas`?** → Defines named grid areas for easier layout composition.

```css
.layout {
  display: grid;
  grid-template-areas:
    'header header header'
    'sidebar main main'
    'footer footer footer';
}
.header {
  grid-area: header;
}
```

128. **What are CSS filters?** → Apply visual effects: `blur()`, `brightness()`, `contrast()`, `grayscale()`, `sepia()`, `hue-rotate()`.

```css
.image {
  filter: blur(5px) grayscale(50%);
}
```

129. **What is `backface-visibility`?** → Controls whether back face of rotated element is visible; `hidden` prevents flicker in 3D transforms.

```css
.card {
  transform: rotateY(180deg);
  backface-visibility: hidden;
}
```

85. **What is `will-change`?** → Hints browser about properties that will change, enabling optimization; use sparingly to avoid performance costs.

```css
.animated {
  will-change: transform;
}
```

86. **What is `contain` property?** → Isolates element's layout, style, paint, or size computations to improve performance.

```css
.widget {
  contain: layout style paint;
}
```

87. **What is `aspect-ratio`?** → Maintains element's aspect ratio regardless of content or container size.

```css
.video {
  aspect-ratio: 16 / 9;
  width: 100%;
}
```

88. **What is `clamp()` function?** → Sets value between minimum, preferred, and maximum: `clamp(min, preferred, max)`.

```css
.text {
  font-size: clamp(1rem, 2.5vw, 2rem); /* Responsive font */
}
```

88. **What is `@supports` rule?** → Feature queries that apply CSS only if browser supports specified property/value.

```css
@supports (display: grid) {
  .container {
    display: grid;
  }
}
```

## SASS (SCSS) — Q → A

109. **How to declare variables in SASS?** → Use `$name: value;` and use them as `color: $name;`.


    ```scss
    $primary: #3498db;
    .btn {
      background: $primary;
    }
    ```

110. **SASS vs SCSS syntax?** → SCSS is CSS-compatible (uses `{}` and `;`), SASS uses indentation-based syntax—SCSS is more common.


    ```scss
    /* SCSS */
    .class {
      color: red;
    }

    /* SASS */
    .class
      color: red
    ```

111. **What is a mixin in SASS?** → Reusable blocks declared with `@mixin name($args){...}` and included with `@include name(args);`.


    ```scss
    @mixin flex-center {
      display: flex;
      justify-content: center;
    }
    .container {
      @include flex-center;
    }
    ```

112. **What is `@extend`?** → Shares selector rules by making one selector inherit another's properties—can bloat CSS if overused.


    ```scss
    .error {
      color: red;
    }
    .bad-input {
      @extend .error;
      border: 1px solid;
    }
    ```

113. **What are partials in SASS?** → Files prefixed with `_` (e.g., `_vars.scss`) imported via `@use`/`@import` to modularize styles.


    ```scss
    @use 'vars';
    .btn {
      color: vars.$primary;
    }
    ```

114. **What is `@use` vs `@import`?** → `@use` (recommended) loads modules and namespaces them; `@import` is legacy and can duplicate CSS.


    ```scss
    /* Recommended */
    @use 'vars';
    vars.$primary;

    /* Legacy */
    @import 'vars';
    $primary;
    ```

115. **How do nested selectors work?** → You can nest selectors inside others and use `&` to refer to the parent selector (keeps cleaner hierarchy).


    ```scss
    .card {
      padding: 10px;
      &__header {
        font-size: 20px;
      }
      &:hover {
        box-shadow: 0 2px 4px;
      }
    }
    ```

116. **What are SASS functions?** → Built-in and custom functions (e.g., `darken($color, 10%)`) returning computed values for reuse.


    ```scss
    $dark: darken($primary, 20%);

    @function double($n) {
      @return $n * 2;
    }
    ```

117. **How to parameterize mixins?** → `@mixin btn($size: 12px){ padding: $size; }` then `@include btn(16px);`.


    ```scss
    @mixin btn($size: 12px, $color: blue) {
      padding: $size;
      color: $color;
    }
    .btn {
      @include btn(16px, red);
    }
    ```

## LESS — Q → A

118. **How to declare variables in LESS?** → Use `@name: value;` and reference `@name`.


    ```less
    @primary: #3498db;
    .btn {
      background: @primary;
    }
    ```

119. **What are mixins in LESS?** → Like functions that inject properties; can be parametric: `.rounded(@r) { border-radius: @r; }`.


    ```less
    .rounded(5px);

    .btn {
      .rounded(10px);
    }
    ```

120. **What is a parametric mixin?** → A mixin that accepts parameters to customize output (see `.rounded(@r)`).


    ```less
    .shadow(@x: 0, @y: 2px, @blur: 4px) {
      box-shadow: @x @y @blur rgba(0, 0, 0, 0.1);
    }
    ```

121. **How does nesting work in LESS?** → You can nest rules inside selectors; `&` refers to parent, similar to SASS.


    ```less
    .card {
      padding: 10px;
      &__header {
        font-size: 20px;
      }
      &:hover {
        opacity: 0.9;
      }
    }
    ```

122. **How do operations work in LESS?** → LESS evaluates expressions like `width: (100% / 3);` at compile time.


    ```less
    @base: 16px;
    .text {
      font-size: @base * 1.5;
      margin: (@base / 2);
    }
    ```

123. **How does `@import` work in LESS?** → Imports other `.less` files and can be configured to inline, reference, or compile separately.


    ```less
    @import 'vars.less';
    @import (reference) 'mixins.less';
    ```

124. **LESS vs SASS differences?** → Syntax choices (`@` vs `$`), toolchains, and some built-in functions differ; SASS/SCSS is more widely adopted and has `@use`/module system.


    ```less
    /* LESS uses @ */
    @var: value;

    /* SASS uses $ */
    $var: value;
    /* SASS has @use, LESS relies on @import */
    ```

## Practical / Interview-Ready Snippets

125. **Example: var hoisting result?** → `console.log(a); var a = 1;` prints `undefined` because declaration hoisted, initialization stays.


    ```javascript
    console.log(a); // undefined
    var a = 1;
    ```

126. **Example: closure counter?** → `const c = (() => { let n = 0; return () => ++n; })(); c(); // 1` — inner function keeps `n`.


    ```javascript
    const c = (() => {
      let n = 0;
      return () => ++n;
    })();
    c(); // 1
    c(); // 2
    ```

127. **Example: promise → async?** → `async function f(){ return await Promise.resolve(1); }` resolves to `1`.


    ```javascript
    async function f() {
      return await Promise.resolve(1);
    }
    ```

128. **Example: debounce snippet?** → `const d = (fn, t) => { let id; return (...a) => { clearTimeout(id); id = setTimeout(() => fn(...a), t); }; };` debounces calls.


    ```javascript
    const debounce = (fn, delay) => {
      let id;
      return (...args) => {
        clearTimeout(id);
        id = setTimeout(() => fn(...args), delay);
      };
    };
    ```

129. **Example: throttle snippet?** → `const t = (fn, limit) => { let inThrottle = false; return (...a) => { if (!inThrottle) { fn(...a); inThrottle = true; setTimeout(() => (inThrottle = false), limit); } }; };` throttles calls.


    ```javascript
    const throttle = (fn, limit) => {
      let inThrottle = false;
      return (...args) => {
        if (!inThrottle) {
          fn(...args);
          inThrottle = true;
          setTimeout(() => (inThrottle = false), limit);
        }
      };
    };
    ```

130. **Example: prototype lookup?** → `function A(){} A.prototype.x = 1; const o = new A(); o.x === 1` (lookup finds prototype property).


    ```javascript
    function A() {}
    A.prototype.x = 1;
    const o = new A();
    o.x === 1; // lookup finds prototype property
    ```

131. **Example: `Promise.all` usage?** → `const [a, b] = await Promise.all([p1, p2]);` waits both, rejects on any rejection.


    ```javascript
    const [a, b] = await Promise.all([p1, p2]);
    ```

132. **Example: async error handling?** → `try { await doAsync(); } catch (e) { console.error(e); }` catches errors.


    ```javascript
    try {
      await doAsync();
    } catch (e) {
      console.error(e);
    }
    ```

133. **Example: SASS mixin?** → `@mixin card($pad: 10px){ padding: $pad; box-shadow: 0 2px 4px rgba(0,0,0,.1); } .card { @include card(16px); }`.


    ```scss
    @mixin card($pad: 10px) {
      padding: $pad;
      box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    }
    .card {
      @include card(16px);
    }
    ```

134. **Example: LESS variable?** → `@primary: #3498db; .btn { background: @primary; }`.


    ```less
    @primary: #3498db;
    .btn {
      background: @primary;
    }
    ```

135. **Example: center with Flexbox?** → `.wrap { display: flex; align-items: center; justify-content: center; }` centers children both axes.


    ```css
    .wrap {
      display: flex;
      align-items: center;
      justify-content: center;
    }
    ```

136. **Example: Grid two-column?** → `.g { display: grid; grid-template-columns: 1fr 2fr; gap: 16px; }` defines two columns.


    ```css
    .g {
      display: grid;
      grid-template-columns: 1fr 2fr;
      gap: 16px;
    }
    ```

## React — Q → A

137. **What is React's rendering model?** → React builds a virtual DOM tree, diffs it against the previous tree, and reconciles only the minimal set of DOM mutations.

```jsx
// React creates virtual DOM, diffs with previous, updates only changed nodes
function Component() {
  const [count, setCount] = useState(0);
  return <div>{count}</div>;
}
```

138. **What is the difference between React 17 and React 18?** → React 18 adds concurrent rendering features, Suspense improvements, automatic batching, `startTransition`, and the new streaming SSR APIs.

```jsx
// React 17
ReactDOM.render(<App />, root);

// React 18
import { createRoot } from 'react-dom/client';
const root = createRoot(document.getElementById('root'));
root.render(<App />);
```

139. **What are concurrent features?** → Opt-in APIs (`createRoot`, `Suspense`, `startTransition`) that let React interrupt, prioritize, and resume renders to keep the UI responsive.

```jsx
import { startTransition } from 'react';

function App() {
  const [input, setInput] = useState('');
  const [list, setList] = useState([]);

  function handleChange(e) {
    setInput(e.target.value);
    startTransition(() => {
      setList(expensiveFilter(e.target.value));
    });
  }
}
```

140. **What is automatic batching?** → In React 18, state updates inside promises, timeouts, or native event handlers are batched automatically to reduce re-renders.

```jsx
function handleClick() {
  // React 18: batched automatically
  setCount((c) => c + 1);
  setFlag((f) => !f); // Single re-render
}

setTimeout(() => {
  // React 18: also batched
  setCount(1);
  setFlag(true); // Single re-render
}, 1000);
```

141. **What is `useState` vs `useReducer`?** → `useState` is for simple local state, `useReducer` centralizes complex state transitions or when state updates depend on previous state logic.

```jsx
// useState
const [count, setCount] = useState(0);

// useReducer
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    default:
      return state;
  }
}
const [state, dispatch] = useReducer(reducer, { count: 0 });
```

142. **Why is `useEffect` cleanup important?** → It prevents memory leaks by unsubscribing, clearing timers, or aborting fetches when the component re-renders or unmounts.

```jsx
useEffect(() => {
  const subscription = subscribe();
  const timer = setInterval(() => {}, 1000);

  return () => {
    subscription.unsubscribe();
    clearInterval(timer); // Cleanup
  };
}, []);
```

143. **How do you avoid stale closures in hooks?** → Include dependencies in hook arrays, use functional state updates, or refs (`useRef`) to access latest values.

```jsx
// Stale closure
useEffect(() => {
  setTimeout(() => {
    console.log(count); // Stale value
  }, 1000);
}, []);

// Fixed
useEffect(() => {
  setTimeout(() => {
    console.log(count); // Latest value
  }, 1000);
}, [count]);

// Or use ref
const countRef = useRef(count);
countRef.current = count;
```

144. **What is `useMemo` vs `useCallback`?** → `useMemo` memoizes a computed value; `useCallback` memoizes a function identity to avoid triggering child re-renders.

```jsx
// useMemo: memoizes value
const expensiveValue = useMemo(() => computeExpensive(a, b), [a, b]);

// useCallback: memoizes function
const handleClick = useCallback(() => {
  doSomething(a, b);
}, [a, b]);
```

145. **When to use `useLayoutEffect`?** → For sync DOM measurements or imperative mutations that must run before the browser paints; avoid blocking the main thread.

```jsx
useLayoutEffect(() => {
  // Runs synchronously before paint
  const rect = ref.current.getBoundingClientRect();
  setTooltipPosition({ top: rect.top, left: rect.left });
}, []);
```

146. **What is React Server Components (RSC)?** → Components rendered on the server that can fetch data without bundling client-only code, sending serialized payloads to hydrate on the client.

```jsx
// Server Component (default in Next.js App Router)
async function Product({ id }) {
  const product = await fetchProduct(id); // Runs on server
  return <div>{product.name}</div>;
}
```

147. **How do Suspense boundaries work?** → When a child suspends (e.g., awaits data), React shows the nearest fallback UI while keeping parent UI interactive.

```jsx
<Suspense fallback={<Loading />}>
  <Profile />
</Suspense>;

async function Profile() {
  const data = await fetchData(); // Suspends here
  return <div>{data.name}</div>;
}
```

148. **What is `startTransition`?** → Marks a state update as non-urgent so React can keep the UI responsive by yielding to urgent updates first.

```jsx
import { startTransition } from 'react';

function SearchResults() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);

  function handleChange(e) {
    setQuery(e.target.value); // Urgent
    startTransition(() => {
      setResults(computeResults(e.target.value)); // Non-urgent
    });
  }
}
```

149. **Why key props matter in lists?** → Keys help React identify which items changed, preventing incorrect DOM reuse and improving reconciliation performance.

```jsx
{
  items.map((item) => (
    <Item key={item.id} data={item} /> // Use unique, stable key
  ));
}
```

150. **Controlled vs uncontrolled components?** → Controlled components receive value from React state; uncontrolled rely on native DOM state accessed via refs.

```jsx
// Controlled
const [value, setValue] = useState('');
<input value={value} onChange={(e) => setValue(e.target.value)} />;

// Uncontrolled
const ref = useRef();
<input ref={ref} defaultValue='initial' />;
const value = ref.current?.value;
```

151. **What is context and when to use it?** → Context shares data (theme, auth) across component trees without prop drilling; avoid overuse due to re-render costs.

```jsx
const ThemeContext = createContext('light');

function App() {
  return (
    <ThemeContext.Provider value='dark'>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <div>{theme}</div>;
}
```

152. **What problem does `useTransition` solve?** → It lets you show pending UI (`isPending`) while deferring a non-urgent render triggered by `startTransition`.

```jsx
const [isPending, startTransition] = useTransition();

function handleClick() {
  startTransition(() => {
    setTab('comments');
  });
}

return <button disabled={isPending}>{isPending ? 'Loading...' : 'Load Comments'}</button>;
```

153. **How to optimize re-renders?** → Memoize components (`React.memo`), hoist static data, split contexts, and avoid recreating props in render.

```jsx
// Memoize component
const ExpensiveComponent = React.memo(({ data }) => {
  return <div>{data.name}</div>;
});

// Memoize callback
const handleClick = useCallback(() => {}, []);

// Split contexts to avoid unnecessary re-renders
const ThemeContext = createContext();
const AuthContext = createContext();
```

154. **What is `ReactDOM.flushSync`?** → Forces React to flush updates synchronously, useful when you need DOM to reflect state immediately (use sparingly).

```jsx
import { flushSync } from 'react-dom';

flushSync(() => {
  setCount(1);
}); // DOM updated synchronously
```

155. **How does error handling work?** → Class error boundaries (`componentDidCatch`) or `useEffect` with try/catch for async errors; boundaries catch render/lifecycle errors in child subtree.

```jsx
class ErrorBoundary extends React.Component {
  componentDidCatch(error, errorInfo) {
    console.error(error, errorInfo);
  }
  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong.</h1>;
    }
    return this.props.children;
  }
}
```

156. **What is hydration?** → The process where React attaches event listeners and state to server-rendered markup on the client without re-rendering entire DOM.

```jsx
// Server renders HTML
<div id='root'>
  <h1>Hello</h1>
</div>;

// Client hydrates
hydrateRoot(document.getElementById('root'), <App />);
// Attaches event listeners, initializes state
```

## Next.js App Router — Q → A

157. **What is the App Router?** → The file-system router introduced in Next.js 13+ that uses `app/` directory with React Server Components and nested layouts.

```tsx
// app/layout.tsx
export default function RootLayout({ children }) {
  return (
    <html lang='en'>
      <body>{children}</body>
    </html>
  );
}

// app/page.tsx
export default function HomePage() {
  return <h1>Home</h1>;
}
```

158. **How do layouts work?** → `app/layout.tsx` defines root layout; nested `layout.tsx` files wrap route segments, persisting state and UI between sibling routes.

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({ children }) {
  return (
    <div>
      <Sidebar />
      <main>{children}</main>
    </div>
  );
}
```

159. **What is a route segment?** → Each folder under `app/` represents a route segment; special folders (`(group)`, `[param]`, `[[...catchAll]]`) control routing behavior.

```tsx
// app/products/[id]/page.tsx
// Route: /products/123

// app/products/[[...slug]]/page.tsx
// Route: /products OR /products/a OR /products/a/b
```

160. **How does data fetching work?** → Server Components can `await` data directly; use `fetch`, server actions, or `cache()` helpers—by default fetches are cached and deduped.

```tsx
// Server Component (default)
async function ProductPage({ params }) {
  const product = await fetch(`/api/products/${params.id}`);
  return <div>{product.name}</div>;
}
```

161. **How to opt out of caching?** → Pass `{ cache: 'no-store' }`, `{ next: { revalidate: 0 } }`, or use dynamic functions like `cookies()`/`headers()` to mark route as dynamic.

```tsx
// Opt out of caching
const data = await fetch('/api/data', { cache: 'no-store' });

// Or use dynamic functions
import { cookies } from 'next/headers';
cookies(); // Makes route dynamic
```

162. **Difference between Server and Client Components?** → Server Components run on the server, can access secrets, and never ship JS; Client Components include `'use client'` and can use state, effects, and browser APIs.

```tsx
// Server Component (default)
async function ServerComponent() {
  const data = await fetch('https://api.example.com');
  return <div>{data.name}</div>;
}

// Client Component
('use client');
function ClientComponent() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

163. **What are loading UI states?** → A `loading.tsx` file next to a route shows instant skeletons while the segment's data streams in.

```tsx
// app/products/loading.tsx
export default function Loading() {
  return <div>Loading products...</div>;
}
```

164. **How do error boundaries work?** → `error.tsx` inside a segment catches render/data errors for that segment and provides a reset boundary.

```tsx
// app/products/error.tsx
'use client';
export default function Error({ error, reset }) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

165. **What is `route.ts`?** → Defines REST-like handlers (GET, POST, etc.) for an API route colocated under `app/segment/route.ts`.

```tsx
// app/api/users/route.ts
export async function GET(request) {
  const users = await getUsers();
  return Response.json(users);
}

export async function POST(request) {
  const body = await request.json();
  const user = await createUser(body);
  return Response.json(user, { status: 201 });
}
```

166. **How to handle middleware?** → `middleware.ts` at project root runs before requests, useful for auth redirects and header rewrites; works with App Router routes.

```tsx
// middleware.ts
import { NextResponse } from 'next/server';

export function middleware(request) {
  if (request.nextUrl.pathname.startsWith('/admin')) {
    // Check auth
    return NextResponse.redirect(new URL('/login', request.url));
  }
}

export const config = {
  matcher: '/admin/:path*',
};
```

167. **What are server actions?** → Functions declared with `'use server'` that can be called from forms or Client Components to run server-side logic without building API endpoints.

```tsx
// app/actions.ts
'use server';
export async function createPost(formData) {
  const title = formData.get('title');
  await db.post.create({ data: { title } });
}

// app/page.tsx
import { createPost } from './actions';
export default function Page() {
  return (
    <form action={createPost}>
      <input name='title' />
      <button>Submit</button>
    </form>
  );
}
```

168. **How does streaming work?** → App Router streams Server Component payloads, enabling partial rendering via Suspense boundaries for faster TTFB.

```tsx
async function Page() {
  return (
    <>
      <Header />
      <Suspense fallback={<Loading />}>
        <ProductList />
      </Suspense>
    </>
  );
}
```

169. **How to prefetch routes?** → `next/link` prefetches on hover/viewport by default; `prefetch={false}` disables it, `router.prefetch` can be used imperatively.

```tsx
import Link from 'next/link';
import { useRouter } from 'next/navigation';

// Default prefetch
<Link href='/about'>About</Link>;

// Disable prefetch
<Link href='/about' prefetch={false}>
  About
</Link>;

// Imperative
const router = useRouter();
router.prefetch('/about');
```

170. **How do dynamic params work?** → `[slug]` exposes `params.slug` in Server Components and route handlers; `generateStaticParams` pre-builds static paths.

```tsx
// app/products/[id]/page.tsx
export async function generateStaticParams() {
  const products = await getProducts();
  return products.map((product) => ({ id: product.id }));
}

export default async function ProductPage({ params }) {
  const product = await getProduct(params.id);
  return <div>{product.name}</div>;
}
```

171. **What is revalidation?** → `revalidate` option re-renders static data after a set interval (`revalidate: 60`) or via `revalidateTag`/`revalidatePath`.

```tsx
// Time-based revalidation
export const revalidate = 60; // Revalidate every 60 seconds

// On-demand revalidation
import { revalidatePath } from 'next/cache';
revalidatePath('/products');

// Tag-based revalidation
const data = await fetch(url, { next: { tags: ['products'] } });
revalidateTag('products');
```

172. **How to share state between routes?** → Use layouts to persist components (e.g., sidebar) or client-side stores (Zustand, Context) for cross-route state.

```tsx
// app/layout.tsx
'use client';
import { createContext } from 'react';
const ThemeContext = createContext();

export default function Layout({ children }) {
  const [theme, setTheme] = useState('light');
  return <ThemeContext.Provider value={{ theme, setTheme }}>{children}</ThemeContext.Provider>;
}
```

173. **What is `useSelectedLayoutSegment`?** → A client hook that returns the active child segment, useful for nav highlighting inside layouts.

```tsx
'use client';
import { useSelectedLayoutSegment } from 'next/navigation';

function Navigation() {
  const segment = useSelectedLayoutSegment();
  return (
    <nav>
      <Link className={segment === 'about' ? 'active' : ''} href='/about'>
        About
      </Link>
    </nav>
  );
}
```

174. **How do you protect routes?** → Combine middleware for redirects with layout-level auth checks; server components can read cookies/session on the server.

```tsx
// middleware.ts
export function middleware(request) {
  const token = request.cookies.get('token');
  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }
}

// app/dashboard/layout.tsx
import { cookies } from 'next/headers';
export default async function DashboardLayout({ children }) {
  const cookieStore = cookies();
  const token = cookieStore.get('token');
  if (!token) redirect('/login');
  return <div>{children}</div>;
}
```

175. **What about SEO metadata?** → Export `metadata` or `generateMetadata` from page/layout files to programmatically set title, description, and Open Graph tags.

```tsx
// Static metadata
export const metadata = {
  title: 'Product Page',
  description: 'Product details',
  openGraph: {
    title: 'Product',
    description: 'Product details',
  },
};

// Dynamic metadata
export async function generateMetadata({ params }) {
  const product = await getProduct(params.id);
  return {
    title: product.name,
    description: product.description,
  };
}
```

176. **How to migrate from Pages Router?** → Move routes into `app/`, convert data fetching to async components or `generateStaticParams`, replace `getServerSideProps` with Server Components/server actions, and adopt nested layouts.

```tsx
// Pages Router (old)
export async function getServerSideProps() {
  const data = await fetchData();
  return { props: { data } };
}

// App Router (new)
export default async function Page() {
  const data = await fetchData();
  return <div>{data.name}</div>;
}
```

---

Use this cheat sheet to revise quickly before interviews or to refresh foundational concepts during day-to-day development.
