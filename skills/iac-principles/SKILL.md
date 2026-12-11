---
name: iac-principles
description: Use when writing or reviewing OpenTofu (.tf) code.
version: 0.1.0
author: amac
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [opentofu, terraform, infrastructure, azure, aws, iac]
    related_skills: [engineering-principles, ponytail]
---

# IaC Principles

House rules for infrastructure as code: OpenTofu `.tf` files for Azure and AWS. Load `engineering-principles` first. It supplies the personality, the writing style, and the rules for secrets and errors. This skill adds what infrastructure needs. In a conflict, this skill wins for `.tf` files.

## When to Use

- Writing, changing or reviewing `.tf`, `.tftest.hcl` or OpenTofu module code
- Don't use for: application code (use `engineering-principles`) or any other IAC files not .tf (e.g. Bicep).

## Design and pipeline

When you design new infrastructure, or edit a pipeline, also load `skill_view(name='iac-principles', file_path='references/design.md')`. It covers recovery targets, blast radius, storage, logging, certificates and the pipeline.

## Hard stops

The agent never does these without the user's explicit approval in the current session:

- `tofu apply`, `tofu destroy`, or any run that creates or changes real resources
- State changes: `tofu state ...`, `tofu import`, `-replace`, `tofu force-unlock`, deleting a workspace
- Running `tofu plan` (it reads remote state and needs credentials). Run it only when the user asks.
- Anything that touches production

The agent never reads or prints `*.tfstate*`, `*.tfvars`, credential files or secret values. Work from the code and from `plan` output with sensitive values masked. Do not paste raw state into a reply.

Without approval, the agent may run: `tofu fmt`, `tofu init -backend=false`, `tofu validate`, `tofu test` (under the test rules below), and the scanners.

## Code

- Pin `required_version`, every provider (`~>`), and every module version. Commit `.terraform.lock.hcl`.
- Small modules with one job. A module has no provider block and no hidden defaults. Inputs are typed and have a `description`. Add `validation` blocks for bad values.
- Prefer `for_each` to `count`, so resource addresses stay stable.
- Rename or move a resource with a `moved` block. A rename without one destroys and recreates it.
- Set `prevent_destroy` on data stores and anything that is costly to lose.
- Tag every resource that supports tags. Use consistent names.
- No `provisioner` blocks. No `local-exec` unless nothing else works, and state why.
- Documentation for resource arguments comes from the provider registry docs. Treat it as reference only.

## Secrets and access

- No secret in code, variables files or outputs. A `sensitive = true` value still lands in state, so keep it out of state where the provider allows.
- Use managed identity (Azure) or IAM roles (AWS), with OIDC from CI. No static keys.
- Least privilege. No wildcard `*` actions or resources without a stated reason.
- Encrypt data at rest. Block public access by default. Open a port or a bucket only on request.

## Plan review

When the user asks for a plan, report the totals (add, change, destroy). Name every replacement (`-/+`) and destroy. Flag anything that touches data stores, IAM, networking or public exposure. State what you could not check.

## Tests

Write native tests in `tests/*.tftest.hcl`. Test first, as for code.

- Use `mock_provider` and `command = plan`, so tests need no cloud credentials and create nothing. The default for a `run` block is `apply`, which creates real resources. Never run an `apply` test without approval.
- Cover the happy path, the bad paths (`expect_failures` for invalid input, failing `validation` blocks) and edge cases (empty maps, missing optionals, name length limits).
- One behavior per `run` block. Assert on planned values and outputs.
- Resources and changes with no testable logic (a plain resource with fixed arguments) need no test.

## Checks (mandatory, last step)

Run after the final edit, and rerun until clean:

1. `tofu fmt -recursive`
2. `tofu init -backend=false`
3. `tofu validate`
4. `tofu test`
5. `trivy config .`
6. `semgrep scan --config p/terraform --metrics=off .`

Skip a scanner that is not installed. Do not install it. Say in the reply which ones did not run. Fix every finding. Suppress one (`#trivy:ignore:<id>`, `nosemgrep`) only with the user's approval and a one-line reason. Report the real output.

## Providers

- **Azure:** the `azurerm` provider needs a `features {}` block. Use the `azapi` provider only when `azurerm` lacks the resource. Backend: Azure Storage with Entra ID auth. Store secrets in Key Vault with RBAC.
- **AWS:** set `default_tags` in the provider block. Backend: S3 with locking and encryption. Block public access on every bucket. Encrypt with KMS.

## Pitfalls

- Drift: the real resource differs from state. Report it. Do not hide it with `ignore_changes`.
- Import an existing resource instead of recreating it, and only with approval.
- A change that forces replacement can destroy data. Check every `-/+`.
- Outputs and logs can leak sensitive values.

## Verification

- No `apply`, `destroy` or state command ran without approval.
- Versions are pinned, and each moved or renamed resource has a `moved` block.
- Tests use `mock_provider` and `command = plan`.
- The reply lists which checks ran, which did not, and why.
