# gh-deployments

A GitHub CLI extension for viewing repository deployment status.

The default view shows the latest deployment for each repository environment, similar to the deployment summary in GitHub. The history view lists recent deployments chronologically, including each deployment's latest status.

## Installation

```sh
gh extension install rmm5t/gh-deployments
```

For local development from this repository:

```sh
gh extension install .
```

## Usage

Show current deployment status for the current repository:

```sh
gh deployments
```

Example output:

```text
STATUS       ENVIRONMENT        REF        SHA      CREATOR      UPDATED              DEPLOYMENT     DESCRIPTION
success      production         main       5f1def8  rmm5t        2 minutes ago        5462679310     Fixture production deployment promoted
failure      staging            main       5f1def8  rmm5t        2 minutes ago        5462678727     Fixture staging deployment failed
```

Show current deployment status for a specific repository:

```sh
gh deployments --repo OWNER/REPO
```

Filter to an environment:

```sh
gh deployments --environment production
```

Show deployment history:

```sh
gh deployments history --limit 50
```

Example output:

```text
STATUS       ENVIRONMENT        REF        SHA      CREATOR      UPDATED              DEPLOYMENT     DESCRIPTION
success      production         main       5f1def8  rmm5t        2 minutes ago        5462679310     Fixture production deployment promoted
queued       production         main       5f1def8  rmm5t        2 minutes ago        5462679078     Fixture production deployment queued
inactive     production         main       5f1def8  rmm5t        2 minutes ago        5462678895
failure      staging            main       5f1def8  rmm5t        2 minutes ago        5462678727     Fixture staging deployment failed
in_progress  staging            main       5f1def8  rmm5t        2 minutes ago        5462678500     Fixture staging deployment in progress
success      staging            main       5f1def8  rmm5t        2 minutes ago        5462678301     Fixture staging deployment succeeded
```

Show the status history for a specific deployment:

```sh
gh deployments statuses 123456789
```

## Commands

| Command | Description |
| --- | --- |
| `gh deployments` | Show latest deployment per environment. |
| `gh deployments current` | Same as the default command. |
| `gh deployments history` | Show recent deployments with their latest status. |
| `gh deployments statuses <deployment-id>` | Show all statuses for one deployment. |

## Flags

| Flag | Description |
| --- | --- |
| `-R, --repo OWNER/REPO` | Repository to inspect. Defaults to the current repository. |
| `-e, --environment NAME` | Filter deployments by environment. |
| `-L, --limit N` | Number of history deployments or statuses to fetch. Default: `30`, maximum: `100`. |
| `-h, --help` | Show help. |
| `--no-color` | Disable colored output. |
| `--version` | Show version. |

Status values are colored when writing to a terminal. Set `NO_COLOR=1` or pass `--no-color` to disable ANSI color output. Set `FORCE_COLOR=1` to force color when output is piped or captured.

## Requirements

- GitHub CLI `gh`
- Authentication with access to the target repository's deployments

The extension uses GitHub's REST deployments API through `gh api`.

## License

[MIT License](https://rmm5t.mit-license.org/)
