# Israel Day-Trip Planner: a Claude plugin

<img src=".claude-plugin/icon.png" alt="" width="96">

Turn a trip idea into a researched, realistic one-day plan, delivered as a single mobile-friendly map page you can use in the field.

Built for Israel (Nature and Parks Authority notices, the *3639 hotline, coffeetrail.co.il), but it works for day trips anywhere and in any language. Hebrew and Arabic pages are built right-to-left.

## Add it to Claude

Pick the section for the Claude you use. This repo is both the plugin and its own marketplace, so you add the repo first and then install the plugin from it.

### Claude Code (terminal)

1. Inside a Claude Code session, add the marketplace:

   ```
   /plugin marketplace add oferregev81pt/israel-day-trip-planner
   ```

2. Install the plugin, and choose a scope when asked (**user** makes it available in all your projects):

   ```
   /plugin install israel-day-trip-planner@israel-day-trip-planner
   ```

3. Run `/reload-plugins`, or start a new session.

The same two steps from your shell:

```bash
claude plugin marketplace add oferregev81pt/israel-day-trip-planner
```

```bash
claude plugin install israel-day-trip-planner@israel-day-trip-planner
```

### Claude desktop app, Code tab

Plugins installed at user or local scope from the terminal (above) are shared with the desktop app on the same machine. To manage them in a local or SSH session, click **+** next to the prompt box, then **Plugins** > **Manage plugins**.

### claude.ai and Cowork

Plugins are a paid-plan feature. On Team and Enterprise plans, an owner may restrict which marketplaces you can add.

1. Open [Customize > Plugins](https://claude.ai/customize/plugins).
2. Choose **Add** > **Add marketplace** and enter `oferregev81pt/israel-day-trip-planner`.
3. In **Discover**, select **israel-day-trip-planner** and click **Add**.

To upload a file instead, choose **Add** > **Upload plugin** and select a `.zip` or `.plugin` file of this plugin. To build the ZIP from a clone of this repo:

```bash
git archive --format=zip -o israel-day-trip-planner.zip HEAD
```

### Cowork: allow network access for the full map

When it builds the map page, the skill's script downloads map tiles and looks up coordinates. Cowork may block those requests. To allow them, open **Settings** > **Capabilities**, turn on **Allow network egress**, and either set **Domain allowlist** to **All domains** (any host becomes reachable, so weigh that first) or keep a narrower setting and add these under **Additional allowed domains**:

```
tile.openstreetmap.org
tile.opentopomap.org
a.tile.opentopomap.org
b.tile.opentopomap.org
c.tile.opentopomap.org
nominatim.openstreetmap.org
photon.komoot.io
overpass-api.de
unpkg.com
cdnjs.cloudflare.com
```

On Team and Enterprise plans an admin sets this in **Organization settings** > **Capabilities**. See [Cowork network access](https://claude.com/docs/cowork/guide/network-access). Without it you still get the plan and a simpler page whose map loads online in a regular browser.

## Use it

Ask in plain language, and Claude picks up the skill:

- "Plan a family day in the Galilee this Saturday, kids 12 and 14, leaving from Tel Aviv"
- "תכנן לי יום טיול בנגב עם מסלול קל ובית קפה בדרך חזרה"
- "A heritage day in Jerusalem for a group of colleagues, by public transport"

Or call it by name:

```
/israel-day-trip-planner:israel-day-trip-planner A relaxed nature day near Haifa on Friday
```

What happens next:

1. **Answer a few questions**: who's going, date and starting point, how you'll get around, what kind of day. Anything you already said is skipped.
2. **Get a short plan in chat**: the timeline and the main caveats.
3. **Open your map page**: a map with numbered stops, a schedule, a card for each stop with Google Maps and Waze buttons, and a "Before you go" box.
4. **Adjust it**: "we're actually leaving from Netanya" or "add this bakery". Claude re-times the day and rebuilds the page.

### What works best

- Turn on web search. The plan depends on checking current closures and opening hours.
- The map page is built with a Python script and checked in a headless browser, so it needs an environment that can run code (Claude Code, or claude.ai / Cowork with code execution). Without one, ask for a "quick plan in chat only".
- Re-check closures and hours on the morning of the trip.

## What it does

1. **Asks first.** Kids' ages, strollers, dogs, mobility, pace, must-see stops, hike level, food and dietary needs.
2. **Researches.** Closures and access, opening hours for that weekday, exact coordinates, time on site, sunset and weather, food on the route, fit for the group. It says what it couldn't verify and never invents hours or locations.
3. **Plans sensibly.** Stops in road order from your real starting point, real drive times, closing times shaping the order, turnaround times and backups for hikes, and notes for memorial and religious sites.
4. **Builds the page.** One self-contained HTML page with a Leaflet map (map tiles embedded for weak reception).
5. **Checks its work.** It renders the page at phone size and fixes layout problems before delivering.

## Update or remove (Claude Code)

Third-party marketplaces don't update automatically unless you turn that on under `/plugin` > **Marketplaces**. To update by hand:

```bash
claude plugin marketplace update israel-day-trip-planner
```

```bash
claude plugin update israel-day-trip-planner@israel-day-trip-planner
```

To uninstall:

```bash
claude plugin uninstall israel-day-trip-planner@israel-day-trip-planner
```

On claude.ai, use the plugin's menu in **Customize > Plugins** to disable or remove it.

## Troubleshooting

| Problem | Try |
|---|---|
| The marketplace can't be cloned | Check that you can open this repo on GitHub. If it is private, run `gh auth login` and `gh auth setup-git` (Claude Code), or give the Claude GitHub App access to it (claude.ai). |
| The skill doesn't appear | Run `/reload-plugins`, then check `claude plugin list`. |
| `/plugin` is not recognized | Update Claude Code to the latest version. |

## Repo layout

```
.claude-plugin/
  plugin.json          plugin manifest (bump "version" on each release)
  marketplace.json     lets this repo be added as a marketplace
  icon.png
skills/
  israel-day-trip-planner/
    SKILL.md           the skill's instructions
```

## About

Made by Ofer Regev of [The AI PM Hub](https://theaipmhub.com). [MIT licensed](LICENSE); issues and pull requests are welcome.
