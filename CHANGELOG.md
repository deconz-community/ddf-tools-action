# @deconz-community/ddf-tools-action

## 1.6.3

### Patch Changes

- ec7a543: Skip the merged PR comment when no DDB files were added or modified
- 9346966: Update `@deconz-community/ddf-validator` to 2.38.1 to support the `zcl:cluster` parse function

## 1.6.2

### Patch Changes

- 279d425: Override the transitive `glob` dependency to fix security advisories (glob, minimatch)

## 1.6.1

### Patch Changes

- 49d4850: Update transitive dependencies to fix security advisories (undici, fast-xml-builder, brace-expansion)
- bafd78b: Trigger build
- e89e54c: Write `interaction_data.json` to a temporary directory instead of the workspace, so it is no longer committed by later steps

## 1.6.0

### Minor Changes

- ee48782: Replace the Directus SDK with `@deconz-community/store-api-client` to talk to the new store REST API (Bearer token auth)

### Patch Changes

- a98ab21: Fix several bugs found during code review: error handling in the entrypoint, `added` bundle status detection, deleted bundles and files link in the PR comment, a single interactions artifact when a push matches several PRs, store upload glob pattern, bundle validation paths, store credentials masking in the logs and the in-memory bundler output

## 1.5.1

### Patch Changes

- 431b380: Add permission for ci and ignore if can't access pr info

## 1.5.0

### Minor Changes

- 8838eee: Update workflow
- 6671cef: Update to node 24

## 1.4.0

### Minor Changes

- 491b62a: Update deps
- 0221441: Made bundler faster

## 1.3.1

### Patch Changes

- ca3988a: Update dependencies

## 1.3.0

### Minor Changes

- ac75b5a: Update dependencies

## 1.2.0

### Minor Changes

- e293984: Update bundle extension to .ddb

## 1.1.9

### Patch Changes

- 22f2cf8: Fix invalid bundle hash for merged PR

## 1.1.8

### Patch Changes

- 38498b4: Add support for PR with more than 100 modified files

## 1.1.7

### Patch Changes

- 9ed4b8e: Fix directory creation for output bundles
- c1fc2c8: Update deps

## 1.1.6

### Patch Changes

- 41139e9: Update deps

## 1.1.5

### Patch Changes

- c50bfdf: Update deps

## 1.1.4

### Patch Changes

- ff18f32: Disable unused file warning

## 1.1.3

### Patch Changes

- 1d6bc7b: Fix interaction updates
- 1d6bc7b: Fix validation

## 1.1.2

### Patch Changes

- ad9060c: Fix workflow dispatch run

## 1.1.1

### Patch Changes

- c34e6c1: Cleanup logs

## 1.1.0

### Minor Changes

- 41539c9: Add auto-commit-uuid feature
- ff501f7: Update bundler

## 1.0.2

### Patch Changes

- ad94271: Update bundler version

## 1.0.1

### Patch Changes

- 6214cc7: Update deps

## 1.0.0

### Major Changes

- 598886d: Initial version
