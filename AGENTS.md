# actions

Composite GitHub Actions shared by every 40 for 40 repo: `setup`, `deploy-worker`, `preview-worker` and `validate-extension`. Each lives in its own folder as an `action.yml`, and `README.md` shows how workflows call them.

## Rules

- **Public and called from public repos:** nothing here may name a secret's value, a person or a machine path.
- **Inputs reach shell through `env`, never `${{ }}` inside `run`:** a branch name or input is untrusted text.
- **Third-party actions are pinned by commit SHA** with the version in a trailing comment. This repo is the one place those pins live, so bump them here.
- **Composite actions can't read `secrets`:** take the Cloudflare token as an input, and read a Worker's secrets from environment variables the calling job sets.
- **A missing Cloudflare token skips, it doesn't fail:** new repos and pull requests from forks have no secrets.
- **Callers use the moving `v1` tag:** after a compatible change lands on `main`, move it with `git tag -f v1 && git push -f origin v1`. Breaking an input or output means a new major tag.

## Testing a change

There's no way to run a composite action locally. Push a branch here, point one day repo's workflow at `build40for40/actions/<action>@<branch>` in a pull request, and check the run before merging either.
