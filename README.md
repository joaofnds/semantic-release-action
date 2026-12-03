## Usage example

will install [semantic-release](https://github.com/semantic-release/semantic-release) and
the additional specified plugins, clone your repo, and run `npx semantic-release`.
The install runs without `GITHUB_TOKEN`, `GH_TOKEN` and `NPM_TOKEN`, so a
package's install script cannot read them.

```yaml
on: [push]

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: joaofnds/semantic-release-action@v1.6.1
        with:
          plugins: "@semantic-release/changelog @semantic-release/git"
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Inputs

| key     | default | description                   |
| ------- | ------- | ----------------------------- |
| version | 26.0.1  | semantic-release version      |
| plugins | ""      | additional plugins to install |
