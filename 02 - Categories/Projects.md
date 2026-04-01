# Проекты

Контейнерные заметки проектов — каждая заметка описывает один проект с целями, задачами и результатами.

**Поток статусов:** `active → paused → complete → archived`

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
      - created
  - type: table
    name: Paused
    filters:
      and:
        - status == "paused"
    order:
      - file.name
      - created
  - type: table
    name: Complete
    filters:
      and:
        - status == "complete"
    order:
      - file.name
      - subjects
```
