# clean-arch-demo

> ⚠️ **This build is intentionally broken** — that's the whole point!

This repository is a demo for the [PR-Sentry](https://github.com/husseinbbassam/pr-sentry-action) GitHub Action. It contains a .NET 8 solution that **intentionally violates Clean Architecture rules** to show how PR-Sentry detects and enforces architectural boundaries on pull requests.

## What's in here?

| Project | Type | Description |
|---|---|---|
| `CleanArch.Domain` | Class Library | Core domain logic — should have **zero** external dependencies |
| `CleanArch.Infrastructure` | Class Library | Data access, external services, etc. |
| `CleanArch.Api` | Web API | ASP.NET Core entry point |

## The Intentional Violation

`CleanArch.Domain` has a project reference to `CleanArch.Infrastructure`:

```xml
<!-- src/CleanArch.Domain/CleanArch.Domain.csproj -->
<ItemGroup>
  <!-- ⚠️ Violation: Domain must NEVER depend on Infrastructure -->
  <ProjectReference Include="..\CleanArch.Infrastructure\CleanArch.Infrastructure.csproj" />
</ItemGroup>
```

In Clean Architecture, **the Domain layer must be completely independent**. It should not know about databases, frameworks, or any external concerns. Referencing Infrastructure from Domain inverts this rule and couples your core business logic to implementation details.

## How PR-Sentry Catches It

The workflow at [`.github/workflows/arch-check.yml`](.github/workflows/arch-check.yml) runs [PR-Sentry](https://github.com/husseinbbassam/pr-sentry-action) on every pull request to `main`:

```yaml
- uses: husseinbbassam/pr-sentry-action@main
  with:
    solution-path: ./CleanArchDemo.sln
    strict-mode: 'true'
```

With `strict-mode: true`, PR-Sentry analyses the dependency graph of the solution and **fails the CI check** the moment it detects that a lower-level layer (Domain) references a higher-level layer (Infrastructure).

## Why?

This demo exists so you can see exactly what a failing PR-Sentry check looks like before you add it to your own repository. Fork it, fix the violation, and watch the check go green! 🟢