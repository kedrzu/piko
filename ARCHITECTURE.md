# piko architecture

piko is a desktop app (macOS and Windows) that gives people who don't program the agent setup developers build
for themselves: an agent that works in their projects, browses the web in its own browser, runs on schedules and keeps
what it learns about them in plain files. A background daemon of ours does all of that and serves it over a local port;
the desktop app is a thin client of it, and a phone companion will be another. The product design, with every decision
and its reason, is in `docs/design/piko/`.

## Stack

- **Runtime and package manager:** Bun, with Bun workspaces.
- **Language:** TypeScript, ESM; Rust for the desktop shell's native side.
- **Framework packages:** `@nzyme/*` (dependency injection, logging, validation, i18n, Vue utilities), built from
  source from the `nzyme/` git submodule.
- **Build orchestration:** Nx, without a daemon, with its cache in each worktree.
- **Frontend:** Nuxt 4 and Vue as a static SPA, SCSS with CSS modules, reka-ui, Storybook.
- **Desktop shell:** Tauri 2, showing the app's static build in a native window.
- **Daemon:** a Bun process listening on `127.0.0.1` only.
- **Design:** in Pen, in `piko.pen` at the repo root; the product design and its decisions are in
  `docs/design/piko/`.

## Packages

|Package|Path|Owns|
|-|-|-|
|`@piko/common`|`packages/common`|Contracts the daemon and its clients share: the daemon's address, the shapes it serves, the languages the product ships. No dependency on either side.|
|`@piko/daemon`|`packages/daemon`|The background service: sandbox, agent engine (OpenCode), schedules, the agent's browser, plugins, sign-ins. Runs whether the app is open or not. Today: a `/status` endpoint.|
|`@piko/ui`|`packages/ui`|Vue components, their stories and component specs, the design tokens and global styles. No routes and no daemon access.|
|`@piko/app`|`packages/app`|The Nuxt app: screens by feature, routes, the IoC container and the services that talk to the daemon.|
|`@piko/desktop`|`packages/desktop`|The Tauri shell around the app's build and its native commands.|
|`@piko/e2e`|`packages/e2e`|Playwright tests of the built app, and the screen harnesses.|
|`@piko/cli`|`packages/cli`|The repo's developer CLI, `bun piko …`: the `secrets` commands (the provider over `@piko/secrets`) and the `pen` commands. Bun runs it from source.|
|`@piko/secrets`|`packages/secrets`|The secret declarations (`src/secrets.ts`, declarations only), and the Bitwarden store keyed by `PIKO_ENV`. No TypeScript reads a secret at runtime yet; when one does, it calls `loadSecretsConfig(container, [container.resolve(PikoSecretStore)])` from `@nzyme/secrets`. Today only external tools (Tauri, `codesign`, `gh`, CI) read them, through `bun secrets run` or job `env`.|

## Builds

TypeScript packages that are not Vue (`common`, `daemon`) compile with `tsgo --build` into `dist/`, from a hand-written
`tsconfig.esm.json`; `nzyme monorepo` generates each `tsconfig.json` with its project references. Their `exports` map
`./*.js` to `dist` for `import` and to `src` under the `source` condition, so a consumer resolves the built code and an
editor jumps to the source. The daemon runs from `dist` (`start`) or from source under `bun --watch` (`dev`).

The Vue packages are not emitted: `ui` exports its sources and is type-checked by `vue-tsc`, and `app` is type-checked by
`nuxi typecheck` and built with `nuxt generate` into `.output/public`, which is what the desktop shell loads.

## App and UI

- **Rendering:** a SPA (`ssr: false`). Every screen lives inside the desktop shell, so nothing is public or indexed.
- **Routes** are declared only in `packages/app/app/router.options.ts`; a file Nuxt would route fails the build. Nothing
  is auto-imported or auto-registered, and `@/` (the app's root) is the only alias.
- **Services:** `plugins/iocPlugin.ts` creates the one IoC container; every other plugin states
  `dependsOn: ['ioc-plugin']`. The daemon's address reaches the app as `runtimeConfig.public.daemonUrl`, built from
  `@piko/common`.
- **Components** live in `packages/ui`. Each has a story per state, run as a Vitest browser test in Chromium by
  `bun run test:stories`, with axe failing a story on any WCAG 2.2 AA violation. Tokens are in
  `packages/ui/src/styles/tokens.scss`, injected into every SCSS block of the repo's packages by `viteShared.ts`, which
  the app, Storybook and Vitest share.
- **Languages:** Polish and English (`APP_LANGUAGES` in `@piko/common/appLanguages.js`); every `.loc.yaml`
  key has both. The app's `LanguageStore` starts with the first of them among the system's preferred languages, English
  when neither is, and `AppLanguageContext` gives it to every translating service, `<html lang>` and reka-ui. Storybook
  switches the language from its toolbar. Text goes through `@nzyme/i18n` (`.loc.yaml` compiled by
  `bun run localise`); Poland is the first market (design D7, D32).
- **Env files:** the app's `.env` and `.env.<ENV>` are gitignored and baked into the build, so its `package.json` hashes
  them into the build's cache key (`appEnvironment`), and `scripts/nxInputs.test.ts` guards that.

## Desktop shell and daemon

- The daemon ships inside the app as a Tauri sidecar (`bundle.externalBin`). `bun nx run @piko/daemon:sidecar`
  builds it with `tsgo --build`, then compiles `dist/main.js` into one executable with `bun build --compile`
  (`scripts/bundleDaemonSidecar.ts`), named `binaries/piko-daemon-<target triple>` for the machine it runs on.
- A release build of the shell fetches Lima (`scripts/fetchLima.ts`), runs the app's and the sidecar's builds, bundles
  them, and starts the daemon when the app starts (`src-tauri/src/daemon.rs`). The daemon keeps running after the app
  quits; when one already holds the port, the new one exits and the app talks to the running one.
- The shell discards the daemon's output (stdio to null: a pipe would break once the app quits). The daemon writes its
  log to the console and to `logs/daemon.log` in the folder above `PIKO_LIMA_HOME` (`~/.piko/logs`),
  moved to `daemon.log.1` on start once over 10 MB (`DaemonLoggerTransport`).
- The compiled daemon reads nothing beside its source: the agent's Containerfile is embedded (a Bun text import), and
  Lima comes from the app. On macOS the bundle carries `limactl` and its `share/lima` as resources
  (`tauri.macos.conf.json`), and the shell passes their folder as `PIKO_LIMA_DIR`; in development it defaults
  to `packages/daemon/vendor/lima`. `limactl` must keep the `com.apple.security.virtualization` entitlement it ships
  with, or Lima's vz driver cannot start the VM: the ad-hoc signed bundle leaves it as is, and a signing setup must
  re-sign it with that entitlement.
- The bundled plugins (design D36) come from the app the same way: the bundle carries `packages/daemon/plugins` as a
  resource on every platform (`tauri.conf.json`), passed as `PIKO_PLUGINS_DIR`, which in development defaults to
  that folder (empty for now; the tests' plugins are in `packages/daemon/src/plugins/fixtures`). The person's own
  plugins are folders in the data root's `plugins/` (design D40).
- The daemon keeps its plugin state in the data root's hidden `.piko/`: `plugins.json` (installed bundled
  plugins), copies of the installed bundled plugins and `skills/<plugin>:<skill>/` copies of every installed plugin's
  skills (`PluginService`). The container mounts it a second time read-only, so the agent reads it but cannot change it.
  The plugins' programs live on the `piko-env` volume (`PluginEnvironment`). The agent reaches the daemon through
  the `piko` CLI in its image, which calls the sandbox API on host port 47614 (`SandboxApiService`). Decision:
  `docs/decisions/plugin-runtime-in-the-sandbox.md`.
- The first start downloads what the sandbox needs (the VM's Ubuntu image, then the agent's image built in the VM);
  the installer carries no image. `PIKO_LIMA_HOME` (the VM, default `~/.piko/lima`; the agent's password
  sits in the folder above it) and `PIKO_DATA_ROOT` move a first start into a scratch folder, leaving the real VM
  untouched.
- The profile's data root (`PIKO_DATA_ROOT`, default `~/Piko`) is the only host folder the sandbox
  mounts, at `/Piko` in the VM and the agent's container. It holds `projects/<project folder>/` (a folder with a
  `.project.json` marker, `ProjectService`) `memory/`, the person's Memory (design D9), and `downloads/`, where the agent's browser downloads land; the daemon
  creates the last two at start. The agent learns both from the global `AGENTS.md` its image puts in OpenCode's config folder
  (`agent.Containerfile`).
- The agent's browser is Chrome for Testing, pinned and downloaded by the daemon on first start into
  `~/.piko/chromium` (sha256-checked; the installer carries no browser). It launches on first use over
  `--remote-debugging-pipe` with minimized windows and its profile in `~/.piko/browser-profile`. The sandbox
  reaches it only through the daemon's tunnel on host port 47612, guarded by a bearer token from
  `~/.piko/browser-token` (a firewall opening, beside the sandbox API's), which enforces the agent's limits (`checkProductRequest`).
  Downloads go to a daemon-owned staging folder, then into the data root's `downloads/`. Decision:
  `docs/decisions/agent-browser-over-one-pipe.md`.
- Every request the browser makes goes through the daemon's proxy on port 47613, which refuses non-public addresses
  (design D8) and dials only the addresses it checked, IPv4 first. Decision:
  `docs/decisions/agent-browser-network-guard.md`.
- `bun run desktop` starts the shell in development: Tauri runs `nuxt dev` on port 4100 and the daemon from source under
  `bun --watch`, and the shell starts no sidecar.
- The window may call only Tauri's core (`capabilities/default.json`), and its CSP allows connections only to the shell
  itself and to the daemon's port.
- The daemon listens on loopback only (port 47610, `PIKO_DAEMON_PORT` overrides it). Remote clients will reach it
  through the relay, never through an open port.

## Tooling and workflow

- **Setup:** `zsh setup.sh` catches a worktree up with `main`, copies local files, checks out the pinned submodule,
  builds and generates the code map. `setup.build.sh` is the build half (install, nzyme CLI, generated tsconfigs and
  translations, `tsgo --build`, `nuxt prepare`, Playwright's Chromium), which CI runs too.
- **Checks:** `bun run typecheck`, `lint:check`, `format:check`, `tests`; `test:stories` for components, `e2e` for the
  built app. On a pull request `.github/workflows/build.yml` runs the build and the first four as `Build`, and the Rust
  side (`cargo fmt`, `clippy`, `cargo test`) as `Desktop`; `verify-submodules.yml` checks the nzyme pin as
  `Verify Submodules`. The `main` ruleset requires all three,
  takes only squash merges through a pull request with every review thread resolved, and refuses force pushes and
  deletion; auto-merge is on.
- **Build cache:** `scripts/nxInputs.test.ts` fails when a cached task stops being invalidated by its own sources, by
  the nzyme packages it uses, or by the app's env files.
- **Lint and format:** oxlint (type-aware) and oxfmt for code; ESLint for Vue rules, `package.json` and Markdown. They
  cover this repo, never `nzyme/` (`lint:nzyme` runs nzyme's own config). `lint` and `lint:check` also run
  `bun pen check` on the design file.
- **Design file:** `piko.pen` merges node by node through `bun pen merge`, wrapped by
  `scripts/penMergeDriver.sh`, the git merge driver `setup.sh` registers per worktree; `bun pen diff` shows what changed. Design rounds run the repo's pinned `pen` CLI, which
  needs `bunx pen login` once per machine and no key.
- **Ignores:** each `.gitignore` lists only what the repo produces. The root one holds what any directory can produce;
  output owned by one directory is ignored in that directory's own `.gitignore` (`packages/app`, `packages/ui`,
  `packages/e2e`, `packages/desktop/src-tauri`, `scripts`, `.claude`).
- **Git:** one task, one worktree, one branch, one squash-merged pull request with a Conventional Commits title
  (`git-workflow` skill). A commit moving the gitlink moves the nzyme pin.
- **Package updates:** weekly, Tuesdays 09:00 (Europe/Warsaw), a Paseo schedule runs `/dev:update-packages` in a fresh
  worktree and lands its own pull request once CI is green; `.claude/schedules/update-packages.md` holds what the
  repo adds around the skill. The schedule is created per machine, in its Paseo daemon.
- **Agents:** `CLAUDE.md`, the shared settings in `.claude/settings.json` and the skills under `.claude/skills/`: `verify`
  and `git-workflow` for the dev pipeline, and one skill per area (`code-conventions`, `ioc`, `logging`, `testing`,
  `ui`, `composables`, `forms`, `translations`, `ui-design`) holding what is true here and inlining nzyme's practice
  document for it from `nzyme/docs/practice/`. `.claude/skills/nzyme` links nzyme's `architecture` skill at the pinned
  commit.

## Decisions

- **Non-Vue TypeScript packages, the daemon included, are compiled by `tsgo --build`, never built by Bun from source.**
  `tsgo` type-checks the whole graph through project references; Bun alone strips types without checking them.
- **The daemon ships as a Tauri sidecar, compiled from its `tsgo` build by `bun build --compile`.** One installer
  carries everything, and the person installs nothing else (design D6). The executable is compiled from code `tsgo`
  has already checked, so it adds no unchecked path.
- **The daemon is its own process, not part of the Tauri shell.** Schedules run and the agent's browser stays alive while
  the app is closed (design D5, D13, D27), and the phone and a later cloud version are clients of the same daemon.
- **Components live in a separate UI package from the start.** The phone companion (design D21) is a second client that
  will use the same components.
- **The nzyme pin moves by hand, in a pull request; no workflow bumps it.** An automated bump needs a GitHub App
  and its key kept as secrets, which is more upkeep than one repo's pin is worth. `Verify Submodules` still guards
  every pin a pull request sets.
- **Playwright is pinned in the root `package.json`.** `setup.build.sh` installs Chromium with the root's
  `bun x playwright`, so the browser matches the version the story tests and e2e run.
