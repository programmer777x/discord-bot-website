# Discord Bot Feature Guide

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
| --- | --- | --- |
| `/automod word add` | Adds a new word or phrase to the blocked list. | `/automod word add word: spamlink` |
| `/automod word remove` | Removes a word or phrase from the blocked list. | `/automod word remove word: spamlink` |

## 2. Auto-Role & Server Verification

**Who can manage this:** Server Administrators & Moderators (`Manage Roles` permission required)

### How It Welcomes New Members

This system manages how new members get their roles and access the server. You can choose one of three setup styles:

* **Instant Role:** Automatically assigns a default role as soon as someone joins.

* **Button Verification Panel:** Places a friendly button in your welcome or rules channel. Members simply click **Accept Rules & Verify** to get their role.

* **Passcode Gatekeeper:** Hides access until new members type a secret password using the `/gatekeeper verify` command.

### Admin & Moderator Commands

| Command | What It Does | Example |
| --- | --- | --- |
| `/autorole set` | Chooses which role new members receive upon joining or verifying. | `/autorole set role: @Member` |
| `/gatekeeper setup role` | Posts an interactive verification button panel in the current channel. | `/gatekeeper setup role role: @Verified` |
| `/gatekeeper setup code` | Sets the secret password members must enter to gain access. | `/gatekeeper setup code code: SecretRuleCode2026` |

### Member Commands

| Command | What It Does | Example |
| --- | --- | --- |
| `/gatekeeper verify` | Enter the server's secret password to unlock channels. | `/gatekeeper verify code: SecretRuleCode2026` |

## 3. Moderation DM Notifications

**Who can manage this:** Server Administrators & Moderators (`Kick Members`, `Ban Members`, and `View Audit Log` permissions required)

### How It Works

Sends a clear direct message to members when they are kicked or banned so they know the reason and how to appeal, before the moderation action completes.

### Admin & Moderator Commands

| Command | What It Does | Example |
| --- | --- | --- |
| `/mod kick` | DMs the member first, then kicks them after the configured delay. | `/mod kick member: @User reason: Rule violation` |
| `/mod ban` | DMs the member first, then bans them after the configured delay. | `/mod ban member: @User reason: Spam` |
| `/mod config show` | Displays the current moderation DM templates and delay. | `/mod config show` |
| `/mod config kick-message` | Customizes the DM sent before a kick. | `/mod config kick-message text: You were kicked...` |
| `/mod config ban-message` | Customizes the DM sent before a ban. | `/mod config ban-message text: You were banned...` |
| `/mod config appeal-message` | Sets or clears an optional appeal link/instructions appended to kick and ban DMs. | `/mod config appeal-message text: Appeal at...` |
| `/mod config delay` | Sets how many seconds to wait after sending the DM before kicking/banning (1–30). | `/mod config delay seconds: 3` |

## 4. Support Ticket System

**Who can manage this:** Server Administrators & Staff (`Manage Channels` permission required)

### How It Works

Gives your members a private, button-based support desk. Clicking **Create Ticket** opens a private channel visible only to the member and your designated staff role, with built-in claim, close, and transcript tools.

### Admin & Staff Commands

| Command | What It Does | Example |
| --- | --- | --- |
| `/ticket setup` | Configures the ticket category, staff role, and optional transcript log channel. | `/ticket setup category: #Tickets staff_role: @Staff` |
| `/ticket panel` | Posts the interactive **Create Ticket** button panel in the current channel. | `/ticket panel` |
| `/ticket claim` | Claims the current ticket as the staff member handling it. | `/ticket claim` |
| `/ticket add` | Adds a member to the current ticket channel. | `/ticket add member: @Helper` |
| `/ticket remove` | Removes a member from the current ticket channel. | `/ticket remove member: @Helper` |
| `/ticket transcript` | Saves a transcript of the current ticket to the log channel. | `/ticket transcript` |
| `/ticket close` | Closes and archives the current ticket (usable by staff or the ticket owner). | `/ticket close` |

## 5. Reaction Roles

**Who can manage this:** Server Administrators (`Manage Roles` and `Add Reactions` permissions required)

### How It Works

Lets members self-assign roles by reacting to an embed panel. Supports both an interactive step-by-step builder and a fast text-based modal.

### Admin Commands

| Command | What It Does | Example |
| --- | --- | --- |
| `/reactionrole builder` | Opens an interactive panel builder with role pickers and emoji menus. | `/reactionrole builder` |
| `/reactionrole add` | Quickly creates a panel by pasting \`Emoji | Role Name\` lines. |

## 6. Mini-Games & Server Economy

**Who can use this:** Available to everyone in the server!

### How the Economy Works

Every member receives 100 bonus coins to start! You can claim free daily rewards, check your wallet, or play fun mini-games to build up your coin balance.

* **Daily Coins:** Collect 100 to 250 free coins every 24 hours.

* **Starting Balance:** Every new user starts with 100 coins automatically.

### Commands for Everyone

| Command | What It Does | Example |
| --- | --- | --- |
| `/economy daily` | Claim your free daily coins (available once every 24 hours). | `/economy daily` |
| `/economy balance` | Check how many coins you currently have in your wallet. | `/economy balance` |
| `/games coinflip` | Bet coins on a 50/50 coin toss (Heads or Tails). Win to double your bet! | `/games coinflip choice: Heads bet: 50` |
| `/games blackjack` | Play a hand of Blackjack against the bot dealer using interactive Hit and Stand buttons! | `/games blackjack bet: 100` |

## 7. E-Commerce & Wallet System

**Who can use this:** All commands live under `/ewallet`. Members can use `/ewallet balance`, `/ewallet transfer`, and `/ewallet shop`; Admins manage inventory, balances, settings, orders, and storefront webhooks (`Manage Roles` permission required for role fulfillment).

### Member Commands

| Command | What It Does | Example |
| --- | --- | --- |
| `/ewallet balance` | Check your wallet balance and recent transactions. | `/ewallet balance` |
| `/ewallet transfer` | Send credits to another server member (when enabled). | `/ewallet transfer member: @User amount: 50` |
| `/ewallet shop list` | Browse active digital products in the server shop. | `/ewallet shop list` |
| `/ewallet shop buy` | Purchase a product using your wallet balance (auto-delivers roles or license keys). | `/ewallet shop buy item_id: vip_pass` |

### Admin Commands

| Command | What It Does | Example |
| --- | --- | --- |
| `/ewallet admin add` / `remove` | Add or remove credits from a member's wallet. | `/ewallet admin add member: @User amount: 100` |
| `/ewallet admin link-email` | Link a store customer email to a Discord member for webhook fulfillment. | `/ewallet admin link-email email: user@example.com member: @User` |
| `/ewallet product add` / `remove` / `list` | Create, deactivate, or inspect shop products. | `/ewallet product list` |
| `/ewallet config show` / `transfers` / `currency` / `starter-balance` / `webhook-secret` | View or update economy and storefront webhook settings. | `/ewallet config show` |
| `/ewallet orders list` | View recent orders and their fulfillment status. | `/ewallet orders list` |

## 8. AI Companion & Voice

**Who can use this:** Chat, voice, status, and personal memory commands work for everyone (in servers and DMs). Setup and control commands are for Server Admins and the Bot Owner.

| Command | What It Does | Example |
| --- | --- | --- |
| `/chat` | Quick shortcut to chat with the AI companion. | `/chat message: Hey, what's up?` |
| `/companion chat` | Send a message to the AI companion. | `/companion chat message: Tell me a joke` |
| `/companion tts` | Turn text into voice audio (saves your voice pick). | `/companion tts text: Welcome! voice: English (Female)` |
| `/companion memory view` | See what the AI companion remembers about you. | `/companion memory view` |
| `/companion memory clear` | Delete your saved memories. | `/companion memory clear` |
| `/companion status` | Check active channels, mode, timing, and allowed bots. | `/companion status` |
| `/companion mode` | *(Admin)* Switch between Friend, Playful, Chill, Assistant, or Funny & Absurd (`funny` is excluded from auto/random mood rotation). | `/companion mode mode: Casual Friend (Default)` |
| `/companion pause` | *(Admin)* Pause auto-replies in this channel or server. | `/companion pause scope: This Channel minutes: 15` |
| `/companion resume` | *(Admin)* Turn auto-replies back on right away. | `/companion resume` |
| `/companion stop` | *(Admin)* Stop a bot-to-bot loop and pause for 60s. | `/companion stop` |
| `/companion say` | *(Admin)* Have the companion post a message in chat (optional `@target`, image/short video, `@role` ping, and Join Voice card). | `/companion say message: Hey everyone! target: @Alex` |
| `/companion cue` | *(Admin)* Give the companion an idea of what to say to someone in her own voice. | `/companion cue target: @Alex idea: ask how their project went` |
| `/companion replyto` | *(Admin)* Reply to a specific message link/ID or user's last message (auto AI, steered `idea`, or exact `message`; toggle `ping_author`). | `/companion replyto target: @Mika idea: cheer them up` |
| `/companion react` | *(Admin)* React to a message with 1–5 space-separated emojis (supports Unicode, `<:name:id>`, or `:name:` shortcodes). | `/companion react emoji: ❤️ 🔥 target: @Alex` |
| `/companion setup channel` | *(Admin)* Turn auto-reply on or off in a specific channel. | `/companion setup channel action: Add channel: #hangout` |
| `/companion setup channelmode` | *(Admin)* Lock a specific channel to one persona mode (e.g., `funny`) without changing the rest of the server. | `/companion setup channelmode channel: #comedy-lab mode: funny` |
| `/companion setup thought` | *(Admin)* Configure Daily Curious Thought window (`start_time`/`end_time`), active `days` (`all`, `weekdays`, `weekends`, or CSV like `mon,wed,fri`), `reroll`, or `enabled`—or run with no schedule options to post a fresh thought right away. | `/companion setup thought start_time: 12:00 end_time: 18:00 days: weekdays` |
| `/companion setup ignore` | *(Admin)* Ignore or unignore a user in this server. Unignoring resets their active jailbreak strike count to `0/3`. | `/companion setup ignore action: Unignore User user: @Member` |
| `/companion setup commands` | *(Admin)* Turn companion slash commands ON or OFF for non-owner users in this server (bot owner always has access). | `/companion setup commands enabled: On (Members can use commands)` |
| `/companion setup allowbot` | *(Admin)* Allow another AI bot to chat here safely (optional `creator:` so the companion knows who made them). | `/companion setup allowbot action: Add bot_id: @Mika creator: @Alex` |
| `/companion setup persona` | *(Admin)* Set your bot's custom name, personality, and Auto/Locked mood mode. | `/companion setup persona name: Nova style: friendly auto_mood: Auto (Dynamic Mood)` |
| `/companion setup chimein` | *(Admin)* Turn bot-to-bot chime-ins On or Off. | `/companion setup chimein enabled: On` |
| `/companion setup timing` | *(Admin)* Adjust reply cooldown and typing delay (seconds). | `/companion setup timing cooldown: 2 delay: 2` |
| `/companion setup idlechat` | *(Admin)* Turn quiet-chat topic starters On/Off and set minutes. | `/companion setup idlechat enabled: On min_minutes: 15 max_minutes: 45` |
| `/companion setup reactions` | *(Admin)* Turn context-matched emoji reactions On or Off. | `/companion setup reactions enabled: On` |
| `/companion setup model` | *(Admin)* Switch the active chat LLM model without restarting. | `/companion setup model preset: Groq: openai/gpt-oss-20b (Balanced)` |
| `/companion setup power` | *(Admin)* Turn the AI companion completely ON or OFF for this server (persists across restarts). | `/companion setup power enabled: Off (Silent in this server)` |
| `/companion presence` | *(Owner)* Set the bot's global Discord status dot (Online, Invisible/Offline, Idle, or DND). | `/companion presence status: Invisible / Appears Offline` |
| `/companion setup welcome` | *(Admin)* Configure humorous human & bot welcomes (`channel`, `bot_welcome_channel`, `bot_chat_channel`), rejoin guard, and offline catch-up. | `/companion setup welcome enabled: True channel: #welcome bot_chat_channel: #ai-plaza` |
| `/companion welcome_test` | *(Admin)* Preview a `human`, `rejoin`, or `bot` welcome message ephemerally. | `/companion welcome_test kind: New Bot / AI Member` |
| `/companion cleanup` | *(Admin)* Clean up old or junk memories right away. | `/companion cleanup` |

> **Tip:** Admins/owners can also say *"good night"* or *"wrap things up"* in chat to have her say good night to recent speakers and pause that channel until `@mentioned`. The AI companion also supports scheduled **Daily Curious Thoughts** (posting one non-repeating everyday-life question inside a customizable random time window—default `12:00`–`18:00`—with active days, anti-cluster spacing, active-room courtesy, and a live `Next:` preview + **Re-roll** button in Command Center). For multi-bot stats, chat logs, nicknames, persistent server pinning (`Pinned #N`), per-channel mood overrides, Daily Thought controls & history (the **Daily Thoughts** tab), and quick server controls, run `python command_center.py`.

## 9. Umineko Truths (Pillow)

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

## Recent Additions (Dec 26, 2026)

### Hangman Word Rotation & Companion Banter

* **Persistent Shuffle-Bag (`data/hangman_history.json`):** Hangman ships with **300 unique curated words** (5 categories × 3 difficulties × 20/bucket). Played words are saved per server to `data/hangman_history.json` (auto-created outside `features/`). Add `data/*.json` to `.gitignore` before committing.
* **Reaction Controls (`.env`):**
  * `HANGMAN_REACT_CHANCE=0.35` — Probability `0.0–1.0` per eligible guess (`0` disables)
  * `HANGMAN_REACT_COOLDOWN_SECONDS=12` — Minimum seconds between reactions in the same channel
  * `HANGMAN_REACT_MAX_QUIET_GUESSES=4` — Guarantees a reaction after N quiet guesses in a row (`0` disables pity trigger)
* **Zero-Spoiler Hint & Mood Quips:** Hint, guess, win, loss, and Give Up banter use a dedicated zero-history prompt with plain-English life counts, emoji-safe quote stripping, and no hint definition text sent to the AI.

### AI Moderation (Phase 1)

* **Groq Fallback Default:** `AIM_GROQ_MODEL=openai/gpt-oss-20b` (balanced speed, JSON reliability, and daily quota).

### Non-Hangout Auto-Redirect & DM Commands (Dec 29, 2026)

* **`/companion setup redirect`:** Configure a target hangout channel (e.g., `#ai-plaza`) so non-admin `@mentions` or replies outside Auto-Reply Channels get one friendly clickable redirect (12 rotating white-label lines, `300s` default per-user cooldown, admin bypass `ON` by default). Run with no options to view current settings.
* **Private Friend DMs:** `/companion cue` and `/companion say` now work inside user-to-user DMs (automatically switching to a public slash-command followup like `/chat`, while keeping clean no-header messages in server channels).

### Conditional Lorebook & Memory Privacy (Dec 30, 2026)

* **Optional Creator Lore (`.env`):** Set `COMPANION_CREATOR_NAME` (and optionally `COMPANION_FAMILY_LORE`) to customize family/origin replies. Lore is injected **conditionally** via `COMPANION_LOREBOOK` only when relevant keywords appear, keeping unrelated chats and `/companion cue` clean.
* **Memory Privacy Guard:** Personal facts (`relationship`/`preference` categories, speaker names, pets/companions/bots/family) are automatically clamped to `scope_type="user"` during extraction so they stay isolated per user and never leak via shared server (`guild`) memories.
* **Redirect Arrival & Reactions:** Redirected users who hop into the target channel receive a natural white-label arrival greeting thanking them for moving over, and emoji reaction rules now cover common greetings and casual banter.
* **Right-Click `Apps → Post with Companion` (Zero-Save `Ctrl+V` Repost):** Admin/Owner only. Paste 1–10 images or short videos (`.mp4`/`.mov`/`.webm`) directly into any message inside the server, right-click → **Apps → Post with Companion**, pick your **Target Channel**, optional **Ping Roles (up to 5)**, and optional **Voice Channel** (auto-adds Discord's native **`Join Voice`** card), then click **Write Cue (AI)**, **Write Exact Text**, or **Post Now (No Text)** to repost plain images with no message text. Images are re-uploaded standalone from RAM (up to 10 MB each), so you can delete your original pasted message immediately.
* **Slash Command Backup (`/companion say` & `/companion cue`):** Both commands also accept optional `image`, `ping_role`, and `voice_channel` parameters for single-role posts with a real ping and **`Join Voice`** card.
* **Right-Click `Apps → React with Companion`:** Admin/Owner only. Right-click any message to pop up a quick modal and add 1–5 space-separated emojis (Unicode or custom shortcodes) with zero message-ID copying.
* **Right-Click `Apps → Reply with Companion`:** Admin/Owner only. Right-click any message to **Auto-Reply (AI)**, **Write Cue (AI)**, or **Write Exact Reply**, with a **`Ping Author: ON / OFF`** toggle.

### Auto-Role Promotion & Bot Role Sorting

* `/autorole promote setup` — Configure target promotion role, schedule (`interval_days: 7` weekly or `1` daily, `check_day`, `check_time`), thresholds (`min_messages`, `min_active_days`, `min_days_in_server`, `min_reacts`, `min_posts`), and optional announcement/log channels.
* `/autorole report` — Ephemeral status report showing ready members and exact missing requirements for everyone not yet promoted.
* `/autorole promote run` — Manually run the promotion check right now.
* `/autorole setbotrole` — Set a shared role automatically assigned to newly joined bots/AI members.
* `/autorole sortbots` — Alphabetically sort managed bot integration roles below the bot's top role (custom roles stay untouched).