# Contributing Guide

Thank you for your interest in contributing to **Solv**! Community contributions—including bug fixes, attack corpus cases, documentation improvements, and feature proposals—are warmly welcomed.

## Governance & Merge Policy

- **Open to Fork & Pull Request:** Anyone may fork this repository, run and test it locally under the terms of [`LICENSE`](./LICENSE), and submit a Pull Request (PR).
- **Maintainer-Only Merge:** Review, approval, and merging into `main` (or any release branch) are **strictly restricted to the project owner / lead maintainer (`@maziazi`)**.
- All PRs must pass automated CI checks (`commit-lint`, `rustfmt`, `clippy`, `test`, `cargo-deny`, `secret-scan`, `forbidden-files`, `healthz smoke`, and `docker-build`) before being considered for merge.

---

## How to Contribute (Fork & PR Workflow)

1. **Discuss First (for Major Changes):**
   Before investing time in a large feature, architectural change, or policy/scoring change, please open an **Issue** to discuss the proposal and confirm alignment with [`docs/PLAN.md`](./docs/PLAN.md) and [`docs/SPEC.md`](./docs/SPEC.md).

2. **Fork the Repository:**
   Click **Fork** on GitHub to create your own copy under your account.

3. **Clone & Create a Feature Branch:**
   ```bash
   git clone https://github.com/<your-username>/solv.git
   cd solv
   git checkout -b feat/short-description
   ```
   *(Use descriptive branch prefixes such as `feat/`, `fix/`, `docs/`, or `refactor/`.)*

4. **Install the Local Commit-Message Hook:**
   CI enforces [Conventional Commits](https://www.conventionalcommits.org/) via `tools/check_commit_msg.sh`. Install the local hook so invalid subjects are caught before pushing:
   ```bash
   printf '#!/usr/bin/env bash\nexec bash tools/check_commit_msg.sh "$1"\n' > .git/hooks/commit-msg
   chmod +x .git/hooks/commit-msg
   ```

5. **Make Your Changes:**
   - Keep PRs focused on a single concern (one PR, one capability).
   - Follow the project's rules in [`AGENTS.md`](./AGENTS.md) and [`docs/WORKFLOW.md`](./docs/WORKFLOW.md).
   - Add or update unit/integration tests where applicable. `cargo test` must pass **offline** with no network credentials.
   - Never commit API keys, tokens, secrets, `.env`, or `solv_state.json`.
   - Never state a numeric claim above its verified evidence label (`PROVEN`, `MEASURED`, `CITED`, `UNPROVEN`).

6. **Verify Locally Before Opening a PR:**
   ```bash
   cargo fmt --all -- --check
   cargo clippy --all-targets --all-features -- -D warnings
   cargo test
   bash tools/check_commit_msg.sh "<your PR title>"
   ```
   *(If you modified `frontend/`, also run `pnpm --dir frontend build` and `pnpm --dir frontend lint`.)*

7. **Follow Conventional Commits:**
   Your PR title and every commit subject must be lowercase, imperative, ≤ 72 characters, with no trailing period, using the allowed types (`feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `ci`, `build`, `chore`, `revert`) and optional scopes (`state`, `score`, `policy`, `reason`, `tier1`, `tier2`, `bureau`, `api`, `receipt`, `web`, `attack`, `bench`, `spec`, `plan`, `deps`):
   ```text
   feat(tier1): add cloudflare clef-flash client behind trait
   fix(policy): block before cap check so safety cannot be outranked
   docs(spec): clarify score decay rules
   ```
   **Important:** Do not include issue numbers (like `(#12)`) in the PR title. Put `Closes #12` in the PR description instead.

8. **Push & Open a Pull Request:**
   Push your branch to your fork and open a PR targeting `main`. Include a clear summary of the change and screenshots or recordings for any UI updates.

---

## Review & Merge Process

- Automated CI checks will run on your PR.
- The maintainer (`@maziazi`) will review your code and may request changes.
- Once approved and all checks are green, the maintainer will merge your PR using **Squash and Merge**.

---

## Intellectual Property & Contribution Licensing

Solv is licensed under the **Functional Source License, Version 1.1, Apache 2.0 Future License (`FSL-1.1-Apache-2.0`)** to encourage open collaboration and internal adoption while protecting the project from competing commercial clones.

To protect the project's intellectual property and ensure smooth distribution across all platforms (including source releases, cloud deployments, and future Apache 2.0 conversion):

By submitting a Pull Request or other contribution to this repository, you represent and agree that:

1. **Original Work & Right to Submit:** Your contribution is your original creation, or you have the legal right and authority to submit it under these terms.
2. **Contribution License Grant:** You retain copyright to your individual contribution, and you grant the project owner (`@maziazi` and the `maziazi-labs` organization) a perpetual, worldwide, non-exclusive, royalty-free, irrevocable license to use, reproduce, modify, distribute, sublicense, and commercialize your contribution as part of this project under the repository's current license ([`./LICENSE`](./LICENSE)) or any future license chosen by the project owner.
3. **No Obligation to Merge:** Submitting a PR does not obligate the maintainer to accept or merge the contribution.

If you do not agree with these terms, please do not submit a Pull Request.

---

## Code of Conduct

Be respectful, constructive, and technical in all issues, discussions, and code reviews.
