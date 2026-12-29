# Usage stats

Updated 2026-12-29 by the Usage stats workflow on `main`. The counts are what npm and GitHub publish; nothing is collected from the server or its users.

| | Last 7 days | Last 30 days |
| --- | --- | --- |
| npm downloads | 261 | 1663 |
| Repository views | 40 | 313 |
| Repository clones | 158 | 906 |

A dash means coverage is incomplete. Each total covers full UTC days through yesterday.

Claude Desktop extension downloads, all releases: 677.

Docker image downloads from ghcr.io, all versions: 1361 (as of 2026-12-29).

npm counts every download, including CI runs, mirrors and repeated `npx` installs, and ghcr.io counts every image pull, so read them as a trend rather than a number of users. Daily unique visitors cannot be added up into unique visitors for a longer period.

## GitHub reach and referrers

GitHub’s rolling 14-day window, recorded on 2026-12-29 (UTC).

Unique repository visitors: 42. Unique cloners: 195.

| Top referring sites | Views | Unique visitors |
| --- | ---: | ---: |
| Google | 12 | 4 |
| reddit.com | 8 | 5 |
| com.reddit.frontpage | 7 | 3 |
| github.com | 2 | 2 |
| Bing | 1 | 1 |
| DuckDuckGo | 1 | 1 |

```mermaid
xychart-beta
  title "npm downloads per week"
  x-axis ["10-12", "10-19", "10-26", "11-02", "11-09", "11-16", "11-23", "11-30", "12-07", "12-14", "12-21"]
  y-axis "downloads"
  bar [1400, 140, 833, 491, 815, 667, 489, 583, 343, 398, 280]
```

```mermaid
xychart-beta
  title "Repository views per week"
  x-axis ["11-09", "11-16", "11-23", "11-30", "12-07", "12-14", "12-21"]
  y-axis "views"
  bar [630, 232, 524, 115, 66, 74, 46]
```

Files: `npm-downloads.csv`, `github-traffic.csv`, `github-traffic-windows.csv` and `referrers.csv` (14-day snapshots), `extension-downloads.csv` (running totals per release), `image-downloads.csv` (running totals of the Docker image).
