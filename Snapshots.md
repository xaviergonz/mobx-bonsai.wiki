The function `getSnapshot` creates a deep, immutable copy of a node in the observable data tree. This snapshot provides a plain JavaScript representation of the state at the time of calling, ensuring that further changes to the observable do not affect the snapshot.

Note that snapshots maintain referential integrity: when you update a primitive in the root node, only the top-level reference is replaced. In contrast, if you update a primitive inside a nested child node, the reference of that child and each of its parent nodes (up to the root) will be updated. This behavior guarantees that changes are accurately tracked at the proper hierarchical level.

Using `getSnapshot` can be useful when you need a consistent view of the state for debugging, logging, or diffing purposes.

Note: `getSnapshot` only works for nodes that are currently part of the data tree. If a node is not part of the data tree the returned snapshot will be `undefined`.

For example, you can capture the current state of your application like this:

```ts
const currentState = getSnapshot(todoAppState);
```

The `currentState` will be a plain JavaScript object containing the data from `todoAppState`, and any changes made afterwards to `todoAppState` will not impact `currentState`.

You can also capture a snapshot of any nested node in your observable tree:

```ts
const firstTodoSnapshot = getSnapshot(todoAppState.todoList[0]);
```

This produces an immutable copy of the todo item.
