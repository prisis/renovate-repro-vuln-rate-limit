# Rate-limited vulnerability PRs reported as errors

Minimal reproduction for a Renovate bug.

The repository has three dependencies with known advisories (lodash 4.17.20, minimist 1.2.5 and node-fetch 2.6.0) and caps vulnerability PRs at one:

```json
"vulnerabilityAlerts": { "enabled": true, "prConcurrentLimit": 1, "branchConcurrentLimit": 10 }
```

The branch limit is higher than the PR limit, so Renovate creates all three branches but holds back two of the PRs. With the default branch limit, the extra branches are never created and are correctly reported as `branch-limit-reached`. Ordinary updates are disabled, so only the vulnerability fixes are in play.

## Expected

Renovate opens one vulnerability PR. The others are listed under **Rate-Limited** in the Dependency Dashboard.

## Actual

Renovate opens one vulnerability PR, so the limit works. The others are listed under **Errored**, and the log shows `WARN: Unknown PrBlockedBy result` with `prBlockedBy: "RateLimited"`.

## Cause

`prBlockedByToResult` in `lib/workers/repository/update/branch/pr-blocked-by.ts` maps `RateLimited` to `pr-limit-reached` only when the branch is not a vulnerability alert. Since `vulnerabilityAlerts.prConcurrentLimit` (renovatebot/renovate#45574), vulnerability branches can be rate-limited too, so they fall through to `error`.
