# Telegram iOS — personal unsigned build pipeline

This repository contains the automation used to build an unsigned ARM64 IPA from the latest official Telegram iOS source.

## Source

The application source is cloned at build time from:
https://github.com/TelegramMessenger/Telegram-iOS

This repository does not contain a modified Telegram client. The build workflow uses Telegram's own Make.py build system and fake-code-signing configuration.

## Build

Open **Actions → Build latest Telegram iOS IPA → Run workflow** to start a build manually. A scheduled run also checks the upstream master branch daily.

Successful builds are published under **Releases** with the upstream commit SHA, source version, build number, and IPA checksum.

## Important

- The resulting IPA is unsigned and intended for compatible sideloading/runtime environments.
- This is an unofficial personal build and is not affiliated with Telegram.
- An unsigned IPA is not guaranteed to run in iDroid. Runtime compatibility must be tested on the target iDroid version.
- Build success depends on the macOS runner providing the exact Xcode version declared by upstream in `versions.json`.
