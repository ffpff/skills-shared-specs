# File Conventions

## Naming Pattern

All artifacts follow: `<timestamp>-<slug>.md`

### Timestamp Format
- Pattern: `YYYYMMDD-HHmm`
- Example: `20260114-2143`

### Slug Generation
From topic title, apply:
1. Convert to lowercase
2. Remove special characters
3. Replace spaces with hyphens
4. Truncate to 20 characters max

Example: "程序员的产品为什么总是自嗨" → `programmer-product-self`

Complete filename: `20260114-2143-programmer-product-self.md`

## Directory Structure

```
ContentCreator/
├── topics/pending/          # Topic proposals
├── content/drafts/          # Written articles
├── formatted/x-threads/     # Platform-formatted content
└── sessions/                # Session state files (if persisted)
```

## File Formats

### Topic File (`topics/pending/<timestamp>-<slug>.md`)

```markdown
---
title: [Topic title]
category: [Category]
priority: [Score 1-5]
created_at: [ISO timestamp]
---

# [Topic Title]

## Core Angle
[Angle description]

## Content Framework
[Detailed framework]

## Material Suggestions
[Material list]

## 5-Dimension Assessment
- Positioning Match: ⭐️⭐️⭐️⭐️⭐️
- Traffic Potential: ⭐️⭐️⭐️⭐️
- Resonance: ⭐️⭐️⭐️⭐️⭐️
- Insight: ⭐️⭐️⭐️⭐️
- Actionability: ⭐️⭐️⭐️⭐️
```

### Content File (`content/drafts/<timestamp>-<slug>.md`)

```markdown
---
title: [Article title]
category: [Category]
created_at: [ISO timestamp]
source_topic: topics/pending/<timestamp>-<slug>.md
---

[Full article content]

---

## Metadata

### Information Sources
[Source list]

### Key Insights
[Insight list]

### Tags
[Tag list]
```

### Formatted File (`formatted/x-threads/<timestamp>-<slug>.md`)

```markdown
[thread]
First tweet content...

[thread]
Second tweet content...

[thread]
Third tweet content...
```

## File Modification Detection

When resuming from pause:
1. Read file modification time (mtime)
2. Compare with creation timestamp
3. If mtime > created_at: mark as "manually edited"
4. Use latest file content for next steps
