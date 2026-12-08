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

**Apple ADE** (`iructl ade`) — Automated Device Enrollment, under Apple Integrations

- `List integrations`
- `Get integration`
- `List associated devices`
- `List ADE devices`
- `Get ADE device`
- `Download public key`
- `Create integration`
- `Update integration`
- `Renew integration`
- `Delete integration`
- `Update ADE Device`
- `List Users` (Users, only to look up a user by email or username)

Each command needs only some of these permissions:

| Command                    | Permissions                                              |
| -------------------------- | -------------------------------------------------------- |
| `ade list`, `ade check`    | `List integrations`                                      |
| `ade show`                 | `Get integration`                                        |
| `ade public-key`           | `Download public key`                                    |
| `ade devices`              | `List ADE devices`, or `List associated devices` with `--token`. Add `List Users` when `--user-id` is an email or a username. |
| `ade device show`          | `Get ADE device`, plus `List ADE devices` when you pass a serial |
| `ade create`               | `Create integration`                                     |
| `ade update`               | `Get integration`, `Update integration`                  |
| `ade renew`                | `Get integration`, `Renew integration`                   |
| `ade delete`               | `Get integration`, `Delete integration`                  |
| `ade device set`           | `Update ADE Device`, plus `List ADE devices` when you pass a serial, and `List Users` when `--user-id` is an email or a username |

`ade update` and `ade renew` read the integration first, to keep the values you do not change. `ade delete` reads it to
show what it removes. `--dry-run` makes no request, except for `ade delete`, which still reads the integration.

`ade devices` also uses `List Blueprints` (see Blueprints above) to show Blueprint names in the table. Without it, the
table shows the start of the Blueprint ID and prints a warning.

> [!NOTE]
> A CI job that runs only `iructl ade check` needs only `List integrations`. See [[ADE Token Expiry]].
