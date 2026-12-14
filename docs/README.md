# Engineering context

## About this repository

This repository contains `ExtensionsLoggerFactory`, the adapter from NServiceBus logging to Microsoft.Extensions.Logging. The adapter is deprecated starting with NServiceBus 10.2.

- `src/` — implementation and tests
- `.github/workflows/` — CI pipelines

## Start here

- [Extensions.Logging documentation](https://docs.particular.net/nservicebus/logging/extensions-logging) — understand the legacy adapter and when it is unnecessary
- [Core hosting](https://docs.particular.net/nservicebus/hosting/core-hosting) — use `AddNServiceBusEndpoint` for current Generic Host integration
- [Repository README](../README.md) — package overview and support links
- [Contributing](../CONTRIBUTING.md) — contribution process

## Upstream contracts

- [NServiceBus logging contract](https://github.com/Particular/NServiceBus/blob/master/docs/logging.md) — what logger factory Core provides and where that guarantee does not apply

## Decisions and rationale

- [Architecture and design decisions](decisions/)

Keep this index current when a canonical source is added, replaced, or retired; link, do not copy.
