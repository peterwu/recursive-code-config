# Recursive Code Config

Steps for building a custom Rec Mono font with code ligatures disabled, using uv.

Based on [arrowtype/recursive-code-config](https://github.com/arrowtype/recursive-code-config).
See that repository for full details and other configuration options.

This branch includes [PR #31](https://github.com/arrowtype/recursive-code-config/pull/31) for updated feature-freezing support.

## Steps

1. Clone the `custom` branch and enter the repository:

   ```sh
   git clone -b custom https://github.com/peterwu/recursive-code-config.git
   cd recursive-code-config
   ```

2. Use the included `config.yaml`, which is already configured with:

   - `Family Name: Custom`
   - `Code Ligatures: False`
   - `Features`:

   ```yaml
   Features:
   - ss03 # Simplified f
   - ss04 # Simplified i
   - ss05 # Simplified l
   - ss06 # Simplified r
   - ss08 # No-serif L and Z
   - ss09 # Simplified 6 and 9
   - ss11 # Simplified 1
   - ss12 # Simplified @
   ```

3. Build the fonts with uv:

   ```sh
   uv run --with-requirements requirements.txt \
     python3 scripts/instantiate-code-fonts.py
   ```

4. Install the fonts from `fonts/RecMonoCustom/`. Since code ligatures are disabled, `calt` does not need to be activated.

## Syncing with upstream

`main` mirrors the upstream `arrowtype/recursive-code-config` repository, while customizations live on the `custom` branch. When upstream updates:

```sh
git remote add upstream https://github.com/arrowtype/recursive-code-config.git  # first time only
git fetch upstream
git checkout main
git merge --ff-only upstream/main
git push origin main
git checkout custom
git rebase main
git push --force-with-lease origin custom
```

If a rebase conflict occurs, resolve the marked files, `git add` them, and run `git rebase --continue`.
