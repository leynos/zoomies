# Zoomies

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](
https://deepwiki.com/leynos/zoomies)

## Linting

`make lint` runs Biome, `yamllint --strict` over every tracked YAML file and
`actionlint` over the workflows. Put yamllint 1.38.0
(`uv tool install 'yamllint==1.38.0'`) and actionlint 1.7.12 on `PATH`; CI
installs them with the shared `install-yaml-lint` action.
