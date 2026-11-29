---
on:
  issues:
    types: [labeled]
  workflow_dispatch:

engine:
  id: copilot
  model: gpt-4.1

permissions:
  contents: read
  issues: read
  pull-requests: read

network: defaults

steps:
  - name: Setup .NET 10
    uses: actions/setup-dotnet@v4
    with:
      dotnet-version: '10.0.x'
  - name: Pre-restore NuGet packages
    run: dotnet restore tests/Hackmum.Bethuya.Tests/Hackmum.Bethuya.Tests.csproj

tools:
  edit:
  bash:
    - "dotnet test tests/Hackmum.Bethuya.Tests/Hackmum.Bethuya.Tests.csproj --no-restore -v minimal"
    - "dotnet test:*"
    - "dotnet build:*"
    - "git status"
    - "git diff:*"
  github:
    toolsets: [default]

safe-outputs:
  create-pull-request:
    title-prefix: "[gh-aw] "
    labels: [automated-pr]
---

# Scoped Issue Solver

If triggered by an issue label event and the label is not `agent-task`, stop immediately without making changes.

If triggered manually with no issue, do nothing and finish with a no-op message.

Otherwise:
1. Read the triggering issue (title, body, comments), `CLAUDE.md` and `tasks/todo.md`.
2. Append a task line for this issue to `tasks/todo.md` before writing code.
3. Make the smallest change that resolves the issue.
4. Run `dotnet build` and `dotnet test` on tests/Hackmum.Bethuya.Tests/Hackmum.Bethuya.Tests.csproj.
5. Open a pull request whose description says "Fixes #<issue number>" and notes the test results.

If the issue is unclear or the fix would be large, comment on the issue instead of guessing.
