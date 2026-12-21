# React
## Questions
### React vs React-Native
React 是 UI 的抽象建模语言（跨 Web / Native 的“领域层”），React Native 是把这个模型（component + state + props）映射到移动操作系统原生组件上的执行层。

React： 用 React 模型 → 生成 Web UI（DOM）

React Native：用 React 模型 → 生成 iOS / Android 原生 UI
### R, RN, Expo
```shell
React (2013)
   ↓ UI抽象层; 把 UI 变成函数; 解决 Web UI 的复杂性
React Native (2015)
   ↓ 跨平台 UI runtime; 把 UI 函数搬到手机; 解决 iOS + Android 重复开发问题
Expo (2016+)
   ↓ 开发/构建/运行平台; 把“搬运过程”自动化 + 产品化; 解决 React Native “太难用、太工程化”的问题
```

Expo 编译成 Web 时，是把 React Native 代码通过 react-native-web 转译成 React DOM 能渲染的组件。


# {...x} in JSX is not the same syntax as {...x} in plain JavaScript code (same concept, different grammar slot.)
```JavaScript
      <Greeting {...x}/>
      <Greeting {name: "x"}/>
```

these expressions are not equal. spread syntax in JSX and plain JS live in two different syntactic positions with different rules.

- Plain JavaScript: { ...x } is a primary expression (an object literal). You can assign it, return it, pass it to functions, or nest it anywhere an expression is expected.

- JSX: <Greeting {...x}/> is a JSXSpreadAttribute inside an opening tag. You can't do const y = {...x} inside JSX tags or use it as a standalone expression like return {...x}.


# SSR(Server Side Rendering)
With the advent of single-page applications, an updated approach to server-side scripting was introduced, known as [server-side rendering](https://en.wikipedia.org/wiki/Server-side_scripting#Server-side_rendering). With server-side rendering, static HTML can be sent from the server to the client, and client-side JavaScript then makes the web page dynamic by attaching event handlers to the HTML elements in a process called hydration. 

SSR means React components are rendered into HTML on the server before the response is sent to the browser.

## What is [server-side scripting](https://en.wikipedia.org/wiki/Server-side_scripting#Server-side_rendering)
Server-side scripting is a technique used in web development which involves employing scripts on a web server which produces a response customized for each user's (client's) request to the website.
## What is  [hydration](https://en.wikipedia.org/wiki/Hydration_(web_development))
hydration or rehydration is a technique in which client-side JavaScript converts a web page that is static from the perspective of the web browser, delivered either through static rendering or server-side rendering, into a dynamic web page by attaching event handlers to the HTML elements in the DOM.


In other words:

- SSR: Generate initial HTML.

- Hydration: Attach React's event handlers and client-side behavior to the existing HTML.

- CSR: Subsequent interactions can be handled entirely in the browser.
# Question
### seems like **Hydration** is client side scripting?
Why does hydration need to happen on the client? Because the browser owns the interactive environment.

The server can generate html code or DOM, But the server cannot attach a functioning browser click handler to that HTML.

The browser must execute JavaScript to establish the interaction.

This is why hydration is client-side scripting.

| Feature | CSR | SSR + Hydration |
|---|---|---|
| Initial HTML | Mostly empty shell | Pre-rendered content |
| Initial rendering | Browser | Server |
| React execution | Client | Server and client |
| DOM creation | Client creates DOM | Client reuses existing DOM |
| Event handling | Client | Client |
| Initial content visibility | After JS rendering | Before hydration completes |



# kebab case VS. camel case
While CSS property names are typically written in kebab case, like `font-size`, React's inline styles use camel case, like `fontSize`.

# why does the React need `key`
in practice `.map()` is the most common reason you need key—though the rule is actually about arrays, not `.map()` itself.

# `useState()`
## `setFunction` can accept two different types of arguments
- A direct value (the next state):

```shell
setUser({ name: 'Alice', age: 25 });
```

You pass the exact new value you want to overwrite the state with.

Direct value is simpler when the new state does not depend on the previous state

- An updater function:

```shell
setUser((prevUser) => ({ ...prevUser, age: 26 }));
```

Updater function is safer when the new state does depend on the previous state

## Is React state immutable because of a Virtual DOM constraint?
State immutability in React is mainly a change-detection, scheduling, and concurrency design choice, with the Virtual DOM only benefiting indirectly.

Virtual DOM: Compares trees to minimize real DOM writes; doesn't strictly forbid mutation. immutability does touch rendering.

Immutability: Makes `Object.is` change checks cheap, preserves render snapshots for batching/concurrency, and prevents subtle aliasing bugs.

`Object.is(a, b)` is a built-in JavaScript method that determines whether two values are the same value. It behaves almost identically to strict equality (===), with two edge-case differences—and in React, it is the exact comparison algorithm used for state updates and Hook dependency arrays.

## Why shouldn't you mutate an array in React state directly
- Model1: `Object.is(reference equality)`

Using Object.is (reference equality) explains why mutating an array can silently prevent a re-render, while React's snapshot and concurrency model explains why mutation is unsafe even when a re-render does happen.

- Model2: `Snapshot Integrity & Render Purity`

React's immutable-snapshot + interruptible-render model is cost-effective (in a specific sense).

React's architecture prioritizes responsiveness and correctness under change, it does not have a runtime "mutation detector" that explicitly ignores mutated state.

## What is snapshot in React?
Snapshot is simply the fixed values bound to a single render pass—enforced by JavaScript closures and React's internal Fiber slots.

- Fiber Slot 

A Fiber is an internal object representing one component instance (or DOM node) and its work state. Inside a function component's Fiber, React stores its Hooks as a linked list of nodes (`memoizedState` → `.next` → `.next`), and people often casually call each node/field in that chain a slot

- Snapshot is a conceptual view of the values read during one execution of your component function

There is no single snapshot object containing every state in your component.



## What triggers a Re-Render in React?
React does not continuously watch variables or poll the DOM for changes. Re-renders are event-driven—something must explicitly enqueue work on a Fiber
