# Contributing

Thanks for your interest in the Distributed Job Scheduler. This is a small,
focused project: a Spring Boot service that claims due jobs exactly once
across worker replicas using PostgreSQL row-level locking
(`SELECT ... FOR UPDATE SKIP LOCKED`), with at-least-once callback execution.

## Before you start

- For a bug or a feature idea, open an issue first so the change can be
  discussed before you invest time in it.
- Keep changes scoped: one concern per pull request.
- Callback execution is at-least-once by design. Proposals that assume
  exactly-once execution will need to reckon with retries, dead-lettering,
  and manual replay — callback endpoints are expected to be idempotent.

## Local setup

You need JDK 25, Docker (for PostgreSQL via Docker Compose and for the
Testcontainers-based integration tests), and OpenSSL.

```bash
git clone https://github.com/mhnuk2007/jobscheduler.git
cd jobscheduler

# PostgreSQL for local development
docker compose up -d postgres

# Local RSA key pair for JWT signing (gitignored, never commit these)
openssl genrsa -out jwt-private.pem 2048
openssl rsa -in jwt-private.pem -pubout -out jwt-public.pem

./mvnw spring-boot:run
```

See the README for the full Docker option, authentication details, and API
examples. Flyway applies schema migrations automatically on startup.

## Making changes

- Follow the existing code style and package structure.
- Add or update tests for behavior changes. Claiming, retry, dead-letter,
  and ownership-isolation behavior especially need coverage.
- Do not commit secrets, generated keys, or local configuration. New
  configuration should use environment-variable placeholders with safe
  local defaults documented in the README.
- Update the README when behavior, configuration, or API contracts change.

## Verifying your change

```bash
./mvnw test
```

Integration tests use Testcontainers, so a running Docker daemon is
required for the full suite. Please make sure the suite passes before
opening a pull request, and mention in the PR description what you ran.

## Pull requests

- Branch from `main` and keep the diff focused.
- Describe what changed, why, and how you verified it.
- Link the related issue if there is one.

## Reporting bugs

Open an issue with:

- What you did (job type, schedule, callback behavior)
- What you expected and what actually happened
- Relevant logs or run-history output, with tokens and secrets removed

## Security

Please do not open a public issue for a security vulnerability. Contact the
maintainer privately instead so a fix can be prepared before disclosure.

## License

By contributing, you agree that your contributions will be licensed under
the [Apache License, Version 2.0](LICENSE).
