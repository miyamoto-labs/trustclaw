# Contributing to TrustClaw

Thanks for your interest in contributing! 🛡️

## Ways to Contribute

### 1. Add Scanner Rules

Help us detect more threats:

```typescript
// src/rules/your-rule.ts
export const rule: ScanRule = {
  id: 'UNIQUE_ID',
  name: 'Human readable name',
  category: 'credential' | 'shell' | 'network' | 'obfuscation' | 'filesystem',
  severity: 'low' | 'medium' | 'high' | 'critical',
  pattern: /your-regex-pattern/gi,
  description: 'What this rule detects'
};
```

### 2. Report False Positives

If a legitimate skill is being flagged incorrectly:

1. Open an issue with the skill URL
2. Explain why it's a false positive
3. We'll tune the rules

### 3. Submit Skills

Get your skills verified at [trustclaw.xyz/submit](https://trustclaw.xyz/submit)

### 4. Improve Documentation

PRs for docs are always welcome!

## Development Setup

```bash
git clone https://github.com/trustclaw/trustclaw.git
cd trustclaw
npm install
npm run dev
```

## Pull Request Process

1. Fork the repo
2. Create a feature branch
3. Make your changes
4. Run tests: `npm test`
5. Submit PR with clear description

## Code of Conduct

Be respectful. We're all here to make AI agents safer.

## Questions?

- Twitter: [@trustclawai](https://twitter.com/trustclawai)
- Issues: GitHub Issues

---

Thank you for helping secure the AI agent ecosystem! 🚀
