# ghlearning-nlog-sample

[![.NET](https://github.com/gordon-hung/ghlearning-nlog-sample/actions/workflows/dotnet.yml/badge.svg)](https://github.com/gordon-hung/ghlearning-nlog-sample/actions/workflows/dotnet.yml) [![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/gordon-hung/ghlearning-nlog-sample)

**English** | [繁體中文](README.zh-TW.md)

## Purpose and scope

An educational codebase that demonstrates **NLog** integration patterns with multiple logging targets in ASP.NET Core. It contains five demo applications, each showing how to send NLog output to a different system: console/file, Elasticsearch, Loki, Seq and Sentry.

## Repository structure

All demo projects live under `src`. Each one is a complete ASP.NET Core Web API with NLog configured for a specific destination.

| Project | Target |
|---|---|
| `GHLearning.NLogSample.AppConsole` | Console and file |
| `GHLearning.NLogSample.AppElasticsearch` | Elasticsearch |
| `GHLearning.NLogSample.AppLoki` | Grafana Loki |
| `GHLearning.NLogSample.AppSeq` | Seq |
| `GHLearning.NLogSample.AppSentry` | Sentry |

## Key features

### Standardised API endpoints
- `LoggersController` with endpoints that write Error, Info, Warning, Debug and Trace logs
- `InfoController` that returns system information
- Health checks at `/live` and `/healthz`

### Documentation
- Swagger UI (`/swagger`), ReDoc (`/api-docs`) and Scalar (`/scalar/v1`) from `/openapi/v1.json`
- `.http` files for quick endpoint testing

### Development practices
- `.editorconfig` for consistent formatting
- CI with GitHub Actions
- Health monitoring and environment-specific configuration

## Getting started

Prerequisites: [.NET 11 SDK](https://dotnet.microsoft.com/download), plus the target system for the app you run (Elasticsearch, Loki, Seq or Sentry; see [ghlearning-easydocker](https://github.com/gordon-hung/ghlearning-easydocker)). Connection settings are in each project's `appsettings.json`.

```bash
dotnet build
dotnet run --project src/GHLearning.NLogSample.AppConsole
```

Call the `LoggersController` endpoints and check the output in the target system.

## Sources

- [NLog](https://github.com/NLog/NLog)
- [NLog.Extensions.Logging](https://github.com/NLog/NLog.Extensions.Logging)
- [NLog.Web](https://github.com/NLog/NLog.Web)
- [NLog.Targets.ElasticSearch](https://github.com/markmcdowell/NLog.Targets.ElasticSearch)
- [NLog.Targets.Loki](https://github.com/corentinaltepe/nlog.loki)
- [NLog.Targets.Sentry3](https://github.com/CurtisInstruments/NLog.Targets.Sentry)
- [NLog.Targets.Seq](https://github.com/datalust/nlog-targets-seq)

## For AI agents

See [AGENTS.md](AGENTS.md) for repository conventions and commands.
