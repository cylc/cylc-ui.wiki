We have only one [custom Vue directive](https://vuejs.org/v2/guide/custom-directive.html) in Cylc UI, the `v-cylc-object` directive to display a context menu with mutations.

It is used in components like [`TreeItem`](https://github.com/cylc/cylc-ui/blob/0d50dbaafeb89491f6c9c6fde648230d4438067a/src/components/cylc/tree/TreeItem.vue#L37) when it creates an instance of `Task` or `Job`.

You must specify an ID, as that is used to create the form and mutations, as in the example below.

```js
<task v-cylc-object="node.node.id"  ... />
```

The directive simply creates a listener that emits an event to show the context menu. The click event that you use when you click a task, job, etc, is created [here](https://github.com/cylc/cylc-ui/blob/0d50dbaafeb89491f6c9c6fde648230d4438067a/src/components/cylc/cylcObject/plugin.js#L49).