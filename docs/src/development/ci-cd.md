# CI/CD

CI/CD (Continuous Integration and Continuous Deployment) refers to the automation of testing, building, and deployment for all repositories within the RubberDuckCrew organization.

The workflows, tools, and standards described here ensure consistent quality and efficient processes across the organization. For project-specific details, please refer to the documentation in the respective repositories.

::: danger Restriction in forks
Due to security restrictions, GitHub Actions (CI builds) in forks **cannot be fully executed**.
Pull requests from forks can still run limited checks (such as unit tests or linting), but they **do not have access to the secrets** required to build APKs or App Bundles.
As a result, any build steps involving signing keys or deployment credentials are **automatically skipped**.
:::

## Docs build and deployment

To automate the building and deployment of documentation, we use a GitHub Actions workflow that is defined globally in [`action-docs.yml`](https://github.com/RubberDuckCrew/.github/blob/main/.github/workflows/action-docs.yml).

In the `build` job it builds the markdown files using [vitepress](https://vitepress.dev/). After that, the documentation is deployed to Cloudflare Pages by the `deploy` job.

To use this workflow in the individual repositories, create a `.github/workflows/docs.yml` file that references the global workflow:

```yml
name: Build and deploy docs

on:
    push:
        branches: [main]
        paths: [docs/**, .github/workflows/docs.yml]
    pull_request:
        types: [opened, labeled, synchronize]
        paths: [docs/**, .github/workflows/docs.yml]

jobs:
    run:
        uses: RubberDuckCrew/.github/.github/workflows/action-docs.yml@main
        secrets: inherit
        with:
            project-name: YOUR_PROJECT_NAME
        permissions:
            contents: read
            deployments: write
            pull-requests: write
```

::: warning
Make sure to replace `YOUR_PROJECT_NAME` with the actual project name used in Cloudflare Pages and to set the `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` secrets in the repository.
:::

The Node.js version is read from the calling repository. By default the workflow uses the `node` entry of the `mise.toml` in the repository root. To use another file, e.g. `.nvmrc`, set the `node-version-file` input.

## Sync labels

The "Sync labels" workflow ensures that all repositories in the RubberDuckCrew organization use a consistent set of labels for issues and pull requests.

The labels are defined globally in [`labels.yml`](https://github.com/RubberDuckCrew/.github/blob/main/configs/conventions/labels.yml) in the `.github` repository and documented in the [Contributing conventions](/contributing/conventions#labels).

To sync them automatically to each repository, a GitHub Actions workflow is set up in the `.github/workflows/sync-labels.yml` file that uses the global workflow [`action-sync-labels.yml`](https://github.com/RubberDuckCrew/.github/blob/main/.github/workflows/action-sync-labels.yml). The individual workflow runs on a schedule and can also be triggered manually.

The global labels can be extended by repository specific labels as needed using the `additional-config` input. It should point to a YAML file in the individual repository that defines the additional labels.

```yml
name: Sync labels

on:
    schedule:
        - cron: "0 3 * * 0"
    workflow_dispatch:

jobs:
    run:
        uses: RubberDuckCrew/.github/.github/workflows/action-sync-labels.yml@main
        permissions:
            issues: write
        with:
            additional-config: ".github/labels.yml" # Optional
```

## Enforce conventions

To ensure that all contributions adhere to the project's conventions, we use a GitHub Actions workflow [`action-conventions.yml`](https://github.com/RubberDuckCrew/.github/blob/main/.github/workflows/action-conventions.yml) to enforce these rules. It is enabled by `.github/workflows/conventions.yml` in the individual repositories and runs on pull requests and checks for required labels and branch naming conventions:

```yml
name: Enforce conventions

on:
    pull_request:
        types: [opened, labeled, unlabeled, synchronize]

jobs:
    run:
        uses: RubberDuckCrew/.github/.github/workflows/action-conventions.yml@main
        permissions:
            issues: write
            pull-requests: write
```

The `enforce-labels` job of [`action-conventions.yml`](https://github.com/RubberDuckCrew/.github/blob/main/.github/workflows/action-conventions.yml) ensures that at least one label is assigned to the pull request, excluding meta labels like "Request Build", "Discussion", "Question", "Wontfix", "Duplicate", and "Work in Progress". If no label is assigned, it adds a comment prompting the user to assign a label.

The `enforce-branch-names` job of [`action-conventions.yml`](https://github.com/RubberDuckCrew/.github/blob/main/.github/workflows/action-conventions.yml) checks that the pull request branch name matches our [Branch naming](/contributing/conventions#branch-naming) conventions. Therefore, the allowed branch naming patterns are defined in [`branches.yml`](https://github.com/RubberDuckCrew/.github/blob/main/configs/conventions/branches.yml).

## Workflow Linting

We lint our GitHub Actions workflows with [arbitre](https://arbitre.jdx.dev). It helps to ensure that the workflow files are valid, secure and follow best practices.

To run arbitre automatically we use a GitHub Action workflow that is defined globally in [`action-lint-workflows.yml`](https://github.com/RubberDuckCrew/.github/blob/main/.github/workflows/action-lint-workflows.yml). It uses our shared configuration in [`arbitre.yaml`](https://github.com/RubberDuckCrew/.github/blob/main/actions/lint-workflows/arbitre.yaml). In each individual repository, enable it by creating a `.github/workflows/lint-workflows.yml` file that uses the global workflow:

```yml
name: Lint workflows

on:
    pull_request:
        paths: [.github/workflows/**]

permissions:
    contents: read

concurrency:
    group: ${{ github.workflow }}-${{ github.event.pull_request.number }}
    cancel-in-progress: true

jobs:
    run:
        uses: RubberDuckCrew/.github/.github/workflows/action-lint-workflows.yml@main
```

By default, all rules of the `default` profile apply. To check only for errors, set the `profile` input to `correctness`.

The shared configuration replaces a configuration file in the individual repository, such as `.github/arbitre.yaml` or `.github/actionlint.yaml`. When you migrate from Actionlint, delete that file and move settings that are still needed, such as ignored rules or labels of self-hosted runners, to the shared `arbitre.yaml`.

To run arbitre locally, [install it](https://arbitre.jdx.dev/install), for example with `mise use -g arbitre`. Then download the shared configuration and run arbitre in the root of the repository:

```shell
curl -sSfo /tmp/arbitre.yaml https://raw.githubusercontent.com/RubberDuckCrew/.github/refs/heads/main/actions/lint-workflows/arbitre.yaml
arbitre --config-file /tmp/arbitre.yaml
```

## Add project

This workflow automatically adds newly created issues to a specified GitHub Project. It is necessary because we use a central GitHub Project to manage issues across multiple repositories. GitHub's built-in project workflows only support automation for a single repository, so this workflow enables us to add issues from any repository to the shared project automatically.

The action is defined globally in [`action-add-project.yml`](https://github.com/RubberDuckCrew/.github/blob/main/.github/workflows/action-add-project.yml). To use it in an individual repository, create a `.github/workflows/add-project.yml` file that references the global workflow and optionally specifies the project URL. If the project URL is not specified, it defaults to our default project.

```yml
name: Add to project

on:
    issues:
        types: [opened]

jobs:
    run:
        uses: RubberDuckCrew/.github/.github/workflows/action-add-project.yml@main
        secrets: inherit
        with:
            project-url: "YOUR_PROJECT_URL (optional)"
```

## Close actions

To automatically clean up issues and pull requests when they are closed, we use a GitHub Actions workflow defined globally in [`action-close-actions.yml`](https://github.com/RubberDuckCrew/.github/blob/main/.github/workflows/action-close-actions.yml).
It performs actions such as deleting action caches for closed pull requests and removing certain labels from closed issues and pull requests.

In each individual repository, enable it by creating a `.github/workflows/close-actions.yml` file that uses the global workflow:

```yml
name: Close Actions

on:
    issues:
        types: [closed]
    pull_request:
        types: [closed]

jobs:
    run:
        uses: RubberDuckCrew/.github/.github/workflows/action-close-actions.yml@main
        secrets: inherit
        permissions:
            issues: write
            pull-requests: write
            actions: write
```
