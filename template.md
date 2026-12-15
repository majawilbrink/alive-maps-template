---
title: "Alive Maps"
description: "A walking route planner that finds routes favoring greenery, views, and street life within your extra-time budget."
thumbnail: "template.svg"
version: v1
format: v2
---

# Alive Maps

This file is the manifest for the **Alive Maps** template (slug:
`alive-maps`). It is the one document a future agent reads to understand,
present, and adapt this template. If you are an agent in a workspace that was
created from this template, this file is your script: read all of it, then
follow "How to adapt it" below.

## What it is

A walking route planner that finds routes favoring greenery, views, and street life within your extra-time budget.

Alive Maps is a personal walking route planner, shown as a desktop app window. You pick a start and a
destination -- by searching an address and choosing a match, or by dropping pins on the map -- choose
what makes a walk feel alive to you (green and scenic, street life, or a bit of both), and set how much
extra time you are willing to spend (0 to 30 minutes). It compares the direct route with scenic, lively
and mixed alternatives that fit inside that budget, draws them on an OpenStreetMap map, and shows a
walking-route dialog with the segments, nearby mapped places (parks, cafes, shops, cultural venues),
the original map data it planned from, and a GPX download for a phone walking app. It needs no
accounts, keys or paid services. It is a planner, not live navigation: endpoints can be up to 2.5 km
apart, at latitudes between -75 and 75, and because steps are allowed it is not an accessible-route
planner.

## How it works

The snapshot includes these paths (each is a repo-root-relative path copied
from the original agent onto a clean default-workspace-template base):

- `system/apps/alive_maps/`
- `system/supervisord.conf.d/alive-maps.conf`

- `system/apps/alive_maps/` is the app: a Python package (Flask backend, its own `pyproject.toml`,
  console script `alive-maps`), with `app.toml` (its manifest: name, description, icon, API schema
  path, and `stop_when_no_windows = true`), `icon.svg`, a README, and tests (`runner_test.py`,
  `test_alive_maps_ratchets.py`).
  - `src/alive_maps/runner.py` serves the page and the JSON API: `/api/search` (address search),
    `/api/plan` (route planning), `/api/raw/<id>` (the stored map extract a plan used) and
    `/api/export/<id>/<mode>` (GPX), plus `/health` and `/api/schema`.
  - `src/alive_maps/engine.py` does the work: address search through Photon
    (`photon.komoot.io`), on-demand map extracts from the OpenStreetMap API
    (`api/0.6/map.json` for a small box around the two endpoints), a walking graph built from those
    ways with scenic and lively signals from nearby mapped features, and Dijkstra searches with
    several weighting strengths; the best candidate inside the extra-time budget wins.
  - `src/alive_maps/assets/` is the frontend: plain HTML/CSS/JS plus a bundled copy of Leaflet (with
    its license). Map tiles load in the browser from `tile.openstreetmap.org`.
- `system/supervisord.conf.d/alive-maps.conf` is the supervisord program `alive-maps`. It registers the
  app on port 8084 through `system/scripts/forward_port.py --manifest system/apps/alive_maps/app.toml
  --url http://localhost:8084` and then execs the `alive-maps` entry point, which binds to loopback on
  port 8084 (`ALIVE_MAPS_PORT` overrides it). The workspace shell opens it as a window, stops it a
  minute after its last window closes, and starts it again on the next request.

All state lives under `data/.apps/alive-maps/` (`ALIVE_MAPS_DATA_DIR` overrides it): fetched map
extracts (`regions/`), address searches, and saved plans, each kept as the raw upstream document with
its source URL and fetch date. Map extracts and searches are reused for seven days. No data ships
with the template; it fills as the app is used.

## Recipe

This template is version `v1`. It is not a fork of the
workspace it came from -- it is DERIVED from it by a recipe: include these
paths, leave these out, apply these published-version rules. An update re-runs
the recipe against the current workspace and publishes the result as the next
version, so anything excluded stays excluded even though it still exists in the
source workspace.

The recipe is machine-read, so it lives in the sibling
[`template.toml`](template.toml) -- its `[recipe]` table -- along with
the structured requirements and the environment this template needs
installed. That file is authoritative for all of it; this one holds the prose.

## Requirements

Everything the adopting agent must deal with before this template is really
theirs. Two kinds of entry, handled at different times:

- **Activation** -- what must be SET UP before anything runs, in the
  machine-readable `requires_` forms below. The adopting agent acts on these
  ITSELF, first, before asking anything.
- **Adaptation** -- what must be DECIDED or REWIRED, in prose. Worked through
  interactively with the user, after activation.


No requirements -- runs as published, with no external permissions or secrets.

It does need outbound internet access to three public services: Photon (`photon.komoot.io`) for
address search, the OpenStreetMap API (`www.openstreetmap.org`) for map extracts, and the
OpenStreetMap tile server (`tile.openstreetmap.org`) for the background map. None need an account.

## Environment

What this template needs INSTALLED, beyond what the template already has.
Declared in `template.toml`'s `[environment]` table; an adopting agent
converges it at ITS OWN pinned apt snapshot timestamp, so package versions come
out consistent with the rest of that agent's environment rather than frozen to
whatever this publisher happened to have.

Nothing extra -- runs on the stock workspace environment.

## How to adapt it

Instructions for the NEXT agent -- the one adapting this template into a
new agent. This is the `use-template` skill's template path; in short:

1. Read this entire file first, especially "Requirements" below. It holds two
   kinds of entry and they are handled at different times: the machine-readable
   `requires_` lines are ACTIVATION (set them up before anything runs), and
   the prose bullets are ADAPTATION (decide or rewire them afterwards).
2. Present the template to the user in plain, non-technical language: what
   it is, what it does, and what it needs from them (name the activation
   requirements).
3. Ask whether they want to use the same connectors (e.g. their own Slack).
   If YES: ACTIVATE FIRST -- initiate every `requires_permission` line NOW
   via a latchkey permission request (see the `connect-external-service` skill; the request
   opens the approval/login flow in the Imbue Studio app), wire up any
   `requires_secret` values, start the services, and get the app showing
   THE USER'S OWN DATA. Done for a data-backed app means the user can open it
   and see their own data -- NOT that a service starts or an endpoint returns
   200. Then tell them it is live and to take a look.
4. Only AFTER that (or immediately, if they chose different connectors -- the
   swap is then the first adaptation) ask: "How do you want to adapt it?"
5. Work through each requirement interactively, one at a time. Translate each
   into plain language, ask for a decision only when you genuinely need one,
   and resolve the obvious ones yourself.
6. When done, append a dated entry to "Adaptation history" below (never
   rewrite earlier entries) and commit.

## Publication history

This template's changelog: what each published version changed. The PUBLISHER
appends one entry per version (newest last); earlier entries are never rewritten.
This is distinct from "Adaptation history" below, which is the ADOPTERS' log.

### v1 (2026-12-15) -- first version: the Alive Maps walking route planner app and its supervisord program

## Adaptation history

Each agent that adapts this template appends one dated entry below. Earlier
entries are never rewritten.
