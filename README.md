In a simple rust library, simple deployment of CI

```yaml
name: This ref ci

on:
  push:
    branches: ["main"]
  pull_request:

jobs:
  ci:
    uses: A4-Tacks/mini-rs-lib-ci/.github/workflows/ci.yml@main
    with:
      #features_comb: a,b,c
      #workspace: true
      #miri: true
      #msrv: true
```
