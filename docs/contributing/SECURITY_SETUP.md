# Repository Security Setup Guide

This guide documents the branch protection rules and security settings required for the dppvalidator open-source repository.

## 1. Branch Protection Rules

### Main and Develop Branches (`main`, `develop`)

Every change reaches these branches through a pull request, and a maintainer merges it. The rules are repository
and organization rulesets (**Settings → Rules → Rulesets**), plus one branch protection rule for the merge list
(**Settings → Branches**).

| Setting                                          | Value                                                          |
| ------------------------------------------------ | -------------------------------------------------------------- |
| Branches                                         | `main` and `develop`                                           |
| **Require a pull request before merging**        | ✅ Enabled, also for maintainers                               |
| → Require approvals                              | ❌ Not required, because only maintainers can merge            |
| → Require review from Code Owners                | ❌ Disabled; code owners are still asked for a review          |
| **Require status checks to pass before merging** | ✅ Enabled                                                     |
| → Status checks                                  | `lint` and every `test (<system>, <Python version>)` job       |
| → Require branches to be up to date              | ❌ Disabled                                                    |
| **Restrict who can push to matching branches**   | ✅ Enabled: maintainers only, which also decides who can merge |
| **Bypass**                                       | Organization owners, on a pull request only                    |
| **Allow force pushes**                           | ❌ Disabled                                                    |
| **Allow deletions**                              | ❌ Disabled                                                    |

When a Python version or an operating system is added to or removed from the test matrix, update the list of
required checks too. A check that no longer runs would block every merge.

### Release Branches (`release/*`)

| Setting                                   | Value               |
| ----------------------------------------- | ------------------- |
| Branch name pattern                       | `release/*`         |
| **Require a pull request before merging** | ✅ Enabled          |
| → Require review from Code Owners         | ✅ **Enabled**      |
| **Require status checks to pass**         | ✅ Enabled          |
| **Restrict who can push**                 | ✅ Code Owners only |
| **Allow force pushes**                    | ❌ Disabled         |
| **Allow deletions**                       | ❌ Disabled         |

______________________________________________________________________

## 2. Tag Protection Rules

Navigate to: **Settings → Tags → Protected tags**

| Pattern | Who can create                 |
| ------- | ------------------------------ |
| `v*`    | Code Owners / Maintainers only |

This ensures only authorized users can create version tags that trigger PyPI releases.

______________________________________________________________________

## 3. Environment Protection (PyPI Publishing)

Your `release.yml` already uses GitHub Environments. Configure protection:

### TestPyPI Environment

Navigate to: **Settings → Environments → testpypi**

| Setting                 | Value                                  |
| ----------------------- | -------------------------------------- |
| **Required reviewers**  | ✅ Add Code Owners                     |
| **Wait timer**          | Optional (0-30 minutes)                |
| **Deployment branches** | Selected branches: `main`, `release/*` |

### PyPI Environment (Production)

Navigate to: **Settings → Environments → pypi**

| Setting                 | Value                          |
| ----------------------- | ------------------------------ |
| **Required reviewers**  | ✅ Add Code Owners (mandatory) |
| **Wait timer**          | ✅ 5-10 minutes recommended    |
| **Deployment branches** | Selected branches: `main` only |

______________________________________________________________________

## 4. Repository Settings

Navigate to: **Settings → General**

### Pull Requests

- ✅ **Allow squash merging** (recommended for clean history)
- ❌ Disable merge commits (optional)
- ❌ Disable rebase merging (optional)
- ✅ **Always suggest updating pull request branches**
- ✅ **Automatically delete head branches**

### Pushes

- ✅ **Limit how many branches and tags can be updated in a single push**: 5

______________________________________________________________________

## 5. Actions Permissions

Navigate to: **Settings → Actions → General**

| Setting                                          | Value                                        |
| ------------------------------------------------ | -------------------------------------------- |
| **Actions permissions**                          | Allow all actions and reusable workflows     |
| **Fork pull request workflows**                  | Require approval for first-time contributors |
| **Workflow permissions**                         | Read repository contents only                |
| → Allow GitHub Actions to create and approve PRs | ❌ Disabled                                  |

______________________________________________________________________

## 6. Code Security

Navigate to: **Settings → Code security and analysis**

| Feature                             | Status     |
| ----------------------------------- | ---------- |
| **Dependency graph**                | ✅ Enabled |
| **Dependabot alerts**               | ✅ Enabled |
| **Dependabot security updates**     | ✅ Enabled |
| **Secret scanning**                 | ✅ Enabled |
| **Secret scanning push protection** | ✅ Enabled |

______________________________________________________________________

## 7. CODEOWNERS File

The `.github/CODEOWNERS` file defines who is asked to review PRs:

```text
# Default owners for everything
*                           @matbmeijer

# Critical paths
/src/                       @matbmeijer
/.github/                   @matbmeijer
/pyproject.toml             @matbmeijer
```

The file only works in `.github/CODEOWNERS`, `CODEOWNERS`, or `docs/CODEOWNERS`.

______________________________________________________________________

## 8. Quick Setup Checklist

```
□ Push CODEOWNERS file to repository
□ Configure the rules for main and develop
□ Configure release/* branch protection
□ Add tag protection for v* tags
□ Create and configure 'testpypi' environment
□ Create and configure 'pypi' environment with required reviewers
□ Enable Dependabot alerts and security updates
□ Enable secret scanning
□ Review Actions permissions
```

______________________________________________________________________

## 9. Trusted Publishers (PyPI)

For additional security, configure PyPI Trusted Publishers:

1. Go to https://pypi.org/manage/account/publishing/
1. Add a new pending publisher:
   - **PyPI project name**: `dppvalidator`
   - **Owner**: `artiso-ai` (your GitHub org/user)
   - **Repository**: `dppvalidator`
   - **Workflow name**: `release.yml`
   - **Environment**: `pypi`

This eliminates the need for API tokens and ties publishing directly to your GitHub repository.

______________________________________________________________________

## Summary of Protection Layers

| Layer                 | Protection                                     |
| --------------------- | ---------------------------------------------- |
| **Code Changes**      | PRs and checks required, maintainers merge     |
| **Branch Tampering**  | No direct push, no force push, no deletion     |
| **Release Tags**      | Only Code Owners can create `v*` tags          |
| **TestPyPI**          | Environment protection with reviewer           |
| **PyPI (Production)** | Environment protection + wait timer + reviewer |
| **Secrets**           | Secret scanning + push protection              |
| **Dependencies**      | Dependabot alerts and security updates         |
