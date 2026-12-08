# eco-marine-command-center

A typed command-center engine with explicit domain commands, validation, and an execution history.

## Domain

This repository implements marine operations behavior around vessels and port-event records.

## Run

```powershell
go run ./cmd/demo
```

## Validate

```powershell
gofmt -w .
go vet ./...
go test ./...
go build ./...
```

## Architecture

- Typed domain model
- Explicit validation and invariants
- Deterministic core logic
- Command-line demonstration
- Unit tests
- GitHub Actions CI
