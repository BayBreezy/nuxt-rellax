# Changelog

## v0.0.23

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.22...v0.0.23)

### 🩹 Fixes

- Stop RellaxElement overriding defaults and disabling vertical scrolling ([81bdc09](https://github.com/BayBreezy/nuxt-rellax/commit/81bdc09))

### 🏡 Chore

- **docs:** Update dependencies ([9c024c4](https://github.com/BayBreezy/nuxt-rellax/commit/9c024c4))

### 🤖 CI

- Publish from tags with trusted publishing and fix Dependabot for Bun ([a267d01](https://github.com/BayBreezy/nuxt-rellax/commit/a267d01))

### ❤️ Contributors

- Behon Baker ([@BayBreezy](https://github.com/BayBreezy))

## v0.0.22

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.21...v0.0.22)

### 💅 Refactors

- **devtools:** Register docs tab via onDevtoolsReady docks API ([807f0ca](https://github.com/BayBreezy/nuxt-rellax/commit/807f0ca))

### 🏡 Chore

- **release:** V0.0.21 ([8b0ad06](https://github.com/BayBreezy/nuxt-rellax/commit/8b0ad06))
- **docs:** Update dependencies ([4b2dc5e](https://github.com/BayBreezy/nuxt-rellax/commit/4b2dc5e))
- Use bun 1.4.5 for netlify and packageManager ([1417606](https://github.com/BayBreezy/nuxt-rellax/commit/1417606))

### ❤️ Contributors

- Behon Baker ([@BayBreezy](https://github.com/BayBreezy))

## v0.0.21

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.20...v0.0.21)

### 🏡 Chore

- **release:** V0.0.20 ([c30ef6c](https://github.com/BayBreezy/nuxt-rellax/commit/c30ef6c))
- Bump deps ([9c34d53](https://github.com/BayBreezy/nuxt-rellax/commit/9c34d53))

### ❤️ Contributors

- Behon Baker ([@BayBreezy](https://github.com/BayBreezy))

## v0.0.20

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.19...v0.0.20)

### 🚀 Enhancements

- Add netlify script for streamlined deployment process ([bfc5236](https://github.com/BayBreezy/nuxt-rellax/commit/bfc5236))

### 🩹 Fixes

- Correct self-closing tag for input element [skip netlify] ([59f58ef](https://github.com/BayBreezy/nuxt-rellax/commit/59f58ef))
- Add eslint fix command to lint script and reorder lint-staged configuration ([f0d982c](https://github.com/BayBreezy/nuxt-rellax/commit/f0d982c))
- Update lint command in CI workflow to use bun run lint ([e83f8b8](https://github.com/BayBreezy/nuxt-rellax/commit/e83f8b8))
- Correct self-closing tag in composable example and adjust formatting ([00356ec](https://github.com/BayBreezy/nuxt-rellax/commit/00356ec))

### 💅 Refactors

- Simplify dev scripts and update eslint version ([7da981c](https://github.com/BayBreezy/nuxt-rellax/commit/7da981c))

### 📖 Documentation

- Add extra links for GitHub, issue reporting, feature requests, and donations ([cdb76c9](https://github.com/BayBreezy/nuxt-rellax/commit/cdb76c9))
- Add GitHub configuration to app config for repository details ([cdae25d](https://github.com/BayBreezy/nuxt-rellax/commit/cdae25d))

### 🏡 Chore

- **release:** V0.0.19 ([b855b5f](https://github.com/BayBreezy/nuxt-rellax/commit/b855b5f))
- Update vue-tsc to version 3.2.8 in package.json and bun.lock [skip ci] ([ece3df3](https://github.com/BayBreezy/nuxt-rellax/commit/ece3df3))
- Update lock file ([6b2aa4c](https://github.com/BayBreezy/nuxt-rellax/commit/6b2aa4c))
- Update dependencies and devDependencies in package.json and docs/package.json ([038918d](https://github.com/BayBreezy/nuxt-rellax/commit/038918d))
- Add Netlify configuration for build environment ([7a2f53d](https://github.com/BayBreezy/nuxt-rellax/commit/7a2f53d))
- Stop oxc from formatting netlify config file ([4682aa6](https://github.com/BayBreezy/nuxt-rellax/commit/4682aa6))

### 🎨 Styles

- Format and lint ([6f86919](https://github.com/BayBreezy/nuxt-rellax/commit/6f86919))

### ❤️ Contributors

- Behon Baker ([@BayBreezy](https://github.com/BayBreezy))

## v0.0.19

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.18...v0.0.19)

### 🚀 Enhancements

- Enhance module options and auto-import components for Rellax ([1fb10e0](https://github.com/BayBreezy/nuxt-rellax/commit/1fb10e0))
- Add RellaxElement component with customizable options and lazy-init support ([32984a6](https://github.com/BayBreezy/nuxt-rellax/commit/32984a6))
- Enhance Rellax directive with runtime configuration and improved instance management ([640f004](https://github.com/BayBreezy/nuxt-rellax/commit/640f004))
- Add TypeScript interfaces for Rellax options and return types ([36c41cf](https://github.com/BayBreezy/nuxt-rellax/commit/36c41cf))
- Implement useRellaxGroup for managing multiple Rellax instances with shared options ([e8c70bb](https://github.com/BayBreezy/nuxt-rellax/commit/e8c70bb))
- Add Husky hooks for commit message linting and pre-commit checks ([f057763](https://github.com/BayBreezy/nuxt-rellax/commit/f057763))
- Add commitlint configuration for conventional commit messages ([119128a](https://github.com/BayBreezy/nuxt-rellax/commit/119128a))
- Add scripts for downloading LLMS documentation and cleaning workspace ([40e7a95](https://github.com/BayBreezy/nuxt-rellax/commit/40e7a95))
- Add pull request template for consistent PR submissions ([7c05e01](https://github.com/BayBreezy/nuxt-rellax/commit/7c05e01))
- Add issue templates for bug reports and feature requests ([a9c9896](https://github.com/BayBreezy/nuxt-rellax/commit/a9c9896))
- Add vue-tsc as a dependency for improved TypeScript support ([6ae6949](https://github.com/BayBreezy/nuxt-rellax/commit/6ae6949))

### 💅 Refactors

- Change over to bun, add and configure oxfmt ([5891d00](https://github.com/BayBreezy/nuxt-rellax/commit/5891d00))
- Remove playground components and styles ([a261109](https://github.com/BayBreezy/nuxt-rellax/commit/a261109))

### 📖 Documentation

- Add package to playground and add packagemanger value ([9c2b1b2](https://github.com/BayBreezy/nuxt-rellax/commit/9c2b1b2))
- Add new documentation for the module ([a860f21](https://github.com/BayBreezy/nuxt-rellax/commit/a860f21))
- Clarify usage of useRellaxGroup with static vs dynamic elements ([c9e07f1](https://github.com/BayBreezy/nuxt-rellax/commit/c9e07f1))
- Correct closing tag for speed slider input in composable example ([e1392aa](https://github.com/BayBreezy/nuxt-rellax/commit/e1392aa))
- Add favicon and logos for improved branding ([2d48018](https://github.com/BayBreezy/nuxt-rellax/commit/2d48018))
- Add contributing guide for project setup and contribution process ([6720431](https://github.com/BayBreezy/nuxt-rellax/commit/6720431))

### 🏡 Chore

- Update jsdoc configuration to include bracketSpacing option ([aab66e3](https://github.com/BayBreezy/nuxt-rellax/commit/aab66e3))
- Update dependencies and scripts in package.json ([3d48887](https://github.com/BayBreezy/nuxt-rellax/commit/3d48887))
- Update nuxt.config.ts to optimize dependencies and add new trusted dependencies in package.json ([65e6198](https://github.com/BayBreezy/nuxt-rellax/commit/65e6198))
- Remove unused favicon and logo assets from the public directory ([a6a5615](https://github.com/BayBreezy/nuxt-rellax/commit/a6a5615))
- Update commitlint configuration to improve header length rules ([ad5f8d5](https://github.com/BayBreezy/nuxt-rellax/commit/ad5f8d5))
- Update lock file ([ce02e8a](https://github.com/BayBreezy/nuxt-rellax/commit/ce02e8a))
- Update dependabot configuration to ensure weekly updates for npm and GitHub Actions ([9b9bcd4](https://github.com/BayBreezy/nuxt-rellax/commit/9b9bcd4))

### ✅ Tests

- Add group and modifiers pages with Rellax integration and corresponding tests ([2ad11d4](https://github.com/BayBreezy/nuxt-rellax/commit/2ad11d4))

### 🎨 Styles

- Format code for improved readability in RellaxElement.vue ([0e552bc](https://github.com/BayBreezy/nuxt-rellax/commit/0e552bc))
- Reorder import statements for consistency in useRellax.ts ([b8842f7](https://github.com/BayBreezy/nuxt-rellax/commit/b8842f7))
- Reorder import statements and format comments for consistency in module.ts ([995e72d](https://github.com/BayBreezy/nuxt-rellax/commit/995e72d))
- Reorganize logo configuration in app.config.ts for clarity ([b75f134](https://github.com/BayBreezy/nuxt-rellax/commit/b75f134))

### ❤️ Contributors

- Behon Baker ([@BayBreezy](https://github.com/BayBreezy))

## v0.0.18

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.17...v0.0.18)

### 🩹 Fixes

- Add Nuxt 4 support with Vite 7 CJS interop ([e78df96](https://github.com/BayBreezy/nuxt-rellax/commit/e78df96))
- Update release script to use nr commands ([b0a85ce](https://github.com/BayBreezy/nuxt-rellax/commit/b0a85ce))

### 📖 Documentation

- Add vue & vue router to docs ([09376ec](https://github.com/BayBreezy/nuxt-rellax/commit/09376ec))

### 🏡 Chore

- **release:** V0.0.17 ([498693e](https://github.com/BayBreezy/nuxt-rellax/commit/498693e))
- Bump node version ([3922687](https://github.com/BayBreezy/nuxt-rellax/commit/3922687))
- Add pnpm workspace configuration with built dependencies ([79c7ad5](https://github.com/BayBreezy/nuxt-rellax/commit/79c7ad5))
- Update package.json config ([02f64bc](https://github.com/BayBreezy/nuxt-rellax/commit/02f64bc))

### ✅ Tests

- Add unit tests for directive, composable, plugin, and module config ([2fc8691](https://github.com/BayBreezy/nuxt-rellax/commit/2fc8691))

### ❤️ Contributors

- Behon Baker ([@BayBreezy](https://github.com/BayBreezy))
- Soryn ([@50rayn](https://github.com/50rayn))

## v0.0.17

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.16...v0.0.17)

### 🏡 Chore

- Bump deps ([c7e3e95](https://github.com/BayBreezy/nuxt-rellax/commit/c7e3e95))

### ❤️ Contributors

- Behon Baker ([@BayBreezy](http://github.com/BayBreezy))

## v0.0.16

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.15...v0.0.16)

## v0.0.15

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.14...v0.0.15)

### 🏡 Chore

- Bump deps ([5d274fc](https://github.com/BayBreezy/nuxt-rellax/commit/5d274fc))

### ❤️ Contributors

- Behon Baker ([@BayBreezy](http://github.com/BayBreezy))

## v0.0.14

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.13...v0.0.14)

### 📖 Documentation

- Remove override for nitropack ([f18816f](https://github.com/BayBreezy/nuxt-rellax/commit/f18816f))

### 🏡 Chore

- **release:** V0.0.13 ([66921c0](https://github.com/BayBreezy/nuxt-rellax/commit/66921c0))
- Bump deps ([5bb9bee](https://github.com/BayBreezy/nuxt-rellax/commit/5bb9bee))

### ❤️ Contributors

- Behon Baker ([@BayBreezy](http://github.com/BayBreezy))

## v0.0.13

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.12...v0.0.13)

### 🏡 Chore

- Bump deps & update components ([1d53ef2](https://github.com/BayBreezy/nuxt-rellax/commit/1d53ef2))

### ❤️ Contributors

- Behon Baker ([@BayBreezy](http://github.com/BayBreezy))

## v0.0.12

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.11...v0.0.12)

### 🏡 Chore

- Update deps ([70d2c1e](https://github.com/BayBreezy/nuxt-rellax/commit/70d2c1e))

### ❤️ Contributors

- Behon Baker ([@BayBreezy](http://github.com/BayBreezy))

## v0.0.11

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.10...v0.0.11)

### 🏡 Chore

- Update to latest module version ([b69e51b](https://github.com/BayBreezy/nuxt-rellax/commit/b69e51b))

### ❤️ Contributors

- BayBreezy <behon.baker@yahoo.com>

## v0.0.10

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.9...v0.0.10)

### 🏡 Chore

- Add new version of module from npm ([e5ecb31](https://github.com/BayBreezy/nuxt-rellax/commit/e5ecb31))
- Bump deps ([f0e3518](https://github.com/BayBreezy/nuxt-rellax/commit/f0e3518))
- Bump deps ([70b648c](https://github.com/BayBreezy/nuxt-rellax/commit/70b648c))
- Bump deps ([938e3ae](https://github.com/BayBreezy/nuxt-rellax/commit/938e3ae))

### ❤️ Contributors

- BayBreezy <behon.baker@yahoo.com>
- Behon Baker <behon.baker@yahoo.com>

## v0.0.9

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.8...v0.0.9)

### 🏡 Chore

- **release:** V0.0.8 ([4e95dd5](https://github.com/BayBreezy/nuxt-rellax/commit/4e95dd5))
- **playground:** Wrap app with the config provider from radix-vue ([dbffe27](https://github.com/BayBreezy/nuxt-rellax/commit/dbffe27))
- Bump deps ([0e8efa8](https://github.com/BayBreezy/nuxt-rellax/commit/0e8efa8))
- Update composable ([03ba776](https://github.com/BayBreezy/nuxt-rellax/commit/03ba776))
- Reinstall module from npm ([3e58cb5](https://github.com/BayBreezy/nuxt-rellax/commit/3e58cb5))

### ❤️ Contributors

- BayBreezy <behon.baker@yahoo.com>
- Behon Baker <behon.baker@yahoo.com>

## v0.0.8

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.7...v0.0.8)

### 🏡 Chore

- **docs:** Update deps ([6b592be](https://github.com/BayBreezy/nuxt-rellax/commit/6b592be))

### ❤️ Contributors

- Behon Baker <behon.baker@yahoo.com>

## v0.0.7

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.6...v0.0.7)

### 🏡 Chore

- **release:** V0.0.6 ([2b4f01d](https://github.com/BayBreezy/nuxt-rellax/commit/2b4f01d))

### ❤️ Contributors

- BayBreezy <behon.baker@yahoo.com>

## v0.0.6

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.5...v0.0.6)

### 🏡 Chore

- Update deps ([2783859](https://github.com/BayBreezy/nuxt-rellax/commit/2783859))
- **docs-deps:** Bump deps ([1df81de](https://github.com/BayBreezy/nuxt-rellax/commit/1df81de))

### ❤️ Contributors

- BayBreezy <behon.baker@yahoo.com>

## v0.0.5

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.4...v0.0.5)

### 🏡 Chore

- **release:** V0.0.4 ([c667012](https://github.com/BayBreezy/nuxt-rellax/commit/c667012))
- Update package deps ([ecdd68c](https://github.com/BayBreezy/nuxt-rellax/commit/ecdd68c))
- Update docs deps ([8b75268](https://github.com/BayBreezy/nuxt-rellax/commit/8b75268))
- Update package deps ([053647b](https://github.com/BayBreezy/nuxt-rellax/commit/053647b))
- Update playground deps ([90a9542](https://github.com/BayBreezy/nuxt-rellax/commit/90a9542))
- Update deps ([bf4e904](https://github.com/BayBreezy/nuxt-rellax/commit/bf4e904))
- Update deps ([e6ab91e](https://github.com/BayBreezy/nuxt-rellax/commit/e6ab91e))
- Update package deps ([2464385](https://github.com/BayBreezy/nuxt-rellax/commit/2464385))

### ❤️ Contributors

- BayBreezy <behon.baker@yahoo.com>
- Behon Baker <behon.baker@yahoo.com>

## v0.0.4

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.3...v0.0.4)

### 🏡 Chore

- Include rellax in list of optimizeDeps ([c5cdfde](https://github.com/BayBreezy/nuxt-rellax/commit/c5cdfde))

### ❤️ Contributors

- BayBreezy <behon.baker@yahoo.com>

## v0.0.3

[compare changes](https://github.com/BayBreezy/nuxt-rellax/compare/v0.0.2...v0.0.3)

### 📖 Documentation

- Add package to docs instead of from monorepo ([f38a4c8](https://github.com/BayBreezy/nuxt-rellax/commit/f38a4c8))

### 🏡 Chore

- Fix pkg ([95593b0](https://github.com/BayBreezy/nuxt-rellax/commit/95593b0))
- Transpile rellax ([59d136f](https://github.com/BayBreezy/nuxt-rellax/commit/59d136f))
- Format ([65bb55f](https://github.com/BayBreezy/nuxt-rellax/commit/65bb55f))

### ❤️ Contributors

- BayBreezy <behon.baker@yahoo.com>
- Behon Baker <behon.baker@yahoo.com>

## v0.0.2

### 🏡 Chore

- Add github link to docs ([636c1ce](https://github.com/your-org/my-module/commit/636c1ce))
- Lint & format ([76259ce](https://github.com/your-org/my-module/commit/76259ce))

### ❤️ Contributors

- Behon Baker <behon.baker@yahoo.com>
