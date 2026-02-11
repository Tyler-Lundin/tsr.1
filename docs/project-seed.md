# Project Seed: ClipForge

_A Twitch growth bot + dashboard with clips, points, and community loops._

## One-liner

ClipForge is a Twitch bot + web dashboard that:

1. makes clipping and highlight capture effortless, and
2. runs a simple, motivating channel points-style economy (watch-time points + redemptions + leaderboards).

---

## Goals

- **Reduce friction** for the streamer: “something cool happened” → one action → clip logged and reviewable.
- **Increase retention**: points + redemptions + weekly leaderboards.
- **Increase discovery**: consistent clip backlog for Shorts/TikTok/YouTube.

---

## Target users

- **Streamer**: wants clips, less admin work, simple growth systems.
- **Mods**: want safe controls and quick actions.
- **Viewers**: want fun, lightweight ways to participate.

---

## Core loop

1. Viewers watch → earn points
2. Viewers spend points → redemptions trigger fun outcomes
3. Streamer hits “Hype” → clips get created + queued for review
4. Best clips get posted → more discovery → more viewers

---

## MVP (V1) feature set

### 1) Twitch Chat Bot

- Commands:
  - `!clip` (mods/streamer only): creates a Twitch clip, posts link, logs metadata
  - `!points` shows viewer balance
  - `!leaderboard` weekly top points
  - `!redeem` lists available redemptions (optional; can be dashboard-only in V1)
  - `!discord`, `!schedule`, `!so <channel>`
- Rate limits:
  - Global cooldown for bot responses (ex: 2s)
  - Per-command cooldowns (ex: `!clip` 60s)

### 2) Points System

- Earn rules:
  - +1 point per minute watched (active in chat OR present in chatters list)
  - Optional bonuses:
    - +10 first chat of day
    - +25 for raiding in
    - +50 for gifted sub (if you want to track)
- Spend rules:
  - Redemptions cost points, have cooldowns, and may be limited per stream.

### 3) Redemptions (start with 5–10)

Examples (channel-safe, fun, low effort):

- Hydrate (10)
- Stretch (10)
- “Wheel Spin” (50)
- “Choose loadout” (75)
- “No HUD for 5 min” (100)
- “Drop your sensitivity” (100)
- “Play with a handicap” (150)

Each redemption:

- Cost
- Cooldown (global + per-user)
- Enabled/disabled
- Trigger action (chat response + optional overlay trigger)

### 4) Web Dashboard (Streamer + Mods)

Pages:

- **Clips Inbox**
  - list: clip URL, timestamp, game/category, who triggered it, notes
  - actions: Keep / Trash / Tag / Export
- **Points + Redemptions**
  - create/edit redemption: cost, cooldown, limits, enabled
  - manual grant/deduct points (mod-only)
- **Leaderboards**
  - weekly/all-time top viewers
- **Quick Actions**
  - “Hype Button” (logs a marker and optionally triggers `!clip` with cooldown)

---

## Nice-to-have (V2)

- Auto “moment detection” using chat velocity spikes
- Discord autopost: “clip of the day”
- “Quest board” weekly goals for chat
- Export package for Shorts: titles + tags + timestamps

---

## Non-goals (for MVP)

- Full video editing pipeline
- Multi-channel SaaS
- Complex ML-based highlight detection

---

## System requirements

- Reliable reconnection to Twitch chat
- Secure storage of Twitch OAuth tokens
- Audit log for mod actions (points changes, redemption edits)

---

## Data model (initial)

### Tables

- `users`

  - `id` (uuid)
  - `twitch_user_id` (text, unique)
  - `display_name` (text)
  - `role` (enum: streamer, mod, viewer)
  - `created_at`

- `points_ledger`

  - `id` (uuid)
  - `twitch_user_id` (text, index)
  - `delta` (int) // +earn, -spend
  - `reason` (text) // "watch_minute", "redeem:hydrate"
  - `source` (enum: system, mod, redemption)
  - `created_at`

- `redemptions`

  - `id` (uuid)
  - `name` (text)
  - `cost` (int)
  - `cooldown_seconds` (int)
  - `per_user_cooldown_seconds` (int)
  - `enabled` (bool)
  - `action_type` (enum: chat_message, overlay_trigger)
  - `action_payload` (json)
  - `created_at`

- `redemption_events`

  - `id` (uuid)
  - `redemption_id` (uuid)
  - `twitch_user_id` (text)
  - `status` (enum: approved, rejected, fulfilled)
  - `created_at`

- `clips`

  - `id` (uuid)
  - `clip_id` (text, unique)
  - `url` (text)
  - `created_by` (twitch_user_id)
  - `game` (text)
  - `title` (text)
  - `tags` (text[])
  - `status` (enum: inbox, kept, trashed, exported)
  - `created_at`

- `audit_log`
  - `id` (uuid)
  - `actor_twitch_user_id` (text)
  - `action` (text)
  - `payload` (json)
  - `created_at`

---

## Twitch integration (event + commands)

### Required capabilities

- Chat read + write (commands and responses)
- Create clip via Twitch API
- Subscribe to EventSub:
  - stream online/offline
  - channel.follow (optional)
  - channel.raid (optional)
  - channel.subscription (optional)

### Basic command permissions

- Streamer/mod only: `!clip`, `!grant`, `!deduct`, redemption edits
- Everyone: `!points`, `!leaderboard`, `!redeems`

---

## MVP build plan (checklist)

### Phase 0: Repo + deploy scaffolding

- [ ] Next.js app (dashboard + API routes) OR separate bot server
- [ ] Postgres + migrations
- [ ] Env var management

### Phase 1: Auth

- [ ] Twitch OAuth login (streamer)
- [ ] Store token securely
- [ ] Basic role assignment (streamer as admin)

### Phase 2: Bot + `!clip`

- [ ] Connect to chat
- [ ] Implement `!clip` cooldown + permission check
- [ ] Create clip via API, save to `clips`, post link

### Phase 3: Points engine

- [ ] Watch-time ticker (every 60s) awards points to active chatters
- [ ] Ledger entries + balance query
- [ ] `!points` and `!leaderboard`

### Phase 4: Redemptions

- [ ] Redemption config in dashboard
- [ ] Redeem flow + cooldown checks
- [ ] Ledger spend entries
- [ ] Bot response + optional overlay trigger

### Phase 5: Clips Inbox UI

- [ ] List + filtering + tagging
- [ ] Keep/Trash/Export

---

## Success metrics

- Clips created per stream
- Shorts backlog created per week
- Unique chatters per stream
- Returning viewers (weekly)
- Redemption usage rate
- Follow/Discord join conversion after CTA posts

---

## Guardrails

- Hard limits: max redemptions per user per hour
- “Quiet mode” if chat velocity is high
- Mod-only dangerous actions
- Full audit trail for point changes

---

## Tech decisions (suggested defaults)

- Bot: Node + `tmi.js`
- API: Next.js route handlers or Express
- DB: Postgres
- Auth: Twitch OAuth
- Hosting: small VPS + Docker (Coolify-friendly)

---

## Demo scenario (what you show first)

1. Viewer joins, earns points over a few minutes
2. Viewer redeems “Wheel Spin” and it triggers an overlay or chat callout
3. Streamer hits “Hype” and bot creates a clip + it appears in Clips Inbox
4. Streamer tags it “clutch” and exports the link for Shorts
