# Blueprint Assignment (Preview)

> [!IMPORTANT]
> Blueprint assignment is an **experimental preview feature** and may change. It is only applied when preview mode is
> enabled with the global `--preview` flag or `IRUCTL_PREVIEW=1`. Without preview mode, any `ensure_blueprints`
> declarations are ignored and `iructl` prints a warning.

Any resource (e.g. a profile, script, or app) can declare the Blueprints it should be assigned to by adding an
`ensure_blueprints` list to its info file. On `push` and `sync` (with preview mode enabled), `iructl` assigns the
resource to each declared Blueprint. Assignment is idempotent: pairs that are already assigned are reported as skipped,
and `--dry-run` previews the assignments that would be attempted.

Each entry has a `blueprint` (the UUID of the Blueprint to assign to) and an optional `node` (the UUID of an Assignment
Map node to assign at). Omit `node` to assign at the Blueprint's root node. `iructl` does not create or manage
Blueprints -- it only performs the assignment -- so these UUIDs come from your Iru tenant.

`info.yaml`
```yaml
ensure_blueprints:
  - blueprint: 550e8400-e29b-41d4-a716-446655440000
    node: 660e8400-e29b-41d4-a716-446655440000
  - blueprint: 770e8400-e29b-41d4-a716-446655440000   # assigned at the root node
```

> [!TIP]
> An entry that only needs the Blueprint UUID can be written as a bare string; `iructl` expands it to
> `{ blueprint: <uuid> }` (a root-node assignment).
