# React Calculator

An iOS-style calculator built with React, Vite, and Tailwind CSS.

## Features

- Basic operations: add, subtract, multiply, divide
- Decimal input, sign toggle, and percent
- Operator chaining (press an operator, keep entering numbers)
- Error handling for divide-by-zero and overflow

## Getting started

```bash
npm install
npm run dev
```

Open the local URL Vite prints (usually `http://localhost:5173`).

## Build for production

```bash
npm run build
npm run preview
```

## Project structure

```
react-calculator/
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── Calculator.jsx
    └── index.css
```

## License

MIT
