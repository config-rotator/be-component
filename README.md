# Config-rotator

## Composite product

This repo contributes to an imaginary composite product based on a multi-repo setup.

It is implemented using a dispatch to a standardized callable workflow defined as part of the GitHub CLI extension (`gh rotoator`)[https://github.com/thetechcollective/gh-rotator]



# `.github/workflows/dispatch-rotator.yml`

```yaml
name: Dispatch event to Rotate Product Configuration

on:
  workflow_dispatch:  
  push:
    branches:
      - main
    tags:
      # Simple pattern for version tags (includes prerelease and build metadata)
      - '[0-9]+.[0-9]+.[0-9]+*'

jobs:
  rotate-config:
    name: Rotate product config
    permissions:
      actions: write 
    secrets:
      token: ${{ secrets.ROTATOR_TOKEN }}
    uses: thetechcollective/gh-rotator/.github/workflows/dispatch.yml@experimental
    with:
      product-repo: config-rotator/product-sample
```

This workflow triggers on commits to `main` and on and on [SemVer](https://semver.org) release or prerelease tags.

The job `config-rotate` simply calls the standardized workflow passing in:

- **permissions** to `actionas:write`
- **a token** which are granted these permissions
- **product-repo** to dispatch too, the repo that holds the product configurations.

