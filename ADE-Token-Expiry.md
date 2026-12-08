# ADE Token Expiry

The `iructl ade check` command fails when an Apple Automated Device Enrollment (ADE) service token is close to expiry.
Use it in a scheduled pipeline. The command prints only the integrations that fail. See [[ADE Integrations]] for the
other `ade` commands.

* `iructl ade check [OPTIONS]`

Set the window with `--within DAYS`. The default is 30, and a token with exactly that many days left fails. Pass `--all`
to list every integration, sorted by days left. The exit code does not change with `--all`, so a script must use the
exit code and not the rows as the result. Use `--format json` for machine-readable output.

| Exit Code | Meaning                                        |
| --------- | ---------------------------------------------- |
| 0         | No token expires within the window.            |
| 1         | Tool error, such as an API failure.            |
| 2         | Usage error, such as a wrong option.           |
| 10        | At least one token expires within the window.  |
| 11        | At least one token is expired. This code wins. |

Exit code `2` is reserved by the command line parser, so `check` does not use it for token state.

### Examples:
```
iructl ade check
```

```
iructl ade check --within 60 --all --format json
```

> [!WARNING]
> Do not run a CI job with `--debug`. Debug logging prints every response body, which for `ade check` includes the
> contact details of each integration. The API token itself is not logged. `--log -` writes logs to stdout, so the log
> lines and the `--format` output mix. To keep a log, write it to a file with `--log <path>`.

## GitLab CI

> [!IMPORTANT]
> Do not add secrets directly to your pipeline file. Add `IRUCTL_TENANT` and `IRUCTL_TOKEN` as masked CI/CD variables.
> `iructl` reads them from the environment. See [[Token Permissions]] for the access this job needs.

```yaml
# Run from a daily pipeline schedule
ade-token-check:
  script:
    - iructl ade check --within 30 --format json
  allow_failure:
    exit_codes: 10 # Warn on "expiring". Exit 11 still fails the job.
```

## GitHub Actions

> [!IMPORTANT]
> Do not add secrets directly to your workflow. Add them to your repository's
> [GitHub Actions secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
> and pass them using the secrets context (as shown below).

```yaml
name: ADE Token Check
on:
  schedule:
    - cron: '0 12 * * *'
jobs:
  check:
    runs-on: ubuntu-latest
    env:
      IRUCTL_TENANT: ${{ secrets.IRUCTL_TENANT }}
      IRUCTL_TOKEN: ${{ secrets.IRUCTL_TOKEN }}
    steps:
      - name: Check ADE tokens
        run: |
          code=0
          iructl ade check --within 30 --format json || code=$?
          if [ "$code" -eq 10 ]; then
            echo "::warning::An ADE token expires soon."  # Exit 11 still fails the job.
            exit 0
          fi
          exit "$code"
```

The `iructl-pull` and `iructl-push` reusable workflows described in [[GitHub Actions]] do not run `ade check`. The job
above must install `iructl` first. See [[Installation]].
