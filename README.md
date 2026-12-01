# Dead Rabbits Dice

A [Dalamud](https://github.com/goatcorp/Dalamud) plugin for FFXIV that runs a "get as close as you can" dice game and handles the bookkeeping for the dealer.

The dealer rolls a hidden target with `/random 100`. A chosen player then tries to reach that number by rolling a limited set of dice, within a limited number of rolls. After every roll, the plugin adds up the player's total and announces the target, the total, and the rolls left in Say or Party chat.

**By Malodorous Fang** · Command: `/deaddice` · Dalamud API 15

> **Status:** This plugin has not been verified in-game yet. Roll detection depends on the game's English roll message format, so test it before running a real game. See [Troubleshooting](#troubleshooting).

---

## Features

- **Fully automatic tracking.** The plugin waits for the dealer's roll, then follows the targeted player's rolls and keeps their running total.
- **Strict roll filtering.** Only the targeted player's rolls count, and only if they use one of the profile's allowed dice. Everyone else's rolls, and the player's rolls with the wrong die, are ignored.
- **Per-die limits.** Each allowed die can optionally have a maximum number of uses, such as "d20: once only."
- **Optional near-win zone.** When the player's total gets within a set distance below the target, a custom warning message fires. The player can risk another roll or stop.
- **Near-win payout.** If the player runs out of rolls inside the near-win zone, or the dealer presses **Player stands**, a dedicated near-win message fires.
- **Clear end conditions.** The game ends with its own custom message for an exact hit, going over, or running out of rolls outside the near-win zone.
- **Money variables.** Set a buy-in and two multipliers, and use `{buyin}`, `{near_payout}`, and `{exact_payout}` in any message.
- **Saved profiles.** Keep any number of rule sets and message sets, switch between them from a dropdown, and share them as text through the clipboard.
- **Dealer controls.** Stop, undo the last roll, re-announce the current status, or end a near-win game early.
- **Say or Party.** Choose the announcement channel per profile.

---

## How a game works

1. The dealer picks a profile, targets the player, and presses **Start game**.
2. The dealer makes their own roll, such as `/random 100`. That result becomes the **winning number**, and the start message is posted.
3. The player rolls using the allowed dice. After each counted roll, the plugin posts the roll message with the current total and rolls left.
4. The game ends when one of these happens:

| Situation | Result |
|---|---|
| Total equals the winning number | **Win** message |
| Total goes over the winning number | **Bust** message |
| Rolls run out while inside the near-win zone | **Near-win WIN** message |
| Rolls run out outside the near-win zone | **Out of rolls** message |
| Dealer presses **Player stands (near-win)** while in the zone | **Near-win WIN** message |
| Dealer presses **Stop game** | Game ends with no message |

The **near-win zone** is the range just *under* the winning number. For example, with a target of 80 and a range of 10, totals from 70 to 79 are in the zone.

---

## Installation

Dead Rabbits Dice is not on the official plugin repository (see [Notes](#notes)), so you install it as a dev plugin.

1. Build the plugin, or download a release (see [Building](#building)).
2. In game, type `/xlsettings` and open the **Experimental** tab.
3. Under **Dev Plugin Locations**, add the folder containing `DeadRabbitsDice.dll`, or the DLL itself. Save.
4. Type `/xlplugins`, go to **Dev Tools > Installed Dev Plugins**, and enable **Dead Rabbits Dice**.
5. Type `/deaddice` to open the window.

---

## Using the plugin

### Commands

| Command | Action |
|---|---|
| `/deaddice` | Open or close the main window |
| `/deaddice stop` | End the current game |

### Game tab

- **Profile** and **Announce in** (Say or Party) pickers.
- **Player name** and **Use target**, which fills the name from your current target. Make sure you are not targeting yourself.
- **Start game**, **Stop game**, **Re-announce**, **Undo last roll**, and **Clear**.
- **Player stands (near-win)**, only clickable while the player's total is inside the near-win zone.
- Live status: winning number, total, difference, rolls left, roll history, and an event log that also lists rolls the plugin ignored and why.

Edits to a profile apply to the **next** game. A running game keeps the rules it started with.

### Profile tab

| Setting | Description |
|---|---|
| Dealer die (max) | Size of the dealer's roll. Default 100. |
| Only accept exact dealer max | When on, the dealer's roll only counts if it matches the die above. |
| Total rolls allowed | How many counted rolls the player gets. |
| Allowed dice | List of dice sides. Each has an optional max-uses limit (0 = unlimited). |
| Near-win | Turn the zone on or off and set its range. |
| Buy-in | Gil amount used for payout calculations. |
| Near-win multiplier | `{near_payout}` = buy-in × this value. |
| Exact-hit multiplier | `{exact_payout}` = buy-in × this value. |
| Send roll status before end message | Posts the normal roll line before a win, bust, or out-of-rolls message. |

Profiles can be created, duplicated, deleted, and renamed. **Export to clipboard** and **Import from clipboard** let you share a profile as a block of text.

### Messages tab

Each profile has seven message templates:

1. Game start (after the dealer's roll)
2. After each player roll
3. Near-win zone warning
4. Near-win WIN
5. Win (exact match)
6. Lose: went over
7. Lose: out of rolls

A new line inside a template is sent as a separate chat message. Each line is capped at about 480 bytes.

### Message variables

| Variable | Meaning |
|---|---|
| `{player}` | The targeted player's name |
| `{winning}` | The dealer's winning number |
| `{total}` | The player's current total |
| `{rolls_left}` | Rolls remaining |
| `{rolls_used}` | Rolls used so far |
| `{max_rolls}` | Total rolls allowed |
| `{roll}` | The player's latest roll value |
| `{die}` | Size of the die just rolled |
| `{diff}` | Distance between the total and the winning number |
| `{history}` | All rolls so far, such as `4 + 12 + 7` |
| `{buyin}` | Buy-in amount in gil |
| `{near_payout}` | Buy-in × near-win multiplier |
| `{exact_payout}` | Buy-in × exact-hit multiplier |

Example near-win message:

```
Careful, {player}! You're {diff} away from {winning}. Stop now and collect {near_payout} gil, or risk it for {exact_payout}!
```

### Plugin Settings tab

| Setting | Description |
|---|---|
| Delay between chat lines | Minimum 1000 ms (default 1500) to stay under chat flood limits. |
| Roll regex | Pattern used to read roll messages. Needs named groups `who`, `val`, and optionally `max`. |
| Words for "you" | The word(s) the game uses for your own rolls (default `You`). |
| Roll chat type | The chat type of roll results (default 74). Set to 0 to accept any type, which is less safe. |
| Debug | Logs every roll message the plugin sees, with its chat type. |

---

## Troubleshooting

**Rolls aren't being detected.**
1. Make sure the player you targeted is not yourself.
2. Open **Plugin Settings** and turn on **Debug**.
3. Make one roll and read the log line. It shows the chat type and the exact text.
4. Adjust **Roll chat type** or the **Roll regex** to match.

**The dealer's roll is ignored.** If **Only accept exact dealer max** is on, the dealer must roll the die set in the profile, such as `/random 100`.

**A player's roll was ignored.** Check the log. It reports when a die isn't allowed or has hit its use limit.

**Nothing gets posted in chat.** You must be logged in to a character. Lines are also spaced out by the delay setting, so they appear one at a time.

---

## Building

Requirements: the **.NET 10 SDK** and a Dalamud API 15 install (run XIVLauncher once).

```
dotnet build -c Release
```

The project uses `Dalamud.NET.Sdk/15.0.0`, which supplies the Dalamud references and packaging.

---

## Notes

- **Language:** The default roll detection is written for the English client's roll messages. Other languages need a custom regex and "you" word in Plugin Settings.
- **Chat sending:** Dalamud has no official API for sending chat. This plugin sends lines through the game's chat box using FFXIVClientStructs (`UIModule.ProcessChatBoxEntry`). The official plugin repository does not allow this, so the plugin is intended for use as a dev plugin. Game patches can affect it.
- **Spoof protection:** Roll results are only read from the game's random-number chat type, so a roll message typed into Say or Party is ignored.

---

## Credits

Created by **Malodorous Fang**.

Built on [Dalamud](https://github.com/goatcorp/Dalamud) and [FFXIVClientStructs](https://github.com/aers/FFXIVClientStructs).

FINAL FANTASY XIV © SQUARE ENIX CO., LTD. This project is not affiliated with or endorsed by Square Enix.
