# Global-News-Feed

A global news feed listing some of the top stories from around the world in a number of different categories, also showing link connections on a globe.

A live 3D globe of today's major world news. Each story is a glowing point (color = category,
size = importance), and arcs show how stories connect. It refreshes itself 3 times a day.

**Status:** not launched yet. The app is in the design phase; nothing runs on a schedule until it's launched.

## How it works (plain English)

```
 News sites' RSS feeds ──► scripts/refresh.py ──► site/worldbrief.json ──► site/index.html (the globe)
                               │                        ▲
                         asks Claude to pick,           │
                         summarize, place and     GitHub Actions saves it
                         connect the stories      and publishes the site
```

1. **The schedule.** At about 6:30am, 12:30pm and 6:30pm Denver time, GitHub's computers run
   the workflow in `.github/workflows/world-brief.yml`. It's free for public repos.
2. **The refresh script** (`scripts/refresh.py`) reads the headlines from every feed in
   `scripts/feeds.txt`, then sends them to Claude (model: Claude Sonnet 5.5). Claude picks the
   12–20 most important stories, merges duplicates from different outlets, writes 2–3 sentence
   summaries in its own words, puts each story on the map, and links only stories that are
   really connected, with a one-sentence reason for each link.
3. **Safety checks.** The script checks every field before saving. For example, it makes sure
   each story's link really came from one of the feeds, so no made-up links get through. If
   anything is wrong, it stops and the site keeps the last good brief.
4. **Archive.** Before saving, the previous brief is copied to `site/archive/YYYY-MM-DD.json`.
   Seven days are kept, and older ones are deleted.
5. **Publishing.** The workflow saves (commits) the new file and publishes the `site/` folder
   with GitHub Pages.
6. **The page** (`site/index.html`) loads `worldbrief.json` when it opens and checks for a newer
   one every 15 minutes while it's open, updating without a reload.

## Files

| File | What it is |
|---|---|
| `site/index.html` | The globe page. One file, no build step. Commented so you can learn from it. |
| `site/worldbrief.json` | The latest brief (written by the script). |
| `site/archive/` | The last 7 days of briefs. |
| `scripts/refresh.py` | Builds `worldbrief.json`. |
| `scripts/feeds.txt` | The list of news feeds. |
| `.github/workflows/world-brief.yml` | The schedule and publishing steps. |

## Using the globe

- **Drag** to spin, **pinch or scroll** to zoom. It spins slowly by itself, pauses when you
  touch it, and starts again after 10 seconds.
- **Tap a story** to fly to it and read the summary, the source link, and what it's connected to.
  Tap a connection to jump to that story.
- **Tap an arc** to see both stories and why they connect.
- **Chips at the top:** switch categories on and off, hide the arcs, or switch views:
  - **Threads** groups connected stories into storylines.
  - **List** is a plain list, most important story first.
- **Arc styles:** cause = flowing dashes, follow-up = slower dashes, market impact = fast long
  dashes, same actor = solid line, same topic = dotted. Thicker = stronger connection.

## How to change things

**Change the schedule.** Open `.github/workflows/world-brief.yml` and edit the `cron:` lines.
GitHub uses UTC time, and Denver is 7 hours behind UTC in winter and 6 in summer. That's why
each time is listed twice: the `check` job keeps the right one for the season. To move a
refresh, change both of its lines and the matching times in the `case` lines below. Example: for
7:00am instead of 6:30am, `"30 13 * * *"` becomes `"0 14 * * *"` (winter) and `"30 12 * * *"`
becomes `"0 13 * * *"` (summer). Note that GitHub can start scheduled runs 5–20 minutes late
when it's busy.

**Change the feeds.** Edit `scripts/feeds.txt`: one feed per line as `Name | RSS link | note`.
Put `#` in front of a line to switch it off. If a feed stops working, the script skips it and
lists it in the run log (Actions tab → a run → "Build the new brief").

**Refresh right now.** Actions tab → **World Brief** (left side) → **Run workflow** → green
**Run workflow** button. It takes about 2 minutes.

**Change the model or cost.** At the top of `scripts/refresh.py`:
- `MODEL` sets which Claude model writes the brief.
- `EFFORT` sets how hard it thinks (`low`, `medium` or `high`).
- `USE_ADVISOR = True` lets Sonnet ask the stronger Claude Fable model for advice once per run.
  This roughly triples the cost.

**Test without spending anything:** `python scripts/refresh.py --dry-run` only reads the feeds.

## Cost

Rough estimate per refresh with Claude Sonnet 5.5 at medium effort: about 12,000 tokens in and
5,000–10,000 out, so around $0.07–0.12. At 3 runs a day that's **about $6–11 a month**. GitHub
Actions and GitHub Pages are free for public repos. You can see exact usage in the Claude
Console (platform.claude.com → Usage), and you can set a monthly spend limit there.

## The API key

The script needs an Anthropic API key. It lives in GitHub's secret store, **never in the
code**: repo **Settings → Secrets and variables → Actions → `ANTHROPIC_API_KEY`**. Nobody can
read a secret back out once it's saved, including people who can see this repo. To replace the
key, create a new one in the Claude Console and update the secret. If a key ever leaks, delete
it in the Console straight away.

## Other ways to run the schedule (and why this one)

- **GitHub Actions (used here):** free, nothing to keep running, and lives next to the code.
  Downsides: start times can drift a few minutes late, and GitHub pauses scheduled runs if the
  repo has no activity for 60 days. The 3 automatic saves a day count as activity, so that
  shouldn't happen.
- **A cron job on a server you already run:** exact timing, but it's one more thing on the
  server that has to stay healthy, and it needs a git login stored there.
- **A Claude scheduled task:** no API key, but it uses your Claude plan's usage limit every run
  and is harder to check automatically.
