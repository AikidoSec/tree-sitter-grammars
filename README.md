# tree-sitter-grammars

## How to add grammar

### 1. Add source code

We use subtree to keep history. Example (adding Kotlin):

```
git subtree add --prefix=tree-sitter-kotlin \
  git@github.com:fwcd/tree-sitter-kotlin.git \
  main --squash
```

### 2. Fix grammar scripts and regenerate

1. Set exact versions of tools (see below). They should be same for all grammars
2. Add only these 5 scripts to package.json's `scripts` object, to regenerate grammar files.
   Merge them in — do not touch or reorder any other script, and leave every other field
   (e.g. `test`, `install`, `prestart`, `start`, ...) exactly as vendored from upstream, so
   future `git subtree pull` merges stay clean.

```
{
  "scripts": {
    "generate": "tree-sitter generate --abi 14",
    "generate:nodeTypes": "npx tsx ../genNodeTypes.ts src/ > nodes.ts && npx prettier --write nodes.ts",
    "clean:node": "rm -f binding.gyp && rm -rf bindings/node/",
    "init": "tree-sitter init --update",
    "regenerate": "npm run clean:node && npm run init && npm run generate && npm run generate:nodeTypes"
  },
  "dependencies": {
    "node-addon-api": "^8.2.2",
    "node-gyp-build": "^4.8.4"
  },
  "devDependencies": {
    "tree-sitter": "0.21.1",
    "tree-sitter-cli": "0.25.10",
    "prebuildify": "^6.0.0",
    "prettier": "3.9.4",
    "tsx": "4.23.0"
  }
}
```

3. Disable every bindings except node tree-sitter.json
```
  "bindings": {
    "c": false,
    "go": false,
    "node": true,
    "python": false,
    "rust": false,
    "swift": false
  }
```

4. Regenerate

```
  cd tree-sitter-kotlin && npm run regenerate
```

5. `generate:nodeTypes` writes `nodes.ts` directly at the package root (not under
   `src/`), so consumers get a short, stable import path. Add it to `files`:

```
  "files": [
    ...
    "src/**",
    "nodes.ts"
  ]
```

End users then import generated node types like this:

```ts
import type { KotlinNode } from "tree-sitter-kotlin/nodes";
```

### 3. Add to CI

Add the new folder to the `matrix.folder` list in `.github/workflows/test.yml`,
so its parser tests run on every push and pull request:

```
    strategy:
      matrix:
        folder:
          - tree-sitter-kotlin
          - tree-sitter-dart   # <- new grammar added here
```

Also add it to the `matrix.folder` list in `.github/workflows/package-all.yml`,
so the manual "package every grammar" run picks it up too:

```
    strategy:
      matrix:
        folder:
          - tree-sitter-kotlin
          - tree-sitter-dart   # <- new grammar added here
```

`.github/workflows/package.yml` needs no change — it's a reusable workflow
that packages whichever single folder it's given (see below).

### 4. Exclude from Aikido scanning

Add the folder to `exclude.paths` in `.aikido`:

```yaml
exclude:
  paths:
    # exclude all grammars
    - tree-sitter-kotlin
    - tree-sitter-dart   # <- new grammar added here
```

Vendored grammars are third-party code we don't author, and a generated
`src/parser.c` is a megabytes-large C file full of lookup tables. Scanning them
produces findings nobody here can action, so every grammar folder is excluded.

## Releasing a grammar

Grammars are versioned independently, so a release is always scoped to one
grammar. Bump the version in that grammar's `package.json`, then push a tag
named `<grammar-folder>@<version>`:

```
git tag tree-sitter-kotlin@0.4.0
git push origin tree-sitter-kotlin@0.4.0
```

This triggers `package-single.yml`, which resolves the folder from the tag, checks
the tag version matches `<grammar-folder>/package.json` (the run fails rather
than publishing a tarball whose version disagrees with the tag), and calls the
reusable `package.yml` workflow to build prebuilt binaries and an `npm pack`
tarball for that grammar only.

To build every known grammar without tagging (e.g. to validate a change to the
build itself), run `package-all.yml` manually via `workflow_dispatch`.

## Grammars

Reference list of vendored grammars: where each one's source comes from, and the command used to pull updates.

### Kotlin

```
git subtree pull --prefix=tree-sitter-kotlin \
  git@github.com:fwcd/tree-sitter-kotlin.git \
  main --squash
```

### Dart

```
git subtree pull --prefix=tree-sitter-dart \
  git@github.com:nielsenko/tree-sitter-dart.git \
  main --squash
```

### VB.NET

Source: `git@github.com:CodeAnt-AI/tree-sitter-vb-dotnet.git`.

Vendored as a flattened snapshot, not a subtree merge, so `git subtree pull` does **not** work for
this grammar. It is maintained here instead: the vendored copy has since diverged substantially
from upstream (grammar fixes, an external scanner, and a `test/corpus/` suite), so updates are made
in place rather than pulled.

### Apex

Source: `git@github.com:aheber/tree-sitter-sfapex.git`, commit
`06b8d2dc9258066df4139592c876bf5c37ce9fe5` (v3.0.2).

Vendored as a flattened snapshot, so `git subtree pull` does **not** work. Upstream is a monorepo
with four grammars (apex, soql, sosl, sflog); only the Apex grammar is vendored. Inline SOQL/SOSL
(`[SELECT ...]`, `[FIND ...]`) is part of the Apex grammar itself, so the separate soql/sosl/sflog
grammars are not needed.

Changes from upstream:

- Copied only `apex/grammar.js`, `apex/test/corpus/` and `common/` (shared SOQL/SOSL rules), plus
  `LICENSE`. `grammar.js` now requires `./common/...` instead of `../common/...`.
- Not vendored: highlight/tags queries and their tests. Upstream's apex highlighting depends on
  the soql/sosl query files.
- `package.json` and `tree-sitter.json` were rewritten for our build (single grammar, node bindings
  only, pinned toolchain), and the package is named `tree-sitter-apex`.
- `test/corpus/ending-sensitive-{crlf,lf}.txt` are marked `:skip`. They use the `:cst` test format,
  which needs tree-sitter CLI >= 0.26, while we pin 0.25.10. Remove `:skip` once the CLI is bumped.

To update, copy the same files from a newer upstream commit, re-apply the changes above, run
`npm run regenerate`, and update the commit hash here.
