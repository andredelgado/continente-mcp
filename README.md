# Usage stats

Updated 2026-12-08 by the Usage stats workflow on `main`. The counts are what npm and GitHub publish; nothing is collected from the server or its users.

| | Last 7 days | Last 30 days |
| --- | --- | --- |
| npm downloads | 460 | 2601 |
| Repository views | 97 | 1569 |
| Repository clones | 191 | 1802 |

A dash means coverage is incomplete. Each total covers full UTC days through yesterday.

Claude Desktop extension downloads, all releases: 498.

Docker image downloads from ghcr.io, all versions: 641 (as of 2026-12-08).

npm counts every download, including CI runs, mirrors and repeated `npx` installs, and ghcr.io counts every image pull, so read them as a trend rather than a number of users. Daily unique visitors cannot be added up into unique visitors for a longer period.

## GitHub reach and referrers

GitHub’s rolling 14-day window, recorded on 2026-12-08 (UTC).

Unique repository visitors: 378. Unique cloners: 158.

| Top referring sites | Views | Unique visitors |
| --- | ---: | ---: |
| t.co | 226 | 203 |
| Google | 65 | 59 |
| reddit.com | 34 | 28 |
| github.com | 15 | 11 |
| com.reddit.frontpage | 5 | 5 |
| teams.public.onecdn.static.microsoft | 4 | 4 |
| Bing | 2 | 2 |
| DuckDuckGo | 2 | 2 |
| ecosia.org | 2 | 2 |
| ai-powered.com | 1 | 1 |

```mermaid
xychart-beta
  title "npm downloads per week"
  x-axis ["10-12", "10-19", "10-26", "11-02", "11-09", "11-16", "11-23", "11-30"]
  y-axis "downloads"
  bar [1400, 140, 833, 491, 815, 667, 489, 583]
```

```mermaid
xychart-beta
  title "Repository views per week"
  x-axis ["11-09", "11-16", "11-23", "11-30"]
  y-axis "views"
  bar [630, 232, 524, 115]
```

Files: `npm-downloads.csv`, `github-traffic.csv`, `github-traffic-windows.csv` and `referrers.csv` (14-day snapshots), `extension-downloads.csv` (running totals per release), `image-downloads.csv` (running totals of the Docker image).
