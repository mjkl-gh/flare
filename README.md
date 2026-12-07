# Flare

Flare is an unofficial fork of the Signal Android client with one additional feature: **photos you receive are automatically exported to unencrypted storage on the device** (e.g. your regular gallery folder), while everything else stays exactly as it is in Signal.

This fork tries to follow [upstream Signal Android](https://github.com/signalapp/Signal-Android) as closely as possible. The only intentional change is the automatic photo export; everything else is kept identical so that syncing with upstream stays trivial and the security-relevant code is untouched.

## Why?

Signal encrypts its media at rest, and saving a photo to your gallery is a manual action. Flare keeps the encryption and messaging behavior intact, but also writes a copy of incoming photos to ordinary device storage so they show up in your gallery automatically.

Note: "unencrypted" here means the exported copies live outside Signal's encrypted app storage. Android's own device-level file encryption still applies. Be aware that exported photos may also be picked up by your gallery app's cloud backup and will survive message deletion or disappearing-message timers.

## Non-affiliation / trademark notice

Flare is **not** an official Signal app and is not affiliated with, endorsed by, or maintained by Signal Messenger, LLC or the Signal Foundation. "Signal" is a trademark of Signal Messenger, LLC and is referenced here only to describe the upstream project this fork is based on. Flare does not use the Signal name or logo in its branding; the app is named Flare.

This software is a modified version of Signal Android and is provided under the same license (GNU AGPL-3.0-only). Source code, copyright notices, and legal notices of the upstream project are retained as required by the license.

## Upstream contributions

Bug reports and contributions for the underlying Signal codebase belong upstream:

- Upstream repository: https://github.com/signalapp/Signal-Android
- Upstream contributing guide: https://github.com/signalapp/Signal-Android/blob/main/CONTRIBUTING.md

Issues specific to Flare (the auto-export feature or this fork's build) can be filed in this repository.

## Building

Follow the upstream build instructions in the Signal Android repository. This fork has no additional build requirements.

# Legal things
## Cryptography Notice

This distribution includes cryptographic software. The country in which you currently reside may have restrictions on the import, possession, use, and/or re-export to another country, of encryption software.
BEFORE using any encryption software, please check your country's laws, regulations and policies concerning the import, possession, or use, and re-export of encryption software, to see if this is permitted.
See <http://www.wassenaar.org/> for more information.

The U.S. Government Department of Commerce, Bureau of Industry and Security (BIS), has classified this software as Export Commodity Control Number (ECCN) 5D002.C.1, which includes information security software using or performing cryptographic functions with asymmetric algorithms.
The form and manner of this distribution makes it eligible for export under the License Exception ENC Technology Software Unrestricted (TSU) exception (see the BIS Export Administration Regulations, Section 740.13) for both object code and source code.

## License

Copyright 2013 Signal Messenger, LLC

Licensed under the GNU AGPLv3: https://www.gnu.org/licenses/agpl-3.0.html

Google Play and the Google Play logo are trademarks of Google LLC.