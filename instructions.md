# Discord Bot Feature Guide

---

## 1. Auto-Moderation System

**Who can manage this:** Server Administrators & Moderators (`Manage Messages` permission required)[cite: 1]

### How It Protects Your Server
The bot keeps your server safe by automatically scanning text messages 24/7[cite: 1]. If a non-admin posts something that violates community rules, the bot instantly deletes the message and posts a quick warning that disappears after 5 seconds[cite: 1].

* **Banned Words Filter:** Automatically blocks messages containing words or phrases on your banned list[cite: 1].
* **Invite Link Blocker:** Stops unauthorized Discord server invite links (`discord.gg/...`) from being posted[cite: 1].
* **Anti-Spam Protection:** Automatically flags and deletes messages that tag 5 or more members or roles at once[cite: 1].
* **Staff Exemption:** Administrators and moderators are automatically exempt from these restrictions[cite: 1].

### Admin & Moderator Commands
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/automod_add` | Adds a new word or phrase to the blocked list. | `/automod_add word: spamlink` |
| `/automod_remove` | Removes a word or phrase from the blocked list. | `/automod_remove word: spamlink` |

---

## 2. Auto-Role & Server Verification

**Who can manage this:** Server Administrators & Moderators (`Manage Roles` permission required)[cite: 1]

### How It Welcomes New Members
This system manages how new members get their roles and access the server[cite: 1]. You can choose one of three setup styles:

* **Instant Role:** Automatically assigns a default role as soon as someone joins[cite: 1].
* **Button Verification Panel:** Places a friendly button in your welcome or rules channel[cite: 1]. Members simply click **Accept Rules & Verify** to get their role[cite: 1].
* **Passcode Gatekeeper:** Hides access until new members type a secret password using the `/verify` command[cite: 1].

### Admin & Moderator Commands
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/set_autorole` | Chooses which role new members receive upon joining or verifying. | `/set_autorole role: @Member` |
| `/setup_gatekeeper_button` | Posts an interactive verification button panel in the current channel. | `/setup_gatekeeper_button role: @Verified` |
| `/set_gatekeeper_code` | Sets the secret password members must enter to gain access. | `/set_gatekeeper_code code: SecretRuleCode2026` |

### Member Commands
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/verify` | Enter the server's secret password to unlock channels. | `/verify code: SecretRuleCode2026` |

---

## 3. Mini-Games & Server Economy

**Who can use this:** Available to everyone in the server![cite: 1]

### How the Economy Works
Every member receives 100 bonus coins to start! You can claim free daily rewards, check your wallet, or play fun mini-games to build up your coin balance[cite: 1].

* **Daily Coins:** Collect 100 to 250 free coins every 24 hours[cite: 1].
* **Starting Balance:** Every new user starts with 100 coins automatically[cite: 1].

### Commands for Everyone
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/daily` | Claim your free daily coins (available once every 24 hours). | `/daily` |
| `/balance` | Check how many coins you currently have in your wallet. | `/balance` |
| `/coinflip` | Bet coins on a 50/50 coin toss (Heads or Tails). Win to double your bet! | `/coinflip choice: Heads bet: 50` |
| `/blackjack` | Play a hand of Blackjack against the bot dealer using interactive Hit and Stand buttons! | `/blackjack bet: 100` |

---

## 4. Umineko Truths (ANSI)

**Who can use this:** Available to everyone in the server!

### How It Works
Transforms user messages into colored text (Red, Blue, Gold) using ANSI code blocks via webhooks to preserve user identity[cite: 3]. Once a color mode is selected, your text messages will automatically be reformatted into code blocks[cite: 3].

* **Red Truth:** Displays text in red ANSI formatting[cite: 3].
* **Blue Truth:** Displays text in blue ANSI formatting[cite: 3].
* **Gold Truth:** Displays text in gold ANSI formatting[cite: 3].

### Member Commands
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/color` | Activate a colored truth mode (Red, Blue, Gold). | `/color mode: Red` |
| `/uoff` | Turn off truth mode and return to standard text. | `/uoff` |

---

## 5. Umineko Truths (Pillow)

**Who can use this:** Available to everyone in the server!

### How It Works
Transforms user messages into clean, minimal transparent text images using Pillow (PIL) and posts them via webhooks[cite: 2]. Supports inline tag syntax directly inside your text messages[cite: 2].

* **Inline Red Text:** Enclose text inside `!r` and `r!` tags[cite: 2].
* **Inline Blue Text:** Enclose text inside `!b` and `b!` tags[cite: 2].
* **Inline Gold Text:** Enclose text inside `!g` and `g!` tags[cite: 2].

### Usage Examples
* `!r This is the absolute truth! r!`
* `!b Counter-argument goes here. b!`
* `!g Golden truth statement. g!`

---

## 6. Umineko Truths (Pillow Color)

**Who can use this:** Available to everyone in the server!

### How It Works
Transforms entire user messages into clean, minimal transparent text images (Red, Blue, Gold) using Pillow (PIL) and sends them via Webhook without bulky background cards[cite: 4]. Mode state is toggled per-user[cite: 4].

* **Red Text Mode:** Converts all posted messages into red transparent images[cite: 4].
* **Blue Text Mode:** Converts all posted messages into blue transparent images[cite: 4].
* **Gold Text Mode:** Converts all posted messages into gold transparent images[cite: 4].
* **Normal Mode:** Deactivates text conversion and posts normally[cite: 4].

### Member Commands
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `/color` | Activate a colored truth text mode (Normal, Red, Blue, Gold). | `/color mode: Red` |
