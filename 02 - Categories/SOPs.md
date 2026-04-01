# Стандартные процедуры

Пошаговые инструкции для повторяющихся процессов — от настройки инструментов до рабочих воркфлоу. Один раз описал, всегда под рукой.

**Поток статусов:** `draft → active → outdated`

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
    name: Active
    filters:
      and:
        - status == "active"
    order:
      - file.name
      - subjects
```
