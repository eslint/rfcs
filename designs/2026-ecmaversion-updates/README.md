- Repo: eslint/eslint
- Start Date: 2026-12-04
- RFC PR: (leave this empty, to be filled in later)
- Authors: nzakas

# Revised ecmaVersion options

## Summary

This RFC proposes that we deprecate yearly and numeric values of `ecmaVersion` in ESLint and standardize on just three values:

- `3` for ECMAScript 3
- `5` for ECMAScript 5
- `latest` for the latest version (our current default)

JavaScript engines like V8 and JavaScriptCore don't have clean dilineations between ECMAScript versions, they just implement new features as they are finalized; whether or not they end up in a particular yearly ECMAScript specification doesn't matter.

## Motivation

Our current policy regarding new ECMAScript language features is to add support only when they reach stage 4. At that point, we add the feature to the latest `ecmaVersion` year. This is accomplished partly through Espree's reliance on Acorn, which goes through this process and we get it as a result on the parsing side. ESLint itself then needs to add globals that correspond with the new ECMAScript editions.

However, stage 4 features aren't automatically added to the next ECMAScript edition, leaving them in a nebulous "stage 4 but not officially in a specification" state, which confuses how we integrate these features. We recently experienced two such situations:

- **Explicit Resource Management.** The proposal was conditionally advanced to stage 4 in May 2025 but didn't make it into the 2026 specification. It was officially added to the ECMAScript 2027 specification. Acorn, ESLint, and ESTree consider this a part of ECMAScript 2026 even though it technically isn't in that specification.
- **Temporal.** The proposal advanced to stage 4 in March 2026 but wasn't included in the 2026 specification and hasn't been merged into the 2027 specification yet. ESLint considers this part of ECMAScript 2026.

Trying to decide which `ecmaVersion` a feature belongs in isn't a good use of time, and moving features from year to year as they develop is confusing for developers.

## Detailed Design

The overall design consists of:

1. Adding support for `"latest"` internal to ESLint so that we're not calculating yearly editions for `ecmaVersion`.
2. Stop adding new yearly/numeric editions; consider the current yearly/numeric editions to be frozen and deprecated.
3. Going forward, only update `"latest"` when new features reach stage 4.

Plan:

- [`conf/globals.js`](https://github.com/eslint/eslint/blob/main/conf/globals.js) - Add a new `latest` entry that will contain all globals past ES2026. We'll no longer add year or numeric edition configurations.
- [`lib/rules/utils/ast-utils.js`](https://github.com/eslint/eslint/blob/main/lib/rules/utils/ast-utils.js) - Update `ECMASCRIPT_GLOBALS` to be `globals.latest`.
- [`lib/languages/js/index.js`](https://github.com/eslint/eslint/blob/main/lib/languages/js/index.js) - Update the `normalizeEcmaVersionForLanguageOptions()` to return `new Date().getFullYear() + 1` as the default value.
- [`lib/languages/js/source-code/source-code.js`](https://github.com/eslint/eslint/blob/main/lib/languages/js/source-code/source-code.js) - Update `getGlobalsForEcmaVersion()` to properly default to `globals.latest`.

## Documentation

- Update [JavaScript options](https://eslint.org/docs/latest/use/configure/language-options#specify-javascript-options) to mention only `3`, `5`, and `latest`.
- Update [Configuration objects](https://eslint.org/docs/latest/use/configure/configuration-files#configuration-objects) to mention only `3`, `5`, and `latest`.
- Update [Context object](https://eslint.org/docs/latest/extend/custom-rules#the-context-object) to mention only `3`, `5`, and `latest`.

## Drawbacks

- **People lose the ability to pin to a specific older `ecmaVersion`.** This may affect people who target runtimes that haven't yet been updated to the latest specification, including older runtimes that are no longer receiving updates. Practically speaking, as long we just deprecate and don't remove the existing yearly version options, this shouldn't affect people. For anything else going forward, people can always implement custom rules to catch specific syntax that they know shouldn't be allowed.
- **Confusion around why some years work and some don't.** I'm hoping this confusion is minimal as most people won't be using individual edition numbers.
- **Acorn will still add yearly/numeric editions.** These will flow through to Espree. That may be okay because most people won't use Espree directly.

## Backwards Compatibility Analysis

The primary compatibility concern has to do with rules that check `context.languageOptions.ecmaVersion`. In core ESLint we have seven such rules:

- `no-lone-blocks`
- `no-inner-declarations`
- `require-unicode-regexp`
- `prefer-regex-literals`
- `no-misleading-character-class`
- `comma-dangle`
- `func-name-matching`

The most common comparison is `ecmaVersion < 2015` (or `ecmaVersion >= 2015`). The regex-related rules use the `ecmaVersion` to determine which regular expression features are available. `comma-dangle` checks for `ecmaVersion < 2017` to determine if dangling commas are allowed for function parameters.

I did a search of GitHub to see what custom rules use `ecmaVersion`, and most that do are comparing against 2015 to determine the correct behavior.

Because `ecmaVersion` will always be set to a future year (rather than `"latest"`), all of these comparisons continue to work.


## Alternatives

- **Rearrange which `ecmaVersion` features belong to which spec as needed.** This could cause confusion, but having features in the wrong specification editions also causes confusion.
- **Add new stage 4 features only to `latest` until they land on a spec.** Make no other changes besides keeping a separate `latest` collection of syntax and globals changed. We could then continue adding new features without worrying about them landing in the wrong specification. When they finally land, we can add them to the correct yearly/numeric edition and continue supporting these intermediate editions going forward. This would be complicated by the relationship between Espree and Acorn, meaning we'd need to filter Acorn's behavior should it land features in the wrong specification.

## Open Questions

* **Should we apply the same logic to Espree?** We can control this fairly easily from ESLint itself by filtering `ecmaVersion` values before we pass then to the parser, but do we also want Espree to have the same behavior? Or should it continue adding year versions because Acorn does and ESLint is the translator?

* **There are a number of tools/tests that still use `LATEST_ECMA_VERSION`, do they need to?** These seems to iterate over all possible values of `ecmaVersion` ([example](https://github.com/eslint/eslint/blob/7c37fd625763ad25ec550e009a0515a287623624/tools/check-rule-examples.js#L16)). Can we normalize those instances to just `3`, `5`, and `"latest"`?

## Help Needed

None.

## Frequently Asked Questions

**Why are we using `new Date.getFullYear() + 1` as a placeholder for `"latest"`?**

There are three reasons:

1. Rules need a numeric, yearly value to compare against for backwards compatibility. We can't just pass `"latest"` because that would break existing rules.
2. We need a value that has a clear and obvious relationship to existing specifications and is far enough in the future so as no to be confusing. (We could use `Infinity` instead, but I think the meaning would be lost.) The current year + 1 ensures that the value properly conveys "latest" while staying in the same format as other values.
3. A lot of ESLint-compatible parsers accept `ecmaVersion` as an argument, and they explicitly accept the numeric and yearly values (some also support `"latest"`). Having a yearly value ensures that if it's passed into a parser inside of a rule (which does happen in the wild) that there is no breakage.


## Related Discussions

* https://github.com/eslint/eslint/issues/21453
* https://github.com/eslint/eslint/pull/21350
