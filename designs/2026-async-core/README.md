- Repo: eslint/eslint, eslint/rewrite
- Start Date: 2026-12-09
- RFC PR: https://github.com/eslint/rfcs/pull/159
- Authors: Nicholas C. Zakas

# Asynchronous Rules and Parsers

## Summary

This RFC proposes adding an asynchronous path through ESLint's core so that rules and languages can do asynchronous work. Specifically:

- A rule's `create()` function may return a promise for its visitor object (the object that maps node types and selectors to listener functions).
- A rule's visitor methods (listeners) may return promises.
- A language's `parse()` method may return a promise for its parse result.

To support this, `Linter` gets two new methods, `verifyAsync()` and `verifyAndFixAsync()`, and `RuleTester` gets a new `runAsync()` method. The `ESLint` class, and therefore the CLI, switches to using the asynchronous path for all linting. The existing synchronous methods stay exactly as they are, except that they now throw a helpful error when they encounter something asynchronous instead of silently doing the wrong thing (which is what happens now).

## Motivation

Everything in ESLint's linting loop is currently synchronous: the parser must return its result immediately, `create()` must return its visitor object immediately, and each listener must finish its work before returning. That was a reasonable assumption when ESLint was created, but it's increasingly at odds with the JavaScript ecosystem.

Here are some concrete situations where this causes problems:

- **Loading ES modules from a CommonJS rule.** The original request in [eslint/eslint#15394](https://github.com/eslint/eslint/issues/15394) came from the author of Putout, whose ESLint plugin loads other plugins based on user options. Those plugins can't move to ES modules because a CommonJS rule has no synchronous way to load an ES module that uses top-level `await`. With an asynchronous `create()`, the rule could simply `await import("./plugin.js")`.
- **Rules that need to ask another process or service.** A rule that checks a name against a dictionary service, asks a language server for type information, or reads a file to see if an import target exists all have asynchronous APIs available. Today these rules must either use synchronous APIs (which block the whole process) or use workarounds such as `synckit`, which spin up a worker thread and block on it.
- **Parsers that initialize asynchronously.** Parsers compiled to WebAssembly typically need an asynchronous step (such as `WebAssembly.instantiate()`) before they can parse anything. A language plugin built on such a parser can't be used with ESLint today without blocking workarounds.

The `Language` interface already anticipates this last case: [`ParserService#parseSync()`](https://github.com/eslint/eslint/blob/main/lib/services/parser-service.js) checks whether `parse()` returned a promise and throws `"Unsupported: Language parser returned a promise."` There's just nothing on the other side to support it.

There's also a quieter problem with how ESLint behaves today. If a rule's `create()` is an `async` function, ESLint receives a promise instead of a visitor object. Because a promise has no enumerable keys, ESLint registers no listeners and the rule silently does nothing. If a listener is an `async` function, ESLint calls it, ignores the returned promise, and moves on. Any problem the listener reports after its first `await` arrives after linting is finished and is lost, and any error it throws becomes an unhandled rejection. In both cases the rule author gets no feedback that anything is wrong.

ESLint has already gone through this transition in other areas. Formatters became optionally asynchronous in [v8.4.0](https://eslint.org/blog/2021/12/eslint-v8.4.0-released#new-features-for-custom-formatters), and config loading has been asynchronous since flat config was introduced. Rules and parsers are the remaining pieces.

## Detailed Design

The design has three layers:

1. The internal traversal machinery (`SourceCodeVisitor`, `SourceCodeTraverser`, and `ParserService`) gets asynchronous versions of existing synchronous methods.
2. `Linter` uses those to drive new `verifyAsync()` and `verifyAndFixAsync()` methods.
3. `ESLint` and `RuleTester` use the new `Linter` methods.

A reference implementation is available in [eslint/eslint#21653](https://github.com/eslint/eslint/pull/21653).

### What rule authors write

A rule opts into asynchronous behavior simply by returning a promise from `create()` or from a listener. The easiest way to do that is with `async` functions:

```js
module.exports = {
	meta: {
		/* ... */
	},
	async create(context) {
		const { checkName } = await import("./name-checker.mjs");

		return {
			async Identifier(node) {
				if (!(await checkName(node.name))) {
					context.report({ node, message: "Unexpected name." });
				}
			},
		};
	},
};
```

There's no new metadata or flag. ESLint checks whether each returned value is a *thenable* (an object with a `then()` method) and uses `await` in that case only. Methods that don't return thenables are not `await`ed to avoid unnecessary microtasks (which in turn slows linting down).

### Ordering guarantees

The most important design decision in this RFC is that **asynchronous rules run one step at a time, in exactly the same order as synchronous rules.** ESLint does not run listeners in parallel.

When setting up rules, ESLint calls each rule's `create()` in config order. If a `create()` returns a promise, ESLint waits for it to settle before calling the next rule's `create()`. This means listeners are registered in the same order they would be for synchronous rules, which matters because listeners for the same node are called in registration order.

During traversal, ESLint visits each node and calls the matching listeners one at a time. If a listener returns a promise, ESLint waits for it to settle before calling the next listener or moving to the next node.

The reason for this is consistency. A lot of state changes as ESLint walks the AST: code path analysis emits events in step with the traversal, `SourceCode` tracks things like which variables have been marked as used, and rules themselves often keep state that assumes they see nodes in order. If listeners ran in parallel, a listener that `await`s something would wake up to find the traversal had moved on to a different node. Running one step at a time means that when an asynchronous listener resumes, everything is exactly as it was when it started.

The trade-off is that asynchronous rules don't make linting a single file faster. The goal of this RFC is to make asynchronous rules _possible_, not to parallelize work within a file.

### Linter

[`lib/linter/linter.js`](https://github.com/eslint/eslint/blob/main/lib/linter/linter.js) gets two new public methods:

- `Linter#verifyAsync(code, config, filenameOrOptions)` accepts the same arguments as `verify()` and returns a promise for the same array of messages.
- `Linter#verifyAndFixAsync(code, config, filenameOrOptions)` accepts the same arguments as `verifyAndFix()` and returns a promise for the same fix report.

The existing `verify()` and `verifyAndFix()` remain synchronous and behave as before, with one improvement: when they meet something asynchronous that they can't handle, they throw an error that points to the asynchronous methods. Specifically:

- If the language's `parse()` returns a promise, `verify()` throws `Unsupported: Language parser returned a promise. Use an asynchronous method such as Linter#verifyAsync() instead.`
- If a rule's `create()` returns a promise, `verify()` throws `Error while loading rule '<id>': The create() function returned a promise. Use an asynchronous method such as Linter#verifyAsync() instead.` Previously this rule was silently ignored.

`verify()` does not throw when a listener returns a promise. It continues to ignore the return value of listeners, as it always has. Throwing here would break existing rules that happen to return a value from a listener, and ESLint can't know whether a listener is asynchronous until it's already in the middle of traversal.

Internally, the work is split so the synchronous and asynchronous paths share as much code as possible:

- `createRuleListeners()` accepts an `isAsync` flag. In synchronous mode it throws if `create()` returns a promise; in asynchronous mode it returns the promise, converted to a native promise with `Promise.resolve()` so that any thenable works, and wrapped so that errors still include the rule ID.
- `runRules()` becomes `createRuleVisitor()`, which only sets up rules and returns the visitor and traversal steps; the caller then does the traversal itself. Rule setup goes through the rules synchronously until it finds one whose `create()` returns a promise, and only then switches to an `async` loop for the rest. Fully synchronous rules therefore create no extra promises.
- Preprocessing, planning what to do with each code block, inline config handling, error context, and postprocessing are pulled out into helpers (`preprocessCodeBlocks()`, `planCodeBlock()`, `postprocessMessages()`, `addLintErrorContext()`, `finishLint()`) that both paths call.
- The fix loop in `verifyAndFix()` is turned into a generator, `#fixPasses()`. The generator yields the text to verify for each pass and receives the resulting messages back. `verifyAndFix()` drives it by calling `verify()`. `verifyAndFixAsync()` drives it by awaiting a private `#verifyAsync()` method, which does the same work as `verifyAsync()` but skips the one-verification-at-a-time check described below. That check would otherwise reject every fix pass, because `verifyAndFixAsync()` itself counts as the verification in progress. The fix logic itself is written only once.

### One verification at a time per Linter

A `Linter` instance keeps state about the most recent verification, such as the `SourceCode` object returned by `getSourceCode()`, the results of `getSuppressedMessages()`, and timing stats. With synchronous verification this was never a problem, because one call had to finish before the next could start. With asynchronous verification, a second call could start while the first is still waiting on a promise and overwrite that state.

To prevent this, a `Linter` instance allows only one asynchronous verification at a time. If any `verify*()` method (synchronous or asynchronous) is called while `verifyAsync()` or `verifyAndFixAsync()` is in progress on the same instance, it throws an error (or, for the asynchronous methods, returns a rejected promise):

```
Cannot start a new verification while an asynchronous verification is in progress on the same Linter instance. Wait for the pending verifyAsync() or verifyAndFixAsync() call to complete, or use a separate Linter instance.
```

This check applies only to calls from outside. While `verifyAndFixAsync()` is running, its own fix passes go through the private `#verifyAsync()` method described above, so they aren't rejected, but a call to the public `verifyAsync()` from anywhere else still is.

To lint several files concurrently, use a separate `Linter` instance for each.

### Traversal internals

[`SourceCodeVisitor`](https://github.com/eslint/eslint/blob/main/lib/linter/source-code-visitor.js) (which holds the listeners registered for each selector) gets a `call()` method alongside the existing `callSync()`. It calls each listener in order. As long as listeners return non-thenables, it behaves exactly like `callSync()`. When a listener returns a thenable, `call()` hands off to an `async` helper that awaits it and then calls the remaining listeners one at a time.

[`SourceCodeTraverser`](https://github.com/eslint/eslint/blob/main/lib/linter/source-code-traverser.js) (which walks the traversal steps and decides which selectors match each node) gets an `async traverse()` method alongside `traverseSync()`. It uses the same approach: each step is applied synchronously, and only when a listener returns a promise does it wait before moving to the next step. Errors thrown from asynchronous listeners still get `currentNode` attached so the error message includes the line number, the same as for synchronous listeners.

[`ParserService`](https://github.com/eslint/eslint/blob/main/lib/services/parser-service.js) gets an `async parse()` method alongside `parseSync()`. Both share a new `processParseResult()` helper that turns the parse result into either a `SourceCode` object or a list of parsing errors.

[`lib/linter/timing.js`](https://github.com/eslint/eslint/blob/main/lib/linter/timing.js) gets a `timeAsync()` function. It works like `time()`, but when the timed function returns a promise, it measures until the promise settles. This means the `TIMING` environment variable and the `stats` option report the full time an asynchronous rule takes, not just the time until its first `await`.

### ESLint class

The `verifyText()` function in [`lib/eslint/eslint-helpers.js`](https://github.com/eslint/eslint/blob/main/lib/eslint/eslint-helpers.js) switches from `linter.verifyAndFix()` to `await linter.verifyAndFixAsync()`. Because `ESLint#lintFiles()` and `ESLint#lintText()` both go through this function, asynchronous rules and parsers work from the CLI and from the `ESLint` class without any configuration.

`ESLint#lintFiles()` already reads files concurrently and shares a single `Linter` instance. To respect the one-verification-at-a-time rule above, `verifyText()` now keeps a queue for each `Linter` instance (a `WeakMap` from `Linter` to the most recent pending verification). Each verification waits for the previous one on that linter to settle before starting. If one file fails, its error aborts the shared `AbortController`, and queued verifications check the signal before starting so they fail immediately rather than continuing to lint.

This queue means that, within one thread, files are verified one at a time. Reading files still happens concurrently, but if an asynchronous listener in one file is waiting on I/O, the next file's verification doesn't start until that wait is over. Today this changes nothing in practice: verification is synchronous, so two files could never be verified at the same moment in one thread anyway. It does mean asynchronous rules can't overlap their I/O across files. The `--concurrency` option still lints files in parallel across worker threads, because each thread has its own `Linter`. Giving each file its own `Linter` would let asynchronous I/O overlap across files. This RFC keeps the shared `Linter` to stay close to how the `ESLint` class works today; switching later wouldn't change any public API.

### RuleTester

[`lib/rule-tester/rule-tester.js`](https://github.com/eslint/eslint/blob/main/lib/rule-tester/rule-tester.js) gets a new `RuleTester#runAsync(name, rule, tests)` method. It takes the same arguments as `run()` and defines the same `describe()` and `it()` tests, but each test function returns a promise and uses `Linter#verifyAsync()`. Test cases' `before` and `after` hooks may also return promises.

```js
const { RuleTester } = require("eslint");
const myAsyncRule = require("../../../lib/rules/my-async-rule");

const ruleTester = new RuleTester();

ruleTester.runAsync("my-async-rule", myAsyncRule, {
	valid: ["bar;"],
	invalid: [
		{
			code: "foo;",
			output: "bar;",
			errors: [{ messageId: "unexpectedFoo" }],
		},
	],
});
```

`runAsync()` itself returns a promise. When there's no test framework, `RuleTester` runs the tests immediately, and the promise is fulfilled once all of them pass (or rejected if one fails), so you can `await` it in a test file you run directly with Node.js. When a framework like Mocha is present, the framework runs the tests later and reports the results, so the promise is fulfilled right away.

Because each `RuleTester` instance uses a single `Linter`, test cases from `runAsync()` run one at a time through a queue on the `RuleTester` instance.

As with `Linter`, the assertion logic for valid and invalid test cases is written once as generators (`testValidTemplate()` and `testInvalidTemplate()`). Each generator yields the code and config it needs verified and receives the messages back. `run()` drives them with `verify()` and `runAsync()` drives them with `verifyAsync()`.

`RuleTester#run()` fails a test case with a message pointing to `runAsync()` if the rule's `create()` returns a promise.

### Types

[`lib/types/index.d.ts`](https://github.com/eslint/eslint/blob/main/lib/types/index.d.ts) adds `Linter#verifyAsync()`, `Linter#verifyAndFixAsync()`, and `RuleTester#runAsync()`.

The types for `create()` and `parse()` can't be widened in this repository alone. `Rule.RuleModule` extends `RuleDefinition` from `@eslint/core`, and `Language#parse()` is also defined there. Both need to be updated in [eslint/rewrite](https://github.com/eslint/rewrite) to allow promise return values:

- `RuleDefinition#create()` returns `RuleVisitor | PromiseLike<RuleVisitor>`.
- Rule listener functions return `unknown`.
- `Language#parse()` returns `ParseResult | PromiseLike<ParseResult>`.

`PromiseLike` is used instead of `Promise` because ESLint accepts any thenable, not only native promises, and `PromiseLike` covers both.

The listener return type is `unknown` rather than `void | Promise<void>` because the narrower type would reject listeners that work today. For example, `node => names.push(node.name)` returns a number, and `async node => names.push(node.name)` returns `Promise<number>`; neither fits `void | Promise<void>`. ESLint ignores what a synchronous listener returns and only waits for a thenable, so `unknown` describes the runtime behavior. Keeping the current `void` type would also accept both listeners, but it causes typescript-eslint's [`no-misused-promises`](https://typescript-eslint.io/rules/no-misused-promises/) rule to report every `async` listener, because it flags passing a promise-returning function where a `void` return is expected.

Once `@eslint/core` is updated, `Rule.RuleModule#create()` and the listener types in `Rule.NodeListener` and `Rule.RuleListener` in `lib/types/index.d.ts` get the same changes.

### Out of scope

Processors (`preprocess()` and `postprocess()`) remain synchronous. Nothing in this RFC prevents making them asynchronous later, but there hasn't been demand for it and it would add more surface area to an already large change.

## Documentation

- Add an "Asynchronous Rules" section to the [custom rules guide](https://eslint.org/docs/latest/extend/custom-rules) explaining that `create()` and listeners may return promises, that they run one at a time in order, and which APIs support them. It should also note that `create()` runs once per file, so one-time setup like loading a module should be cached or moved to the top level of an ES module.
- Add `Linter#verifyAsync()`, `Linter#verifyAndFixAsync()`, and `RuleTester#runAsync()` to the [Node.js API reference](https://eslint.org/docs/latest/integrate/nodejs-api), including the one-verification-at-a-time restriction.
- Update the [languages guide](https://eslint.org/docs/latest/extend/languages) to say that `parse()` may return a promise.
- Mention the feature in the release blog post. Because this changes the long-standing assumption that rules are synchronous, a short standalone blog post explaining the motivation and the compatibility story for integrations would also be helpful.

## Drawbacks

**Two code paths to maintain.** Even with the shared helpers and generators, `Linter`, `SourceCodeTraverser`, `SourceCodeVisitor`, `ParserService`, and `RuleTester` all have parallel synchronous and asynchronous methods. Any future change to traversal or verification needs to be made in both places and tested in both.

**Asynchronous rules don't work everywhere.** Many tools call `Linter#verify()` or `rule.create()` directly and expect synchronous results. Examples include `@eslint/compat`'s `fixupRule()`, rule-composing utilities, third-party rule testers (such as the one in typescript-eslint), and editor integrations or online playgrounds built on `Linter`. A plugin author who writes an asynchronous rule may find that it works from the CLI but throws in one of these tools. Each of those tools would need to adopt the asynchronous APIs to support such rules.

**Slightly more overhead in the CLI.** Because the `ESLint` class always uses the asynchronous path, every file goes through at least a few extra promises. Benchmarks on ESLint's performance fixture showed no measurable difference (single-file linting at 1.00×, 95% CI 0.98–1.05; multi-file at 1.02×, 95% CI 0.98–1.05), but it's not literally zero.

**Asynchronous listeners can be slow.** Because listeners run one at a time, a rule that awaits a network request in every `Identifier` listener will make linting very slow. This is a documentation and education problem more than a design problem, but this RFC makes it possible to write such rules.

**Asynchronous I/O doesn't overlap across files in one thread.** Because the `ESLint` class shares one `Linter` and verifies one file at a time, a rule waiting on I/O in one file holds up verification of the next file in the same thread. Only `--concurrency` overlaps that work, by running separate threads.

**A new restriction on `Linter`.** The one-verification-at-a-time rule is new. It only applies when asynchronous methods are in use, but it's one more thing integrators need to know.

## Backwards Compatibility Analysis

For users of `Linter#verify()`, `Linter#verifyAndFix()`, and `RuleTester#run()`, nothing changes for rules and parsers that were already working. The only difference is that a rule whose `create()` returns a promise now causes an error instead of being silently ignored. Since such a rule never reported anything, this surfaces an existing bug rather than breaking working code.

For users of the `ESLint` class and the CLI, there's one observable change: rules with `async` listeners that previously "fired and forgot" will now be waited on. Any problems those listeners report after an `await` were previously lost and will now show up in the results. Any errors they throw were previously unhandled promise rejections and will now fail linting with a normal error message. In both cases ESLint is now doing what the rule author most likely intended, but users may see new lint errors after upgrading.

For language plugins, nothing changes unless they choose to return a promise from `parse()`. A language that does so will only work with ESLint versions that include this change, and only through the asynchronous APIs.

For integrations that use `Linter` directly, nothing changes unless they want to support asynchronous rules and parsers, in which case they can switch to `verifyAsync()` and `verifyAndFixAsync()`.

## Alternatives

**Make `verify()` and `verifyAndFix()` asynchronous.** This would avoid having two code paths, but it would be a major breaking change for every integration that uses `Linter`, and it would force all of them to become asynchronous even if they never use asynchronous rules. Adding new methods lets the ecosystem move over gradually.

**Run listeners in parallel.** Instead of waiting for each listener, ESLint could start all of them and wait for them together, either per node or for the whole file. This could be faster for rules that do I/O, but it would break the guarantee that the AST, scope, and code path information are consistent with the node being visited, and it would make the order of reported problems and the behavior of stateful rules unpredictable.

**Support asynchronous `create()` only.** This is what [eslint/eslint#15394](https://github.com/eslint/eslint/issues/15394) originally asked for, and it would be simpler, since only rule setup would need to change and traversal could stay synchronous. However, many of the motivating use cases (asking a service about a specific node, reading a file referenced by an import) need asynchronous work while visiting nodes, not just during setup.

**Use worker threads to make asynchronous work look synchronous.** Libraries like `synckit` run asynchronous code in a worker and block the main thread with `Atomics.wait()` until it finishes. Rule authors can already do this today. It works, but it's complicated, adds the cost of a worker and message passing, and has to be solved again by every plugin that needs it.

**Allow concurrent verifications on one `Linter`.** Instead of throwing when a second verification starts, `Linter` could move its per-run state out of the instance so verifications don't interfere. This would be friendlier but requires changing what `getSourceCode()`, `getSuppressedMessages()`, and the timing methods mean when multiple verifications are in flight. Throwing for now leaves room to make this change later without breaking anyone.

As for prior art, Stylelint's linting API is asynchronous and its [rules may return promises](https://stylelint.io/developer-guide/plugins#asynchronous-rules). Stylelint starts all rules and waits for them together with `Promise.all()`, which works for Stylelint because each rule walks the CSS tree on its own rather than sharing a single traversal as ESLint rules do. ESLint's own formatters have been allowed to be asynchronous since v8.4.0.

## Open Questions

1. **Should `Linter` support concurrent verifications instead of throwing?** As described in the alternatives, this is possible but changes the meaning of several existing methods. Is the restriction acceptable as a starting point?
2. **Should the `ESLint` class always use the asynchronous path?** The benchmarks show no measurable cost, and it means asynchronous rules just work from the CLI. The alternative would be to start with the synchronous path and only switch when something asynchronous is detected, which is more complicated and still requires the queue.
3. **Should we eventually deprecate the synchronous methods?** Keeping both forever means maintaining two code paths. On the other hand, there are legitimate synchronous use cases (such as editor integrations that need an immediate answer).
4. **How should this interact with [`SourceCode#walk()`](https://github.com/eslint/rfcs/pull/156)?** If that RFC is accepted, `SourceCodeTraverser#traverse()` will need to accept the new `WalkSteps` format in the same way as `traverseSync()`.
5. **Should rules be able to declare that they're asynchronous?** An optional `meta.async: true` flag would let `verify()`, `RuleTester#run()`, and tools that call rules directly (such as `@eslint/compat`'s `fixupRule()`) throw a clear error before linting starts. Without it, `verify()` only catches an asynchronous `create()`. An asynchronous listener is silently not waited on, so a rule tested with `run()` can pass while losing every problem it reports after an `await`. The flag wouldn't simplify the implementation. ESLint would still need to check every return value for a promise, because a rule could leave the flag off or set it incorrectly. It also wouldn't cover asynchronous parsers, which are defined on the `Language` object rather than on rules. Is the earlier error worth adding another metadata property, and should it be optional or required for asynchronous rules?

## Help Needed

None.

## Frequently Asked Questions

**Will this make linting faster?**

No. Listeners still run one at a time, so asynchronous rules don't speed up linting of a single file. Within one thread, the `ESLint` class also verifies files one at a time, as it does today, so an asynchronous listener waiting on I/O in one file delays the next file. Reading files still happens concurrently, and the `--concurrency` option still lints files in parallel across threads. The goal of this RFC is to make asynchronous rules and parsers possible, not to change performance.

**Why does `verify()` throw for an asynchronous `create()` but not for an asynchronous listener?**

An asynchronous `create()` is detected before traversal starts, and a rule like that has never worked, so throwing can't break anything. Listeners, on the other hand, are only called during traversal, and some existing rules return values from listeners for unrelated reasons. Throwing partway through a file for those would be a breaking change. `verify()` keeps its existing behavior of ignoring what listeners return.

**Do I need to mark my rule as asynchronous?**

No. ESLint checks the value returned from `create()` and from each listener and only waits when it's a promise. A rule can even be asynchronous only some of the time, such as only awaiting in certain listeners.

**Why can't I run two `verifyAsync()` calls on the same `Linter` at once?**

Because a `Linter` instance stores state about the most recent verification (for example, what `getSourceCode()` returns), and a second verification would overwrite it while the first is still running. This is a consequence of updating `Linter` with async methods rather than coming up with a new API. This approach gets us async functionality faster at the cost of more limitations. The long-term plan is to create a new API that is friendlier to asynchronous programming.

## Related Discussions

- [eslint/eslint#21655: Change Request: Async rule visitor methods](https://github.com/eslint/eslint/issues/21655)
- [eslint/eslint#15394: Change Request: Support async creation of rules](https://github.com/eslint/eslint/issues/15394)
- [eslint/eslint#15475: Change Request: allow asynchronous parser](https://github.com/eslint/eslint/issues/15475)
- [eslint/eslint#21653: feat: add async linting path for async rules and parsers](https://github.com/eslint/eslint/pull/21653)
- [ESLint v8.4.0 released: new features for custom formatters](https://eslint.org/blog/2021/12/eslint-v8.4.0-released#new-features-for-custom-formatters)
