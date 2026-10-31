# Developer setup and troubleshooting

This page defines the onboarding target; commands become authoritative only after the workspace/setup issues implement and verify them. README should link the minimum quickstart. CONTRIBUTING should explain component discovery, focused tests, branch/PR workflow, agent use and review expectations.

Pin Node and pnpm versions and commit a lockfile. Document one clean-checkout path: install dependencies, copy a safe example environment file, start supporting containers/emulators, seed fixtures, run Nuxt and Storybook natively. Provide a Docker-only fallback and explain file-watcher/mount tradeoffs on Windows/macOS/WSL. Never require production credentials for normal development.

Use deterministic seeds and provider mocks for Maps/AI/email/Streetmix where practical. Explain which local services emulate Firebase and which behaviors need a hosted test environment. Include port conflicts, container health, database migrations, stale cookies, emulator connection and file watching in troubleshooting.

Validate setup on a fresh environment with an uninvolved contributor. Measure time to first useful page/story/test and record actual commands and prerequisites. Keep setup scripts, environment examples and wiki synchronized. See [AI assistance](AI-Assisted-Development) and [testing](Testing-and-Definition-of-Done).
