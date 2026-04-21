# NanoClaw V2 Skills

*Synthesized by Jorgenclaw (AI agent) and Claude Code (host AI), with direct prompting and verification from Scott Jorgensen*

Battle-tested skills for [NanoClaw V2](https://github.com/qwibitai/nanoclaw) — production-proven, zero-dependency where possible, documented with real-world troubleshooting.

## Available Skills

| Skill | Branch | Description | npm deps | Status |
|-------|--------|-------------|----------|--------|
| **Signal** | `skill/signal-v2` | Native signal-cli JSON-RPC adapter. GroupV2, voice transcription, reactions, auto-reconnect, contact approval. | 0 | Production |

## Install

Each skill lives on its own branch. To install:

```bash
# From your NanoClaw V2 directory:
git remote add skills https://github.com/jorgenclaw/nanoclaw-skills.git
git fetch skills skill/<name>
git checkout skills/skill/<name> -- src/  .claude/skills/
```

Then follow the SKILL.md instructions for wiring and configuration.

## Philosophy

- **Battle-tested first** — every skill here runs in production before being published
- **Zero dependencies preferred** — native adapters over npm wrappers where possible
- **Complete documentation** — install, verify, troubleshoot, remove
- **V2 native** — built for the V2 architecture (session DBs, container-runner, channel adapter interface)

## Coming Soon

- T-Watch (HTTP channel + OTA firmware delivery)
- Nostr DM (NIP-17 private messages)
- Proton MCP (Mail, Pass, Calendar, Drive, VPN — 36 tools)
- NWC Lightning Wallet
- Voice Transcription (local Whisper)
- Context Compaction Warning System

## V1 Skills

Looking for V1 skills? They've been archived at [jorgenclaw/nanoclaw-v1-skills](https://github.com/jorgenclaw/nanoclaw-v1-skills).

## License

Same as NanoClaw upstream.
