<!-- markdownlint-disable -->

# Hardening Report: alwaysmeticulous--report-diffs-action/v1.83.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **alwaysmeticulous--report-diffs-action/v1.83.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag instead of a sha256 digest: `image: "docker://ghcr.io/alwaysmeticulous/report-diffs-action:releases-v1"`.

Locations:

- `action.yml:106`

### unpinned-uses (severity: high)

Composite action step references an action by branch/tag instead of a 40-char commit SHA: `uses: altinukshini/deployment-action@releases/v1`.

Locations:

- `cloudflare-pages/action.yml:60`

### script-injection (severity: high)

Rule (a): an expression is placed directly in a run: block in the 'Sleep a bit to wait for the deployment to exist' step: `run: sleep ${{ inputs.sleep-time }}`.

Locations:

- `cloudflare-pages/action.yml:34`

### script-injection (severity: high)

Rule (a): several expressions are placed directly in the run: script of the 'Wait for deployment to be ready and get URL' step. Examples: `curl -s -X GET "https://api.cloudflare.com/client/v4/accounts/${{ inputs.cloudflare-account-id }}/pages/projects/${{ inputs.cloudflare-project-name }}/deployments" -H "Authorization: Bearer ${{ inputs.cloudflare-api-token }}"`, `if [[ $SLEPT -gt ${{ inputs.wait-till-ready-seconds }} ]]`, `sleep ${{ inputs.deployment-poll-seconds }}`, `SLEPT=$((SLEPT+${{ inputs.deployment-poll-seconds }}))`, and `${{ github.event_name == 'pull_request' && github.event.pull_request.head.sha || github.sha }}` inside the jq filters. These values should be passed through env: variables and expanded in double quotes.

Locations:

- `cloudflare-pages/action.yml:38`
- `cloudflare-pages/action.yml:44`
- `cloudflare-pages/action.yml:45`
- `cloudflare-pages/action.yml:47`
- `cloudflare-pages/action.yml:52`
- `cloudflare-pages/action.yml:53`
- `cloudflare-pages/action.yml:57`
- `cloudflare-pages/action.yml:58`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection

**Notes:**

Fixed all four findings.

Pinning:
- action.yml: the Docker image is now pinned by digest, with the docker:// scheme and the releases-v1 tag kept: docker://ghcr.io/alwaysmeticulous/report-diffs-action:releases-v1@sha256:b86313a0.... I used releases-v1 because the registry returned 404 for a v1.83.0 tag. I didn't try a tag named after the upstream commit, so I don't know if one exists.
- cloudflare-pages/action.yml: altinukshini/deployment-action is now pinned to fe2fba14b486343ce6893cff73b80e153063917a (# releases/v1).

Script injection (cloudflare-pages/action.yml):
- The sleep step now gets inputs.sleep-time through env and runs sleep "$SLEEP_TIME".
- In the polling step, the account ID, project name, API token, the two timeout inputs and the commit SHA expression all moved into env. The script uses them as quoted variables, and the SHA reaches jq through --arg sha instead of being pasted into the filter text.
- Bash arithmetic evaluates the contents of variables, which can run commands, so the script now checks first that wait-till-ready-seconds and deployment-poll-seconds are plain whole numbers. Upstream would have failed on non-numbers anyway.
- The writes to GITHUB_OUTPUT now strip \r as well as \n.

Unfixed upstream bug: the step reads inputs.sleep-time, but the declared input is sleep-seconds. I kept that as it was.

