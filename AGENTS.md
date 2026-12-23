# AGENTS.md

Instructions for AI coding agents (Codex, Claude Code, GitHub Copilot, Cursor and similar tools) working in **ghlearning-nlog-sample**.

## Read the README first

Before changing anything, read the project documentation:

- [README.md](README.md) - English
- [README.zh-TW.md](README.zh-TW.md) - Traditional Chinese (繁體中文)

The README explains what this sample demonstrates, how it is organised and how to run it. Treat it as the source of truth for the intent of the project.

**Keep both README files in sync.** When a change affects behaviour, configuration, setup steps or project structure described in the README, update `README.md` and `README.zh-TW.md` in the same change.

## Repository facts

- GitHub: `gordon-hung/ghlearning-nlog-sample`
- Solution: `GHLearning.NLogSample.sln`
- Target framework: .NET 11 (`net11.0`), defined once in `Directory.Build.props` together with `ImplicitUsings` and `Nullable`. Do not add `<TargetFramework>` to individual project files.
- Root namespace: `GHLearning.*`. Keep namespaces aligned with project and folder names.
- Projects:
  - `src/GHLearning.NLogSample.AppConsole/GHLearning.NLogSample.AppConsole.csproj` (web)
  - `src/GHLearning.NLogSample.AppElasticsearch/GHLearning.NLogSample.AppElasticsearch.csproj` (web)
  - `src/GHLearning.NLogSample.AppLoki/GHLearning.NLogSample.AppLoki.csproj` (web)
  - `src/GHLearning.NLogSample.AppSentry/GHLearning.NLogSample.AppSentry.csproj` (web)
  - `src/GHLearning.NLogSample.AppSeq/GHLearning.NLogSample.AppSeq.csproj` (web)

## Build and test

```bash
dotnet restore
dotnet build
```

This repository has no test projects. At minimum, make sure `dotnet build` succeeds without new warnings.

CI runs on GitHub Actions: `.github/workflows/dotnet.yml`. Keep the `dotnet-version` in every workflow in line with the target framework.

## Conventions

- Follow the existing code style and `.editorconfig` (when present). Match the surrounding code before introducing new patterns.
- Async methods end with `Async`; interfaces start with `I`; prefer constructor injection.
- Values in `appsettings*.json` are local development samples. Never commit real secrets, tokens or connection strings.
- Commit messages follow Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`, `ci:`).
