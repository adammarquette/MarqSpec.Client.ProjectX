# ADR-0013 — Publish to nuget.org with Trusted Publishing, not a stored API key

**Status:** Accepted (2026-11-28, gh#133)

## Context

`release.yml` pushed with `secrets.NUGET_API_KEY`, a long-lived nuget.org API key stored as a repository
secret on 2026-03-28. On 2026-11-28 the approved `v3.0.1` release failed at the push with
`403 (The specified API key has expired)` (gh#129). Nothing in the repository could have warned about it: the key's
expiry existed only in the nuget.org console. A stored key is also a standing credential. Anyone who can
exfiltrate a repository secret can publish under this package ID until the key is revoked.

nuget.org **Trusted Publishing** removes the stored key. The publish job presents its GitHub OIDC token to
nuget.org through `NuGet/login@v1`, and nuget.org returns an API key that is valid for **one hour**. Each OIDC
token buys exactly one key.

## Decision

**The release workflow obtains a short-lived key with `NuGet/login@v1` immediately before the push.** It stores no
nuget.org API key.

- The `publish` job declares `permissions: id-token: write` (plus `contents: read`). No other job in any workflow
  gets `id-token`.
- The login step runs **after** build, test and pack, directly before `dotnet nuget push`, so the one-hour key is
  never alive during the long steps.
- `NuGet/login@v1` takes `user`: the nuget.org **profile name**, not an email. It is read from the repository
  secret `NUGET_USER` (not sensitive, but the NuGet docs recommend a secret), and the job fails fast if that is
  empty.
- One `dotnet nuget push "./artifacts/*.nupkg"` pushes the `.nupkg` and, alongside it, the `.snupkg`, with the
  same temporary key (R-10.3).
- The `production` environment approval on the `gate` job is unchanged. A published package cannot be
  unpublished, so the human gate stays in front of the credential, not behind it.

### The nuget.org policy (console-only configuration, recorded here)

Created by the package owner on nuget.org: username → **Trusted Publishing** → add a policy.

| Field | Value |
|---|---|
| Repository Owner | `adammarquette` |
| Repository | `MarqSpec.Client.ProjectX` |
| Workflow File | `release.yml` (file name only, no `.github/workflows/` path) |
| Environment | *empty*. The `publish` job does not run in an environment; only `gate` does |

A policy may start **pending activation** for 7 days. If nothing publishes in that window it goes inactive and can
be restarted from the console. The first successful publish binds it to the repository's and owner's GitHub IDs
and makes it permanent. (For a policy owned by an organization, it
also goes inactive if its creator is removed from that organization or the organization is locked or deleted. This
policy is owned by the maintainer's user account, so that case does not arise.)

## Consequences

- **No credential to rotate, and no expiry to miss.** The failure mode of gh#129 cannot recur.
- **Renaming `release.yml` breaks publishing.** The policy names the file. Rename both, or neither.
- **Publishing from a fork or another workflow is refused by construction.** The OIDC token names this repository
  and this workflow file.
- **A rerun of a release cut before this change still uses the old workflow**, because a rerun executes the
  workflow at the tagged commit. A release cut before gh#133 can only be published with a stored key or by
  re-cutting it.
- After the first trusted publish succeeds, `NUGET_API_KEY` is deleted from the repository and the old key revoked
  on nuget.org. Until then it is unused, not live.

## Alternatives considered

**Keep a stored key and rotate it on a calendar.** Rejected: it keeps the standing credential and turns a 365-day
expiry into a recurring manual chore that fails silently when missed, as gh#129 showed.

**Merge `gate` into `publish`, give that job `environment: production`, and bind the policy to the environment.**
This is available, and tighter. A job that references an environment with required reviewers does not start until
it is approved, so the merged job would still build only after approval, would need one approval, and would let
the policy require `Environment = production`. **Deferred, not rejected:** this change is kept to the credential
swap so the first trusted publish runs on the release structure already proven on v2.0.0–v3.0.0, and the
repository-plus-workflow binding already excludes every other publisher. Adopting it later is a workflow edit plus
setting the policy's Environment field; it is worth doing if any other workflow ever gains `id-token`. Keeping
`environment: production` on *both* jobs is the variant that would cost a second approval per release.
