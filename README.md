# Bookside beta for Decky Loader

An unofficial SteamOS audiobook player for local M4B, M4A and MP3 files. This repository publishes the packaged beta and signed update metadata. An optional Libation setup supports US library metadata and one-way progress sync. No Audible downloads are included.

## Install in Gaming Mode

1. In Decky settings, open Developer → Install Plugin from URL.
2. Enter the following direct ZIP URL and review the installation prompt. This beta replaces any installed Bookside version.

```text
https://github.com/marcusj3/Bookside-Releases/raw/main/beta.zip
```

## Update from Bookside

Starting in alpha.15, select **Bookside → Check for updates** while listening. This checks signed version information only. If a newer beta is available, stop offline playback or close Unabridged when ready. Select **Install** beside the offered version to download and verify the ZIP, then review Decky’s confirmation prompt. Pausing alone keeps the player running. On alpha.14 and earlier, stop playback before checking. If your Decky version does not support the prompt, use the installation URL again.

The first installation relies on HTTPS and your trust in this repository. Subsequent in-panel checks verify a signed version and SHA-256 digest with the public key bundled in the installed plugin. Bookside stages the verified ZIP locally and passes the digest to Decky. The update check contacts GitHub without account credentials or library details.

## Progress sync compatibility · alpha.31

After updating in Decky, stop playback and open **Bookside Audible US** in Desktop Mode. Select **Update Audible progress sync** and approve the SteamOS administrator prompt. This replaces the isolated worker and helper in place, preserving the TPM key and account. If sync has never been enabled, choose **Enable automatic Audible progress sync** instead.

Return to Gaming Mode, start a matched local book, play beyond the previous phone position and pause. Wait for **Audible · position confirmed**. The update supports Audible timestamps with or without a time zone and recognizes whole-second book durations when milliseconds are missing. Ambiguous positions still block writes. If sync fails, share only the short P-code shown in Bookside. No account details, request data or logs are needed.

## Audible US progress handoff · alpha.30

Experimental, off by default. This sends a local listening position to Audible. It does not pull the phone’s position into Bookside. Live sync still needs testing on SteamOS.

1. Stop playback and install the beta. If you already use **Refresh Audible**, keep your existing service. Otherwise complete **Audible US via Libation** below first.
2. In Desktop Mode, open **Bookside Audible US** and choose **Enable automatic Audible progress sync**. Approve the service update with your SteamOS sudo password. It retains the current TPM key and sign-in. If you need the shortcut, use **Bookside → Check compatibility → Create Audible US shortcut**.
3. Back in Gaming Mode, select **My Library → Refresh Audible**. Start a full book with a matching Audible ID in its filename or book folder. Title-only matches remain local. Look for **Audible · sync on pause or stop**.
4. Play past your previous phone position. Pause using Decky or your headphones, or stop the book. Wait for **Audible · position confirmed** before opening that title on your phone. Check the phone’s player position. Avoid simultaneous playback on both devices.

The worker saves your local bookmark first. The isolated US service checks library membership, content ID, runtime and current cloud position. It skips writes when Audible is further ahead or reports a change since local playback started or resumed. A second cloud read verifies the absolute book position in milliseconds. The read and write are separate operations, so a simultaneous phone update can still race. Incorrect device time, a different edition or an unavailable service can prevent sync. Finishing a book does not send a reset to zero.

There is no periodic sync process. Failed requests can retry on pause, stop or a successful **Refresh Audible** in the same plugin session. Pending requests are held in memory. Local bookmarks survive restarting. An unconfirmed write means Bookside could not verify the new position.

The service uses Libation’s account libraries and an unofficial Audible interface. Its local socket accepts a fixed book ID, position, duration and playback start time. Apps running under the same SteamOS user can request position updates while enabled. The service returns a result status to Decky. To disable future writes, stop playback and choose **Turn off Audible progress sync** in the same Desktop shortcut. Disabling does not reverse previous writes.

## Headphone seek test · alpha.29

Start a local book away from either end. Check **Check compatibility → Seek requests**, close Quick Access and double-squeeze, holding the second squeeze for two seconds. Release and check the forward count. Repeat with three squeezes, holding the third, and check the back count.

Bookside follows relative Seek requests from any MPRIS controller in steps of up to five seconds each. Repeated requests keep moving the book. A single request produces one step. There is no automatic timer or fixed playback speed. Paused books stay paused. If the counts stay unchanged, check the last media command. Next and Previous still jump 30 seconds. Some headphones and Bluetooth stacks may send those commands or nothing on a hold.

## Headphone skips · alpha.28

With a local book open, double-squeeze the AirPods stem to skip forward 30 seconds or triple-squeeze to rewind 30 seconds. Bookside treats **Next** and **Previous** from any MPRIS controller as these same jumps within the current book. Paused books stay paused. Single-squeeze behavior and both Bluetooth settings are unchanged.

If a gesture does nothing, check **Check compatibility → Media commands this session** before and after the gesture. Look for **last Next** or **last Previous** to confirm SteamOS forwarded it.

## Bluetooth bridge auto-start · alpha.27

If **Test Bluetooth bridge** gets your headphones working, open a local book, select **Check compatibility** and enable **Auto-start Bluetooth bridge**. Bookside remembers this choice and tries the bridge immediately and on future local playback sessions. Keep **Play as toggle** enabled if your headphones always send Play.

Auto-start is off by default. Bookside only launches the installed mpris-proxy after its media controls register and the bridge appears idle. Pausing keeps the bridge available. Stopping the book, unloading Bookside or disabling auto-start closes the bridge Bookside started. Existing external bridges are left alone. The bridge can forward commands to other players. No SteamOS startup settings change.

## Play as toggle · alpha.26

If each headset press registers as Play even while a book is playing, start a local book, open **Check compatibility** and enable **Play as toggle**. Close Quick Access and press once to pause, again to resume. The setting is off by default and applies immediately across local books until switched off.

This affects Play requests from all MPRIS clients, including other apps. Explicit Pause, PlayPause and Decky controls keep their usual behavior. Diagnostics still show the original command, so **last Play** is expected.

## Bluetooth diagnostics · alpha.25

With a local book open, select **Check compatibility**. Press your headset play/pause control once with Quick Access closed, then check again. **Media commands this session** counts Play, Pause, PlayPause, Next, Previous and Seek requests from all MPRIS clients, excluding Decky’s own buttons. It resets when the player closes. A zero count means no such commands reached the player. The other-player count includes idle media apps.

If Bookside is registered and SteamOS has an idle BlueZ mpris-proxy, select **Test Bluetooth bridge**. This temporarily runs the installed proxy for the current book. It can also forward controls to other players. Retry the gesture and check the count again. Stop offline playback to end the test. The plugin leaves existing proxies alone and installs nothing. A missing proxy does not rule out other Bluetooth routing.

## Headphone controls · alpha.24

Start a local book in Bookside’s native player, close Quick Access and use your headphones’ play/pause control. Press again to resume. Pausing keeps controls available. Stopping the player releases them.

Bookside registers with the SteamOS media session over MPRIS and displays “Bookside” as the track title. It does not publish the book title or path. SteamOS decides where Bluetooth commands go. If nothing happens, close other media players and check **Bookside → Check compatibility** while a book is open. **Headphone controls · registered** confirms registration. Bluetooth routing still depends on the headset and Gaming Mode. Decky controls remain available if registration fails.

## Automatic local matching · alpha.23

Open **My Library** or press **Refresh** after adding compatible audio files. Bookside scans these folders and their subfolders up to ten levels deep, with a combined limit of 30,000 directories and audio files.

- `~/Music/Libation/Books`
- `~/Audiobooks`
- `~/Libation/Books`

The scan reads file names and sizes. It skips hidden files, symlinks, empty files and common temporary names. Let a write finish before refreshing. Bookside does not launch Libation, change audio files, or monitor the folders in the background.

A bracketed Audible product ID (ASIN) in the file name or its book folder takes priority. A file named with just the ID also works. Without an ID, the title must match one library title and one file after case and whitespace normalization. Existing Unabridged downloads take priority for the same ID. Ambiguous files and separate chapter tracks can appear as individual local items. There is no automatic stitching of tracks. Keep file names and folders stable to retain local bookmarks.

**Refresh Audible** fetches the latest library metadata for matching, including after Decky restarts. Local files are still listed without a connection. **Downloaded only** filters for files found on disk. Playback depends on installed codecs. The native player supports compatible M4B, M4A and MP3 files. MP3 uses a whole-file timeline. Embedded MP4 chapters remain supported.

## Audible US via Libation · alpha.22

Optional beta for one US account on x86-64 SteamOS. This uses the third-party [Libation 14.3.4 CLI](https://github.com/LibationOrg/Libation/releases/tag/v14.3.4). It has been tested with synthetic accounts and simulated scans. Live authorization and service installation on the Legion are unverified.

1. In Bookside select **Check compatibility → Create Audible US shortcut**. In Desktop Mode open **Bookside Audible US**. Close games before setup.
2. Disable clipboard history, clipboard sync and screen sharing. If you cannot disable them, cancel. Review the installer prompt. The shortcut verifies a 64 MB package, requests SteamOS sudo approval and creates a separate service identity and host+TPM2 sealed key.
3. Enter your Audible US email in the terminal when asked. Follow Libation's printed link in a private browser window and check the Amazon domain. Only enter your Amazon password and verification codes on Amazon's HTTPS page.
4. Follow the [external sign-in instructions](https://getlibation.com/docs/advanced/command-line-interface). Copy the final browser address directly into Libation's **Paste URL** prompt once. Treat the address like a password. Never send it to anyone. Clear the clipboard, close the private window and terminal, then restore clipboard history if desired.
5. In Gaming Mode open **Bookside → My Library → Refresh Audible**. Leave the panel open during the scan. **Refresh** remains local. No scheduled scans run. Only files already on the device can play. New listings do not download books. Refresh can retry previously failed position updates when sync is enabled.

The login email may appear in a local process listing and the sensitive return address can be visible on screen. Clipboard settings are user-controlled. The isolated worker supplies Libation with a temporary key file path. It checks encryption flags on persisted token fields. Some account metadata, including email, is not encrypted within the service-only profile. The TPM does not protect against an administrator or a compromised active session. Other software under the gaming account can request library metadata while the socket is enabled.

The worker retains the account file under the systemd state directory for `bookside-us-v1`. It stores the sealed key and worker under `/etc/bookside-us-v1` and the verified runtime archive under `/home/.bookside-us-v1`. Runtime extraction, CLI logs, the library database and the raw export are temporary. The plugin holds refreshed titles, authors, durations and product IDs in memory until restart. It combines these with local titles and matches existing downloads by product ID. A failed scan can leave the previous view in place. A successful scan does not guarantee a complete listing.

**Remove the service**

Before uninstalling Bookside, reopen **Bookside Audible US** and select removal. This stops the socket and removes the service files, sealed key, local session and runtime. Delete the desktop shortcut separately. Local removal does not revoke Amazon device registration. Use Amazon's account settings for that. If setup fails, report the US code only. Do not send terminal screenshots, browser addresses or logs.

## Sample cleanup · alpha.19

My Library now shows local audio files and cached Unabridged titles. Manual import and export views have been removed. Refresh scans local storage only.

To delete the alpha.18 examples, open **Bookside → My Library → Remove sample books**. This action appears only if the saved Bookside list contains *Midnight on the Ferry* by Ana Sol or *Signal Hill* by François Bell. It removes just those exact pairs and disappears after success. A list containing only the examples is deleted. Any other rows stay in the original file, outside My Library.

The cleanup leaves audio, bookmarks, Unabridged, TPM tests, the Desktop HTML page and any files in Downloads untouched. Old import files can contain plain-text reading history.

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

Opening My Library or pressing **Refresh** rebuilds a local, in-memory index. The last scan time refers to files on this device. There are no periodic scans or additional on-disk library databases. Bookside uses SQLite when available and an in-memory list otherwise.

Open **Bookside → My Library** in Gaming Mode. Search for a title or author, sort by **Continue listening**, **Title** or **Author**, and turn on **Downloaded only** for offline playback. Select a playable book to start or resume. Stop playback before switching titles. Use **Refresh** after adding books. No service setup is required.

The panel reads the three local audiobook folders and the last local Unabridged library cache. It uses cached authors, small covers and progress when available. A book marked **Not downloaded** has metadata only. Bookside does not fetch books or artwork from Audible. Local progress takes precedence over cached positions.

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

Put your playable M4B, M4A or MP3 files in `~/Audiobooks`. Select a title in **My Library**. Requires compatible GStreamer audio plugins. Bookside can also list compatible completed downloads in the local Unabridged cache. Progress is local. The optional Native Setup installs a separate third-party app and is unnecessary for standalone playback.

This beta is experimental. The library panel still needs testing on SteamOS.
