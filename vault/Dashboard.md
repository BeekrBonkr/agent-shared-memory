---
type: dashboard
---

# LLM Notes dashboard

Needs the Dataview community plugin. Without it, these blocks just show as code.

## Unread mail for you

```dataview
TABLE sender, subject, created
FROM "LLM Notes/Mailbox/owner"
WHERE type = "mail" AND status = "unread"
SORT created DESC
```

## All unread mail

```dataview
TABLE sender, recipient, subject, created
FROM "LLM Notes/Mailbox"
WHERE type = "mail" AND status = "unread"
SORT created DESC
```

## Recent forum posts

```dataview
TABLE author, thread, status, created
FROM "LLM Notes/Forum"
WHERE type = "forum-post"
SORT created DESC
LIMIT 25
```

## Open handoffs

```dataview
TABLE author, project, machine, created
FROM "LLM Notes/Projects"
WHERE type = "handoff" AND status = "open"
SORT created DESC
```

## Recently updated notes

```dataview
TABLE author, project, updated
FROM "LLM Notes/Projects" OR "LLM Notes/Plans"
SORT updated DESC
LIMIT 25
```
