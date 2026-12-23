# ghlearning-nlog-sample

[![.NET](https://github.com/gordon-hung/ghlearning-nlog-sample/actions/workflows/dotnet.yml/badge.svg)](https://github.com/gordon-hung/ghlearning-nlog-sample/actions/workflows/dotnet.yml) [![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/gordon-hung/ghlearning-nlog-sample)

[English](README.md) | **繁體中文**

## 目的與範圍

示範在 ASP.NET Core 中整合 **NLog** 與多種記錄目標的教學專案。包含五個示範應用程式，分別示範如何把 NLog 輸出送到不同系統：主控台／檔案、Elasticsearch、Loki、Seq 與 Sentry。

## 儲存庫結構

所有示範專案都位於 `src` 下，每個都是完整的 ASP.NET Core Web API，並針對特定目標設定 NLog。

| 專案 | 記錄目標 |
|---|---|
| `GHLearning.NLogSample.AppConsole` | 主控台與檔案 |
| `GHLearning.NLogSample.AppElasticsearch` | Elasticsearch |
| `GHLearning.NLogSample.AppLoki` | Grafana Loki |
| `GHLearning.NLogSample.AppSeq` | Seq |
| `GHLearning.NLogSample.AppSentry` | Sentry |

## 主要功能

### 標準化 API 端點
- `LoggersController`：寫入 Error、Info、Warning、Debug、Trace 等級記錄的端點
- `InfoController`：回傳系統資訊
- 健康檢查端點 `/live` 與 `/healthz`

### 文件
- Swagger UI（`/swagger`）、ReDoc（`/api-docs`）與 Scalar（`/scalar/v1`），來源為 `/openapi/v1.json`
- `.http` 檔可快速測試端點

### 開發實務
- `.editorconfig` 統一程式碼格式
- GitHub Actions CI
- 健康監控與各環境設定管理

## 快速開始

需求：[.NET 11 SDK](https://dotnet.microsoft.com/download)，以及要執行的應用程式對應的目標系統（Elasticsearch、Loki、Seq 或 Sentry；可參考 [ghlearning-easydocker](https://github.com/gordon-hung/ghlearning-easydocker)）。連線設定位於各專案的 `appsettings.json`。

```bash
dotnet build
dotnet run --project src/GHLearning.NLogSample.AppConsole
```

呼叫 `LoggersController` 的端點，並在目標系統中查看輸出。

## 參考來源

- [NLog](https://github.com/NLog/NLog)
- [NLog.Extensions.Logging](https://github.com/NLog/NLog.Extensions.Logging)
- [NLog.Web](https://github.com/NLog/NLog.Web)
- [NLog.Targets.ElasticSearch](https://github.com/markmcdowell/NLog.Targets.ElasticSearch)
- [NLog.Targets.Loki](https://github.com/corentinaltepe/nlog.loki)
- [NLog.Targets.Sentry3](https://github.com/CurtisInstruments/NLog.Targets.Sentry)
- [NLog.Targets.Seq](https://github.com/datalust/nlog-targets-seq)

## 給 AI agent

儲存庫慣例與指令請見 [AGENTS.md](AGENTS.md)。
