<p align="center">
  <h1 align="center">mobx-node</h1>
</p>
<p align="center">
  <i>A fast lightweight alternative to MobX-State-Tree + Y.js two-way binding</i>
</p>

<p align="center">
  <a aria-label="NPM version" href="https://www.npmjs.com/package/mobx-node">
    <img src="https://img.shields.io/npm/v/mobx-node.svg?style=for-the-badge&logo=npm&labelColor=333" />
  </a>
  <a aria-label="License" href="./LICENSE">
    <img src="https://img.shields.io/npm/l/mobx-node.svg?style=for-the-badge&labelColor=333" />
  </a>
  <a aria-label="Types" href="./packages/lib/tsconfig.json">
    <img src="https://img.shields.io/npm/types/mobx-node.svg?style=for-the-badge&logo=typescript&labelColor=333" />
  </a>
  <br />
  <a aria-label="CI" href="https://github.com/xaviergonz/mobx-node/actions/workflows/main.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/xaviergonz/mobx-node/main.yml?branch=master&label=CI&logo=github&style=for-the-badge&labelColor=333" />
  </a>
  <a aria-label="Codecov" href="https://codecov.io/gh/xaviergonz/mobx-node">
    <img src="https://img.shields.io/codecov/c/github/xaviergonz/mobx-node?token=6MLRFUBK8V&label=codecov&logo=codecov&style=for-the-badge&labelColor=333" />
  </a>
</p>

## Introduction

A fast lightweight alternative to `mobx-state-tree` that combines the simplicity of plain data with the power of MobX reactivity. Unlike `mobx-state-tree`, tree nodes in `mobx-node` are always plain data objects with no embedded methods, getters, or setters. Instead, all interactions are managed via external functions—getters and MobX actions like embracing a more functional approach, thus improving performance and memory usage. Your application state remains a simple, observable plain object. Instead of modifying the nodes directly with object methods, you work with pure functions that inspect or update the state, ensuring clarity and reproducibility.

By using `mobx-node`, you get:

- **Lightweight and fast:** Optimized for performance while consuming less memory.
- **Functional accessors:** Interaction is achieved through pure functions, keeping state manipulation decoupled from the data structure.
- **Immutable snapshots:** Effortlessly capture a stable state of your tree at any point.
- **MobX Integration:** Since `mobx-node` uses MobX behind the scenes, it integrates seamlessly with [`mobx`](https://mobx.js.org) and [`mobx-react`](https://github.com/mobxjs/mobx-react).
- **Seamless Y.js bindings:** Two-way binding between `Y.js` state trees and `mobx-node` reactive trees included.

### Installation

> `npm install mobx-node`

> `yarn add mobx-node`

# Quick Start Guide

This guide introduces the basics of using mobx-node to create observable nodes that form a tree structure.

## Nodes

**Nodes are plain observable objects/arrays** that have been enhanced to support tree-traversal, snapshots and other super-powers. To create a node:

```ts
import { node } from 'mobx-node';
  
interface Todo {
  done: boolean
  text: string
}

interface TodoAppState {
  todoList: Todo[]
}

// Create a new node with initial data
const todoAppState = node<TodoAppState>({ todoList: [] });
```

**Nodes compose a tree.**
Add child nodes to parent nodes to build your state tree. Any plain structure (object/array) that gets added to an existing node is automatically transformed into a node as well, and you can use MobX actions to set them:
```ts
import { action } from 'mobx';

const addTodo = action((todoAppState: TodoAppState, todo: Todo) => {
  todoAppState.push(todo)
})
```

**Use `computedProp` to use computed values associated with a node.**
While declaring actions that affect the observable data tree is easy (see for example `addçtodo` in the example above), using computed values might not seem as straightforward. While in "classical" MobX you'd generate the computed values as a getter for the object, that's not a possibility here (since nodes should only contain data). In order to overcome this limitation this library offers a function called `computedProp`, which allows you to declare functional getters, this is, getters that take the object as argument.

In other words, where you would usually have this in "classical" MobX:

```ts
import { observable } from 'mobx';

const myName = observable({
  firstName: "John",
  lastName: "Doe",
  get fullName() {
    return `${this.firstName} ${this.lastName}`
  }
})

const fullName = myName.fullName
```

you can now use this for the observable objects:

```ts
import { computedProp } from 'mobx-node';

type Name = { firstName: string, lastName: string }

const getFullName = computedProp((name: Name) => {
  return `${name.firstName} ${name.lastName}`
})

const fullName = getFullName(myName)
```

**Use `volatileProp` to associate volatile state to nodes.**
Volatile state is state that lives on the node instance as long as it lives, but it is not represented on its snapshots. For example, you might use to represent UI state that should not be persisted anywhere:

```ts
import { volatileProp } from 'mobx-node';

const imageBox = node<Box>({...})

const [isSelected, setIsSelected] = volatileProp<Box, boolean>(() => false);
```

Snapshots of imageBox in this case will include all its data, but not UI selection state.

### Node limits

- Nodes must be kept data-only. Interact with pure functions and actions rather than embedded methods.
- A node that is already part of a tree cannot be reused in another tree or another section of the same tree. To move an object, first remove it from its current location or clone it using the `clone` function.
