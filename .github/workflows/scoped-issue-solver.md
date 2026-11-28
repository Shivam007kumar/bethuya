---
on:
  issues:
    types: [labeled]
  workflow_dispatch:

engine:
  model: gpt-4.1-mini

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

Otherwise, read GitHub issue `#1` (or the triggering issue) and implement the requested TUnit tests for `src/Hackmum.Bethuya.Core/ValueObjects/CommunityIds.cs`.

## Repository Rules (`CLAUDE.md`)
1. Add the work item to `tasks/todo.md` before writing code.
2. Use **TUnit** only (`[Test]`, `await Assert.That(...)`, `Assert.Throws<Vogen.ValueObjectValidationException>(...)`) — never xUnit or NUnit.
3. Use file-scoped namespaces and match `tests/Hackmum.Bethuya.Tests/Domain/DecisionTests.cs`.
4. If `dotnet` is installed in the sandbox, run `dotnet test tests/Hackmum.Bethuya.Tests/Hackmum.Bethuya.Tests.csproj -v minimal` and verify 0 warnings and 0 failures; otherwise verify C# 14 / TUnit syntax carefully before creating the pull request so CI passes with zero warnings (`TreatWarningsAsErrors` is enabled).
