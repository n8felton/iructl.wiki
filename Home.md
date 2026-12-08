Welcome to the Iru Control wiki!

`iructl` is a utility for managing resources via the Iru API.

A basic getting started walkthrough is found on the project [README](https://github.com/kandji-inc/iructl/blob/main/README.md).
For more depth on specific topics, take a look at the pages in the sidebar.

## Features

- Create and sync a local repository of custom profiles, scripts, or apps with your Iru tenant
- Import existing profiles, scripts, and app installers without copy/pasting
- List or show details of local and remote resources directly from the command line
- Manage Apple Automated Device Enrollment integrations with `iructl ade`: review token expiry, renew service tokens,
  and export device inventories (see [[ADE Integrations]])
- Format output as structured YAML, plist, or JSON for use with other tools
- Declaratively assign resources to Blueprints with `ensure_blueprints` (preview)
- Build your own integration for managing custom resources with a fully featured Python client module
