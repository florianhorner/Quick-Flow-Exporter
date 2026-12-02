# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.4.18] - 2026-12-02

### Fixed

- bind to 127.0.0.1 by default and update default models (#84)

## [Unreleased]

### Security

- The AI proxy now binds to `127.0.0.1` by default instead of all interfaces, so server-configured provider keys are no longer reachable from the network (`getProxyHost` tests in `server/__tests__/proxy.test.ts`). Set `PROXY_HOST=0.0.0.0` to expose it deliberately.

### Changed

- Default models updated: Anthropic `claude-sonnet-5-5`, Bedrock `global.anthropic.claude-sonnet-5-5`, OpenAI `gpt-6.1-sol`, Gemini `gemini-3.8-flash`. Perplexity stays `sonar-pro`. Override with the existing `*_MODEL` env vars (`server/proxy.ts`, `docs/AI_PROXY_SETUP.md`).

## [1.4.17] - 2026-12-01

### Changed

- bump verify-claims workflow to v1.6 (#93)

## [1.4.16] - 2026-11-28

### Changed

- bump body-lint to v1.6 (#94)

## [1.4.15] - 2026-11-27

### Changed

- bump the lint-format group with 2 updates (#88)

## [1.4.14] - 2026-11-27

### Changed

- group minor and patch lint tooling updates (#87)

## [1.4.13] - 2026-10-27

### Fixed

- preserve Conductor lifecycle settings during migration (#60)

## [1.4.12] - 2026-10-27

### Fixed

- enforce supported Node releases during workspace setup (#76)

## [1.4.11] - 2026-10-27

### Changed

- enforce repository content rules (#70)

## [1.4.10] - 2026-10-27

### Fixed

- resolve tooling advisories and synchronize release versions (#75)

## [1.4.9] - 2026-10-26

### Changed

- migrate Tailwind CSS to v4 (#74)

## [1.4.8] - 2026-10-26

### Changed

- upgrade the DOM testing environment (#73)

## [1.4.7] - 2026-10-26

### Changed

- refresh React types, PostCSS and workflow pins (#72)

## [Unreleased]

### Changed

- Refresh development tooling and its transitive dependencies to resolve dependency audit findings.
- Keep release manifest and lockfile versions synchronized, with version checks and release regression coverage in CI.
- Migrate to Tailwind CSS 4.3.3 and its PostCSS plugin while preserving the existing colors, spacing, typography and class-based dark theme. The app now requires Chrome/Edge 111+, Safari 16.4+, or Firefox 128+.
- Upgrade jest-dom to 7.0.1 and jsdom to 30.0.1. Declare the DOM testing peer and the supported Node runtime range.
- Update PostCSS, React types, setup-node and the PR proof workflow. Align the React manifest range with the already installed React/React DOM 19.2.8 pair.

## [1.4.6] - 2026-10-05

### Changed

- run the commit check from this repository (#68)

## [1.4.5] - 2026-09-09

### Changed

- bump vitest from 4.1.9 to 4.1.11 (#65)

## [1.4.4] - 2026-08-24

### Changed

- bump prettier from 3.8.2 to 3.8.4 (#48)

## [1.4.3] - 2026-08-21

### Changed

- add the issue-body gate and move the pin to v1.5 (#59)

## [1.4.2] - 2026-08-21

### Changed

- adopt the shared editorial gate for PR bodies (#58)

## [1.4.1] - 2026-08-13

### Changed

- refresh green dependency updates (#57)

## [1.4.0] - 2026-06-20

### Added

- Hosted demo mode: the Vercel deployment now ships bundled example flows (`VITE_DEMO_MODE=true`), so you can explore the graph, export formats, and diff workflow without an AI provider key. AI-backed actions are gated with a clear "Load example" path instead of failing.
- One-command local dev: `npm start` runs the UI and AI proxy together via `concurrently`, replacing the previous two-terminal setup.
- Build-configurable browser-extension target via the `EXPORTER_BASE_URL` env var (baked in at extension build time).

### Changed

- When the local AI proxy is unreachable, the app now shows a clear "proxy is not reachable" hint pointing at `npm start`, and only reports it as missing for 404/405/SPA-HTML/network responses — genuine 4xx/5xx now surface their real status instead of being masked.
- The proxy port is derived from `PORT` then `PROXY_PORT`, validated as an integer in the valid TCP range (rejects values like `0.9` that would otherwise bind a random port).

## [1.3.4] - 2026-04-19

### Security

- Removed dead AI provider domains from CSP `connect-src` — the SPA never calls these directly, and their presence silently permitted future direct browser-to-AI calls that would bypass the proxy and expose user API keys
- Added `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload` to enforce HTTPS
- Added `Referrer-Policy: strict-origin-when-cross-origin` to limit referer leakage
- Added `Permissions-Policy` disabling camera, microphone, geolocation, and payment access

## [1.3.3] - 2026-04-14

### Security

- Fixed rate-limit bypass via forged `X-Forwarded-For` header when `TRUST_PROXY=true`: proxy now uses the last (proxy-appended) segment instead of the first (client-controlled, forgeable) segment. Extracted as `extractTrustedIp()` with 7 regression tests.
- Moved Gemini API key from URL query parameter (`?key=...`) to `x-goog-api-key` request header, preventing key exposure in server access logs and CDN caches.
- Guarded `RATE_LIMIT` env var against `NaN`: invalid strings now fall back to the default of 20 rather than silently disabling the rate limiter.
- Added `Retry-After: 60` header on 429 responses so clients know when to retry.

## [1.3.2] - 2026-04-12

### Added

- You can now deploy Quick Flow Exporter to Vercel with zero config — `vercel.json` sets up the build command, output directory, and SPA rewrites so every route resolves correctly

### Security

- Fixed rate limit bypass via forged `X-Forwarded-For` header when `TRUST_PROXY=true`, and restored correct per-client limiting behind multi-hop proxy chains via configurable trusted hop depth (`server/proxy.ts`)

## [1.3.1] - 2026-04-07

### Added

- Component tests for DiffPhase, ExportPhase, PastePhase, and ThemeContext (159 tests total)
- ThemeContext test suite covering localStorage persistence, system preference detection, toggle cycle, and error boundary

### Changed

- Blue (#2563EB / `blue-600`) replaces cyan/teal accent colors across every component
- Red-only and green-only status signals in DiffPhase replaced with amber (removed) and blue (added) so states are distinguishable without color
- "NO CHANGES" state and success badges now include shape indicators (✓ checkmark) paired with color
- Nav buttons, Compare Flows button, bookmarklet link, and CTA buttons updated from cyan to blue
- Dot-grid background updated from cyan-500 to blue-600
- Icon buttons in StepCard and GroupCard enlarged to 36×36px minimum touch target (WCAG 2.5.5)
- FlowGraph close button gains `aria-label` for screen reader access
- Back and New Diff links gain `focus-visible:ring` keyboard focus indicators
- Error banners gain ⚠ icon prefix for non-color error signal

## [1.3.0] - 2026-03-30

### Added

- Light mode with theme toggle in the header (cycles light / dark / system)
- ThemeProvider context (`src/context/ThemeContext.tsx`) with localStorage persistence and `prefers-color-scheme` detection
- Inline theme initialization script in `index.html` to prevent flash of wrong theme on page load
- Chrome/Edge browser extension (Manifest V3) for one-click flow extraction
  - Popup UI with Extract, Copy to Clipboard, and Open in Exporter actions
  - Background service worker for opening the exporter app with extracted data
  - Generated PNG icons (16/48/128 px) with cyan lightning bolt
- `npm run build:extension` script using esbuild to bundle extension to `extension/dist/`
- `scripts/generate-icons.mjs` for programmatic extension icon generation

### Changed

- Tailwind config now uses `darkMode: 'class'` strategy
- All 12 component files updated with `dark:` variant classes alongside new light-mode base classes
- FlowGraph step type colors now have separate light and dark palettes
- Body gradient and dot-grid pattern in `index.css` are now theme-aware via `html.dark` selector

## [1.2.0] - 2026-03-30

### Added

- Multi-provider support: OpenAI, Google Gemini, and Perplexity alongside existing Anthropic and AWS Bedrock
- Provider selector in the UI — switch providers without restarting the proxy
- Per-request provider override — a single proxy instance can serve all providers simultaneously
- OpenAI-compatible shared caller (used by both OpenAI and Perplexity providers)
- Google Gemini provider via the Generative Language API
- Configurable models per provider via environment variables (OPENAI_MODEL, GEMINI_MODEL, PERPLEXITY_MODEL)
- Provider preference persisted in localStorage
- Full environment variable reference table in README
- Health endpoint now returns available providers list

### Changed

- Provider selection is now dynamic per-request (was fixed at server startup)
- Health endpoint returns `defaultProvider` and `providers` array (was `provider` string)
- API key prompt in UI now shows provider-specific placeholder text
- "Change key" link replaced with "Settings" link that opens full provider configuration

## [1.1.1] - 2026-03-29

### Added

- Pre-commit hooks with husky and lint-staged (eslint --fix + prettier --write on staged files)
- Explicit `prettier --check` and `tsc --noEmit` CI steps in GitHub Actions workflow
- `format:check` and `typecheck` npm scripts
- `.git-blame-ignore-revs` to skip formatting commit in git blame
- Prettier as an explicit devDependency (was previously npx-only)

### Changed

- Prettier config: `singleQuote: true`, `trailingComma: "es5"` (aligned to project standard)
- All source files auto-formatted with updated prettier config

## [1.1.0] - 2026-03-28

### Changed

- Rebranded from QuickSuite/QS to Quick Flow across all user-facing text
- Rewrote diff engine with keyed matching for accurate duplicate-title handling
- Extracted proxy utilities into `server/proxy-utils.ts` for cleaner separation
- Simplified component code across all phases
- Removed emoji from all UI elements, replaced with text labels
- Left-aligned content layout (was centered-everything)

### Fixed

- Diff matching now correctly handles steps with identical titles
- Removed raw HTML injection (XSS surface) in diff output
- Hardened proxy server input validation and error handling
- Rate limiter now uses remoteAddress by default (TRUST_PROXY opt-in)
- Bookmarklet uses textContent instead of document.write (XSS fix)
- Fixed .env.example VITE\_ prefix that would leak API keys in build

### Added

- Input length validation on proxy request fields
- Consistent focus ring styles across paste and diff textareas

## [1.0.0] - 2026-03-27

### Added

- Initial release
- AI-powered parsing of raw Quick Flows editor content via local proxy
- Support for all 10 Quick Flows step types (Chat Agent, General Knowledge, Web Search, UI Agent, Create Image, Quick Suite Data, Dashboards & Topics, Application Actions, User Input Text, User Input Files)
- Reasoning Group instruction extraction (second-pass AI parse for group metadata)
- Visual flow review and editing — reorder steps, edit prompts, adjust settings inline
- Interactive React Flow graph (DAG) with color-coded nodes by step type, dashed `@reference` edges, and subgraphs for reasoning groups
- Flow diffing — side-by-side comparison of two raw flow versions with word-level inline diffs
- Markdown export with full prompt text, tables, and step summaries
- Mermaid export (`flowchart TD`) that renders in GitHub, Quip, and mermaid.live
- JSON export for version control and re-import
- Export history with localStorage persistence (last 20 exports)
- One-click bookmarklet for extracting flow content from the Quick Flows editor
- AI proxy server with Anthropic (claude-sonnet) and AWS Bedrock support
- Rate limiting (20 req/60s per IP), input validation, CORS, and XSS hardening
