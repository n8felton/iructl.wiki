# Self Service Categories Resource

- [Methods](#methods)
- [Payload model](#payload-model)
- [List categories](#list-categories)
- [See also](#see-also)

## Methods

The resource wraps the `/api/v1/self-service/categories` endpoint and is read-only:

| Method   | Description                 | Returns                            |
| -------- | --------------------------- | ---------------------------------- |
| `list()` | All Self Service categories | `list[SelfServiceCategoryPayload]` |

## Payload model

Each `SelfServiceCategoryPayload` has:

| Attribute | Type  | Description      |
| --------- | ----- | ---------------- |
| `id`      | `str` | The category ID  |
| `name`    | `str` | The display name |

## List categories

```python
with SelfServiceCategoriesResource(config) as categories:
    for category in categories.list():
        print(f"{category.id}  {category.name}")
```

## See also

- [[Custom Scripts|API Custom Scripts]] and [[Custom Apps|API Custom Apps]] — use a category
  ID to show a resource in Self Service.
- [[Self Service]] — making scripts and apps available in Self Service from the CLI.
