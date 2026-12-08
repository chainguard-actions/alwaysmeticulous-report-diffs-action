<!-- markdownlint-disable -->

# Hardening Report: alwaysmeticulous--report-diffs-action--cloudflare-pages/v1.85.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **alwaysmeticulous--report-diffs-action--cloudflare-pages/v1.85.0** was hardened automatically. 11 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): an expression is placed directly inside a run: script in the 'Sleep a bit' step: `run: sleep ${{ inputs.sleep-time }}`. The value is substituted into the script before the shell runs, so anyone who controls this input can inject shell commands. Fix: pass it through an env: variable and quote it ("$SLEEP_TIME"). Note that `sleep-time` is not a declared input. The declared input is `sleep-seconds`.

Locations:

- `action.yml:34`

### script-injection (severity: high)

Rule (a): the 'Wait for deployment to be ready and get URL' step places many expressions directly in its run: script. These include `${{ inputs.cloudflare-account-id }}`, `${{ inputs.cloudflare-project-name }}` and `${{ inputs.cloudflare-api-token }}` in the curl URL and header (line 44), `${{ github.event_name == 'pull_request' && github.event.pull_request.head.sha || github.sha }}` inside the jq filters (lines 45, 57, 58), `[[ $SLEPT -gt ${{ inputs.wait-till-ready-seconds }} ]]` (line 47), `sleep ${{ inputs.deployment-poll-seconds }}` (line 52) and `SLEPT=$((SLEPT+${{ inputs.deployment-poll-seconds }}))` (line 53). Fix: move every value into env: variables and use them as quoted shell variables.

Locations:

- `action.yml:44`
- `action.yml:45`
- `action.yml:47`
- `action.yml:52`
- `action.yml:53`
- `action.yml:57`
- `action.yml:58`

### github-env-injection (severity: high)

The 'Wait for deployment to be ready and get URL' step writes `url=` and `environment=` to $GITHUB_OUTPUT (unquoted). The values are taken from a Cloudflare API response, which is fetched with inputs.* values and filtered with a github.* expression. Before the write the values only go through `tr -d '\n'`. The required `printf '%s' ... | tr -d '\n\r'` step is missing, so carriage returns are not removed. Lines: `echo "url=`echo "$LAST_RESULT" | jq ... | tr -d '\n'`" >> $GITHUB_OUTPUT` and `echo "environment=..." >> $GITHUB_OUTPUT`.

Locations:

- `action.yml:57`
- `action.yml:58`

### unpinned-uses (severity: high)

A composite step points to a branch ref, not a 40-character commit SHA: `uses: altinukshini/deployment-action@releases/v1`.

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

**Fixes applied:** script-injection, static-inline-injection, github-env-injection, unpinned-uses

**Notes:**

I fixed all the findings in hardened/action/action.yml.

- **Expressions in run: scripts:** every `${{ }}` expression is now passed in through the step's `env:` block and used as a quoted shell variable. This covers the inputs, the API token and the commit SHA.
- **Commit SHA in the jq filters:** it now goes in with `jq --arg sha`, so the value is never spliced into the filter text.
- **Poll and wait values:** wait-till-ready-seconds and deployment-poll-seconds are checked to be whole numbers before they are used in arithmetic, and the step stops if they aren't. Upstream would also break on bad values, just with less clear errors.
- **Outputs:** the `url` and `environment` values are captured first, with `|| true` because upstream's backtick form ignored jq failures too. They then go through `printf '%s' | tr -d '\n\r'` before being written to `"$GITHUB_OUTPUT"`.
- **Unpinned action:** altinukshini/deployment-action is pinned to fe2fba14b486343ce6893cff73b80e153063917a, with a `# releases/v1` comment.

One thing I left as upstream had it: the sleep step reads the undeclared input `inputs.sleep-time`, not the declared `sleep-seconds`. Switching it would quietly add a 300-second default sleep. As upstream stands, if a caller doesn't pass sleep-time, `sleep` gets no argument and fails, both before and after my change. This looks like an upstream bug worth reporting.

