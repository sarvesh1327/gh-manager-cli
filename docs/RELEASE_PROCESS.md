# Release Process Documentation

## Overview

gh-manager-cli uses a fully automated release pipeline that creates releases based on semantic commit messages. The entire release process is handled by a single, optimized GitHub Actions workflow.

## Release Workflow

### Single Workflow Architecture

We use a **single optimized workflow** (`.github/workflows/release.yml`) that:
1. Analyzes commits to determine if a release is needed
2. Only builds binaries if a release will be created
3. Handles all release tasks in one pipeline
4. Produces zero skipped workflow runs

### How It Works

```
Push to main branch
       ↓
Check commit messages
       ↓
Semantic commit found? (feat/fix/perf/etc)
       ↓ Yes              ↓ No
Build binaries       Exit (no work done)
       ↓
Run semantic-release
       ↓
Create release, tag, changelog
Publish to NPM
Update Homebrew
```

## Triggering a Release

Releases are triggered automatically when semantic commits are pushed to the main branch.

### Via Pull Request (Recommended)

```bash
# Create feature branch
git checkout -b feature/my-feature

# Make changes and commit with semantic message
git commit -m "feat: add new feature"

# Push and create PR
git push origin feature/my-feature
# Create PR on GitHub

# When merged, release is automatic
```

### Via Direct Commit

```bash
# For quick fixes directly on main
git add .
git commit -m "fix: resolve critical bug"
git push

# Release triggers automatically
```

## Semantic Commit Format

Use these prefixes to control versioning:

| Prefix | Version Bump | Description | Example |
|--------|-------------|-------------|---------|
| `feat:` | Minor (1.x.0) | New feature | `feat: add dark mode` |
| `fix:` | Patch (1.0.x) | Bug fix | `fix: resolve crash on startup` |
| `perf:` | Patch (1.0.x) | Performance improvement | `perf: optimize search algorithm` |
| `refactor:` | Patch (1.0.x) | Code refactoring | `refactor: simplify auth logic` |
| `revert:` | Patch (1.0.x) | Revert previous commit | `revert: remove broken feature` |
| `feat!:` | Major (x.0.0) | Breaking change | `feat!: redesign API` |
| `BREAKING CHANGE:` | Major (x.0.0) | In commit body | See below |

### Breaking Changes

Two ways to indicate breaking changes:

1. **Exclamation mark**: `feat!: completely new API`
2. **Footer notation**:
   ```
   feat: update authentication

   BREAKING CHANGE: removed support for API v1
   ```

### Non-Release Commits

These prefixes do NOT trigger releases:
- `chore:` - Maintenance tasks
- `docs:` - Documentation only
- `style:` - Code style changes
- `test:` - Test additions/changes
- `ci:` - CI configuration changes
- `build:` - Build system changes

## What Gets Released

Each release includes:

1. **Version Bump**: Automatic based on commit types
2. **Git Tag**: `v1.x.x` format
3. **Changelog**: Generated from commit messages
4. **GitHub Release**: With release notes and binaries
5. **NPM Package**: Published to registry
6. **Binaries**: Linux, macOS, Windows executables
7. **Homebrew Formula**: Auto-updated in homebrew-tap

## Release Pipeline Details

### Job 1: Check Release
- Analyzes commits since last tag
- Determines if release is needed
- Skips if current commit is `chore(release):`
- Outputs decision to next jobs

### Job 2: Build Binaries
- Only runs if release is needed
- Builds for Linux, macOS, Windows
- Creates executable binaries with pkg
- Uploads artifacts for release job

### Job 3: Create Release
- Runs semantic-release
- Updates version in package.json
- Generates CHANGELOG.md
- Creates git commit and tag
- Publishes to NPM
- Creates GitHub release with binaries
- Updates Homebrew formula

## Configuration

### semantic-release Configuration

Located in `package.json`:

```json
{
  "release": {
    "branches": ["main"],
    "plugins": [
      "@semantic-release/commit-analyzer",
      "@semantic-release/release-notes-generator",
      "@semantic-release/changelog",
      "@semantic-release/npm",
      ["@semantic-release/git", {
        "assets": ["CHANGELOG.md", "package.json"],
        "message": "chore(release): ${nextRelease.version}\n\n${nextRelease.notes}"
      }],
      ["@semantic-release/github", {
        "assets": [
          {"path": "binaries/*/gh-manager-cli-*", "label": "Binary executables"}
        ]
      }]
    ]
  }
}
```

### Required Secrets

Configure these in GitHub repository settings:

- `NPM_TOKEN`: NPM authentication token for publishing
- `GH_TOKEN`: GitHub PAT for Homebrew tap updates (optional)

## Manual Release

If needed, you can trigger a release manually:

```bash
# Via GitHub UI
Go to Actions → Release Pipeline → Run workflow

# Or force a release commit
git commit --allow-empty -m "feat: trigger release"
git push
```

## Monitoring Releases

### GitHub Actions
- Check: https://github.com/wiiiimm/gh-manager-cli/actions
- Look for "Release Pipeline" workflow
- Green checkmark = successful release
- No skipped runs with optimized workflow

### Version Verification
```bash
# Check NPM
npm view gh-manager-cli version

# Check GitHub releases
gh release list --repo wiiiimm/gh-manager-cli

# Check Homebrew
brew info gh-manager-cli
```

## Troubleshooting

### Release Not Triggering
- Ensure commit message follows semantic format
- Check if commits exist since last tag
- Verify you're pushing to main branch

### Build Failures
- Check Node.js version (requires v20)
- Verify pnpm installation
- Check dependency installations

### NPM Publish Failures
- Verify NPM_TOKEN is set correctly
- Check if version already exists on NPM
- Ensure package.json is valid

### Homebrew Update Failures
- GH_TOKEN must have write access to homebrew-tap
- Formula file must exist in tap repository
- SHA256 calculation must succeed

## Best Practices

1. **Always use semantic commits** for changes that should be released
2. **Group related changes** in a single PR when possible
3. **Write clear commit messages** - they become changelog entries
4. **Test locally** before pushing to main
5. **Don't manually edit** version in package.json
6. **Let automation handle** all versioning and releasing

## Why Single Workflow?

We use a single optimized workflow because:

1. **No race conditions**: Single execution path
2. **Clean Actions history**: Zero skipped runs
3. **Efficient**: Only builds when releasing
4. **Simple maintenance**: One file to manage
5. **Predictable**: Clear cause and effect
6. **Fast feedback**: Know immediately what will happen

## Removed Workflows

These workflows were removed as redundant:
- `automated-release.yml` - Replaced by optimized `release.yml`
- `release-on-version-change.yml` - Was redundant, never did useful work

The new single workflow handles everything more efficiently.