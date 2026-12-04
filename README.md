<h1 align="center">lookout.local</h1>

<p align="center"><strong>Personal exposure monitoring: watches a person across breach dumps, data brokers and the open web, and automates getting them removed.</strong></p>

<p align="center">
Tracks what's out there about someone, tells you what changed since the last check, and
files the opt-out requests to get it taken down.
</p>

![Today](docs/screenshots/today.jpg)

> **This is a public showcase of the project.** It's here to show what lookout does — the
> application source itself is private.
>
> **It isn't a public site.** lookout is a single-operator tool that runs on a home LAN only.
> There is no public sign-up — every name, screen and finding shown here is **fake demo data**,
> seeded specifically for these screenshots. Nothing in this repo or its screenshots describes
> a real person.
>
> Lookout is not a consumer reporting service. Its findings are not meant to drive employment,
> tenancy or credit decisions.

---

## What it is

Lookout watches a person across many sources and tells you what changed since the last run.
Each dossier is one person — a family member or client being helped, or yourself — holding the
identifiers (usernames, emails, a name…) that the collectors actually search for. It checks
breach dumps, data-broker listings, court and sanctions records, usernames and accounts across
the web, and keeps watching on a schedule, then does something most monitoring tools stop short
of: it automates filing the removal request once it finds you listed somewhere you shouldn't be.

## Features

- **Dossiers** — one person, their known identifiers, and everything found about them, reviewed as yes/not-them.
- **Sweeps** — each source checked hourly on its own schedule, with full visibility into what ran and what came back.
- **Findings & review** — new, changed and gone-again results, scored for match confidence and triaged by severity.
- **Sources & collectors** — 19 registered collectors spanning breach checks, people-search, court records, sanctions lists, social and code platforms.
- **Opt-outs** — detected broker listings routed to automatic email removal where the broker allows it, or a prepared request for the ones that need a human.
- **Evidence & reports** — a captured, hashed copy of a page at the moment it was found, and a full report per dossier.
- **Activity & audit** — a live terminal of every search as it runs, and a permanent, read-only log of who looked up what.

## Today

The daily landing page: what needs an answer, what's new since you last looked, and the state
of every watched dossier at a glance.

![Today](docs/screenshots/today.jpg)

## Dossiers

Each dossier tracks one person's identifiers, findings, opt-out status and watch schedule in
one place.

![Dossiers](docs/screenshots/dossiers.jpg)

## Where they appear

Every result the sweeps have turned up, sorted into "it's them," "maybe" and "not them" — a
match score and its reasons are shown, but the yes/no answer always wins.

![Where they appear](docs/screenshots/where-they-appear.jpg)

## Findings

The same review queue across every dossier at once — filter by answer, severity, source or
person, and clear several at a time.

![Findings](docs/screenshots/findings.jpg)

## Opt-outs

Detected broker listings, with a removal request already drafted — sent automatically where
the broker accepts email, prepared and ready where a human has to submit it.

![Opt-outs](docs/screenshots/optouts.jpg)

## Activity

A live terminal of the background worker: every sweep, every query sent (keys masked), and
what came back, as it happens.

![Activity](docs/screenshots/activity.jpg)

## Sources

Every collector Lookout searches, its recent health, and where to paste an API key — a source
with no key reports itself as degraded rather than silently returning a false "clear."

![Sources](docs/screenshots/sources.jpg)

## Built with

Laravel · Inertia · Vue 3 · Tailwind · PHP 8.5

---

<p align="center"><sub>Showcase repository — application source is private. All names and findings shown are fake demo data.</sub></p>
