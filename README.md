# Usage stats

Updated 2026-12-25 by the Usage stats workflow on `main`. The counts are what npm and GitHub publish; nothing is collected from the server or its users.

| | Last 7 days | Last 30 days |
| --- | --- | --- |
| npm downloads | 200 | 1851 |
| Repository views | 58 | 784 |
| Repository clones | 104 | 965 |

A dash means coverage is incomplete. Each total covers full UTC days through yesterday.

Claude Desktop extension downloads, all releases: 643.

Docker image downloads from ghcr.io, all versions: 1242 (as of 2026-12-25).

npm counts every download, including CI runs, mirrors and repeated `npx` installs, and ghcr.io counts every image pull, so read them as a trend rather than a number of users. Daily unique visitors cannot be added up into unique visitors for a longer period.

## GitHub reach and referrers

GitHub’s rolling 14-day window, recorded on 2026-12-25 (UTC).

Unique repository visitors: 53. Unique cloners: 174.

| Top referring sites | Views | Unique visitors |
| --- | ---: | ---: |
| Google | 14 | 5 |
| reddit.com | 11 | 7 |
| github.com | 7 | 7 |
| com.reddit.frontpage | 6 | 3 |
| Bing | 1 | 1 |
| DuckDuckGo | 1 | 1 |
| t.co | 1 | 1 |

```mermaid
xychart-beta
  title "npm downloads per week"
  x-axis ["10-12", "10-19", "10-26", "11-02", "11-09", "11-16", "11-23", "11-30", "12-07", "12-14"]
  y-axis "downloads"
  bar [1400, 140, 833, 491, 815, 667, 489, 583, 343, 398]
```

```mermaid
xychart-beta
  title "Repository views per week"
  x-axis ["11-09", "11-16", "11-23", "11-30", "12-07", "12-14"]
  y-axis "views"
  bar [630, 232, 524, 115, 66, 74]
```

Files: `npm-downloads.csv`, `github-traffic.csv`, `github-traffic-windows.csv` and `referrers.csv` (14-day snapshots), `extension-downloads.csv` (running totals per release), `image-downloads.csv` (running totals of the Docker image).
