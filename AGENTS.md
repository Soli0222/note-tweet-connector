# Repository Notes

- Product and code-facing terminology should intentionally use `Twitter`, `Tweet`, and `tweet`.
- Do not use `X` as the service name in comments, docs, logs, test names, or user-facing prose.
- Keep literal protocol/header/API field names unchanged when they are externally defined, such as `X-Misskey-Hook-Secret`, `X-Upload-Content-Type`, and `x-twitter-webhooks-signature`.
- Keep `README.md` up to date.
- Before considering code changes complete, run both `go test ./...` and `golangci-lint run`.
- The output file `tmp.md` should be in Japanese.

## Local validation

- Use the Go version in `go.mod` and golangci-lint v2.16.0. Run `go mod tidy -diff`, `go test ./...`, and `golangci-lint run` from the repository root.
- Build with `CGO_ENABLED=0 go build -o note-tweet-connector ./cmd/note-tweet-connector`.
- For QA without external credentials, run `go test ./internal/misskey ./internal/twitter ./internal/notify`. These tests use loopback HTTP servers and test values rather than real accounts.
- Optionally run `lefthook install` to enable the pre-commit check.
