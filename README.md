# Agent Skills — Accessibility

Accessibility skills that produce evidence, not scores: audit WCAG 2.2 barriers issue by issue, walk the full keyboard focus trail, and decide the right text alternative for each piece of media. Each skill is a self-contained `SKILL.md`.

## Skills

| Skill | What it does |
| --- | --- |
| [wcag-evidence-audit](skills/wcag-evidence-audit/SKILL.md) | Automated plus manual WCAG 2.2 A/AA audit with anchored findings, severity by task blockage and an explicit unchecked list |
| [keyboard-focus-trail](skills/keyboard-focus-trail/SKILL.md) | Element-by-element keyboard walk covering tab order, visible focus, dialogs, menus and focus return |
| [text-alternative-decision](skills/text-alternative-decision/SKILL.md) | Classify media as informative, decorative, functional or complex and write alternatives, captions and transcripts that match |

## Install

```bash
npx skills add 2873928369s-wq/agent-skills-accessibility
```

Or copy any folder under `skills/` into your agent's skills directory.

## License

MIT. See [LICENSE](LICENSE).
