# Security Policy

## Supported versions

Only the latest release on the `main` branch receives security fixes.

## Reporting a vulnerability

Please open a GitHub issue with the label `security`, or contact the
maintainer through the email on the GitHub profile. Do not include real
credentials, device serials, or internal network addresses in reports.

## Operational notes

- The web console has no built-in authentication. Run it on a trusted
  local network only; do not expose port 5000 to the public internet.
- Cloud device credentials are supplied at runtime and must never be
  committed to this repository.
- Use disposable test accounts for automated login flows.
