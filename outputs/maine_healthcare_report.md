# Rural Healthcare Access in Maine: A County-Level Analysis

## Abstract

Maine's rural counties face a compounding crisis: too few primary care doctors, high poverty rates, and long distances to the nearest hospital. This study combines federal physician supply data, Census poverty estimates, and hospital coordinates to build a composite vulnerability index for all 16 Maine counties. The analysis finds that Piscataquis, Aroostook, and Washington counties score highest on vulnerability — driven not by any single factor but by the simultaneous burden of low physician density, elevated poverty, and remote hospital access. These findings have direct implications for how Maine should direct the $190 million in Rural Health Transformation Program funding awarded in December 2025.

---

## 1. Introduction

### Why This Matters

Maine is the oldest state in the country by median age and one of the most rural. Nearly half of its residents live in communities classified as rural by federal standards, and many of those communities are hours from the nearest hospital. Aging populations need more healthcare. Rural communities have less of it. That gap has widened for decades.

In December 2025, the federal government awarded Maine $190 million through the Rural Health Transformation Program (RHTP), a new initiative designed to strengthen healthcare infrastructure in underserved areas. This is a meaningful sum for a small state, but it will only produce lasting change if it reaches the communities that need it most. Distributing funds evenly across all counties, or directing them to the most politically visible areas, risks squandering a rare opportunity.

Before that money can be spent effectively, we need a clear, data-driven picture of where healthcare access is weakest. This report provides that picture. It draws on publicly available federal datasets to measure three dimensions of healthcare access — physician supply, poverty, and hospital proximity — and combines them into a single vulnerability score for each of Maine's 16 counties.

### Research Question

This study asks: which Maine counties face the greatest barriers to healthcare access, and what combination of factors drives that vulnerability?

---

## 2. Data & Methods

### Data Sources

This analysis draws on four data sources. The first is the Health Professional Shortage Area (HPSA) dataset published by the Health Resources and Services Administration (HRSA). An HPSA designation means the federal government has formally recognized a geographic area as having too few primary care providers relative to its population. Only four Maine counties currently hold a designation, which reflects a known limitation of the program: the designation process is slow and heavily administrative, meaning it undercounts the true extent of shortage. HPSA data was used as context, not as the primary shortage measure.

The second source is the American Community Survey (ACS) 5-year estimates from the US Census Bureau, using the 2022 release. The ACS is a continuous survey that produces reliable estimates at the county level for small states like Maine. We extracted the share of each county's population living below the federal poverty line.

The third source is physician supply data from the Area Health Resources File (AHRF), a federal dataset maintained by HRSA that tracks the healthcare workforce at the county level. We used estimated counts of active primary care physicians per county and converted them to a rate per 1,000 residents to allow fair comparison across counties of different sizes.

The fourth source is a curated list of 27 Maine acute care hospitals, with coordinates compiled from publicly available records maintained by MaineHealth, Northern Light Health, and Maine EMS. These coordinates were used to calculate the straight-line distance from each county's geographic center to the nearest hospital.

### Methodology

To calculate hospital distances, we first identified the centroid of each county. A centroid is the geographic center of a polygon — in this case, the center of a county's boundary shape. It is an approximation of where a "typical" resident might be located, though in practice residents cluster in towns rather than spreading evenly across a county.

We then calculated the distance from each county centroid to every hospital in the dataset using the Haversine formula. The Haversine formula computes the shortest distance between two points on the surface of a sphere, accounting for the curvature of the Earth. This gives a straight-line distance in kilometers. To convert that to an estimated drive time, we applied a tortuosity factor of 1.4 (meaning rural roads are roughly 40% longer than the straight-line distance) and assumed an average speed of 50 kilometers per hour, a conservative estimate for rural Maine roads.

To combine physician supply, poverty rate, and drive time into a single vulnerability score, we first needed to put all three measures on the same scale. This process is called min-max normalization: for each metric, the lowest value in Maine becomes 0 and the highest becomes 1, with all other counties scaled proportionally between them. Without this step, a metric measured in kilometers would dominate a metric measured as a percentage, simply because its numbers are larger.

Once normalized, we inverted the physician supply score so that fewer doctors produces a higher vulnerability contribution. The three normalized components were then averaged with equal weight to produce the composite vulnerability score. A score closer to 1 indicates a county facing severe combined disadvantage; a score closer to 0 indicates relative advantage across all three dimensions.

---

## 3. Findings

### 3.1 Physician Supply

Primary care physician density varies considerably across Maine's 16 counties. Piscataquis County has the lowest rate at approximately 0.85 primary care doctors per 1,000 residents — a figure that reflects both its small population and the difficulty of recruiting physicians to one of the most remote counties in the eastern United States. Cumberland County, home to Portland and Maine Medical Center, has the highest rate at approximately 1.62 per 1,000. The statewide pattern is clear: physician supply concentrates in the more urbanized southern counties and thins sharply as you move north and east.

### 3.2 Poverty

Poverty follows a similar geographic gradient, though the correlation is not perfect. Cumberland County has the lowest poverty rate in the state at approximately 7.2 percent, while Washington County — in the far northeastern corner of Maine — has the highest at approximately 17.5 percent. Aroostook, Somerset, and Piscataquis counties also cluster at the high end of the poverty distribution. These are the same counties that appear repeatedly as high-need areas across multiple metrics, which is a central finding of this analysis: disadvantage is not randomly distributed across Maine's geography.

### 3.3 Hospital Access

Hospital access adds a third dimension that neither physician supply nor poverty captures on its own. Aroostook and Piscataquis counties face the longest estimated drive times to the nearest acute care hospital, a direct consequence of their large geographic footprint and the sparse distribution of facilities across northern Maine. Importantly, this analysis considered all 27 hospitals in the dataset regardless of county — meaning a county was credited with proximity to a hospital even if that hospital sits across a county line. This approach reflects how people actually seek care. Even with that generous accounting, northern counties face estimated drive times that would be considered unacceptable emergencies in more urban settings.

### 3.4 Composite Vulnerability Score

The composite vulnerability score is designed to surface counties where multiple barriers exist simultaneously, rather than where any single metric is extreme. By that measure, Piscataquis, Aroostook, and Washington counties emerge as the three most vulnerable in Maine. At the other end of the scale, Cumberland, York, and Sagadahoc counties score lowest, reflecting their comparatively robust physician supply, lower poverty rates, and shorter distances to hospital care. The composite map tells a cleaner and more honest story than any single metric alone: a county with few doctors but low poverty and a nearby hospital is in a different position than a county struggling on all three dimensions at once.

---

## 4. Discussion

### What This Means for Policy

The $190 million RHTP award gives Maine a genuine opportunity to address the structural gaps this analysis documents. The counties that score highest on the composite vulnerability index — Piscataquis, Aroostook, and Washington — should be the primary focus of that investment, whether through rural health clinic expansion, loan forgiveness programs for physicians who commit to underserved counties, or transportation infrastructure that reduces effective drive times to hospital care.

There is an important tension worth naming directly. The same federal legislative environment that created the RHTP also contains proposed Medicaid reductions that are projected to remove approximately 32,700 Mainers from coverage. Those losses would fall disproportionately on rural counties — the same counties that score highest on this vulnerability index. Funding new infrastructure while simultaneously reducing coverage for the people who would use it is a policy contradiction. Organizations working to direct RHTP funds should also be engaged in the parallel fight to protect Medicaid enrollment in rural Maine.

### Limitations

This analysis operates at the county level, which obscures meaningful variation within counties. Aroostook County is the largest county east of the Mississippi River; conditions in Presque Isle are not the same as conditions in the towns near the Canadian border. A finer-grained analysis using Census tract or town-level data would produce a more precise picture.

The physician supply figures used here are estimates derived from the AHRF dataset, not verified real-time counts. Physician counts change as providers retire, relocate, or change specialties, and rural areas often experience abrupt losses when a single long-serving physician retires. The drive time calculations use straight-line distance with a multiplier rather than actual road routing, which means they cannot account for seasonal road closures, ferry crossings, or specific bottlenecks in Maine's road network. Finally, this analysis does not account for telehealth services, which have expanded significantly in rural Maine since 2020 and may partially offset geographic barriers to primary care — though they cannot substitute for hospital-based acute care.

### Future Work

This analysis could be extended in three directions. First, a town-level analysis using Census place data would reveal within-county variation that the county-level model cannot capture. Second, replacing straight-line distance estimates with actual road routing — using a service such as the OpenRouteService API — would produce more accurate drive time estimates, particularly for coastal counties where water creates indirect routes. Third, repeating this analysis over time as RHTP funding is deployed would allow researchers and policymakers to measure whether the investment is actually closing the access gaps it is designed to address.

---

## 5. Conclusion

This analysis finds that Piscataquis, Aroostook, and Washington counties face the greatest combined barriers to healthcare access in Maine, driven by low physician density, elevated poverty, and long distances to the nearest hospital. No single metric tells the full story; it is the combination of disadvantages that defines true vulnerability. As Maine prepares to deploy $190 million in rural health funding, a composite, data-driven approach to identifying need — rather than administrative designation alone — offers the clearest path to directing resources where they will do the most good.

---

## References

- HRSA Health Professional Shortage Area (HPSA) data: https://data.hrsa.gov
- US Census Bureau American Community Survey (ACS): https://api.census.gov
- AHRF physician workforce data: https://data.hrsa.gov/topics/health-workforce/nchwa/ahrf
- Maine DHHS Rural Health Transformation Program: https://www.maine.gov/dhhs/ruralhealth
- Maine hospital locations: compiled from MaineHealth, Northern Light Health, and Maine EMS public records
