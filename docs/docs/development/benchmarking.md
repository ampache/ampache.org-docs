---
title: "Benchmarking"
metaTitle: "Benchmarking"
description: "Ampache 8.6.0 against 8.5.0 and Ampache7 on a 3 million track library"
---

8.6.0 is the `develop` branch at commit `045c020282`. 8.5.0 and Ampache7 are from the original 3M run. All times are milliseconds (median of 3 runs).

**Dataset:** 3,000,000 songs, 250,000 albums, 60,000 artists, 10,000 users, 14.6M plays, 5.9M ratings. **Server:** MariaDB 12.3.3 with a 128 MB InnoDB buffer pool (a small, disk-bound setting). **Users:** admin, a filtered user (2 of 3 catalogs), a plain user and a sharer.

## Summary

Percentages compare response times: positive means 8.6.0 is faster. Times are milliseconds unless marked.

| Measure                                                      | vs 8.5.0   | vs Ampache7 |
| ------------------------------------------------------------ | ---------- | ----------- |
| Cases compared (count)                                       | 180        | 163         |
| Cases skipped (error, timeout or no data on that version)    | 11         | 28          |
| 8.6.0 faster (count of cases)                                | 143        | 148         |
| 8.6.0 within 2% (count of cases)                             | 6          | 2           |
| 8.6.0 slower (count of cases)                                | 31         | 13          |
| Faster: min improvement                                      | 2.6%       | 10.1%       |
| Faster: max improvement                                      | 100.0%     | 100.0%      |
| Faster: mean improvement                                     | 73.6%      | 82.5%       |
| Faster: median improvement                                   | 92.6%      | 94.6%       |
| Slower: min regression                                       | 4.9%       | 4.3%        |
| Slower: max regression                                       | 25.5%      | 63.3%       |
| Slower: mean regression                                      | 12.5%      | 30.5%       |
| Slower: median regression                                    | 12.3%      | 17.2%       |
| Overall mean change (positive = 8.6.0 faster)                | 56.3%      | 72.5%       |
| Overall median change                                        | 73.5%      | 93.7%       |
| Total time over the compared cases, 8.6.0 vs other (seconds) | 115 vs 973 | 90 vs 1177  |
| Largest absolute slowdown (milliseconds)                     | 6          | 16          |

**Every case where 8.6.0 is slower is slower by under 50 ms** (largest: 6 ms against 8.5.0, 16 ms against Ampache7). The percentages look large only because those calls take 4–25 ms.

A positive percentage means 8.6.0 is faster. The 100% maximum is 99.98% rounded: 8.6.0 answers in 10–18 ms where the older version took 17–77 s, and those requests completed. Timeouts, failures and truncated responses are excluded from the statistics, which is the conservative choice.

## 8.6.0 vs 8.5.0: biggest improvements

| Case                               | 8.6.0 (ms) | 8.5.0 (ms) | 8.6.0 is faster by |
| ---------------------------------- | ---------: | ---------: | -----------------: |
| api8 stats song highest [filtered] |         18 |      77140 |  99.98% (77122 ms) |
| api8 stats album recent [admin]    |         13 |      52401 |  99.98% (52388 ms) |
| api6 stats song highest [filtered] |         18 |      70643 |  99.98% (70625 ms) |
| api6 stats artist recent [sharer]  |         10 |      17037 |  99.94% (17027 ms) |
| api6 stats song recent [admin]     |         18 |      22785 |  99.92% (22767 ms) |
| sub getGenres [admin]              |          7 |       6593 |   99.89% (6586 ms) |
| api6 stats album highest [sharer]  |         12 |      10290 |  99.88% (10278 ms) |
| api6 stats song recent [sharer]    |         17 |      11406 |  99.85% (11389 ms) |
| api6 genres [sharer]               |         10 |       6515 |   99.84% (6505 ms) |
| sub getGenres [filtered]           |          7 |       4352 |   99.84% (4345 ms) |
| api6 stats album recent [admin]    |         13 |       7415 |   99.82% (7402 ms) |
| api6 genres [admin]                |         11 |       6063 |   99.82% (6052 ms) |

## 8.6.0 vs 8.5.0: every case where 8.6.0 is slower (all under 50 ms)

| Case                                            | 8.6.0 (ms) | 8.5.0 (ms) | 8.6.0 is slower by (% and ms) |
| ----------------------------------------------- | ---------: | ---------: | ----------------------------: |
| sub getAlbumList2 alphabeticalByName [admin]    |        7.4 |        5.9 |                +25.5% (+2 ms) |
| sub getStarred2 [admin]                         |       12.5 |       10.3 |                +21.9% (+2 ms) |
| sub getArtists [filtered]                       |        7.2 |        5.9 |                +21.7% (+1 ms) |
| sub getNowPlaying [filtered]                    |        6.9 |        5.7 |                +21.6% (+1 ms) |
| sub getAlbumList2 highest [filtered]            |       11.6 |        9.9 |                +17.6% (+2 ms) |
| sub getStarred2 [filtered]                      |       13.2 |       11.3 |                +16.9% (+2 ms) |
| api6 artist albums [filtered]                   |       11.0 |        9.5 |                +16.1% (+2 ms) |
| sub getArtists [admin]                          |        6.7 |        5.7 |                +16.0% (+1 ms) |
| web artist page [filtered]                      |       22.6 |       19.8 |                +14.4% (+3 ms) |
| sub getAlbumList2 newest [filtered]             |       13.4 |       11.7 |                +14.0% (+2 ms) |
| sub getIndexes [admin]                          |        6.8 |        6.0 |                +13.9% (+1 ms) |
| sub getNowPlaying [admin]                       |        6.5 |        5.7 |                +12.9% (+1 ms) |
| sub getAlbumList2 alphabeticalByName [filtered] |        6.5 |        5.8 |                +12.8% (+1 ms) |
| web show_user stats [admin]                     |       14.8 |       13.2 |                +12.4% (+2 ms) |
| web browse playlist [filtered]                  |       15.3 |       13.6 |                +12.3% (+2 ms) |
| web browse playlist [admin]                     |       15.4 |       13.7 |                +12.3% (+2 ms) |
| web random advanced form [admin]                |       14.6 |       13.0 |                +12.0% (+2 ms) |
| api6 stats song flagged [admin]                 |       61.9 |       55.5 |                +11.5% (+6 ms) |
| api6 stats artist newest [filtered]             |       11.4 |       10.3 |                +10.7% (+1 ms) |
| sub getIndexes [filtered]                       |        6.7 |        6.1 |                +10.5% (+1 ms) |
| api6 stats song newest [admin]                  |       16.4 |       15.0 |                 +9.3% (+1 ms) |
| api6 playlists [sharer]                         |       14.9 |       13.6 |                 +9.3% (+1 ms) |
| web show_user stats [filtered]                  |       13.9 |       12.8 |                 +8.9% (+1 ms) |
| web random advanced form [filtered]             |       13.7 |       12.6 |                 +8.8% (+1 ms) |
| sub getAlbumList2 newest [admin]                |       12.8 |       11.8 |                 +8.2% (+1 ms) |
| api6 artist albums [sharer]                     |        9.4 |        8.8 |                 +6.7% (+1 ms) |
| api6 album songs [admin]                        |       11.4 |       10.7 |                 +6.4% (+1 ms) |
| web album page [filtered]                       |       22.2 |       21.0 |                 +5.8% (+1 ms) |
| sub getAlbumList2 highest [admin]               |       13.2 |       12.5 |                 +5.7% (+1 ms) |
| api6 album songs [sharer]                       |       11.1 |       10.5 |                 +5.5% (+1 ms) |
| api6 stats song newest [sharer]                 |       14.7 |       14.0 |                 +4.9% (+1 ms) |

## 8.6.0 vs Ampache7: biggest improvements

| Case                                | 8.6.0 (ms) | Ampache7 (ms) | 8.6.0 is faster by |
| ----------------------------------- | ---------: | ------------: | -----------------: |
| api6 stats song frequent [sharer]   |         16 |         69424 |  99.98% (69407 ms) |
| api6 stats artist frequent [sharer] |         11 |         45037 |  99.98% (45026 ms) |
| api6 stats album recent [filtered]  |         12 |         49047 |  99.98% (49035 ms) |
| api6 stats song highest [filtered]  |         18 |         66720 |  99.97% (66702 ms) |
| api6 stats album frequent [sharer]  |         12 |         45010 |  99.97% (44998 ms) |
| api6 stats song recent [filtered]   |         18 |         60440 |  99.97% (60422 ms) |
| api6 stats song newest [sharer]     |         15 |         24137 |  99.94% (24123 ms) |
| api6 stats song newest [admin]      |         16 |         25541 |  99.94% (25525 ms) |
| api6 stats song newest [filtered]   |         15 |         17231 |  99.92% (17216 ms) |
| sub getArtists [admin]              |          7 |          7715 |   99.91% (7708 ms) |
| sub getArtists [filtered]           |          7 |          7796 |   99.91% (7789 ms) |
| api6 stats artist random [sharer]   |         46 |         46930 |  99.90% (46884 ms) |

## 8.6.0 vs Ampache7: every case where 8.6.0 is slower (all under 50 ms)

| Case                                            | 8.6.0 (ms) | Ampache7 (ms) | 8.6.0 is slower by (% and ms) |
| ----------------------------------------------- | ---------: | ------------: | ----------------------------: |
| sub getNowPlaying [filtered]                    |        6.9 |           4.2 |                +63.3% (+3 ms) |
| sub getAlbumList2 alphabeticalByName [admin]    |        7.4 |           4.6 |                +60.6% (+3 ms) |
| sub getNowPlaying [admin]                       |        6.5 |           4.0 |                +60.0% (+2 ms) |
| sub getIndexes [filtered]                       |        6.7 |           4.3 |                +57.4% (+2 ms) |
| sub getIndexes [admin]                          |        6.8 |           4.4 |                +54.9% (+2 ms) |
| sub getAlbumList2 alphabeticalByName [filtered] |        6.5 |           4.7 |                +40.4% (+2 ms) |
| sub search3 [filtered]                          |      108.5 |          92.6 |               +17.2% (+16 ms) |
| web browse playlist [filtered]                  |       15.3 |          14.0 |                 +9.1% (+1 ms) |
| sub getStarred2 [filtered]                      |       13.2 |          12.2 |                 +8.3% (+1 ms) |
| api6 artist albums [filtered]                   |       11.0 |          10.2 |                 +7.8% (+1 ms) |
| sub search3 [admin]                             |      100.4 |          93.7 |                 +7.2% (+7 ms) |
| web show_user stats [filtered]                  |       13.9 |          13.1 |                 +6.4% (+1 ms) |
| sub getStarred2 [admin]                         |       12.5 |          12.0 |                 +4.3% (+1 ms) |

## What is still slow on 8.6.0 in absolute terms

| Case                                                      | 8.6.0 (seconds) | Why                                                                                                     |
| --------------------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------- |
| Rating searches (web, `api6` advanced; 4 stars and up)    | 11–16           | The result is 577,137 songs because this data has 1.8M rated songs. 8.5.0 and Ampache7 fail it outright |
| `api6` songs page, `index song`, `api8` songs deep offset | 5–6             | The API loads and sorts all 3M ids before slicing. 8.5.0 takes 9–11 s                                   |
| `api6` `search_songs`                                     | 3.5             | Full result then slice. 8.5.0 takes 9–30 s                                                              |
| `api6` list artist, artists page                          | 2.5–4.6         | Same pattern; on par with the other versions                                                            |

## What changed in 8.6.0 for this report

* Indexes (Migration 860006): `object_count` by `count_type`/`date` and by `user`/`date`; `song` by `weight`/`file_sort` and by `catalog`/`time`/`size`
* Stats lists, recent and home page read bounded index scans; withdrawn checks are scalar probes
* Rating search reads the stored `rating_average` table in all six search classes
* Browse counts filter on the row's own catalog column instead of a correlated subquery per row
* Web random picks use random ids instead of sorting by `RAND()`
* Play history keeps the date index when thousands of users share their plays
* Multi-genre browse filter no longer forces a full song scan
* Song title search reads the title index first when the pattern starts with `%`; prefix matches keep the index range
* `cleanup:consolidateStats` runs in batches of 250,000 plays, each in its own transaction

## Play history consolidation at 730 days (test on a copy)

* 4,916,206 plays older than 730 days became 4,876,217 summary rows; `object_count` fell from 14.67M to 9.75M rows (-34%)
* Counts stay exact: remaining plus summary equals the original for song, album and artist streams and skips
* Database 7.38 GB before, 6.57 GB after `OPTIMIZE TABLE` (-11%); `object_count` 3.8 GB to 2.6 GB
* Page times did not change (median -1.6%) except the home page: 712 to 339 ms (filtered), 719 to 451 ms (admin)
* On the 128 MB buffer pool the single-transaction delete ran at about 200 rows/s; with an 8 GB pool about 6,500 rows/s; `OPTIMIZE` took 15 minutes

## Cases skipped

| Version  | Case                                  | Reason                                   |
| -------- | ------------------------------------- | ---------------------------------------- |
| 8.5.0    | web search song rating [admin]        | timeout                                  |
| 8.5.0    | web search song rating [filtered]     | failed                                   |
| 8.5.0    | api6 stats song highest [admin]       | failed                                   |
| 8.5.0    | api6 adv search rating>=4 [admin]     | failed                                   |
| 8.5.0    | api6 users [admin]                    | duplicate harness label, stale 8.5.0 row |
| 8.5.0    | api6 adv search rating>=4 [filtered]  | failed                                   |
| 8.5.0    | api6 stats song highest [sharer]      | failed                                   |
| 8.5.0    | api6 stats album recent [sharer]      | failed                                   |
| 8.5.0    | api6 adv search rating>=4 [sharer]    | failed                                   |
| 8.5.0    | api8 stats song highest [admin]       | failed                                   |
| 8.5.0    | api8 play history [admin]             | timed out                                |
| Ampache7 | web random songs [admin]              | timeout                                  |
| Ampache7 | web random albums [admin]             | timeout                                  |
| Ampache7 | web search song rating [admin]        | truncated                                |
| Ampache7 | web random songs [filtered]           | truncated                                |
| Ampache7 | web random albums [filtered]          | timeout                                  |
| Ampache7 | web search song rating [filtered]     | failed                                   |
| Ampache7 | web play history [admin]              | missing                                  |
| Ampache7 | web play history skip [admin]         | missing                                  |
| Ampache7 | api6 stats song highest [admin]       | failed                                   |
| Ampache7 | api6 stats song recent [admin]        | failed                                   |
| Ampache7 | api6 adv search rating>=4 [admin]     | failed                                   |
| Ampache7 | api6 users [admin]                    | duplicate harness label, stale 8.5.0 row |
| Ampache7 | api6 adv search rating>=4 [filtered]  | failed                                   |
| Ampache7 | api6 stats song highest [sharer]      | timed out                                |
| Ampache7 | api6 stats song recent [sharer]       | failed                                   |
| Ampache7 | api6 adv search rating>=4 [sharer]    | failed                                   |
| Ampache7 | api8 stats song highest [admin]       | missing                                  |
| Ampache7 | api8 stats album recent [admin]       | missing                                  |
| Ampache7 | api8 stats artist frequent [admin]    | missing                                  |
| Ampache7 | api8 index song [admin]               | missing                                  |
| Ampache7 | api8 songs deep offset [admin]        | missing                                  |
| Ampache7 | api8 stats song highest [filtered]    | missing                                  |
| Ampache7 | api8 stats album recent [filtered]    | missing                                  |
| Ampache7 | api8 stats artist frequent [filtered] | missing                                  |
| Ampache7 | api8 index song [filtered]            | missing                                  |
| Ampache7 | api8 songs deep offset [filtered]     | missing                                  |
| Ampache7 | api8 play history [admin]             | missing                                  |
| Ampache7 | api8 browse play_history [admin]      | missing                                  |

## Full results (milliseconds, lower is better)

| Scenario                                        | 8.6.0 (ms) |    8.5.0 (ms) | Ampache7 (ms) |
| ----------------------------------------------- | ---------: | ------------: | ------------: |
| web home index [admin]                          |        666 |         10636 |          4186 |
| web browse song [admin]                         |        451 |         16830 |         17236 |
| web browse album [admin]                        |        499 |         20366 |         16887 |
| web browse artist [admin]                       |        219 |          3894 |          2874 |
| web browse tag [admin]                          |         16 |          6128 |          6966 |
| web browse playlist [admin]                     |         15 |            14 |            15 |
| web browse song sort total_count [admin]        |        450 |         16737 |         17516 |
| web browse album by year [admin]                |        497 |         20496 |         16847 |
| web stats newest [admin]                        |        480 |          1842 |          1580 |
| web stats highest [admin]                       |        471 |          1837 |          1572 |
| web stats recent [admin]                        |        473 |          1838 |          1570 |
| web stats popular [admin]                       |        474 |          1846 |          1576 |
| web stats flagged [admin]                       |        477 |          1846 |          1586 |
| web show_user stats [admin]                     |         15 |            13 |            16 |
| web random advanced form [admin]                |         15 |            13 |            20 |
| web random songs [admin]                        |         66 |          8572 |   ERR timeout |
| web random albums [admin]                       |         71 |          4256 |   ERR timeout |
| web search song title [admin]                   |        664 |          1082 |          7129 |
| web search song rating [admin]                  |      16422 |   ERR timeout | ERR truncated |
| web artist page [admin]                         |         22 |            47 |          6009 |
| web album page [admin]                          |         23 |            49 |          6037 |
| web home index [filtered]                       |        651 |         27315 |          4870 |
| web browse song [filtered]                      |       1153 |         34757 |         22671 |
| web browse album [filtered]                     |        381 |         17287 |         13695 |
| web browse artist [filtered]                    |        213 |          5120 |          4176 |
| web browse tag [filtered]                       |         16 |          4122 |          4769 |
| web browse playlist [filtered]                  |         15 |            14 |            14 |
| web browse song sort total_count [filtered]     |       1164 |         34395 |         22435 |
| web browse album by year [filtered]             |        373 |         17095 |         13706 |
| web show_user stats [filtered]                  |         14 |            13 |            13 |
| web random advanced form [filtered]             |         14 |            13 |            19 |
| web random songs [filtered]                     |         59 |          7063 | ERR truncated |
| web random albums [filtered]                    |         66 |          3093 |   ERR timeout |
| web search song title [filtered]                |        652 |          1064 |          7129 |
| web search song rating [filtered]               |      11435 |          FAIL |          FAIL |
| web artist page [filtered]                      |         23 |            20 |          5992 |
| web album page [filtered]                       |         22 |            21 |          6010 |
| web play history [admin]                        |        758 |          1821 |             - |
| web play history skip [admin]                   |       1668 |          1820 |             - |
| api6 stats song newest [admin]                  |         16 |            15 |         25541 |
| api6 stats song highest [admin]                 |         19 |          FAIL |          FAIL |
| api6 stats song frequent [admin]                |         16 |            20 |          1790 |
| api6 stats song recent [admin]                  |         18 |         22785 |          FAIL |
| api6 stats song flagged [admin]                 |         62 |            55 |           773 |
| api6 stats song random [admin]                  |        141 |           683 |          2713 |
| api6 stats album newest [admin]                 |         13 |            14 |           393 |
| api6 stats album highest [admin]                |         15 |          4247 |          3973 |
| api6 stats album frequent [admin]               |         14 |            21 |          3740 |
| api6 stats album recent [admin]                 |         13 |          7415 |          5549 |
| api6 stats album flagged [admin]                |         18 |            96 |           278 |
| api6 stats album random [admin]                 |         69 |            83 |           111 |
| api6 stats artist newest [admin]                |         10 |            11 |           141 |
| api6 stats artist highest [admin]               |         10 |          2905 |          2410 |
| api6 stats artist frequent [admin]              |         11 |            32 |          9412 |
| api6 stats artist recent [admin]                |         10 |          4054 |          4513 |
| api6 stats artist flagged [admin]               |         11 |           191 |           196 |
| api6 stats artist random [admin]                |         48 |          3223 |         41437 |
| api6 index song [admin]                         |       5934 |         10587 |          9464 |
| api6 index album [admin]                        |        352 |          6862 |          5789 |
| api6 list artist [admin]                        |        356 |          3734 |          2691 |
| api6 songs page [admin]                         |       6105 |         10811 |          9561 |
| api6 songs deep offset [admin]                  |       5941 |         10892 |          9551 |
| api6 albums page [admin]                        |        376 |          6863 |          5803 |
| api6 albums deep offset [admin]                 |        367 |          6883 |          5845 |
| api6 artists page [admin]                       |        118 |          3499 |          2489 |
| api6 artists filter name [admin]                |         25 |            91 |           104 |
| api6 genres [admin]                             |         11 |          6063 |          6850 |
| api6 genre songs [admin]                        |       2169 |         15398 |         13524 |
| api6 search_songs [admin]                       |       3522 |         29690 |         25264 |
| api6 adv search title [admin]                   |        634 |           975 |           922 |
| api6 adv search rating>=4 [admin]               |      16390 |          FAIL |          FAIL |
| api6 adv search play_count [admin]              |         39 |           681 |           621 |
| api6 adv search album rating [admin]            |        417 |          1331 |          2119 |
| api6 artist albums [admin]                      |          9 |             9 |            12 |
| api6 album songs [admin]                        |         11 |            11 |            24 |
| api6 playlists [admin]                          |         14 |            16 |            80 |
| api6 users [admin]                              |        314 |             8 |   ERR http403 |
| api6 stats song newest [filtered]               |         15 |            15 |         17231 |
| api6 stats song highest [filtered]              |         18 |         70643 |         66720 |
| api6 stats song frequent [filtered]             |         17 |            18 |          1844 |
| api6 stats song recent [filtered]               |         18 |          4264 |         60440 |
| api6 stats song flagged [filtered]              |         60 |            70 |           928 |
| api6 stats song random [filtered]               |        125 |          1228 |          1393 |
| api6 stats album newest [filtered]              |         13 |            14 |           374 |
| api6 stats album highest [filtered]             |         12 |          2911 |          2474 |
| api6 stats album frequent [filtered]            |         12 |            16 |          3661 |
| api6 stats album recent [filtered]              |         12 |          2906 |         49047 |
| api6 stats album flagged [filtered]             |         15 |           130 |           305 |
| api6 stats album random [filtered]              |         65 |           118 |            89 |
| api6 stats artist newest [filtered]             |         11 |            10 |           139 |
| api6 stats artist highest [filtered]            |         10 |          2527 |          2388 |
| api6 stats artist frequent [filtered]           |         10 |            18 |          9648 |
| api6 stats artist recent [filtered]             |         10 |          4142 |          4477 |
| api6 stats artist flagged [filtered]            |         11 |           189 |           197 |
| api6 stats artist random [filtered]             |         46 |          2126 |         27873 |
| api6 index song [filtered]                      |       5186 |          9600 |          8248 |
| api6 index album [filtered]                     |        258 |          5734 |          4674 |
| api6 list artist [filtered]                     |        403 |          4418 |          3362 |
| api6 songs page [filtered]                      |       5177 |          9689 |          8401 |
| api6 songs deep offset [filtered]               |       5171 |          9704 |          8393 |
| api6 albums page [filtered]                     |        270 |          5769 |          4697 |
| api6 albums deep offset [filtered]              |        269 |          5764 |          4714 |
| api6 artists page [filtered]                    |        164 |          4165 |          3154 |
| api6 artists filter name [filtered]             |         30 |            95 |           101 |
| api6 genres [filtered]                          |         10 |          4053 |          4579 |
| api6 genre songs [filtered]                     |       2134 |          9484 |          8626 |
| api6 search_songs [filtered]                    |       3517 |          9736 |          9468 |
| api6 adv search title [filtered]                |        625 |           967 |           914 |
| api6 adv search rating>=4 [filtered]            |      11468 |          FAIL |          FAIL |
| api6 adv search play_count [filtered]           |         35 |           674 |           627 |
| api6 adv search album rating [filtered]         |        293 |           903 |          1605 |
| api6 artist albums [filtered]                   |         11 |            10 |            10 |
| api6 album songs [filtered]                     |         11 |            11 |            25 |
| api6 playlists [filtered]                       |         14 |            16 |            81 |
| api6 stats song newest [sharer]                 |         15 |            14 |         24137 |
| api6 stats song highest [sharer]                |         18 |          FAIL | ERR timed out |
| api6 stats song frequent [sharer]               |         16 |            26 |         69424 |
| api6 stats song recent [sharer]                 |         17 |         11406 |          FAIL |
| api6 stats song flagged [sharer]                |         60 |           806 |          5189 |
| api6 stats song random [sharer]                 |        116 |          2155 |          3042 |
| api6 stats album newest [sharer]                |         13 |            14 |           760 |
| api6 stats album highest [sharer]               |         12 |         10290 |          9904 |
| api6 stats album frequent [sharer]              |         12 |            17 |         45010 |
| api6 stats album recent [sharer]                |         13 |          FAIL |          7963 |
| api6 stats album flagged [sharer]               |         16 |          1000 |          1891 |
| api6 stats album random [sharer]                |         59 |           168 |           166 |
| api6 stats artist newest [sharer]               |         10 |            10 |           140 |
| api6 stats artist highest [sharer]              |         10 |          3504 |          4411 |
| api6 stats artist frequent [sharer]             |         11 |            19 |         45037 |
| api6 stats artist recent [sharer]               |         10 |         17037 |          6963 |
| api6 stats artist flagged [sharer]              |         11 |           865 |           947 |
| api6 stats artist random [sharer]               |         46 |          6562 |         46930 |
| api6 index song [sharer]                        |       6054 |          9100 |          8977 |
| api6 index album [sharer]                       |        355 |          7231 |          7283 |
| api6 list artist [sharer]                       |        411 |          4791 |          4428 |
| api6 songs page [sharer]                        |       5962 |          9049 |          8948 |
| api6 songs deep offset [sharer]                 |       6002 |          9161 |          8954 |
| api6 albums page [sharer]                       |        369 |         11484 |          7214 |
| api6 albums deep offset [sharer]                |        367 |          7199 |          7198 |
| api6 artists page [sharer]                      |        163 |          4501 |          4235 |
| api6 artists filter name [sharer]               |         29 |            66 |            90 |
| api6 genres [sharer]                            |         10 |          6515 |          6595 |
| api6 genre songs [sharer]                       |       2171 |         13335 |         13253 |
| api6 search_songs [sharer]                      |       3518 |         32240 |         31784 |
| api6 adv search title [sharer]                  |        633 |          1101 |          1165 |
| api6 adv search rating>=4 [sharer]              |      16398 |          FAIL |          FAIL |
| api6 adv search play_count [sharer]             |         39 |           977 |          1044 |
| api6 adv search album rating [sharer]           |        421 |          1167 |          1654 |
| api6 artist albums [sharer]                     |          9 |             9 |            11 |
| api6 album songs [sharer]                       |         11 |            10 |            22 |
| api6 playlists [sharer]                         |         15 |            14 |            76 |
| api8 stats song highest [admin]                 |         20 |          FAIL |             - |
| api8 stats album recent [admin]                 |         13 |         52401 |             - |
| api8 stats artist frequent [admin]              |         11 |            23 |             - |
| api8 index song [admin]                         |       5969 |          8608 |             - |
| api8 songs deep offset [admin]                  |       6039 |          8786 |             - |
| api8 stats song highest [filtered]              |         18 |         77140 |             - |
| api8 stats album recent [filtered]              |         13 |          5348 |             - |
| api8 stats artist frequent [filtered]           |         11 |            15 |             - |
| api8 index song [filtered]                      |       5183 |          7772 |             - |
| api8 songs deep offset [filtered]               |       5210 |          7827 |             - |
| api8 play history [admin]                       |         18 | ERR timed out |             - |
| api8 browse play_history [admin]                |          7 |             7 |             - |
| sub getAlbumList2 newest [admin]                |         13 |            12 |           313 |
| sub getAlbumList2 recent [admin]                |         14 |          1827 |          6638 |
| sub getAlbumList2 frequent [admin]              |         16 |          1715 |          6748 |
| sub getAlbumList2 highest [admin]               |         13 |            12 |            31 |
| sub getAlbumList2 random [admin]                |         81 |           148 |           115 |
| sub getAlbumList2 alphabeticalByName [admin]    |          7 |             6 |             5 |
| sub getAlbumList2 byYear [admin]                |        395 |           391 |           389 |
| sub getArtists [admin]                          |          7 |             6 |          7715 |
| sub getIndexes [admin]                          |          7 |             6 |             4 |
| sub getRandomSongs [admin]                      |        127 |           750 |          2713 |
| sub getStarred2 [admin]                         |         13 |            10 |            12 |
| sub getGenres [admin]                           |          7 |          6593 |          6543 |
| sub search3 [admin]                             |        100 |          4003 |            94 |
| sub getNowPlaying [admin]                       |          6 |             6 |             4 |
| sub getAlbumList2 newest [filtered]             |         13 |            12 |           298 |
| sub getAlbumList2 recent [filtered]             |         13 |          1168 |          2821 |
| sub getAlbumList2 frequent [filtered]           |         15 |           924 |          2851 |
| sub getAlbumList2 highest [filtered]            |         12 |            10 |            14 |
| sub getAlbumList2 random [filtered]             |         65 |           154 |           100 |
| sub getAlbumList2 alphabeticalByName [filtered] |          7 |             6 |             5 |
| sub getAlbumList2 byYear [filtered]             |        280 |           279 |           539 |
| sub getArtists [filtered]                       |          7 |             6 |          7796 |
| sub getIndexes [filtered]                       |          7 |             6 |             4 |
| sub getRandomSongs [filtered]                   |        120 |          1966 |          1399 |
| sub getStarred2 [filtered]                      |         13 |            11 |            12 |
| sub getGenres [filtered]                        |          7 |          4352 |          4748 |
| sub search3 [filtered]                          |        108 |          2707 |            93 |
| sub getNowPlaying [filtered]                    |          7 |             6 |             4 |
