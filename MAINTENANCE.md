# Maintenance

These conventions apply to every Computer MCP repository.
[VERSIONING.md](VERSIONING.md) owns shared version, tag, release-record and
dependency rules. Each repository owns its version sources, release procedure
and written exceptions.

## Branches and changes

- The default branch is `master`.
- Changes land through pull requests with passing checks and are squash merged.
  Merged branches are deleted automatically.
- Maintainer commits use the owner's name `showxu` and noreply email
  `10173746+showxu@users.noreply.github.com`, and are SSH-signed as described
  under [Signing](#signing). Commits that GitHub makes, such as squash merges
  and the Computer MCP Updater App's proposals, are signed by GitHub.
  Dependabot may author changes.
- Pull request titles and commit subjects follow Conventional Commits:
  `type(scope)!: subject`, with optional scope and `!`. Types are `build`,
  `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`
  and `test`.
- Commits and pull requests carry no tool or agent attribution, including AI
  attribution trailers and generated-by lines. For shared work, real human
  co-authors may be credited.
- Committed content contains no paths from a maintainer's machine and
  no references into local `.agent/` task state. Resolve all conflict markers
  before committing.
- The [source policy](https://github.com/computer-mcp/github-workflows#source-policy)
  checks pull request titles, added content and added or modified paths. It
  also checks pull request bodies and commit messages for attribution and other
  prohibited content. Bare AI product names are restricted in pull request
  titles, commit subjects and source code. Documentation can name products
  when describing integrations. The organization requires default-branch
  commits to be verified and committed by GitHub or the owner.
- Each public repository has an active `default branch` ruleset that blocks
  deletion and force pushes and accepts only squash-merged pull requests with
  passing required checks. Its bypass actor is `OrganizationAdmin` with
  `always` mode. The ruleset omits `required_signatures` and `merge_queue`.
- The Computer MCP Updater GitHub App proposes updates to the website and
  Homebrew tap through pull requests. Its installation token has GitHub
  create and sign proposal commits through the API and open pull requests
  that run the repositories' checks.

## Signing

Configure signing in each repository checkout with the owner's registered SSH
signing key; do not change global Git configuration:

```sh
git config user.name showxu
git config user.email 10173746+showxu@users.noreply.github.com
git config gpg.format ssh
git config user.signingkey ~/.ssh/signing_key.pub
git config commit.gpgsign true
git config tag.gpgsign true
git config gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
```

Replace the key and allowed-signers paths with the local signing
configuration. The allowed-signers file holds the signer's email followed by
the SSH public key, which is registered as a signing key on GitHub. Verify
commits with `git verify-commit HEAD`.

## Licenses

- The App and the website use the Functional Source License 1.1
  with the Apache 2.0 future license (FSL-1.1-ALv2). Their `LICENSE` files are
  identical, and each release becomes available under Apache-2.0 two years
  after publication.
- The Homebrew tap uses Apache-2.0. This repository has no license of its own.
- A license change applies from the next release; published releases keep the
  license they shipped with. Bundled third-party material keeps its own
  license, listed in the repository's `THIRD_PARTY_NOTICES.md`.

## GitHub settings

The [organization check](https://github.com/computer-mcp/github-workflows#organization-check)
compares the organization's live settings with this section and the rulesets
above, and lists every difference; it also compares `profile/catalog.json`
with the public repositories and their About sentences. Run it with an
organization owner's `gh` login after changing a repository setting, an App or
an Actions credential, and update this section in the same change.

- Every repository allows only squash merges and deletes merged branches. Its
  workflows, like the organization default, get a read-only token that cannot
  approve pull requests.
- Each public repository's `default branch` ruleset requires at least one
  check. Each repository's CI owns which checks are required.
- The `computer-mcp` repository has an active `Immutable release tags`
  ruleset for `refs/tags/v*` that blocks updates, deletions and force pushes.
  It has no bypass actors.
- Only these GitHub Apps are installed. Each has exactly the listed
  permissions, is installed only on the listed repositories and subscribes to
  no events.

| App | Permissions | Installed on | Credentials | Stored in |
| --- | --- | --- | --- | --- |
| `computer-mcp-updater` | `contents: write`, `pull_requests: write` | `computer-mcp.github.io`, `homebrew-tap` | `AUTOMATION_APP` | `computer-mcp.github.io`, `homebrew-tap` |

- A repository that uses an App keeps the App's client ID in the
  `<credentials>_CLIENT_ID` variable and its private key in the
  `<credentials>_PRIVATE_KEY` secret. No repository and not the organization
  holds any other Actions secret or variable.

## Repository layout

- The root `README.md` is the entry point. `Documentation/Architecture/` holds
  current design truth, `Documentation/Reference/` operating detail and
  `Documentation/Decisions/` accepted rationale.
- Repository-specific automation lives in lowercase `scripts/`, created only
  when needed. Executable scripts use kebab-case names with an extension;
  imported Python modules use snake_case. Reusable workflows and the checks
  more than one repository needs live in
  [computer-mcp/github-workflows](https://github.com/computer-mcp/github-workflows),
  which repositories pin by full commit SHA; this repository holds only rules,
  data, documents and thin callers.
- GitHub presentation assets live in `.github/assets/`: `logo/` with
  `logo-light.png` and `logo-dark.png`, `social-preview/social-preview.png`,
  and `terminal/` or `screenshots/` where the product has them.
- `AGENTS.md` is generated by `agents` from the repository's instruction
  units in `.agent/instructions/`. Commit the units, `.agent/agents.yaml`,
  `.agent/agents.resolved` and the generated files together. The rest of
  `.agent/` stays local and untracked.

## Community files

GitHub applies this repository's community files to every repository that has
no version of its own:

- `CODE_OF_CONDUCT.md`, `SUPPORT.md`, `GOVERNANCE.md`, the issue templates and
  the pull request template live only here.
- `CONTRIBUTING.md` and `SECURITY.md` here are fallbacks. A repository keeps a
  short `CONTRIBUTING.md` with its own build and verification commands and its
  contribution terms, and its own `SECURITY.md` only when its security scope
  differs.
- A repository's own `.github/ISSUE_TEMPLATE/` replaces these templates
  entirely, so repository-specific fields belong in the shared templates.
- `LICENSE`, `.github/CODEOWNERS`, `.github/dependabot.yml` and workflows are
  not inherited; each repository carries its own.
