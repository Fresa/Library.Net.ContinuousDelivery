# Library.Net.ContinuousDelivery
Continuous delivery action and workflow for releasing DotNet libraries on NuGet.org.

[![Continuous Delivery](https://github.com/Fresa/Library.Net.ContinuousDelivery/actions/workflows/cd.yml/badge.svg)](https://github.com/Fresa/Library.Net.ContinuousDelivery/actions/workflows/cd.yml)

## Getting Started
The release is available as a composite action and as a reusable workflow. Releases produce minor and major tags that can be referenced instead of a release tag, branch or commit. [Recommended](https://docs.github.com/en/actions/sharing-automations/creating-actions/about-custom-actions#using-tags-for-release-management) is to follow a major tag, i.e `v1`. 

### Action
Publishes to NuGet.org with [trusted publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing), so no long-lived API key is needed. Add a trusted publishing policy on NuGet.org with your repository and the file name of the workflow that uses the action, and set `nuget_user` to the username of the policy's creator.

Example workflow that releases on every push:
```yaml
name: Continuous Delivery

on:
  push:
    branches:
      - "**"
    tags-ignore:
      - '**'

jobs:
  release:
    name: Release
    runs-on: ubuntu-latest
    if: github.actor != 'dependabot[bot]'
    permissions:
      # Create release and tags
      contents: write
      # Trusted publishing
      id-token: write
    steps:
      - uses: Fresa/Library.Net.ContinuousDelivery@v1
        with:
          project_path: src/Project
          project_name: Project
          nuget_user: ${{ secrets.NUGET_USER }}
```

The action checks out the repository itself. Set `nuget_api_key` instead of `nuget_user` to publish with an API key.

### Reusable workflow
Publishes with an API key. NuGet.org only accepts trusted publishing from a workflow file in the repository that the policy names, which rules out a reusable workflow in another repository.

Example workflow that releases on every push:
```yaml
name: Continuous Delivery

on:
  push:
    branches:
      - "**"
    tags-ignore:
      - '**'

permissions:
  contents: write  

jobs:
  release:
    name: Release
    uses: https://github.com/Fresa/Library.Net.ContinuousDelivery/.github/workflows/release.yml@main
    with:
      project_path: src/Project
      project_name: Project
    secrets: 
      nuget_api_key: ${{ secrets.NUGET_API_KEY }}
```

## What does it do?
- Determines a semantic version based on conventional commits, see [Trunk Based Release Versioning](https://github.com/marketplace/actions/trunk-based-release-versioning).
- Generates release notes since last release, see [Semantic Release Notes Generator](https://github.com/marketplace/actions/semantic-release-notes-generator).
- Packages a project as a NuGet package by using the `Project.PropertyGroup.PackageId` project property from the referenced project.
- Generates a Github release
- Updates latest minor and major tags
- Publishes the NuGet package to nuget.org

# Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

Please make sure to update tests as appropriate.

# License
[MIT](LICENSE)
