# Changelog

## [5.4.3](https://github.com/navigaite/nvgt-trunk-plugin/compare/v5.4.2...v5.4.3) (2026-12-29)


### 🐛 Bug Fixes

* **actionlint:** download the enabled version from the original project ([#203](https://github.com/navigaite/nvgt-trunk-plugin/issues/203)) ([2450ec1](https://github.com/navigaite/nvgt-trunk-plugin/commit/2450ec1836f26fb0f43dbbeda96d250b05d37538))

## [5.4.2](https://github.com/navigaite/nvgt-trunk-plugin/compare/v5.4.1...v5.4.2) (2026-10-07)


### 🐛 Bug Fixes

* **markdown-link-check:** ignore links into private navigaite repos ([#162](https://github.com/navigaite/nvgt-trunk-plugin/issues/162)) ([095d5b7](https://github.com/navigaite/nvgt-trunk-plugin/commit/095d5b796ab6246798f5bde24f3184dcd5d28e57))

## [5.0.49](https://github.com/navigaite/nvgt-trunk-plugin/compare/v5.0.48...v5.0.49) (2026-03-01)


### Bug Fixes

* **ci:** correct universal pipeline path and remove broken app tokens ([c463ca0](https://github.com/navigaite/nvgt-trunk-plugin/commit/c463ca036fef63705c8a9e178e24032a83fa82df))
* **ci:** replace reusable workflow with direct trunk-action ([2f9529e](https://github.com/navigaite/nvgt-trunk-plugin/commit/2f9529e061b9b5458ca260c2d4ca0eddb8579edf))
* **ci:** security scan on PRs only, decouple release from security ([5bcd589](https://github.com/navigaite/nvgt-trunk-plugin/commit/5bcd58957f7cf130e298f7789b35338ea8c5c35d))
* **ci:** switch to navigaite universal pipeline (reusable workflow) ([d7ab904](https://github.com/navigaite/nvgt-trunk-plugin/commit/d7ab9043c89c90611537f54725aa7753d492e276))
* **ci:** use [@main](https://github.com/main) ref for universal pipeline (test tag resolution) ([19ac5dd](https://github.com/navigaite/nvgt-trunk-plugin/commit/19ac5dd902e1190f3bbf575a221ff34c7e0f3474))
* **ci:** use shared composite actions instead of reusable workflow ([b2d9a35](https://github.com/navigaite/nvgt-trunk-plugin/commit/b2d9a35565a3d108c67fc19e4ffce7dd14bb2863))
* remove trivy (releases wiped from GitHub), replace with osv-scanner in nightly audit ([baca6b0](https://github.com/navigaite/nvgt-trunk-plugin/commit/baca6b0c52d8e3b47d8cb2df0c078328cfd6a09f))
* resolve all trunk check lint issues ([81af645](https://github.com/navigaite/nvgt-trunk-plugin/commit/81af645498ad6a1ad7f8bbdbdcbf260cab4c4eb0))

## [6.0.0] - 2026-03-01

### Breaking Changes

- **python**: Removed black, isort, pylint, bandit, and flake8 in favor of ruff (covers all their functionality)
- **python**: Bumped ruff target-version from py38 to py310 (Python 3.8 is EOL)
- **security**: Removed gitleaks (trufflehog provides superset of functionality)
- **configs**: Removed `.flake8`, `.isort.cfg`, `.pylintrc` (replaced by `ruff.toml`)

### Features

- **ci**: Added universal pipeline integration (`ci.yaml` + `.github/pipeline.yaml`)
- **ci**: Added weekly automated release workflow with categorized changelogs
- **ci**: Added nightly maintenance workflow (cleanup, security audit, dependency check)
- **ci**: Added Dependabot configuration for GitHub Actions and npm dependencies
- **configs**: Added biome.json, knip.json, .commitlintrc.json, .dependency-cruiser.json to exported configs
- **docs**: Improved README with tables for tools, configs, actions, workflows, and runtimes

### Bug Fixes

- **configs**: Fixed corrupted `.prettierrc` keys (`consolejsxSingleQuoteconsole` etc.)
- **configs**: Aligned Biome and Prettier formatting settings (single quotes, 120 char width, trailing commas)
- **plugin**: Fixed incomplete comment and typo in plugin.yaml header
- **plugin**: Bumped `required_trunk_version` from 1.6.8 to 1.22.0

### Changed

- **runtimes**: Bumped Go from 1.21.7 to 1.23.6, Python from 3.12.2 to 3.13.3
- **configs**: Updated Biome schema from 1.9.4 to 2.0.0
- **configs**: Updated Prettier `printWidth` from 140 to 120 (consistent with Biome)
- **ci**: Migrated from `tibdex/github-app-token` to `actions/create-github-app-token`
- **ci**: Replaced manual release workflow with universal pipeline + weekly release
- **plugin**: Reorganized linter list by category with section comments
- **examples**: Updated to reflect universal pipeline pattern and current versions

## [5.0.8] - 2025-06-30

### Added

- Enhanced configuration management and version consistency
- Improved documentation and examples

### Changed

- Updated version badges and documentation timestamps
- Refined linter configurations for better performance

## [4.1.0](https://github.com/navigaite/nvgt-trunk-plugin/compare/v4.0.0...v4.1.0) (2025-05-07)

### Features

- **workflow:** add tagging for major and minor versions
  ([c0dbf23](https://github.com/navigaite/nvgt-trunk-plugin/commit/c0dbf230527c69719e1551a9f8d7138104246861))

### Bug Fixes

- **workflow:** change pull-requests permission to write
  ([59c5467](https://github.com/navigaite/nvgt-trunk-plugin/commit/59c546761f8a29e71eb3cd86c0dfd629dead93cf))
- **workflow:** correct token usage for release-please-action
  ([1ad7fb0](https://github.com/navigaite/nvgt-trunk-plugin/commit/1ad7fb0e6a638c62865477ba472ba1b5f3d2e0af))
- **workflow:** update release-please-action usage and token handling
  ([c0dbf23](https://github.com/navigaite/nvgt-trunk-plugin/commit/c0dbf230527c69719e1551a9f8d7138104246861))
