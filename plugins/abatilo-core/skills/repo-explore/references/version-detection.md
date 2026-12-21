# Version Detection Reference

When exploring a repository that is a dependency of the current project, check out the specific version being used. This ensures you're looking at the exact code the project depends on.

## Contents

- [Detection Workflow](#detection-workflow)
- [Dependency Files by Ecosystem](#dependency-files-by-ecosystem)
- [Tag Lookup Strategy](#tag-lookup-strategy)
- [Handling Version Ranges](#handling-version-ranges)
- [Monorepo Considerations](#monorepo-considerations)

## Detection Workflow

1. Identify the package name from the repo (often matches repo name, but not always)
2. Search dependency files in the current working directory
3. Extract the pinned/resolved version
4. Map to a git tag and checkout

## Dependency Files by Ecosystem

Read the lockfile first, because it holds the resolved version. A manifest may
hold only a range.

| Ecosystem | Lockfile | Manifest |
|:----------|:---------|:---------|
| Node.js | `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml` | `package.json` |
| Go | `go.sum` | `go.mod` |
| Python | `poetry.lock`, `Pipfile.lock` | `requirements.txt`, `pyproject.toml`, `Pipfile`, `setup.py`, `setup.cfg` |
| Rust | `Cargo.lock` | `Cargo.toml` |
| Ruby | `Gemfile.lock` | `Gemfile` |
| Java, Kotlin | none | `pom.xml`, `build.gradle`, `build.gradle.kts` |
| .NET | none | `*.csproj`, `Directory.Packages.props`, `packages.config` |
| PHP | `composer.lock` | `composer.json` |
| Elixir | `mix.lock` | `mix.exs` |

A Go pseudo-version such as `v0.0.0-20231215164722-abcdef123456` names commit
`abcdef123456`, not a tag.

## Tag Lookup Strategy

After extracting version `X.Y.Z`, try these git tags in order:

```bash
cd ~/.cache/repo-explore/repos/<owner>/<repo>
git fetch --all --tags

# Try in order:
git checkout v<X.Y.Z>      # Most common: v1.2.3
git checkout <X.Y.Z>        # Without prefix: 1.2.3
git checkout release-<X.Y.Z>
git checkout release/<X.Y.Z>
git checkout <package>-<X.Y.Z>  # Monorepo style
```

List available tags to find the pattern:
```bash
git tag -l | head -20
git tag -l "*<version>*"
```

## Handling Version Ranges

If only a range is specified (e.g., `^1.2.0`, `>=2.0`):
1. Prefer lockfile versions (always exact)
2. If no lockfile, checkout latest matching tag
3. Inform user which version was selected

## Monorepo Considerations

Some repos contain multiple packages. Tags may be prefixed:
- `@scope/package@1.2.3`
- `package-v1.2.3`
- `packages/foo/v1.2.3`

Check the repo's releases page pattern if standard tags don't match.
