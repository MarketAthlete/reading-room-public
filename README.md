<!-- readme-standard: 2026-11-02 -->
<img src="banner/banner.svg" alt="MarketAthlete, the reading room, for visitors: threads grow from one point toward five others, in vermilion on a dark ground." width="100%">

# <img src="assets/icons/door-open.svg" width="32" height="32" alt=""> `MarketAthlete` · the reading room, for visitors

*Only the pages an owner of this home has chosen to share.*

This room is part of the home on GitHub of Erkan, who publishes as Market Athlete. A friend in Erkan's community set
the home up as a gift, and looks after it until Erkan wants the keys. What stays here is Erkan's to decide.

[![Open the reading room](https://img.shields.io/badge/open-the_reading_room-d63c1a?style=flat-square)](https://marketathlete.github.io/reading-room-public/)
![Kind](https://img.shields.io/badge/Kind-public_room-4f170b?style=flat-square)
![Changed](https://img.shields.io/badge/Changed-2026--12--02-a32e14?style=flat-square)
![For](https://img.shields.io/badge/For-visitors-64748b?style=flat-square)

<img src="assets/icons/map-pin.svg" width="16" height="16" alt=""> **You are here:** MarketAthlete › `reading-room-public` · public, served by GitHub Pages from `main` · twin of `reading-room` (private): only the paths an owner lists arrive here

## <img src="assets/icons/compass.svg" width="24" height="24" alt=""> TL;DR

1. <img src="assets/icons/eye.svg" width="16" height="16" alt=""> **Read it at [marketathlete.github.io/reading-room-public](https://marketathlete.github.io/reading-room-public/).** The front page lists every page that has been shared here, and shows the door to the members' room.
2. <img src="assets/icons/book-open.svg" width="16" height="16" alt=""> **Two pages are on the shelf.** *How this house is built* is the idea of Erkan's house on the web. *Where every word comes from* is the rule behind what the house says, and how to suggest a change. Both sit in `000-start-here/` once the first copy has run.
3. <img src="assets/icons/search.svg" width="16" height="16" alt=""> **Search engines may list this room.** Erkan's house on the web is somewhere else: [marketathlete.github.io](https://marketathlete.github.io/).

## <img src="assets/icons/footprints.svg" width="24" height="24" alt=""> What is on the shelf, and how more arrives

| | Page | What it says |
| --- | --- | --- |
| <img src="assets/icons/map.svg" width="16" height="16" alt=""> | *How this house is built* (`000-start-here/how-this-house-is-built.md`) | a floor plan drawn in chalk, three fires, two schemes named for two sessions of the trading day, a heat dial, and a pantry so nobody is lost. No trackers, no cookies, no forms |
| <img src="assets/icons/book-marked.svg" width="16" height="16" alt=""> | *Where every word comes from* (`000-start-here/where-every-word-comes-from.md`) | every quotation in the house is one Erkan has published, with its page and the day it was read. A room with nothing in it yet says "Kept for Erkan" |

These two were listed on 2 December 2026, so that the room does not open empty. If they are not here yet, the first copy has not run. Neither is in Erkan's voice, and Erkan can take either one back.

**What may come next.** Only pages an owner chooses. The private room's list holds examples, ready and switched off: the room's *Start here*, the proposals' *Start here*, *New to GitHub: your first hour*, and the procedures on how a change travels and who says yes. They are about how a home on GitHub is kept, not about Erkan.

**How a page arrives.**

1. An owner decides each line of the private room's list, `PUBLIC-ALLOWLIST.txt`. A line with a `#` in front is switched off. A helper never lists a page by its own choice.
2. An owner gives the copy its key, once (`sh scripts/setup-lane-keys.sh` in the private room).
3. On the next change there, a machine reads every listed file and copies it here. If a file cannot be read, or holds something that should not leave, nothing is copied.
4. The copy writes `room-manifest.json`, and the front page lists the new pages by themselves.
5. Putting the `#` back takes the page away again at the next copy.

## <img src="assets/icons/key-round.svg" width="24" height="24" alt=""> The members' room

Everything written for this home is read first in a private room,
[`MarketAthlete/reading-room`](https://github.com/MarketAthlete/reading-room), by its owners and the readers they name.
That link shows a 404 to anyone signed out or not yet invited: it means "not yet", not "broken". Access is the owner's
to give. Nobody here will ever ask for a password, a code or a key.

## <img src="assets/icons/shield-check.svg" width="24" height="24" alt=""> How this room works

```mermaid
flowchart LR
  R["MarketAthlete/reading-room<br/>(private)"] -->|"only the paths an owner lists,<br/>after a tripwire that reads every file"| P["this repository<br/>(public, GitHub Pages)"]
  P --> V["visitors"]
  P -. "the door back" .-> R
```

When an owner decides a page is ready for visitors, they add it to the private room's list of pages to share, and an
automatic copy brings it here. The copy reads every file before it leaves (the words inside PDFs too; no keys, no agent
notes, nothing a machine or a person has not read). It records what it brought in `room-manifest.json`, which the
front page reads to list them.

| This repository holds | Written by |
| --- | --- |
| `index.html`, this `README.md`, `.nojekyll`, `banner/`, `assets/icons/`, `LICENSE`, `LICENSE-CONTENT` | the first commit, and after that by pull request; the automatic copy never touches them |
| every other page, and `room-manifest.json` | the automatic copy only; never edited here |

`assets/icons/` holds the icons the private room's own pages name, so a shared page never shows a missing one.

The front page is plain HTML with no build step. It works on a phone, follows your light or dark setting, and is
served by GitHub Pages from `main`. `main` carries a deletion-only rule, because the automatic copy writes to it.

**Being found.** One line near the top of `index.html` says whether search engines may list this room:
`<meta name="robots" content="index, follow">`. It has said yes since 2 December 2026. To ask them to leave the room
out, change it to `noindex, nofollow`. The room has no `robots.txt` and no other switch.

## <img src="assets/icons/git-pull-request.svg" width="24" height="24" alt=""> Suggest a change

A shared page is corrected in the private room it came from, and the next copy brings the correction here. For this
front page or this `README.md`, open an [issue](../../issues) or a pull request against `main`; a person with the role
merges it. The friend who looks after this home reads every issue.

<sub><code>MarketAthlete</code> on GitHub · [profile](https://github.com/MarketAthlete) · code MIT, words CC BY-SA 4.0 (`LICENSE`, `LICENSE-CONTENT`); Market Athlete, the name and the mark, is Erkan's. Icons: Lucide (ISC), see <code>assets/icons/LICENSE</code>. Set up and looked after as a gift by a friend in Erkan's community.</sub>
