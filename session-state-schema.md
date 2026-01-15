# Session State Management

## Session ID Format

Pattern: `<timestamp>-<random>`
- Timestamp: `YYYYMMDD-HHmm`
- Random: 6-character alphanumeric
- Example: `20260114-2143-abc123`

## State Schema

### In-Memory (During Execution)

During execution, maintain lightweight state:

```json
{
  "session_id": "20260114-2143-abc123",
  "status": "in_progress",
  "current_step": "content_writing",
  "topic": {
    "title": "...",
    "file_path": "topics/pending/20260114-2143-topic.md"
  },
  "artifacts": []
}
```

### Persisted (On Completion/Pause)

Save complete state to `sessions/<session_id>.json`:

```json
{
  "session_id": "20260114-2143-abc123",
  "status": "completed",
  "created_at": "2026-01-14T21:43:00Z",
  "completed_at": "2026-01-14T22:05:00Z",
  "duration_minutes": 22,

  "steps": {
    "topic_analysis": {
      "status": "completed",
      "output_file": "topics/pending/20260114-2143-programmer-product.md",
      "data": {
        "title": "程序员的产品为什么总是自嗨",
        "category": "程序员营销思维",
        "priority": 4.5
      },
      "timestamp": "2026-01-14T21:43:00Z"
    },

    "content_writing": {
      "status": "completed",
      "output_file": "content/drafts/20260114-2143-programmer-product.md",
      "word_count": 1200,
      "manually_edited": false,
      "timestamp": "2026-01-14T21:50:00Z"
    },

    "formatting": {
      "status": "completed",
      "output_file": "formatted/x-threads/20260114-2143-programmer-product.md",
      "thread_count": 3,
      "timestamp": "2026-01-14T22:00:00Z"
    },

    "publishing": {
      "status": "completed",
      "note": "Content filled in browser, awaiting manual publish",
      "timestamp": "2026-01-14T22:05:00Z"
    }
  },

  "artifacts": [
    "topics/pending/20260114-2143-programmer-product.md",
    "content/drafts/20260114-2143-programmer-product.md",
    "formatted/x-threads/20260114-2143-programmer-product.md"
  ]
}
```

## Step Status Values

- `pending`: Not yet started
- `in_progress`: Currently working on
- `completed`: Successfully finished
- `failed`: Encountered error
- `skipped`: Manually skipped by user

## When to Persist

Session state is persisted to file:
- At workflow completion (status: `completed`)
- At user pause (status: `paused`)
- On workflow abort (status: `aborted`)

Files themselves serve as checkpoints - no additional persistence needed beyond normal file saves.
