# Apple ADE Integrations

The `iructl ade` commands manage Apple Automated Device Enrollment (ADE) integrations in your Iru tenant. An ADE
integration links one device management service in Apple Business to Iru. It holds a service token. The token expires
every year and must be renewed.

ADE commands act on tenant state only. They do not read or write your local repository.

* `iructl ade list [OPTIONS]`
* `iructl ade check [OPTIONS]` (see [[ADE Token Expiry]])
* `iructl ade show [OPTIONS] TOKEN_ID`
* `iructl ade public-key [OPTIONS]`
* `iructl ade create [OPTIONS]`
* `iructl ade update [OPTIONS] TOKEN_ID`
* `iructl ade renew [OPTIONS] TOKEN_ID`
* `iructl ade delete [OPTIONS] TOKEN_ID`
* `iructl ade devices [OPTIONS]`
* `iructl ade device show [OPTIONS] DEVICE`
* `iructl ade device set [OPTIONS] DEVICE`

All commands accept `--tenant-url` and `--api-token`, or the `IRUCTL_TENANT` and `IRUCTL_TOKEN` environment variables.
See [[Configuration]] and [[Token Permissions]]. Commands that print data accept `--format` with `plist`, `json`, or
`yaml`, and `--output` to write to a file. The commands that change tenant state (`create`, `update`, `renew`, `delete`,
and `device set`) also accept `--dry-run` to preview the change without making any request.

## Review Integrations

Use `list` to see every integration and `show` to see the full details of one. The `Days Left` column is red at 30 days
or fewer and yellow at 90 days or fewer. See [[Listing and Showing Resources]] for example output.

### Examples:
```
iructl ade list
```

```
iructl ade show 4d3f19c7-420f-4f21-9421-0e6933071c8e --format json
```

## Link a New Device Management Service

1. Download the Iru certificate with `public-key`. The default file is `iru-device-management-public-key.pem`. The
   command never overwrites an existing file. Use `--output -` to print the certificate to stdout.
2. In Apple Business, add a device management service and upload the certificate. Download the `.p7m` service token.
3. Create the integration with `create`. A new integration has nothing to inherit, so `--file`, `--blueprint`,
   `--phone`, and `--email` are all required.

### Examples:
```
iructl ade public-key
```

```
iructl ade create --file /path/to/token.p7m --blueprint aae273ed-cc34-42f4-b856-40fd6cd7428d --phone 5550100 --email helpdesk@example.com
```

## Renew a Service Token

In Apple Business, download a new `.p7m` service token for the same device management service. Pass it to `renew`
with `--file`. The Blueprint and contact details carry over. Pass `--blueprint`, `--phone`, or `--email` to change
them.

### Examples:
```
iructl ade renew 4d3f19c7-420f-4f21-9421-0e6933071c8e --file /path/to/new-token.p7m
```

## Update an Integration

`update` sends only the options you pass. The other fields keep their values. Use `--routing` to enroll
devices through Blueprint Routing instead of one Blueprint. `--blueprint` cannot be combined with
`--routing`.

### Examples:
```
iructl ade update 4d3f19c7-420f-4f21-9421-0e6933071c8e --email helpdesk@example.com
```

```
iructl ade update 4d3f19c7-420f-4f21-9421-0e6933071c8e --routing
```

## Delete an Integration

Deleting an integration unassigns every ADE device record attached to it. The devices stay in Apple Business. They lose
their Blueprint and user assignment in Iru.

> [!IMPORTANT]
> `ade delete` has no `--force` or `--yes` option. The command asks you to type the exact server name of the
> integration. Use `--dry-run` to preview the delete.

### Examples:
```
iructl ade delete 4d3f19c7-420f-4f21-9421-0e6933071c8e --dry-run
```

## List and Export Devices

`devices` lists ADE device records. A tenant can hold tens of thousands of devices, so the command shows the first 50 by
default. When more devices match, a notice on stderr gives the total. Use the options below to change what you see.
`devices` is the only ADE command that also accepts `--format csv`.
The table follows the device list in the Iru web UI and adapts to your terminal width: 5 columns that fit 80 columns by default, and Token added from 100 columns. `COLUMNS` sets the width when you need it, such as in a CI job. See [[Listing and Showing Resources]].

| Option              | Effect                                                                                  |
| ------------------- | --------------------------------------------------------------------------------------- |
| `--limit`, `-n`     | Show at most this many devices. The default is 50.                                      |
| `--all`, `-a`       | Show every device. It cannot be combined with `--limit`.                                |
| `--sort`            | Show the newest first by `profile-assigned`, `profile-pushed`, `device-assigned`, or `enrolled`. |
| `--enrollment`      | `all` (default), `awaiting` for devices that have not enrolled, or `enrolled`. The API cannot filter on it. |

| `--columns`         | The table columns, comma-separated, in order: `serial`, `model`, `enroll-to`, `profile`, `token`, `date`, `description`, `asset-tag`, `tags`, `id`. Set the default with `IRUCTL_ADE_DEVICE_COLUMNS`. |

The API cannot sort or filter on enrollment. `--sort` and `--enrollment awaiting|enrolled` fetch every device first, then applies `--limit`, so the newest devices are correct but
the command makes one request for each 300 devices. Up to four requests run at the same time. Devices without the date
go last.

The filters below limit the devices the tenant returns.

| Option              | Filter                                                   |
| ------------------- | -------------------------------------------------------- |
| `--token`           | One ADE integration.                                     |
| `--serial`, `-s`    | The serial number. It must match in full, and case counts. |
| `--blueprint`, `-b` | Default Blueprint UUID.                                  |
| `--device-family`   | `iPad`, `iPhone`, `iPod`, `Mac`, `AppleTV`, or `Vision`. |
| `--model`           | Models that contain this string.                         |
| `--os`              | `iOS`, `iPadOS`, `macOS`, `tvOS`, or `visionOS`.         |
| `--profile-status`  | `assigned`, `empty`, `pushed`, or `removed`.             |
| `--user-id`         | Show devices assigned to this user. Pass an email, a username, or a user ID. |

> [!NOTE]
> The API names the macOS platform `OSX`. `iructl` shows it as `macOS` in every output format. `--os OSX` still works.

### Examples:
```
iructl ade devices --token 4d3f19c7-420f-4f21-9421-0e6933071c8e --os macOS
```

```
iructl ade devices --enrollment awaiting --limit 20
```

```
iructl ade devices --sort enrolled --limit 20
```

```
iructl ade devices --columns serial,model,description,asset-tag
```

```
iructl ade devices --all --format csv --output devices.csv
```

## Show or Update One Device

`device show` prints one ADE device record. `device set` sends only the options you pass. `DEVICE` is a serial number
or a UUID. A serial must match in full, and case counts. The command looks it up first. It stops with exit 1 when it
finds no device or more than one. Add `--columns serial,id` to `ade devices` to see the UUIDs.

| Option                                       | Effect                                                    |
| -------------------------------------------- | --------------------------------------------------------- |
| `--blueprint`, `-b`                          | Assign a Blueprint.                                       |
| `--routing/--no-routing` | Assign to Blueprint Routing.                              |
| `--override`                         | Assign an ADE Library Item. This unlinks the Blueprint.   |
| `--relink`                           | Re-link the ADE Library Item to the Blueprint or Routing. |
| `--user-id`                                  | Assign a user. Pass an email, a username, or a numeric ID. |
| `--asset-tag`                                | Record an asset tag. Pass `""` to clear it.               |

`--relink` cannot be combined with `--override`.

`--user-id` takes an email, a username, or a numeric user ID. A username is the part of the email before the `@`. Case
does not count. The command looks the user up in your user directory and skips archived users. It stops with exit 1
when it finds no user or more than one, and it lists the emails of a tie. Pass the full email in that case.
`device set` refuses a user UUID, because the API rejects it. It cannot unassign a user either: the API answers
`This field may not be null.` to `null` and `User_id should be int.` to an empty string. Remove a user in the Iru web UI. `ade devices --user-id` also takes a user UUID.

> [!WARNING]
> **Temporary behavior.** The assignment endpoint accepts only an integer user ID and answers `User_id should be int.`
> to a UUID. To get that integer, `device set` reads the `deprecated_user_id` field of the user directory. Iru marks this
> field as deprecated, and it can change or go away. `ade devices --user-id` does not use it: it sends the user UUID.
> The code marks every use with `TODO(deprecated-user-id)`. When the API accepts the UUID on assignment, `device set`
> will send the UUID instead, and no option changes.

### Examples:
```
iructl ade device show SERIAL0000001
```

```
iructl ade device show 5d246541-63d6-486d-96d4-168cc0fc319f
```

```
iructl ade device set 5d246541-63d6-486d-96d4-168cc0fc319f --asset-tag "A-1234"
```

```
iructl ade device set SERIAL0000001 --user-id john.appleseed@example.test
```

```
iructl ade devices --user-id john.appleseed@example.test
```
