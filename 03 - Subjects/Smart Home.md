# Умный дом

Гаджеты, IoT, автоматизация дома, девайсы и настройка.

Эта предметная область охватывает заметки об умном доме и домашней автоматизации: от выбора и настройки устройств IoT до сценариев автоматизации, интеграций и обзоров гаджетов.

---

```base
filters:
  and:
    - file.hasLink(this.file)
properties:
  file.name:
    displayName: Title
  note.categories:
    displayName: Category
  note.status:
    displayName: Status
  note.created:
    displayName: Created
views:
  - type: table
    name: All
    order:
      - file.name
      - categories
      - status
      - created
    sort:
      - property: created
        direction: DESC
```
