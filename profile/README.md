<!-- The banner and the buttons are SVGs in profile/assets, each with a light and a dark variant. To change their
     text or colors, edit scripts/build-profile-assets.py and run: python3 scripts/build-profile-assets.py -->

<div><a href="https://nyetok.id"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" width="100%" alt="Nyetok: stocking up on small apps that are actually useful. Native Mac apps, free to use and made in Indonesia. The same recipe in every app: free, no account, small and light. nyetok.id"></picture></a></div>

<div align="center"><a href="https://havus.web.id"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-havus-dark.svg"><img src="assets/btn-havus-light.svg" align="top" alt="Try Havus at havus.web.id"></picture></a> <a href="https://saweria.co/nyetok"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-support-dark.svg"><img src="assets/btn-support-light.svg" align="top" alt="Support Nyetok on Saweria"></picture></a></div>

Nyetok is the home of [Debi Kurnia](https://github.com/debikurnia)'s small native apps for macOS. In Indonesian,
*nyetok* means stocking up. The browser games have a home of their own: [Nyetok Game](https://github.com/Nyetokidgame).

## Mac apps

Each one is written in Swift on Apple's own frameworks, with no Electron, no account and no telemetry.

| App | What it does | Requires | Download |
| --- | --- | --- | --- |
| [Havus](https://github.com/Nyetokid/Havus)<br><sub>[havus.web.id](https://havus.web.id)</sub> | A Mac cleaner that minds its own business: caches, logs and developer junk, apps with their leftovers, large files you rarely open, a map of what fills your disk, and programs that start on their own. Everything goes to the Trash first | Apple&nbsp;silicon, macOS&nbsp;26+ | [Latest&nbsp;release](https://github.com/Nyetokid/Havus/releases/latest) |
| [Jambul](https://github.com/Nyetokid/Jambul) | A Dynamic Island for the MacBook notch, with a timer, Keep Awake, battery peeks, your Claude, Antigravity and Codex usage limits, and which Claude Code sessions are working, waiting for you or done, all on one Home tab | macOS&nbsp;27+ | [Latest&nbsp;release](https://github.com/Nyetokid/Jambul/releases/latest) |

These releases aren't notarized by Apple yet, so macOS blocks each app the first time it opens. Open the app once,
then go to System Settings → Privacy & Security and choose **Open Anyway**. Each app's README has the details.

Notarizing takes a paid Apple Developer Program membership (US$99 a year). If an app helps you, you can chip in on
[Saweria](https://saweria.co/nyetok). It's voluntary: the apps are free to use either way.

Havus and Jambul are free to use and developed privately; [Havus 0.8.0](https://github.com/Nyetokid/Havus/tree/v0.8.0)
and [Jambul 0.11.0](https://github.com/Nyetokid/Jambul/tree/v0.11.0) stay available as their last open-source releases.
Bug reports and ideas are welcome in each app's repository.

<sub>**Bahasa Indonesia:** Nyetok bikin aplikasi Mac kecil yang ringan, rapi, dan nggak kepo. Semuanya gratis dan tanpa akun. Game browser-nya sekarang punya rumah sendiri, Nyetok Game. Kenalan lebih jauh di [nyetok.id](https://nyetok.id).</sub>
