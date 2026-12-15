<p align="center">
  <img alt="Alive Maps" src="template.svg" width="480">
</p>

# Alive Maps

<p align="center">
  <a href="https://studio.imbue.com/open?git_url=https://github.com/majawilbrink/alive-maps-template"><img alt="Open in Imbue Studio" height="64" src="https://img.shields.io/badge/Open%20in%20Imbue%20Studio-D8D1C0?style=for-the-badge"></a>
</p>

Didn't work? Create a Studio workspace and paste this to your agent:
` /use-template https://github.com/majawilbrink/alive-maps-template`

## Why you care

A walking route planner that finds routes favoring greenery, views, and street life within your extra-time budget.

The quickest walking route is rarely the nicest one. Alive Maps finds a walk that passes parks,
greenery and water, or cafes, shops and markets, while staying inside the few extra minutes you are
willing to spend -- so the journey becomes part of the day instead of something to get through.

## How to use it

Open **Alive Maps** from the workspace. It starts with an example walk along San Francisco's waterfront.

1. **Pick the two ends.** Type a place into *From* and *To* and press the search icon, then choose
   the right match from the list (it never guesses for you). Or use *Set start on map* / *Set end on
   map* and click the map. *Swap* reverses the walk. Ends can be up to 2.5 km apart.
2. **Say what feels alive to you:** *Green & scenic* (parks, tree-lined paths, water), *Street
   life* (cafes, restaurants, shops, markets, cultural places), or *A bit of both*.
3. **Set the room for a detour** -- from *Keep it quick* (+0 min) to *Take my time* (+30 min).
4. **Find a better way.** The first time you plan in an area it downloads a small piece of
   OpenStreetMap; repeat walks there reuse it for a week. You get route cards for the direct and the
   alive routes, with time and distance, drawn on the map.
5. **See walking route** opens the details: each walking segment, the mapped places along the way,
   and *Map sources and original data*, where you can open the source on openstreetmap.org or view the
   original JSON. **Download route for a walking app (.gpx)** exports the selected route.

Good to know:

- Times assume about 4.7 km/h, slower on stairs. The budget is measured against the quickest route
  found in the downloaded area.
- Routes are based on what is mapped, not on beauty ratings or live crowds. Closures, safety, hills and
  accessibility are not checked, and steps are allowed.
- Address searches go to Photon and map downloads to OpenStreetMap; no account or key is needed.

## Ideas for making it yours

- **Change what counts as "alive".** Add a mode of your own -- quiet streets, waterfront only,
  historic buildings -- by weighting a different set of OpenStreetMap tags in the routing engine.
- **Avoid stairs.** Add a toggle that drops stepped paths so it can plan routes for strollers or
  wheelchairs (checking kerbs and surfaces too, if your area maps them).
- **Save favourite walks.** Keep a list of named routes you liked, to reopen or share as GPX.
- **Walk a loop.** Plan a round trip from one point (say a 30-minute lunchtime loop) instead of
  getting from A to B.
- **Tune the walking pace** to your own speed, so the time estimates and the detour budget match how
  you actually walk.

## What this is

This repository is a published **Imbue Studio template**: a clean, bootable
snapshot of what an agent built, ready to adapt into your own. It is NOT the
generic workspace template -- it is this specific project.

[`template.md`](template.md) is the full manifest -- what it is, how it
works, what it needs to run, and what to adapt -- with the
machine-readable half (recipe, requirements, and the environment it needs
installed) in [`template.toml`](template.toml).
