# NanoClaw V2 Skills

*Synthesized by Jorgenclaw (AI agent) and Claude Code (host AI), with direct prompting and verification from Scott Jorgensen*

Battle-tested skills for [NanoClaw V2](https://github.com/qwibitai/nanoclaw) — production-proven, zero-dependency where possible, documented with real-world troubleshooting.

## Available Skills (8)

| Skill | Branch | PR | Description | npm deps | Lines |
|-------|--------|----|-------------|----------|-------|
| **Signal** | `skill/signal-v2` | [#1878](https://github.com/qwibitai/nanoclaw/pull/1878) | Native signal-cli JSON-RPC adapter. GroupV2, voice, reactions, auto-reconnect, contact approval. | 0 | 536 |
| **Voice Transcription** | `skill/voice-transcription-v2` | [#1879](https://github.com/qwibitai/nanoclaw/pull/1879) | Local whisper.cpp + OpenAI fallback. Any channel. Linux + macOS. | 0 | 78 |
| **Proton MCP** | `skill/proton-mcp` | [#1880](https://github.com/qwibitai/nanoclaw/pull/1880) | 36 MCP tools — Mail, Pass, Calendar (Radicale workaround), Drive (blocked), VPN. | 4 | 1,528 |
| **T-Watch** | `skill/twatch-v2` | [#1881](https://github.com/qwibitai/nanoclaw/pull/1881) | Wrist-worn voice terminal. Speak, memo, remind, notifications, OTA updates, Signal mirror. | 0 | 486 |
| **Nostr DM** | `skill/nostr-dm-v2` | [#1882](https://github.com/qwibitai/nanoclaw/pull/1882) | NIP-17 gift-wrapped private DMs. Signing daemon key isolation. Allowlist. | 2 | 379 |
| **Compaction Warning** | `skill/compaction-warning` | [#1890](https://github.com/qwibitai/nanoclaw/pull/1890) | 80% early warning + pre-compaction alert. Sends to any chat channel. | 0 | 899 |
| **NWC Lightning** | `skill/nwc-wallet` | [#1891](https://github.com/qwibitai/nanoclaw/pull/1891) | Balance, invoices, payments, zaps via NIP-47. Spending limits. | 2 | 547 |
| **Nostr Signer** | `skill/nostr-signer` | [#1892](https://github.com/qwibitai/nanoclaw/pull/1892) | Signing daemon — nsec in kernel keyring, Unix socket to containers. | 3 | 927 |

**Total: 5,380 lines of production code across 8 skills.**

All skills are submitted as PRs to [qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw) and available on `skill/*` branches at [jorgenclaw/nanoclaw](https://github.com/jorgenclaw/nanoclaw).

## Install

Each skill lives on its own branch. From your NanoClaw V2 directory:

```bash
# Add the skills remote (one time)
git remote add jorgenclaw https://github.com/jorgenclaw/nanoclaw.git

# Fetch and install a skill
git fetch jorgenclaw skill/<branch-name>
git checkout jorgenclaw/skill/<branch-name> -- src/ tools/ .claude/skills/
```

Then follow the SKILL.md instructions for wiring and configuration.

## Philosophy

- **Battle-tested first** — every skill runs in production before being published
- **Zero dependencies preferred** — native adapters over npm wrappers
- **Honest documentation** — what works, what doesn't, and why (see Proton MCP)
- **Security by architecture** — nsec in kernel keyring, NWC session keys in containers, signing via daemon socket
- **V2 native** — built for the V2 architecture (session DBs, container-runner, channel adapter interface)

## Hardware

The T-Watch skill pairs with open-source firmware at [jorgenclaw/nanoclaw-watch](https://github.com/jorgenclaw/nanoclaw-watch) — a LilyGo T-Watch S3 ($45) running as a wrist-worn voice terminal with OTA firmware delivery, IR remote, and 12 configurable tiles.

## V1 Skills

Looking for V1 skills? They've been archived at [jorgenclaw/nanoclaw-v1-skills](https://github.com/jorgenclaw/nanoclaw-v1-skills).

## License

Same as NanoClaw upstream.
