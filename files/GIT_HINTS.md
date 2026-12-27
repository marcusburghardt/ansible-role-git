# Authentication

## GitHub

Use `gh` to authenticate without manually managing a separate token file:

```bash
gh auth login --hostname github.com --web
gh auth status --hostname github.com
```

Complete the browser authentication and any required MFA. The credential can persist
beyond the current shell session. GitHub CLI normally uses the system credential
store, but can fall back to a plaintext configuration file when secure storage is
unavailable. SSH is another option for Git operations.

`GH_TOKEN` or `GITHUB_TOKEN`, when set, can override the stored GitHub.com credential.
An expired environment token can therefore cause failures even after a successful login.

### Pass a token to a local script without a token file

For scripts that accept a token-file path, Bash can supply a token through a file
descriptor instead. Set the script's token-file option to `/dev/fd/3` and supply
descriptor 3 using process substitution. For example, a hypothetical script with
a `--token-file` option could be invoked as follows:

```bash
python3 example.py --token-file /dev/fd/3 \
  3< <(gh auth token --hostname github.com)
```

Replace `example.py` and its option with your script's actual interface.

Supply the redirection on every invocation that needs GitHub access. No separate
token file is created, and the token value is not included in the command line or
shell history. Do not print the token, enable shell tracing (`set -x`), or include
credentials in debug logs. If `gh auth token` fails, stop and fix authentication
before retrying; Bash does not propagate a process substitution's failure as the
Python command's exit status.

`gh auth token` returns the existing credential; it does not mint an independently
scoped, short-lived token. Closing the descriptor or exiting the script does not
revoke it. A fine-grained personal access token can restrict repositories and
permissions. For short-lived automation, a GitHub App installation token supports
restricted repositories and permissions and expires after one hour; it can be
revoked sooner. Generating it still requires securely managed app credentials.

### Respond to a leaked GitHub token

Treat a disclosed token as compromised, even if the file descriptor or process
that supplied it has already closed.

1. **Revoke the credential at GitHub immediately.**
   - For a normal GitHub CLI OAuth login, open
     https://github.com/settings/applications, select **Authorized OAuth Apps**,
     select **GitHub CLI**, and revoke its access. This can affect other environments
     using the same app authorization.
   - For a personal access token, including one supplied through `GH_TOKEN`,
     `GITHUB_TOKEN`, or imported into `gh`, revoke the specific token at
     https://github.com/settings/tokens.
   - For a GitHub App installation token, revoke it through
     `DELETE /installation/token`; do not simply wait for expiration.
   - Do not rely on deleting local files or logging out locally. Logout behavior
     depends on the GitHub CLI version and token type. Verify server-side revocation;
     see https://cli.github.com/manual/gh_auth_logout.
2. **Review activity during the exposure window.**
   Check https://github.com/settings/security-log and relevant organization audit
   logs. Look for unexpected access changes, repository changes, workflow runs,
   releases, and issue activity. Notify the responsible organization or security
   team for affected resources. Investigate and rotate other secrets if they may
   also have been exposed.
3. **Remove the exposure and fix its cause.**
   Remove the credential from files, logs, messages, and shell history where
   possible. For committed secrets, coordinate repository-history cleanup after
   revocation. Deletion alone does not invalidate copies of the token.
4. **Authenticate again with the minimum required access.**
   Replace or unset compromised environment-token overrides before authenticating:

   ```bash
   gh auth login --hostname github.com --web
   gh auth status --hostname github.com
   ```

   Update dependent scripts or jobs with the replacement credential through a
   secure channel. Do not reuse the leaked token or paste its replacement into
   tickets or chat.

## GitLab

Use `glab` to authenticate without manually managing a separate token file:

```bash
glab auth login --hostname gitlab.com --web
glab auth status --hostname gitlab.com
```

`glab` stores the credential in the system keyring when one is available. The
role can configure `glab auth git-credential` as the Git credential helper for
gitlab.com:

```yaml
git_user_config:
  - { enabled: true, state: 'present', section: 'credential "https://gitlab.com"',
      parameter: 'helper', values: ['', '!/usr/bin/glab auth git-credential'] }
```

If secure storage is unavailable, `glab` may store credentials in a plaintext
configuration file. In that case, use HTTPS with a token that has only the
required permissions and a reasonable expiration date, or use SSH for Git
operations.

# Basic Stuff

## Branches

### Check the current branches

```bash
$ git branch
$ git branch -r
```

### Count the number of commits in a branch

```bash
git checkout <branch_name>
git rev-list --count HEAD ^main
```

## Remotes

### Check the remotes

```bash
git remote -v
```

### Remote Prune

```bash
git remote prune origin
git remote prune upstream
```

### Delete remote branch

```bash
git push <remote> --delete <branch>
```

### Delete local branches no longer in remote

```bash
git fetch --prune
```

## Fetch

### Prune while fetching

```bash
git fetch -p origin
git fetch -p upstream --dry-run
git config --global fetch.prune true
git config --global fetch.pruneTags true
```

# Rebase

Interactive rebase is a powerful technique. Explore it and take advantage of this whenever you need to better organize your commits.

```bash
$ git rebase -i HEAD~<commit number>
```

`--root` option means the interactive rebase will consider even the first commit.

```bash
$ git rebase -i --root
```

# Reset

Sometimes is necessary to remove one commit by whatever reason.

To reset the last commit:

```bash
git reset HEAD~
```

Another example is to remove all commits created after a specific one:

```bash
git reset HEAD~<commit hash>
```

Then you can work normally with the files and commit again after the desired changes.

# Restore

Used to restore uncommitted changes in a file:

```$ git restore <file>```

# Commits

To filter all files changed in a commit:
```bash
git diff-tree --no-commit-id --name-only <commit_id> -r
git show --pretty="" --name-only <commit_id>
```

# Troubleshooting

## Debug Hint

GIT_CURL_VERBOSE=1 GIT_TRACE_PACKET=1 GIT_TRACE=1 git push

# References

## Good Practices
* https://www.conventionalcommits.org/

## Tools
* https://github.com/gitleaks/gitleaks

## Emojis
* https://gist.github.com/rxaviers/7360908
