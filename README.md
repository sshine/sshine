# Simon Shine

- 🕸 [simonshine.dk](https://simonshine.dk/)
- ✉️ simon ✉️ simonshine.dk
- 💬 `sshine` on [#diku at Libera Chat](https://libera.chat/)

## Projects I maintain / co-maintain

| Project | Stars | What it does |
| :-- | :-- | :-- |
| **[terranix](https://github.com/terranix/terranix)** | ![stars](https://img.shields.io/github/stars/terranix/terranix?style=flat&color=blue) | Generate Terraform JSON with Nix. |
| **[kubenix](https://github.com/hall/kubenix)** | ![stars](https://img.shields.io/github/stars/hall/kubenix?style=flat&color=blue) | Generate KubeAPI JSON with Nix. |
| **[cargo-readme](https://github.com/webern/cargo-readme)** | ![stars](https://img.shields.io/github/stars/webern/cargo-readme?style=flat&color=blue) | Generate README.md from Rust docstrings. |
| **[bubblebox](https://github.com/nix-tools/bubblebox)** | ![stars](https://img.shields.io/github/stars/nix-tools/bubblebox?style=flat&color=blue) | `nix` + `$CLI` = `${CLI}box`: generalized CLI sandboxing based on [claudebox](https://github.com/numtide/claudebox) |
| **[hk-nix](https://github.com/nix-tools/hk-nix)** | | Declare [hk](https://github.com/jdx/hk) git hooks, linters and checkers in Nix. [Read my articles](https://simonshine.dk/tags/hk-nix/)! |
| **[nono-nix](https://github.com/nix-tools/nono-nix)** | | Nix-packaged [nono](https://nono.sh/) profiles and sandbox wrappers for coding agents. |

## Agent tooling

My current rabbit hole: giving yesterday's coding agents more to work with.

| Project | What it does |
| :-- | :-- |
| **[agency-manager](https://github.com/sshine/agency-manager)** | Manage skills, agents and OpenCode plugins from a declarative `agency.toml` registry. |
| **[agency](https://github.com/sshine/agency)** | The skills, plugins and agents themselves. |
| **[research-station](https://github.com/sshine/research-station)** | An early-stage general-purpose research agent. |
| **[agentproxy](https://github.com/sshine/agentproxy)** | Forwarding proxy with request logging, mTLS and credential minting for sandboxes. |

## CLIs

| Project | What it does |
| :-- | :-- |
| **[helm-vendor](https://github.com/sshine/helm-vendor)** | Vendor Helm charts from a declarative `charts.toml` registry. |
| **[truck-cli](https://github.com/sshine/truck-cli)** | Clone and update every repository in a GitHub org without clobbering local work. |
| **[walltime](https://github.com/sshine/walltime)** | A modern `time` replacement: streaming output, regex-matched phases, history comparison. |
| **[graphix](https://github.com/sshine/graphix)** | Render PNGs as 24-bit ANSI block art. |
| **[hashpinner](https://github.com/sshine/hashpinner)** | Check, pin and bump SHA-pinned GitHub/Forgejo Actions references. |
| **[md-linkcheck](https://github.com/sshine/md-linkcheck)** | Link-check a Markdown tree: tree-sitter extraction, caching, per-domain and per-CDN pacing. |
| **[boxdrop](https://github.com/sshine/boxdrop)** | Two-way file sync with rsync-style deltas, git-style history and ZFS/Btrfs snapshots. |
| **[promptui](https://github.com/sshine/promptui)** | Ratatui widgets modelled on the look and feel of OpenCode's CLI. A less maintained [Guile Scheme port](https://github.com/sshine/promptui-scm) exists too. |
| **[irciii](https://github.com/sshine/irciii)** | A minimal irssi-like IRC client with a detachable daemon and reattachable scrollback. |
| **[glimt](https://github.com/sshine/glimt)** | A Raycast-style resident dashboard for Linux: calendar, ISO weeks, napkin calculator. |

## API, CLI and MCP clients

A recurring shape: a typed client library, a CLI, and an MCP server over the
same API. Most of these expose services that ship no client of their own.

| Project | What it does |
| :-- | :-- |
| **[etilbudsavis-rs](https://github.com/sshine/etilbudsavis-rs)** | eTilbudsavis (Tjek) API, CLI and MCP server, reverse-engineered from the Android app. |
| **[bloppen-rs](https://github.com/sshine/bloppen-rs)** | Børneloppen API, CLI and MCP server for the children's flea-market site. |
| **[nemlig-rs](https://github.com/sshine/nemlig-rs)** | nemlig.com grocery API client: catalogue, basket, orders and delivery slots. |
| **[fastmail-rs](https://github.com/sshine/fastmail-rs)** | Fastmail over JMAP: a read-only library, CLI and stdio MCP server. |
| **[kagi-api-rs](https://github.com/sshine/kagi-api-rs)** | Async client for the Kagi Search and Extract APIs. A [Guile Scheme port](https://github.com/sshine/kagi-api-scm) covers Search. |
| **[mxroute-rs](https://github.com/sshine/mxroute-rs)** | MXroute email hosting API: domains, mailboxes, forwarders, spam filtering. |
| **[hcloud-upload-image-rs](https://github.com/sshine/hcloud-upload-image-rs)** | Rust library for the Hetzner Cloud API. |

## Nix, Kubernetes and infrastructure

| Project | What it does |
| :-- | :-- |
| **[nixos-ng](https://github.com/sshine/nixos-ng)** | My dendritic, cross-platform Nix flake: NixOS, nix-darwin and system-manager. |
| **[nix-terranix](https://github.com/sshine/nix-terranix)** | A dendritic terranix flake with treefmt, lefthook, devshell and terranix flake-parts. |
| **[nix-sysman](https://github.com/sshine/nix-sysman)** | Run Nix and system-manager on e.g. Ubuntu. |
| **[nginx-nix](https://github.com/sshine/nginx-nix)** | nginx packaged as a Nix flake. Educational; do not use. |
| **[kokoro-nix](https://github.com/sshine/kokoro-nix)** | Kokoro-82M text-to-speech as a Nix derivation. |
| **[bootstrap-toolbox](https://github.com/sshine/bootstrap-toolbox)** | A kubenix toolbox for bootstrapping Kubernetes from within. |
| **[zonekeeper](https://github.com/sshine/zonekeeper)** | A Kubernetes DNS controller with pluggable ownership registries, wire-compatible with external-dns. |

<!--
[Triton VM](https://github.com/TritonVM/triton-vm),
[hs-jq](https://github.com/sshine/hs-jq) (jq in Haskell),
[evm-opcodes](https://github.com/sshine/evm-opcodes),
[lira](https://github.com/sshine/lira),
[playing-cards-hs](https://github.com/sshine/playing-cards-hs),
[portunus](https://github.com/sshine/portunus),
[git-issue](https://github.com/sshine/git-issue),
[opencode-plugins](https://github.com/sshine/opencode-plugins),
[create-rust-project](https://github.com/sshine/create-rust-project),
-->

[![StackOverflow](https://stackexchange.com/users/flair/84370.png)](https://stackexchange.com/users/84370/simon-shine)
