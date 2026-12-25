# NotchIsland

A small island in the MacBook notch that shows what matters now: your next event, the song that plays, subscriptions that renew soon, and a shelf for files. If you use Claude on your Mac, it also shows your threads and plan limits.

**[Download NotchIsland (DMG)](https://github.com/lakshithalk/Apple-Notch-Island-for-Intel-and-Apple-Silicon/releases/latest/download/NotchIsland.dmg)**

This is a test version. One file works on Apple silicon and Intel Macs, with macOS 14 (Sonoma) or newer. It is tested on Apple silicon. The Intel part passed its self-checks under Rosetta, but nobody has tried it on a real Intel Mac yet.

## Install

1. Open the DMG and drag NotchIsland to the Applications folder.
2. Open it from Applications. macOS blocks it the first time, because the app is not notarized by Apple.
3. Open **System Settings > Privacy & Security**, scroll down to the message about NotchIsland, and click **Open Anyway**. Do this only if you trust the person who sent you here.
4. Rest the pointer on the notch. On a Mac without a notch, touch the small black line at the top centre.

For music, install [Homebrew](https://brew.sh) and run `brew install media-control`.

## What it reads on your Mac

- Calendar and Reminders, only if you allow it.
- The song that plays (needs `media-control`), the battery level and the pointer position.
- Files that you drop on the shelf.
- If you use Claude: the names, folders and status of your Claude threads, and your plan limits. macOS does not ask before this.

All of this stays on your Mac. To get the plan limits, it runs Claude Code on your Mac, which contacts Anthropic with your own account.

## Anonymous reports (off until you say yes)

The app asks once if it may send reports to its developer. You can change this in the menu bar menu.

- **Sent:** app version, macOS version, Mac model and chip, notch and screen count, which permissions are on, if `media-control` is installed, error codes, and where in the code a crash happened. A random number links the reports from one Mac.
- **Never sent:** your name, calendar, reminders, music, files, subscriptions or Claude threads.

Reports go to [PostHog](https://posthog.com) in the EU.

## Remove

Click the capsule icon in the menu bar, then **Quit**. Move the app to the Trash. Your subscriptions list is in `~/Library/Application Support/NotchIsland`.

## Report a problem

Open an issue with your Mac model, your macOS version and what went wrong. Issues are public, so hide private events and names in screenshots.

Not affiliated with Apple or Anthropic.
