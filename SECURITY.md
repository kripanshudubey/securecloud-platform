# Security Policy

## Scope

SecureCloud Platform is an educational engineering project and reference implementation. It is not a production service and must not be used to host sensitive workloads.

## Reporting a vulnerability

Do not publish credentials, exploit details involving third-party systems, personal data or other sensitive material in a public issue.

Use GitHub's private vulnerability reporting feature for this repository when available. Otherwise, contact the repository owner privately through their GitHub profile.

## Safe handling requirements

- Use synthetic data only.
- Never commit cloud credentials, API tokens, private keys, kubeconfigs or Terraform state.
- Use short-lived, least-privilege credentials for disposable lab resources.
- Scrub identifiers, secrets and sensitive values from logs and evidence.
- Treat all deployed resources as disposable and document teardown steps.

## Security claims

A control is not considered implemented merely because it is documented. Claims must be supported by reproducible configuration, test output or other reviewable evidence.
