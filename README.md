# renovate-config

Shared [Renovate](https://docs.renovatebot.com/config-presets/) preset for masterpointio repositories.

## Use it

Replace a repo's private Renovate config with:

```json5
{
  extends: ['github>masterpointio/renovate-config'],
}
```

Renovate reads `default.json5` from this repo's default branch, so a change here reaches every extending repo on its next run.
Repo-specific rules go after the `extends` line. The last preset wins on a conflict.

## What the preset sets

- `config:best-practices` and the `aquaproj/aqua-renovate-config` preset.
- `minimumReleaseAge: '1 month'` and a monthly schedule.
- `enabledManagers` includes `custom.regex`. A repo that sets its own `enabledManagers` must keep `custom.regex`, or the aqua and OpenTofu pin rules stop running.
- One `OpenTofu` group for the `opentofu/opentofu` release across `aqua.yaml`, `.trunk/trunk.yaml`, `terraform_version` in tfvars and stack yaml, and `tofu_version` in workflows. One PR per repo bumps every pin together.
- `required_version` in `.tf` is not managed. OpenTofu 1.12 and later ignores it in `.tf` files, and the terraform manager would bump it against Terraform releases.

## Change the preset

Open a PR. The `Validate preset` workflow runs `renovate-config-validator --strict`. A broken preset breaks every extending repo, so do not merge a red check.
