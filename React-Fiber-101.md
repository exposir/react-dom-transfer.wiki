# React Fiber 到底是什么

> 本文帮你理解 react-dom-transfer 为什么要操作 Fiber。不需要你有任何 React 源码基础。

## 从最简单的开始

你写了一个 React 组件：

```jsx
function App() {
  return (
    <div className="app">
      <h1>Hello</h1>
      <p>World</p>
    </div>
  );
}
```

React 拿到这段 JSX 后，不会直接生成 DOM。它先在内存里建了一棵树：

```
FiberNode(App)
  └── FiberNode(div.app)
        ├── FiberNode(h1) → stateNode: <h1>Hello</h1>
        └── FiberNode(p)  → stateNode: <p>World</p>
```

**每个组件、每个 DOM 元素，React 都会创建一个 Fiber 节点。** 这棵 Fiber 树就是 React 的"草稿纸"——它在上面算好了要对 DOM 做什么，最后一次性提交到真实 DOM。

## Fiber 节点长什么样

简化版的 Fiber 节点很像一个普通对象：

```javascript
{
  type: 'div',              // 节点类型
  stateNode: HTMLDivElement, // 对应的真实 DOM 元素 ← 关键！
  
  // Fiber 树的链表指针
  child: FiberNode,          // 第一个子节点
  sibling: FiberNode,        // 下一个兄弟节点
  return: FiberNode,         // 父节点
  
  // 双缓冲
  alternate: FiberNode,      // 另一棵树上对应的节点
  
  // 状态相关
  memoizedState: ...,        // Hooks 链表
  memoizedProps: ...,        // 上次渲染的 props
}
```

用图来表示这棵树的链接方式：

```
App
 │ child
 ▼
div ──sibling──► null
 │ child
 ▼
h1 ──sibling──► p ──sibling──► null
```

注意：**Fiber 树不像普通树那样用数组存子节点。** 它用的是链表：`child` 指向第一个子节点，然后子节点之间通过 `sibling` 串联。每个节点通过 `return` 指回父节点。

## stateNode 是什么

`stateNode` 就是 Fiber 节点和真实 DOM 之间的桥梁：

```
Fiber 世界              DOM 世界
──────────              ────────
FiberNode(div)  ─────►  <div class="app">
    stateNode

FiberNode(h1)   ─────►  <h1>Hello</h1>
    stateNode

FiberNode(p)    ─────►  <p>World</p>
    stateNode
```

React 需要更新 DOM 的时候，就是通过 `stateNode` 找到对应的 DOM 元素，然后操作它。

**react-dom-transfer 做的核心操作就是改了这个 `stateNode` 指向。**

## 双缓冲树（alternate）

React 同时维护**两棵** Fiber 树：

- **current 树** — 当前屏幕上显示的
- **workInProgress 树** — 正在计算的下一次渲染

两棵树上对应的节点通过 `alternate` 互相指向：

```
current 树                    workInProgress 树
──────────                    ──────────────────
FiberNode(div) ◄──alternate──► FiberNode(div)
    stateNode ──────────────────► 同一个 <div>
```

渲染完成后，两棵树交换角色。workInProgress 变成 current，旧的 current 变成下一次的 workInProgress。这就是"双缓冲"。

**这就是为什么 react-dom-transfer 要同时修改 `fiber.stateNode` 和 `fiber.alternate.stateNode`** —— 两棵树上的指针都要改，否则下次渲染时旧树上的指针还是错的。

## __reactFiber$ 是怎么来的

React 把 Fiber 信息"反向挂载"在了 DOM 元素上：

```javascript
// React 源码里大概是这样
const randomKey = '__reactFiber$' + Math.random().toString(36).slice(2);
domElement[randomKey] = fiberNode;
```

所以你在任何一个 React 渲染的 DOM 元素上都能找到它：

```javascript
const div = document.querySelector('.app');
const fiberKey = Object.keys(div).find(k => k.startsWith('__reactFiber$'));
const fiber = div[fiberKey];

console.log(fiber.type);       // 'div'
console.log(fiber.stateNode);  // 就是这个 DOM 元素本身
console.log(fiber.child);      // 第一个子 Fiber
console.log(fiber.return);     // 父 Fiber
```

**这不是公开 API。** 属性名里的随机后缀每次 React 初始化都不同。但 `__reactFiber$` 这个前缀从 React 16 到 React 18 一直没变。

## Context 是怎么查找的

React 的 `useContext` 不是全局查找。它是沿着 Fiber 的 `return` 指针**往上走**，找最近的 Provider：

```
VideoPlayer (useContext → 沿 return 向上找)
     │ return
     ▼
ContainerA
     │ return
     ▼
ThemeProvider  ← 找到了！
     │ return
     ▼
App
```

**这就是为什么 react-reparenting（修改 return 指针）会导致 Context 断裂**——你把 VideoPlayer 的 `return` 改成指向 ContainerB，它往上找 Provider 走的是不同的路径了。

**react-dom-transfer 不改 `return` 指针。** 所以 Context 查找路径完全不变。

## 总结

| 概念 | 一句话解释 |
|------|-----------|
| Fiber | React 为每个组件/元素创建的内部管理对象 |
| stateNode | Fiber → 真实 DOM 的引用 |
| child / sibling / return | Fiber 树的链表指针 |
| alternate | 双缓冲树上的对应节点 |
| `__reactFiber$` | React 挂在 DOM 上的反向引用 |

react-dom-transfer **只动 `stateNode`**，不动 `child / sibling / return`。这就是它和其他方案的根本区别。
