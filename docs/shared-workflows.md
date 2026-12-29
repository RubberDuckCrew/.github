# Shared workflows and configuration

All repositories of the organization can use the workflows and the Renovate configuration below. Pin them to a [release](https://github.com/RubberDuckCrew/.github/releases), Renovate keeps the version up to date.

## Workflows

To use a workflow, copy the example into your repository and replace the local path in `uses` with the commented one.

| Workflow                                                           | Purpose                                                                 | Example                                                                               |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [Enforce conventions](../.github/workflows/action-conventions.yml) | Labels pull requests and comments on wrong branch names                 | [`conventions.yml`](../.github/workflows/conventions.yml)                             |
| [Lint workflows](../.github/workflows/action-lint-workflows.yml)   | Checks the workflow files with [arbitre](https://arbitre.jdx.dev)       | Job `lint-workflows` in [`check-release.yml`](../.github/workflows/check-release.yml) |
| [Sync labels](../.github/workflows/action-sync-labels.yml)         | Applies the shared labels                                               | [`sync-labels.yml`](../.github/workflows/sync-labels.yml)                             |
| [Close actions](../.github/workflows/action-close-actions.yml)     | Removes the label "🚧 Work in Progress" and deletes pull request caches | [`close-actions.yml`](../.github/workflows/close-actions.yml)                         |
| [Add to project](../.github/workflows/action-add-project.yml)      | Adds new issues to our shared GitHub Project                            | [`add-project.yml`](../.github/workflows/add-project.yml)                             |
| [Sync webhook](../.github/workflows/action-sync-webhook.yml)       | Sets up the webhook for repository events                               | [`sync-webhook.yml`](../.github/workflows/sync-webhook.yml)                           |

> [!WARNING]
> "Sync labels" deletes all labels that are not part of the [shared labels](../configs/conventions/labels.yml). Define repository-specific labels in a file and pass it as `additional-config`.

"Lint workflows" always uses the shared [`arbitre.yaml`](../actions/lint-workflows/arbitre.yaml) and ignores a configuration file in the individual repository. To get the same result locally, download it and run `arbitre --config-file <path>`.

## Renovate

Extend the [shared configuration](../configs/renovate/renovate-rubberduckcrew.json) in `.github/renovate.json`:

```json
{
    "$schema": "https://docs.renovatebot.com/renovate-schema.json",
    "extends": [
        "github>RubberDuckCrew/.github//configs/renovate/renovate-rubberduckcrew.json#vX.Y.Z"
    ]
}
```

It also pins and updates the actions and reusable workflows in `uses:` lines of `README.md` files.

It pins dependencies to exact versions. In libraries, turn that off with `"rangeStrategy": "auto"`, because pinning can [cause conflicts](https://docs.renovatebot.com/dependency-pinning/#ranges-for-libraries) in the projects that use them.
