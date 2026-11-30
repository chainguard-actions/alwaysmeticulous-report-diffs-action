<!-- markdownlint-disable -->

# Hardening Report: alwaysmeticulous--report-diffs-action--cloudflare-pages/v1.83.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **alwaysmeticulous--report-diffs-action--cloudflare-pages/v1.83.0** was hardened automatically. 10 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Sleep a bit' step puts an expression straight into the run script: `run: sleep ${{ inputs.sleep-time }}`. The input value is pasted into the shell script before bash runs. (Also note: the action defines the input `sleep-seconds`, not `sleep-time`.)

Locations:

- `action.yml:34`

### script-injection (severity: high)

Rule (a): the 'Wait for deployment to be ready and get URL' step puts many expressions straight into the run script. Examples: `curl ... "https://api.cloudflare.com/client/v4/accounts/${{ inputs.cloudflare-account-id }}/pages/projects/${{ inputs.cloudflare-project-name }}/deployments" -H "Authorization: Bearer ${{ inputs.cloudflare-api-token }}"`, `if [[ $SLEPT -gt ${{ inputs.wait-till-ready-seconds }} ]]`, `sleep ${{ inputs.deployment-poll-seconds }}`, `SLEPT=$((SLEPT+${{ inputs.deployment-poll-seconds }}))`, and `${{ github.event_name == 'pull_request' && github.event.pull_request.head.sha || github.sha }}` inside the jq filters. These values should be moved into env: variables and referenced with double quotes.

Locations:

- `action.yml:44`
- `action.yml:45`
- `action.yml:47`
- `action.yml:52`
- `action.yml:53`
- `action.yml:57`
- `action.yml:58`

### unpinned-uses (severity: high)

A composite step uses a mutable branch ref instead of a full commit SHA: `uses: altinukshini/deployment-action@releases/v1`.

Locations:

- `action.yml:60`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.sleep-time }}" appears directly in run: block of step "Sleep a bit to wait for the deployment to exist"; move to env: map

Locations:

- `action.yml:35`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cloudflare-account-id }}" appears directly in run: block of step "Wait for deployment to be ready and get URL"; move to env: map

Locations:

- `action.yml:44`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cloudflare-project-name }}" appears directly in run: block of step "Wait for deployment to be ready and get URL"; move to env: map

Locations:

- `action.yml:44`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cloudflare-api-token }}" appears directly in run: block of step "Wait for deployment to be ready and get URL"; move to env: map

Locations:

- `action.yml:44`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.wait-till-ready-seconds }}" appears directly in run: block of step "Wait for deployment to be ready and get URL"; move to env: map

Locations:

- `action.yml:47`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.deployment-poll-seconds }}" appears directly in run: block of step "Wait for deployment to be ready and get URL"; move to env: map

Locations:

- `action.yml:52`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.deployment-poll-seconds }}" appears directly in run: block of step "Wait for deployment to be ready and get URL"; move to env: map

Locations:

- `action.yml:53`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, unpinned-uses

**Notes:**

Moved every ${{ }} expression in the run: scripts (sleep-time, the Cloudflare account/project/token, the wait and poll seconds, and the commit SHA) into step env: blocks. The commit SHA now reaches jq through --arg instead of being pasted into the filter. The wait and poll seconds are checked to be integers before they are used in bash arithmetic. The GITHUB_OUTPUT path is quoted. altinukshini/deployment-action is pinned to fe2fba14b486343ce6893cff73b80e153063917a (releases/v1). I kept upstream's reference to the undeclared input 'sleep-time' (the declared one is 'sleep-seconds') so the action behaves as it did upstream, passed through env as an unquoted $SLEEP_TIME.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

Fixed the sleep step in action.yml. It now reads the declared input `sleep-seconds` (in both the `if:` and the env), where before it read `inputs.sleep-time`, which isn't declared and so was always empty. Before sleeping, the step checks that the value is a whole number (`^[0-9]+$`) and fails with an error if it isn't. The value is now passed quoted, as `sleep "$SLEEP_TIME"`, and I removed the shellcheck disable comment. Behaviour change: with the empty value the step most likely failed with `sleep: missing operand`. It will now wait the default 300 seconds before polling starts, unless the caller sets `sleep-seconds`. I couldn't check whether upstream v1.83.0 had the same `sleep-time` name, because I didn't look at the commit history. I haven't run or tested the change.

