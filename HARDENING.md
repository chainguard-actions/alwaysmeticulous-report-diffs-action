<!-- markdownlint-disable -->

# Hardening Report: alwaysmeticulous--report-diffs-action/v1.84.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **alwaysmeticulous--report-diffs-action/v1.84.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/alwaysmeticulous/report-diffs-action:releases-v1"`. Pin it to an @sha256 digest.

Locations:

- `action.yml:67`

### unpinned-uses (severity: high)

A composite step references an action by branch or tag instead of a 40-character commit SHA: `uses: altinukshini/deployment-action@releases/v1`.

Locations:

- `cloudflare-pages/action.yml:60`

### script-injection (severity: high)

Rule (a): an expression is placed directly into a run: script in the step 'Sleep a bit to wait for the deployment to exist': `run: sleep ${{ inputs.sleep-time }}`. Pass the input through an env: variable and double-quote it.

Locations:

- `cloudflare-pages/action.yml:34`

### script-injection (severity: high)

Rule (a): several expressions are placed directly into the run: script of the step 'Wait for deployment to be ready and get URL'. These include `${{ inputs.cloudflare-account-id }}`, `${{ inputs.cloudflare-project-name }}` and `${{ inputs.cloudflare-api-token }}` in the curl call (line 44), and `${{ github.event_name == 'pull_request' && github.event.pull_request.head.sha || github.sha }}` in jq filters (lines 45, 57, 58). They also include `if [[ $SLEPT -gt ${{ inputs.wait-till-ready-seconds }} ]]` (line 47), `sleep ${{ inputs.deployment-poll-seconds }}` (line 52) and `SLEPT=$((SLEPT+${{ inputs.deployment-poll-seconds }}))` (line 53). Move them into env: variables and double-quote every expansion.

Locations:

- `cloudflare-pages/action.yml:44`
- `cloudflare-pages/action.yml:45`
- `cloudflare-pages/action.yml:47`
- `cloudflare-pages/action.yml:52`
- `cloudflare-pages/action.yml:53`
- `cloudflare-pages/action.yml:57`
- `cloudflare-pages/action.yml:58`

### github-env-injection (severity: high)

The step 'Wait for deployment to be ready and get URL' writes `url=` and `environment=` to $GITHUB_OUTPUT (unquoted). The values come from a Cloudflare API response, fetched from a URL built from inputs and filtered with an inline github.* expression. They pass only through `tr -d '\n'`. The required `printf '%s' ... | tr -d '\n\r'` step is missing, so carriage returns are not stripped. Lines: `echo "url=`...`" >> $GITHUB_OUTPUT` and `echo "environment=`...`" >> $GITHUB_OUTPUT`.

Locations:

- `cloudflare-pages/action.yml:57`
- `cloudflare-pages/action.yml:58`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection

**Notes:**

I pinned the Docker image in action.yml to its digest, keeping the tag and the docker:// prefix: docker://ghcr.io/alwaysmeticulous/report-diffs-action:releases-v1@sha256:d9af5620…. There is no v1.84.0 image tag, so I pinned the releases-v1 tag the action already uses. I also pinned altinukshini/deployment-action to fe2fba14b486343ce6893cff73b80e153063917a (# releases/v1). In cloudflare-pages/action.yml, every ${{ }} expression in the run: scripts now goes through env: and is double-quoted. The commit SHA is passed to jq with --arg instead of being pasted into the jq filter. The url and environment values are cleaned with printf '%s' | tr -d '\n\r' and written to "$GITHUB_OUTPUT" with the path quoted. I made two behaviour changes. First, the two polling inputs must now be whole numbers, and the step stops with an error if they aren't; bash arithmetic would otherwise evaluate their contents. Second, a failing jq in the output step no longer stops the step (|| true), which matches upstream, where the command ran inside echo. Not changed: the sleep step reads inputs.sleep-time, but the input is actually named sleep-seconds. So, as in upstream, that step most likely fails on every run, because sleep gets an empty value. I didn't change this, to keep upstream's behaviour.

