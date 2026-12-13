<p align="center">
  <img src="./banner.png" alt="Arpokrat. What we don't have, can't be leaked. Privacy tools that don't need to know who you are." width="100%">
</p>

<p align="center">
  <a href="https://arpokrat.com">Website</a> ·
  <a href="https://arpokrat.com/download">Download</a> ·
  <a href="https://arpokrat.com/protocol/">Protocol</a> ·
  <a href="https://arpokrat.com/docs/relays">Run your own relays</a> ·
  <a href="https://arpokrat.com/blog/">Blog</a>
</p>

## Why Arpokrat

Privacy isn't about having something to hide. It's about choosing what you share, and with whom.

Most apps want your phone number, your email and your contacts before you send a single message. We think privacy should be where every device starts, not a reward for people who know which settings to change. So we build tools that work without knowing who you are: what we don't have, can't be leaked.

The name comes from Harpocrates, the Egyptian god of silence.

## Arpokrat Messenger

A private messenger with a built-in crypto wallet. No phone number, no email, no user ID.

- **No account.** Your identity is created on your device. Contacts reach you through a link, an address or a QR code, one-time or permanent.
- **End-to-end encryption** for messages, files and calls. Double ratchet (SimpleX protocol), with a hybrid post-quantum key exchange (sntrup761) when both sides support it.
- **Less metadata.** A separate message queue for each contact, so a relay can't rebuild your contact list. Every message is padded to the same size.
- **Swiss relays.** Arpokrat's relays for messages, files and calls run in Switzerland, in RAM only, with no IP address logs.
- **Tor built in** (Arti), for messaging and separately for the wallet. When Tor is on and doesn't respond, sending waits instead of going out directly.
- **Calls that hide your IP.** On by default: the call goes through a relay only. If no relay is available, the call is refused rather than placed directly.
- **Your own relays.** Use your own message, file and call servers, profile by profile. [Setup guide](https://arpokrat.com/docs/relays).
- **Device protection.** Encrypted local database (SQLCipher, Argon2id), app passcode, optional Master Password, hidden profiles. A duress code opens an empty decoy profile and wipes the real profile and the wallet.
- **Rust core.** Secrets live in protected memory, wiped after use and kept out of logs.
- **Non-custodial wallet.** BTC, ETH, POL, SOL, TRX, XMR, USDC (Polygon), USDT (Tron). Keys stay on your device. Pay a contact inside the chat, or swap between coins.
- **No Google services needed** for background notifications on Android.
- **SimpleX compatible.** Import a SimpleX Chat export (6.5 to 7.1) and message SimpleX users.

Available on Android 8.0+ and iOS, in 34 languages. Linux, Windows and macOS are coming.

## We hide nothing so you can protect everything

Don't take our word for it. Check.

- **Source code:** [Arpokrat/messenger](https://github.com/Arpokrat/messenger), under AGPL-3.0.
- **Reproducible builds:** build the app yourself and compare it with ours. See [BUILD.md](https://github.com/Arpokrat/messenger/BUILD.md).
- **Signing certificate** of the official APK (SHA-256): 403eb01d75337ac5d8adc694149bb49911f2ec800b95317b37e5ef1cce160d49
- **PGP key:** [arpokrat.asc](https://arpokrat.com/security/arpokrat.asc)
- **Warrant canary:** [arpokrat.com/canary](https://arpokrat.com/canary/)

## Download

Get the app from [arpokrat.com/download](https://arpokrat.com/download). F-Droid is planned.

## How we're funded

No ads, no data to sell. Arpokrat is funded by its crypto swap service and its eSIM plans.

## Security

Found a vulnerability? Please email **security@arpokrat.com**, encrypted with our [PGP key](https://arpokrat.com/security/arpokrat.asc), rather than opening a public issue.

## Contributing

Issues and pull requests are welcome. By contributing, you agree that your work is released under AGPL-3.0.

## Follow us

[X](https://x.com/ArpokratPrivacy) · [Mastodon](https://infosec.exchange/@arpokrat) · [LinkedIn](https://www.linkedin.com/company/arpokrat) · [Blog](https://arpokrat.com/blog/)

---

<p align="center">
  Arpokrat GmbH, Zug, Switzerland
</p>
