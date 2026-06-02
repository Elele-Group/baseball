<div align="center">

```
 ██████╗  █████╗ ███████╗███████╗██████╗  █████╗ ██╗     ██╗
 ██╔══██╗██╔══██╗██╔════╝██╔════╝██╔══██╗██╔══██╗██║     ██║
 ██████╔╝███████║███████╗█████╗  ██████╔╝███████║██║     ██║
 ██╔══██╗██╔══██║╚════██║██╔══╝  ██╔══██╗██╔══██║██║     ██║
 ██████╔╝██║  ██║███████║███████╗██████╔╝██║  ██║███████╗███████╗
 ╚═════╝ ╚═╝  ╚═╝╚══════╝╚══════╝╚═════╝ ╚═╝  ╚═╝╚══════╝╚══════╝
        T R A C K E R
```

**The only baseball platform built for fans who actually care.**

[![Live](https://img.shields.io/badge/status-live-brightgreen?style=flat-square)](/)
[![Invite Only](https://img.shields.io/badge/access-invite%20only-gold?style=flat-square&color=F0C533)](/)
[![Built With](https://img.shields.io/badge/built%20with-React%20%2B%20Framer%20Motion-blueviolet?style=flat-square)](/)

</div>

---

## ⚾ What Is This?

Baseball Tracker is not your average stats site. It's a **full-blown baseball experience** - live scores, deep analytics, a leveling fan system, community features, and more, all wrapped in a cinematic dark UI that actually feels good to use.

It's invite-only. You earn your way in by passing a baseball trivia challenge. If you know the game, you belong here.

---

## 🔥 Features

### 📺 Live Game Experience
- **Cinematic hero card** on the home page - ambient team color gradients shift in real time based on the featured game
- **Live score pulse** - the hero card border glows and the team logo expands when your team scores a run
- **Game Pulse Rail** - horizontal scroll of every game today with live indicators
- **Live Now Grid** - 2-column scoreboard of all in-progress games, auto-refreshing
- **Play-by-play feed** built in, with **per-play Statcast tags** (distance, exit velocity, and launch angle on every batted ball)
- **Live at-bat panel** - pitch-by-pitch with velocity, pitch type, and a live strike-zone plot showing where each pitch landed
- **Full box scores** - complete batting and pitching lines for both teams, right in the game sheet, with every name linking to the player's profile
- **Mini scorebug** - a floating live score that follows you around the site whenever your followed team is playing; tap it to jump straight into the game
- **Premium ballpark weather** - a condition-aware animated card (dynamic sky, day/night, live rain/snow) with feels-like, humidity, a game-time hourly strip, dome/roof handling, and a baseball **wind-factor gauge** (wind blowing out to / in from center field = helps or hurts home runs), on the home hero, team zones, and inside the game view

### 📊 The Data
- **Player Profiles** - a full page for every player at `/players/:id`: career year-by-year stats, last-15 game log, situational splits (vs L/R, home/away), and a live **Statcast percentile strip** (xwOBA, exit velo, barrel%, hard-hit%, K/BB%, whiff%, sprint speed for hitters; velocity, whiff%, and contact-quality for pitchers) ranked against the qualified MLB field. Every player name across the site - leaders, box scores, transactions, the command palette - links straight here.
- **Scores** with real-time updates
- **Full Schedule** - every game, every day
- **Standings** with playoff race visualizations, run differential scatter plots, and division breakdowns
- **Stats** - batting and pitching leaders, searchable across all 30 teams
- **Analytics** - deep-dive charts, stat profile radars, head-to-head comparisons
- **Statcast** - a dedicated Baseball Savant destination with hitter and pitcher leaderboards (exit velocity, barrel%, hard-hit%, xwOBA, sprint speed, fastball velocity, whiff%, and more), each ranked against the qualified field with every player linking to their profile
- **Weather** - a league-wide ballpark weather page with a live US **weather map** (a colored pin per park), a **"Hitter's Parks Today"** ranking (where the ball is carrying right now), and a sortable grid of all 30 parks (temp, wind, HR factor, rain). Includes a **°F / °C toggle** (switches wind to km/h too) that applies everywhere
- **Ballparks** - a profile for every one of the 30 parks: a **to-scale field diagram** built from real MLB outfield dimensions, capacity/surface/roof/elevation, a hitter-vs-pitcher **park-factor** gauge, curated **history, quirks, and an iconic moment**, plus live weather. Searchable, sortable index at `/ballparks`, deep-linked from Weather, Team Zones, and the game view
- **The Rundown** - a daily digest that ties the day together: last night's finals, today's slate, the hottest-hitting parks (where the ball is carrying), and a league-pulse snapshot of leaders and hot teams
- **Awards Races** - live MVP / Cy Young / Rookie of the Year trackers for both leagues, ranked by a **transparent composite score** (you can see the stat weights), with every candidate linking to their profile
- **Injury Report** - a league-wide injured-list tracker pulled from 40-man roster status, filterable by team and IL length (10/15/60-day), with players linking to profiles
- **On This Day** - a curated "this day in baseball history" feed of the game's most famous moments, with a date stepper to browse the calendar
- **Insights (Pulse)** - league-wide trend analysis
- **Compare** - side-by-side team and player breakdowns
- **Rookie Watch** - top prospects with monthly stat arcs and radar charts
- **MiLB** - Minor League scores, standings, and full farm-system affiliate trees
- **Prospect Rankings** - every org's top farmhands ranked by our own model (production + level + age), with position, level, age, estimated ETA, and live MiLB stats - found under MiLB > Farm Systems
- **College Baseball** - scores and schedules beyond the pros
- **Transactions** - scrolling ticker of every MLB move
- **Highlights** - best plays organized by date

### 🌐 Fan Hub
- **Live Global Chat** - real-time with reactions, moderation, and role badges
- **Pick'em** - predict game outcomes and earn coins. Leaderboard tracked weekly
- **Fan Versus** - 1v1 prediction battles against specific fans
- **Hot Takes** - post your spiciest opinions and let the community react
- **Polls** - community votes on the big questions
- **Daily Trivia** - test your baseball knowledge every day
- **Baseball Bingo** - play bingo cards live during games
- **Social Posts** with emoji reactions, comments, and pinning

### ⚡ Fan Progression System
- **XP & Coins** earned through everything you do - posting, picking, chatting, logging in
- **10 fan levels** from Rookie to Legend, each with a unique name and icon
- **Animated XP ring** on your profile card with a live progress bar
- **Level-up confetti** - full cannon burst of colored confetti and baseball emojis when you rank up
- **Fan streak** - fire badge for consecutive days of activity
- **Title Shop** - unlock and equip display titles earned through achievements
- **Fan Card Share** - export a canvas-generated PNG of your fan stats to share anywhere
- **Statcast Card Share** - generate a shareable PNG of any player's Statcast percentile card (headshot, team, and the savant red-blue bars) straight from their profile

### 🎯 Daily Missions
Four missions refresh every day:
- **Show Up** - just log in
- **Make Some Noise** - drop a post or hot take in the Fan Hub
- **Lock In Your Pick** - make a Pick'em prediction
- **Earn Your Stripes** - rack up 50+ XP from any activity

Complete all four and get a confetti celebration.

### 🔔 Notifications & My Feed
- **Follow teams and players** - the follow button on any team zone or player profile feeds a personalized system
- **Push alerts** - opt in to browser push and get notified when your team's game starts, the lead changes, or it goes final (powered by Web Push + a server-side game-state poller)
- **In-app notification center** - a bell icon in the top bar with an unread badge and your full alert history
- **My Feed** - a personalized block on the home page showing every followed team's game today (live score, next start time, or final result) plus quick links to your followed players

### 🏟️ Team Zones
Every MLB team has its own **Fan Zone** at `/teams/:id`:
- Team hero card with holographic tilt effect
- Live game chip (score or time)
- Standings stats (W-L, rank, streak)
- Live ballpark weather when the team is home
- Top fans leaderboard
- Quick links to standings, schedule, stats, and Pick'em
- Follow button to add the team to your favorites

### 🔍 Command Palette
Hit `⌘K` (or `Ctrl+K`) to open the command palette:
- Search all 25 pages instantly
- Click any MLB team to see a **live two-column preview panel** with W-L record, division rank, streak, run differential, home/away/last 10 splits, and action buttons
- **Easter eggs** hidden in the search - try typing "banana", "GOAT", "home run", and more
- Recent search history

### 🎨 UI / UX
- **Holographic card effect** - 3D tilt + radial shine follows your cursor on key cards
- **Page transitions** - smooth spring-animated fade/slide between every route
- **Pull-to-refresh** - pull down on mobile to see a spinning ⚾ that refreshes all data
- **Ambient orbs** - the home page background shifts colors based on the featured game's team colors
- **Live Activity Feed** - real-time ticker of what other fans are doing right now
- **Broadcast banner** - admins can push site-wide announcements
- **Customizable widget dashboard** - drag, reorder, and toggle widgets on the home page
- Every animation runs on a consistent spring physics system for that native-app feel

### 📖 Field Guide & Rule Book
- **Field Guide** - an interactive, searchable FAQ with category filters and smooth accordions that walks through every part of the app, complete with **live mini-visuals** (real percentile bars, a strike-zone plot, the mini scorebug, an XP ring) embedded right in the answers
- **Rule Book** - the official rules of baseball in plain English, in the same searchable format, organized by topic (the basics, batting, base running, pitching, fielding, umpires) with official rule references, a baseball field diagram, and the modern 2023+ rules (pitch clock, shift restrictions, bigger bases, disengagement limits, extra-innings runner)
- One page, two modes - toggle between Guide and Rules, each with its own search and category pills

### 🍌 Banana Ball
Dedicated section for the Savannah Bananas - scores, schedule, standings, and news for the world's most chaotic baseball league.

### 🛡️ Administration
- Full admin dashboard with sparkline charts (new signups, posts, XP earned, reports over 14 days)
- Feature toggle panel - enable/disable any page on the entire site instantly
- Invite code management
- User search and profile management
- Ban system with severity levels (warn, restrict, full) and appeal workflow
- Report queue with moderation tools
- XP and coin adjustment tools (with confirmation prompts on every change)
- Feature toggles driven by a single source of truth, so every page gate (including Players, Statcast, and Notifications) is always manageable
- **Push broadcast tool** - send a push + in-app notification to all subscribers, a team's followers, or a single user, with live subscriber counts and game-poller status
- Broadcast banner system
- Custom title creator

---

### ⚖️ Footer & Legal
- **Site footer** on every page crediting **Elele Group** (the studio that builds and operates Baseball Tracker), with quick links to the guide and legal pages and the MLB data disclaimer
- **Privacy Policy** (`/privacy`) and **Terms of Service** (`/terms`) - clean, plain-English, app-specific legal pages with a Privacy/Terms toggle, publicly reachable

## 🎟️ How to Get In

Baseball Tracker is **invite-only** - and that holds even if you sign in with Google or Discord. Two ways in:

- **Have an invite code?** Create your account (or sign in with Google/Discord, then redeem the code) and you're in instantly.
- **No code?** Start with Google/Discord (or email), pass the **baseball trivia challenge**, tell us why you want in, and your request goes to an admin. Once approved, you're in - no code needed.

Social sign-in just makes requesting easier; it never skips the gate. No casual fans. No bots. Just people who actually love the game.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Animations | Framer Motion |
| Styling | Tailwind CSS |
| Backend | Node.js, Express |
| Database | Supabase (PostgreSQL) |
| Data | MLB Stats API, Open-Meteo |
| Auth | Supabase Auth |

---

## 📅 What's Been Built

| Version | Features Added |
|---|---|
| **v1** | Core MLB data pages (scores, standings, schedule, stats) |
| **v2** | Fan Hub - chat, posts, reactions, leaderboard, XP system |
| **v3** | Pick'em, Fan Versus, Polls, Trivia, Bingo |
| **v4** | Analytics, Insights, Compare, Rookie Watch, MiLB, College |
| **v5** | Highlights, Transactions, Banana Ball, News |
| **v6** | Command palette with team preview panel + easter eggs |
| **v7** | Home revamp - cinematic hero, ambient orbs, XP ring, explore rail |
| **v8** | Daily missions, live activity feed, holographic cards, Team Zones, ballpark weather, fan card share, pull-to-refresh, score celebration pulse, confetti cannon, page transitions |
| **v9** | Prospect Rankings - per-org farm-system top prospects ranked by our own model, with position, level, age, ETA, and live MiLB stats |
| **v10** | Major expansion - player profiles + Statcast (profiles, leaderboards, shareable cards), deeper live gameday (pitch-by-pitch at-bat, box scores, per-play Statcast, mini scorebug), push notifications + My Feed, premium weather + full ballpark profiles, the daily Rundown, Awards Races, Injury Report, On This Day, an interactive Field Guide + Rule Book, footer + legal pages, a two-mode login that closes the OAuth invite gap, and admin upgrades |

---

## 📣 Stay Connected

This is a living project. New features drop regularly. If you're in, you'll see the broadcast banner when something big lands.

---

<div align="center">
<sub>Built for fans. By a fan.</sub>
</div>

---
---

<!--
================================================================================
  PLAIN TEXT VERSION
  Copy everything below this comment for non-markdown sites
  (Reddit old, Discord plain, forums, Twitter/X threads, etc.)
================================================================================
-->

## PLAIN TEXT ADVERTISEMENT

```
=======================================================
  BASEBALL TRACKER - The Ballpark, Online.
=======================================================

The only baseball platform built for fans who actually give a damn.

Live scores. Deep stats. A whole community. And it looks incredible.

-------------------------------------------------------
  WHAT IT IS
-------------------------------------------------------

Baseball Tracker is not a stats lookup tool. It's a full baseball
experience - cinematic live scores, analytics that go way deeper
than ESPN, a fan progression system with XP and levels, community
features, team zones for all 30 clubs, and more.

Dark theme. Buttery animations. Actually fun to use.

It's invite-only. You have to pass a baseball trivia challenge to
get in. If you know the game, you belong here.

-------------------------------------------------------
  THE DATA
-------------------------------------------------------

* Player Profiles - career stats, game logs, splits, and live Statcast percentiles for every player (every name on the site links here)
* Gameday - live pitch-by-pitch at-bat with strike-zone plot, full box scores, per-play Statcast (distance/exit velo/launch angle), and a roaming mini scorebug for your team
* Statcast - Baseball Savant hitter and pitcher leaderboards (exit velo, barrel%, xwOBA, sprint speed, fastball velo, whiff%) ranked against the qualified field
* Live Scores - real-time with animated score updates
* Standings - playoff race, run differential, division breakdowns
* Schedule - every game every day
* Stats - batting and pitching leaders for all 30 teams
* Analytics - deep charts, stat radars, trend analysis
* Compare - side-by-side team and player breakdowns
* Rookie Watch - top prospects with monthly arc charts
* MiLB - Minor League scores, standings, and farm-system affiliate trees
* Prospect Rankings - every org's top prospects ranked by production, level, and age, with position, ETA, and live stats
* College Baseball - scores beyond the pros
* Transactions - live ticker of every MLB move
* Highlights - best plays by date
* Weather - premium condition-aware ballpark weather cards (animated sky, feels-like, hourly, wind-factor gauge for home runs) + a league Weather page with a live US map and a "Hitter's Parks Today" ranking
* Ballparks - a profile for all 30 parks: to-scale field diagram from real MLB dimensions, capacity/surface/roof/elevation, park-factor gauge, curated history & quirks, and live weather
* The Rundown - daily digest: last night's finals, today's slate, hottest-hitting parks, and a league-pulse snapshot
* Awards Races - MVP / Cy Young / Rookie of the Year trackers for both leagues, ranked by a transparent score
* Injury Report - league-wide injured-list tracker, filterable by team and IL length
* On This Day - curated this-day-in-baseball-history moments with a date stepper

-------------------------------------------------------
  FAN HUB (THE COMMUNITY)
-------------------------------------------------------

* Live Global Chat with reactions and role badges
* Pick'em - predict games, earn coins, top the leaderboard
* Fan Versus - 1v1 prediction battles
* Hot Takes - post opinions, let the community react
* Polls, Daily Trivia, Baseball Bingo
* Social posts with emoji reactions and comments

-------------------------------------------------------
  FAN PROGRESSION
-------------------------------------------------------

Everything you do earns XP and coins. Post, pick, chat, log in -
it all counts. There are 10 fan levels from Rookie to Legend.

* Animated XP ring with live progress bar
* Full confetti cannon on level-up
* Fan streak fire badge for daily activity
* Title Shop - unlock and equip display titles
* Fan Card Share - export your stats as a shareable image
* Statcast Card Share - export any player's Statcast percentile card as a shareable image
* Daily Missions - 4 tasks that refresh every day for bonus XP
* Notifications - follow teams/players, get browser push for first pitch, lead changes, and finals, plus an in-app notification center and a personalized My Feed

-------------------------------------------------------
  TEAM ZONES
-------------------------------------------------------

Every MLB team has its own Fan Zone. Hit up /teams/[id] to see:
- Live game chip (score or upcoming time)
- Standings stats: W-L, rank, streak
- Live ballpark weather when they're home
- Top fans from the community
- Quick links to standings, schedule, stats, Pick'em

-------------------------------------------------------
  THE UI
-------------------------------------------------------

This isn't a Bootstrap template. The UI is genuinely built:

* Holographic card tilt effect on hover (like a real card)
* Page transitions with spring physics on every route change
* Pull-to-refresh on mobile with a spinning baseball indicator
* Home page background shifts to match the featured game's team colors
* Score pulse - border and logo glow when your team scores live
* Command palette (Ctrl+K / Cmd+K) with live team stats preview
* Hidden easter eggs in the search bar
* Live activity feed showing what other fans are doing right now
* Fully customizable widget dashboard on the home page

-------------------------------------------------------
  FIELD GUIDE & RULE BOOK
-------------------------------------------------------

* Field Guide - interactive searchable FAQ with category filters, smooth
  accordions, and live mini-visuals (percentile bars, strike zone, scorebug)
  embedded in the answers
* Rule Book - the official rules of baseball in plain English, same format,
  with rule references, a field diagram, and the modern 2023+ rules
  (pitch clock, shift ban, bigger bases, extra-innings runner)

-------------------------------------------------------
  BANANA BALL
-------------------------------------------------------

Dedicated section for the Savannah Bananas - scores, schedule,
standings, and news. Because sometimes baseball needs to be weird.

-------------------------------------------------------
  WHO MAKES IT
-------------------------------------------------------

Baseball Tracker is built and operated by Elele Group (elele.group),
a UK web studio. Every page has a footer with links to the Privacy
Policy and Terms of Service. Not affiliated with MLB - game data comes
from the MLB Stats API and Baseball Savant.

-------------------------------------------------------
  HOW TO GET IN
-------------------------------------------------------

Baseball Tracker is invite-only - even via Google/Discord. Two ways in:

* Have an invite code? Create an account (or sign in with Google/Discord
  then redeem it) and you're in instantly.
* No code? Sign in with Google/Discord or email, pass the baseball trivia
  challenge, write a short note, and an admin reviews your request. Approved
  = you're in, no code needed.

Social sign-in just makes requesting easier - it never skips the gate.
No casuals. No bots. Just people who love baseball.

-------------------------------------------------------
  TECH (for the nerds)
-------------------------------------------------------

React 18 + TypeScript + Vite
Framer Motion for all animations
Tailwind CSS
Node.js + Express backend
Supabase (PostgreSQL + Auth)
MLB Stats API + Open-Meteo weather
Canvas API for fan card image generation

-------------------------------------------------------
  Built for fans. By a fan.
-------------------------------------------------------
```
