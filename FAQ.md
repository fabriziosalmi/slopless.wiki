# FAQ

### I installed `slopless` and the rules look nothing like the documentation

You installed the wrong package. The unscoped `slopless` on npm is an unrelated prose linter by another author. This one is **`@fabriziosalmi/slopless`**, and it installs a binary also called `slopless`.

### The first run found 900 findings. Where do I start?

`--only security,core` first, then `--min-severity error` in CI. On the measured repository those took 993 findings to 51 and then to 4. Full rollout in [Adopting it](Adopting-It).

### Is there a baseline mode, so it only reports new findings?

No. Every run reports everything. The practical substitute is running with no arguments in a pre-commit hook, which lints **staged files**, so new code is checked and the existing code stays out of the way.

### Will warnings fail my build?

No. Exit code is 1 only when an **error** was reported. That is deliberate: it is what makes leaving warnings on safe.

### It found almost nothing in my Python repository

Check the count printed at the end of the run. Thirty-two of the 152 rules apply to `.py`, against 96 for `.ts`. AST, semantic and type checks are TypeScript and JavaScript only, because the parsing tiers use the TypeScript compiler. Use `pylint` for the rest. See [What it does not do](What-It-Does-Not-Do).

### Does it replace ESLint?

For TypeScript and JavaScript it overlaps and does not replace: different rules, different intent. Elsewhere it is a supplement to your language's linter, never a substitute.

### A rule is firing on something legitimate

In order: claim the word in `vocabulary` if it is domain language; use `exclude_files` or `exclude_selectors` if the rule takes them; excuse the line with `// slopless-disable-next-line VBC-xxx -- reason`, and write the reason. If none of those fit, the rule is catching a shape it did not intend to and that is worth an issue: every rule ships an example of what it must ignore, so the fix is usually a missing example.

### Can I write my own rules?

Yes, one YAML file in `rules/` named after its id, with a regex or an `ast_check`, `semantic_check`, `git_check` or `type_check`. **Tests are required**, both a snippet that must fire and one that must stay quiet, and the suite fails without them. See [writing a rule](https://fabriziosalmi.github.io/slopless/writing-a-rule).

### Is `--fix` safe?

It rewrites known anti-patterns and is conservative about it. Run it on a clean tree and read the diff, and never fold an auto-fix sweep into a feature branch: it makes the review useless.

### Does it send anything anywhere?

No telemetry. One rule, `VBC-401`, fetches the URLs it finds in Markdown to check they resolve. That is the whole outbound surface.

### Should I pin the GitHub Action?

`@v1` follows every 1.x release, which is convenient and means trusting this repository not to change under you. Pin to a commit SHA if you would rather audit what you run; Dependabot keeps the pin current. The README says exactly this, which is the right way to offer a moving tag.

### How do I verify what I installed?

```bash
npm audit signatures
```

Releases publish from GitHub Actions over OIDC with attestations binding each tarball to the commit and workflow run. Version `1.4.1` is the documented exception: a trusted publisher can only be configured on a package that already exists, so the first version was published by hand.

### Can an agent use it while writing code?

Yes, that is what the MCP server is for: `lint_text` takes the text and the path it will have, so the check happens before the file exists. See [With a coding agent](With-A-Coding-Agent).
