# AI-промпты

Многоразовые промпты для ИИ — проверенные шаблоны для генерации текста, анализа, автоматизации и творческих задач.

**Поток статусов:** `draft → tested → proven`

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
    name: Proven
    filters:
      and:
        - status == "proven"
    order:
      - file.name
      - subjects
```
