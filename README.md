# Noeros Tools

This repository provides two Noeros modules with independent versions and grants.

| Directory | Module | Contents |
| --- | --- | --- |
| [core](core/README.md) | `com.z1.tools` | Filesystem, shell, background tasks, Git, plans and social search |
| [web/module](web/module/README.md) | `com.z1.web` | Public page fetch, Stack Exchange and GitHub issue search |

From this checkout:

```sh
noeros module propose ./core
noeros module approve com.z1.tools
noeros module propose ./web/module
noeros module approve com.z1.web
```

General web search uses Phrona in the Noeros CLI.

```sh
node --test "core/tests/*.test.js"
node web/test/fetch-fixture.mjs
node web/test/html-fixture.mjs
node web/test/stack-fixture.mjs
node web/test/github-fixture.mjs
```
