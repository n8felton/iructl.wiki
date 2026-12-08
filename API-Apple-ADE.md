# Apple ADE Resource

- [Methods](#methods)
- [Payload models](#payload-models)
- [List and get integrations](#list-and-get-integrations)
- [Check token expiry](#check-token-expiry)
- [List devices](#list-devices)
- [Change an integration](#change-an-integration)
- [Update a device](#update-a-device)
- [See also](#see-also)

## Methods

The resource wraps the `/api/v1/integrations/apple/ade` endpoints.

| Method                                                                   | Description                                    | Returns                         |
| ------------------------------------------------------------------------ | ---------------------------------------------- | ------------------------------- |
| `list()`                                                                 | All ADE integrations                           | `PayloadList[AdeTokenPayload]`  |
| `get(ade_token_id)`                                                      | One ADE integration                            | `AdeTokenPayload`               |
| `create(*, blueprint_id, phone, email, file)`                            | Create an integration from a `.p7m` token file | `AdeTokenPayload`               |
| `update(ade_token_id, *, blueprint_id, phone, email, use_blueprint_routing)` | Change the default Blueprint or contacts   | `AdeTokenPayload`               |
| `renew(ade_token_id, *, file, blueprint_id, phone, email)`               | Renew with a new `.p7m` token file             | `AdeTokenPayload`               |
| `delete(ade_token_id)`                                                   | Delete an integration                          | `None`                          |
| `public_key()`                                                           | The PEM certificate to link a service in Apple Business | `str`                  |
| `list_devices(*, ade_token_id, blueprint_id, user_id, device_family, model, os, profile_status, serial_number, limit)` | ADE devices, filtered | `PayloadList[AdeDevicePayload]` |
| `get_device(device_id)`                                                  | One ADE device                                 | `AdeDevicePayload`              |
| `update_device(device_id, *, ...)`                                       | Change the assignment of one device            | `AdeDevicePayload`              |

## Payload models

An `AdeTokenPayload` has these main attributes:

| Attribute               | Type                | Description                                          |
| ----------------------- | ------------------- | ---------------------------------------------------- |
| `id`                    | `str`               | The integration ID (lowercase UUID)                  |
| `server_name`           | `str`               | The name of the MDM server in Apple Business         |
| `access_token_expiry`   | `str \| None`       | When the service token expires (ISO 8601)            |
| `days_left`             | `int \| None`       | Days until the service token expires                 |
| `blueprint`             | `AdeBlueprintRef \| None` | The default Blueprint                          |
| `use_blueprint_routing` | `bool`              | `True` when Blueprint Routing replaces the Blueprint |
| `defaults`              | `AdeDefaults`       | The default contact `phone` and `email`              |
| `device_counts`         | `dict[str, int]`    | Device counts by type                                |

An `AdeDevicePayload` has these main attributes:

| Attribute                                 | Type                  | Description                                            |
| ----------------------------------------- | --------------------- | ------------------------------------------------------ |
| `id`, `serial_number`                     | `str`                 | The device record ID and the serial number             |
| `model`, `os`, `device_family`            | `str \| None`         | `os` is `macOS`, not the `OSX` the API returns         |
| `blueprint_id`, `use_blueprint_routing`   | `str \| None`, `bool` | The Blueprint the device enrolls to                    |
| `profile_status`                          | `str \| None`         | `empty`, `assigned`, `pushed`, or `removed`            |
| `mdm_device`                              | `AdeMdmDevice \| None`| `None` while the device awaits enrollment              |
| `device_assigned_date`, `profile_assign_time`, `profile_push_time` | `str \| None` | Dates the CLI can sort by          |
| `description`, `asset_tag`, `tags`        | `str \| None`, `list` | Free-form fields                                       |

`AdeDevicePayload.is_enrolled` is `True` when `mdm_device` is set.

## List and get integrations

```python
with AppleAdeResource(config) as ade:
    for token in ade.list().results:
        print(f"{token.id}  {token.server_name}  {token.days_left} days")
```

## Check token expiry

`days_left` comes from the API. This is the same test `iructl ade check` runs. See [[ADE Token Expiry]].

```python
with AppleAdeResource(config) as ade:
    expiring = [token for token in ade.list().results if (token.days_left or 0) <= 30]
```

## List devices

`list_devices()` follows the API pages, 300 devices for each page. With no `limit` it returns every device, which can
take many requests on a large tenant. Pages after the first run in parallel, up to four at a time. Pass `limit` to
fetch only the pages it needs.

```python
with AppleAdeResource(config) as ade:
    result = ade.list_devices(os="macOS", limit=50)
    print(f"{len(result.results)} of {result.count} devices")
```

> [!NOTE]
> The API cannot sort, and it cannot filter on enrollment state. Sort and filter the `results` yourself.
> If the number of returned devices differs from `count`, the client logs a warning because the list can be incomplete.

## Change an integration

`update()` and `renew()` read the current integration first and send its values for every field you omit. The API
rejects a partial body. A phone number or email the integration does not have is left out of the request.

```python
with AppleAdeResource(config) as ade:
    ade.update(
        "4d3f19c7-420f-4f21-9421-0e6933071c8e",
        blueprint_id="aae273ed-cc34-42f4-b856-40fd6cd7428d",
    )
```

`update(..., use_blueprint_routing=False)` on a routing integration needs a `blueprint_id`. Without one, the method
raises `ValueError`.

## Update a device

`update_device()` sends only the arguments you give. Use `clear_override=True` to re-link a device to its Blueprint.
An empty `asset_tag` clears that field. The API cannot unassign a user: it answers `This field may not be null.` to `null` and `User_id should be int.` to an empty string.

```python
with AppleAdeResource(config) as ade:
    ade.update_device(
        "00000000-0000-4000-8000-000000000001",
        asset_tag="A-17",
    )
```

## Find a user

`UsersResource.find(fragment)` returns the unarchived users whose email contains the text. It reads the first page only,
so use a fragment such as `name@`. The `user_id` filter of `list_devices()` takes the `id` of the result. `update_device()` does not: the API accepts only a numeric `user_id` there and answers `User_id should be int.` to a UUID. The numeric value is the deprecated `deprecated_user_id` of the user record. This is temporary; see the warning in [[ADE Integrations]].

```python
with UsersResource(config) as users:
    matches = users.find("john.appleseed@")
```

## See also

- [[ADE Integrations]] — the same operations from the command line.
- [[Blueprints|API Blueprints]] — look up Blueprint IDs and names.
