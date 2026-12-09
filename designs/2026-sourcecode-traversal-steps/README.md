- Repo: eslint/eslint, eslint/rewrite
- Start Date: 2026-11-19
- RFC PR: https://github.com/eslint/rfcs/pull/156
- Authors: Nicholas C. Zakas

# Replace `SourceCode#traverse()` with `SourceCode#walk()` to reduce allocations

## Summary

This RFC proposes replacing `SourceCode#traverse()` with `SourceCode#walk()` to return a compact
`TraversalSteps` value backed by two parallel arrays, with the intent of deprecating `SourceCode#traverse()`. A `StepsBuilder` in `@eslint/plugin-kit` will provide
an API for creating this representation. The traversal consumer will process
the arrays with an indexed loop, reducing allocations and iterator overhead.


## Motivation

An analysis of ESLint's performance found that `SourceCode#traverse()` creates
many short-lived objects. Each traversal step currently has a step object, and
its `args` array adds another object, so every node visit incurs a cost of at least four
objects, two for each step. These allocations increase garbage
collection work and slow linting.

Using an iterator avoids eagerly returning an array of steps, but iterator
overhead makes it slower in practice, which is why we always return an array.
This RFC proposes a structure that creates only two arrays for the traversal itself 
(in addition to arrays needed for function-call arguments), and allows the consumer
to use a conventional indexed loop.

## Detailed Design

`SourceCode#walk()` will return a `WalkSteps` object with parallel
`targets` and `details` arrays:

```ts
interface WalkSteps<Node> {
    targets: Array<Node|string>;
    details: Array<number | Array<unknown> | undefined>;
}
```

Each index in `targets` and `details` describes one step:

| Step | `targets[i]` | `details[i]` |
| --- | --- | --- |
| Enter a node | The node | `1` |
| Exit a node | The node | `2` |
| Call a traversal function | The function name | Its argument array, or `undefined` when there are no arguments |

For node steps, `1` denotes the enter phase and `2` the exit phase. A call step
is identified by its string target; a node step has a node target. These correspond to how the same information is represented in the current approach. The arrays
must always have the same length, and entries at a given index must describe
the same step.

When measured locally, this approach saved 9-10% of run time vs. the current approach.

### Builder

`@eslint/plugin-kit` will provide a `StepsBuilder` to create the
representation without requiring language implementations to manage its
parallel arrays directly:

```js
const steps = new StepsBuilder();

steps.enter(node);
steps.exit(node);
steps.call("functionName", [arg1, arg2]);

return steps.toWalkSteps();
```

The builder will append the target and its corresponding detail together for
each operation. `enter(node)` and `exit(node)` add the node and its phase.
`call(name, args)` adds the function name and arguments; calls without
arguments can omit `args`.

To make it easier to supports both `SourceCode#traverse()` and `SourceCode#walk()`,
`StepsBuilder` will also support a `toTraverseSteps()` method that will produce
the current format returned from `SourceCode#traverse()`. This makes it easier
for plugins to support both methods (to support older versions of ESLint)
without needing to duplicate logic.

### Consuming steps

[`runRules()` in `Linter`](https://github.com/eslint/eslint/blob/fe57bdc2c384c888f74a5fd3a0c415758848d107/lib/linter/linter.js#L560) will be updated to optionally call `SourceCode#walk()` when available.

[`SourceCodeTraverser#traverseSync()`](https://github.com/eslint/eslint/blob/48207902fccd37450823b8fd07736d84449ec8e7/lib/linter/source-code-traverser.js#L288) will be updated to also accept the new `WalkSteps` format and optionally call `SourceCode#walk()` when steps are not passed in as an argument. It will continue to support both formats even though `SourceCode#traverse()` will be deprecated.

### Parent arguments

Several language plugins (`@eslint/markdown`, `@eslint/css`, `@eslint/shell`, `@eslint/json`) actually pass a parent node as the second argument to each rule listener (`(node, parent)`). This use
case is not supported in this RFC. No rule in these plugins use that second argument; they instead use `sourceCode.getParent(node)`, so making a change does not affect functionality. This will technically be a breaking change for the more mature language plugins but it should be a relatively painless one. Custom rules for these plugins may be relying on the second argument, but a quick analysis of a few plugins showed that `sourceCode.getParent()` is the way people are writing rules.

## Documentation

- Update the `SourceCode#traverse()` API documentation to mark it as deprecated in favor of `SourceCode#walk()`.
- Document `StepsBuilder` in `@eslint/plugin-kit`, including its
  `enter()`, `exit()`, and `call()` methods.
- Update language-plugin and custom-rule guidance to explain that parent nodes
  should be obtained with `sourceCode.getParent(node)`.

## Drawbacks

- ESLint needs to support both `SourceCode#traverse()` and `SourceCode#walk()` to avoid breaking existing language plugins.
- Language implementations and tests must be updated, including those that
  currently pass parent nodes as visit arguments.
- The parallel arrays are less self-describing than individual step objects and
  rely on preserving their alignment.
- Function calls that require arguments still need argument arrays.

## Backwards Compatibility Analysis

This proposal is backwards compatible for ESLint itself. It will continue working with all existing language plugins even if they don't make this change.

This proposal is also backwards compatible for language plugins that use `StepsBuilder` to create the new return value, provided that no existing custom rules are using the second argument of a visit step to access a parent node. This is easily addressed by using the already-prevalent `SourceCode#getParent()` method.

## Alternatives

1. **Keep the iterable of step objects.** This avoids changing the API shape
   but retains iterator overhead and allocations for each step and its argument
   array.
2. **Return an array of step objects.** Iterating an array is straightforward,
   but still allocates an object for every step and an argument array where
   needed.
3. **Use a single flat array.** This could encode targets and details together,
   but would require consumers to decode a less explicit layout. Two parallel
   arrays make the step data and its alignment easier to inspect.
4. **Hae `SourceCode#traverse()` optionally return `WalkSteps`.** We could keep the existing method and let it return the new `WalkSteps` format, but that means all consumers would have to inspect the return value to figure out whether it's the old or new format.

## Open Questions

* Should we ever remove support for `SourceCode#traverse()`?

## Help Needed

None.

## Frequently Asked Questions

None.

## Related Discussions

- [eslint/eslint#21556: Change Request: Update `SourceCode#traverse()` return value](https://github.com/eslint/eslint/issues/21556)
