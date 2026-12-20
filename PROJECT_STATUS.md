# FINOS-Core project status

## What it is

A local settlement engineering demo with fictional accounts and funds. It shows how a retried transfer commits once, stays balanced, and reaches the downstream flow projection even after an interruption.

## Stack and layout

- React 19, Vite, and Tailwind in `src/`.
- Java 21 and Spring Boot 4 services, PostgreSQL 16 migrations, and integration tests under `backend/src/`. Kafka delivers settlement events, and Redis optionally caches receipts.
- Playwright browser tests in `tests/browser/` and the HTTP smoke test in `scripts/`.

## How to run and test

- Windows x64 with PowerShell 7.2+. Run `./Setup-FINOS.ps1`, then `./Start-FINOS.ps1`. The desk opens at `http://127.0.0.1:5173/`.
- Run `./Test-FINOS.ps1 -BrowserChannel msedge -LiveFx` for backend, HTTP, browser, build, and live FX checks. Omit `-LiveFx` when offline.
- For the containerized stack, see [DOCKER.md](DOCKER.md).

## Done

- The README documents paired journal entries, durable retry receipts, Kafka outbox delivery and inbox deduplication, Redis fallback, timestamped FX quotes, and a recorded walkthrough.
- Updated Vite to 6.4.6 and increased Maven download retries in the Docker build after the checks on `157dd21` failed. See [GitHub Actions](https://github.com/Ricoo05/finos-core/actions) for verification.
- Fixed native Windows Kafka startup and restart by preparing retired snapshots for cleanup and disabling log compaction. The smoke test waits for projection recovery.
- Verified the native Windows suite with 13 backend tests, the HTTP smoke test, 8 Edge browser tests, and a production frontend build.
- Docker CI restores and prepares the Maven repository on the runner, then compiles the backend image offline from that repository.
- Latest verified commit on `main` is [`21bf223`](https://github.com/Ricoo05/finos-core/commit/21bf223c680741151d21d7192c79002f3cc679e8).
- All four GitHub checks passed — Verify, Docker, Java/Kotlin CodeQL, and JavaScript/TypeScript CodeQL.

## In progress

- None.

## Next

- None.

## Known limits

Local demo with one PostgreSQL primary, one Kafka broker, and no user authentication. Account locks serialize writes to hot accounts. The FX provider updates daily. Core CI disables external FX calls.
