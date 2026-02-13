# /intel — Claude Code Skill

A Claude Code skill that provides rapid, rigorous contextual analysis of news articles, URLs, or topics. Think of it as having a seasoned intelligence analyst on call.

## What It Does

When you run `/intel <url-or-topic>`, Claude will:

1. **Fetch and research** — Pulls the article content (if a URL) and runs multiple web searches for related context: competitor moves, industry trends, analyst reactions, and contrarian takes.
2. **Analyze with structure** — Produces a structured briefing with these sections:
   - **BLUF (Bottom Line Up Front)** — The "So What?" in 2-3 sentences
   - **Context & Background** — Broader landscape and trend connections
   - **Key Players** — Who matters and why (skips obvious names)
   - **Reality Check** — The most important section. Cuts through marketing fluff, compares announcements to reality, and assesses whether something signals strength or desperation
   - **What to Watch** — Specific indicators to monitor next
   - **Dissenting View** — The strongest counterargument

## Analytical Standards

The skill is calibrated to push beyond summarization:

- Uses estimative language ("likely" = 55-80%, "very likely" = 80-95%)
- Checks for anchoring bias, availability bias, and source quality
- Flags when coverage is just echoing a press release vs. independent reporting
- Prioritizes rare, asymmetric insight over conventional wisdom

## Installation

Copy `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/intel
cp SKILL.md ~/.claude/skills/intel/
```

## Usage

```
/intel https://example.com/some-news-article
/intel OpenAI DevDay announcements
/intel Tesla Q3 earnings
```

## License

MIT
