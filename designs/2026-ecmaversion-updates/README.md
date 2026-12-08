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

1. Update Espree so any `ecmaVersion` value above 2026 (or its numeric equivalent) is automatically mapped to `"latest"`. (It currently throws.)
2. Add support for `"latest"` internal to ESLint so that we're not calculating yearly editions for `ecmaVersion`.
3. Stop adding new yearly/numeric editions; consider the current yearly/numeric editions to be frozen and deprecated.
4. Going forward, only update `"latest"` when new features reach stage 4.

In Espree:

- [`espree/lib/options.js`](https://github.com/eslint/js/blob/main/packages/espree/lib/options.js#L64) - Update `normalizeEcmaVersion()` so that any value above 2026 or its numeric equivalent is automatically set to the equivalent of `"latest"` rather than throwing an error.

In ESLint: 

- [`conf/ecma-version.js`](https://github.com/eslint/eslint/blob/main/conf/ecma-version.js) - Set `LATEST_ECMA_VERSION` to `new Date().getFullYear() + 1`.
- [`conf/globals.js`](https://github.com/eslint/eslint/blob/main/conf/globals.js) - Add a new `latest` entry that will contain all globals past ES2026. We'll no longer add year or numeric edition configurations.
- [`lib/rules/utils/ast-utils.js`](https://github.com/eslint/eslint/blob/main/lib/rules/utils/ast-utils.js) - Update `ECMASCRIPT_GLOBALS` to be `globals.latest`.
- [`lib/languages/js/source-code/source-code.js`](https://github.com/eslint/eslint/blob/main/lib/languages/js/source-code/source-code.js) - Update `getGlobalsForEcmaVersion()` to default to `globals.latest`.

### How ESLint parsers behave

In general, ESLint parsers either ignore `ecmaVersion` completely or they throw for unknown values. However, the ones that throw do so because Espree throws, and they embed Espree. By updating Espree to not throw and then encouraging these parsers to update, all custom parsers will then accept unknown values like a future year.

| Parser (version tested) | What uses ecmaVersion | Future year (2027, 2030) | Out-of-range number (99, 18, 2014) | "latest" | Bad type ("next", "2022", null) | Gates syntax? |
| --- | --- | --- | --- | --- | --- | --- |
| espree 11.2.0 (ESLint default) | Parser and scope | Throws `Invalid ecmaVersion.` | Throws | Becomes 17 (ES2026) | Throws `must be a number or "latest"` | Yes |
| vue-eslint-parser 10.5.1 | Passed to the `<script>` parser (espree by default); also scope and v-for parsing | Throws (espree) | Throws (espree) | Newest espree's latest | Strings throw; null is treated as latest | Yes, with espree |
| svelte-eslint-parser 1.13.0 | Passed to the script parser (espree by default); scope; async prefix | Throws (espree) | Throws, but values of 5 or less are raised to 2015 first | OK | Strings throw; null becomes 2015 | Yes, with espree |
| astro-eslint-parser 3.2.0 | Passed to the frontmatter parser (espree by default) | Throws (espree) | Throws, but values of 5 or less become 2015 | OK | Strings throw; null becomes 2015 | Yes, with espree |
| @babel/eslint-parser 8.1.5 | eslint-scope only ("latest" becomes 1e8) | Accepted | Accepted | Accepted | Accepted; scope falls back to ES5 | No |
| eslint-mdx 3.10.1 | eslint-scope only (non-numbers become espree's latest) | Accepted | Accepted | Accepted | Accepted | No (acorn always uses "latest") |
| @typescript-eslint/parser 8.75.0 | Nothing (type declaration only) | Ignored | Ignored | Ignored | Ignored | No |
| hermes-eslint 0.37.0 | Nothing | Ignored | Ignored | Ignored | Ignored | No |
| jsonc-eslint-parser 3.3.2 | Nothing (always forced to "latest"; `jsonSyntax` controls the dialect) | Ignored | Ignored | Ignored | Ignored | No |
| yaml-eslint-parser 2.1.0 | Nothing (`defaultYAMLVersion` instead) | Ignored | Ignored | Ignored | Ignored | n/a |
| toml-eslint-parser 1.0.3 | Nothing (`tomlVersion` instead) | Ignored | Ignored | Ignored | Ignored | n/a |
| @angular-eslint/template-parser 22.8.0 | Nothing | Ignored | Ignored | Ignored | Ignored | n/a |
| @html-eslint/parser 0.69.0 | Nothing | Ignored | Ignored | Ignored | Ignored | n/a |
| @graphql-eslint/eslint-plugin 5.0.0 parser | Nothing | Ignored | Ignored | Ignored | Ignored | n/a |

## Documentation

Update these pages to mention only `3`, `5`, and `latest` as officially supported. Mention the other numeric and year values as deprecated:

- [JavaScript options](https://eslint.org/docs/latest/use/configure/language-options#specify-javascript-options)
- [Configuration objects](https://eslint.org/docs/latest/use/configure/configuration-files#configuration-objects)
- [Context object](https://eslint.org/docs/latest/extend/custom-rules#the-context-object)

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

* **Is this a breaking change for ESLint?** I'm not sure at this point. Old values continue to work as-is. The `"latest"` value, which we can assume most people use, works once Espree is upgraded (which can be done as a minor release).

## Help Needed

None.

## Frequently Asked Questions

**Why can't we just use `"latest"` everywhere?**

While parsers all support `"latest"` as an `ecmaVersion` value, there are a lot of existing rules that compare `languageOptions.ecmaVersion` against a number. Passing `"latest"` into rules would break existing rules.

**Why use `new Date().getFullYear() + 1` as the representation for `ecmaVersion: latest`?**

Rules expect `languageOptions.ecmaVersion` to be normalized to a year value, which means we can't choose an arbitrary high number without breaking that expectation. Placing the value one year in the future signifies that this is forward-looking and ensure we don't need to keep updating the number manually.

## Related Discussions

* https://github.com/eslint/eslint/issues/21453
* https://github.com/eslint/eslint/pull/21350
