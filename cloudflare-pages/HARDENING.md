<!-- markdownlint-disable -->

# Hardening Report: alwaysmeticulous--report-diffs-action--cloudflare-pages/v1.84.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **alwaysmeticulous--report-diffs-action--cloudflare-pages/v1.84.0** was hardened automatically. 10 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub Actions expressions are placed directly inside run: scripts in two steps. Step 'Sleep a bit...' (line 34): `sleep ${{ inputs.sleep-time }}`. Step 'Wait for deployment to be ready and get URL': line 44 puts ${{ inputs.cloudflare-account-id }}, ${{ inputs.cloudflare-project-name }} and ${{ inputs.cloudflare-api-token }} into a curl command. Lines 45, 57 and 58 put ${{ github.event_name == 'pull_request' && github.event.pull_request.head.sha || github.sha }} into jq filters. Line 47 has `${{ inputs.wait-till-ready-seconds }}`. Lines 52-53 have `${{ inputs.deployment-poll-seconds }}`. Each of these should be moved into an env: variable and expanded double-quoted. (Side note: inputs.sleep-time is never declared; the declared input is sleep-seconds.)

Locations:

- `action.yml:34`
- `action.yml:44`
- `action.yml:45`
- `action.yml:47`
- `action.yml:52`
- `action.yml:53`
- `action.yml:57`
- `action.yml:58`

### github-env-injection (severity: high)

Step 'Wait for deployment to be ready and get URL' writes url= and environment= values to $GITHUB_OUTPUT (lines 57-58). These values come from a Cloudflare API response, which is fetched using input-controlled account and project names and filtered with an interpolated github.* expression. The step strips only '\n' (`tr -d '\n'`), not '\r', and does not use the required `printf '%s' ... | tr -d '\n\r'` step. $GITHUB_OUTPUT is also left unquoted.

Locations:

- `action.yml:57`
- `action.yml:58`

### unpinned-uses (severity: high)

Composite step uses a branch ref instead of a full commit SHA: `uses: altinukshini/deployment-action@releases/v1`.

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

**Fixes applied:** script-injection, github-env-injection, unpinned-uses, static-inline-injection

**Notes:**

I moved every ${{ }} expression in both run: steps into env: variables. They are now expanded double-quoted, and the commit SHA reaches jq through --arg instead of being pasted into the filter text. The two numeric inputs (wait-till-ready-seconds, deployment-poll-seconds) are now checked to be plain digits before use, because bash evaluates the operands of [[ -gt ]] and $(( )) as expressions. The url and environment outputs are captured first, which keeps upstream's ignore-on-failure behaviour, then stripped of '\n' and '\r' with printf | tr -d '\n\r' and written to a quoted "$GITHUB_OUTPUT". altinukshini/deployment-action is pinned to commit fe2fba14b486343ce6893cff73b80e153063917a (releases/v1). Upstream bug left as is: the sleep step uses inputs.sleep-time, which is never declared (the declared input is sleep-seconds). The behaviour is unchanged: sleep gets an empty argument, exactly as upstream.

