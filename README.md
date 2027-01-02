# NotchIsland

A small island in the MacBook notch that shows what matters now: your next event with a Join button, the song that plays, subscriptions that renew soon, a second clock, and a shelf for files with AirDrop. If you use Claude, Codex, ChatGPT or Gemini on your Mac, it also shows your threads and plan limits.

**[Download NotchIsland (DMG)](https://github.com/lakshithalk/Apple-Notch-Island-for-Intel-and-Apple-Silicon/releases/latest/download/NotchIsland.dmg)**

This is a test version. One file works on Apple silicon and Intel Macs, with **macOS 12 (Monterey) or newer**. It is tested on Apple silicon with a new macOS. Nobody has confirmed it yet on macOS 12 or 13.

## Install

1. Open the DMG and drag NotchIsland to the Applications folder.
2. Open it from Applications. If macOS asks, click **Open**. Apple checked (notarized) the app, and the developer shown is KNOXIT Ltd.
3. Rest the pointer on the notch. On a Mac without a notch, touch the small black line at the top centre.

For music, install [Homebrew](https://brew.sh) and run `brew install media-control`.

On macOS 12 there is no "Open at login" setting, and the tabs show icons only.

## What it reads on your Mac

- Calendar and Reminders, only if you allow it.
- The song that plays (needs `media-control`), the battery level and the pointer position.
- Files that you drop on the shelf, the names of recent files, and the folders or apps that you pin.
- A bank statement file, only if you choose one to find subscriptions.
- If you use Claude, Codex, ChatGPT or Antigravity: the names, folders and status of your threads, and your plan limits. macOS does not ask before this. You can turn each one off in Settings.

Your calendar, reminders, files, subscriptions, bank statements and AI chats stay on your Mac. KNOXIT Ltd does not receive them. To get the plan limits, the app runs the AI tools on your Mac, and they contact their own companies with your own account.

## What KNOXIT Ltd receives

- **Reports, only if you say yes:** crashes, errors and app starts, with the app version, macOS version, Mac model and chip, notch and screen count, which permissions are on, if `media-control` is installed, error codes, and where in the code a crash happened. A random number links the reports from one Mac. They go to [PostHog](https://posthog.com) in the EU.
- **Feedback, only when you click Send:** your message, your email address if you type it, the app and macOS versions, and the Mac model and chip. It is also stored with PostHog in the EU.
- **Update check, one time each day:** the app asks knoxit.co.uk for the list of versions. The request holds the app version, and the server sees your IP address. You can turn this off in Settings > General. Nothing downloads or installs until you click Install. The list is not online yet, so for now a check can show an error.

## Remove

Click the burst icon in the menu bar, then **Quit**. Move the app to the Trash. To remove its data too, delete the folder `~/Library/Application Support/NotchIsland` and the file `~/Library/Preferences/com.lucky.notchisland.plist`.

## Report a problem

Use the feedback form in the app, or open an issue with your Mac model, your macOS version and what went wrong. Issues are public, so hide private events and names in screenshots.

Not affiliated with Apple, Anthropic, OpenAI or Google.
