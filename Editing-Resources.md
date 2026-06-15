# Editing Resources

Editing a script or profile can be done in the text editor of your choice. Simply open the file, make your desired
modifications, and save the file. Any changes will be recognized the next time `iructl` is run. This includes moving a
resource directory, renaming, etc.

> [!IMPORTANT]
> *Do not edit the `id` and `sync_hash` keys.*
> If an `id` changes then the resource will be disconnected from its Iru tenant counterpart and identified as a new
> resource. The `sync_hash` is used to automatically identify remote vs local changes to a resource. If it is missing
> or invalid, the resource will show "Conflicting Changes" and a forced push/pull will be required.
