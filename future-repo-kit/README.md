# Future Repository Quality Kit

Reusable starter files for projects maintained by [Hayat-array](https://github.com/Hayat-array).

**Purpose:** keep future Python, C++, and Node.js projects easier to understand, safer to share, and simpler to test.

## How to use

1. Create your GitHub repository with a descriptive name and a short description.
2. Copy `PROJECT_README_TEMPLATE.md` into your new repository as `README.md`. Replace **every** `<placeholder>` and remove features that are not implemented.
3. Copy `CONTRIBUTING.md` and `SECURITY.md` to the root and adapt project-specific instructions.
4. Copy `gitignore.template` as `.gitignore`, keeping only rules suitable for the project.
5. **Choose only the matching CI workflow** from `workflows/`, then copy it to `.github/workflows/ci.yml` in the new repository.
6. Run the same build/tests on your own machine before merging a PR.
7. Configure credentials in your hosting provider's secret management, never in source or CI logs.
8. Only connect your repository to Vercel when ready; ensure its production branch and preview settings are correct.

**This kit does not automatically modify future repositories.** GitHub does not automatically apply files placed in an ordinary profile repository to new repos.

## Repository release checklist

- [ ] README explains the real features, quick start, prerequisites, examples, and limitations.
- [ ] Source code is organized; no generated build output or environment secrets are tracked.
- [ ] Project tests run locally and in CI.
- [ ] CI has least-privilege permissions and doesn't deploy.
- [ ] A `.env.example` lists **only placeholders** for configuration keys (if needed).
- [ ] A LICENSE file is selected **only after** deciding the intended permissions.
- [ ] Security reporting and contribution guidance are included.
- [ ] Dependencies have been reviewed, with known vulnerabilities triaged.
- [ ] Deployed app is manually smoke-tested after an intentional production release.
- [ ] Screenshots, live demo, and release notes are added where useful.

## Important for Vercel

The workflows in this kit validate code only; they do not run `vercel deploy`. A GitHub PR may independently trigger a Vercel **preview build** when the repository is linked to Vercel. Always check preview and production branch configuration in Vercel. Merging to the configured production branch can trigger production deployment.

## Quality vs. gamification

Do not generate fake commits, stars, users, or PRs to raise third-party scores. Share genuinely useful work, maintain projects, fix user-reported issues, and contribute substantive changes upstream.
