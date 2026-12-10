## How updating works

At startup, at most once every 24 hours, n0it@ll asks GitHub whether a newer tagged release exists. If there is one it shows the versions and asks **"Update now?"**. Nothing is installed without a yes.

On yes, it reinstalls itself the same way it was installed, then restarts:

| Installed with | Update command it runs |
|---|---|
| pipx | `pipx install --force <release zip>` |
| uv | `uv tool install --force <release zip>` |
| pip | `python -m pip install --upgrade <release zip>` |
| A git checkout | Nothing. It tells you to run `git pull` |

**"Check for updates"** in the menu does the same thing on demand, and says so when you are already up to date.

- **Windows** cannot replace a program while it is running. There the app prints the command; quit n0it@ll, paste the command, and start it again.
- If you answer no, you are not asked again until the next daily check.
- If GitHub cannot be reached, startup carries on silently.
- To turn the startup check off, set `N0ITALL_NO_UPDATE_CHECK=1`.

## Updating by hand

```
pipx install --force https://github.com/hamien/n0itall/archive/refs/heads/main.zip
```

That installs the newest code on `main`, which may be ahead of the latest release.

## Publishing a release (maintainers)

1. Bump the version in **both** `pyproject.toml` and `n0itall/__init__.py`.
2. Commit and push.
3. Tag and push the tag:

   ```
   git tag v0.4.1
   git push origin v0.4.1
   ```

Only tags of the form `vX.Y.Z` are offered as updates. Ordinary pushes to `main` are not, so work can land on `main` without prompting every user.

## Version history

| Version | Changes |
|---|---|
| 0.4.1 | WHOIS: a domain lookup also shows where the name is hosted |
| 0.4.0 | WHOIS lookup tool |
| 0.3.1 | Scanner: TTL key line, columns that fit the window, stronger row shading |
| 0.3.0 | Self-update |
| 0.2.0 | Nine more tools, saved scans, baselines and new-device detection |
| 0.1.0 | Local network scanner |
