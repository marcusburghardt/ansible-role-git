marcusburghardt.git
===================

This Ansible role installs and configures Git on Red Hat Enterprise Linux and
Fedora systems. Settings are customizable through variables defined in
`defaults/main.yml` or overridden in your playbook.

This role will:
- Install Git, GitHub CLI (`gh`), and GitLab CLI (`glab`) as an independent,
  opt-out task;
- Configure user-level Git settings in `~/.gitconfig` via a data-driven variable;
- Customize the PS1 prompt to show the current Git branch and working tree status;
- Deploy supporting scripts for PR review workflows;
- Deploy an opt-in `commit-msg` hook without replacing repository hooks;
- Clone, update, and manage Git repositories with fork/upstream remote tracking;
- Deploy a Git hints reference file to the base working directory.

To install this role:
```
ansible-galaxy role install marcusburghardt.git
```

Requirements
------------

- Python 3
- `community.general` Ansible collection (used by `community.general.ini_file`)

```
ansible-galaxy collection install community.general
```

> **Platform support:** This role currently supports Red Hat Enterprise Linux (EL)
> and Fedora only. There are no Debian/Ubuntu variables defined.

Role Variables
--------------

### Key Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `git_tasks` | List of tasks to run (see [Task Selection](#task-selection)) | All 6 tasks enabled |
| `git_base_dir` | Base directory for all Git repositories | `~/GIT` |
| `git_scripts_dir` | Directory for supporting scripts | `~/bin` |
| `git_username` | Git user name for commits | `'Name Surname'` |
| `git_email` | Git email for commits | `'myemail@mydomain.com'` |
| `git_editor` | Default Git editor | `'vim'` |
| `git_autocrlf` | Line ending conversion setting | `'input'` |
| `git_user_config` | Data-driven list of gitconfig entries (see [Git Configuration](#git-configuration)) | 6 default entries |
| `git_repos` | List of repositories to clone and manage (see [Repository Synchronization](#repository-synchronization)) | 2 disabled examples |
| `git_repos_dirty_action` | How to handle repositories with uncommitted changes to tracked files (`stash`, `skip`, or `fail`) | `stash` |
| `git_repos_auth_hint` | Remediation text printed for authentication failures in the summary | Generic token and SSH guidance |
| `git_repos_summary_max_file_samples` | Changed file paths listed per dirty repository in the summary | `5` |

### Task Selection

The role uses a task dispatcher pattern. Each task can be individually enabled or
disabled via the `git_tasks` variable:

```yaml
git_tasks:
  - { enabled: true, name: 'install_packages' }
  - { enabled: true, name: 'configure_git' }
  - { enabled: true, name: 'configure_ps' }
  - { enabled: true, name: 'add_supporting_scripts' }
  - { enabled: true, name: 'synchronize_repos' }
  - { enabled: true, name: 'configure_git_hooks' }
```

| Task | Purpose |
|------|---------|
| `install_packages` | Install Git, GitHub CLI (`gh`), and GitLab CLI (`glab`); the only task requiring privilege escalation |
| `configure_git` | Apply `~/.gitconfig` settings as the current user |
| `configure_ps` | Customize PS1 prompt to show branch name and status |
| `add_supporting_scripts` | Deploy helper scripts (e.g., `review_pr.py`) to `git_scripts_dir` |
| `synchronize_repos` | Clone/update repositories, configure fork remotes, deploy hints file |
| `configure_git_hooks` | Deploy the commit-msg hook template and install it in managed repositories |

Set `enabled: false` on any task to skip it.

`install_packages` is the only task that uses `become`, so running the role
without it needs no sudo password. A default run installs packages first, before
tasks that invoke the `git` binary. When you override `git_tasks` with an
explicit list, tasks omitted from that list are not applied — including package
installation.

### Git Configuration

The `git_user_config` variable provides data-driven control over `~/.gitconfig`.
Each entry maps to a section, parameter, and value in the config file:

```yaml
git_user_config:
  - { enabled: true, state: 'present', section: 'core', parameter: 'editor', value: 'vim' }
  - { enabled: true, state: 'present', section: 'core', parameter: 'autocrlf', value: 'input' }
  - { enabled: true, state: 'present', section: 'fetch', parameter: 'pruneTags', value: 'true' }
  - { enabled: true, state: 'present', section: 'http', parameter: 'sslVersion', value: 'tlsv1.3' }
  - { enabled: true, state: 'present', section: 'user', parameter: 'name', value: '{{ git_username }}' }
  - { enabled: true, state: 'present', section: 'user', parameter: 'email', value: '{{ git_email }}' }
```

Each entry has the following fields:

| Field | Description |
|-------|-------------|
| `enabled` | Whether to apply this setting (`true`/`false`) |
| `state` | `present` to set the value, `absent` to remove it |
| `section` | The gitconfig section (e.g., `core`, `user`, `http`) |
| `parameter` | The parameter name within the section |
| `value` | The single value to set |
| `values` | List of values to set for an option that may appear multiple times; mutually exclusive with `value` |

To add custom entries, append to the list in your playbook. For example, to
enable GPG signing:

```yaml
git_user_config:
  - { enabled: true, state: 'present', section: 'commit', parameter: 'gpgSign', value: 'true' }
  - { enabled: true, state: 'present', section: 'user', parameter: 'signingKey', value: 'ABCDEF1234567890' }
```

Use `values` for Git options that can occur multiple times, such as credential
helpers. An empty value resets previously configured helpers:

```yaml
git_user_config:
  - { enabled: true, state: 'present', section: 'credential "https://gitlab.com"',
      parameter: 'helper', values: ['', '!/usr/bin/glab auth git-credential'] }
```

### Repository Synchronization

The `git_repos` variable defines repositories to clone, update, and optionally
configure with upstream remotes for fork workflows:

```yaml
git_repos:
  - { enabled: true, name: 'MyFork->Upstream',
      repo: 'https://github.com/myuser/project.git',
      dest: 'Project/repository',
      remote: 'https://github.com/upstream-org/project.git',
      remote_name: 'upstream' }

  - { enabled: true, name: 'DirectClone',
      repo: 'https://github.com/someorg/tool.git',
      dest: 'Tools/tool',
      remote: false,
      remote_name: 'upstream' }
```

Each entry has the following fields:

| Field | Description |
|-------|-------------|
| `enabled` | Whether to process this repository (`true`/`false`) |
| `name` | Descriptive label for the repository |
| `repo` | Git URL to clone from (your fork or the main repo) |
| `dest` | Destination path relative to `git_base_dir` |
| `remote` | URL for the upstream remote, or `false` to skip remote setup |
| `remote_name` | Name for the upstream remote (typically `upstream`) |

Repositories are cloned into `git_base_dir/<dest>`. When `remote` is set to a URL,
the role configures an additional remote so you can fetch upstream changes with
`git fetch upstream`. The remote is corrected if the URL drifts, and a repeated
run reports no change.

#### Update behavior

Each run prints one line per repository. Repositories with uncommitted changes
to tracked files follow `git_repos_dirty_action`:

| Value | Behavior |
|-------|----------|
| `stash` (default) | Stash the changes, update the repository, then reapply them |
| `skip` | Leave the repository untouched and report it as skipped |
| `fail` | Report the repository as needing attention without touching it |

Repositories checked out on a local branch that has no `origin/<branch>`
reference (for example a review branch created by `review_pr.py`) are left
untouched and reported as skipped. Untracked files do not make a worktree dirty
for this decision. Changes that Git cannot stash, such as uncommitted content
inside a submodule, also leave the repository untouched and are reported under
`dirty` with an explanation.

If reapplying a stash conflicts with the updated tree, the role keeps the stash
entry instead of dropping it and reports the conflict. Recover with:

```
git -C <repository> stash list    # find the "ansible-role-git pre-sync" entry
git -C <repository> status        # resolve the conflicted files
git -C <repository> stash pop     # reapply once the conflict is resolved
```

#### Summary output

The task ends with one grouped summary instead of one error block per
repository:

```
Repository sync: 43 enabled | 40 updated | 1 up to date | 0 skipped | 2 need attention

Needs attention:
[auth] 2 repositories
  - gemara-dev (ProdSec/internal/gemara-dev)
    remote: https://***@gitlab.example.com/team/gemara-dev.git
    fatal: unable to access '...': The requested URL returned error: 403
    fix: <remediation from git_repos_auth_hint>
```

Results are bucketed as `updated`, `up to date`, `skipped`, and
`need attention`. Problems are grouped as `auth`, `network`, `dirty`, `branch`,
`stash-conflict`, or `other`, and each group prints one remediation hint.
Credentials embedded in repository URLs are redacted. The role never fails the
play when a repository cannot be synchronized; the summary is the reporting
surface, so a run that completes with problems still exits successfully.

The task also deploys a `GIT_HINTS.md` reference file to `git_base_dir` with
tips on authentication, branching, rebasing, and troubleshooting.

### Supporting Scripts

When `add_supporting_scripts` is enabled, the role deploys helper scripts to
`git_scripts_dir` (default: `~/bin`).

**`review_pr.py`** -- Creates a local branch from an upstream PR (GitHub) or MR
(GitLab) for code review. The script auto-detects the forge type from the remote
URL:

```
review_pr.py <pr_number> [--remote upstream] [--main-branch main] [--no-checkout] [--forge {github,gitlab}]
```

| Argument | Description | Default |
|----------|-------------|---------|
| `pr_number` | PR/MR number to fetch (positional, required) | -- |
| `--remote` | Remote name linked to the upstream repository | `upstream` |
| `--main-branch` | Main branch name in the upstream repository | `main` |
| `--no-checkout` | Do not checkout the review branch after fetching | -- |
| `--forge` | Force forge type (`github` or `gitlab`) instead of auto-detecting | auto-detect |

The script creates a branch named `REVIEW_PR_<number>` (GitHub) or
`REVIEW_MR_<number>` (GitLab) and checks it out. If the PR/MR was already
fetched, it updates the branch via rebase.

**`commit_lint.py`** -- Validates a Conventional Commit message, including
subject/body length and required trailers:

```bash
commit_lint.py --file .git/COMMIT_EDITMSG [--require-assisted-by | --require-assisted-by-when-ai]
```

`--require-assisted-by-when-ai` requires the `Assisted-by` trailer only when the
Git environment contains an AI-agent marker such as `AI_AGENT`, `OPENCODE`,
`OPENCODE_SESSION_ID`, `CLAUDECODE`, `CLAUDE_CODE_ENTRYPOINT`, `CURSOR_AGENT`, or
`CURSOR_TRACE_ID`. Detection is best-effort and is not a security boundary.

### Git Commit Hooks

The `configure_git_hooks` task deploys a `commit-msg` hook template and can
install it in new and existing repositories. It **never sets
`core.hooksPath`**, so `pre-commit`, Husky, and existing repository hooks keep
working.

| Variable | Default | Purpose |
|----------|---------|---------|
| `git_hooks_enabled` | `false` | Enable hook installation |
| `git_hooks_install_template` | `true` | Set `init.templateDir` for new repositories |
| `git_hooks_install_existing` | `false` | Install into enabled `git_repos` and `git_hooks_extra_repos` |
| `git_hooks_require_signed_off_by` | `true` | Require the `Signed-off-by` trailer |
| `git_hooks_require_assisted_by` | `auto` | Require `Assisted-by`: `auto` (AI agents only), `true`, or `false` |
| `git_hooks_on_conflict` | `skip` | Leave an existing hook or template setting unchanged (`skip` or `fail`) |
| `git_hooks_dir` | `~/.config/git` | Base directory for the template |
| `git_hooks_template_dir` | `{{ git_hooks_dir }}/template` | Git template directory |
| `git_hooks_extra_repos` | `[]` | Additional repository paths to process |
| `git_hooks_max_subject_length` | `72` | Maximum subject length |
| `git_hooks_max_body_length` | `72` | Maximum body prose line length |

When `git_hooks_install_existing` is enabled, the task installs the hook only if
the repository exists, has no effective `core.hooksPath`, and has no unmanaged
`commit-msg` hook. Existing hooks are never overwritten. Use
`git_hooks_on_conflict: fail` to stop the play instead of skipping.

Dependencies
------------

None.

Example Playbook
----------------

**Minimal -- Git config and prompt only:**

```yaml
---
- hosts: linux
  vars:
    git_username: 'Jane Doe'
    git_email: 'jane@example.com'
    git_tasks:
      - { enabled: false, name: 'install_packages' }
      - { enabled: true, name: 'configure_git' }
      - { enabled: true, name: 'configure_ps' }
      - { enabled: false, name: 'add_supporting_scripts' }
      - { enabled: false, name: 'synchronize_repos' }
  roles:
    - marcusburghardt.git
```

**Full setup with repository synchronization:**

```yaml
---
- hosts: linux
  vars:
    git_username: 'Jane Doe'
    git_email: 'jane@example.com'
    git_base_dir: "{{ ansible_facts['user_dir'] }}/Projects"
    git_repos:
      - { enabled: true, name: 'MyFork->Upstream',
          repo: 'https://github.com/janedoe/cool-project.git',
          dest: 'CoolProject/cool-project',
          remote: 'https://github.com/cool-org/cool-project.git',
          remote_name: 'upstream' }
      - { enabled: true, name: 'TeamRepo',
          repo: 'https://github.com/my-team/shared-tools.git',
          dest: 'Team/shared-tools',
          remote: false,
          remote_name: 'upstream' }
    git_tasks:
      - { enabled: true, name: 'install_packages' }
      - { enabled: true, name: 'configure_git' }
      - { enabled: true, name: 'configure_ps' }
      - { enabled: true, name: 'add_supporting_scripts' }
      - { enabled: true, name: 'synchronize_repos' }
      - { enabled: true, name: 'configure_git_hooks' }
  roles:
    - marcusburghardt.git
```

**Custom gitconfig entries (GPG signing, pull rebase):**

```yaml
---
- hosts: linux
  vars:
    git_username: 'Jane Doe'
    git_email: 'jane@example.com'
    git_user_config:
      - { enabled: true, state: 'present', section: 'core', parameter: 'editor', value: 'vim' }
      - { enabled: true, state: 'present', section: 'core', parameter: 'autocrlf', value: 'input' }
      - { enabled: true, state: 'present', section: 'fetch', parameter: 'pruneTags', value: 'true' }
      - { enabled: true, state: 'present', section: 'http', parameter: 'sslVersion', value: 'tlsv1.3' }
      - { enabled: true, state: 'present', section: 'user', parameter: 'name', value: '{{ git_username }}' }
      - { enabled: true, state: 'present', section: 'user', parameter: 'email', value: '{{ git_email }}' }
      - { enabled: true, state: 'present', section: 'commit', parameter: 'gpgSign', value: 'true' }
      - { enabled: true, state: 'present', section: 'pull', parameter: 'rebase', value: 'true' }
    git_tasks:
      - { enabled: false, name: 'install_packages' }
      - { enabled: true, name: 'configure_git' }
      - { enabled: false, name: 'configure_ps' }
      - { enabled: false, name: 'add_supporting_scripts' }
      - { enabled: false, name: 'synchronize_repos' }
  roles:
    - marcusburghardt.git
```

**Selective tasks -- only synchronize repositories:**

```yaml
---
- hosts: linux
  vars:
    git_base_dir: "{{ ansible_facts['user_dir'] }}/GIT"
    git_repos:
      - { enabled: true, name: 'Ansible-Role-Git',
          repo: 'https://github.com/marcusburghardt/ansible-role-git.git',
          dest: 'AnsibleRoles/ansible-role-git',
          remote: false,
          remote_name: 'upstream' }
    git_tasks:
      - { enabled: false, name: 'install_packages' }
      - { enabled: false, name: 'configure_git' }
      - { enabled: false, name: 'configure_ps' }
      - { enabled: false, name: 'add_supporting_scripts' }
      - { enabled: true, name: 'synchronize_repos' }
  roles:
    - marcusburghardt.git
```

Commit Standards
----------------

This project follows the [Conventional Commits](https://www.conventionalcommits.org/)
specification. All commits to `main` must use the format:

```
<type>[optional scope]: <description>
```

Common types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`.

Release Process
---------------

This project uses [release-please](https://github.com/googleapis/release-please)
for automated versioning and changelog generation. Commits to `main` must follow
the [Conventional Commits](https://www.conventionalcommits.org/) specification.

When a release PR is merged, a GitHub Release is created automatically and the
role is published to Ansible Galaxy in the same workflow run. The separate
`ci_galaxy_publish.yml` workflow remains as a fallback for manually published or
re-published releases.

**Note:** The `GALAXY_API_KEY` repository secret must be configured for Galaxy
publishing to work.

License
-------

Apache-2.0

Author Information
------------------

Marcus Burghardt
- [https://buymeacoffee.com/marcusburghardt](https://buymeacoffee.com/marcusburghardt)
- [https://github.com/marcusburghardt](https://github.com/marcusburghardt)
- [https://www.linkedin.com/in/marcusburghardt](https://www.linkedin.com/in/marcusburghardt)
