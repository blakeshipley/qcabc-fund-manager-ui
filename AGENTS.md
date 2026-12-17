# Goal
Keep the QCABC fund manager UI accurate and safe for deposits, redemptions, portfolio tracking and shareholder reporting. Preserve wallet connectivity, transaction safeguards and monetary precision.

# Context
- Scaffold-ETH 2, Next.js 14 App Router, strict TypeScript, Tailwind CSS and DaisyUI. Use Node.js >=18.18.0 and Yarn 3 workspaces.
- The app lives in `packages/nextjs/`. It uses wagmi, viem and RainbowKit on Base Sepolia and local Foundry, with GraphClient for indexed fund data.
- Companion contracts live in `qcabc-fund-manager`. See `CLAUDE.md` for architecture and style details.
- From the root, install with `yarn` and start development with `yarn start`. `yarn dev` is available only inside `packages/nextjs/`.
- Use `yarn next:format` for formatting, `yarn gc-dev` for GraphClient development and `yarn gc-build` to regenerate the client.

# Success criteria and verification
- Deliver the requested behavior, preserve existing flows and keep unrelated changes out of the diff.
- Review your own code and aim for efficient code that isn't needlessly large.
- Run `yarn next:check-types` and `yarn lint` from the root. CI requires `yarn lint --max-warnings=0`.
- Run `yarn next:build` when relevant and any existing checks for the affected area.
- Verify affected wallet, network, admin, stale-data and transaction behavior under safe local or mocked conditions.
- Report what changed, what passed and anything you could not verify.

# Design

- Match the design effort to the task. Small tweaks stay consistent with nearby UI. For a new page, section or redesign, aim for a polished result that fits this project's audience, and follow any direction Blake approved in mockups.
- Use the project's own tokens, styles and components in `packages/nextjs/components/`. Reuse or extend an existing component before creating a new one, and put anything used twice into that folder.
- Keep colors, type and spacing in `packages/nextjs/styles/globals.css` and `packages/nextjs/tailwind.config.js`, not hard-coded in pages. Keep it accessible: readable contrast, keyboard and focus states, responsive on mobile.
- For visible UI changes, check desktop and mobile screenshots before finishing.

# Hard constraints
- Never read real `.env` or credential files. Never print or commit secrets or API keys. Never access, copy, move or modify signing keys.
- No new tests, CI workflows, or dependencies unless asked.
- Keep monetary values at the correct decimal precision. USDC uses 6 decimals.
- Never weaken admin address restrictions, oracle staleness checks, wallet connection or network requirements.
- Do not merge, deploy or push to an auto-deploying branch without Blake's go-ahead. Merging to `main` can deploy the Vercel app.
- Do not run `yarn vercel` or `yarn vercel:yolo` unless Blake explicitly asks to deploy.

# Delivery
- `ship_mode: pr`. Open a PR against `main` and wait for Blake.
- Commit directly to `main` only when Blake explicitly requests it for the task and verification passes.

# Repo-specific notes
- `GET /api/portfolio` can call `walletClient.writeContract` to execute `setPortfolioValue` on-chain. Never use it as a read-only smoke check.
- Follow App Router conventions, use explicit TypeScript parameter and return types, and let Prettier handle formatting and import order. Use `~~/` for local imports.
- Use PascalCase for components, camelCase for functions and variables, Zustand for global state and hooks for component state. Handle errors with try/catch and toast notifications.
