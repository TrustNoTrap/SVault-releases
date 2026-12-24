# Svault Privacy Policy

**Effective date:** 2026-12-24

Svault ("the app", "we", "us") is an encrypted file explorer for Windows,
macOS, Linux, Android and iOS. This policy describes how the app handles
information. It applies to the app on every platform.

## Summary

Svault does not collect, transmit, sell or share personal information. There
are no accounts, no analytics, no advertising, no tracking and no crash
reporting. Vaults, file names, file contents and settings stay on your device.

## Information stored on your device

To do its job, Svault stores the following locally on your device:

- the vaults and loose `.svault` files you create, import or open, and the
  encrypted files inside them;
- app settings and preferences;
- copies you explicitly export or save to a location you choose.

This information is not sent to us or to anyone else. Removing the app deletes
its app storage; copies you saved elsewhere (including vaults in your Files or
Documents folders, or backups made by your device) remain until you delete
them.

## Network access

Svault works offline. The only network request the app makes is the optional
**Check for updates** button in the About screen, which asks the public GitHub
API (`https://api.github.com`) for the latest published release version so it
can compare it with the installed version. That request does not include any
vault, file, password or usage information. Like any web request, GitHub
receives standard technical data such as your IP address, user agent and the
time of the request, which GitHub processes under its own privacy statement.

If you choose **Copy link** or open a release link, your browser or the
receiving app handles that page; we do not receive anything from it.

## Files and permissions

Svault only reads or writes the files and folders you choose through the
system file picker, files shared to the app by another app, or files inside
its own app storage. On macOS, features such as emptying the Trash ask the
operating system for access and rely on the permissions you grant in System
Settings.

## Encryption

Vaults and loose `.svault` files are encrypted on your device with AES-256-GCM
(or ChaCha20-Poly1305 when selected by the vault format) and keys derived with
Argon2id. Encryption keys stay in the Rust backend and are never shown in the
interface. We do not operate a key-escrow or recovery service: if you lose a
vault password and have not created a recovery key, the vault cannot be
recovered by us.

## Data sharing and sale

We do not sell, rent or share information. We do not use third-party
advertising, analytics or tracking SDKs. The app does not request the
Advertising Identifier (IDFA) and does not track you across apps or websites.

## Children's privacy

Svault is a general-purpose utility and is not directed to children under 13.
We do not knowingly collect personal information from anyone, including
children.

## Changes to this policy

If this policy changes, the updated version will be posted at this URL with a
new effective date. A material change will also be noted in the app's release
notes.

## Contact

Questions or privacy requests can be raised through the public issue tracker:
<https://github.com/TrustNoTrap/SVault-releases/issues>.

Please do not attach real vault files, passwords or other sensitive data to a
public issue.
