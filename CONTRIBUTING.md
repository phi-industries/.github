# Contribution Guide

Hi there 👋 It is an honor for us that you are interested in contributing to our projects. This is a general contribution guide for [our projects.](https://github.com/orgs/phi-industries/repositories)

Before submitting your contribution, please make sure to take a moment and read through the following guide:

## 🤖 Using AI

You are welcomed to use AI tools to help you coding. However, there are 2 important rules that you have to follow:

### 1. Never let an LLM speak for you

Use your own words when writing comments, issues, or PR description. Grammar and spelling do not matter. AI-generated summaries tend to be long-winded, dense, and often inaccurate. The goal is not to sound impressive, but to communicate clearly.

### 2. Never let an LLM think for you

Please feel free to use AI to review code, tests, or point you in the right direction. But always understand what it's written before contributing it. Take personal responsibility for your contributions. Don't say "ChatGPT says..." – tell us what you think.

PRs that we consider fully vibe-coded may be closed immediately without further explanation.

For more context, see [Using AI in open source](https://roe.dev/blog/using-ai-in-open-source).

## 👨‍💻 Repository setup

We use [Vite+](https://viteplus.dev/) for all our projects. It automatically manages Node.js versions and package managers for you.

We will use `Vite+`'s commands in the following code snippets. If you are not using it, here is the conversion: `vp i = pnpm i`, `vpr = pnpm run`.

To set the repository up:

| Step                                           | Command |
| ---------------------------------------------- | ------- |
| 1. Install [Vite+](https://viteplus.dev/)      | -       |
| 2. Install dependencies under the project root | `vp i`  |

## 💡 Commands

### `vpr dev`

Start the development environment

If it's a Node.js package, it will start the build process in watch mode. If it's a frontend project, it usually starts the dev server. You can then develop and see the changes in real time.

### `vpr build`

Build the project for production. The result is usually under `dist/`.

### `vpr lint`

We use [Oxlint](https://oxc.rs) to check our code. You can also run `vpr lint:fix` to lint the code.

### `vpr test`

Run the tests

### `vpr`

For more, you can run bare `vpr`, which will prompt a list of all available scripts.

## 🙌 Sending Pull Request

### Discuss First

Before you start to work on a feature pull request, it's always better to open a feature request issue first to discuss with the maintainers whether the feature is desired and the design of those features. This would help save time for both the maintainers and the contributors and help features to be shipped faster.

For typo fixes, it's recommended to batch multiple typo fixes into one pull request to maintain a cleaner commit history.

### Commit Convention

We use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages, which allows the changelog to be auto-generated based on the commits. Please read the guide through if you aren't familiar with it already.

Only `fix:` and `feat:` will be presented in the changelog.

Note that `fix:` and `feat:` are for actual code changes (that might affect logic). For typo or document changes, use `docs:` or `chore:` instead: `fix: typo -> docs: fix typo`

### Before Submitting

Before you submit a pull request, make sure to complete the following steps:

- Run `vpr lint:fix` to fix any linting issues
- Run `vpr test` to ensure all tests pass
- For packages, verify the build succeeds with `vpr build`

### Pull Request

When sending a pull request, make sure your PR's title also follows the [Conventional Commits](https://www.conventionalcommits.org/).

If your PR fixes or resolves an existing issue, please add the following line in your PR description (replace `123` with a real issue number):

```markdown
fix #123
```

This will let GitHub know the issues are linked, and automatically close them once the PR gets merged. Learn more at the [guide](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword).

It's ok to have multiple commits in a single PR, you don't need to rebase or force push for your changes as we will use `Squash and Merge` to squash the commits into one commit when merging.

## 🧑‍🔧 Maintenance

This section is for maintainers with write access, or if you want to maintain your own forks.

### Update Dependencies

Keeping dependencies up-to-date is one of the important aspects to keep projects alive and getting the latest bug fixes on time. We recommend updating dependencies in weekly or bi-weekly intervals.

We use [taze](https://github.com/antfu-collective/taze) to update the dependencies manually most of the time. With taze, you can run `taze major -Ir` to check and select the versions to update interactively. `-I` stands for `--interactive`, `-r` stands for `--recursive for` monorepo.

After bumping, we install them, run build and test to verify nothing breaks before pushing to main.
