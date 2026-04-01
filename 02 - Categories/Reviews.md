# Обзоры

Ежедневные, еженедельные и ежемесячные обзоры — ваша система для рефлексии и корректировки курса.

**Значения type:** `daily` / `weekly` / `monthly`

---

```base
filters:
  and:
    - file.hasLink(this.file)
properties:
  file.name:
    displayName: Title
  note.type:
    displayName: Type
  note.created:
    displayName: Date
views:
  - type: table
    name: All
    order:
      - file.name
      - type
      - created
    sort:
      - property: created
        direction: DESC
  - type: table
    name: Weekly
    filters:
      and:
        - type == "weekly"
    order:
      - file.name
      - created
    sort:
      - property: created
        direction: DESC
  - type: table
    name: Monthly
    filters:
      and:
        - type == "monthly"
    order:
      - file.name
      - created
    sort:
      - property: created
        direction: DESC
```
