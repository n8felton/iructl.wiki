# Custom Profiles Resource

- [Methods](#methods)
- [Payload model](#payload-model)
- [List profiles](#list-profiles)
- [Get a profile](#get-a-profile)
- [Create a profile](#create-a-profile)
- [Update a profile](#update-a-profile)
- [Delete a profile](#delete-a-profile)
- [See also](#see-also)

## Methods

The resource wraps the `/api/v1/library/custom-profiles` endpoint and exposes five methods:

| Method            | Description                             | Returns                             |
| ----------------- | --------------------------------------- | ----------------------------------- |
| `list()`          | All custom profiles                     | `PayloadList[CustomProfilePayload]` |
| `get(id)`         | A single profile by ID                  | `CustomProfilePayload`              |
| `create(...)`     | Create a profile from a `.mobileconfig` | `CustomProfilePayload`              |
| `update(id, ...)` | Update an existing profile              | `CustomProfilePayload`              |
| `delete(id)`      | Delete a profile                        | `None`                              |

## Payload model

Methods return a `CustomProfilePayload` with these key attributes:

| Attribute         | Type   | Description                          |
| ----------------- | ------ | ------------------------------------ |
| `id`              | `str`  | The library item ID (UUID)           |
| `name`            | `str`  | Display name                         |
| `active`          | `bool` | Whether the profile is active        |
| `profile`         | `str`  | The raw `.mobileconfig` XML content  |
| `mdm_identifier`  | `str`  | The profile's MDM payload identifier |
| `created_at`      | `str`  | Creation timestamp                   |
| `updated_at`      | `str`  | Last-updated timestamp               |
| `runs_on_mac`     | `bool` | Runs on macOS                        |
| `runs_on_iphone`  | `bool` | Runs on iPhone                       |
| `runs_on_ipad`    | `bool` | Runs on iPad                         |
| `runs_on_tv`      | `bool` | Runs on Apple TV                     |
| `runs_on_vision`  | `bool` | Runs on Apple Vision Pro             |
| `runs_on_android` | `bool` | Runs on Android                      |
| `runs_on_windows` | `bool` | Runs on Windows                      |

## List profiles

Listed profiles are returned in a `PayloadList` with `count` and `results` properties.

```python
with CustomProfilesResource(config) as profiles:
    for profile in profiles.list().results:
        state = "active" if profile.active else "inactive"
        print(f"{profile.id}  {profile.name}  ({state})")
```

## Get a profile

```python
with CustomProfilesResource(config) as profiles:
    profile = profiles.get("54bef6b3-b25e-44b4-89fd-d528d73939e4")
    print(profile.name)
    print(profile.profile)  # the .mobileconfig XML
```

## Create a profile

Provide a `name`, the profile content as a `.mobileconfig` file, and at least one target
platform. The `file` argument accepts either a `pathlib.Path` or an open binary file object
(`BufferedReader`).

The `create` method returns the created profile, including the `id`.

```python
with CustomProfilesResource(config) as profiles:
    created = profiles.create(
        name="WiFi Settings",
        file=Path("profiles/WiFi/profile.mobileconfig"),
        active=True,
        runs_on_mac=True,
        runs_on_iphone=True,
    )
    print(f"Created {created.name} ({created.id})")
```

> [!IMPORTANT]
> At least one `runs_on_*` argument must be `True`, or `create()` raises `ValueError`. If
> `file` is a `Path` that doesn't exist, `create()` raises `FileNotFoundError`.

Platform flags default to "leave unset," so only the ones you pass take effect:

| Argument         | Platform         |
| ---------------- | ---------------- |
| `runs_on_mac`    | macOS            |
| `runs_on_iphone` | iPhone           |
| `runs_on_ipad`   | iPad             |
| `runs_on_tv`     | Apple TV         |
| `runs_on_vision` | Apple Vision Pro |

## Update a profile

Pass only the fields you want to change. To replace the profile's content, pass a new `file`.

```python
with CustomProfilesResource(config) as profiles:
    # Activate an existing profile.
    updated = profiles.update("54bef6b3-b25e-44b4-89fd-d528d73939e4", active=True)
    print(f"Updated {updated.name} ({updated.id})")
    print(f"active={updated.active}")

    # Replace its content.
    profiles.update(
        "54bef6b3-b25e-44b4-89fd-d528d73939e4",
        file=Path("profiles/WiFi/profile.mobileconfig"),
    )
```

## Delete a profile

Deleting a profile only requires the `id` and does not return anything.

```python
with CustomProfilesResource(config) as profiles:
    profiles.delete("54bef6b3-b25e-44b4-89fd-d528d73939e4")
```

## See also

- [[Custom Profiles]] — the on-disk repository format for profiles.
- [[Blueprints|API Blueprints]] — assign a profile to a Blueprint after creating it.
