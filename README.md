# Agent Skills

Custom agent skills for Claude Code.

## swift-dev

SwiftUI expert skill for writing, reviewing, and improving iOS/macOS code. Combines best practices from:

- [twostraws/SwiftUI-Agent-Skill](https://github.com/twostraws/SwiftUI-Agent-Skill) (Paul Hudson)
- [AvdLee/SwiftUI-Agent-Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill) (Antoine van der Lee)

### Usage

Add to your `.claude/settings.json`:

```json
{
  "skills": [
    "https://github.com/dinhnhat0401/agent-skills/tree/trunk/swift-dev"
  ]
}
```

### What's included

18 reference files covering:

| Topic | File |
|-------|------|
| Deprecated API lookup (iOS 15-26+) | `references/api.md` |
| State management & data flow | `references/data.md` |
| View composition & structure | `references/views.md` |
| Navigation & sheets | `references/navigation.md` |
| Performance optimization | `references/performance.md` |
| Lists and ForEach | `references/list-patterns.md` |
| Layout best practices | `references/layout-best-practices.md` |
| ScrollView patterns | `references/scroll-patterns.md` |
| Focus management | `references/focus-patterns.md` |
| Animation basics | `references/animation-basics.md` |
| Animation transitions | `references/animation-transitions.md` |
| Animation advanced (phase/keyframe) | `references/animation-advanced.md` |
| Accessibility | `references/accessibility.md` |
| Design & HIG | `references/design.md` |
| Image optimization | `references/image-optimization.md` |
| Liquid Glass (iOS 26+) | `references/liquid-glass.md` |
| Swift language & concurrency | `references/swift.md` |
| Code hygiene | `references/hygiene.md` |
