# Tenis Liga Prečko — case study

![PHP 8.4](https://img.shields.io/badge/PHP-8.4-777BB4)
![MariaDB 11.4](https://img.shields.io/badge/MariaDB-11.4-003545)
![No framework](https://img.shields.io/badge/framework-none-lightgrey)
![No WordPress](https://img.shields.io/badge/CMS-none-lightgrey)

A league and court-booking platform for a tennis club in Zagreb, written from scratch in plain PHP and MariaDB —
no WordPress, no CMS, no framework. I designed, built and run it alone: code, database, server and security.

**Live:** https://tenisligaprecko.com

> **Why is there no source code here?** The platform is in production and holds real players' data,
> so the full code stays private. This repo explains how it works and the decisions behind it.
> I'm happy to walk through the real code in an interview.

<table>
  <tr>
    <td width="72%"><img src="docs/screenshots/home-desktop.png" alt="Homepage on desktop"></td>
    <td width="28%"><img src="docs/screenshots/home-mobile.png" alt="Homepage on a phone"></td>
  </tr>
</table>

---

## At a glance

| | |
| --- | --- |
| Matches recorded | **2,745** (1,159 in 2026 alone) |
| Players | **152** have played at least one match, **82** active right now — up from about 36 registered players at launch |
| Court bookings | **9,800+** since the booking module went live (Nov 2024) — **~475 a month** over the last 12 months, **+41%** year on year, peak 647 |
| Google Search | **~1,400 clicks and ~5,500 impressions a month**, average position ~5 (last 3 months) |
| Users on phones | **80%+** of search traffic — the whole UI is mobile-first |
| Leagues | **3** (singles, doubles, finals tournament) |
| Database | **42 tables**, MariaDB 11.4, utf8mb4 Croatian collation |
| In production since | **2024** |
| Team | **1** (me) |

## What it does

**Three leagues**
- **Singles league** — players are split into ranked groups (a pyramid of leagues) that change every month. Results, standings with tie-break rules (points → matches played → set difference → game difference → head-to-head), and archives of every past round.
- **Doubles league** — two equal tables, its own results, standings and archive.
- **Finals tournament (Završnica)** — twice a year, main draw and consolation draw shown as full brackets, even before the first match is played.
- **ELO ranking** — every player starts at 1500; an all-time ranking and a per-season ranking that resets every calendar year. Walkovers and placeholder players never affect ratings. Full rating history is stored.
- **Player profiles** with ELO history, match history and head-to-head stats.
- **League winners** are recorded automatically when the admin archives a round — no manual trophy entry.

**Court booking** — the most visited page on the site
- Live schedule for 6 courts with four kinds of slots: normal (anyone), league (logged-in league players only), tennis school (recurring) and a partner league.
- Business rules from the club, enforced on the server: booking window, daily and monthly limits, league slots that turn into normal slots if nobody books them by 10:00, blocked days when the club is closed.
- League bookings pick an opponent, so the homepage can show upcoming league matches.
- Confirmation e-mails, "add to calendar" link, weather forecast on the booking page.

**Admin panel**
- Used every day by two coaches with no IT background, on PC and phone.
- Results, groups, brackets, archives, bookings, recurring school slots, blocked users, season switch (winter/summer), notices.
- Designed to be boring on purpose: simple buttons, clear messages, no way to break data by accident.

## Architecture

```
public pages ─┐
              ├─ shared spine: connection · session · CSRF · template · header/footer
admin pages ──┘          │
                         ├─ cluster helpers: leagues · ELO · brackets · reservations · auth · gallery
                         └─ ui_helper: one component per UI element (search, table, pager, modal…)
                                           │
                                     MariaDB (37+ tables)
```

- **Plain PHP 8.4 + mysqli with prepared statements everywhere.** No ORM; small helpers (`db_one`, `db_all`, `db_exec`) keep queries short and safe.
- **One component, one function.** Every UI element (player search, tables, pagination, modals) exists once and is reused by every page, so a fix in one place fixes the whole site.
- **One stylesheet, one design system.** Vanilla CSS with design tokens, dark mode by default plus a light theme. jQuery and Bootstrap were removed from the public site in 2026.
- **Archives are snapshots.** Live tables hold the current round only; at the end of a round the admin archives it, and history never changes after that.

## Security

- Prepared statements for every query; output escaping against XSS
- CSRF tokens on every form, state changes only via POST, `SameSite=Lax` session cookies
- **Content-Security-Policy without `unsafe-inline` for scripts** on both public and admin pages
- HSTS, CAA DNS record, bcrypt password hashing, session lifecycle with regeneration and token cleanup
- Internal helper files return 404 if requested directly
- Cloudflare in front of the server, with a rate limit on login

## Infrastructure

- Ubuntu VPS that I administer myself (HestiaCP, Nginx + Apache, PHP-FPM)
- Cloudflare for DNS, SSL and caching
- Daily off-site database backups to Backblaze B2, plus provider snapshots
- Cron jobs for ELO recalculation and token cleanup; errors are e-mailed to me

## Problems I solved

**No double bookings without unique indexes.** Two people can click the same slot at the same moment, and booking
rules (limits, overlaps, slot types) can't be expressed as a simple unique key. Every booking runs inside a
transaction with a lock (`GET_LOCK` / `SELECT … FOR UPDATE`), re-checks all rules, and only then inserts.

**Deleting a player without breaking everyone else's history.** Players without matches are deleted. Players with
matches are anonymised ("Deleted player"), so their opponents' results, standings and ELO stay correct.

**Rewriting a live site without downtime.** In 2026 I rebuilt the whole public site (44 pages) into a new design.
Each page was prepared next to the old one as a hidden `*_v2.php`, tested on production, and all of them were
swapped in one night with a single script. Old files went to a quarantine folder outside the web root until the
error log stayed clean.

**Replacing 2.5-year-old booking code.** The original booking module was rewritten step by step: backend first,
then public endpoints, then the UI, each step tested on the live site before the next one.


## Screenshots

Player names are blurred on purpose — they are real people.

<table>
  <tr>
    <td width="72%"><img src="docs/screenshots/booking-desktop.png" alt="Court booking on desktop"></td>
    <td width="28%"><img src="docs/screenshots/booking-mobile.png" alt="Court booking on a phone"></td>
  </tr>
</table>

| Finals bracket | Player profile: ELO history |
| --- | --- |
| ![Finals bracket](docs/screenshots/finals-bracket.png) | ![Player ELO history](docs/screenshots/player-elo.png) |
| **Statistics (light theme)** | **Admin: bookings** |
| ![Statistics in light theme](docs/screenshots/stats-light.png) | ![Admin booking schedule](docs/screenshots/admin-bookings.png) |

## What's next

- Automated tests for the booking rules and the ELO calculation
- Automatic bracket progression for the finals tournament

---

Built by **Damir Peer** · [github.com/PeeroZg](https://github.com/PeeroZg)
