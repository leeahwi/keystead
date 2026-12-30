<div align="center">

<img src="site/assets/logo.svg" width="96" alt="Keystead icon">

# Keystead

**Your passwords stay on your computer**

### [Download →](https://github.com/leeahwi/keystead/releases/latest)

macOS 14+ · Windows 10/11

[Website](https://leeahwi.github.io/keystead/en/) · [한국어](README.md) · **English**

</div>

<br>

<img src="site/assets/shots/main.webp" alt="Keystead main window: the list of entries on the left; on the right the selected entry with a copy-password button, username and one-time code">

<sub>Example data. The app UI is in Korean.</sub>

## Why Keystead

- **Nothing leaves your computer.** No server, no account.
- **The file alone won't open.** It needs both the master password and the Secret Key.
- **Copy in seconds.** Press <kbd>⇧⌥Space</kbd>, type two or three letters, hit <kbd>↵</kbd>.

<img src="site/assets/gifs/quick-search.gif" width="480" alt="Quick search: open it with the shortcut, type a few letters and press Enter to copy the password">

## Get started

1. Download from the [latest release](https://github.com/leeahwi/keystead/releases/latest): `.dmg` for Mac, `setup.exe` for Windows.
2. The OS blocks the first launch. On Mac, right-click → **Open**. On Windows, **More info → Run anyway**.
3. Finish the three setup steps below.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-setup-dark.webp">
  <img src="site/assets/shots/diagram-setup.webp" alt="First-time setup: 1 enter a master password twice. 2 write the Secret Key on paper and confirm its last 4 characters. 3 scan the QR code with an authenticator app and enter the 6-digit code">
</picture>

> [!IMPORTANT]
> **Keep the Secret Key paper away from the computer.** If you lose it, not even the developer can open your vault.

## What you can do

| Feature | How it helps |
| --- | --- |
| **Quick search** | Find an entry from any app. If locked, unlock right there |
| **Fingerprint and face** | Unlock with Touch ID or Windows Hello |
| **Several computers** | Keep the vault file in a folder such as iCloud Drive and share it |
| **Spaces** | Split work and personal |
| **Generator and check** | Make passwords; get told about weak or reused ones |
| **One-time codes** | Shows a site's 6-digit OTP |
| **Login method** | Note Google, Kakao and other linked logins |

> [!NOTE]
> The Windows app hasn't been fully checked on a real PC yet. Please report anything odd in [Issues](https://github.com/leeahwi/keystead/issues).

## How it protects you

The vault is one encrypted file, using Argon2id and AES-256-GCM.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-where-dark.webp">
  <img src="site/assets/shots/diagram-where.webp" alt="What's where: the master password in your head, the Secret Key on paper, the authenticator on your phone, the locked vault file on your computer. No server or account">
</picture>

**What it can't stop**

- A computer already controlled by malware
- A computer left unlocked while you're away
- Another app reading the clipboard during the few seconds after you copy
- Someone who has the file, the password and the Secret Key. The phone code is checked by the app, so it can't stop that

<details>
<summary><b>What it blocks, and how</b></summary>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-encryption-dark.webp">
  <img src="site/assets/shots/diagram-encryption.webp" alt="How the vault opens: the master password is stretched with Argon2id and combined with the Secret Key through HKDF-SHA256 into the unlock key, which recovers the vault key that opens the contents with AES-256-GCM">
</picture>

| Threat | Defense |
| --- | --- |
| Password guessing | Argon2id (512 MiB of memory). Files with weaker settings are refused |
| Leaked file | A 128-bit Secret Key is part of the key, together with the password |
| Reading the contents | AES-256-GCM. Titles, addresses and notes are encrypted too |
| Editing the file | Changing one character stops it from opening |
| Swapping in an old file | You're warned if the file is older than the last one opened |
| Repeated failures | The wait grows from the 3rd try (up to 15 minutes) |
| Clipboard | Cleared after a set time and marked to stay out of clipboard history |
| Walking away | Locks on sleep, screen lock or after a set time |
| Fingerprint and face | Asks for the password after 3 days or a restart. Windows Hello also accepts the PIN |
| Fake downloads | Every release is signed |

</details>

## Backup, move, restore

The vault is one file, so that file is all you need to keep.

<details>
<summary><b>Back up and move to another computer</b></summary>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-backup-dark.webp">
  <img src="site/assets/shots/diagram-backup.webp" alt="Back up two things: the vault file (vault.svlt) and the Secret Key paper. The app also keeps the last 10 saved versions">
</picture>

Back up with Settings → **금고 파일 따로 저장** (save a copy). To share between computers, pick the same folder in Settings → **금고 파일 위치** (vault location). To just move:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-move-dark.webp">
  <img src="site/assets/shots/diagram-move.webp" alt="Moving in four steps: 1 copy vault.svlt from the old computer. 2 install Keystead on the new one. 3 put vault.svlt in .securevault in your home folder. 4 open it with the Secret Key, master password and phone code">
</picture>

</details>

<details>
<summary><b>Restore, or if you lose something</b></summary>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-restore-dark.webp">
  <img src="site/assets/shots/diagram-restore.webp" alt="Restore: pick a version in Settings. If the app won't open, copy a version from backups over vault.svlt">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-lost-dark.webp">
  <img src="site/assets/shots/diagram-lost.webp" alt="If you lose something: write the Secret Key again from the emergency kit, reopen on a new computer with the paper and a file backup, re-register the phone. A lost master password can't be recovered">
</picture>

If you see **마지막으로 연 것보다 오래된 금고예요** (older than the last one opened) and you didn't restore anything, choose **열지 않기** (don't open) and check the file.

</details>

## More

<details>
<summary><b>Check that the download is genuine</b></summary>

<br>

Put the downloaded files in one folder, download this repository, and run:

```sh
scripts/verify-release.sh ~/Downloads/keystead-v0.10.1
```

```powershell
powershell -ExecutionPolicy Bypass -File scripts\verify-release.ps1 -Dir $HOME\Downloads\keystead-v0.10.1
```

`모두 확인했습니다` (all verified) means the files are genuine. It fails if the folder's version differs from the signed one. Don't open files from anywhere but this repository's [releases](https://github.com/leeahwi/keystead/releases). Public keys are in [.github/release-signing/](.github/release-signing/).

| Key | Fingerprint | Releases |
| --- | --- | --- |
| Second Mac Secure Enclave key | `SHA256:nOJ0nwGmV/QysocCznw0uqqtTh7auiAS8fI6Rl6gHyQ` | v0.9.1 on |
| Laptop Secure Enclave key | `SHA256:AQwd7gTjutxsdxShSYdAQoP+qquJb1K7X8AofRSubAU` | v0.8.0 on |
| Previous laptop key | `SHA256:U6EENbTlPu90iiZSQjBSImelxY60hD9BujDdZLhk8E8` | v0.5.3 – v0.7.0 (no longer accepted) |
| CI key | `SHA256:haNkzmNl/aFJ/FKWVIBcqGHoHASlxSDlGGcNnhb8HbA` | Not accepted from 2026-11-09 |
| Previous key | `SHA256:FjJfSvHqxzn5u+Z4cipjFMkOqINdKrHPBrIj8wC6HVY` | v0.2.2 – v0.5.2 (no longer accepted) |

</details>

<details>
<summary><b>Shortcuts</b></summary>

<br>

| Action | macOS | Windows |
| --- | --- | --- |
| Quick search | <kbd>⇧⌥Space</kbd> | <kbd>Alt+Shift+Space</kbd> |
| Search field | <kbd>⌘F</kbd> | <kbd>Ctrl+F</kbd> |
| All · spaces | <kbd>⌘0</kbd> · <kbd>⌘1–9</kbd> | <kbd>Ctrl+0</kbd> · <kbd>Ctrl+1–9</kbd> |
| Copy password · username | <kbd>⇧⌘C</kbd> · <kbd>⌘B</kbd> | <kbd>Ctrl+Shift+C</kbd> · <kbd>Ctrl+B</kbd> |
| New · edit | <kbd>⌘N</kbd> · <kbd>⌘E</kbd> | <kbd>Ctrl+N</kbd> · <kbd>Ctrl+E</kbd> |
| Lock | <kbd>⌘L</kbd> | <kbd>Ctrl+L</kbd> |

Closing the window keeps the app running. To quit: <kbd>⌘Q</kbd> on Mac, or the notification-area icon on Windows.

</details>

<details>
<summary><b>Remove the app and its data</b></summary>

<br>

| | macOS | Windows |
| --- | --- | --- |
| App | Move Keystead to the Trash | Uninstall in Settings → Apps |
| Vault and settings | Delete `~/.securevault/` | Delete `%USERPROFILE%\.securevault\` |
| Secret Key | Delete the `securevault` items in Keychain Access | Delete the `securevault` items in Credential Manager |

</details>

## Contact

Report problems in [Issues](https://github.com/leeahwi/keystead/issues), and security problems through the [security policy](SECURITY.md).

Keystead collects nothing. This repository holds releases, the website and the verification scripts only. [Apache License 2.0](LICENSE) · [NOTICE](NOTICE) · © 2026 leeAhwi
