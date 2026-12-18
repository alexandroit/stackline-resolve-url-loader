# Changelog

## 1.0.7 - 2026-12-18

- The verified production dependency closure now resolves PostCSS's `source-map-js` to 1.3.0, which fixes CVE-2026-93749 (event-loop denial of service through indexed source-map section offsets, vulnerable through 1.2.1). Applications with an existing lockfile should refresh `source-map-js` to 1.2.2 or later; the `source-map` alias keeps the already patched `@stackline/source-map-js` 1.0.0.
- Development dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006), `terser` 5.51.4 (CVE-2026-140012).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 12).

## 1.0.4 - 2026-09-28

- Update development-only fast-uri to 3.1.8 for GHSA-qw65-cvwx-89v3 and GHSA-58mr-gqgx-xq4g; production audit remains clean.

- Pin verified Stackline maintenance forks under the existing dependency import names; see `DEPENDENCY_UPDATES.md`.
- Preserve the package API, supported runtimes, upstream comparison tests, and original licenses.

## 1.0.3 - 2026-09-28

- Format errors containing long whitespace runs in linear time while preserving upstream error text.
- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## 1.0.2 - 2026-08-30

- Replace the 2017 `source-map@0.6.1` runtime with the maintained,
  synchronous `source-map@npm:source-map-js@1.2.1` compatibility alias.
- Preserve every existing `require('source-map')` call while removing the old
  package from the production graph.
- Verify differential source maps, Windows drive paths, real Webpack 4 and 5
  builds, clean direct and alias installs, licenses, audits, CI, and CodeQL.

## 1.0.1 - 2026-08-30

- Replace the archived `loader-utils@2.0.4` runtime dependency with the exact
  `loader-utils@npm:@stackline/loader-utils@1.0.2` compatibility alias.
- Preserve the complete Webpack 4 and 5 loader behavior through real downstream
  builds against the maintained dependency.
- Pin and inventory the complete production closure, including maintained leaf
  packages `emojis-list@3.0.0` and `json5@2.2.3`.
- Require warning-free clean installs, recursive dependency validation, exact
  license checks, and zero production/full npm audit findings before release.

## 1.0.0 - 2026-08-28

- Continue the complete `resolve-url-loader@5.0.0` callable CommonJS and join
  helper API.
- Vendor the exact `adjust-sourcemap-loader@4.0.0` processor and codecs.
- Correct Windows `file:///D:/...` normalization without changing POSIX file
  URLs.
- Add ESM, TypeScript declarations, webpack 4/5 and packed-consumer tests,
  license evidence, CI, CodeQL, and immutable artifact tooling.
