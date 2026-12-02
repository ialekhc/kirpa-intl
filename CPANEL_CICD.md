# cPanel CI/CD

The repository deploys the static Next.js export to cPanel automatically with GitHub Actions.

## Workflows

- **CI** runs a clean install, ESLint, and a production static build for pull requests and non-production branches.
- **Deploy to cPanel** runs the same checks for `main`, stores the exact build artifact, then hands it to a separate production job. That job checks SFTP connectivity, backs up the current public site, uploads the artifact over SFTP, and verifies the live pages.

The cPanel account does not provide shell access, so deployment intentionally uses SFTP instead of SSH commands or `rsync`.

## Required GitHub secrets

The workflow reads these encrypted repository secrets:

| Secret | Purpose |
| --- | --- |
| `CPANEL_SFTP_HOST` | cPanel server hostname or IP address |
| `CPANEL_SFTP_PORT` | SFTP port |
| `CPANEL_SFTP_USER` | cPanel/SFTP username |
| `CPANEL_SFTP_PASSWORD` | cPanel/SFTP password |
| `CPANEL_SFTP_KNOWN_HOSTS` | Verified SSH host-key line |

Secrets must never be committed to the repository.

## Release process

1. Create a branch and open a pull request.
2. Merge only after CI succeeds.
3. A push to `main` automatically starts the production deployment.
4. The workflow stores both the new build and a pre-deployment backup for 14 days.
5. Deployment succeeds only when the public homepage, Employers page, and Romania page exactly match the generated files. A failed production job can be rerun with its original build artifact.

The deployment preserves cPanel-managed `.well-known/` and `cgi-bin/` directories. Every generated file, including the hidden `.htaccess`, is uploaded on each release.

An authorized maintainer can redeploy the current `main` commit from **GitHub → Actions → Deploy to cPanel → Run workflow**.

If the configured endpoint is unreachable, the workflow can try the Kirpa website hostname on the standard SFTP port. SSH still requires a previously pinned cPanel host key and valid credentials. If neither connection works, check the SFTP endpoint and firewall with the hosting provider, or use the verified build artifact for a manual File Manager release.
