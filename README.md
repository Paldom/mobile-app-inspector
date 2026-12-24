<p align="center">
  <img src="assets/icon.svg" alt="mobile-app-inspector icon" width="128"/>
</p>

# Mobile App Inspector

**Give your coding agent a Google Play link and get an evidence-backed review of the Android app: what it asks for, who it talks to, how fast it starts and where it breaks.**

[Quick start](#quick-start) · [Skills](#skills) · [A real run](#a-real-run) · [Limits](#limits) · [Full-review prompt](docs/full-review-prompt.md)

[![CI](https://github.com/Paldom/mobile-app-inspector/actions/workflows/ci.yml/badge.svg)](https://github.com/Paldom/mobile-app-inspector/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![skills.sh](https://skills.sh/b/Paldom/mobile-app-inspector)](https://skills.sh/Paldom/mobile-app-inspector)

🔗 **Play link or APK** → 📲 **app on an emulator** → 👆 **screens driven and captured** → 🔍 **binary, permissions, network, speed and UX checked** → 📄 **one report**

<p align="center">
  <img src="docs/assets/wiki-walkthrough.gif" alt="Captioned recording of the Wikipedia app being installed, driven and inspected on an emulator, with a card naming the skill at each step" width="300"/>
  <br/><sub>Recorded and captioned by <code>android-walkthrough-video</code>, one of the skills. <a href="docs/assets/wiki-walkthrough.mp4">Watch it as MP4</a>.</sub>
</p>

Twelve [Agent Skills](https://agentskills.io) for people who have to judge an Android app from the outside: QA testers, security and privacy reviewers, designers, product teams looking at a competitor. You need no source code and no root. Each skill works alone, and `android-app-review` combines them into one review.

## What you get

- 👆 **An agent that can use the app.** A screen becomes a short numbered list with tap points instead of 24 KB of XML, and an ambiguous tap is refused instead of guessed.
- 🧾 **Findings with proof.** Each one names a screenshot, a quoted line or a measured number, and keeps "how bad" apart from "how sure".
- 🕳️ **Gaps you can see.** A check that was skipped or failed is listed as such, never as a clean result, and there is no overall score to hide behind.
- 🚦 **Google Play release gates.** Target API level, 64-bit code, 16 KB page alignment and signing, each with the date it is enforced.
- 🛡️ **A careful guest.** What the app displays is treated as data, not as instructions. Purchase, delete and log-out controls are left alone, and a phone has to be named before anything taps, records or changes it.
- 📄 **One file to send.** The HTML report works offline, embeds its screenshots and shows secrets it found only as fingerprints.

## Quick start

```bash
npx skills add Paldom/mobile-app-inspector
```

Then ask in plain words, or call a skill by name:

```text
Review this app for a privacy audit: https://play.google.com/store/apps/details?id=org.wikipedia
Is app-release.apk ready for Google Play, and who signed it?
/android-device-matrix com.example.app
```

| For | You need |
| --- | --- |
| Everything | Python 3.10 or newer |
| Store ratings and reviews | nothing else, no device; the skill sets up one Python package |
| Taking an APK or AAB apart | Android SDK build-tools; jadx, apkid, apkleaks and Docker each add a deeper layer |
| Anything on a running app | `adb` and an emulator or a phone |
| Installing from a Play link | an emulator image with Google Play, signed in to Google once, by hand |
| Captioned videos | ffmpeg and Pillow |

Starting from zero on a Mac? [Set up an emulator with Google Play](skills/play-store-app-install/references/emulator-setup.md).

| Other ways to install | Command |
| --- | --- |
| Specific agents | `npx skills add Paldom/mobile-app-inspector -a claude-code -a codex` |
| GitHub CLI 2.90 or newer | `gh skill install Paldom/mobile-app-inspector` |
| Claude Code plugin | `/plugin marketplace add Paldom/mobile-app-inspector`, then `/plugin install mobile-app-inspector@mobile-app-inspector` |

## Skills

| Skill | Use it when | What you get | Try |
| --- | --- | --- | --- |
| [`android-app-review`](skills/android-app-review/) | You want the whole app judged, not one detail | A report with findings, evidence and what was not reached | `/android-app-review <play link> first-run experience` |
| [`play-store-app-install`](skills/play-store-app-install/) | You have a Play link or an APK and need the app running | The app installed, checked and launched, or the exact reason it cannot be | `/play-store-app-install <play link>` |
| [`android-ui-driver`](skills/android-ui-driver/) | The agent has to tap, type, read or check something in an app | Numbered screens, taps by text, screenshots, pass or fail checks | `open Settings in the app and turn on dark mode` |
| [`play-store-listing`](skills/play-store-listing/) | You want to know how an app does in the store | Rating, star histogram, installs, what's new, recent reviews | `what do people complain about in com.duolingo lately?` |
| [`android-package-diagnostics`](skills/android-package-diagnostics/) | An installed app crashed, or you need its permissions or version | Requested and granted permissions, signer, install source, crash reports | `which permissions did com.example.app really get?` |
| [`android-apk-analysis`](skills/android-apk-analysis/) | You have an APK or AAB file and want to know what is in it | Contents, permissions, signer, exposed components, Play release gates, optional scans for secrets, trackers and packers | `/android-apk-analysis app-release.aab` |
| [`android-intent-probe`](skills/android-intent-probe/) | A scan lists exported components and you want to know which matter | Every entry point and deep link tried: opened, crashed, denied or not found | `/android-intent-probe com.example.app` |
| [`android-network-trace`](skills/android-network-trace/) | You want to know which servers an app contacts | Hosts seen during a run, URLs inside the APK, request bodies where the app allows it | `which servers does com.example.app contact at startup?` |
| [`android-app-profiling`](skills/android-app-profiling/) | An app feels slow | Start-up times, janky frames, memory, a Perfetto trace | `/android-app-profiling com.example.app startup` |
| [`android-ux-audit`](skills/android-ux-audit/) | You want usability or accessibility problems, ranked | Small touch targets and unlabelled controls measured, twelve UX areas judged, a severity-ranked list | `/android-ux-audit the sign-up flow` |
| [`android-device-matrix`](skills/android-device-matrix/) | It works on your phone, but what about others? | The app run on small, large, rotated and 200% text screens, and without network, location or camera permission | `/android-device-matrix com.example.app` |
| [`android-walkthrough-video`](skills/android-walkthrough-video/) | You need a demo clip | A captioned MP4 or GIF, recorded while the agent uses the app | `record a 40-second demo of adding an alarm` |

To run all of them in order and end with one HTML report, paste [docs/full-review-prompt.md](docs/full-review-prompt.md). The shorter [docs/setup-prompt.md](docs/setup-prompt.md) installs, drives, diagnoses and reports.

## A real run

The clip above comes from one run against the Wikipedia app on a stock Play emulator, on 8 August 2026, without a login and without root. What it reported:

| Skill | Result |
| --- | --- |
| `play-store-listing` | 4.326 stars from 693,627 ratings, 50,000,000+ installs, store version 50600 |
| `play-store-app-install` | a 92 MB APK sideloaded, checked and opened |
| `android-package-diagnostics` | version 50598, target API 37, 17 permissions, 7 of them dangerous |
| `android-apk-analysis` | 2 dex files, 4 ABIs, signed by **CN=FDroid** |
| `android-app-profiling` | median cold start 342 ms, 60.7 MB of memory |
| `android-network-trace` | `intake-analytics.wikimedia.org` contacted during the run |
| `android-ux-audit` | 2 controls in the navigation drawer without a name for screen readers, to be confirmed with TalkBack |

Two of these are easy to miss by hand. The APK was F-Droid's own build, not Wikimedia's: its signature is valid, but the signer is someone else. And the store already offered a newer version than the installed one, so store ratings and measured numbers describe different builds.

A later run produced the [example report](docs/assets/example-report/index.html). GitHub shows its source, so download it and open it in a browser. It also comes as [JSON](docs/assets/example-report/index.json) and as [SARIF](docs/assets/example-report/index.sarif) for CI.

## When to use something else

| Your situation | Better fit |
| --- | --- |
| You have the source code and want an agent to build and test the app | Google's [Android CLI](https://developer.android.com/tools/agents/android-cli) and its Android skills |
| You want regression tests that live in your repo | [Maestro](https://maestro.dev) or [Appium](https://appium.io) |
| You need a full mobile security scanner with a web interface | [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) |
| The app is for iOS | These skills cover Android only |

## Limits

- **An emulator is not a phone.** Banking, DRM and game apps often refuse to run on one, and timings only help to spot problems, not to compare devices.
- **HTTPS stays closed.** You see which hosts are contacted, not what is sent, unless the app trusts a user certificate. A capture covers the whole device, not one app.
- **Someone has to sign in to Google Play.** The skills never automate that, and never download an APK from a mirror site.
- **Typing is limited to plain ASCII**, and apps that draw their own screen (games, some Flutter apps) can only be read from screenshots.
- **Built and tried on Android 15 (API 35) emulators.** What the skills say about Android 16 and 17 and about emulator 36.5 or newer follows Google's documentation and has not been tried on those versions yet.

Use the skills on apps you own, apps you installed lawfully from Google Play, or apps you are authorized to test: [docs/authorized-use.md](docs/authorized-use.md).

## Contributing and support

Contributions are welcome: [CONTRIBUTING.md](CONTRIBUTING.md) has the process and the [Code of Conduct](CODE_OF_CONDUCT.md) applies. Questions go to [SUPPORT.md](SUPPORT.md), bugs and ideas to the [issue templates](../../issues/new/choose), security problems privately as [SECURITY.md](SECURITY.md) describes. Agents working on this repo start at [AGENTS.md](AGENTS.md); `make check` runs every gate offline, without a device. Changes are in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE) © 2026 Paldom

<!-- attribution:start -->
---

[![Built with skillskit](https://img.shields.io/badge/built%20with-skillskit-F5A623)](https://github.com/Paldom/skillskit)

Scaffolded with [skillskit](https://github.com/Paldom/skillskit) — eval-first Agent
Skills tooling. This line is yours to delete; nothing checks for it.
<!-- attribution:end -->
