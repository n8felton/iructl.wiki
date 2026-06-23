# Token Permissions

> [!TIP]
> Grant only the permissions for the commands you actually run. A read-only automation needs far less than a
> token that creates, deletes, or publishes resources.

Instructions for creating an Iru API token can be found in the [Generate an API Token][generate-token] KB article.

[generate-token]: https://docs.iru.com/en/endpoint/api/iru-api-overview#generate-an-api-token

## All permissions

To use every `iructl` feature, configure your token with the following permissions:

**Library**

- Custom Apps: `List`, `Get`, `Create`, `Update`, `Upload`, `Delete`
- Custom Profiles: `List`, `Create`, `Update`, `Delete`
- Custom Scripts: `List`, `Create`, `Update`, `Delete`

**Self Service**

- `List Self Service Categories`

**Blueprints** (preview only)

- `List Blueprints`
- `Assign Library Item`

> [!NOTE]
> `List Self Service Categories` is required only when publishing Custom Apps or Custom Scripts to Self Service.
