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
- Every Renovate manager is on. The preset sets no `enabledManagers`, so Go, npm, Docker, Python, Ruby, pre-commit, mise, asdf, Terraform and GitHub Actions deps are all tracked. A repo that sets its own `enabledManagers` turns the rest off, and the aqua and OpenTofu pin rules need `custom.regex` in that list.
- A version pin with a `# renovate: datasource=github-releases depName=owner/repo` comment above it is tracked, for an `ARG` or `ENV` `*_VERSION` line in a Dockerfile and a `*_VERSION:` key in a workflow. A pin without the comment is not updated.
- Minor, patch, pin and digest updates go in one PR per ecosystem: `go-modules`, `npm`, `container-images`, `python`, `ruby`, `pre-commit`, `tool-versions`, `pinned-tools`, `tf` and the GitHub Actions groups. Major updates get their own PR.
- Minor, patch, pin and digest updates auto-merge for GitHub Actions, pre-commit and tool versions (mise, asdf). Every other group waits for a reviewer, because those updates change what runs in production or CI.
- One `OpenTofu` group for the `opentofu/opentofu` release across `aqua.yaml`, `.trunk/trunk.yaml`, `terraform_version` in tfvars and stack yaml, and `tofu_version` in workflows. One PR per repo bumps every pin together.
- `required_version` in `.tf` is not managed. OpenTofu 1.12 and later ignores it in `.tf` files, and the terraform manager would bump it against Terraform releases.

## Change the preset

Open a PR. The `Validate preset` workflow runs `renovate-config-validator --strict`. A broken preset breaks every extending repo, so do not merge a red check.
