# Security Policy

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub:
**Security → Report a vulnerability** on this repository
(https://github.com/oceanicpatterns/snowflake-dbt-tests/security/advisories/new).

Do not open a public issue for security problems.

## Credentials

No credentials are stored in this repository. The Snowflake target reads all
connection settings from environment variables and authenticates with a
key pair; keep the private key outside the repo (`*.p8`, `*.pem` and `*.key`
files are git-ignored).
