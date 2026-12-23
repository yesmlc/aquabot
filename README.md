# Aqua

Aqua is a helper program for [Sea of Days](https://seaofdays.com) and [Sea of Beta](https://seaofbeta.com) that plays the game for you through Chrome. It collects pickups like sugar cane, shipwrecks and treasure chests, and fights the enemy ships and monsters you list — even while you're away from the computer. You pick the game you want in the Aqua window; the same program handles both.

## ⚠️ Read this first: ban risk

Aqua is a bot — it **plays the game automatically**. That can be against the game's rules and may lead to your account being banned. This risk is **always there**, no matter how carefully Aqua behaves; whether an account gets suspended is entirely up to the game's admins. Using Aqua means accepting that risk. Know this before using it on an account that matters to you.

This applies to both games. Sea of Days is played by Aqua through the game page in Chrome; Sea of Beta is played by Aqua through the game's own messages (it reads what the game sends and answers in the same form), not by clicking the screen.

## Requirements

- **Windows** (64-bit)
- **Google Chrome** (just needs to be installed — no extra setup, Aqua finds it on its own)
- An account in the game you want to play (Sea of Days or Sea of Beta — the game's own account, separate from your Aqua membership)

## Setup and first run

1. Download the latest `Aqua_X.Y.Z.zip` from the **[Releases](../../releases)** page.
2. Extract the zip to any folder (desktop, documents, doesn't matter).
3. Run **Aqua.exe** from inside that folder.
4. A **Register / Log in** screen appears (details below) — create an account or sign in with an existing one.
5. Aqua shows a one-time consent window explaining how data is collected (see "Data collection" below) — you need to click **I have read and agree**, otherwise the program closes.
6. **Choose the game**: Sea of Days or Sea of Beta. You can change it later with the server button on the Dashboard while the bot is stopped; each game keeps its own settings, lists and statistics.
7. On the Dashboard, click **Open the game** at the top:
   - Aqua finds Chrome on its own and opens it with the game's debug port. Most people don't need to do anything extra here.
   - If Chrome isn't found, go to the **Settings** tab, paste the full path to `chrome.exe` into the box there (usually `C:\Program Files\Google\Chrome\Application\chrome.exe`), and click **Save the path**.
8. In the Chrome window that opens, **log in** to the game with your own account (for Sea of Beta also enter the sea yourself; Aqua does not log in or press the start button for you).
9. Back on the Dashboard, click **Start**. Aqua now starts playing the game for you.

To **stop**, just click **Stop** in the same place; you don't need to close the Chrome window.

**Sea of Beta tips:** while Aqua runs, don't click on the map or on ships in the game (changing ammo is fine). After a run, press **F5** in the game tab before you play by hand, so the page and the server are back in step.

## Membership system (mandatory)

To use Aqua you need to create an **Aqua account** — the program will not run without signing in, this is required. This account is entirely separate from your game account; you pick a separate username/password just for Aqua.

- Membership is currently **completely free** with no time limit (the program is still in development).
- Checking the "Remember me" box means you won't have to enter your password every time you open it.
- If you forget your password, use the "Forgot password?" link on the sign-in screen.

## What does the program do?

**Both games**

- **Collecting**: picks up the collectibles you leave ticked on the Collectibles tab (Sea of Days: sugar cane, shipwrecks, ice chests, treasure chests and more; Sea of Beta: sugar cane and shipwrecks).
- **Fighting enemy ships**: fights the NPC ships you tick on the NPC ships tab. The list shows names only, weakest first, and you can drag the ticked ones into the order you want them attacked.
- **Monster hunting**: hunts the sea monsters you tick with the harpoon.
- **Repair and retreat**: repairs the ship when its hp gets low and nobody is shooting; Sea of Beta also sails away from a shooter below the hp you set ("Combat retreat hp value").
- **Map travel**: sends the ship to a map you pick on the Dashboard, border by border. Sea of Days can also move on to the neighboring map on its own once the current one is explored (toggled in settings).
- **Stats**: the Info tab tracks, per account, how long the bot has been running, what it has collected, and what it has defeated.
- **Languages**: the window comes in 12 languages (English, Türkçe, Polski, Deutsch, Français, Español, Русский, Italiano, Nederlands, Português, العربية, Română).

**Sea of Days only:** exploring the whole map, harpoon class choice per throw (the least wasted ammo), buying harpoons and treasure keys when they run out (off until you tick it — it spends pearls), automatic repair, and respawning after the ship sinks.

**Sea of Beta only:** sailing straight to the game's known pickup spots and fighting the NPC ships and monsters of the Sea of Beta lists, including the winter event NPCs (Frostbite, Ice Pearl and Ice Soul — in the list, not ticked until you tick them).

You choose what to collect and which ships/monsters to fight from the Collectibles / NPC ships tabs; you set how the bot splits its time from Settings → Priority.

## Priority: a share of the time for each job

When collecting, NPC ships and monsters are all switched on, Aqua splits its time between them by the percentages you set — three sliders on the Settings page that always add up to 100. Moving one slider moves the other two the opposite way in equal parts. For example 75 / 25 / 0 means three quarters of the time collecting and one quarter fighting ships. Only the switched-on jobs count, a job that has nothing to do right now hands its time to the others, and a job that has started is finished first. Setting a share to 0 means "only when nothing else is available".

## What's new (0.11)

- **Sea of Beta is part of Aqua.** One window, one program, both games, each with its own switches, lists, settings and statistics.
- **Percentage priority** with three linked sliders (see above), for both games.
- **Simpler NPC ships and Collectibles pages:** tick boxes with names only, in the same style on both pages.
- **A calmer log:** the Dashboard log now shows a short flow in plain words (engaging, sunk, collected, repairing, respawned), the same in both games, instead of a console printout.
- **Fewer pointless restarts:** the check that clicks land where aimed no longer mistakes the game's own rounding for a lost screen mapping.
- **Steadier sailing in Sea of Days:** the ship keeps its exploring goal instead of zigzagging between two spots, stays still while a repair runs so the repair is not cut off, and holds still for a few minutes after being sunk three times in ten minutes.
- **Leaves your own fleet's towers alone** once the game says they cannot be attacked, and does not sail to locked chests when there is no key (a setting, on by default).
- **Better fights:** an attack that the game switches off while the ship repairs is resumed afterwards instead of the target being given up.
- **Sea of Beta:** routes now use the same step pattern as the game's own clicks, which is meant to end the sideways drifting of the ship; a retreat the game refuses for being too quick is sent again; the retreat setting is now called "Combat retreat hp value"; and the priority shares apply at once, while the bot runs.

## Data collection

Aqua sends run logs to the developer for debugging purposes — sensitive details like passwords and session tokens are automatically scrubbed before anything is sent. This is explained in detail in the consent window shown the first time you open the program; if you don't agree, the program closes.

## Having trouble?

You can reach out on Discord. (coming soon)
