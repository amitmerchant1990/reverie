# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html), i.e. MAJOR.MINOR.PATCH (Breaking.Feature.Patch).

Types of changes:

- `Added` for new features.
- `Changed` for changes in existing functionality.
- `Deprecated` for soon-to-be removed features.
- `Removed` for now removed features.
- `Fixed` for any bug fixes.
- `Security` in case of vulnerabilities.

## [Unreleased]

### Added

- `_drafts/estate-steering-and-orchestration.md`: unpublished draft on the qte77 estate lineage and
  steering model, with a light/dark image pair (`images/estate-lineage-{light,dark}.svg`) and
  `.img-light`/`.img-dark` rules in `assets/style.scss` that follow the theme toggle.
- **Agent-native discovery at the origin root** — makes the estate's live agent-native demo (agenthud)
  discoverable and machine-readable to AI crawlers/scanners (e.g. ora.ai):
  - `/.well-known/agent-card.json` — A2A Agent Card (skills + the live `/a2a` interface), served via a
    Jekyll `include: ['.well-known']`.
  - `/openapi.json` — OpenAPI 3.1 for agenthud's agent API (A2A `message/send`, MCP, keyless render,
    agent-card) with typed schemas + `operationId`s.
  - `robots.txt` — `Content-Signal: search=yes, ai-input=yes, ai-train=no` + explicit allows for
    answer-engine crawlers (GPTBot / OAI-SearchBot / ClaudeBot / PerplexityBot).
  - Homepage `SoftwareApplication` JSON-LD (schema breadth beyond jekyll-seo-tag's Person + WebSite).
  - `llms.txt` (+ its generator template) — new "Agent-native" + "When to use" sections (previously
    llms.txt never mentioned agenthud).

### Changed

- agenthud endpoints in `/.well-known/agent-card.json`, `/openapi.json`, `llms.txt` and its
  template now use the Worker's custom domain `agenthud-api.abizz.dev`; its `workers.dev` URL is off.
- `_drafts/agent-natives-hackathon-idle-discovery.md`: drop the Worker's full `workers.dev` URL, which
  exposed the Cloudflare account's subdomain; the draft now points to the source repo's README.

## [1.0.0] - 2026-06-19

Decoupled from the upstream Reverie fork into a standalone, first-party theme.

### Added

- EyeRest warm, zero-blue theme (light/dark) and self-hosted brand fonts (Inter + JetBrains Mono)
- Per-post SEO/GEO front matter (description, keywords, OG images) and post-to-post cross-links
- Agent-loop diagram (SVG hero + PNG OG card)
- Posts: a $150 pipetting robot, a self-driving-lab agent loop, and an open agentic coding harness

### Changed

- Reframed as a first-party theme; LICENSE adds a qte77 copyright alongside the original Reverie MIT notice

### Removed

- Unused Reverie/Jekyll-Now theme leftovers (default fonts, pullquote include, highlights partial, duplicate markdownlint config)

## [0.11.0] - 2026-01-15

### Added

- AgentX / AgentBeats "GraphJudge" multi-agent evaluation write-up

## [0.10.0] - 2025-08-09

### Added

- AI-agents evaluation trilogy: comprehensive analysis, enhancement recommendations, and papers meta-review

## [0.9.0] - 2025-02-07

### Added

- AI agents tools list and AI coding tools list

## [0.8.0] - 2024-06-08

### Added

- SegFormer fine-tuning baseline results

## [0.7.0] - 2024-05-27

### Added

- ML tooling overview

## [0.6.0] - 2024-05-05

### Added

- SegFormer series, parts 1–4 (description, PoC difficulties, quantization description, quantization difficulties)

## [0.5.0] - 2023-08-06

### Added

- SegFormer part 0 — short intro and reasoning for quantization

## [0.4.0] - 2022-08-04

### Added

- `.markdownlint.yml`
- `python-futures.md` scheduled for 2022-09-08

## [0.3.0] - 2022-07-28

### Added

- Post about comprehension versus `map()` in Python
- Post draft of iterators versus generators in Python

### Changed

- Post names for Transformer distiled 1 and 2, static sites, covar shift and inductive priors as well as `MatMul` vs `EinSum` in Python
- Schedule of posts

## [0.2.0] - 2022-07-26

### Added

- post about decorators in python
- CHANGELOG.md

## [0.1.0] - 2022-07-04

### Added

- forked from `amitmerchant1990/reverie`
