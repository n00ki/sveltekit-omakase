# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.2] - 2026-12-26

### Changed

- Update dependencies
- Replace deprecated Svelte `{@const}` tags in the sidebar, settings navigation and theme tabs

## [2.1.1] - 2026-12-10

### Changed

- Update dependencies
- Enforce the Node.js version from `engines` with pnpm `engineStrict`
- Stop pinning bits-ui to an exact version

## [2.1.0] - 2026-11-21

### Added

- `passwordrules` hints on new-password fields so password managers generate passwords that pass validation
- Autofocus for authentication and recovery code inputs, with focus restored after a failed attempt

### Changed

- Update dependencies
- Refresh shadcn-svelte components and theme to the nova style with a proportional radius scale
- Replace `clsx` and `tailwind-merge` with `cn`
- Import Better Auth from `better-auth/minimal`
- Align config with `sv create`: hosted MCP servers, env variable descriptions, forced runes mode, and Prettier in `pnpm lint`
- Rename the `--sidebar-background` theme variable to `--sidebar`
- Reset the two-factor setup modal after its close animation finishes

### Removed

- Unused `sleep` utility and `--destructive-foreground` theme variable

## [2.0.0] - 2026-10-17

### Changed

- Migrate to SvelteKit 3, extend `$app/tsconfig`, and update dependencies
- Replace `$lib` and custom `$` aliases with `#` subpath imports in `package.json`
- Declare runtime environment variables in `src/env.ts` and use `$app/env/private` and `$app/env/public` imports
- Update remote queries and enhanced forms for SvelteKit 3
- Use canonical Tailwind class syntax across components and email templates

### Fixed

- Remove duplicate Tailwind utilities and conflicting dropdown inset padding

## [1.1.0] - 2026-09-18

### Changed

- Update dependencies
- Share keyed form setup through `useRemoteForm` and simplify password and profile form resets
- Include pnpm build approvals and workspace configuration
- Update CI actions and pnpm
- Sort Tailwind classes across UI components

### Fixed

- Show a validation message when two-factor verification is locked and restart sign-in after too many attempts
- Add missing two-factor lockout fields to the initial database schema

### Removed

- `engine-strict`, allowing installation on other Node.js versions with a warning

## [1.0.0] - 2026-06-21

### Added

- v1.0.0 relaunch release for the opinionated SvelteKit Omakase starter kit
- Svelte 5 and SvelteKit foundation with TypeScript, TailwindCSS v4, shadcn-svelte primitives, and theme mode support
- Better Auth email/password auth, Google OAuth, password reset, session handling, and protected route guards
- Two-factor authentication setup, recovery codes, and challenge gates for sensitive routes and forms
- Remote Functions for forms, queries, and commands, backed by Valibot schemas, preflight validation, rate limiting, and flash messages
- Drizzle ORM models, queries, and migrations for LibSQL/Turso
- Dashboard, profile settings, appearance settings, password settings, and account security flows
- Direct Cloudflare R2 uploads with named policies, validation, and signed upload requests
- Transactional email through Resend and Better Svelte Email templates
- Central app config, user-facing messages, route metadata, and SEO/social head tags
- Playwright, Vitest, ESLint, Prettier, import sorting, simple-git-hooks, architecture docs, and agent guidance
