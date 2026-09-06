# Discord Bot Feature Guide

---

## 1. Auto-Moderation System

**Who can manage this:** Server Administrators & Moderators (`Manage Messages` permission required)

### How It Protects Your Server
The bot keeps your server safe by automatically scanning text messages 24/7. If a non-admin posts something that violates community rules, the bot instantly deletes the message and posts a quick warning that disappears after 5 seconds.

* **Banned Words Filter:** Automatically blocks messages containing words or phrases on your banned list.
* **Invite Link Blocker:** Stops unauthorized Discord server invite links (`discord.gg/...`) from being posted.
* **Anti-Spam Protection:** Automatically flags and deletes messages that tag 5 or more members or roles at once.
* **Staff Exemption:** Administrators and moderators are automatically exempt from these restrictions.

### Admin & Moderator Commands
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/automod word add` | Adds a new word or phrase to the blocked list. | `/automod word add word: spamlink` |
| `/automod word remove` | Removes a word or phrase from the blocked list. | `/automod word remove word: spamlink` |

---

## 2. Auto-Role & Server Verification

**Who can manage this:** Server Administrators & Moderators (`Manage Roles` permission required)

### How It Welcomes New Members
This system manages how new members get their roles and access the server. You can choose one of three setup styles:

* **Instant Role:** Automatically assigns a default role as soon as someone joins.
* **Button Verification Panel:** Places a friendly button in your welcome or rules channel. Members simply click **Accept Rules & Verify** to get their role.
* **Passcode Gatekeeper:** Hides access until new members type a secret password using the `/gatekeeper verify` command.

### Admin & Moderator Commands
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/autorole set` | Chooses which role new members receive upon joining or verifying. | `/autorole set role: @Member` |
| `/gatekeeper setup role` | Posts an interactive verification button panel in the current channel. | `/gatekeeper setup role role: @Verified` |
| `/gatekeeper setup code` | Sets the secret password members must enter to gain access. | `/gatekeeper setup code code: SecretRuleCode2026` |

### Member Commands
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/gatekeeper verify` | Enter the server's secret password to unlock channels. | `/gatekeeper verify code: SecretRuleCode2026` |

---

## 3. Mini-Games & Server Economy

**Who can use this:** Available to everyone in the server!

### How the Economy Works
Every member receives 100 bonus coins to start! You can claim free daily rewards, check your wallet, or play fun mini-games to build up your coin balance.

* **Daily Coins:** Collect 100 to 250 free coins every 24 hours.
* **Starting Balance:** Every new user starts with 100 coins automatically.

### Commands for Everyone
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/economy daily` | Claim your free daily coins (available once every 24 hours). | `/economy daily` |
| `/economy balance` | Check how many coins you currently have in your wallet. | `/economy balance` |
| `/games coinflip` | Bet coins on a 50/50 coin toss (Heads or Tails). Win to double your bet! | `/games coinflip choice: Heads bet: 50` |
| `/games blackjack` | Play a hand of Blackjack against the bot dealer using interactive Hit and Stand buttons! | `/games blackjack bet: 100` |

---

## 4. Umineko Truths (ANSI)

**Who can use this:** Available to everyone in the server!

### How It Works
Transforms user messages into colored text (Red, Blue, Gold) using ANSI code blocks via webhooks to preserve user identity. Once a color mode is selected, your text messages will automatically be reformatted into code blocks.

* **Red Truth:** Displays text in red ANSI formatting.
* **Blue Truth:** Displays text in blue ANSI formatting.
* **Gold Truth:** Displays text in gold ANSI formatting.

### Member Commands
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/truth ansimode` | Activate a colored truth mode (Red, Blue, Gold, or Normal). | `/truth ansimode mode: Red` |
| `/truth off` | Turn off truth mode and return to standard text. | `/truth off` |

---

## 5. Umineko Truths (Pillow)

**Who can use this:** Available to everyone in the server!

### How It Works
Transforms user messages into clean, minimal transparent text images using Pillow (PIL) and posts them via webhooks. Supports inline tag syntax directly inside your text messages.

* **Inline Red Text:** Enclose text inside `!r` and `r!` tags.
* **Inline Blue Text:** Enclose text inside `!b` and `b!` tags.
* **Inline Gold Text:** Enclose text inside `!g` and `g!` tags.

### Usage Examples
* `!r This is the absolute truth! r!`
* `!b Counter-argument goes here. b!`
* `!g Golden truth statement. g!`

---

## 6. Umineko Truths (Pillow Color)

**Who can use this:** Available to everyone in the server!

### How It Works
Transforms entire user messages into clean, minimal transparent text images (Red, Blue, Gold) using Pillow (PIL) and sends them via Webhook without bulky background cards. Mode state is toggled per-user.

* **Red Text Mode:** Converts all posted messages into red transparent images.
* **Blue Text Mode:** Converts all posted messages into blue transparent images.
* **Gold Text Mode:** Converts all posted messages into gold transparent images.
* **Normal Mode:** Deactivates text conversion and posts normally.

### Member Commands
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/truthpillow mode` | Activate a colored truth text mode (Normal, Red, Blue, Gold). | `/truthpillow mode mode: Red` |
