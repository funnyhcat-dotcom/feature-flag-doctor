# feature-flag-doctor

A zero-dependency CLI that audits feature flag configs for owners, expiry dates, safe defaults, rollout percentages, kill switches, stale flags, targeting risks, and cleanup readiness.

```bash
npx feature-flag-doctor flags.json --profile strict
npx feature-flag-doctor flags.json --format markdown
```

## Why people use it

Feature flags help teams ship safely, but stale or poorly owned flags become production debt. A flag with no owner, no expiry, unsafe defaults, a 100% rollout, or personal-email targeting can hide risk for months. This tool gives product and platform teams a quick review gate for flag hygiene.

## Checks

- Flags have stable lowercase keys.
- Duplicate keys are rejected.
- Every flag has an owner or team.
- Strict mode expects descriptions.
- Every non-permanent flag has `expiresAt`, `reviewBy`, or `removeBy`.
- Expired flags are rejected.
- Near-expiry flags are warned.
- Safe default values are required.
- Risky domains such as payment/auth/delete/admin/billing are warned when production default is on.
- Rollout percentages must be 0–100.
- 100% rollouts should be launched/permanent or cleaned up.
- Rollouts over 50% should link monitoring.
- Permanent flags need a reason.
- Launched flags should be removed or marked permanent.
- Targeting personal emails is warned.
- High-impact flags should document kill switch or rollback path.
- Strict mode tracks stale flags older than 180 days.

## Input shape

```json
{
  "flags": [
    {
      "key": "checkout.new-flow",
      "owner": "payments-team",
      "description": "Gradual rollout for the new checkout flow.",
      "default": false,
      "rolloutPercentage": 25,
      "monitoring": "https://dash.example.com/checkout",
      "createdAt": "2026-06-01",
      "expiresAt": "2026-12-31",
      "status": "active",
      "killSwitch": true
    }
  ]
}
```

Also supports a `flags` object map.

## CLI

```text
feature-flag-doctor <flags.json> [options]
  --profile <basic|strict>
  --format <text|json|markdown>
  --fail-on-error
  --fail-on-warning
```

## CI example

```yaml
- run: npx feature-flag-doctor config/flags.json --profile strict --fail-on-warning
```
