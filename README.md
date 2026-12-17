# Shared community defaults

Reusable contribution, security, support, issue and pull request guidance for repositories owned by jasrasr. Individual repositories may override defaults. No private configuration belongs here.

## Reusable GitHub Actions

The [validation workflow](.github/workflows/validate.yml) is opt-in. Copy the first example to `.github/workflows/validate.yml` in a project. Each job checks the caller's checkout on Ubuntu 24.04 with read access. All four jobs default to enabled. Set individual inputs to false to skip them. Replace `main` with a reviewed full commit SHA to freeze behavior.

```yaml
name: Validate
on: [push, pull_request]
permissions:
  contents: read
jobs:
  checks:
    uses: jasrasr/.github/.github/workflows/validate.yml@main
    with:
      powershell: true
      php: true
      markdown: true
      links: true
      external_links: false
```

- PowerShell 7 parses tracked PS1, PSM1 and PSD1 files without running code or requiring project modules.
- PHP uses the runner's CLI with `php -n -l` on tracked PHP and PHTML files. Use a project-specific job for compatibility across PHP versions.
- markdownlint 0.42.2 checks heading structure, emphasis spacing, empty links, missing image descriptions and fragment targets in tracked Markdown files.
- Lychee 0.24.2 checks local links in documentation and HTML. Enable `external_links` only on trusted public content, preferably in a separate scheduled run. External requests can disclose URLs and fail on rate limits or authentication. Review the caller's lychee.toml first.
- Dependency directories named vendor and node_modules are excluded. A missing language is fine. The checks complement project tests.

## Draft releases

The [release workflow](.github/workflows/release.yml) is opt-in. For projects distributed as standard source archives, copy this to `.github/workflows/release.yml`. Use only on trusted tags. Keep existing WordPress ZIP builders and other custom publishers separate.

```yaml
name: Release
on:
  push:
    tags: ['v*.*.*']
permissions:
  contents: write
jobs:
  release:
    uses: jasrasr/.github/.github/workflows/release.yml@main
```

Push a new stable tag such as `v1.2.3` after validation. The workflow verifies the tag, skips existing releases and drafts generated notes using the caller's GitHub token. Review the draft and add any assets before publishing manually. Prerelease suffixes are rejected. No deployment or tag creation is included.

To roll back, restore the previous workflow reference or remove the caller file. Review any pending drafts separately. Changing the shared files affects callers following main on their next run.
