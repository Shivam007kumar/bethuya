---
on:
  issues:
    types: [labeled]
  workflow_dispatch:

permissions:
  contents: read
  issues: read
  pull-requests: read

network: defaults

tools:
  edit:
  bash:
    - "dotnet test tests/Hackmum.Bethuya.Tests/Hackmum.Bethuya.Tests.csproj -v minimal"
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

Otherwise, read the target GitHub issue (`#1` if triggered via `workflow_dispatch`) and implement the requested change cleanly.

## Repository Rules (`CLAUDE.md`)
1. Add the work item to `tasks/todo.md` before writing code.
2. Use **TUnit** only (`[Test]`, `await Assert.That(...)`) — never xUnit or NUnit.
3. Use file-scoped namespaces, primary constructors, and follow `DecisionTests.cs` conventions.
4. Run `dotnet test tests/Hackmum.Bethuya.Tests/Hackmum.Bethuya.Tests.csproj -v minimal` and verify **0 warnings** (`TreatWarningsAsErrors` is enabled) and **0 test failures** before emitting the pull request.
