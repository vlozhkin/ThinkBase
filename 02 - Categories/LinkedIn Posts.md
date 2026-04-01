# Посты для LinkedIn

Черновики и опубликованные посты для LinkedIn. От идеи до публикации — весь жизненный цикл контента.

**Поток статусов:** `idea → draft → ready → published`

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
  note.published:
    displayName: Published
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
    name: Ideas
    filters:
      and:
        - status == "idea"
    order:
      - file.name
      - created
  - type: table
    name: Drafts
    filters:
      and:
        - status == "draft"
    order:
      - file.name
      - created
  - type: table
    name: Ready
    filters:
      and:
        - status == "ready"
    order:
      - file.name
      - created
  - type: table
    name: Published
    filters:
      and:
        - status == "published"
    order:
      - file.name
      - subjects
      - published
    sort:
      - property: published
        direction: DESC
```
