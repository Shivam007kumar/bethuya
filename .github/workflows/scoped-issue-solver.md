---
on:
  issues:
    types: [labeled]
  workflow_dispatch:

engine:
  id: copilot
  model: claude-sonnet-5.5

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

Otherwise, implement TUnit validation tests for every ValueObject in `src/Hackmum.Bethuya.Core/ValueObjects/CommunityIds.cs` (tracking Issue `#1`).

## Step-by-Step Execution
1. Read `src/Hackmum.Bethuya.Core/ValueObjects/CommunityIds.cs`, `tests/Hackmum.Bethuya.Tests/Domain/DecisionTests.cs`, and `tasks/todo.md`.
2. Append the task item to `tasks/todo.md` before writing test code (`CLAUDE.md` requirement).
3. Create `tests/Hackmum.Bethuya.Tests/Domain/CommunityIdsTests.cs` using **TUnit** only (`[Test]`, `await Assert.That(...)`, `Assert.Throws<Vogen.ValueObjectValidationException>(...)`) and file-scoped namespaces matching `DecisionTests.cs`. Test both valid creation (`From(...)`) and invalid/empty input rejection for each ValueObject.
4. Run `dotnet test tests/Hackmum.Bethuya.Tests/Hackmum.Bethuya.Tests.csproj --no-restore -v minimal` and fix any compiler warnings or test failures (`TreatWarningsAsErrors` is enabled).
5. Call `create_pull_request` with title `"Add TUnit validation tests for CommunityIds ValueObjects"` and body `"Closes #1"`. Do not call `report_incomplete`.
