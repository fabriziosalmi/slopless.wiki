# Adopting it on a codebase that already exists

There is no baseline or ratchet mode: every run reports everything it finds, including the decade of code written before you installed it. That is a design choice with a consequence, and the consequence is that **your first run is not the run you should act on**.

## The failure mode to avoid

Point it at an existing repository, get 993 findings, feel the weight of it, and turn rules off until the number is small. You end up with a linter configured to agree with the code, which finds nothing and costs a config file.

The alternative is narrowing the **question** rather than the ruleset, which the tool supports directly.

## A rollout that works

### Week one: hazards only

```bash
slopless --only security,core "src/**/*.ts"
```

Credentials, `eval()`, `innerHTML`, SQL by concatenation, command injection, prototype pollution, `chmod 777`. On the measured repository this took 993 findings down to 51.

Fix these. They are the reason to run the tool at all, and there are few enough to finish.

### Week one, in CI: only what blocks

```bash
slopless --min-severity error
```

Four findings on the same repository. Wire this into the build first: a gate that fires four times is a gate people keep. A gate that fires 993 times is deleted by Friday.

Exit code is 1 only when an **error** was reported. Warnings never fail a run, which is what makes leaving them on safe.

### Week two: a pre-commit hook

Run with no arguments and it lints **staged files**:

```bash
slopless --only security,core
```

New code gets the check, the old code stays out of your way, and the repository improves at the rate you touch it. This is the ratchet, built by hand out of the default behaviour.

### Later: a full read, on a schedule

```bash
slopless
```

Weekly or monthly, as a report rather than a gate. This is where documentation rot, accessibility gaps and dead TODOs surface, and where you decide which of them is worth a ticket.

## Triage order for the first full run

1. **Security and core.** Actual hazards
2. **Accessibility.** Alt attributes, focus visibility, accessible names on icon-only buttons. Small fixes, real users
3. **Documentation.** Filler content, TODOs describing live defects, broken links. Cheap and it is what an outsider reads first
4. **Clean code.** Magic numbers, nesting, naming. The largest category and the least urgent

## Excuse, do not disable

Before switching a rule off, ask whether it is firing on a shape it did not intend to catch. Three ways to say so precisely:

**Claim your vocabulary.** A firewall project uses `blacklist` as domain language, not as a word to avoid. The shipped config does exactly this:

```json
"vocabulary": ["blacklist", "whitelist", "master", "sanity"]
```

The run reports how many findings that excused, so the exemption stays visible instead of becoming invisible.

**Excuse one line, with a reason:**

```js
// slopless-disable-next-line VBC-001 -- a fake PAT; this test asserts it is redacted
```

The reason after `--` is the point. In six months it is the difference between a considered exception and a mystery.

**Narrow the rule** where it takes exclusions rather than an on/off switch: `exclude_files` for the files that legitimately hold raw colours, `exclude_selectors` for the CSS where `cursor: pointer` is correct.

And if a rule fires on something it genuinely should not, that is a bug worth reporting: **every rule ships an example of what it must ignore**, so a missing one is the fix.

## Do not run `--fix` on the first pass

Auto-fix rewrites known anti-patterns, `var` to `let` and similar. It is safe and it is still a large diff over an unfamiliar codebase. Run it on a clean tree, on one directory, and read the result. Mixing an auto-fix sweep into a feature branch makes the review useless.
