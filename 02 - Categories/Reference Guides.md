# Справочники

Справочные материалы, фреймворки, шпаргалки и структурированные знания для быстрого доступа.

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
  note.created:
    displayName: Created
views:
  - type: table
    name: All
    order:
      - file.name
      - subjects
      - created
    sort:
      - property: created
        direction: DESC
```
