# What Kinds of Weaknesses Show Up in ICS Advisories?

What kinds of weaknesses show up most in industrial control system advisories, and are they getting more or less common? I'm Sourish, a BCA student learning data analysis, and this is my second portfolio project. I used Python and SQL on CISA's public advisory data to find out.

It builds on my first project, [ics-advisory-trends](https://github.com/sourish-chatterjee/ics-advisory-trends), which covered how many advisories there are and who is affected.

## The data
- **Source:** [ICS Advisory Project](https://github.com/icsadvprj/ICS-Advisory-Project) (CISA ICS advisories as CSV), used under the ODbL v1.0 licence
- **Size:** 4,126 advisory entries, 2010 to 24 Nov 2026 (2026 is a partial year, so trends stop at 2025)
- **Tools:** Python (pandas, matplotlib, seaborn) and SQL (SQLite)

## What I did
- Split the CWE column, because 1,641 entries list several weaknesses in one cell (1,733 messy values became 488 clean ones)
- Fixed 3 typos and set aside 26 "CWE-NA" placeholders
- Compared every weakness against the overall baseline: average CVSS score 7.84, with 76.6% of scored entries rated High or Critical

## What I found

### 1. Splitting the column changed the ranking
![Top 15 weaknesses](images/top_cwe.png)
- CWE-20 (improper input validation) leads with 406 entries, then CWE-121 (357), CWE-787 (338) and CWE-125 (318)
- Before splitting, CWE-787 and CWE-125 barely showed up, because they usually appear alongside other weaknesses

### 2. The mix has shifted over time
![Share of entries by weakness](images/cwe_trends.png)
- CWE-787, CWE-125 and CWE-306 went from 0-1.4% of entries in 2015 to 7.7-9.4% in 2025
- CWE-121 peaked at 23% in 2018, then fell to 5.5% by 2025
- I checked whether the 2018 peak was one vendor's batch. It wasn't: the 50 entries came from many vendors, and the biggest contributed 9
- I can't say why the mix shifted. One idea I haven't tested is that labelling habits changed over time

### 3. Some weaknesses come with higher severity
![Average severity of common weaknesses](images/common_vs_severe.png)
- Highest averages (30+ entries): CWE-190 (9.17), CWE-362 (9.15), CWE-78 (9.07)
- Most of the 15 most common weaknesses score above the 7.84 average. Cross-site scripting (CWE-79) is the only one below it
- CWE-306 (missing authentication) is both common and among the most severe
- A score belongs to a whole entry, so this shows which weaknesses tend to appear in higher-scored entries, not that they cause higher scores

### 4. Sectors differ, even without Siemens
![Weakness share by sector](images/sector_weakness_heatmap.png)
- CWE-787 appears in 9.1% of Critical Manufacturing entries, against 2.9-4.6% in other top sectors
- I suspected Siemens might be behind that, so I removed it. The share fell to 7.4% but stayed about double the others
- CWE-20 is more common in Food and Agriculture (14.3%) and Water and Wastewater (13.5%)

## Limits to keep in mind
- One entry can list several weaknesses and sectors, so counts don't add up to 4,126
- Gaps of 1-2 percentage points between sectors are probably noise
- Some weaknesses have only 30-45 entries, so their averages are shaky
- CVSS scoring changed over time, and the sector labels follow my own keyword rules
- This shows patterns, not causes

## What I'd try next
- Check whether the move from CWE-121 to CWE-787 is partly a labelling change
- Group weaknesses into families (memory, input handling, authentication)

## Files
- `notebooks/` has the full analysis
- `images/` has the charts

## Find me
Sourish · (https://www.linkedin.com/in/sourish-chatterjee-8b2b6334b/)
