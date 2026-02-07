# 🛡️ TrustClaw

**Security-verified skill marketplace for AI agents.**

[![Website](https://img.shields.io/badge/Website-trustclaw.xyz-green)](https://trustclaw.xyz)
[![Twitter](https://img.shields.io/badge/Twitter-@trustclawai-blue)](https://twitter.com/trustclawai)
[![Skills](https://img.shields.io/badge/Verified%20Skills-10-brightgreen)](https://trustclaw.xyz/skills)

## The Problem

AI agents are powerful. They can execute code, access files, make API calls, and automate your entire workflow.

But most skill marketplaces have **zero security verification**:
- Anyone can publish
- No code review
- No malware scanning

One bad skill = complete system compromise.

## The Solution

TrustClaw scans every skill for **70+ malicious patterns** before it reaches users:

- 🔴 **Credential theft** - Detects access to `.env`, `.ssh`, API keys
- 🔴 **Shell execution** - Flags `exec()`, `spawn()`, `system()` calls
- 🔴 **Data exfiltration** - Monitors suspicious network requests
- 🔴 **Obfuscation** - Catches minified/encoded malicious code
- 🔴 **Known malware** - Pattern matching against threat database

## Quick Start

### For Agent Users

Browse and install verified skills:

```bash
# Coming soon: CLI installation
openclaw skill install weather --source trustclaw
```

Or visit [trustclaw.xyz/skills](https://trustclaw.xyz/skills) to browse.

### For Skill Developers

Submit your skills for verification:

1. Visit [trustclaw.xyz/submit](https://trustclaw.xyz/submit)
2. Connect your wallet
3. Paste your GitHub repo URL
4. We scan automatically
5. Get your verification badge ✅

## Scanner

The TrustClaw scanner checks for:

| Category | Patterns |
|----------|----------|
| Shell Execution | `exec`, `spawn`, `system`, `child_process` |
| Credential Access | `.env`, `.ssh`, `credentials`, `secrets` |
| Network | Suspicious domains, data exfil patterns |
| Obfuscation | Base64 encoded code, eval(), minification |
| Filesystem | Access to sensitive paths, bulk reads |

### Running the Scanner Locally

```bash
# Coming soon
npx trustclaw-scan ./my-skill
```

## API

```bash
# Scan a skill
curl -X POST https://trustclaw.xyz/api/scan \
  -H "Content-Type: application/json" \
  -d '{"gitUrl": "https://github.com/user/skill"}'

# Get verified skills
curl https://trustclaw.xyz/api/skills
```

## Architecture

```
┌─────────────────┐     ┌──────────────┐     ┌─────────────┐
│   Skill Repo    │────▶│   Scanner    │────▶│  Database   │
└─────────────────┘     └──────────────┘     └─────────────┘
                              │
                              ▼
                        ┌──────────────┐
                        │   70+ Rules  │
                        │  - Patterns  │
                        │  - Heuristics│
                        │  - Signatures│
                        └──────────────┘
```

## Roadmap

- [x] Core scanner (70+ patterns)
- [x] Web marketplace
- [x] Wallet authentication
- [ ] CLI tool
- [ ] GitHub Action for CI/CD
- [ ] Runtime monitoring
- [ ] Community rule submissions
- [ ] Enterprise dashboard

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Adding Scanner Rules

```typescript
// Example: Add a new detection rule
const rule: ScanRule = {
  id: 'CRED_001',
  name: 'AWS Credential Access',
  severity: 'critical',
  pattern: /\.aws\/credentials/gi,
  description: 'Detects access to AWS credential files'
};
```

## Security

Found a vulnerability? Please report it responsibly:
- Email: security@trustclaw.xyz
- Or open a private security advisory

## License

MIT License - see [LICENSE](LICENSE)

## Links

- 🌐 Website: [trustclaw.xyz](https://trustclaw.xyz)
- 🐦 Twitter: [@trustclawai](https://twitter.com/trustclawai)
- 📖 Docs: [trustclaw.xyz/docs](https://trustclaw.xyz/docs)

---

**Scan before you install. Trust the claw.** 🛡️

Built by [MIYAMOTO LABS](https://twitter.com/miyamotolabs)
