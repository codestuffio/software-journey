# Security

Do not post secrets, private source, or exploit details in a public issue. Use this repository's **Security → Advisories → Report a vulnerability** form (GitHub private vulnerability reporting, once enabled by maintainers).

## External AI providers

This project calls external AI providers when explicitly invoked:

- `explain` sends approved excerpts to **OpenAI** (`packages/explanations`).
- The release workflow sends approved excerpts to **Anthropic** (`apps/cli/src/journey-release.ts`).

Review excerpts carefully before approving them to ensure no credentials or sensitive private source code leave your environment.

## Repository ingestion

Repository ingestion must treat filenames, symlinks, Git configuration, source text, and documentation as untrusted input. It must not run analyzed code or repository hooks. The first ingestion specification includes resource limits and path containment checks.
