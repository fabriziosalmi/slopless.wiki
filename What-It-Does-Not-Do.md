# What it does not do

Knowing the edges is what keeps a tool useful. The project draws them itself; this page collects them.

## It does not replace your language's linter

The parsing tiers use the TypeScript compiler, so **AST, semantic-naming and type checks are TypeScript and JavaScript only.** Everywhere else a declarative tokeniser finds comments and strings, which is enough for the rules that matter there: unattributed TODOs, FIXMEs describing live defects, placeholder text, generated prose, hardcoded secrets, insecure URLs.

The README puts the reason well: `clippy` finds an unhandled `unwrap` better than a regex ever will and has the types to prove it, and the same holds for `staticcheck` and `pylint`. None of them has an opinion about a section that says "coming soon".

So the arrangement is:

| Layer | Tool |
| --- | --- |
| Language correctness, types, idiom | Your language's linter: clippy, staticcheck, pylint, ESLint |
| Security hazards, placeholder content, doc rot, accessibility, prose | Slopless |

Running both is the point. Running Slopless **instead of** your language linter is a downgrade, in every language except TypeScript and JavaScript where it is a supplement.

## The coverage table means what it says

The README publishes how many of the 152 rules apply to each language, generated from the rules rather than written from memory: 96 for `.ts`, 32 for `.py`, 19 for `.go`, 15 for `.rs`, 5 for `.php`, 3 for `.yml`.

Every run ends by reporting the same count for what it just read, and the reason is stated plainly: **a file nothing checked looks exactly like a file that came back clean.**

If you point it at a Python repository and get few findings, read that line before concluding the code is clean. Thirty-two rules ran, not 152.

## It does not know what your code means

Every rule is a pattern, an AST shape, or a type query. That is deterministic and explainable, which is the strength. It also means:

- **A finding is not automatically a defect.** A magic number in a well-named constant table is fine
- **A clean run is not correctness.** No rule checks that your logic is right
- **Naming rules encode a convention**, and conventions are local. That is what `vocabulary` in the config is for

## It is not a secret scanner

It flags hardcoded credentials, which catches the obvious cases in the files you point it at. A dedicated secret scanner scans history, has entropy heuristics, and knows hundreds of provider formats. If secrets in git history are your concern, that is a different tool, and this repository uses one.

## It does not phone home

No telemetry, nothing reported anywhere. **One rule touches the network**, `VBC-401`, which fetches the URLs it finds in the Markdown you point it at, to check they resolve. That is the entire outbound surface, and it is worth knowing before running it in a sandbox where egress is monitored.

## What is unusually solid

Since this page is about limits, the balance is worth stating:

- **Every rule ships executable examples**, a snippet it must flag and one it must leave alone, run on every commit. A linter that tests its own rules is rarer than it should be
- **Lexical scoping is real.** Each rule declares whether it reads code, strings, comments or regex, so an `eval()` rule stays quiet inside a comment and a rule about insecure URLs does not fire on the pattern that validates them
- **Rule precedence.** A specific rule can supersede general ones, so one `// TODO: implement this` produces one finding rather than four
- **No dependencies.** One package, everything compiled into the bundle, CI failing if a runtime dependency reappears
- **Signed provenance** from GitHub Actions over OIDC, with no npm token in existence, and a committed bundle that CI rebuilds and compares byte for byte
