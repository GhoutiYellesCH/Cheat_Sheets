---
tags:
  - framwork
  - javascript
  - typescript
  - web2
  - webdev
  - frontend
---
# ⚛️ React Cheat Sheet (JS + TS)

---

## 📌 1. Imports & Setup

```jsx
// JS
import React, { useState, useEffect } from "react";

// TS
import React, { useState, useEffect, FC } from "react";
```

---

## 📌 2. Components

```jsx
// Functional Component (JS)
function Hello({ name }) {
  return <h1>Hello {name}</h1>;
}

// Functional Component (TS)
type Props = { name: string };
const Hello: FC<Props> = ({ name }) => <h1>Hello {name}</h1>;
```

---

## 📌 3. useState Hook

```jsx
// JS
const [count, setCount] = useState(0);

// TS
const [count, setCount] = useState<number>(0);
```

---

## 📌 4. useEffect Hook

```jsx
// JS
useEffect(() => {
  console.log("Component mounted");
}, []);

// TS (same, with typing if needed)
useEffect(() => {
  console.log("Mounted");
}, []);
```

---

## 📌 5. Event Handling

```jsx
// JS
<button onClick={() => setCount(count + 1)}>+</button>

// TS
<button onClick={(e: React.MouseEvent<HTMLButtonElement>) => setCount(c => c + 1)}>+</button>
```

---

## 📌 6. Props & Children

```jsx
// JS
function Card({ title, children }) {
  return (
    <div>
      <h2>{title}</h2>
      {children}
    </div>
  );
}

// TS
type CardProps = {
  title: string;
  children?: React.ReactNode;
};
const Card: FC<CardProps> = ({ title, children }) => (
  <div>
    <h2>{title}</h2>
    {children}
  </div>
);
```

---

## 📌 7. Lists & Keys

```jsx
// JS
const items = ["A", "B", "C"];
return (
  <ul>
    {items.map((item, i) => (
      <li key={i}>{item}</li>
    ))}
  </ul>
);

// TS
const items: string[] = ["A", "B", "C"];
```

---

## 📌 8. Conditional Rendering

```jsx
// JS
{isLoggedIn ? <p>Welcome</p> : <p>Please log in</p>}

// TS
{user && <p>Hello {user.name}</p>}
```

---

## 📌 9. Forms & Inputs

```jsx
// JS
<input value={text} onChange={e => setText(e.target.value)} />

// TS
<input
  value={text}
  onChange={(e: React.ChangeEvent<HTMLInputElement>) =>
    setText(e.target.value)
  }
/>
```

---

## 📌 10. Context API

```jsx
// JS
const ThemeContext = React.createContext("light");
const value = useContext(ThemeContext);

// TS
const ThemeContext = React.createContext<string>("light");
const value = useContext(ThemeContext);
```

---

## 📌 11. useReducer

```jsx
// JS
const [state, dispatch] = useReducer((state, action) => {
  switch (action.type) {
    case "inc": return { count: state.count + 1 };
    default: return state;
  }
}, { count: 0 });

// TS
type Action = { type: "inc" } | { type: "dec" };
type State = { count: number };

const reducer = (state: State, action: Action): State => {
  switch (action.type) {
    case "inc": return { count: state.count + 1 };
    case "dec": return { count: state.count - 1 };
  }
};
const [state, dispatch] = useReducer(reducer, { count: 0 });
```

---

## 📌 12. Custom Hooks

```jsx
// JS
function useToggle(initial = false) {
  const [val, setVal] = useState(initial);
  const toggle = () => setVal(v => !v);
  return [val, toggle];
}

// TS
function useToggle(initial = false): [boolean, () => void] {
  const [val, setVal] = useState(initial);
  const toggle = () => setVal(v => !v);
  return [val, toggle];
}
```

---

## 📌 13. Fetching Data

```jsx
// JS
useEffect(() => {
  fetch("/api/data")
    .then(res => res.json())
    .then(setData);
}, []);

// TS
type User = { id: number; name: string };
const [users, setUsers] = useState<User[]>([]);
useEffect(() => {
  fetch("/api/users")
    .then(res => res.json())
    .then((data: User[]) => setUsers(data));
}, []);
```

---

## 📌 14. Routing (React Router v6)

```jsx
// JS
import { BrowserRouter, Routes, Route } from "react-router-dom";
<BrowserRouter>
  <Routes>
    <Route path="/" element={<Home />} />
    <Route path="/about" element={<About />} />
  </Routes>
</BrowserRouter>

// TS is same (type safety only matters for params)
```

---

## 📌 15. Common Patterns

```jsx
// Fragment
<>
  <p>One</p>
  <p>Two</p>
</>

// Default Props (JS)
Button.defaultProps = { color: "blue" };

// Default Props (TS)
type BtnProps = { color?: string };
const Button: FC<BtnProps> = ({ color = "blue" }) => <button>{color}</button>;
```

---

## 📌 16. TS-Specific Helpers

```tsx
// Union props
type Status = "loading" | "success" | "error";
const StatusBox: FC<{ status: Status }> = ({ status }) => <p>{status}</p>;

// Optional props
type UserProps = { name: string; age?: number };
```

---

⚡ Quick Rules for You (JS → TS in React):

- Always type `useState<T>()` when not obvious.
    
- Use `React.FC<Props>` for props (or directly `(props: Props)` if you prefer).
    
- Events need `React.ChangeEvent<HTMLInputElement>` etc.
    
- Contexts must declare generic `<Type>` at creation.
    

---
