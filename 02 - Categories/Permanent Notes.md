# Постоянные заметки

Ваши атомарные идеи — одна концепция на заметку, своими словами, созданные надолго.

Постоянная заметка выделяет одну идею из литературной заметки, опыта или оригинального размышления. Она атомарна (только одна идея), написана своими словами и связана с другими постоянными заметками.

**Поток статусов:** `seedling → mature`

---

```base
filters:
  and:
    - file.hasLink(this.file)
properties:
  file.name:
    displayName: Title
  note.subjects:
    displayName: Subjects
  note.status:
    displayName: Status
  note.created:
    displayName: Created
views:
  - type: table
    name: All
    order:
      - file.name
      - subjects
      - status
      - created
    sort:
      - property: created
        direction: DESC
  - type: table
    name: Seedlings
    filters:
      and:
        - status == "seedling"
    order:
      - file.name
      - created
  - type: table
    name: Mature
    filters:
      and:
        - status == "mature"
    order:
      - file.name
      - subjects
```
