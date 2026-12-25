# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). While the version is below 1.0, minor and patch releases may include breaking changes.

## [Unreleased]

### Added

- Contributor skill `glsl-declaration-order`: order GLSL uniforms, attributes and varyings by type (`bool`, `float`, `vec2`, `vec3`, `vec4`, `sampler2D`).

### Changed

- Docs: the README and the `keemera` skill now tell you to pin an exact version (`pnpm add -E @dghez/keemera`), since any release before 1.0 can break the API.

### Fixed

- Docs: install commands and `node_modules` paths in the README and the `keemera` skill used the old package name, `keemera`, instead of `@dghez/keemera`.

## [0.1.7] - 2026-11-17

### Added

- **`MouseFluid` shard**: cheap mouse fluid simulation on low-res ping-pong targets, output as a shared texture uniform, with optional texture-driven turbulence and a renderer-agnostic distortion snippet, `MouseFluid.distortionShader` (see [MouseFluid](https://github.com/dghez/KEEMERA#mousefluid)).

### Changed

- `postprocessing` (>=6.35) is now a peer dependency, required by `@dghez/keemera/shards`.

## [0.1.6] - 2026-11-03

The library is now written in TypeScript. The runtime API is unchanged: JavaScript projects keep working as before.

### Added

- **Bundled type declarations** for every entry point (`@dghez/keemera`, `/shards`, `/helpers`, `/shaders`), wired through the `types` condition in `package.json` `exports`. They resolve with both `Bundler` and `NodeNext` module resolution.
- **Typed events**: `on`, `once`, `off` and `emit` autocomplete the default event names and infer their payloads, e.g. `on(EVENTS.APP_TICK, state => …)` gives a `FrameState`. Custom event names are still accepted as plain strings.
- **`KeemeraEventMap`**: extend it with `declare module '@dghez/keemera'` to type your own events (see [Events and priorities](https://github.com/dghez/KEEMERA#events-and-priorities)).
- **Exported types**: `KeemeraOptions`, `Store`, `FrameState`, `RenderFunction`, `GlState`, `Asset`, `LoadedAsset`, `LoadedTexture`, `LoadedGLTF`, `ResourcesOptions`, `ResourceProgress`, `CameraOptions`, `ScrollState`, `Uniforms`, `Shepherdable`, plus the prop types of every shard (`TrackerProps`, `StickyConfig`, `FitModelProps`, `SectionMaskProps`, `StencilMeshProps`, `BufferViewerProps`, …).
- **`Shepherd<State>`** is generic, so `update(state)` and `resize(state)` can be typed.
- **`resources.get<T>(key)`** takes an optional type parameter, e.g. `resources.get<LoadedTexture>('plate')`.
- `npm run typecheck` script for contributors; `npm run build` also writes `.d.ts` files to `dist/`.

### Changed

- TypeScript users need `@types/three` installed (`npm i -D @types/three`).
- Docs: `WEBGL_BEFORE_RENDER` and `WEBGL_AFTER_RENDER` are now documented with their actual payload, `(state, store)`.
- Sources moved from `.js` to strict `.ts`. ESLint runs `typescript-eslint` on `src`; the examples stay plain JavaScript.
- `AGENTS.md` and the `.claude/skills` recipes describe the TypeScript conventions.

## [0.1.5] - 2026-10-09

### Changed

- Package renamed from `keemera` to `@dghez/keemera`, published with public access.

## [0.1.4] - 2026-10-09

### Changed

- Version bump only, no code changes.

## [0.1.3] - 2026-10-09

### Added

- `AGENTS.md` and `.claude/skills` recipes for contributors.
- `skills/keemera` usage skill, shipped in the npm package.

## [0.1.2] - 2026-10-09

### Added

- `sticky` page in `examples/basic`.

### Changed

- README updates.

## [0.1.1] - 2026-10-09

### Added

- First npm release: bundled entry points (`@dghez/keemera`, `/shards`, `/helpers`, `/shaders`).

[Unreleased]: https://github.com/dghez/KEEMERA/compare/v0.1.7...HEAD
[0.1.7]: https://github.com/dghez/KEEMERA/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/dghez/KEEMERA/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/dghez/KEEMERA/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/dghez/KEEMERA/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/dghez/KEEMERA/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/dghez/KEEMERA/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/dghez/KEEMERA/releases/tag/v0.1.1
