# env-encrypter-addendum

Interactive bash scripts to encrypt/decrypt `.env` files (AES-256-CBC via OpenSSL/PHP).

## Requirements

- Bash
- PHP CLI with the OpenSSL extension enabled (`php -r` must work)

## Composer install (PHP/Laravel projects)

If your project already uses Composer, this is the easiest way to get the scripts without touching `vendor/` by hand. In your `composer.json`, append to the `repositories` array:

```json
    {
        "type": "vcs",
        "url": "https://github.com/jashaics/env-encrypter-addendum.git"
    }
```

then run:

```bash
composer require --dev jashaics/env-encrypter-addendum
```

Composer exposes the scripts as `encrypt-env`/`decrypt-env` binaries in `vendor/bin/`. Run them with the built-in `composer exec` (no need to reference the `vendor/` path):

```bash
composer exec encrypt-env
composer exec decrypt-env
```

or directly:

```bash
./vendor/bin/encrypt-env
./vendor/bin/decrypt-env
```

Optionally, add short aliases to your own `composer.json` to get `composer env-encrypt` / `composer env-decrypt`:

```json
    "scripts": {
        "env-encrypt": "encrypt-env",
        "env-decrypt": "decrypt-env"
    }
```

See also [jashaics/env-encrypter](https://github.com/jashaics/env-encrypter) if you'd rather use a full `artisan env-encrypter:encrypt`/`:decrypt` Laravel package instead of standalone scripts.

## Global install (always available)

On Unix-like systems, copy the scripts to `/usr/local/bin` and make them executable:

```bash
sudo cp encrypt-env decrypt-env /usr/local/bin/
sudo chmod +x /usr/local/bin/encrypt-env /usr/local/bin/decrypt-env
```

Then from anywhere:

```bash
encrypt-env
decrypt-env
```

and answer the interactive prompts.

## User install (~/.scripts)

If you don't have (or don't want) `sudo` access, copy the scripts to `~/.scripts` instead:

```bash
mkdir -p ~/.scripts
cp encrypt-env decrypt-env ~/.scripts/
chmod +x ~/.scripts/encrypt-env ~/.scripts/decrypt-env
```

Make sure `~/.scripts` is in your `PATH` (add to `~/.bashrc` or `~/.zshrc` if needed):

```bash
export PATH="$HOME/.scripts:$PATH"
```

Then from anywhere:

```bash
encrypt-env
decrypt-env
```

## Per-project usage

Copy the scripts into a project folder (root or subfolder), then from the project root:

```bash
./<subfolder>/encrypt-env
./<subfolder>/decrypt-env
```

and answer the interactive prompts.

## Windows

These are bash scripts and require a bash shell plus PHP with the OpenSSL extension, so plain `cmd`/PowerShell won't run them directly.

### Recommended: WSL (Windows Subsystem for Linux)

Install WSL (`wsl --install`), then inside the WSL distro install PHP:

```bash
sudo apt update && sudo apt install php-cli
```

From there, follow the Linux instructions above (global install, `~/.scripts`, or per-project).

### Alternative: Git Bash

1. Install [Git for Windows](https://git-scm.com/) (includes Git Bash).
2. Install [PHP for Windows](https://windows.php.net/download/) and add it to your `PATH` (the OpenSSL extension is enabled by default in the standard build).
3. Run the scripts from Git Bash:

```bash
./encrypt-env
./decrypt-env
```

Note: the interactive file-path autocomplete may not render correctly in every terminal; if it looks off, just type the full path and press Enter.

## Security notes

- The encryption password must be at least 20 characters.
- Store the password safely: if you lose it, the encrypted file cannot be recovered.
- Encrypted files default to the `.encrypted` extension.

## Related projects

- [jashaics/env-encrypter](https://github.com/jashaics/env-encrypter) — same idea (encrypt/decrypt `.env` files for safe versioning), packaged as a Composer/Laravel package with an `artisan env-encrypter:encrypt`/`:decrypt` interface. Use this addendum when there's no Composer/Laravel stack around (bare servers, CI steps, non-PHP projects); use the Laravel package when you're already inside a Laravel/Composer project.
