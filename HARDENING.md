<!-- markdownlint-disable -->

# Hardening Report: alwaysmeticulous--report-diffs-action/v1.85.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **alwaysmeticulous--report-diffs-action/v1.85.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the composite action's run: blocks put GitHub expressions straight into the shell script. Line 34: `run: sleep ${{ inputs.sleep-time }}`. Lines 44-53 in the get-deployment step: `${{ inputs.cloudflare-account-id }}` and `${{ inputs.cloudflare-project-name }}` are inside the curl URL, `${{ inputs.cloudflare-api-token }}` is inside the Authorization header, and `${{ inputs.wait-till-ready-seconds }}` and `${{ inputs.deployment-poll-seconds }}` are unquoted in arithmetic and sleep. Lines 45, 57 and 58 also put `${{ github.event_name == 'pull_request' && github.event.pull_request.head.sha || github.sha }}` inside the jq filter. Fix: pass each value in through an env: variable and expand it double-quoted.

Locations:

- `cloudflare-pages/action.yml:34`
- `cloudflare-pages/action.yml:44`
- `cloudflare-pages/action.yml:45`
- `cloudflare-pages/action.yml:47`
- `cloudflare-pages/action.yml:52`
- `cloudflare-pages/action.yml:53`
- `cloudflare-pages/action.yml:57`
- `cloudflare-pages/action.yml:58`

### github-env-injection (severity: high)

The get-deployment step writes `url=` and `environment=` to $GITHUB_OUTPUT (lines 57-58). Both values are picked out of the Cloudflare API response by a jq filter that has the github.* context interpolated into it. The output is passed through `tr -d '\n'` only. The required `printf '%s' ... | tr -d '\n\r'` sanitization is not applied, so carriage returns are not removed. $GITHUB_OUTPUT is also unquoted.

Locations:

- `cloudflare-pages/action.yml:57`
- `cloudflare-pages/action.yml:58`

### unpinned-uses (severity: high)

A composite step references an action by branch instead of a 40-character commit SHA: `uses: altinukshini/deployment-action@releases/v1`.

Locations:

- `cloudflare-pages/action.yml:60`

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag instead of a sha256 digest: `image: "docker://ghcr.io/alwaysmeticulous/report-diffs-action:releases-v1"`.

Locations:

- `action.yml:67`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, unpinned-uses

**Notes:**

I fixed all four findings. Nothing was run or tested.

**cloudflare-pages/action.yml**
- **Script injection:** every `${{ }}` value in the two `run:` scripts now comes in through the step's `env:` block. That covers the sleep time, the Cloudflare account ID, project name and API token, the wait and poll times, and the commit SHA. Each one is expanded double-quoted.
- **Commit SHA in jq:** the SHA is now handed to jq as a value with `--arg sha`. It is no longer pasted into the filter text.
- **Added check:** the wait and poll times must be plain numbers, or the step stops with an error. Bash treats a variable's contents as code inside arithmetic, so a crafted value could otherwise still run a command.
- **Output writes:** the `url` and `environment` values are now cleaned with `printf '%s' ... | tr -d '\n\r'`, which also strips carriage returns, before being written to `"$GITHUB_OUTPUT"` (now quoted). I added `|| true` to those two jq lines so a jq failure still doesn't stop the step, as before.
- **Pinned action:** `altinukshini/deployment-action` is pinned to `fe2fba14b486343ce6893cff73b80e153063917a # releases/v1`.

**action.yml**
- `runs.image` is now `docker://ghcr.io/alwaysmeticulous/report-diffs-action:releases-v1@sha256:08b29708df9f0dd34400726104529448877d8faed8b4a817fff67343a7561c2b`.
- That digest is whatever `releases-v1` points to today, which may not be the v1.85.0 build. There is no `v1.85.0` tag on ghcr.io (lookup returned 404), so I couldn't pin to that release directly.

**Existing upstream bug, left as is:** the first step reads `inputs.sleep-time`, but the declared input is `sleep-seconds`. The value is always empty, so the step's condition is always true and `sleep` gets an empty argument, which fails. That was already true upstream before my change, and it is still the case.

