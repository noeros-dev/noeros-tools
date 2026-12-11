# Noeros web module

Public web utilities for Noeros workers. The `com.z1.web` module exposes:

- `web.fetch` for reading a public page as text or Markdown.
- `stack.search` for searching Stack Exchange.
- `github.issues` for searching GitHub issues and pull requests.

Noeros CLI provides general web search and search status through its local Phrona tool. This module makes network requests through the Noeros SDK's public-host broker.

## Install

```sh
noeros module propose ./module
noeros module approve com.z1.web@0.4.2
```

See the [module documentation](module/README.md) for tool arguments, configuration, and tests.
