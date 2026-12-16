# Rebuild

From an empty GitHub repository to a protected one. The repository holds documentation only; service steps are added with the first code.

**Rehearsal status:** never run.

## Inputs

| Input | Needed for | Where it lives |
|---|---|---|
| The owner's GitHub account, admin on the repository | Creating it, the ruleset, the collaborator | The owner's account |
| The owner's repository-protection script | The `main` ruleset | The owner's dotfiles |

## 1. Repository (owner account)

1. Recreate the repository, public, and push `main`'s history from a clone, before any ruleset exists.
2. Give the agents' machine account write access.
3. Run the protection script: `main` takes pull requests only, one approval from someone other than the last pusher, code-owner review (`.github/CODEOWNERS`), no bypass.
4. Install the Mend Renovate app once `renovate.json` is on `main`.
5. Enable private vulnerability reporting (Settings → Security), which [`SECURITY.md`](SECURITY.md) points to.
