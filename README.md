# Bookside beta for Decky Loader

An unofficial SteamOS audiobook player for local M4B and M4A files. This repository publishes the packaged beta and signed update metadata. It does not provide Audible login or downloads.

## Install in Gaming Mode

1. In Decky settings, open Developer → Install Plugin from URL.
2. Enter the following direct ZIP URL and review the installation prompt. This beta replaces any installed Bookside version.

```text
https://github.com/marcusj3/Bookside-Releases/raw/main/beta.zip
```

## Update from Bookside

Starting in alpha.15, select **Bookside → Check for updates** while listening. This checks signed version information only. If a newer beta is available, stop offline playback or close Unabridged when ready. Select **Install** beside the offered version to download and verify the ZIP, then review Decky’s confirmation prompt. Pausing alone keeps the player running. On alpha.14 and earlier, stop playback before checking. If your Decky version does not support the prompt, use the installation URL again.

The first installation relies on HTTPS and your trust in this repository. Subsequent in-panel checks verify a signed version and SHA-256 digest with the public key bundled in the installed plugin. Bookside stages the verified ZIP locally and passes the digest to Decky. The update check contacts GitHub without account credentials or library details.

## Import from Audible · alpha.18

This is a manual, local snapshot of titles and authors. Bookside never signs in, reads browser cookies or downloads audio. The English parser expects a title line followed by a “By:” or “Written by:” line. Check the preview for missing or incorrect titles.

1. In Decky choose **Bookside → My Library → Import from Audible → Create Desktop import page**.
2. In Desktop Mode open **Bookside Import 18.html** in your browser. Choose **Try sample** to test without signing in, or **Open Audible library** for the US site. For other regions open your usual Audible library. Sign in only on Audible or Amazon.
3. Copy selected book rows and paste into the local preview. Repeat for other pages. Review the list, remove any unwanted entries and choose **Save for Decky**. Save to the Legion’s **Downloads** folder with the suggested filename. Up to 1,000 titles are supported.
4. Back in Bookside, choose **My Library → Import from Audible → Preview latest download**. Check the count and sample, then confirm. Return to My Library with **Downloaded only** off. Imported titles without matching local books are read-only. A later import replaces the previous imported list after confirmation. Keep all desired pages in the same preview.
5. Delete the downloaded JSON when done. To remove the saved list choose **Review saved list → Confirm removal**. This leaves audio, bookmarks and downloaded JSON files alone.

The plain-text download and owner-only local copy at `$XDG_DATA_HOME/bookside/imported-titles-v1.json` contain reading history. They are independent of the TPM test and visible to programs with your user permissions. Only paste book rows. Your system may retain clipboard history. No browser extension, background sync or new service is required.

My Library can also show an existing single-market audible-rs v1 JSON library export as an optional, separate read-only view if you place it at `~/Audiobooks/Bookside-library.json`. No third-party client is included. Never place an authentication file there.

## TPM storage test · alpha.16

1. In **Bookside → Check compatibility**, choose **Create TPM storage shortcut**. The older **Bookside Service** test is separate and can stay installed.
2. In Desktop Mode, open **Bookside TPM Storage** once. Review the setup prompt and enter your SteamOS sudo password in the terminal if you approve. No Amazon or wallet credentials are involved.
3. Back in Gaming Mode, select **Check compatibility**. Look for **TPM storage · passed · restart SteamOS and check again**.
4. Restart SteamOS, then select **Check compatibility** again. Look for **TPM storage · reboot passed · encrypted sample verified**. If it fails, keep the test installed and report just the status line.
5. To remove this test, open **Bookside TPM Storage** again and approve removal. Do this before uninstalling or downgrading Bookside. Removing the plugin or shortcut alone leaves system files in place.

The approved setup adds a root-owned directory at `/etc/bookside-store-v2`, a systemd socket and a service template. The socket listens locally at boot. A short-lived process under a separate identity verifies a random AES-GCM record with a fresh key protected by the host and TPM2. The process has no network access and returns only a fixed status. Setup may initialize shared systemd keys. Removal leaves those shared keys, previous tests, books and progress alone. This experimental check requires system OpenSSL 3 and tests sample recovery only. It does not enable Audible sign-in or prove that every program running as the gaming user is trustworthy.

## Native player · alpha.14

When you start a local book, the line below the author shows the chapter title. The progress bar, elapsed time and duration follow that chapter. The 30-second controls can cross chapters and the saved position stays relative to the whole book. Bookside reads the selected download’s cached Unabridged chapters or supported embedded MP4 chapter markers (Nero or QuickTime text). Without usable markers, the title line is hidden and the bar covers the full book.

## My Library

Opening My Library or pressing **Refresh** rebuilds a local, in-memory index. The last scan time refers to files on this device. There is no background sync or additional on-disk library database. Bookside uses SQLite when available and an in-memory list otherwise.

Open **Bookside → My Library** in Gaming Mode. Search for a title or author, sort by **Continue listening**, **Title** or **Author**, and turn on **Downloaded only** for offline playback. Select a playable book to start or resume. Stop playback before switching titles. Use **Refresh** after adding books. No service setup is required.

The panel reads files in `~/Audiobooks` and the last local Unabridged library cache. It uses cached authors, small covers and progress when available. A book marked **Not downloaded** has metadata only. Bookside does not fetch books or artwork from Audible. Local progress takes precedence over cached positions.

## Earlier isolated service preview · alpha.12

1. In **Bookside → Check compatibility**, choose **Create service setup shortcut**. This only creates a desktop shortcut. You do not need Native Setup or the local vault.
2. In Desktop Mode, open **Bookside Service**. Review the setup prompt. If you approve, enter your SteamOS administrator password only in the system sudo prompt in Konsole. No Amazon sign-in is involved.
3. Return to Gaming Mode. Open **Check compatibility** and look for **Isolated service · passed · separate user, sample verified**. Repeat after restarting SteamOS to verify persistence. This is an experimental Linux service. Its operation on the Legion still needs to be confirmed.
4. **Before uninstalling Bookside or rolling back**, reopen the same Desktop shortcut and approve removal. You can then delete the shortcut. Removing the plugin alone leaves the system service installed.

The optional installer adds root-owned files under `/etc/bookside-isolation-v1` and two systemd units under `/etc/systemd/system`. It enables a local socket at boot. Connecting starts a restricted worker under a separate dynamic user. The worker checks a new disposable sample supplied by systemd from a host + TPM2 encrypted file, replies with a fixed result and exits. Setup may initialize shared system keys. Removal leaves shared keys, books, playback positions, Unabridged and the alpha.11 vault untouched. It never remounts SteamOS or installs packages.

The gaming user can trigger the status check. The service accepts no account requests and returns no credentials. This check does not prove isolation against a compromised operating system, administrator or malicious installer. Only run the verified release on a trusted system. If setup or removal fails, keep the shortcut and review the terminal message.

## Existing local vault preview

If you created a preview record in an earlier beta, use **Check compatibility** to verify it. New previews are no longer offered in the panel. **Remove local vault → Confirm removal** deletes the preview file even if decryption is unavailable. It leaves your books, positions, Unabridged data and shared system keys alone. Local file removal cannot erase backups or revoke a remote session.

The backend uses systemd-creds with the current user, host and TPM2. Only recognized user-scoped host + TPM2 formats are accepted. It verifies a round trip before saving ciphertext in a private file at `$XDG_DATA_HOME/bookside/vault/local-v1.cred` (normally `~/.local/share/bookside/vault/local-v1.cred`). The backend passes data through pipes and only sends status messages to Decky. No decrypted record is cached. The vault is optional and independent of local playback. There is no KWallet dependency.

**No Amazon sign-in or token import.** The preview is restricted to generated data. [systemd user credentials](https://www.freedesktop.org/software/systemd/man/latest/systemd-creds.html) protect the record at rest but other programs with the same user privileges could request decryption. Do not use the preview to store account credentials.

## Playback

Put your playable M4B or M4A files directly in `~/Audiobooks`. Select a title in **My Library**. Requires compatible GStreamer audio plugins. Bookside can also list compatible completed downloads in the local Unabridged cache. Progress is local. The optional Native Setup installs a separate third-party app and is unnecessary for standalone playback.

This beta is experimental. The library panel still needs testing on SteamOS.
