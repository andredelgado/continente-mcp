# Usage stats

Updated 2026-12-07 by the Usage stats workflow on `main`. The counts are what npm and GitHub publish; nothing is collected from the server or its users.

| | Last 7 days | Last 30 days |
| --- | --- | --- |
| npm downloads | 380 | 2443 |
| Repository views | 89 | 1664 |
| Repository clones | 145 | 1746 |

A dash means coverage is incomplete. Each total covers full UTC days through yesterday.

Claude Desktop extension downloads, all releases: 490.

Docker image downloads from ghcr.io, all versions: 578 (as of 2026-12-07).

npm counts every download, including CI runs, mirrors and repeated `npx` installs, and ghcr.io counts every image pull, so read them as a trend rather than a number of users. Daily unique visitors cannot be added up into unique visitors for a longer period.

## GitHub reach and referrers

GitHub’s rolling 14-day window, recorded on 2026-12-07 (UTC).

Unique repository visitors: 377. Unique cloners: 163.

| Top referring sites | Views | Unique visitors |
| --- | ---: | ---: |
| t.co | 226 | 203 |
| Google | 67 | 61 |
| reddit.com | 34 | 28 |
| github.com | 13 | 10 |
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
  bar [1400, 140, 833, 491, 815, 667, 489, 380]
```

```mermaid
xychart-beta
  title "Repository views per week"
  x-axis ["11-09", "11-16", "11-23", "11-30"]
  y-axis "views"
  bar [630, 232, 524, 89]
```

Files: `npm-downloads.csv`, `github-traffic.csv`, `github-traffic-windows.csv` and `referrers.csv` (14-day snapshots), `extension-downloads.csv` (running totals per release), `image-downloads.csv` (running totals of the Docker image).
