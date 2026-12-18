# Operations platform for a home-services contractor

**Rostering, worker check-in and gardening crew planning for a Melbourne company that delivers cleaning, care support and
gardening, much of it as a subcontractor in aged care.** Designed, built and run by me, as the company's only developer.

**Live demos.** The demos below are copies of a system running in production: the live version is used every day by the
office and field staff of a home care and cleaning provider in Melbourne. The demos run the same code with made-up data,
reset every night, so anyone can try the product without touching real clients. Password: **`demo`**.

| App | What to try |
|---|---|
| **[The Pals](https://pals-demo.i-c-kolovos.workers.dev/)**: start page | Pick an app; each card says how it signs in |
| **[RostPal](https://rostpal-demo.i-c-kolovos.workers.dev/)**: rostering | Add a job, press **Ctrl+K** to find anyone, open *Find a worker*, look at *Hours* and *Reports*, export the roster to Excel; on a phone the roster shows one day at a time |
| **[A worker's own link](https://rostpal-demo.i-c-kolovos.workers.dev/)**: (from *Worker links* in RostPal) | Check in and out of today's visit, leave a note for the office |
| **[GardPal](https://gardpal-demo.i-c-kolovos.workers.dev/map)**: gardening crews | Click a pin, put a client on a crew for a day, *Update due dates*, *Copy for WhatsApp* |

> The demos run the real production code. A thin wrapper gives them neutral company names, made-up clients and workers,
> and a pretend Monday.com, so nothing in them is real and nothing leaves them.

![RostPal roster](screenshots/rostpal-roster.png)

## The problem
The business ran its week in Monday.com boards, spreadsheets and phone calls:
- **~320 cleaning and care clients** and **~245 gardening clients**, **60+ workers** across two companies, and around
  **600 rostered hours a week** of cleaning alone, growing month on month.
- Who is free, near and qualified for a new client? Did the worker actually arrive? How many hours did each worker do this
  fortnight? Which gardening clients are overdue, and which crew goes where tomorrow? All answered by hand.
- As an aged-care subcontractor, the company also needs reliable records of visits, notes and changes.

## What I built
**RostPal: the cleaning and care roster**
- Weekly roster across both companies, with one-off and repeating visits (weekly, fortnightly…), clashes flagged, and
  clients away or paused.
- **Find a worker:** ranks free workers by distance, skills and availability for a new or moved visit.
- **Worker links:** each worker gets a private link (no app to install, no password to remember) showing their visits, with
  **check-in and check-out** (location-aware) and **notes for the office**, which keep working with patchy mobile signal.
- **Hours by fortnight** per worker and pay group, **reports**, an **Excel export** of the roster, a change log, and a
  read-only share link for a week.
- **Monday.com sync** every 15 minutes: clients, addresses and services come in automatically.
- An owner-only **Growth** page (clients joining, leaving, on hold) with a short weekly summary written by an AI model.

**GardPal: gardening crews**
- **Map** of every client due for a visit (Leaflet + OpenStreetMap), coloured by how overdue they are, with one sticky note
  per client.
- Plan a day: put clients on crews, set the service date and hours, reorder, **copy the day for WhatsApp** or open the
  route in Google Maps.
- **Day done → Update due dates:** confirms what was serviced and writes the next due date **back to Monday.com**, only after
  a person confirms it.
- Crews whiteboard, one-off jobs, a Google Earth day file, reports and the owner's Growth page.

**CordPal: care partner coordination** *(in production, not in the demos: it holds care partners' working data)*
- Tracks the **other services** each aged-care client receives (podiatry, physiotherapy, nursing, OT…), who provides them
  and when, including repeating appointments.
- Each **care partner** gets a private link showing only their clients: what needs attention ("did it happen?"), today,
  the next 7 days, follow-up tasks, and a map to plan the day's visits.
- The office sees everyone, week by week, plus **contracts** (who has signed, who hasn't).
- Clients come from Monday.com; care partners are set up from the board's groups.

![Worker link on a phone](screenshots/rostpal-worker-link.png) ![GardPal map](screenshots/gardpal-pin.png)

## How it's built
```mermaid
flowchart LR
  subgraph Cloudflare
    R[RostPal Worker<br/>22 modules] --> RD[(D1: SQLite)]
    G[GardPal Worker<br/>14 modules] --> GD[(D1: SQLite)]
    R -. weekly summary .-> AI[Workers AI]
  end
  O[Office staff<br/>browser] --> R & G
  W[Workers<br/>private links on phones] --> R
  R <-- sync every 15 min --> M[(Monday.com<br/>GraphQL API)]
  G <-- read; write after confirm --> M
  GH[GitHub<br/>private repo] -- tests on every push --> CI[GitHub Actions]
```
- **Cloudflare Workers + D1 (SQLite)**: no servers to run, fast in Australia, and very low running cost.
- **Plain JavaScript and HTML**, no framework, so pages load fast on old phones. Pages are plain HTML files bundled by
  Wrangler.
- **Leaflet / OpenStreetMap** for maps, **Monday.com GraphQL API** for the company's existing data, **Workers AI** for the summary.
- **Tests:** about 60 test files using Miniflare (a local Cloudflare) and Playwright (real browser), made-up data only,
  run locally and by **GitHub Actions** on every push.

## Engineering highlights
- **Splitting two ~10,000-line single-file apps into modules, safely, in a weekend.** A script moved the code mechanically.
  A JavaScript parser checked that all 121 and 241 top-level names landed somewhere (it caught a real bug the first time).
  A load-order check found a circular-import trap. The old and new builds were then run side by side and compared on 48 and
  78 requests (pages, worker links, API, redirects, the 15-minute timer and the whole database afterwards), with 0 differences.
- **Security clean-up:** passwords moved out of config into encrypted secrets, old values scrubbed from the entire git
  history before the first push, sign-in made to fail closed, every deploy pinned to the right cloud account.
- **Careful with live data:** schema changes heal themselves on deploy, any build can be rolled back in a minute, the database
  can be restored to any minute in the last 30 days, and writes to Monday.com always need a person's confirmation.
- **Built with the office, not for them:** every visible change previewed with them first, shipped in small steps.
- **These demos** run the real apps behind a wrapper that rebrands every response (even inside the Excel file, fixing the
  zip checksums), fakes Monday.com and address lookups, blocks all other outbound calls, and rebuilds its data every night in
  resumable steps that fit the free plan's limits.

## My role
Sole developer and technology lead: requirements with the office and owners, design, code, tests, deploys,
security, documentation, supplier choices and the technology roadmap (aged-care compliance features, per-person sign-in,
backups, GPS tracking for gardening vans).

## More screenshots
| | |
|---|---|
| ![The Pals start page](screenshots/pals-start.png) | ![Quick search (Ctrl+K)](screenshots/rostpal-search.png) |
| ![GardPal map](screenshots/gardpal-map.png) | ![Due dates](screenshots/gardpal-due.png) |
| ![Crews](screenshots/gardpal-crews.png) | ![CordPal office home](screenshots/cordpal-home.png) |
| ![CordPal week](screenshots/cordpal-week.png) | ![A care partner's link on a phone](screenshots/cordpal-partner.png) |

*The production code is private. These demos and screenshots use made-up people and addresses only.*
