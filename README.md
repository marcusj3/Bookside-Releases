# Bookside beta for Decky Loader

An unofficial SteamOS audiobook player for local M4B and M4A files. This repository publishes the packaged beta and signed update metadata. It does not provide Audible login or downloads.

## Install in Gaming Mode

1. In Decky settings, open Developer → Install Plugin from URL.
2. Enter the following direct ZIP URL and review the installation prompt. This beta replaces any installed Bookside version.

```text
https://github.com/marcusj3/Bookside-Releases/raw/main/beta.zip
```

## Update from Bookside

Close the audio player and select **Bookside → Check for updates**. If a newer beta is available, review the version in Decky's confirmation dialog. You can cancel. Checks happen only when requested. If your Decky version does not support the prompt, use the installation URL again.

The first installation relies on HTTPS and your trust in this repository. Subsequent in-panel checks verify a signed version and SHA-256 digest with the public key bundled in the installed plugin. Bookside stages the verified ZIP locally and passes the digest to Decky. The update check contacts GitHub without account credentials or library details.

## Playback

Put your playable M4B or M4A files directly in `~/Audiobooks`. Choose **Downloaded books → Play offline**. Requires compatible GStreamer audio plugins. Bookside can also list compatible completed downloads in the local Unabridged cache. Progress is local. The optional Native Setup installs a separate third-party app and is unnecessary for standalone playback.

This beta is experimental. The in-panel update flow has not been verified on physical SteamOS hardware.
