<p align="center"><img src="icon.png" width="128" alt="Pewee icon"></p>
<h1 align="center">Pewee</h1>
<p align="center">A small, light web browser for the Mac.</p>

Pewee uses WebKit, the engine already in macOS. Tabs you leave go to sleep, so memory goes to the page you're reading.

- **Idle tabs sleep after 5 minutes**, and Pewee aims to keep at most 8 pages loaded. Both can be changed in Settings › Tabs. Pinned tabs, and tabs playing sound or holding typed text, stay awake.
- **Measured once, with 12 Wikipedia pages open:** 758 MB with all 12 awake, 182 MB about six minutes later with one awake.
- **No account needed.**

## Download

**[Download Pewee for Mac](https://github.com/haafisw/pewee/releases/latest/download/Pewee.zip)** (macOS 14 or later, Apple silicon). It is signed with a Developer ID and notarized by Apple.

1. Open `Pewee.zip`.
2. Drag **Pewee** into your Applications folder and open it.

Pewee does not update itself. New versions appear on the [releases page](https://github.com/haafisw/pewee/releases).

## Passkeys

Pewee's code supports WebAuthn through WebKit and macOS's own passkey sheet, including passkeys saved in iCloud Keychain. It needs Apple's `com.apple.developer.web-browser.public-key-credential` entitlement, so passkeys on websites are not available in this version yet.

## Credits

Pewee is built from [Search](https://github.com/driceroland/Search) by Office Commun, under the MIT License (see [LICENSE](LICENSE)). It is a personal project, and is not affiliated with or endorsed by Office Commun. Other components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
