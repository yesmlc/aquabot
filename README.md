# Aqua

Aqua is a helper program for [Sea of Days](https://seaofdays.com) that plays the game for you through Chrome. It scans the map, picks up collectibles like sugar cane and treasure chests, and fights the enemy ships and monsters you list — even while you're away from the computer.

## ⚠️ Read this first: ban risk

Aqua is a bot — it **plays the game automatically**. That can be against the game's rules and may lead to your account being banned. This risk is **always there**, no matter how carefully Aqua behaves; whether an account gets suspended is entirely up to the game's admins. Using Aqua means accepting that risk. Know this before using it on an account that matters to you.

## Requirements

- **Windows** (64-bit)
- **Google Chrome** (just needs to be installed — no extra setup, Aqua finds it on its own)
- A Sea of Days account (the game's own account — separate from your Aqua membership)

## Setup and first run

1. Download the latest `Aqua_X.Y.Z.zip` from the **[Releases](../../releases)** page.
2. Extract the zip to any folder (desktop, documents, doesn't matter).
3. Run **Aqua.exe** from inside that folder.
4. A **Register / Log in** screen appears (details below) — create an account or sign in with an existing one.
5. Aqua shows a one-time consent window explaining how data is collected (see "Data collection" below) — you need to click **I have read and agree**, otherwise the program closes.
6. You'll land on the Dashboard (the main screen). Click **Open the game** at the top:
   - Aqua finds Chrome on its own and opens it with the game's debug port. Most people don't need to do anything extra here.
   - If Chrome isn't found, go to the **Settings** tab, paste the full path to `chrome.exe` into the box there (usually `C:\Program Files\Google\Chrome\Application\chrome.exe`), and click **Save the path**.
7. In the Chrome window that opens, **log in** to the game with your own account.
8. Back on the Dashboard, click **Start**. Aqua now starts playing the game for you.

To **stop**, just click **Stop** in the same place; you don't need to close the Chrome window.

## Membership system (mandatory)

To use Aqua you need to create an **Aqua account** — the program will not run without signing in, this is required. This account is entirely separate from your Sea of Days account; you pick a separate username/password just for Aqua.

- Membership is currently **completely free** with no time limit (the program is still in development).
- Checking the "Remember me" box means you won't have to enter your password every time you open it.
- If you forget your password, use the "Forgot password?" link on the sign-in screen.

## What does the program do?

- **Collecting**: automatically picks up collectibles like sugar cane, shipwrecks, and ice chests.
- **Fighting enemy ships**: automatically fights the ships you mark on the Collectibles/NPC ships screen.
- **Monster hunting**: hunts the sea monsters you mark with the harpoon, automatically picking the harpoon class that wastes the least ammo.
- **Map travel**: can move on to the neighboring map on its own once it reaches the edge of the current one (toggled in settings), or you can send it to a specific map from the Dashboard.
- **Stats**: the Info tab tracks, per account, how long the bot has been running, what it has collected, and what it has defeated.

You choose what to collect and which ships/monsters to fight from the Collectibles / NPC ships tabs; you set your priorities (collecting first vs. fighting first) from Settings → Priority.

## Data collection

Aqua sends run logs to the developer for debugging purposes — sensitive details like passwords and session tokens are automatically scrubbed before anything is sent. This is explained in detail in the consent window shown the first time you open the program; if you don't agree, the program closes.

## Having trouble?

You can reach out on Discord. (coming soon)
