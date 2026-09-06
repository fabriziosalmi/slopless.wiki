# With a coding agent

This is the use case the tool is shaped for, and it is different from linting after the fact.

## Checking before the file exists

[`packages/mcp-slopless`](https://github.com/fabriziosalmi/slopless/tree/main/packages/mcp-slopless) is an MCP server exposing `lint_text`, which takes **the text and the path it will have**. An agent can check what it is about to write before writing it.

That inverts the usual loop. Normally a linter tells you about code that already exists, which means a diff, a review and a second edit. Here the agent gets the finding while the content is still a string in its context, and fixes it before anyone sees a file.

The path argument matters more than it looks: **the path is what decides whether the content counts as test code**, and test code is legitimately allowed things production code is not. Passing the real destination path is what makes the answer correct.

```json
{
  "mcpServers": {
    "slopless": {
      "type": "stdio",
      "command": "node",
      "args": ["packages/mcp-slopless/out/server.js"]
    }
  }
}
```

The repository ships this as `.mcp.json`, so the tool lints itself through the same path.

## Why this pairing makes sense

The rules target exactly what a generative model produces when it is not paying attention: placeholder prose, TODOs describing work that was never done, generated filler in documentation, a plausible-looking regex nobody checked, `eval()` because it was the shortest path, an accessible name missing from an icon-only button.

Those are not the mistakes a compiler catches. They are the mistakes that look finished.

## In the editor

[`packages/vscode-slopless`](https://github.com/fabriziosalmi/slopless/tree/main/packages/vscode-slopless) is a language server plus a panel: diagnostics as you type, and a workspace list with errors first, clicking through to the line.

**It is not on the Marketplace.** Build the `.vsix` and install it. Same engine and same rules as the CLI, so the editor, the agent and CI agree, which is the property that stops a linter becoming an argument.

## A workflow that holds together

1. **The agent checks with `lint_text`** before writing. Cheapest possible moment to fix something
2. **The editor shows diagnostics** while a human edits. Second cheapest
3. **A pre-commit hook** runs on staged files with `--only security,core`. Last chance before it is shared
4. **CI runs `--min-severity error`.** The gate
5. **A scheduled full run** as a report, not a gate

Each layer catches what the one before it missed, and only the fourth can block anybody.

## One caution

An agent that can see the linter's output will optimise for it, which is what you want when the rule is "do not use `eval()`" and not what you want when the rule is a naming convention. If you find an agent renaming variables to satisfy a rule rather than to be clearer, that rule belongs in the report, not in the loop the agent sees.
