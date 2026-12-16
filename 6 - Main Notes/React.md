
2026-12-16  10:43 am

Tags: [[The Odin Project]], [[Coding]], [[JavaScript]]

---

React is one of the most powerful, widely used JavaScript libraries.
- Components are reusable.
- It’s well-supported due to its popularity and large community.
- It’s not opinionated, which means it won’t force you to follow any specific design patterns, project organizational structure, or logic. It’s all up to you.
- There’s a smaller learning curve, especially if you already have a good grasp of JavaScript, HTML, and CSS from our previous lessons.

## Creating a react app

```bash
npm create vite@latest . -- --template react
```

## Components

```jsx
function Greeting() {
  return <h1>"I swear by my pretty floral bonnet, I will end you."</h1>;
}

export default Greeting;
```

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
import Greeting from "./Greeting.jsx";
import "./index.css";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <Greeting />
  </StrictMode>,
);
```

Remember that `<Greeting />` should be capitalized! `<greeting />` would be interpreted as a normal HTML element with no special meaning, instead of a new React component.

## JSX Syntax
Useful converter - [HTML to JSX](https://transform.tools/html-to-jsx)

Correct:
```jsx
function App() {
  return (
  <div className="container">
    <svg>
      <circle cx="25" cy="75" r="20" stroke="green" strokeWidth="2" />
    </svg>
  </div>
  );
}
```

Incorrect:
```jsx
function App() {
  return (
    <div class="container">
      <svg>
        <circle cx="25" cy="75" r="20" stroke="green" stroke-width="2" />
      </svg>
    </div>
  );
}
```

## JS variables inside JSX

```jsx
const baseUrl = 'https://react.dev/images/docs/scientists/';
const person = {
  name: 'Gregorio Y. Zara',
  imageId: '7vQD0fP',
  imageSize: 's',
  theme: {
    backgroundColor: 'black',
    color: 'pink'
  }
};

export default function TodoList() {
  return (
    <div style={person.theme}>
      <h1>{person.name}'s Todos</h1>
      <img
        className="avatar"
        src={baseUrl + person.imageId + person.imageSize + '.jpg'}
        alt={person.name}
      />
      <ul>
        <li>Improve the videophone</li>
        <li>Prepare aeronautics lectures</li>
        <li>Work on the alcohol-fuelled engine</li>
      </ul>
    </div>
  );
}
```

