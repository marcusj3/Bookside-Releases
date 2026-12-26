<p align="center">
  <img src="artwork/wide.png" width="920" alt="Bookside — a gamer wearing purple headphones reads a book overlooking San Francisco">
</p>

# Bookside 1.2.0 for Decky Loader

Listen to audiobooks while gaming on SteamOS. Bookside puts your library, chapter progress, transport controls and game/book mixer in the Quick Access sidebar. The project targets x86-64 SteamOS handhelds and was developed with a Legion Go S.

**Download audiobooks for offline listening directly from My Library.** With the optional Audible US service connected, you can browse your library, download a book and play it in Gaming Mode without opening Unabridged.

[Browse the five Steam graphics](artwork/) · [Download the artwork ZIP](artwork/Bookside-Artwork.zip)

## Install in Gaming Mode

With Decky Loader installed, open **Decky Settings → Developer → Install Plugin from URL** and enter the stable ZIP URL.

```text
https://github.com/marcusj3/Bookside-Releases/raw/main/stable.zip
```

Alternatively, get **Bookside-1.2.0.zip** from the [1.2.0 release](https://github.com/marcusj3/Bookside-Releases/releases/tag/v1.2.0) and install it through Decky. GitHub's automatically generated source archives are not Decky plugins.

## Design and cleanup

Bookside 1.2.0 gives the player, mixer and library a consistent violet theme. The controls you use while gaming stay together, and diagnostics stay out of the way until you open them.

- **Native player** keeps My Library and Stop below the player, even with long titles. Sync now is back in the upper right. Adjust playback speed from 0.5× to 2× in 0.1× steps on supported systems. Bookside remembers your speed and recalculates the chapter and book time remaining.
- **My Library** keeps Back to player and Refresh at the top as you scroll. Use Scan device for local files or Refresh Audible for the online library and a local scan.
- **Audio mixer** puts Reset balance under the sliders. It restores a 50/50 balance and both individual volumes to 100%. The game selector handles long names and shows when there’s no game audio.
- **Performance & settings** shows live resource usage and headphone options. Bookside checks performance while the readings are visible. The panel skips legacy service reports, media counters and routine storage tests.

## Upgrade to 1.2.0

Open **Bookside → Check for updates**. Finish any transfers, stop playback, choose **Install 1.2.0** and confirm in Decky. Users on stable 1.1.0 or the 1.1.1 betas can update directly. No Desktop Mode service update or new sign-in is needed for this release.

If you use an Audible US service older than the one shipped with 1.1.0, open **Bookside Audible US → Update service in place, keep sign-in** in Desktop Mode. Local playback requires no service.

## Download an audiobook

1. With the optional Audible US service set up, open **Bookside → My Library → Refresh → Refresh Audible**. Turn off **Downloaded only** to see books that aren't on your device.
2. Stop playback and close the player. Select the **↓ Download** icon beside an eligible title marked **Not downloaded**. Bookside handles one book at a time.
3. Keep Bookside loaded while the transfer runs. The progress bar shows an estimate when the book's duration is known. Wait for the completion message.
4. Select **Play offline** or **Resume**. Bookside saves the audio in `~/Music/Libation/Books`. You can use **Downloaded only** to find it later without a network connection.

The trash icon moves the local copy to system Trash after confirmation. Your Audible library and saved progress stay intact.

## Listen offline

Put playable M4B, M4A or MP3 files in `~/Audiobooks`, `~/Music/Libation/Books` or `~/Libation/Books`. Open **My Library** or choose **Refresh → Scan device**. Without the Audible service, **Refresh** scans local files directly. Local playback requires no account. Chapter navigation depends on the file's metadata.

- **Playback** shows chapter progress and offers 30-second skips. Bluetooth controls depend on SteamOS routing and headset support.
- **Mixer** adjusts book and game levels independently. Reset centers the balance and restores both levels to 100%. Hardware buttons control master volume.
- **Remove download** shows the title before moving the selected local audio file to system Trash. To reclaim space, permanently remove it from Trash in Desktop Mode.
- **Optional Audible US** uses an unofficial integration. For matched editions, **Sync now** compares bookmark timestamps, including intentional rewinds. Allow time for the phone to sync. Avoid simultaneous playback on both devices.

## Privacy and updates

The optional service runs under a separate identity with a TPM-protected key. Apps running as your SteamOS user can request supported service operations. Keep login links, diagnostics and your library private. Version 1.0 stops copying raw third-party errors and book IDs into new worker diagnostics. Updating does not erase old records.

The first installation relies on HTTPS and your trust in this repository. Later in-panel installs verify signed version metadata and the package checksum. Stable builds use the stable feed. The [beta ZIP](https://github.com/marcusj3/Bookside-Releases/raw/main/beta.zip) is for testing prereleases when available. Both feeds currently offer stable 1.2.0. After installing 1.2.0, Bookside follows the stable feed. To test a future beta, install the beta ZIP when a prerelease is available.

<details>
<summary>Earlier 1.1.1 beta changes included in 1.2.0</summary>

## Performance & settings · 1.1.1-beta.7

Open **Performance & settings** for live resource usage, headphone settings and any playback issues that need attention. The controller hints and troubleshooting messages now use the same name.

## Slimmer compatibility panel · 1.1.1-beta.6

**Compatibility & performance** keeps live performance readings and headphone settings. Missing playback or mixer tools, an idle Bluetooth bridge and an unmigrated library appear only when relevant. The old media counters, player list and service version report are gone. Opening the panel no longer reads service logs or writes a storage probe. Download errors still include targeted diagnostics. No Desktop Mode service update is needed.

## Update and compatibility spacing · 1.1.1-beta.5

**Check for updates** and **Compatibility & performance** now share the player's 12-pixel spacing. Update notices, installation controls and the expanded report each have their own space. No Desktop Mode service update is needed.

## Native player spacing · 1.1.1-beta.4

The player and its buttons now share a single layout. **My Library** and **Stop** stay below the card as its content changes. No Desktop Mode service update is needed.

## Player, My Library and performance · 1.1.1-beta.3

The player and library share a violet theme. **My Library** and **Stop** sit together below playback. **Audio mixer** groups the three sliders, with lavender for your book and gold for the game.

**Reset balance** restores 50/50 balance and both volumes to 100%. It dims at the defaults. Open **Game audio** to see full source names. With no game audio detected, book volume remains available.

**Back to player** stays at the top as you browse. The controller's Back action closes refresh options first, then returns to the player. In **Refresh**, choose **Scan device** for an offline scan or **Refresh Audible** to update the catalog and rescan files. Without the Audible service, Refresh scans the device directly.

All titles use the same dark cards. Playable titles have lavender playback text and a separate remove icon. Titles without local audio show their download status and arrow.

Open **Compatibility & performance** for player CPU, player RAM, backend RAM and Audible service RAM. CPU needs two samples, so the first reading can take a few seconds. Select **Compatibility & performance** again to collapse the report.

Player and backend performance checks run only while the readings are visible. The download progress area checks only service RAM while visible. No Desktop Mode service update is needed.

## Native player polish · 1.1.1-beta.2

The native player now groups the speed controls below playback without a divider. The plus and minus icons are thinner, and the chapter and book countdowns use softer colors and fixed-width digits. Playback and sync behavior are unchanged. No service update is needed.

## Native player speed and sync · 1.1.1-beta.1

Open a book and use **−** or **+** below the playback controls to adjust speed from 0.5× to 2.0× in 0.1× steps. Press the displayed speed to reset to 1.0×. Bookside remembers one setting across books. Speed control uses GStreamer's scaletempo for pitch correction. If that element is missing, normal playback remains available.

Chapter and book countdowns show listening time at the selected speed. The progress bar, saved position, Audible sync and 30-second skips follow the original recording.

**Sync now** stays in the upper-right corner while a book is open. If the book is unmatched, stop playback, select **My Library → Refresh Audible** and reopen the matching edition. Bookside remembers verified local file matches across restarts. It won't sync based on a title alone.

</details>

## Live memory readings · 1.0.1-beta.6

Open **Check compatibility** to see the native player, Bookside backend and Audible service separately. The download progress area also shows service RAM. Readings refresh every three seconds while these views are open. No Desktop Mode service update is required for this change.

The player and backend show resident memory, including shared pages. The service shows current memory charged to its active systemd instances, including temporary files. The 8 GiB limit per instance is a ceiling. Steam's shared interface is excluded. The figures can overlap, so adding them together will not give an exact total. **Idle** indicates no active usage detected. A dash means the reading is unavailable.

## Offline cover art · 1.0.1-beta.5

Close My Library and finish any active transfers. In Desktop Mode open **Bookside Audible US → Update service in place, keep sign-in**. Approve the update, then return to **My Library → Refresh Audible**. The update preserves the current sign-in and TPM key.

Refresh requests missing 500 × 500 JPEGs for the whole library, including books without downloaded audio. Bookside contacts Amazon's image server directly with each missing image ID. The server sees your IP address and the requested image IDs. Bookside sends no login tokens, cookies, titles or email with these requests.

The library remains usable while the cache fills. The status shows progress and then the MiB of cached artwork for matching titles with cover IDs. Missing or invalid covers can retry next refresh. Valid files remain in `$XDG_DATA_HOME/bookside/covers-500` (normally `~/.local/share/bookside/covers-500`) when you remove downloaded audio. Existing imported artwork remains a fallback. The cache does not store the Audible catalog or audio.

## Continuous library browsing · 1.0.1-beta.4

**My Library** now scrolls continuously. Search for a title, author or series and use **Downloaded only** with any sort. Covers load as you scroll. Resume shows the percentage of the whole book when its duration is known.

- **Recent** groups saved positions and imported listening dates by Today, This week (Monday onward), This month, Last 3 months, Last 6 months, This year, Older and No listening history. Each book appears once. A missing date can mean history is unavailable. Bookside marks new local completions as Finished.
- **Title** groups classic cards by initial.
- **Author** sorts by the first credited author's surname. Expand or collapse authors with two or more matching books. Single books keep their author on the card.
- **Series** opens one collection at a time and shows the reading order supplied by Libation, including decimal numbers. For books in multiple series, Bookside uses the first listing. Counts reflect matching books in your library. Books without series information appear under No series.

**To enable series on an existing installation**, close My Library and wait for active tasks to finish. In Desktop Mode open **Bookside Audible US → Update service in place, keep sign-in**. Approve the update, then select **My Library → Refresh Audible** in Decky. The update keeps your sign-in and TPM key. The other views work with the previous service. Refresh Audible loads metadata for the current plugin session.

## Library sorting · 1.0.1-beta.3

In **My Library**, choose **Recent**, **Title** or **Author**. Bookside highlights your choice, remembers it on this device and returns to the first page while keeping search and **Downloaded only** active.

**Recent** uses the newest known listening time, even for rewinds and completed books. Books without a listening date follow in title order. A library refresh does not fetch phone listening times for every title. **Author** uses the displayed name, with unknown authors last. Use **Refresh Audible** to load available authors if needed.

## Simpler compatibility checks · 1.0.1-beta.2

Update from beta.1 with **Bookside → Check for updates**. The compatibility report skips the old TPM storage, service preview and vault tests. It no longer shows setup or removal buttons for those tests. Your saved session, TPM key, preview files and existing Desktop shortcuts stay in place.

If **Bookside Audible US** is missing from your Desktop, open **My Library** and scroll to **Create Audible US shortcut**. This one-time option disappears once the shortcut exists. Use the Desktop shortcut for sign-in, service maintenance or sync settings. No Desktop action is needed for this update.

## Decky-only player · 1.0.1-beta.1

Open **My Library** to play a book. Bookside no longer launches a Steam app or installs Unabridged, controller templates or Steam artwork. The native player, game mixer, Bluetooth controls and optional Audible US service remain. No service update is required when coming from a fully updated 1.0.0.

**Install this beta** through **Decky Settings → Developer → Install Plugin from URL**. Use the address below once to leave the stable channel. Future beta checks work from Bookside. Stable 1.0.0 stays available at the stable ZIP address.

```text
https://github.com/marcusj3/Bookside-Releases/raw/main/beta.zip
```

### Optional one-time library migration

If your books are already in Bookside's normal audio folders, leave them there. The migration is for the previous player's active library.

1. Stop playback and close Unabridged. Select **Bookside → Check compatibility → Create library migration shortcut** if it appears.
2. In Desktop Mode, open **Bookside Library Migration**. Check the file count and storage requirement. The helper copies the active account's indexed audio, covers, chapters, positions and library metadata into Bookside storage. It keeps your existing Bookside bookmarks and does not import the old account credentials.
3. Leave the originals in place. Choose **No** at the separate app removal prompt if you want to test the copy first. Refresh **My Library** and check a book, its cover, chapter and position. Reopen the helper to retry cleanup.
4. Only after confirmation, the helper moves the recognized old app and matching desktop menu entry to system Trash. The original library and account data remain on disk. Steam shortcuts are untouched. Remove the old non-Steam entry manually if you no longer want it.

The imported library lives under `$XDG_DATA_HOME/bookside/imported`, normally `~/.local/share/bookside/imported`. Keep enough free space for a second copy of the indexed audio. Linked files and incomplete or changed copies can stop migration. The helper will not overwrite a previous import.

## Earlier release notes

The following entries describe earlier builds. Use the upgrade steps above for 1.0.

## Compact trash icon · alpha.64

Downloaded books share one white background across the title and trash icon. The smaller icon stays centered beside long titles and turns red on focus. Its 40 × 40 touch target keeps removal easy to select. Update through Decky. No service changes are needed.

## Seamless white row · alpha.63

Steam draws its own border and rounded corners on buttons, so after the white was extended the remove button read as a small box beside the card. Its border, shadow and seam-side rounding are now suppressed, the card's seam side is flattened, and only the row's outer ends stay rounded, making card and remove button one continuous bar. Plugin update only; the service is unchanged.

## White row and black trash icon · alpha.62

The white background behind a downloaded book stopped short of the remove button, which sat transparent with a gray icon on the dark row. The remove button now carries the same fill as the book card, the two run flush across the full row with no gap, and the trash icon is near-black for contrast on the light background. Plugin update only; the service is unchanged.

## Removal explains itself · alpha.61

While any player is open, even paused, the remove and download buttons did nothing, with no message: the buttons were silently disabled and the guard returned without a word. The buttons now respond while a player is open: removal opens its confirmation with the reason shown and Move to Trash held until playback stops, and a download attempt says to stop or close the player first. Plugin update only; the service is unchanged.

## Progress bar fill fix · alpha.60

Steam's progress bar takes its position on a zero-to-one-hundred scale, not zero-to-one, so alpha.59's bar was drawn at a fraction of a percent while the byte count and percentage beside it were correct. The bar now fills with the same number the text shows. Plugin update only; the service is unchanged.

## Download progress bar · alpha.59

Downloads now show a live progress bar instead of a static message. While a download runs, the service publishes the staged byte count every two seconds, the panel polls it on a second lightweight connection that never waits for the run lock, and the bar fills against an estimate computed from the book's length at High quality, showing gigabytes staged, the estimated total and a percentage. Books without a known length show an indeterminate bar with the byte count. The socket accepts a second connection for these polls, and the record the service publishes is deleted with the staging when the run ends. Deploy with the in-place service update.

## Eight-gigabyte High-quality budget · alpha.58

With 32 GB of RAM, downloads now request High audio quality and the staging budget grows to eight gigabytes: a 7.5 GB RAM-backed mount for the two copies of a book plus the runtime, under an 8 GB service memory ceiling, with the per-file delivery cap raised to 4 GB. A 60-hour book at High quality is about 3.5 GB per copy, so this covers the longest titles in existence at full quality. The mount consumes only live data during a download and releases it when the run ends. Deploy with the in-place service update.

## Six-gigabyte download budget · alpha.57

The alpha.56 run proved the enlarged staging works: the download ran a full minute at roughly two gigabytes before Libation again reported no space, because this title at the default High audio quality needs over three gigabytes per copy and staging holds two copies at once. With 32 GB of RAM available, the service's staging mount rises to 5.5 GB and its memory ceiling to 6 GB, and downloads request Normal quality, Audible's classic audiobook bitrate, which keeps even the longest titles around one to two gigabytes per copy. The per-book delivery cap rises from 512 MB to 2 GB per file so the largest books can reach the library. Deploy with the in-place service update.

## Staging space fix · alpha.56

Libation's own error line, captured by alpha.55's breadcrumbs, named the final blocker: No space left on device while writing the downloaded book. SteamOS keeps the service's state directory on a small, nearly-full system partition, separate from the 463 GB home partition the panel checks, so both staging locations failed: the 768 MB RAM mount first, then the state directory. Downloads now stage again in the service's private RAM-backed mount, enlarged from 768 MB to 2048 MB, and the service memory ceiling rises from 1536 MB to 2048 MB so large books are not killed mid-decrypt. A tmpfs consumes only what is actually written and releases it when the run ends. Any residue from the earlier state-directory staging is wiped on the next download and on removal. Deploy with the in-place service update.

## Libation's own error lines in the record · alpha.55

The alpha.54 run confirmed downloads now stage on disk (the newest run's memory peak fell from about 900 MB to 483 MB) while the decrypt still fails quietly. After each download the worker now copies Libation's last three error log lines into the private breadcrumb record, so the Diagnose last service runs dialog names the exact reason a title refuses to decrypt, straight from Libation. Deploy with the in-place service update.

## Downloads stage on disk · alpha.54

Downloads previously staged the encrypted book and its decrypted copy on a RAM-backed mount capped at 768 MB alongside the extracted Libation runtime, so larger books hit the ceiling mid-decrypt; Libation treats a full disk as a non-fatal retry, leaves the encrypted file and exits cleanly, which the panel reported as protected. The staging folder now lives on real disk inside the service's private state directory, wiped before and after every run and guarded against symlinks, while the RAM mount keeps only the runtime. Service removal also cleans any staging residue. This explains why every failed download peaked near 900 MB and why a persistent app on disk decrypted the same title. Deploy with the in-place service update; no unit changes.

## Classic decryptable format preferred · alpha.53

Unabridged decrypts the same titles this service could not, because it is a persistent install with one-time device and decryption state on disk, and it requests the classic audio format. The service now keeps Widevine enabled for titles that need it but requests the classic decryptable format by default instead of the xHE-AAC stream, whose decryption needs one-time state the stateless service cannot keep between runs. Deploy with the new in-place service update.

## In-place service update · alpha.52

The Bookside Audible US desktop shortcut gains Update service in place, keep sign-in: it atomically replaces the service worker, the progress helper and both unit files without removing the sealed key, the session or any settings, then reloads the daemon and restarts the socket. No Libation download and no browser sign-in; one sudo password replaces the full remove-and-reinstall for every future service change. A running service task refuses the update so nothing is interrupted, and both payloads are hash-verified before any file is touched, so a bad update fails closed. The worker itself is unchanged from alpha.51.

## The reply the panel threw away · alpha.51

Every spoken service answer to a download — busy, download, scan, protected — was sent without the trailing newline the panel reads until, so the panel hit the connection's end first and reported every answered error as a closed request. The panel now accepts a reply the service finished without the newline, and the service adds it for future runs. Library refresh reads to the end of the stream, which is why it always worked. A real-socket test covers the panel side. Plugin update only; the service does not need to be reinstalled.

## Widevine decryption for downloads · alpha.50

The alpha.48 downloads exposed the last layer: Libation downloaded the book fully but left it encrypted, because newer Audible titles are delivered as xHE-AAC with Widevine DRM, and Libation only decrypts that when Use Widevine DRM is enabled. The service's download profile now enables Widevine and requests the xHE-AAC stereo codec, so those titles decrypt to playable M4B. Titles that require hardware-backed DRM (Dolby Atmos and spatial audio) still cannot be decrypted by any desktop software and will keep reporting as protected. This changes the service worker, so it needs the Desktop Mode remove and reinstall to take effect.

## Removal whitelist fix · alpha.49

Fixes removal of the Audible US service failing with error US33: alpha.47's worker breadcrumbs added a last-run file to the service's private state directory, which the removal whitelist did not know about, so the tamper check refused every removal and left the service installed. The whitelist now accepts the file and removal cleans it. A regression test covers the private state directory, which earlier tests never reached. Plugin update only; the service worker is unchanged.

## Download fix: the pre-created books folder · alpha.48

Fixes the download failure the alpha.47 breadcrumbs exposed: Libation creates the configured books directory the moment any command loads its settings, so the service worker's own folder creation raised FileExistsError and every download died right after the account check. The worker now accepts the already-existing folder. The download test now reproduces Libation's folder creation, a bug this exact shape had shipped since the first download build. Refresh was never affected. This changes the service worker, so it needs the Desktop Mode remove and reinstall to take effect.

## Worker breadcrumbs · alpha.47

The Libation service worker now records its own progress through every step of a run — request received, lock, account check, scan, download command, files found, response written — plus the line number of any failed safety check, into a private state file that only the Diagnose last service runs dialog can read as the administrator. One download attempt followed by that dialog will now name the exact step where a silent failure happens. No titles or account data are recorded. This changes the service worker, so it needs the Desktop Mode remove and reinstall to take effect; the previous worker (alpha.42 to 46) is still accepted and shown as its own generation until then.

## Diagnose dialog fix · alpha.46

Fixes the Diagnose last service runs entry in the Bookside Audible US desktop shortcut, which failed immediately with a generic setup error because the launcher passed the signed script as bytes in a text-mode pipe. The sudo prompt is now announced in the terminal like every other action, waits up to five minutes for the password, and reports its error code if the root side refuses. Plugin update only; the service does not need to be reinstalled.

## Elapsed time and desktop diagnosis · alpha.45

When a download is closed or interrupted and the panel cannot read the system journal, the failure message now says how many seconds the request ran before the service died, which separates a mid-run kill from an immediate rejection. The **Bookside Audible US** desktop shortcut gains **Diagnose last service runs**, which reads the service's own lifecycle records as the administrator and shows them in a dialog, no terminal needed. Only unit lifecycle verdicts are shown; the service never logs titles or account data. This changes the plugin and installer only; the service does not need to be reinstalled.

## Service exit reasons in the panel · alpha.44

When the service closes or interrupts a request, the failure message now includes systemd's own verdict for the service's last run, such as *exit-code*, *oom-kill* or *timeout*, so the cause shows in the panel without a Desktop Mode terminal. **Check compatibility** gains a matching *Service last exit* line after a request has run. Only unit lifecycle verdicts are read; no titles, logs or account data leave the journal.

## Download diagnostics in the panel · alpha.43

**Check compatibility** now ends with four download lines instead of two, so diagnosing a download problem no longer requires a Desktop Mode terminal. The service worker's release is identified directly, telling you when it is current or naming the alpha it came from with reinstall advice. A live line shows whether a Libation service task is running, which is what blocks new requests while an earlier download is still finishing server-side. The service's time window and the writable storage line remain. This update changes the plugin only; the service does not need to be reinstalled.

## Busy service answers clearly · alpha.42

A download request that arrived while another Libation task was still running used to close the service connection without any reply, which the panel reported as an unexplained service closure. The service now answers with a busy code, and the panel says a Libation task is already running and to wait a few minutes, then **Refresh Audible** and check whether the book appeared in My Library. This also covers the case where an earlier download is still finishing server-side after the panel stopped waiting: the file can still land in Music/Libation/Books, so refresh before pressing again. One service reinstall is needed for the new worker.

## Download protocol fix · alpha.41

Downloads never actually reached Libation: the download command was one character shorter than the fixed request length the service reads, so the first character of the book ID was consumed by the command field and the service rejected the request and closed the connection. On SteamOS the abrupt close also reset the connection, which the panel reported as an interrupted download about a second after pressing the button. The command is now the same length as every other service request, and a new end-to-end test drives the real worker and the real client over a real socket, including a client that pauses mid-stream, so a protocol mismatch can no longer hide behind idealized test data.

**One more service reinstall is required.** Open **Bookside Audible US** in Desktop Mode, remove and install again, then **Refresh Audible**. The compatibility check reports an older version until this is done. If a download is interrupted and the panel says a service task is still running, wait a few minutes for it to finish before trying again.

## Download-ready service check · alpha.40

The compatibility line no longer requires the installed Libation service worker to match this plugin byte for byte. It now reports **ready for downloads** whenever the installed worker understands download requests and the service unit allows the longer run, so a service installed from alpha.37 or later keeps working after plugin updates that change unrelated parts of the worker. Only a service from before alpha.37 is reported as older, and a service reinstall in Desktop Mode is still needed once if the check reports an older version.

## Download diagnostics · alpha.39

Every download failure now says what went wrong instead of a generic storage, connection and service check. The plugin compares the installed Libation service worker with its own bundled copy, so a download attempt against an older service says to remove and reinstall **Bookside Audible US** in Desktop Mode. Failed connections, interrupted transfers, missing storage space, an existing file and service changes each have their own message, and a download that runs out of time is stopped and reported. **Check compatibility** now ends with two download lines: the service state (not installed, ready, or older version) and whether `Music/Libation/Books` is writable with free space shown.

Updating the plugin through Decky does **not** update the Libation service. If a download says the service is older than the plugin, reopen **Bookside Audible US** in Desktop Mode, choose **Remove service, sealed key and local account**, then install again and **Refresh Audible**.

## Downloads accept every listed Audible ID · alpha.38

In alpha.37 the download button only worked for titles confirmed by the most recent **Refresh Audible** in the same plugin session, so books listed from the cached Unabridged library were refused with *This title has no confirmed Audible ID to download*. Any listed book with a ten-character Audible ID can now be downloaded. The isolated service scans your account during the download and only liberates a title the signed-in account owns, so an unlicensed book fails with a short explanation instead of a partial file. After a restart, press **Refresh Audible** once before downloading.

## Download from Audible · alpha.37

The download button beside a **Not downloaded** book is now active when the Audible US service is set up. Select it to download that one book through Libation into `~/Music/Libation/Books`. The panel shows a note while the download runs and refreshes My Library when it finishes. The file keeps its Audible ID in brackets, so the usual local matching and playback apply, including the trash icon for removal.

**Existing service installs must be updated once.** Open **Bookside Audible US** in Desktop Mode and choose **Remove service, sealed key and local account**, then install again. The service unit now allows a longer run for full-book downloads, so an install from alpha.36 or earlier cannot accept download requests. Your books and bookmarks are not affected by removing the service.

One download runs at a time. Stop playback and close the player first. The isolated service scans your library, requests only the selected title from Audible, and streams the finished audio file back to the plugin, which writes it to your folder. The service itself never writes to your home directory. Books that use protection Libation cannot remove, or that exceed the service's temporary storage cap of about 600 MB, fail with a short explanation instead of a partial file. Progress sync checks pause while a download runs.

## Remove a local download · alpha.36

Stop playback and close the player. In **My Library**, choose the trash icon beside a downloaded book. Check the title and choose **Cancel** or **Move to Trash**. This moves the selected audio file, including files you added yourself, to system Trash. Bookside keeps your bookmark and leaves Audible unchanged. A local-only title disappears from the list after removal.

Restore the file from Trash in Desktop Mode and refresh My Library to bring it back. Disk space is reclaimed when you permanently delete the file from Trash. If the system trash command is unavailable, Bookside will not permanently delete the file.

## My Library · alpha.35

Books marked **Not downloaded** now show a disabled download icon. It is a visual placeholder and does nothing when pressed. Books on your device keep their Play or Resume controls.

## Borderless sync icon · alpha.34

The **Sync now** arrows turn mint green when focused, without a surrounding box. Update through Decky. No service changes are needed.

## Sync now · alpha.33

If two-way sync already works on alpha.32, update in Decky. No Desktop Mode changes are needed.

With a matched local audiobook open, select the circular arrows in the upper right of **Native player**. **Sync now** compares the last update times and applies the newer bookmark, even after a rewind. Playback stays paused or playing as it was. Reconnect first after offline listening. If you changed devices, allow time for the phone to sync before pressing the arrows.

When Bookside detects more than five seconds of system sleep during synced playback, it pauses and preserves the bookmark's original time. Select **Sync now** before resuming to pick up changes from your phone.

## Two-way Audible US sync · alpha.32

1. Stop the player and install the beta through Decky. In Desktop Mode, open **Bookside Audible US → Update Audible progress sync** and approve the SteamOS administrator prompt. This updates the isolated service in place and keeps the current sign-in and TPM key. For first-time setup, follow **Audible US via Libation** below, then reopen the shortcut and choose **Enable automatic Audible progress sync**.
2. Pause your book on your phone and give Audible time to sync. Back in Gaming Mode, open the same downloaded title in **My Library**. Use **Refresh Audible** if you need to restore a missing ID match. The library list shows local progress until you open the book.
3. Bookside checks the cloud once at playback start. The most recently updated bookmark wins, even after a rewind. Ties keep your local position. Look for **Audible · resumed from cloud** when the phone wins. Use **Sync now** to check again while the book is open.
4. Pause or stop on the Legion and wait for **Audible · position confirmed** before resuming on your phone. An intentional local rewind can replace a position further ahead after a successful cloud lookup. The helper checks again for concurrent changes before writing. The check and write are separate, so avoid playing on both devices at once.

Sync is optional. Bookside requires an explicit matching Audible ID, a verified library entry and a compatible recording duration. Title-only matches stay local. The cloud check waits up to 12 seconds. If offline or unable to verify a position, the player resumes locally. Without a verified read the upload retains the previous protection against moving Audible backward. Failed uploads can retry on pause, stop or a successful **Refresh Audible** in the same plugin session. Pending retries are in memory. Local bookmarks survive restart. Accurate device time matters. Finishing a book does not upload a reset to zero.

The isolated service uses Libation’s account libraries and an unofficial Audible interface. For progress reads it returns only position, duration and update time. Writes return a status. Other apps under your SteamOS user can request progress reads and writes while enabled. No continuous cloud polling runs. To disable, stop playback and choose **Turn off Audible progress sync** in the same Desktop shortcut. This does not undo previous writes. For a failed sync, share only the short P-code.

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
