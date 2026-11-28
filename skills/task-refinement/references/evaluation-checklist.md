# Evaluation checklist

Check each category against the requirements and the code. Each item names what an executor
does when the gap is left open.

## Architecture and deployment

- **Runtime topology.** Who serves what in production: reverse proxy, static host, app server,
  container. Executors assume the dev setup is the production setup.
- **Build output location and consumers.** Every file, script, container, and server config that
  reads the build output. Changing an output path silently breaks consumers outside the repo.
- **Rendering or execution model changes** (SPA to SSR or prerender, sync to async, monolith to
  service). Executors pick one variant arbitrarily and fall back to the old model when it fails.

## Toolchain and versions

- **Exact installed versions** of the framework, build tool, and runtime. APIs, config keys, and
  bootstrap signatures change between minor versions.
- **Missing or mismatched dependencies.** Peer dependencies that were never installed, packages
  pinned to different minors. Executors "fix" these with `--force` or `--legacy-peer-deps` and
  install the wrong major version.
- **Script runners.** Whether the environment can execute the language a script is written in
  (TypeScript without `tsx` or `ts-node`, path aliases under a bare runtime).

## Data and sources of truth

- **Where each value lives.** Business data, config, and copy should come from one source. If the
  requirements mention a value that exists in the code, the executor must reference it, not
  retype it.
- **Values the requirements assume but nobody supplied** (hours, coordinates, prices, names, URLs,
  social profiles). Executors invent plausible values.
- **Build-time versus runtime data.** A value needed at build time (a canonical origin for a
  sitemap) can't come from the browser or a runtime API.

## Framework behavior the requirements rely on

- Features that silently don't work the way the requirements imply (for example, a framework that
  strips `<script>` tags from component templates, or a static file that isn't a template).
- Platform-specific APIs (`window`, `localStorage`, `document`) in code that will run in a new
  environment.
- Routing, guards, and fallbacks affected by the change.

## Repo coupling

- Tests that assert on the thing being changed (selectors, attributes, file paths).
- Lint rules the change will trip (unused imports, banned types).
- Generated files: where they're written, whether they're tracked, whether a build rewrites a
  tracked file.
- Files the requirements say exist but that aren't in the code you received.

## Scope and conflicts

- Requirements that contradict each other or the user's own stated rules (existing copy that
  violates the requested voice, a "dynamic from the browser" value under a server-rendering
  requirement).
- Ambiguous targets: which page, which link, which emoji, which auth state.
- Work that belongs to someone other than the executor: production config, secrets, dependency
  resolution, anything irreversible.
