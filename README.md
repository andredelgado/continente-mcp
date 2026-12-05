# Usage stats

Updated 2026-12-05 by the Usage stats workflow on `main`. The counts are what npm and GitHub publish; nothing is collected from the server or its users.

| | Last 7 days | Last 30 days |
| --- | --- | --- |
| npm downloads | 409 | 2429 |
| Repository views | 106 | 1894 |
| Repository clones | 275 | 1784 |

A dash means coverage is incomplete. Each total covers full UTC days through yesterday.

Claude Desktop extension downloads, all releases: 470.

Docker image downloads from ghcr.io, all versions: 524 (as of 2026-12-05).

npm counts every download, including CI runs, mirrors and repeated `npx` installs, and ghcr.io counts every image pull, so read them as a trend rather than a number of users. Daily unique visitors cannot be added up into unique visitors for a longer period.

## GitHub reach and referrers

GitHub’s rolling 14-day window, recorded on 2026-12-05 (UTC).

Unique repository visitors: 383. Unique cloners: 184.

| Top referring sites | Views | Unique visitors |
| --- | ---: | ---: |
| t.co | 226 | 203 |
| Google | 62 | 58 |
| reddit.com | 46 | 33 |
| github.com | 17 | 12 |
| com.reddit.frontpage | 7 | 5 |
| teams.public.onecdn.static.microsoft | 5 | 5 |
| Bing | 3 | 3 |
| ecosia.org | 3 | 3 |
| DuckDuckGo | 2 | 2 |
| ai-powered.com | 1 | 1 |

```mermaid
xychart-beta
  title "npm downloads per week"
  x-axis ["10-12", "10-19", "10-26", "11-02", "11-09", "11-16", "11-23"]
  y-axis "downloads"
  bar [1400, 140, 833, 491, 815, 667, 489]
```

```mermaid
xychart-beta
  title "Repository views per week"
  x-axis ["11-09", "11-16", "11-23"]
  y-axis "views"
  bar [630, 232, 524]
```

Files: `npm-downloads.csv`, `github-traffic.csv`, `github-traffic-windows.csv` and `referrers.csv` (14-day snapshots), `extension-downloads.csv` (running totals per release), `image-downloads.csv` (running totals of the Docker image).
