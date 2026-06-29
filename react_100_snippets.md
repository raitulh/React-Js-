# React JS — 100 Snippets for Learning & Development

A progressive reference: basics → hooks → patterns → data fetching → real-world components.
Every snippet is self-contained and uses modern function components + hooks.

> Tip: read top-to-bottom the first time, then use it as a lookup later.

**Sections**
1. Fundamentals (1–12)
2. useState (13–22)
3. Forms (23–32)
4. useEffect (33–44)
5. Other Hooks (45–58)
6. Component Patterns (59–72)
7. Data Fetching (73–82)
8. Lists & Rendering (83–90)
9. Advanced / Real-World (91–100)

---

## 1. Fundamentals

### 1. Function component
```jsx
function Hello() {
  return <h1>Hello, React</h1>;
}
export default Hello;
```

### 2. JSX expressions
```jsx
function Greeting() {
  const name = "Sayem";
  const hour = new Date().getHours();
  return <p>Hi {name}, it is {hour < 12 ? "morning" : "afternoon"}.</p>;
}
```

### 3. Props
```jsx
function Welcome(props) {
  return <h2>Welcome, {props.user}</h2>;
}
// Usage: <Welcome user="Sayem" />
```

### 4. Destructuring props + defaults
```jsx
function Button({ label = "Click", onClick }) {
  return <button onClick={onClick}>{label}</button>;
}
```

### 5. Children prop
```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}
// Usage: <Card><p>Inside the card</p></Card>
```

### 6. Fragment (no extra DOM node)
```jsx
function List() {
  return (
    <>
      <li>One</li>
      <li>Two</li>
    </>
  );
}
```

### 7. Conditional rendering (ternary)
```jsx
function Status({ online }) {
  return <span>{online ? "🟢 Online" : "🔴 Offline"}</span>;
}
```

### 8. Conditional rendering (&&)
```jsx
function Inbox({ count }) {
  return (
    <div>
      Inbox
      {count > 0 && <span> ({count} unread)</span>}
    </div>
  );
}
```

### 9. Rendering lists with key
```jsx
function Fruits() {
  const fruits = ["apple", "mango", "litchi"];
  return (
    <ul>
      {fruits.map((f) => (
        <li key={f}>{f}</li>
      ))}
    </ul>
  );
}
```

### 10. Inline styles
```jsx
function Badge() {
  const style = { background: "tomato", color: "white", padding: "4px 8px" };
  return <span style={style}>NEW</span>;
}
```

### 11. Dynamic className
```jsx
function Alert({ type }) {
  return <div className={`alert alert-${type}`}>Message</div>;
}
// className strings can also be built with template literals or libs like clsx
```

### 12. Import / export components
```jsx
// Button.jsx
export function Button() { return <button>Go</button>; }
export default Button;

// App.jsx
import Button, { Button as NamedButton } from "./Button";
```

---

## 2. useState

### 13. Basic useState
```jsx
import { useState } from "react";

function NameInput() {
  const [name, setName] = useState("");
  return <input value={name} onChange={(e) => setName(e.target.value)} />;
}
```

### 14. Counter
```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return (
    <button onClick={() => setCount(count + 1)}>Count: {count}</button>
  );
}
```

### 15. Toggle boolean
```jsx
function Toggle() {
  const [on, setOn] = useState(false);
  return <button onClick={() => setOn((o) => !o)}>{on ? "ON" : "OFF"}</button>;
}
```

### 16. Update object state (spread)
```jsx
function Profile() {
  const [user, setUser] = useState({ name: "", age: 0 });
  const updateName = (name) => setUser((u) => ({ ...u, name }));
  return <input onChange={(e) => updateName(e.target.value)} />;
}
```

### 17. Add to array state
```jsx
function TodoAdder() {
  const [todos, setTodos] = useState([]);
  const add = (text) => setTodos((t) => [...t, { id: Date.now(), text }]);
  return <button onClick={() => add("New task")}>Add</button>;
}
```

### 18. Remove from array state
```jsx
const removeItem = (id) =>
  setTodos((t) => t.filter((item) => item.id !== id));
```

### 19. Update one item in array
```jsx
const toggleDone = (id) =>
  setTodos((t) =>
    t.map((item) => (item.id === id ? { ...item, done: !item.done } : item))
  );
```

### 20. Functional updates (use prev)
```jsx
// Safe when next state depends on previous state
setCount((prev) => prev + 1);
// Avoid: setCount(count + 1) inside loops/async
```

### 21. Lazy initial state
```jsx
// Function runs only on first render — good for expensive init
const [data, setData] = useState(() => JSON.parse(localStorage.getItem("d")) || []);
```

### 22. Multiple state variables
```jsx
function Form() {
  const [email, setEmail] = useState("");
  const [pass, setPass] = useState("");
  // Prefer separate states over one big object for unrelated values
  return null;
}
```

---

## 3. Forms

### 23. Controlled input
```jsx
function ControlledInput() {
  const [value, setValue] = useState("");
  return (
    <input value={value} onChange={(e) => setValue(e.target.value)} />
  );
}
```

### 24. Controlled textarea
```jsx
function Comment() {
  const [text, setText] = useState("");
  return <textarea value={text} onChange={(e) => setText(e.target.value)} />;
}
```

### 25. Controlled select
```jsx
function Picker() {
  const [city, setCity] = useState("sylhet");
  return (
    <select value={city} onChange={(e) => setCity(e.target.value)}>
      <option value="sylhet">Sylhet</option>
      <option value="dhaka">Dhaka</option>
    </select>
  );
}
```

### 26. Checkbox
```jsx
function Agree() {
  const [checked, setChecked] = useState(false);
  return (
    <label>
      <input
        type="checkbox"
        checked={checked}
        onChange={(e) => setChecked(e.target.checked)}
      />
      I agree
    </label>
  );
}
```

### 27. Radio buttons
```jsx
function Gender() {
  const [g, setG] = useState("");
  return (
    <>
      {["male", "female"].map((v) => (
        <label key={v}>
          <input
            type="radio"
            value={v}
            checked={g === v}
            onChange={(e) => setG(e.target.value)}
          />
          {v}
        </label>
      ))}
    </>
  );
}
```

### 28. Multiple inputs, one handler
```jsx
function SignUp() {
  const [form, setForm] = useState({ name: "", email: "" });
  const handle = (e) =>
    setForm((f) => ({ ...f, [e.target.name]: e.target.value }));
  return (
    <>
      <input name="name" value={form.name} onChange={handle} />
      <input name="email" value={form.email} onChange={handle} />
    </>
  );
}
```

### 29. Form submit handler
```jsx
function LoginForm() {
  const [email, setEmail] = useState("");
  const onSubmit = (e) => {
    e.preventDefault();
    console.log("Submitting", email);
  };
  return (
    <form onSubmit={onSubmit}>
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
      <button type="submit">Login</button>
    </form>
  );
}
```

### 30. Simple form validation
```jsx
function EmailForm() {
  const [email, setEmail] = useState("");
  const [error, setError] = useState("");
  const onSubmit = (e) => {
    e.preventDefault();
    if (!email.includes("@")) setError("Invalid email");
    else setError("");
  };
  return (
    <form onSubmit={onSubmit}>
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
      {error && <p style={{ color: "red" }}>{error}</p>}
      <button>Go</button>
    </form>
  );
}
```

### 31. Reset form
```jsx
const initial = { name: "", email: "" };
function ResetForm() {
  const [form, setForm] = useState(initial);
  return (
    <button type="button" onClick={() => setForm(initial)}>
      Reset
    </button>
  );
}
```

### 32. Uncontrolled input with ref
```jsx
import { useRef } from "react";

function Search() {
  const inputRef = useRef(null);
  const submit = () => console.log(inputRef.current.value);
  return (
    <>
      <input ref={inputRef} />
      <button onClick={submit}>Search</button>
    </>
  );
}
```

---

## 4. useEffect

### 33. Effect on every render (rarely needed)
```jsx
useEffect(() => {
  console.log("Runs after every render");
});
```

### 34. Effect on mount only
```jsx
useEffect(() => {
  console.log("Runs once after first render");
}, []);
```

### 35. Effect on dependency change
```jsx
useEffect(() => {
  console.log("count changed:", count);
}, [count]);
```

### 36. Cleanup function
```jsx
useEffect(() => {
  console.log("mounted / dep changed");
  return () => console.log("cleanup before next run / unmount");
}, [dep]);
```

### 37. Fetch data on mount
```jsx
function Users() {
  const [users, setUsers] = useState([]);
  useEffect(() => {
    fetch("/api/users")
      .then((r) => r.json())
      .then(setUsers);
  }, []);
  return <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

### 38. Timer with cleanup
```jsx
function Clock() {
  const [time, setTime] = useState(new Date());
  useEffect(() => {
    const id = setInterval(() => setTime(new Date()), 1000);
    return () => clearInterval(id);
  }, []);
  return <p>{time.toLocaleTimeString()}</p>;
}
```

### 39. Event listener with cleanup
```jsx
useEffect(() => {
  const onKey = (e) => console.log(e.key);
  window.addEventListener("keydown", onKey);
  return () => window.removeEventListener("keydown", onKey);
}, []);
```

### 40. Sync state to localStorage
```jsx
function Theme() {
  const [theme, setTheme] = useState("light");
  useEffect(() => {
    localStorage.setItem("theme", theme);
  }, [theme]);
  return <button onClick={() => setTheme("dark")}>Dark</button>;
}
```

### 41. Update document title
```jsx
useEffect(() => {
  document.title = `Inbox (${count})`;
}, [count]);
```

### 42. Debounce a value with effect
```jsx
function useDebounce(value, delay = 500) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}
```

### 43. Track window size
```jsx
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);
  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth);
    window.addEventListener("resize", onResize);
    return () => window.removeEventListener("resize", onResize);
  }, []);
  return width;
}
```

### 44. Cleanup a subscription
```jsx
useEffect(() => {
  const sub = someStore.subscribe(setData);
  return () => sub.unsubscribe();
}, []);
```

---

## 5. Other Hooks

### 45. useRef for DOM access
```jsx
function AutoFocus() {
  const ref = useRef(null);
  useEffect(() => ref.current?.focus(), []);
  return <input ref={ref} />;
}
```

### 46. useRef as mutable value (no re-render)
```jsx
function RenderCount() {
  const renders = useRef(0);
  renders.current += 1; // changing this does NOT trigger re-render
  return <p>Rendered {renders.current} times</p>;
}
```

### 47. useRef to store previous value
```jsx
function usePrevious(value) {
  const ref = useRef();
  useEffect(() => {
    ref.current = value;
  }, [value]);
  return ref.current;
}
```

### 48. useContext to read context
```jsx
import { useContext } from "react";
const ThemeContext = createContext("light");

function ThemedText() {
  const theme = useContext(ThemeContext);
  return <p>Current theme: {theme}</p>;
}
```

### 49. Create context + provider
```jsx
import { createContext, useState } from "react";
export const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  return (
    <AuthContext.Provider value={{ user, setUser }}>
      {children}
    </AuthContext.Provider>
  );
}
```

### 50. useReducer counter
```jsx
import { useReducer } from "react";

function reducer(state, action) {
  switch (action.type) {
    case "inc": return { count: state.count + 1 };
    case "dec": return { count: state.count - 1 };
    default: return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  return (
    <>
      <button onClick={() => dispatch({ type: "dec" })}>-</button>
      {state.count}
      <button onClick={() => dispatch({ type: "inc" })}>+</button>
    </>
  );
}
```

### 51. useReducer for todos
```jsx
function todoReducer(state, action) {
  switch (action.type) {
    case "add":
      return [...state, { id: Date.now(), text: action.text, done: false }];
    case "toggle":
      return state.map((t) =>
        t.id === action.id ? { ...t, done: !t.done } : t
      );
    case "remove":
      return state.filter((t) => t.id !== action.id);
    default:
      return state;
  }
}
// const [todos, dispatch] = useReducer(todoReducer, []);
```

### 52. useMemo for expensive calc
```jsx
import { useMemo } from "react";

function ExpensiveList({ items, query }) {
  const filtered = useMemo(
    () => items.filter((i) => i.includes(query)),
    [items, query]
  );
  return <ul>{filtered.map((i) => <li key={i}>{i}</li>)}</ul>;
}
```

### 53. useCallback for stable function
```jsx
import { useCallback } from "react";

function Parent() {
  const [count, setCount] = useState(0);
  const increment = useCallback(() => setCount((c) => c + 1), []);
  return <Child onClick={increment} />;
}
// useCallback helps when passing functions to memoized children
```

### 54. Custom hook: useToggle
```jsx
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue((v) => !v), []);
  return [value, toggle];
}
// const [open, toggleOpen] = useToggle();
```

### 55. Custom hook: useLocalStorage
```jsx
function useLocalStorage(key, initial) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initial;
  });
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);
  return [value, setValue];
}
```

### 56. Custom hook: useFetch
```jsx
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let active = true;
    setLoading(true);
    fetch(url)
      .then((r) => r.json())
      .then((d) => active && setData(d))
      .catch((e) => active && setError(e))
      .finally(() => active && setLoading(false));
    return () => {
      active = false;
    };
  }, [url]);

  return { data, loading, error };
}
```

### 57. Custom hook: useWindowSize
```jsx
function useWindowSize() {
  const [size, setSize] = useState({ w: window.innerWidth, h: window.innerHeight });
  useEffect(() => {
    const onResize = () =>
      setSize({ w: window.innerWidth, h: window.innerHeight });
    window.addEventListener("resize", onResize);
    return () => window.removeEventListener("resize", onResize);
  }, []);
  return size;
}
```

### 58. useId for accessible IDs
```jsx
import { useId } from "react";

function Field() {
  const id = useId();
  return (
    <>
      <label htmlFor={id}>Name</label>
      <input id={id} />
    </>
  );
}
```

---

## 6. Component Patterns

### 59. Lifting state up
```jsx
function Parent() {
  const [value, setValue] = useState("");
  return (
    <>
      <Input value={value} onChange={setValue} />
      <Display value={value} />
    </>
  );
}
function Input({ value, onChange }) {
  return <input value={value} onChange={(e) => onChange(e.target.value)} />;
}
function Display({ value }) {
  return <p>{value}</p>;
}
```

### 60. Passing callbacks to children
```jsx
function TodoItem({ todo, onDelete }) {
  return (
    <li>
      {todo.text}
      <button onClick={() => onDelete(todo.id)}>x</button>
    </li>
  );
}
```

### 61. Conditional component render
```jsx
function Page({ loggedIn }) {
  return loggedIn ? <Dashboard /> : <Login />;
}
```

### 62. Render props
```jsx
function MouseTracker({ render }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={(e) => setPos({ x: e.clientX, y: e.clientY })}>
      {render(pos)}
    </div>
  );
}
// <MouseTracker render={({ x, y }) => <p>{x}, {y}</p>} />
```

### 63. Higher-order component (HOC)
```jsx
function withLoading(Component) {
  return function Wrapped({ loading, ...props }) {
    if (loading) return <p>Loading...</p>;
    return <Component {...props} />;
  };
}
// const UserListWithLoading = withLoading(UserList);
```

### 64. Compound components
```jsx
function Menu({ children }) {
  return <ul className="menu">{children}</ul>;
}
Menu.Item = function Item({ children }) {
  return <li className="menu-item">{children}</li>;
};
// <Menu><Menu.Item>Home</Menu.Item></Menu>
```

### 65. Controlled vs uncontrolled component
```jsx
// Controlled: parent owns the value
<input value={value} onChange={onChange} />
// Uncontrolled: DOM owns the value, read via ref
<input ref={ref} defaultValue="hi" />
```

### 66. Composition over props drilling
```jsx
function Layout({ sidebar, content }) {
  return (
    <div className="layout">
      <aside>{sidebar}</aside>
      <main>{content}</main>
    </div>
  );
}
// <Layout sidebar={<Nav />} content={<Feed />} />
```

### 67. Slot pattern with named children
```jsx
function Dialog({ header, body, footer }) {
  return (
    <div className="dialog">
      <div className="header">{header}</div>
      <div className="body">{body}</div>
      <div className="footer">{footer}</div>
    </div>
  );
}
```

### 68. Container / presentational split
```jsx
// Container: handles data + logic
function UserListContainer() {
  const { data, loading } = useFetch("/api/users");
  if (loading) return <p>Loading...</p>;
  return <UserList users={data} />;
}
// Presentational: pure UI
function UserList({ users }) {
  return <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

### 69. Portal (render outside parent DOM)
```jsx
import { createPortal } from "react-dom";

function Modal({ children }) {
  return createPortal(
    <div className="overlay">{children}</div>,
    document.body
  );
}
```

### 70. Error boundary (class component)
```jsx
import { Component } from "react";

class ErrorBoundary extends Component {
  state = { hasError: false };
  static getDerivedStateFromError() {
    return { hasError: true };
  }
  componentDidCatch(error, info) {
    console.error(error, info);
  }
  render() {
    if (this.state.hasError) return <p>Something went wrong.</p>;
    return this.props.children;
  }
}
```

### 71. Lazy loading + Suspense
```jsx
import { lazy, Suspense } from "react";
const Chart = lazy(() => import("./Chart"));

function App() {
  return (
    <Suspense fallback={<p>Loading chart...</p>}>
      <Chart />
    </Suspense>
  );
}
```

### 72. forwardRef
```jsx
import { forwardRef } from "react";

const FancyInput = forwardRef(function FancyInput(props, ref) {
  return <input ref={ref} className="fancy" {...props} />;
});
// Now a parent can attach a ref to the inner <input>
```

---

## 7. Data Fetching

### 73. Fetch with async/await in effect
```jsx
useEffect(() => {
  async function load() {
    const res = await fetch("/api/data");
    const json = await res.json();
    setData(json);
  }
  load();
}, []);
```

### 74. Loading / error / success states
```jsx
function DataView({ url }) {
  const { data, loading, error } = useFetch(url);
  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error.message}</p>;
  return <pre>{JSON.stringify(data, null, 2)}</pre>;
}
```

### 75. Fetch with AbortController
```jsx
useEffect(() => {
  const controller = new AbortController();
  fetch(url, { signal: controller.signal })
    .then((r) => r.json())
    .then(setData)
    .catch((e) => {
      if (e.name !== "AbortError") setError(e);
    });
  return () => controller.abort();
}, [url]);
```

### 76. POST request
```jsx
async function createUser(user) {
  const res = await fetch("/api/users", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(user),
  });
  return res.json();
}
```

### 77. Polling
```jsx
useEffect(() => {
  const id = setInterval(async () => {
    const res = await fetch("/api/status");
    setStatus(await res.json());
  }, 5000);
  return () => clearInterval(id);
}, []);
```

### 78. Dependent fetches
```jsx
useEffect(() => {
  if (!userId) return;
  fetch(`/api/users/${userId}/posts`)
    .then((r) => r.json())
    .then(setPosts);
}, [userId]);
```

### 79. Pagination fetch
```jsx
function PagedList() {
  const [page, setPage] = useState(1);
  const { data } = useFetch(`/api/items?page=${page}`);
  return (
    <>
      <ul>{data?.map((i) => <li key={i.id}>{i.name}</li>)}</ul>
      <button onClick={() => setPage((p) => p + 1)}>Next</button>
    </>
  );
}
```

### 80. Search with debounce
```jsx
function SearchBox() {
  const [query, setQuery] = useState("");
  const debounced = useDebounce(query, 400);
  const { data } = useFetch(`/api/search?q=${debounced}`);
  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul>{data?.map((r) => <li key={r.id}>{r.title}</li>)}</ul>
    </>
  );
}
```

### 81. Infinite scroll basics
```jsx
function useInfiniteScroll(callback) {
  useEffect(() => {
    const onScroll = () => {
      const nearBottom =
        window.innerHeight + window.scrollY >=
        document.body.offsetHeight - 200;
      if (nearBottom) callback();
    };
    window.addEventListener("scroll", onScroll);
    return () => window.removeEventListener("scroll", onScroll);
  }, [callback]);
}
```

### 82. Optimistic update
```jsx
async function likePost(id) {
  setPosts((p) =>
    p.map((post) => (post.id === id ? { ...post, liked: true } : post))
  );
  try {
    await fetch(`/api/posts/${id}/like`, { method: "POST" });
  } catch {
    // rollback on failure
    setPosts((p) =>
      p.map((post) => (post.id === id ? { ...post, liked: false } : post))
    );
  }
}
```

---

## 8. Lists & Rendering

### 83. Filtered list
```jsx
const active = items.filter((i) => i.active);
return <ul>{active.map((i) => <li key={i.id}>{i.name}</li>)}</ul>;
```

### 84. Sorted list
```jsx
const sorted = [...items].sort((a, b) => a.name.localeCompare(b.name));
// Always copy before sort — sort mutates the original array
```

### 85. Searchable list
```jsx
function SearchableList({ items }) {
  const [q, setQ] = useState("");
  const filtered = items.filter((i) =>
    i.name.toLowerCase().includes(q.toLowerCase())
  );
  return (
    <>
      <input value={q} onChange={(e) => setQ(e.target.value)} />
      <ul>{filtered.map((i) => <li key={i.id}>{i.name}</li>)}</ul>
    </>
  );
}
```

### 86. Grouped list
```jsx
const grouped = items.reduce((acc, item) => {
  (acc[item.category] ??= []).push(item);
  return acc;
}, {});
// Object.entries(grouped).map(([cat, list]) => ...)
```

### 87. Nested list
```jsx
function Tree({ nodes }) {
  return (
    <ul>
      {nodes.map((node) => (
        <li key={node.id}>
          {node.label}
          {node.children && <Tree nodes={node.children} />}
        </li>
      ))}
    </ul>
  );
}
```

### 88. Empty state handling
```jsx
function List({ items }) {
  if (items.length === 0) return <p>No items yet.</p>;
  return <ul>{items.map((i) => <li key={i.id}>{i.name}</li>)}</ul>;
}
```

### 89. Stable keys (avoid index when list changes)
```jsx
// Good — stable id
{items.map((i) => <li key={i.id}>{i.name}</li>)}
// Risky — index keys break on reorder/insert/delete
{items.map((i, idx) => <li key={idx}>{i.name}</li>)}
```

### 90. Virtualized list (concept)
```jsx
// For huge lists, render only visible rows.
// Use a library like react-window:
import { FixedSizeList } from "react-window";

function BigList({ items }) {
  return (
    <FixedSizeList height={400} itemCount={items.length} itemSize={35} width={300}>
      {({ index, style }) => <div style={style}>{items[index].name}</div>}
    </FixedSizeList>
  );
}
```

---

## 9. Advanced / Real-World

### 91. Theme toggle (dark mode)
```jsx
function ThemeToggle() {
  const [dark, setDark] = useLocalStorage("dark", false);
  useEffect(() => {
    document.documentElement.classList.toggle("dark", dark);
  }, [dark]);
  return <button onClick={() => setDark((d) => !d)}>{dark ? "☀️" : "🌙"}</button>;
}
```

### 92. Modal component
```jsx
function Modal({ open, onClose, children }) {
  if (!open) return null;
  return createPortal(
    <div className="overlay" onClick={onClose}>
      <div className="modal" onClick={(e) => e.stopPropagation()}>
        <button onClick={onClose}>×</button>
        {children}
      </div>
    </div>,
    document.body
  );
}
```

### 93. Tabs component
```jsx
function Tabs({ tabs }) {
  const [active, setActive] = useState(0);
  return (
    <div>
      <div className="tab-bar">
        {tabs.map((t, i) => (
          <button
            key={t.label}
            className={i === active ? "active" : ""}
            onClick={() => setActive(i)}
          >
            {t.label}
          </button>
        ))}
      </div>
      <div className="tab-content">{tabs[active].content}</div>
    </div>
  );
}
```

### 94. Accordion
```jsx
function Accordion({ items }) {
  const [openId, setOpenId] = useState(null);
  return (
    <div>
      {items.map((item) => (
        <div key={item.id}>
          <button onClick={() => setOpenId(openId === item.id ? null : item.id)}>
            {item.title}
          </button>
          {openId === item.id && <div>{item.body}</div>}
        </div>
      ))}
    </div>
  );
}
```

### 95. Dropdown with outside click
```jsx
function Dropdown({ label, children }) {
  const [open, setOpen] = useState(false);
  const ref = useRef(null);
  useEffect(() => {
    const onClick = (e) => {
      if (ref.current && !ref.current.contains(e.target)) setOpen(false);
    };
    document.addEventListener("mousedown", onClick);
    return () => document.removeEventListener("mousedown", onClick);
  }, []);
  return (
    <div ref={ref}>
      <button onClick={() => setOpen((o) => !o)}>{label}</button>
      {open && <div className="menu">{children}</div>}
    </div>
  );
}
```

### 96. Debounced search hook usage
```jsx
function LiveSearch({ onSearch }) {
  const [text, setText] = useState("");
  const debounced = useDebounce(text, 300);
  useEffect(() => {
    if (debounced) onSearch(debounced);
  }, [debounced, onSearch]);
  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
```

### 97. Pagination component
```jsx
function Pagination({ page, totalPages, onChange }) {
  return (
    <div>
      <button disabled={page === 1} onClick={() => onChange(page - 1)}>
        Prev
      </button>
      <span> {page} / {totalPages} </span>
      <button disabled={page === totalPages} onClick={() => onChange(page + 1)}>
        Next
      </button>
    </div>
  );
}
```

### 98. Toast / notification
```jsx
function useToast() {
  const [toasts, setToasts] = useState([]);
  const show = (msg) => {
    const id = Date.now();
    setToasts((t) => [...t, { id, msg }]);
    setTimeout(() => setToasts((t) => t.filter((x) => x.id !== id)), 3000);
  };
  const view = (
    <div className="toasts">
      {toasts.map((t) => (
        <div key={t.id} className="toast">{t.msg}</div>
      ))}
    </div>
  );
  return { show, view };
}
```

### 99. Protected route pattern
```jsx
function ProtectedRoute({ children }) {
  const { user } = useContext(AuthContext);
  if (!user) return <Navigate to="/login" replace />;
  return children;
}
// Usage with react-router:
// <Route path="/dashboard" element={<ProtectedRoute><Dashboard /></ProtectedRoute>} />
```

### 100. Global state with context + reducer (mini Redux)
```jsx
import { createContext, useReducer, useContext } from "react";

const StoreContext = createContext(null);

function reducer(state, action) {
  switch (action.type) {
    case "login": return { ...state, user: action.user };
    case "logout": return { ...state, user: null };
    default: return state;
  }
}

export function StoreProvider({ children }) {
  const [state, dispatch] = useReducer(reducer, { user: null });
  return (
    <StoreContext.Provider value={{ state, dispatch }}>
      {children}
    </StoreContext.Provider>
  );
}

export function useStore() {
  return useContext(StoreContext);
}
// const { state, dispatch } = useStore();
// dispatch({ type: "login", user });
```

---

## Quick Cheats

- **Keys**: stable, unique, never array index for dynamic lists.
- **State updates are async**: use functional form `setX(prev => ...)` when next depends on prev.
- **Don't mutate state**: always create new objects/arrays (`...spread`, `map`, `filter`).
- **Effect deps**: include every value used inside; eslint-plugin-react-hooks enforces this.
- **Cleanup**: any subscription/timer/listener in `useEffect` needs a cleanup return.
- **Derived state**: compute during render, don't store in state unnecessarily.
- **useMemo/useCallback**: optimization tools — add them when you measure a problem, not by default.

Happy building 🚀
