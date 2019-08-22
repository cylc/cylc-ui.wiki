A tree component to display hierarchical data.

Displays several [`TreeItem`](https://github.com/cylc/cylc-ui/wiki/TreeItem-Component) entries recursively. _This recursion approach was based on the [FreeCodeCamp Tree Browser](https://www.youtube.com/watch?v=C1U-KuLmtbs) implementation_.

It keeps three cache collections ([`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)s), one for the `TreeItem` entries, one for the entries that are expanded, and one for the entries that are active.

The cache collections are used to avoid having to iterate all the entries for operations such as "Expand All" and "Collapse All", and _were based on the Vuetify `VTreeView` component implementation_.

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Requirements](#requirements)
- [Data](#data)
    - [treeItemCache](#treeitemcache)
    - [activeCache](#activecache)
    - [expandedCache](#expandedcache)
    - [expanded](#expanded)
    - [expandFilter](#expandfilter)
    - [collapseFilter](#collapsefilter)
- [Props](#props)
    - [workflows](#workflows)
    - [hoverable](#hoverable)
    - [hoverable](#hoverable-1)
    - [activable](#activable)
    - [multipleActive](#multipleactive)
    - [minDepth](#mindepth)
- [Slots](#slots)
- [Styles](#styles)
- [Methods](#methods)
    - [expandAll (filter = null)](#expandall-filter--null)
    - [collapseAll (filter = null)](#collapseall-filter--null)
    - [Other methods](#other-methods)
- [Unit tests](#unit-tests)
- [Demo](#demo)
    - [Simple use case](#simple-use-case)
    - [Responsive](#responsive)
    - [Changing the minimum depth](#changing-the-minimum-depth)
    - [Marking entries as active, and using methods to expand and collapse entries](#marking-entries-as-active-and-using-methods-to-expand-and-collapse-entries)
    - [Summary information](#summary-information)

## Requirements

This component utilizes the Cylc `TreeItem` component, as well as Vuetify 1.5 components like `VLayout`, `VFlex`, etc.

<small>[Back to top](#table-of-contents)</small>

## Data

#### `treeItemCache`

Cache of `TreeItem` entries. Updated whenever a `TreeItem` is added to the `Tree` (or recursively added to another `TreeItem`).

<small>[Back to top](#table-of-contents)</small>

#### `activeCache`

Cache of active entries (see prop [`activable`](#activable)). Updated whenever the `active` data property of a `TreeItem` changes.

<small>[Back to top](#table-of-contents)</small>

#### `expandedCache`

Cache of entries that were expanded (i.e. its children are now displayed to the user) (see data (`expanded`)[`expanded`]). Updated whenever the `expanded` prop property of a `TreeItem` changes.

<small>[Back to top](#table-of-contents)</small>

#### `expanded`

Whether the `TreeItem`s added to the `Tree` must be initially expanded (`true`) or collapsed (`false`).

<small>[Back to top](#table-of-contents)</small>

#### `expandFilter`

A `Function` that is used by the method `expandAll`(#expandAll). When it is not `null`, `expandAll` uses this function to filter what entries are expanded or not.

<small>[Back to top](#table-of-contents)</small>

#### `collapseFilter`

A `Function` that is used by the method `collapseAll`(#collapseAll). When it is not `null`, `collapseAll` uses this function to filter what entries are collapsed or not.

<small>[Back to top](#table-of-contents)</small>

## Props

#### `workflows`

The main data structure. It is based on the response of a GraphQL query to retrieve workflows, but with a few modifications to the result.

In order to support recursion in the component, we need a fixed entry with the children nodes. Plus, in order to allow for customization based on the type of the node, it also requires a custom field `__type`.

- type: `Array`
- required: `true`
- example:

```js
[
  {
    __type: 'workflow',
    id: 'user/workflow1',
    name: 'workflow1',
    status: 'running',
    children: [
      {
        __type: 'checkpoint',
        id: '20100101T0000Z',
        name: '20100101T0000Z',
        state: 'failed',
        children: [
          {
            __type: 'task',
            id: 'user/workflow1/20100101T0000Z/foo',
            name: 'foo',
            state: 'failed',
            children: [
              {
                __type: 'job',
                id: 'user/workflow1/20100101T0000Z/foo/01',
                name: '#1',
                startedTime: '2019-08-19T22:44:42Z',
                state: 'failed',
                submitNum: 1
              }
            ]
          }
        ]
      }
    ]
  }
]
```

<small>[Back to top](#table-of-contents)</small>

#### `hoverable`

Whether each entry in the tree should be highlighted or not when the user hovers the mouse over it.

- type: `Boolean`
- default: `false`

<small>[Back to top](#table-of-contents)</small>

#### `hoverable`

Whether each entry in the tree should be highlighted or not when the user hovers the mouse over it.

- type: `Boolean`
- default: `false`

<small>[Back to top](#table-of-contents)</small>

#### `activable`

Whether clicking on the entry in the tree should mark it as active, changing its background color permanently until it is clicked again.

- type: `Boolean`
- default: `false`

<small>[Back to top](#table-of-contents)</small>

#### `multipleActive`

When enabled, users will be able to mark multiple entries in the tree as active, instead of a single one when `activable` is set to `true`.

- type: `Boolean`
- default: `false`

<small>[Back to top](#table-of-contents)</small>

#### minDepth

Defines the minimum depth of items to be included in the rendered tree. The first element in the `workflows` collection has a depth of `0`. Its direct children have depth of `1`, and so on. Entries with depth less than `minDepth` are not displayed, even though its children entries can still be displayed if their depth is greater than `minDepth`.

- type: `Number`
- default: `0`

<small>[Back to top](#table-of-contents)</small>

## Slots

TODO

<small>[Back to top](#table-of-contents)</small>

## Styles

No styles used in this component.

<small>[Back to top](#table-of-contents)</small>

## Methods

These methods are used internally by the component. But can be used externally if necessary. There are multiple ways of accessing methods of a component externally, but one of the simplest is to assign a [`ref`](https://vuejs.org/v2/api/#vm-refs) ID to the component when created. And then simply call the method.

Example.

```
<tree
    ref="treeComponent1"
    :workflows="workflowTree"
    :hoverable="hoverable"
    :activable="activable"
    :multiple-active="multipleActive"
    :min-depth="minDepth"
></tree>
```

And then somewhere in your caller code, you can simply use something similar to `<v-btn small @click="$refs.treeComponent1.expandAll()">Expand All</v-btn>`.

#### `expandAll (filter = null)`

Expands all the entries of the `Tree`. If a `filter` is provided, the filter is applied first, and the [`expandedFilter`](#expandedFilter) is updated. The [`expandedCache`](#expandedCache) is properly updated too.

<small>[Back to top](#table-of-contents)</small>

#### `collapseAll (filter = null)`

Collapses all the entries of the `Tree`. If a `filter` is provided, the filter is applied first, and the [`collapsedFilter`](#collapsedFilter) is updated. The [`expandedCache`](#expandedCache) is properly updated too (we only need to keep one cache, as we have the complete set domain values in [`treeItemCache`](#treeItemCache)).

<small>[Back to top](#table-of-contents)</small>

#### Other methods

The component has other methods such as `onTreeItemExpanded`, `onTreeItemCollapsed`, `onTreeItemCreated`, and `onTreeItemClicked`.

These methods react to events from `TreeItem` entries, and are not supposed to be extended or called directly.

<small>[Back to top](#table-of-contents)</small>

## Unit tests

There are unit tests in the project for basic features such as the prop `minDepth`, and for expanding and collapsing entries.

<small>[Back to top](#table-of-contents)</small>

## Demo

Some of these screen shots/casts have been recorded during development, so they may differ a little.

#### Simple use case

This screen shot displays the `Tree` component rendering test data. Note that the workflow entry is not displayed (i.e. the prop [`minDepth`](#minDepth) was set to `1`).

Also note that cyclepoints use the Cylc `Task` component, but have a certain logic to choose what state represents the whole group (TODO: add link to page explaining logic).

Tasks use the same `Task` component. And jobs use the Cylc `Job` component. Jobs are displayed from the most recent submitted to the oldest. And the host name appears near the job icon (which has a color indicating its state).

![](https://user-images.githubusercontent.com/304786/63307957-7767e200-c344-11e9-8881-0913e879ea29.png)

<small>[Back to top](#table-of-contents)</small>

#### Responsive

What the component looks like when rendered in a browser with mobile viewport.

![](https://user-images.githubusercontent.com/304786/63308221-c4988380-c345-11e9-8ba0-9e5d65d54e7d.png)

<small>[Back to top](#table-of-contents)</small>

#### Changing the minimum depth

When changing the prop `minDepth`, we can prune the tree, showing only children at a certain depth. In this example, jobs have depth equals `3` (workflows are `0`, cyclepoints are `1`, and  tasks are `2`).

![](https://user-images.githubusercontent.com/304786/63308053-da597900-c344-11e9-9787-998026ea7077.png)

<small>[Back to top](#table-of-contents)</small>

#### Marking entries as active, and using methods to expand and collapse entries

In this example we have added a custom view with controls to customize the component (similar to Vuetify's show case sections).

![](https://user-images.githubusercontent.com/304786/63390903-bcebe400-c404-11e9-92a7-268236a9708b.gif)

<small>[Back to top](#table-of-contents)</small>

#### Summary information

When the user collapses a `TreeItem` that represents a *task*, the user is presented with the summary of the task jobs. As the jobs are now hidden (were collapsed), we show them aligned side-by-side next to the task entry.

![](https://user-images.githubusercontent.com/304786/63309629-81d9aa00-c34b-11e9-967a-d5d44c21222d.gif)

<small>[Back to top](#table-of-contents)</small>
