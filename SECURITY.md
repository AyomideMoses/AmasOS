# Security Policy

Security is a core requirement of AmasOS.

## Reporting vulnerabilities

Do not publish credentials, exploit details, or private user data in public
issues. Report suspected vulnerabilities privately to the repository owner.

## Repository security rules

- Never commit API keys, tokens, passwords, private keys, or `.env` files.
- Never commit personal journals, financial records, or production databases.
- Use least-privilege credentials.
- Validate and authorize requests on the server.
- Avoid logging secrets or sensitive personal information.
- Review dependencies and security updates.
- Treat backups and exports as sensitive data.

## Application security

Authentication, authorization, session management, input validation,
encryption, audit logging, rate limiting, and backup recovery must be
designed and tested before production deployment.
