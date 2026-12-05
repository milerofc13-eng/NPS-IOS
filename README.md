# NPS!IOS

A native iOS browser for [NoPayStation](https://nopaystation.com/), built with React Native (Expo).

Official Repository: https://github.com/milerofc13-eng/NPS-IOS

## Features
- Browse by platform (PSV, PSM, PSX, PS3, PSP) and filter by region
- Description Screen: PS Vita icons (PlayStation Store), screenshots and description from [RAWG](https://rawg.io)
- DLC screen: the DLC name, the game it is for and, when known, what it adds
- Themes: (PS Vita, PS3 and PSP themes)
- Background Download
- Native Liquid Glass on iOS 26 (blur fallback on older iOS)

## Building an unsigned IPA
1. Put the project `.zip` in the root of this repository (only one `.zip`).
2. Open **Actions → iOS Unsigned IPA → Run workflow**.
3. Download the `NPS-IOS-unsigned-ipa` artifact, extract it and sign `NPS-IOS-unsigned.ipa` with your tool of choice (AltStore, Sideloadly, TrollStore...).

## Piracy Disclaimer
This application is **not affiliated with, endorsed by, or connected to NoPayStation** or any of its contributors.

This app is designed solely as a **convenient browser tool** to access publicly available metadata. **We do not host, distribute, or promote pirated content of any kind.**

Users are solely responsible for how they use this application. Downloading or using copyrighted material without proper authorization may violate local, national, or international laws.

By using this app, you agree that:
- You will only use it to access content you legally own.
- You understand that accessing copyrighted content without proper rights is illegal.
- The developers of this app are not liable for any misuse.

If you do not agree with these terms, **please do not use this application**.

## Credits
Based on the original open-source project by [100Daisy](https://github.com/100Daisy/NPSReact), licensed under the GPL (see `LICENSE`).
