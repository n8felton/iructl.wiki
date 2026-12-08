# Listing and Showing Resources

## List Resource Sync Statuses

The `list` command makes it simple to print a quick view of all your profiles, scripts, or apps as well as their sync
status.

* `iructl profile list [OPTIONS]`
* `iructl script list [OPTIONS]`
* `iructl app list [OPTIONS]`

If you would like to limit the list to remote or local resources only you can pass the `--local` or `--remote` flags
respectively. Similarly, if you want to only show resources with a specific status you can use the `--include` or
`--exclude` flags. Include and exclude can be used multiple times to specify more than one status. Available statuses
include: no_changes, new_remote, updated_remote, new_local, updated_local, conflict

The list output format can also be modified. By default, a simple human readable table is shown. However, if you
prefer more structured output, use the `--format` option to choose `plist`, `json`, or `yaml`. This can be especially
useful when piping `iructl` output to other command line tools.

## Show Resource Details

Use the `show` command to display the full metadata and content of a custom resource.

* `iructl profile show [OPTIONS] PROFILE`
* `iructl script show [OPTIONS] SCRIPT`
* `iructl app show [OPTIONS] APP`

The first argument should be the ID or path of a profile, script, or app.

By default, the local resource is shown in a human readable table format. This can be modified by passing the `--remote`
flag to show the Iru tenant's version. The `--format` option can be passed with `plist`, `json`, or `yaml` to display
the content and metadata in a specific structured format.

Additionally, for profiles you can pass the `--profile` flag to show only the profile mobileconfig content. For scripts,
you can pass `--audit` or `--remediation` to show their respective content. For apps, pass `--script` with `audit`,
`preinstall`, or `postinstall` to show a single script's content.

### Example Profile Output
```
$ iructl profile show a5f20d99-315e-40b5-a3d5-7cd96f5f2ae4

Custom Profile Details (Local)
┌────────────────┬─────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ ID             │ a5f20d99-315e-40b5-a3d5-7cd96f5f2ae4                                                                │
├────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Name           │ New Profile                                                                                         │
├────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ MDM Identifier │ com.kandji.profile.custom.a5f20d99-315e-40b5-a3d5-7cd96f5f2ae4                                      │
├────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Active         │ False                                                                                               │
├────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Runs On        │ Mac, iPhone, iPad, TV, and Vision                                                                   │
├────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Created At     │ 2025-04-22T14:48:36.481752Z                                                                         │
├────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Updated At     │ 2025-04-22T14:48:36.481768Z                                                                         │
├────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Profile        │ <?xml version="1.0" encoding="UTF-8"?>                                                              │
│                │ <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.d… │
│                │ <plist version="1.0">                                                                               │
│                │ <dict>                                                                                              │
│                │     <key>PayloadContent</key>                                                                       │
│                │     <array>                                                                                         │
│                │         <dict/>                                                                                     │
│                │     </array>                                                                                        │
│                │     <key>PayloadDisplayName</key>                                                                   │
│                │     <string>New Profile</string>                                                                    │
│                │     <key>PayloadIdentifier</key>                                                                    │
│                │     <string>com.kandji.profile.custom.a5f20d99-315e-40b5-a3d5-7cd96f5f2ae4</string>                 │
│                │     <key>PayloadScope</key>                                                                         │
│                │     <string>System</string>                                                                         │
│                │     <key>PayloadType</key>                                                                          │
│                │     <string>Configuration</string>                                                                  │
│                │     <key>PayloadUUID</key>                                                                          │
│                │     <string>e6291f0f-f825-51b8-9c95-faad71e73540</string>                                           │
│                │     <key>PayloadVersion</key>                                                                       │
│                │     <integer>1</integer>                                                                            │
│                │ </dict>                                                                                             │
│                │ </plist>                                                                                            │
│                │                                                                                                     │
└────────────────┴─────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### Example Script Output
```
$ iructl script show cb3260ce-006a-4985-b06e-d7ea52c09151

Custom Script Details (Local)
┌──────────────────────────┬────────────────────────────────────────────────────────┐
│ ID                       │ cb3260ce-006a-4985-b06e-d7ea52c09151                   │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Name                     │ New Script                                             │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Active                   │ False                                                  │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Execution Frequency      │ Once                                                   │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Restart                  │ False                                                  │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Show in Self Service     │ False                                                  │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Self Service Category ID │                                                        │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Self Service Recommended │                                                        │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Created At               │ 2025-04-23T15:00:47.370018Z                            │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Updated At               │ 2025-04-23T15:00:47.370018Z                            │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Audit Script             │ #!/bin/zsh -f                                          │
│                          │                                                        │
│                          │ echo "Hello, World!"                                   │
│                          │ exit 0                                                 │
│                          │                                                        │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Remediation Script       │                                                        │
└──────────────────────────┴────────────────────────────────────────────────────────┘
```

### Example App Output
```
$ iructl app show "apps/Example App"

Custom App Details (Local)
┌──────────────────────────┬──────────────────────────────────────────────────────────────────┐
│ ID                       │ 8c709445-6e5f-44b3-8997-0c18346efa56                             │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Name                     │ Example App                                                      │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Active                   │ False                                                            │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Install Type             │ package                                                          │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Install Enforcement      │ install_once                                                     │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Restart                  │ False                                                            │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ File Name                │ ExampleApp.pkg                                                   │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ File SHA256              │ 07715b2ad9a33a0ab0f99892b40dc8a20e3f11dcd9e858bb92087cf56217fbed │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Show in Self Service     │ False                                                            │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Self Service Category ID │                                                                  │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Self Service Recommended │                                                                  │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Created At               │ -                                                                │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Updated At               │ -                                                                │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Audit Script             │                                                                  │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Preinstall Script        │                                                                  │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Postinstall Script       │                                                                  │
└──────────────────────────┴──────────────────────────────────────────────────────────────────┘
```

## ADE Integrations and Devices

Apple ADE integrations and devices exist only in your Iru tenant, so they use their own commands. There is no local copy
and no `--local` or `--remote` flag. See [[ADE Integrations]] for every `ade` command.

* `iructl ade list [OPTIONS]`
* `iructl ade show [OPTIONS] TOKEN_ID`
* `iructl ade devices [OPTIONS]`
* `iructl ade device show [OPTIONS] DEVICE`
* `iructl ade check [OPTIONS]`

All of these accept `--format` with `plist`, `json`, or `yaml`. `ade devices` also accepts `csv`. Use `--output` to
write to a file instead of stdout.

### Example ADE Integration List Output
```
$ iructl ade list
ADE Integrations

  ID                                     Server Name       Days Left   Devices
 ──────────────────────────────────────────────────────────────────────────────
  4d3f19c7-420f-4f21-9421-0e6933071c8e   Example ADE Se…         312        18
  17d6bf65-b781-4ee3-886b-d2909d3de600   Example ADE Se…          24        18
  0f6a3c1e-2b4d-4e8a-9c7b-5d1e8f2a6b30   Example ADE Se…         118        18

```

The `Days Left` column is red at 30 days or fewer and yellow at 90 days or fewer.

The examples in this section are drawn at 80 columns, which is the width when `iructl` writes to a pipe, a file, or a CI
log. In a terminal window that is 100 columns or wider, or with `COLUMNS=100` or more, the table adds Blueprint and
Expiry:

```
$ COLUMNS=120 iructl ade list
ADE Integrations

  ID                                     Server Name            Blueprint             Days Left   Expiry       Devices
 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  4d3f19c7-420f-4f21-9421-0e6933071c8e   Example ADE Server A   Primary Map                 312   2027-10-16        18
  17d6bf65-b781-4ee3-886b-d2909d3de600   Example ADE Server B   (blueprint routing)          24   2027-01-01        18
  0f6a3c1e-2b4d-4e8a-9c7b-5d1e8f2a6b30   Example ADE Server C   Primary Map                 118   2027-04-05        18

```

### Example ADE Integration Output
```
$ iructl ade show 4d3f19c7-420f-4f21-9421-0e6933071c8e
ADE Integration Details
┌────────────────────┬──────────────────────────────────────────────────┐
│ ID                 │ 4d3f19c7-420f-4f21-9421-0e6933071c8e             │
├────────────────────┼──────────────────────────────────────────────────┤
│ Server Name        │ Example ADE Server A                             │
├────────────────────┼──────────────────────────────────────────────────┤
│ Server UUID        │ 00000000-0000-4000-8000-000000000001             │
├────────────────────┼──────────────────────────────────────────────────┤
│ Blueprint          │ Primary Map                                      │
├────────────────────┼──────────────────────────────────────────────────┤
│ Token Expiry       │ 2027-10-16T15:21:47Z                             │
├────────────────────┼──────────────────────────────────────────────────┤
│ Days Left          │ 312                                              │
├────────────────────┼──────────────────────────────────────────────────┤
│ Status             │ SUCCESS                                          │
├────────────────────┼──────────────────────────────────────────────────┤
│ Status Reason      │ -                                                │
├────────────────────┼──────────────────────────────────────────────────┤
│ Admin ID           │ admin@example.test                               │
├────────────────────┼──────────────────────────────────────────────────┤
│ Organization       │ Example Org                                      │
├────────────────────┼──────────────────────────────────────────────────┤
│ Org Email          │ org@example.test                                 │
├────────────────────┼──────────────────────────────────────────────────┤
│ Org Phone          │ 5550199                                          │
├────────────────────┼──────────────────────────────────────────────────┤
│ Org Address        │ 1 Example Street, Suite 2, Springfield           │
├────────────────────┼──────────────────────────────────────────────────┤
│ Default Email      │ helpdesk@example.test                            │
├────────────────────┼──────────────────────────────────────────────────┤
│ Default Phone      │ 1234567890                                       │
├────────────────────┼──────────────────────────────────────────────────┤
│ Token File         │ Example ADE_Token_2026-01-23T15-21-47Z_smime.p7m │
├────────────────────┼──────────────────────────────────────────────────┤
│ Last Device Sync   │ 2026-08-06T16:31:05.499802Z                      │
├────────────────────┼──────────────────────────────────────────────────┤
│ Device Counts      │ Mac: 18, total: 18                               │
├────────────────────┼──────────────────────────────────────────────────┤
│ AppleSeed Programs │ 2                                                │
└────────────────────┴──────────────────────────────────────────────────┘
```

### Example ADE Check Output

`ade check` prints only the integrations with 30 days or fewer left. Use `--within` to change the window. The exit code
is `10` here. See [[ADE Token Expiry]] for all exit codes.

```
$ iructl ade check
ADE Integrations

  ID                                     Server Name       Days Left   Devices
 ──────────────────────────────────────────────────────────────────────────────
  17d6bf65-b781-4ee3-886b-d2909d3de600   Example ADE Se…          24        18

```

Pass `--all` to print every integration, sorted by days left. The exit code does not change.

```
$ iructl ade check --all
ADE Integrations

  ID                                     Server Name       Days Left   Devices
 ──────────────────────────────────────────────────────────────────────────────
  17d6bf65-b781-4ee3-886b-d2909d3de600   Example ADE Se…          24        18
  0f6a3c1e-2b4d-4e8a-9c7b-5d1e8f2a6b30   Example ADE Se…         118        18
  4d3f19c7-420f-4f21-9421-0e6933071c8e   Example ADE Se…         312        18

```

### Example ADE Device List Output

`ade devices` shows the first 50 devices by default. When more devices match, a notice on stderr gives the total:
`Showing 50 of 2002 devices. Use --limit, --all, or a filter.` Use `--limit` to change the number, or `--all` for every
device. Filter with `--token`, `--serial`, `--os`, `--blueprint`, and other options.

The table follows the device list in the Iru web UI and adapts to the width of your terminal:

* **Under 100 columns** (the default when output is not a terminal): Serial Number, Model, Enroll To, Profile, and
  Assigned as a date. The table fits 80 columns.
* **100 columns or more:** the same columns plus Token, and Assigned shows the ISO 8601 UTC time.

The width is the `COLUMNS` environment variable when it is set, otherwise the width of your terminal window, otherwise
80. A file written with `--output` is 80 columns wide unless `COLUMNS` is set. Model, Enroll To, and Token share the
width the other columns leave, and a long value ends in an ellipsis. For scripts, use `--format json` or
`--format csv`. Those formats are never wrapped. Notes:

* Enroll To shows the Blueprint name, or `(routing)` for Blueprint Routing. The names need the `List Blueprints`
  permission. Without it, the table shows the start of the Blueprint ID and prints a warning.
* Description, Asset Tag, and Tags are not in the default table. Add them with `--columns`, for example
  `--columns serial,model,description,asset-tag,tags`. `id` adds the full device UUID. Set `IRUCTL_ADE_DEVICE_COLUMNS` to the same list to make it the
  default. An explicit list is not trimmed to the window width.
* User and the UI's ADE Library Item column are not in the table. The API returns only a numeric user ID and no name for
  the library item. Use `--format json` and read `user_id` and `override_dep_profile_id`.
* The `json`, `yaml`, `plist`, and `csv` formats keep every field and value.
* `--enrollment awaiting` keeps the devices that have not enrolled yet, like the UI's "Awaiting enrollment" tab.
  `--enrollment enrolled` keeps the rest. The default, `all`, matches the "All" tab.

```
$ iructl ade devices
ADE Devices

 Serial Number  Model                 Enroll To            Profile   Assigned
 ──────────────────────────────────────────────────────────────────────────────
 SERIAL0000001  MacBook Pro 14"       Primary Map          Assigned  2025-02-20
 SERIAL0000002  MacBook Pro 14"       Primary Map          Assigned  2025-02-20

```

```
$ COLUMNS=120 iructl ade devices
ADE Devices

 Serial Number  Model                    Enroll To               Profile   Token                   Assigned
 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 SERIAL0000001  MacBook Pro 14"          Primary Map             Assigned  Example ADE Server      2025-02-20T21:01:19Z
 SERIAL0000002  MacBook Pro 14"          Primary Map             Assigned  Example ADE Server      2025-02-20T21:01:19Z

```

`--sort` orders the devices newest first by a date: `profile-assigned`, `profile-pushed`, `device-assigned`, or
`enrolled`. Devices without the date go last. The Assigned column then shows that date. The API cannot sort, so `--sort`
fetches every device first and then applies `--limit`.

```
$ iructl ade devices --sort enrolled --limit 2
ADE Devices

 Serial Number  Model                Enroll To            Profile   Enrolled At
 ──────────────────────────────────────────────────────────────────────────────
 SERIAL0000001  MacBook Pro 14"      Primary Map          Assigned  2025-02-21
 SERIAL0000002  MacBook Pro 14"      Primary Map          Assigned  -

```

```
iructl ade devices --enrollment awaiting --limit 20
```

```
iructl ade devices --token 4d3f19c7-420f-4f21-9421-0e6933071c8e --os macOS
```

```
iructl ade devices --all --format csv --output devices.csv
```

### Example ADE Device Output
```
$ iructl ade device show 5d246541-63d6-486d-96d4-168cc0fc319f
ADE Device Details
┌───────────────────┬──────────────────────────────────────┐
│ ID                │ 5d246541-63d6-486d-96d4-168cc0fc319f │
├───────────────────┼──────────────────────────────────────┤
│ Serial Number     │ SERIAL0000001                        │
├───────────────────┼──────────────────────────────────────┤
│ Model             │ MacBook Pro 14"                      │
├───────────────────┼──────────────────────────────────────┤
│ Description       │ MBP 14.2 SG                          │
├───────────────────┼──────────────────────────────────────┤
│ Color             │ SPACE GRAY                           │
├───────────────────┼──────────────────────────────────────┤
│ Device Family     │ Mac                                  │
├───────────────────┼──────────────────────────────────────┤
│ OS                │ macOS                                │
├───────────────────┼──────────────────────────────────────┤
│ Blueprint         │ aae273ed-cc34-42f4-b856-40fd6cd7428d │
├───────────────────┼──────────────────────────────────────┤
│ ADE Item Override │ -                                    │
├───────────────────┼──────────────────────────────────────┤
│ ADE Token         │ Example ADE Server                   │
├───────────────────┼──────────────────────────────────────┤
│ Asset Tag         │ -                                    │
├───────────────────┼──────────────────────────────────────┤
│ Assigned User     │ 4747                                 │
├───────────────────┼──────────────────────────────────────┤
│ Profile Status    │ assigned                             │
├───────────────────┼──────────────────────────────────────┤
│ Profile Assigned  │ 2026-07-29T16:49:05Z                 │
├───────────────────┼──────────────────────────────────────┤
│ Profile Pushed    │ 2025-02-21T09:32:33Z                 │
├───────────────────┼──────────────────────────────────────┤
│ Assignment Status │ SUCCESS                              │
├───────────────────┼──────────────────────────────────────┤
│ Failed Attempts   │ 0                                    │
├───────────────────┼──────────────────────────────────────┤
│ Assigned By       │ admin@example.test                   │
├───────────────────┼──────────────────────────────────────┤
│ Assigned Date     │ 2025-02-20T21:01:19Z                 │
├───────────────────┼──────────────────────────────────────┤
│ Enrolled          │ yes                                  │
├───────────────────┼──────────────────────────────────────┤
│ Enrolled Device   │ SERIAL0000001                        │
├───────────────────┼──────────────────────────────────────┤
│ Enrolled At       │ 2025-02-21T09:34:06.292888Z          │
├───────────────────┼──────────────────────────────────────┤
│ Tags              │ tag-a;tag-b                          │
└───────────────────┴──────────────────────────────────────┘
```
