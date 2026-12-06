# Deployment and CI/CD

- Run PR CI with the pinned toolchain and lockfile. Run the formatting, lint, typecheck, test, and build steps supported by the project. Record results per commit.
- Produce an artifact with a version or digest. Promote the same artifact across environments when the pipeline supports it and keep environment configuration outside the artifact.
- Scope CI tokens and secrets by job and environment. Prefer short-lived identities such as OIDC when supported. In GitHub Actions, pin third-party actions to full commit SHAs and check the source before updating.
- Document application and migration deployment order, schema compatibility, and data recovery. For hard-to-reverse schema changes, prepare a backup and verify the recovery path before deployment.
- After deployment, run health checks and smoke tests for important workflows. Monitor errors and record the artifact, environment, and results. Define rollout stop or rollback conditions in advance, including cases where the previous app version is incompatible with the new schema.

See [GitHub Actions secure use](https://docs.github.com/en/actions/reference/security/secure-use).
