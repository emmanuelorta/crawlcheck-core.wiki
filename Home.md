# crawlcheck-core

The dependency-free modules of [CrawlCheck](https://crawlcheck.io), the AI-crawler visibility scanner, extracted from the production Worker. No build step, no dependencies, ESM, Node 20+. MIT.

This wiki is a map. The [README](https://github.com/emmanuelorta/crawlcheck-core#readme) is the reference and is always the more current of the two.

## Install

```bash
npm install github:emmanuelorta/crawlcheck-core
```

Not on the npm registry yet; install from the repository. Current release: [v0.5.0](https://github.com/emmanuelorta/crawlcheck-core/releases).

## What is here

| Subpath | Reads |
|---|---|
| `./robots` | robots.txt policy per crawler agent, RFC 9309 groups, and the **user-agent group shadowing** defect |
| `./agents` | which crawler fetched a page, and whether a log line is forged, against the operators' published IP feeds |
| `./quotable` | what an answer engine can lift from a page — the reading, not the scoring |
| `./images` | what an engine can learn from the pictures on a page |
| `./surfaces` | markdown negotiation and agent-surface probes (`llms.txt`, `SKILL.md`, `agents.md`) |
| `./jsonld` | the entities a page actually declares |
| `./rows` | the three-state row contract every reader returns (`ok: true / false / null`) |

Pages: [Modules](Modules) · [Verification and parity](Verification-and-parity) · [What stays in the service](What-stays-in-the-service)

## The rule this repository is built on

A reading of your page is a fact you are entitled to check. The calibration — thresholds, weights, corpus — is the product. Everything here reproduces the measurement; nothing here reproduces the grade.
