#!/bin/bash

# Interactive script for decrypting environment file

RED=$'\033[0;31m'
GREEN=$'\033[0;32m'
YELLOW=$'\033[1;33m'
CYAN=$'\033[0;36m'
NC=$'\033[0m'

error_exit() { printf "${RED}Error: %s${NC}\n" "$1" >&2; exit 1; }
success_msg() { printf "${GREEN}%s${NC}\n" "$1"; }
warning_msg() { printf "${YELLOW}%s${NC}\n" "$1"; }

# ── Filesystem search helpers (shared state via global-ish vars) ───────────────
# _fp_matches, _fp_mcount, _fp_sel, _fp_vlen, input  — set by read_filepath

_fp_find() {
    _fp_matches=()
    _fp_mcount=0
    if [ ${#input} -ge 2 ]; then
        mapfile -t _fp_matches < <(
            find . -maxdepth 5 \
                ! -path '*/.git/*' \
                ! -path '*/node_modules/*' \
                ! -path '*/vendor/*' \
                -name "*${input}*" \
                2>/dev/null | sort | head -5
        )
        _fp_mcount=${#_fp_matches[@]}
    fi
    # Clamp selection to valid range
    [ $_fp_mcount -eq 0 ] && _fp_sel=-1
    [ $_fp_sel -ge $_fp_mcount ] && _fp_sel=$(( _fp_mcount - 1 ))
}

_fp_draw() {
    printf '\033[u\033[J%s' "$input"
    local i
    for (( i=0; i<_fp_mcount; i++ )); do
        if [ $i -eq $_fp_sel ]; then
            printf '\n  \033[7;33m↳ %s\033[0m' "${_fp_matches[$i]}"  # highlighted
        else
            printf '\n  \033[33m↳ %s\033[0m' "${_fp_matches[$i]}"
        fi
    done
    [ $_fp_mcount -gt 0 ] && printf '\033[%dA' $_fp_mcount
    printf '\033[1G'
    local pos=$(( _fp_vlen + ${#input} ))
    [ $pos -gt 0 ] && printf '\033[%dC' $pos
}

# Interactive file path input with live search after 2 chars.
#   ↓ / ↑  — navigate suggestions
#   Tab    — fill input with highlighted suggestion (or first if none highlighted)
#   Enter  — confirm; if a suggestion is highlighted, selects it first
# Result stored in $REPLY.
read_filepath() {
    local label="$1"
    local default_val="${2:-}"
    input=""
    _fp_matches=()
    _fp_mcount=0
    _fp_sel=-1

    if [ -n "$default_val" ]; then
        _fp_vlen=$(( ${#label} + ${#default_val} + 5 ))  # "label [default]: "
        printf "${CYAN}%s${NC} [${YELLOW}%s${NC}]: " "$label" "$default_val"
    else
        _fp_vlen=$(( ${#label} + 2 ))                    # "label: "
        printf "${CYAN}%s${NC}: " "$label"
    fi
    printf '\033[s'  # save cursor — start of user-input area

    while IFS= read -r -s -n1 ch; do
        # Escape sequences (arrow keys, etc.)
        if [[ "$ch" == $'\033' ]]; then
            read -r -s -n2 -t 0.05 seq
            case "$seq" in
                '[A')  # Up arrow
                    if [ $_fp_mcount -gt 0 ]; then
                        _fp_sel=$(( _fp_sel - 1 ))
                        [ $_fp_sel -lt -1 ] && _fp_sel=$(( _fp_mcount - 1 ))
                        _fp_draw
                    fi
                    ;;
                '[B')  # Down arrow
                    if [ $_fp_mcount -gt 0 ]; then
                        _fp_sel=$(( _fp_sel + 1 ))
                        [ $_fp_sel -ge $_fp_mcount ] && _fp_sel=0
                        _fp_draw
                    fi
                    ;;
            esac
            continue
        fi

        case "$ch" in
            '')  # Enter — use highlighted suggestion if any, then confirm
                [ $_fp_sel -ge 0 ] && input="${_fp_matches[$_fp_sel]}"
                printf '\033[u\033[J%s\n' "$input"
                break
                ;;
            $'\177'|$'\010')  # Backspace
                [ ${#input} -gt 0 ] && input="${input%?}"
                _fp_sel=-1
                _fp_find
                _fp_draw
                ;;
            $'\011')  # Tab — fill with highlighted or first match
                if [ $_fp_sel -ge 0 ]; then
                    input="${_fp_matches[$_fp_sel]}"
                elif [ $_fp_mcount -gt 0 ]; then
                    input="${_fp_matches[0]}"
                fi
                _fp_sel=-1
                _fp_find
                _fp_draw
                ;;
            *)
                input+="$ch"
                _fp_sel=-1
                _fp_find
                _fp_draw
                ;;
        esac
    done

    [ -z "$input" ] && [ -n "$default_val" ] && input="$default_val"
    REPLY="$input"
}

# ── Source encrypted file ──────────────────────────────────────────────────────

while true; do
    read_filepath "Encrypted file to decrypt"
    SOURCE="$REPLY"

    [[ "$SOURCE" == *".."* ]] && { warning_msg "Invalid path (contains '..'). Try again."; continue; }
    [ ! -f "$SOURCE" ]        && { warning_msg "File not found: $SOURCE. Try again."; continue; }
    [ ! -r "$SOURCE" ]        && { warning_msg "File not readable: $SOURCE. Try again."; continue; }
    [ ! -s "$SOURCE" ]        && { warning_msg "File is empty: $SOURCE. Try again."; continue; }
    break
done

# ── Destination ────────────────────────────────────────────────────────────────

_base="$(basename "$SOURCE")"
if [[ "$_base" == *.encrypted ]]; then
    SUGGESTED_DEST="${_base%.encrypted}"
else
    SUGGESTED_DEST="${_base}.decrypted"
fi

while true; do
    printf "${CYAN}Destination file${NC}: "
    read -r -e -i "$SUGGESTED_DEST" DESTINATION

    [ -z "$DESTINATION" ]          && { warning_msg "Name cannot be empty. Try again."; continue; }
    [[ "$DESTINATION" == *".."* ]] && { warning_msg "Invalid path (contains '..'). Try again."; continue; }
    break
done

# ── Confirm overwrite ──────────────────────────────────────────────────────────

if [ -f "$DESTINATION" ]; then
    printf "${YELLOW}File '%s' already exists. Overwrite? [y/N]${NC} " "$DESTINATION"
    read -r CONFIRM
    [[ ! "$CONFIRM" =~ ^[Yy]$ ]] && { echo "Aborted."; exit 0; }
fi

# ── Password ───────────────────────────────────────────────────────────────────

printf "${CYAN}Decryption password${NC}: "
read -rs KEY; echo
[ -z "$KEY" ] && error_exit "Password cannot be empty"

# ── Decrypt ────────────────────────────────────────────────────────────────────

decrypt_env() {
    local decrypted
    decrypted=$(php -r '
        $cipher = "aes-256-cbc";
        $key = base64_encode($argv[2]);
        $data = base64_decode($argv[1]);
        $ivlen = openssl_cipher_iv_length($cipher);
        $iv = mb_substr($data, 0, $ivlen, "8bit");
        $enc = mb_substr($data, $ivlen, null, "8bit");
        $dec = openssl_decrypt($enc, $cipher, $key, 0, $iv);
        if ($dec === false) exit(1);
        echo $dec;
    ' "$1" "$2")
    if [ $? -ne 0 ] || [ -z "$decrypted" ]; then
        error_exit "Failed to decrypt data. Check if the key is correct."
    fi
    printf '%s' "$decrypted"
}

echo "Reading encrypted file: $SOURCE"
ENCRYPTED_DATA=$(cat "$SOURCE") || error_exit "Failed to read source file"
[ -z "$ENCRYPTED_DATA" ] && error_exit "Source file is empty"

echo "Decrypting data..."
DECRYPTED_DATA=$(decrypt_env "$ENCRYPTED_DATA" "$KEY") || exit 1
[ -z "$DECRYPTED_DATA" ] && error_exit "Decrypted data is empty"

echo "Writing decrypted data to: $DESTINATION"
printf '%s' "$DECRYPTED_DATA" > "$DESTINATION" || error_exit "Failed to write to destination file"
chmod 644 "$DESTINATION" 2>/dev/null || warning_msg "Could not set permissions on destination file"

success_msg "Environment file decrypted successfully"
echo "Destination: $DESTINATION"

exit 0
