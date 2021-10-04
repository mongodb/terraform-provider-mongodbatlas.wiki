# Provider Pre-release

## Pre-requisites
- We need to install the [github changelog generator](https://github.com/github-changelog-generator/github-changelog-generator) (you may need to install previously Ruby in order to run the tool, you can check the [ruby installation](https://www.ruby-lang.org/en/documentation/installation/) page)

>Note:
When install ruby, be sure that you set into your PATH the ruby bin path, just to avoid errors when try to install the `github-changelog-generator`


- after the installation, we need to set an enviroment variable in order connect to github
```
export CHANGELOG_GITHUB_TOKEN="«your-40-digit-github-token»"
```

## Steps
- Create another branch to work with the prerelease as a normal jira ticket

- In the root of the provider project, run the following command:
```
github_changelog_generator -u mongodb -p terraform-provider-mongodbatlas
```

- in the `CHANGELOG.MD` file, change the `unreleased` title, using the current template, like this:
```
## [Unreleased](https://github.com/mongodb/terraform-provider-mongodbatlas/tree/HEAD) <---REMOVE
```
```
## [v1.0.2-pre.2](https://github.com/mongodb/terraform-provider-mongodbatlas/tree/v1.0.2-pre.2) (2021-10-04)

[Full Changelog](https://github.com/mongodb/terraform-provider-mongodbatlas/compare/v1.0.1...v1.0.2-pre.1)
```

- Commit, push and create the pull request, and wait for the approval