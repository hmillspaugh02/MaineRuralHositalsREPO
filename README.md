# Maine Rural Healthcare Access

## What this is

Maine just got $190 million in federal money (the Rural Health Transformation Program, awarded December 2025) to fix rural healthcare access. Before anyone decides how to spend it, someone needs to answer a basic question: which counties actually need it most, and why?

That's what this project does. I pulled together three federal datasets — physician supply, poverty rates, and hospital locations — and built a single vulnerability score for each of Maine's 16 counties. Not because any one of those numbers tells the whole story on its own, but because the counties getting hit from all three directions at once are the ones in real trouble.

## The short version

Piscataquis, Aroostook, and Washington counties come out worst. It's not a coincidence that these are also the state's most remote counties. They have the fewest primary care doctors per capita, some of the highest poverty rates in the state, and the longest drive times to a hospital. Cumberland, York, and Sagadahoc — the southern, more urban counties — come out best on all three counts.

None of this is shocking if you know Maine. But "not shocking" and "already being acted on with real money" are different things, and that's the gap this project is trying to close.

## How I got there

Three ingredients, put on the same scale, and averaged:

- **Doctors per capita** — primary care physicians per 1,000 residents, from HRSA's Area Health Resources File. Piscataquis has about half the physician density of Cumberland County.
- **Poverty rate** — from the Census Bureau's American Community Survey. Washington County tops out around 17.5%, more than double Cumberland's 7.2%.
- **Distance to the nearest hospital** — I took the center point of each county, measured the straight-line distance to all 27 acute care hospitals in Maine, and converted that into an estimated drive time (adding 40% for how winding rural roads actually are, and assuming 50 km/h average speed).

Each of those three gets normalized to a 0–1 scale so nobody's measurement in kilometers accidentally outweighs a measurement in percentages, then they're averaged into one composite score. Higher score, more vulnerable.

I also pulled HRSA's official Health Professional Shortage Area (HPSA) designations, but only as context — only 4 Maine counties currently hold that designation, which says more about how slow and administrative that process is than about where the actual need is.

## Why it matters right now

There's a real tension worth flagging: the same funding environment that produced this $190 million rural health investment also includes proposed Medicaid cuts that could strip coverage from an estimated 32,700 Mainers — concentrated in the same rural counties this analysis flags as most vulnerable. Building clinics while pulling coverage out from under the people who'd use them doesn't add up. Anyone working on where the RHTP money goes should have an eye on that fight too.

## What this doesn't capture

Being straight about the limits:

- Everything here is county-level. Aroostook is the largest county east of the Mississippi — conditions in Presque Isle aren't the conditions near the Canadian border. Town-level data would tell a sharper story.
- Physician counts are estimates, not a live headcount. Rural areas can lose a huge chunk of their capacity overnight when one longtime doctor retires.
- Drive times are straight-line distance with a multiplier, not actual road routing. Real routes, ferry crossings, and seasonal closures aren't in here.
- Telehealth isn't accounted for. It's expanded a lot in rural Maine since 2020 and probably softens some of the primary care gap, though it can't stand in for an ER.

## What's in this repo

- `data/raw/` — the original files as downloaded: HPSA designations, hospital locations, county boundaries
- `data/processed/` — cleaned versions plus the merged dataset used for the actual analysis
- `notebooks/` — the analysis itself, in order: setup and initial exploration, static mapping, then the interactive map
- `outputs/` — the full write-up (`maine_healthcare_report.md`), plus the maps in both static and interactive form

If you just want the findings, read the report. If you want to see how the numbers were built or check my work, start with the notebooks in order.

## Where this goes next

Three things would make this sharper: town-level data instead of county-level, real road-routing distances instead of straight-line estimates (especially for coastal counties, where water forces long detours), and re-running this periodically as RHTP money actually gets spent, to see if the gaps are closing or not.
