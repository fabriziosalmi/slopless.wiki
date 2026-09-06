# Slopless Wiki

Static analysis for the patterns that show up in hastily written or machine-generated code: 152 rules across regex, AST, semantic and optional type checks, with auto-fix and SARIF output.

The [documentation site](https://fabriziosalmi.github.io/slopless/) is the reference: [all 152 rules](https://fabriziosalmi.github.io/slopless/rules/), [configuration](https://fabriziosalmi.github.io/slopless/configuration), [writing a rule](https://fabriziosalmi.github.io/slopless/writing-a-rule), [languages](https://fabriziosalmi.github.io/slopless/languages), [the editor integration](https://fabriziosalmi.github.io/slopless/editor).

This wiki covers what happens when you point it at a codebase that already exists.

## Pages

- **[Adopting it](Adopting-It)**: the first run will produce hundreds of findings. This is how to get value from them instead of turning the tool off
- **[What it does not do](What-It-Does-Not-Do)**: where it stops, and which tool you still need
- **[With a coding agent](With-A-Coding-Agent)**: the MCP server lets an agent check a buffer before the file exists, which is a different thing from linting afterwards
- **[FAQ](FAQ)**

## The number to internalise first

From the project's own measurements across ten repositories: **4,754 findings, of which nine were security.** The rest was style, and it buried them.

That is the honest shape of every broad linter, stated by its author rather than discovered by you. It is also why the first thing to learn is not the rules but the two flags that narrow the run:

```bash
slopless --only security,core "src/**/*.ts"   # hazards only
slopless --min-severity error "src/**/*.ts"   # only what fails a build
```

On one repository, measured: 993 findings, 51 with `--only security,core`, 4 with `--min-severity error`.

## Installation, and one trap

```bash
npm install -D @fabriziosalmi/slopless
```

**The unscoped `slopless` on npm is a different project** by another author, a prose linter. The scope is what makes it the right one. The binary is called `slopless` either way, which is exactly how you end up running the wrong tool and wondering why the rules look unfamiliar.
