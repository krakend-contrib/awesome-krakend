# Awesome KrakenD

Community projects built around the [KrakenD API Gateway](https://www.krakend.io): tools, middlewares, charts and learning material.

> [!IMPORTANT]
> **These projects are community-maintained. They are not developed, maintained or supported by KrakenD**, and KrakenD Enterprise support does not cover them. Check each project's license, activity and compatibility with your KrakenD version before you depend on it, and send questions to its own issue tracker.

**Looking for KrakenD's own components?** JWT validation, CEL, Lua, AMQP, rate limiting, caching and the rest are part of KrakenD itself and documented at [krakend.io/docs](https://www.krakend.io/docs/). Their source lives in the [krakend](https://github.com/krakend) organization and in the [Lura Project](https://github.com/luraproject/lura) at the Linux Foundation.

## Kubernetes

| Project | Description | Last updated |
|---|---|---|
| [krakend-community-operator](https://github.com/krakend-contrib/krakend-community-operator) | Kubernetes operator that deploys KrakenD from Custom Resources. | 2026 |
| [mikescandy/krakend-helm](https://github.com/mikescandy/krakend-helm) | Helm chart to deploy KrakenD on Kubernetes. | 2022 |

## Tooling

| Project | Description | Last updated |
|---|---|---|
| [moritzploss/kraki](https://github.com/moritzploss/kraki) | CLI tool and linter for KrakenD configuration files. | 2022 |

## Middlewares

These are Go libraries you compile into your own KrakenD or Lura build. KrakenD Community Edition 3.0 [dropped Go plugin support](https://www.krakend.io/blog/dropping-plugins-support-on-community/), so plugin-based projects need KrakenD Enterprise or an older CE.

| Project | Description | Last updated |
|---|---|---|
| [xiachufang/krakend-ipfilter](https://github.com/xiachufang/krakend-ipfilter) | IP and CIDR filter middleware to allow or deny access by client IP. | 2023 |
| [moritzploss/krakend-deprecator](https://github.com/moritzploss/krakend-deprecator) | Middleware to schedule and automate endpoint deprecation. | 2022 |

## Learning

| Project | Description | Last updated |
|---|---|---|
| [lreimer/hands-on-krakend](https://github.com/lreimer/hands-on-krakend) | Showcases and plugin examples for KrakenD (written before CE 3.0 dropped plugins). | 2022 |

## Add your project

Open a pull request that adds one row to the right section. To be listed, a project should:

- be public, with a license
- work with a currently supported KrakenD version, or say clearly which version it targets
- describe what it does in one line, without marketing language

Entries that stop working or disappear are removed.
