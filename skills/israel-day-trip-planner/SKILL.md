---
name: "israel-day-trip-planner"
description: "Plan any day trip (hike, city day, heritage or memorial route, family outing). Asks who it's for and what matters first, researches, then delivers a mobile map page with a timeline, stop cards and navigation."
---

# Day-trip planner → mobile map page

Turns a trip idea into a researched, realistic one-day plan and delivers it as one light, self-contained HTML page that works on a phone in the field: a map with numbered stops, a timeline, a card for each stop with tips, and one-tap navigation (Google Maps / Waze).

Write everything (questions, chat, page) in the user's language. Keep chat replies short; the page carries the detail. For right-to-left languages (Hebrew, Arabic) build the page with `dir="rtl"` and a fitting font (e.g. Heebo for Hebrew); otherwise LTR with a clean sans font (e.g. Inter).

## 1. Intake: ask before planning

A plan built on wrong assumptions has to be redone, so always ask first. Skip any question the user already answered. Use AskUserQuestion (multiple choice; the user can always type their own answer). It takes up to 4 questions per call, so use two rounds if needed. If it isn't available, ask the same questions in one short plain-text message.

**Round 1: the basics**
1. **Who is the trip for?** Solo · couple · friends · family with kids (ask the ages) · organized group or colleagues. Also: anyone with limited mobility, a stroller, a dog, or older adults?
2. **When and from where?** Date (work out the weekday, since opening hours depend on it), exact starting point (town or neighbourhood), departure time, latest time to be back home.
3. **How do you get around?** Private car · public transport · walking or bike · mixed.
4. **What kind of day?** Nature or hike · city and food · history or heritage · memorial sites · kids' attractions · a mix. Plus pace: relaxed · moderate · packed.

**Round 2: what matters (ask only what's relevant to the answers above)**
- **Must-see stops** they already have in mind, and anything they want to avoid.
- **Physical level** (for hikes): easy walk · moderate · challenging; maximum distance; whether getting wet or steep climbs are OK.
- **Food**: coffee stop on the way out, lunch, a snack on the way back? Dietary needs (kosher, vegetarian, vegan, allergies), budget, preference for local and small businesses, picnic or sit-down.
- **Key emphases**: e.g. shade, swimming, a sunset viewpoint, photography, educational depth, quiet over crowds, toilets on the way, how sensitive the topic is for children.
- **Deliverable**: full map page (default) · quick plan in chat only.

If the user is clearly not around to answer, take the most reasonable defaults, state them at the top of the plan, and continue.

## 2. Research (thorough, before planning)
For every candidate stop, check with web search and page fetches, and with a places or maps tool if one is available:
- **Is it open and accessible now?** Closures (floods, fires, maintenance, security), "by coordination only", seasonal access. For nature reserves and parks, check the official park authority's notices and tell the user what to re-check that morning (e.g. the authority's hotline).
- **Hours for that specific weekday.** Watch for weekly closing days and early closing (e.g. Fridays and holiday eves).
- **Exact coordinates**, plus a place ID when the tool provides one. If no precise location turns up, mark the stop `approx:true` and navigate by name.
- **Time on site.** For hikes: length, elevation, difficulty, trail markings, water, shade, and where the trail ends relative to the car.
- **Sunset time and weather** for the day.
- **Food**: places on or right next to the route. Use review ratings and local directories (e.g. regional coffee-cart sites), and check the dietary fit.
- **Fit to the group**: age limits, stroller and wheelchair access, whether heavy content suits kids.

Say plainly what you couldn't verify. Never invent hours, prices or locations.

*Regional resources, examples for Israel:* parks.org.il notices and the Nature and Parks Authority hotline *3639; coffeetrail.co.il for coffee carts by region; Home Front Command guidance for areas near borders.

## 3. Build the plan: sanity rules
- **Order stops geographically from the real starting point**, with no backtracking. Enter from the side nearest home, and finish on the side that leads home.
- **Use road or transit times, not straight-line distance.** Two points 3 km apart can be 30 minutes apart by road. Check the road network between every pair of stops; when unsure, say so and suggest checking a live navigation app.
- **Food stops on the way back must be on the route home**, not a detour.
- **Closing times shape the order.** A café that closes at 15:00 fixes the afternoon.
- **Hikes**: set a hard turnaround or decision time, and keep a buffer before dark (canyons get dark before sunset). Offer a shorter backup, and flag one-way trails that end far from the car.
- **Match the pace and the group.** Kids need breaks, toilets and shorter legs; older adults need less climbing; even packed days need slack.
- **Sensitive sites** (memorials, religious sites): note dress and conduct and local safety guidance, and how to prepare children.

In chat, give a short summary first: the timeline and 2–4 key caveats. Then build the page.

## 4. The page (the deliverable)
One self-contained `index.html`, mobile-first (max-width about 760px). Generate it with a small Python `build.py` that injects the stop data and map tiles into a template, so later edits are quick rebuilds.

**Check the environment first.** Sandboxes such as Claude Cowork may block network access from scripts, even when web search works. Before writing `build.py`, request one tile from each tile server, one geocoding query and the Leaflet files with short timeouts, then pick a route:
- **All reachable:** build as described below.
- **Something blocked:** don't retry in a loop or try to get around the block. Tell the user in one short message which hosts are blocked and that they can allow them (in Cowork: Settings → Capabilities → Additional allowed domains; on Team and Enterprise plans an admin does this). Ask only for the specific hosts this page needs (the tile servers, the geocoders and cdnjs.cloudflare.com), never for all domains or a wildcard. If they can't or don't want to, build the page anyway with live tile URLs and Leaflet from cdnjs.cloudflare.com, deliver it as an HTML file, and say that the map needs an internet connection and a regular browser (an in-app preview may show it blank). Take coordinates from search results, and mark unconfirmed ones `approx:true`.
- **No way to run code:** give the plan in chat, with a Google Maps link for each stop.

**Structure**
1. Header: small kicker (trip type · region), title, a subline (date, departure time, "tap a point to read about it and navigate"), and fact chips (distance, weather, sunset, group).
2. Filter chips, one per section with a coloured dot, plus "All".
3. A Leaflet map in a rounded card (about 56–58vh) with numbered teardrop pins coloured by section, a dashed line for driving legs, and solid coloured lines with a legend for walking trails. When there's a zoomed trail or city area, add a toggle button between "whole route" and that area.
4. List: a "Schedule" box (time → action rows, including decision branches like "if you're on time / if not"), then section blocks of stop cards (number, name, kind · address, time).
5. Bottom sheet on tap: number and name, section tag · time, rows for location and hours, a description paragraph, a highlighted "Tip:" box, buttons (Google Maps directions full width, Waze, details on Google), and previous/next stop. It closes on a backdrop tap or Esc.
6. A highlighted "Before you go" box:
   - what to re-check that morning
   - what to bring, tailored to the group (water per person, layers, closed shoes, a headlamp, snacks for kids…)
   - a note that approximate locations navigate by name
   - **"hours collected on <date>"**
7. Footer with map attribution.

**Data model** (JS)
```js
const SECTIONS={drive:{name:"Driving",hex:"#5b6b7a"},food:{name:"Coffee & food",hex:"#d9622b"},main:{name:"Main stops",hex:"#2f8f6b"},opt:{name:"Optional nearby",hex:"#8a6d9e"}};
const STOPS=[{id,n /*number = part of the day plan; emoji/letter = optional*/,sec,time,name,lat,lng,pid /*place id or ""*/,q /*search name*/,mode /*driving|walking|transit|null*/,approx,addr,hours,kind,desc,tip}];
const DAY=STOPS.filter(s=>typeof s.n==="number"); // prev/next only over these
```
Translate the section names into the user's language.

Links:
- Google: `https://www.google.com/maps/dir/?api=1&destination=…&destination_place_id=…&travelmode=…`
- Waze: `https://waze.com/ul?ll=LAT,LNG&navigate=yes`, or `?q=NAME&navigate=yes` when the location is approximate

**Map tiles**: embed them so the map works inside sandboxed pages and with weak reception.
- Download the tiles in the workspace and inline them as base64, through a custom `L.TileLayer.extend({getTileUrl})` that returns `TILES["z/x/y"]` or a blank gif.
- Use OpenStreetMap tiles for the region (low zooms for the whole drive, up to about z14 for a compact area) and OpenTopoMap for hiking areas (z13–15; z16 is usually too heavy).
- Re-encode the tiles as JPEG or WEBP at quality about 72, and keep the page under about 6 MB.
- Inline leaflet.css; load leaflet.js from cdnjs.cloudflare.com. Get both files from that host only.
- Use a polite User-Agent and a small thread pool. When a places tool doesn't give coordinates, use Nominatim, Photon or Overpass, with pauses between geocoding calls.
- If the tile servers can't be reached, fall back to live tile URLs and say so.

Trail lines: trace them on a stitched topo image and convert pixels to lat/lng. Draw a check image and look at it before using the lines. Label them "drawn approximately; follow the trail markings on site".

**Copy**: plain, warm and practical.
- Each description: what the place is, why it's worth it, and one practical detail.
- Each tip: one actionable thing (where to park, how long to stay, what to order, when to leave).
- Adapt the tone and content to the group: kid-friendly framing for families, depth for history buffs.

## 5. Verify, then deliver
- If a headless browser can't be installed or run, skip the render check, check the data and links in code, and tell the user the page wasn't visually checked. Otherwise:
- Render with a headless browser (e.g. Playwright) at about 400×860. Check the initial view, tap one list card (the sheet should open and the map fly to the stop), toggle the zoom button, and look for console errors. Look at the screenshots and fix overlaps, blank tiles and wrong zoom.
- Deliver it as a new **private** artifact or page if the environment supports that (icon "map"). Otherwise send the HTML file.
- Updates: rebuild and republish the same page. If the page has already been shared publicly, ask before overwriting it, or publish a new private copy.
- Final chat reply: one or two lines on what the page contains, plus the key caveats (what to check that morning, approximate locations). Don't repeat the whole plan.

## 6. Iteration
Expect follow-ups ("that café looks far", "we're actually leaving from X", "add this bakery"). For each one:
1. Check the claim (road distance, hours, location).
2. Re-time the whole day.
3. Update the stop data and the schedule box together.
4. Rebuild, re-screenshot and republish.

If the user was right, say so briefly and fix it.