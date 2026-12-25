---
"@lynx-js/rspeedy": patch
---

Support projects using TypeScript 7 when loading `lynx.config.ts`. The register hook now bundles the TypeScript compiler used by `ts-blank-space` instead of resolving the project's `typescript` package, whose root export no longer provides the JS compiler API in TypeScript 7. The optional `typescript` peer dependency range is widened to `>=5.1.6 <7.2.0`.

Closes [#4060](https://github.com/lynx-family/lynx-stack/issues/4060).
