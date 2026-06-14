# env-encrypter-addendum

Interactive bash scripts to encrypt/decrypt `.env` files (AES-256-CBC via OpenSSL/PHP).

## Requirements

- Bash
- PHP CLI with the OpenSSL extension enabled (`php -r` must work)

## Global install (always available)

On Unix-like systems, copy the scripts to `/usr/local/bin` without the `.sh` extension and make them executable:

```bash
sudo cp encrypt_env.sh /usr/local/bin/encrypt_env
sudo cp decrypt_env.sh /usr/local/bin/decrypt_env
sudo chmod +x /usr/local/bin/encrypt_env /usr/local/bin/decrypt_env
```

Then from anywhere:

```bash
encrypt_env
decrypt_env
```

and answer the interactive prompts.

## User install (~/.scripts)

If you don't have (or don't want) `sudo` access, copy the scripts to `~/.scripts` instead:

```bash
mkdir -p ~/.scripts
cp encrypt_env.sh ~/.scripts/encrypt_env
cp decrypt_env.sh ~/.scripts/decrypt_env
chmod +x ~/.scripts/encrypt_env ~/.scripts/decrypt_env
```

Make sure `~/.scripts` is in your `PATH` (add to `~/.bashrc` or `~/.zshrc` if needed):

```bash
export PATH="$HOME/.scripts:$PATH"
```

Then from anywhere:

```bash
encrypt_env
decrypt_env
```

## Per-project usage

Copy the scripts into a project folder (root or subfolder), then from the project root:

```bash
./<subfolder>/encrypt_env.sh
./<subfolder>/decrypt_env.sh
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
./encrypt_env.sh
./decrypt_env.sh
```

Note: the interactive file-path autocomplete may not render correctly in every terminal; if it looks off, just type the full path and press Enter.

## Security notes

- The encryption password must be at least 20 characters.
- Store the password safely: if you lose it, the encrypted file cannot be recovered.
- Encrypted files default to the `.encrypted` extension.
