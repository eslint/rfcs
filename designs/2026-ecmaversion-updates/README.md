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

1. Adding support `"latest"` internal to ESLint so that we're not calculating yearly editions for `ecmaVersion`.
2. Stop adding new yearly/numeric editions; consider the current yearly/numeric editions to be frozen and deprecated.
3. Going forward, only update `"latest"` when new features reach stage 4.

Plan:

- [`conf/globals.js`](https://github.com/eslint/eslint/blob/main/conf/globals.js) - Add a new `latest` entry that will contain all globals past ES2026. We'll no longer add year or numeric edition configurations.
- [`lib/rules/utils/ast-utils.js`](https://github.com/eslint/eslint/blob/main/lib/rules/utils/ast-utils.js) - Update `ECMASCRIPT_GLOBALS` to be `globals.latest`.
- [`lib/languages/js/index.js`](https://github.com/eslint/eslint/blob/main/lib/languages/js/index.js) - Update the `normalizeEcmaVersionForLanguageOptions()` to return `"latest"` as the default value.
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

There are two areas of concern: parsers and rules.

For parsers, we'll be passing `"latest"` to parsers instead of the yearly value we currently always calculate. However, the three most common parsers already support `"latest"` as a valid value of `ecmaVersion`:

- [Espree](https://github.com/eslint/js/tree/main/packages/espree#options)
- [typescript-eslint/parser](https://typescript-eslint.io/packages/parser/#ecmaversion)
- [Babel ESLint parser](https://github.com/babel/babel/blob/06fb199e92c8dc905edc6687b0d692d964636115/eslint/babel-eslint-parser/src/configuration.ts#L6)

This doesn't cover all possible parsers but does represent a good portion of custom parsers.

For rules, if they are using `context.languageOptions.ecmaVersion` as a number (i.e., `context.languageOptions.ecmaVersion > 2020`), then passing `"latest"` will break that logic.


## Alternatives

- **Rearrange which `ecmaVersion` features belong to which spec as needed.** This could cause confusion, but having features in the wrong specification editions also causes confusion.
- **Add new stage 4 features only to `latest` until they land on a spec.** We could then continue adding new features without worrying about them landing in the wrong specification. When they finally land, we can add them to the correct yearly/numeric edition and continue supporting these intermediate editions going forward. This would be complicated by the relationship between Espree and Acorn, meaning we'd need to filter Acorn's behavior should it land features in the wrong specification.

## Open Questions

* **Should we apply the same logic to Espree?** We can control this fairly easily from ESLint itself by filtering `ecmaVersion` values before we pass then to the parser, but do we also want Espree to have the same behavior? Or should it continue adding year versions because Acorn does?

* **There are a number of tools/tests that still use `LATEST_ECMA_VERSION`, do they need to?** These seems to iterate over all possible values of `ecmaVersion` ([example](https://github.com/eslint/eslint/blob/7c37fd625763ad25ec550e009a0515a287623624/tools/check-rule-examples.js#L16)). Can we normalize those instances to just `3`, `5`, and `"latest"`?

## Help Needed

None.

## Frequently Asked Questions

None so far.

## Related Discussions

* https://github.com/eslint/eslint/issues/21453
* https://github.com/eslint/eslint/pull/21350
