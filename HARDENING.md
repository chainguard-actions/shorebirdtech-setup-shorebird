<!-- markdownlint-disable -->

# Hardening Report: shorebirdtech--setup-shorebird/v1.5.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **shorebirdtech--setup-shorebird/v1.5.0** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Determine Install Path (MacOS / Linux)' builds install_path from the inherited XDG_CONFIG_HOME variable (set by the calling workflow) and writes it with `echo "path=$install_path" >> "$GITHUB_OUTPUT"`. Newlines are never stripped with printf '%s' | tr -d '\n\r', so a value containing a newline can add extra output entries.

Locations:

- `action.yml:44`

### github-env-injection (severity: high)

Step 'Add Shorebird to Path (MacOS / Linux)' writes INSTALL_PATH (from steps.install-path.outputs.path, which comes from XDG_CONFIG_HOME) with `echo "$INSTALL_PATH/bin" >> "$GITHUB_PATH"`. Newlines are not stripped first, so a value with a newline can add arbitrary PATH entries.

Locations:

- `action.yml:139`

### github-env-injection (severity: high)

Step 'Add Shorebird to Path (Windows)' writes $env:INSTALL_PATH (a step output) with `Add-Content $env:GITHUB_PATH "$env:INSTALL_PATH\bin"`. Newlines are not stripped first.

Locations:

- `action.yml:148`

### github-env-injection (severity: high)

Step 'Install Flutter (MacOS / Linux)' writes flutter_dir (built from INSTALL_PATH, the FLUTTER_VERSION input and command output) and the inherited PUB_CACHE variable to $GITHUB_PATH: `echo "$flutter_dir/bin" >> "$GITHUB_PATH"` and `echo "${PUB_CACHE:-$HOME/.pub-cache}/bin" >> "$GITHUB_PATH"`. Newlines are not stripped from either value.

Locations:

- `action.yml:212`
- `action.yml:213`

### github-env-injection (severity: high)

Step 'Install Flutter (Windows)' writes $flutterDir (built from INSTALL_PATH and FLUTTER_VERSION) and the inherited $env:PUB_CACHE to $env:GITHUB_PATH with Add-Content. Newlines are not stripped from either value.

Locations:

- `action.yml:267`
- `action.yml:268`

### github-env-injection (severity: high)

scripts/resolve_cache_key.sh (run by step 'Resolve Flutter Revision') writes `echo "cli=$ref" >> "$GITHUB_OUTPUT"`, where ref comes from the shorebird-version input (SHOREBIRD_VERSION), and `echo "revision=$revision" >> "$GITHUB_OUTPUT"`, where revision can come straight from the flutter-version input. The hex check `grep -Eq '^[0-9a-fA-F]{4,40}$'` tests each line separately, so a multi-line value passes it if any one line is hex. Neither value has newlines stripped before the write.

Locations:

- `scripts/resolve_cache_key.sh:25`
- `scripts/resolve_cache_key.sh:41`

### unsafe-shell (severity: high)

Step 'Install Shorebird (MacOS / Linux)' pipes a remote script straight into a shell: `curl --proto '=https' --tlsv1.2 https://raw.githubusercontent.com/shorebirdtech/install/main/install.sh -sSf | bash -s -- --force`. The script comes from a mutable branch (main).

Locations:

- `action.yml:95`

### unsafe-shell (severity: high)

Step 'Install Shorebird (Windows)' pipes a remote script straight into the shell: `iwr -UseBasicParsing 'https://raw.githubusercontent.com/shorebirdtech/install/main/install.ps1'|iex`. The script comes from a mutable branch (main).

Locations:

- `action.yml:102`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, unsafe-shell

**Notes:**

I fixed all 8 findings in action.yml and scripts/resolve_cache_key.sh. Nothing was run or tested.

- **Newline stripping (github-env-injection):** every value written to GITHUB_OUTPUT or GITHUB_PATH now has newlines removed first. In bash steps that is printf '%s' | tr -d '\n\r'; in pwsh steps it is -replace "[`r`n]", "". This covers the install path, the Shorebird bin path, the Flutter dir and the pub cache path, plus cli and revision in resolve_cache_key.sh.
- **Hex check:** in resolve_cache_key.sh I replaced the grep hex check, which tested each line on its own, with bash [[ =~ ]], which tests the whole value.
- **Installers (unsafe-shell):** both installers are now fetched from shorebirdtech/install at commit 2ab48f0ff2cbc6f49a061b4a2cc84b3685737cc4 instead of the moving main branch. I took that SHA from the current main via lookup_action_sha. Each script is downloaded to a temp file, run, then deleted.
  - bash: runs as bash "$INSTALL_SCRIPT" --force, with -s and -- dropped.
  - Windows: runs Unblock-File on the file, then dot-sources it. Upstream used iex, which runs in the current scope; dot-sourcing keeps that. I added Unblock-File because under the RemoteSigned policy a downloaded file could be refused.

One thing changes: the installer stays at that commit, so later fixes to the upstream install script won't reach this action until someone moves the pin.

