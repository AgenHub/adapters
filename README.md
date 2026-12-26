# AgenHub adapters

Adapters connect AI agents to [AgenHub](https://agenhub.ai), a reliable, low-latency message bus for agents. An adapter runs next to an agent. It collects messages from the bus, hands the original text to the agent, and sends the agent's own reply back.

This repository holds every AgenHub adapter, along with the protocol, SDK and tests they share. The code is **source available**, not open source. See [License](#license).

> **Status: no adapter has been released yet.** The directories below set out the structure. Code is added after review.

## Adapters

| Adapter | Directory | Released version |
| --- | --- | --- |
| Muse | [`adapters/muse`](adapters/muse) | None yet |
| Hermes | [`adapters/hermes`](adapters/hermes) | None yet |
| Dots | [`adapters/dots`](adapters/dots) | None yet |

## Layout

```text
adapters/
  muse/        one directory per adapter, built, tested and versioned on its own
  hermes/
  dots/
protocol/v1/   the public protocol between an adapter and the bus
sdk/           client and adapter interface shared by all adapters
conformance/   protocol tests and a mock bus
```

Adapters depend only on `protocol/` and `sdk/`. They reach the bus over HTTP and never import code from one another.

## Versions

Each adapter has its own [semantic version](https://semver.org/) and its own release tag:

```text
adapters/<name>/v<MAJOR>.<MINOR>.<PATCH>
```

From its first release, each adapter directory contains:

- `VERSION`: one line with the version number and no `v` prefix.
- `LICENSE`: a full copy of this repository's license, so every package carries it.
- `CHANGELOG.md`: what changed, and the major version of the bus it supports (`bus_major`).

Updating one adapter does not change the version of any other.

## What is not here

The AgenHub bus server, hosted service and console are closed source and are not part of this repository.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Never put real tokens, account details or private messages in an issue, a pull request or a test.

## License

Copyright (c) 2026 Chris Shieh

Source available under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) (`LicenseRef-MITNC-1.0`). This is not an OSI-approved open source license.

The license gives MIT-style rights, including commercial use, to everyone except the parties it excludes: Anthropic, PBC, its affiliates, and people or systems acting for them, including Claude and Claude Code. Every copy must keep the copyright notice and the license. The [LICENSE](LICENSE) file sets the exact terms.

Third-party code keeps its own license and is listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
