# compose-env

Checks docker-compose files for missing environment variables.

It finds `${VAR}` and `$VAR` references, then tells you which ones are unset. It does not print secret values.

Handy when you self-host with Coolify, Portainer, or plain Compose and something fails at boot because an env file is incomplete.

## Install

Requires Python 3.10 or newer.

It's not on PyPI yet, so install it from GitHub:

```bash
pipx install git+https://github.com/kaygaaf/compose-env
```

From a checkout of this repo:

```bash
pip install .
```

## Usage

In a directory that has a compose file:

```bash
compose-env
```

With no `-f`, it checks every file that exists among `docker-compose.yml`, `docker-compose.yaml`, `compose.yml`, and `compose.yaml`.

```bash
compose-env -f compose.yml
compose-env -f compose.yml -f compose.override.yml
compose-env --env-file .env.production
compose-env --json
compose-env --strict
```

A name is required when the file uses `$VAR` or `${VAR}` and there is no default. `${VAR:-default}` and `${VAR-default}` are not required. A `${VAR:?message}` written inside a default still counts, but only when Compose would actually use that default. If the outer name is set, the inner one is left alone. `--strict` also reports names that only show up with a default.

For example, with `${TAG:-${FALLBACK:-latest}}`, `--strict` reports both names if neither is set. If `TAG` is set, it skips `FALLBACK`.

`$$` is a literal dollar sign, same as in Compose, so `$$VAR` is not a reference. Compose expands variables in YAML values, not mapping keys. To use a variable in a label name, use a list entry such as `- "${LABEL_NAME}=example"`.

Values are taken from the process environment, then from `--env-file`. If you omit `--env-file`, `.env` in the current directory is used when it is present. Lines are `KEY=VALUE` (a colon separator works too). Blank lines and `#` comments are ignored. An empty value still counts as set.

A service `env_file` only supplies bare `environment` names for that service, including across `-f` files. For example, `TAG` in `web`'s `env_file` won't fill in `image: web:${TAG}` or supply `TAG` to `worker`. To use it for interpolation, pass the file with `--env-file` instead.

Relative paths start in the directory of the first Compose file. For example, with `-f compose.yml -f deploy/override.yml`, an `env_file: runtime.env` in the override points to `runtime.env` next to `compose.yml`, not `deploy/runtime.env`. A missing file is an error, unless that entry sets `required: false`. A path that still contains `$` is skipped, because the file name is not known yet.

Under `environment`, a name with no value (`FOO:` or `- FOO`) is required. `FOO: bar` is a literal and is not. Compose treats unquoted names like `ON`, `OFF`, `YES` and `NO` as strings, so `ON:` checks for a variable named `ON`.

Compose control variables such as `COMPOSE_PROJECT_NAME` are ignored.

Missing names are printed one per line. Nothing is printed when every required name is set. `--json` prints one object:

```json
{"missing": ["DATABASE_URL"], "checked": 3, "files": ["compose.yml"]}
```

`checked` counts distinct names on active branches, including names that are already set. With `--strict`, it also counts names with defaults. `files` lists the Compose files that were read. Set values are never printed.

## Exit codes

- `0` every required variable is set
- `1` one or more required variables are missing
- `2` usage or parse error (missing file, bad YAML, unknown flag)

## Support

If this helps: [ko-fi.com/kayorama](https://ko-fi.com/kayorama)
