# Atya Renovate preset

Shared Renovate configuration for AtyaLibraries .NET repositories.

The preset schedules dependency updates weekly, groups related NuGet packages,
requires approval for major updates, pins GitHub Actions to digests, and enables
weekly lock-file maintenance.

Current Renovate versions automatically run `dotnet restore --force-evaluate`
when a NuGet dependency changes and an existing `packages.lock.json` is present.
This keeps central package versions and NuGet lock files synchronized in the
same pull request.

## Opt in

Add a `renovate.json` file at the repository root:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>AtyaLibraries/renovate-config"
  ]
}
```
