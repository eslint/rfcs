---
name: write-rfc
description: Write or revise an ESLint RFC in designs/, usually from an implementation pull request, issue, or design discussion. Use when asked to create, draft, update, or open a pull request for an RFC in this repository.
---

# Writing an ESLint RFC

Read `AGENTS.md` first. It sets the directory naming, the template, the writing guidelines, the commit and PR title format, and the AI disclosure requirement. This skill adds the workflow and the lessons that aren't in `AGENTS.md`.

## 1. Gather the source material

Read everything before writing. Use `gh` for all of it.

- **The implementation PR, if there is one.** `gh pr view <n> --repo eslint/<repo> --json title,body,files` gives the author's own summary, including what they want reviewers to focus on. That list usually becomes Open Questions and Drawbacks. Save the diff to the scratchpad with `gh pr diff <n> --repo eslint/<repo> > <scratchpad>/diff.patch` and read the `lib/` and `docs/` parts. The PR's docs changes are often the clearest source for the user-facing behavior, and the type definitions show the exact public API.
- **The related issues.** Read the original request in each one. Search for others with `gh search issues "<keywords>" --repo eslint/eslint`. A feature often has several open issues, for example one per piece: async `create()`, async listeners, and async parsers were three separate issues.
- **Example RFCs for tone.** If the user names example RFC PRs, read their text. RFCs in open PRs aren't on `main`, and the PR's branch is often in the author's fork, so don't fetch by branch name. Get the head commit with `gh pr view <n> --repo eslint/rfcs --json headRefOid,files`, then fetch the file at that commit with `gh api "repos/eslint/rfcs/contents/<path>?ref=<headRefOid>" -H "Accept: application/vnd.github.raw"`. This works for fork PRs because GitHub keeps every PR's commits in the base repository.
- **`templates/design.md`.** Every section in it appears in the RFC, in that order.

## 2. Write the RFC

When revising an existing RFC, edit it in its existing directory, whatever the branch is called. When creating a new RFC, put it in `designs/<year>-<short-name>/README.md`. If the current branch name already looks like a design directory name, use it for the new directory, but only if `designs/` doesn't already have a directory with that name. Otherwise, pick an unused name so you never overwrite an existing RFC.

Fill in the header: `Repo` lists every repository that needs changes, including follow-ups such as `eslint/rewrite` for `@eslint/core` types or `@eslint/compat`. `Start Date` is today. Leave `RFC PR` as the template says until the PR exists.

Tone, based on the RFCs the maintainers write:

- Plain and direct, and first person is fine ("I did a search of GitHub..."). No marketing language.
- Short paragraphs. Bullets only for real lists. Bold lead-ins (`**Name.** Explanation.`) work well for a list of drawbacks, alternatives, or examples.
- Teach the reader. Explain a term in a few words the first time it appears, such as "visitor object (the object that maps node types and selectors to listener functions)".
- Use tables when you're comparing many things against the same few questions.

What each section needs:

- **Summary.** One short paragraph or a short list of what changes, plus the new public API by name. This gets pasted into the PR description, so it has to stand on its own.
- **Motivation.** Concrete situations where users hit the problem today, each tied to an issue or a real plugin. If current behavior fails silently or misleadingly, say exactly what happens. That's often the strongest argument. Mention prior changes in ESLint that went the same way.
- **Detailed Design.** Start with how the layers fit together. Show what a user or plugin author writes. Pull out the one or two decisions reviewers will argue about (for example "listeners run one at a time, in order") into their own subsection, and explain *why*. Then go file by file. Link each existing file on `main` (`https://github.com/eslint/eslint/blob/main/lib/...`). A file the implementation adds isn't on `main` yet, so link to it in the implementation PR's diff instead. If no PR adds the file yet, for example because there's no implementation PR or the file belongs to a later phase, name the planned file without a link, and add the link once a PR adds it. Name the classes, methods, and helpers that change. Quote new error messages exactly. Link the implementation PR. End with what's out of scope.
- **Documentation.** List the specific pages that change, and say whether a blog post is warranted.
- **Drawbacks.** Include maintenance cost, ecosystem tools that will break or need updates (name them), performance with real numbers if the PR has them, and new restrictions on the API.
- **Backwards Compatibility Analysis.** Go through each audience separately: users of the existing API, CLI and `ESLint` class users, plugin and language authors, and integrations. Look for behavior that changes *indirectly*. For example, switching the CLI to a new code path can make previously ignored rule behavior start counting.
- **Alternatives.** Give each one a bold name, explain what it is, and say why it wasn't chosen. Include prior art from other tools, but only claims you have verified (see step 3).
- **Open Questions.** Use a numbered list with a bold question first, then the context and the trade-off. Include the reviewer focus items from the implementation PR. When a design idea comes up in conversation and isn't adopted, add it here with its pros and cons.
- **Help Needed.** "None." is fine.
- **Frequently Asked Questions.** Put each question in bold on its own line, then the answer as a paragraph. Answer the questions a reviewer will ask first, such as "Will this make X faster?" or "Do I need to mark my rule as...?"
- **Related Discussions.** Link the issues, the implementation PR, and relevant blog posts, in the form `[eslint/eslint#123: <exact title>](url)`.

## 3. Verify before handing over

- **Facts about other tools.** Don't state what another project supports from memory. Check its docs or source, link the source in the RFC, and say how its approach differs from the proposal. If you can't verify a claim, tell the user rather than leaving it in.
- **Issue numbers and titles.** Check each link in the repository it belongs to, with `gh issue view <full issue URL> --json title` or `gh issue view <n> --repo eslint/<repo> --json title`. A bare number checks the current checkout's repository, `eslint/rfcs`, which can match an unrelated issue. Neighboring issue numbers are easy to mix up. In one RFC, the visitor-methods issue was #21655, but the link pointed to #21654, the Modernization Plan.
- **Template compliance.** Every template section is present, and none of the template's HTML comments are left in.
- **Links and code.** Every link to an existing file points to a real path on `main`, and every link to a new file points to the PR that adds it. A planned file can be left unlinked only while no PR adds it. Every code sample matches the API in the implementation.

When you hand the RFC over, list anything you couldn't verify.

## 4. Commit and open the PR (only when asked)

- Commit with the title `feat: <RFC title>`, ending with the attribution line from the system reminder. Push the branch.
- Open the PR against `main` with the same title. Write the body from `.github/PULL_REQUEST_TEMPLATE.md`, and pass it with `--body-file` from the scratchpad:

  ```markdown
  **This pull request was created with AI (<model name>).**

  ## Summary

  <the RFC's Summary section, pasted>

  ## Related Issues

  - <issue and implementation PR URLs>

  <PR attribution footer from the system reminder>
  ```

- Afterward, offer to set `RFC PR:` in the header to the new PR URL in a follow-up commit (`docs: add RFC PR link`).

## 5. Cross-link (only when asked)

- **The implementation PR.** If the user wrote it, add `RFC: <rfc PR URL>` to its description next to the `Refs`/`Fixes` line. Use `gh pr view --json body`, edit the text, then `gh pr edit --body-file`. Editing the description doesn't notify anyone. If someone else wrote it, ask the user before posting a comment instead.
- **Related issues.** Before commenting, check that the RFC's Related Discussions list matches the issues the user means, and fix the RFC first if it doesn't. Post one short comment per issue. Link the RFC, state in a sentence or two what the RFC proposes for *that issue's* request, and point to the implementation PR. Each comment ends with `**Created by AI (<model name>).**`. Comments notify everyone subscribed, so post them only after the user confirms which issues to comment on.
