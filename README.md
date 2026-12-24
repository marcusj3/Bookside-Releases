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

## Optional TPM reboot test

1. Select **Test TPM encryption**. Bookside generates a disposable random sample with a boot marker. It requests user-scoped host + TPM2 protection from systemd-creds and accepts only known user-scoped host + TPM2 format IDs after successful decryption and comparison.
2. Once the first round trip passes, restart SteamOS. Sleep, restarting Steam or reloading Decky will not count.
3. Select **Verify TPM after restart**. Bookside checks the format, decrypts the stored sample, compares its digest and checks that the boot changed. Success removes the file. If verification fails, retry or use **Discard TPM test**.

The only Bookside data kept between boots is a private file containing the encrypted sample and a digest at `$XDG_DATA_HOME/bookside/tpm-test-v1` (normally `~/.local/share/bookside/tpm-test-v1`). No Audible data, passwords or wallet entries are involved. SteamOS may initialize shared host or TPM key material on first use. Bookside never resets the TPM or removes system keys.

This tests systemd's reported credential format and round-trip behavior on a trusted OS. It is not remote attestation. It does not establish isolation from other apps running as your SteamOS user. Software-only and unrecognized formats fail the test. See [systemd-creds](https://www.freedesktop.org/software/systemd/man/latest/systemd-creds.html) and the [systemd credential format constants](https://github.com/systemd/systemd/blob/main/src/shared/creds-util.h).

## TPM availability

Open **Audit wallet security**. No restart is needed for the first four lines. Bookside reads Linux TPM version metadata, checks permissions on the resource manager device, asks systemd to report TPM support and checks the available systemd-creds command options. The check never opens the TPM device directly, creates keys, requests credentials or changes settings.

Direct access can be restricted even when a system service can use the TPM. These checks cannot establish that a vault is protected, that sealing works or that other applications running under the same SteamOS account are isolated. This build does not store account tokens.

## Read-only wallet audit

Restart SteamOS after updating. Open **Bookside → Audit wallet security** before testing storage. Bookside samples the default lock flag once when the plugin loads, keeps the result in memory and shows elapsed time since boot at that moment. Reloading the plugin takes a new sample. Inactive means there was no running Secret Service, so the lock state is unknown.

The audit compares that sample with the current lock flag, identifies known provider executables and checks the display login configuration for KDE wallet hooks. Those hooks cannot prove the cause of an unlock. The provider interface does not attest to a nonempty password or encryption at rest. The audit does not start a wallet, request an unlock, inspect wallet files or entries, or send data over the network.

## Optional storage test

**Check compatibility** stays read-only. **Test secure storage** can start KDE's existing ksecretd service as a transient user unit. It may keep running for the rest of the session. No startup setting is changed. If the default wallet is locked, the system wallet provider may ask you to unlock it. Cancel if unsure. Bookside never asks for a password. The test stops after a cancelled or timed-out request. Dismiss any late dialog. Unlocking may leave your wallet open to other applications until it locks again. Once the default wallet reports unlocked, Bookside uses secret-tool to store and read a random test value, attempts to delete only that entry, then checks for its absence. If cleanup cannot be confirmed, a harmless entry named **Bookside storage test** may remain. The test never needs an Audible login. Success confirms a working round trip only. It cannot establish encryption at rest, app isolation or which provider owns Secret Service.

## Playback

Put your playable M4B or M4A files directly in `~/Audiobooks`. Choose **Downloaded books → Play offline**. Requires compatible GStreamer audio plugins. Bookside can also list compatible completed downloads in the local Unabridged cache. Progress is local. The optional Native Setup installs a separate third-party app and is unnecessary for standalone playback.

This beta is experimental. The in-panel update flow has not been verified on physical SteamOS hardware.
