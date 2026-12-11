---
title: "Folder Search"
metaTitle: "Folder Search"
description: "API documentation"
---

## Folder Search

This page focuses on a single object type.

**NOTE** This type is only available in API8; earlier versions return an empty result

Refer to the main [Advanced Search](/api/api-advanced-search) page for further information regarding the advanced_search method.

## Available search rules

Select the type of search based on the type of data you are searching for. (songs, playlists, etc)

| rule_1                  | Title                       | Operator Type   |
|-------------------------|-----------------------------|-----------------|
| title                   | Name                        | text            |
| path                    | Path                        | text            |
| time                    | Length (in minutes)         | numeric         |
| object_count            | # Items                     | numeric         |
| playable                | Playable                    | boolean         |
| id                      | Database ID                 | numeric         |
| catalog                 | Catalog                     | boolean_numeric |
| myrating                | My Rating                   | numeric         |
| rating                  | Rating (Average)            | numeric         |
| my_flagged_folder       | My Favorite Folders         | boolean         |
| other_user              | Another User                | user_numeric    |
| played_times            | # Played                    | numeric         |
| skipped_times           | # Skipped                   | numeric         |
| played_or_skipped_times | # Played or Skipped         | numeric         |
| added                   | Date Added                  | date            |
| updated                 | Date Updated                | date            |
| recent_added            | Recently Added              | numeric_limit   |
| days_added              | Added                       | days            |
| days_updated            | Updated                     | days            |
| parent_name             | Name (Parent Folder)        | text            |
| parent_path             | Path (Parent Folder)        | text            |
| parent_id               | Database ID (Parent Folder) | numeric         |

## Available operator values

Select your operator (integer only!) based on the type or your selected search

| rule_1_operator | text                              | numeric                                      | date   | boolean, boolean_numeric, days |
|:---------------:|-----------------------------------|----------------------------------------------|--------|--------------------------------|
|        0        | contains                          | is greater than or equal to / has loved      | before | is true / before (x) days ago  |
|        1        | does not contain                  | is less than or equal to / has rated 5 stars | after  | is false / after (x) days ago  |
|        2        | starts with                       | equals / has rated 4 stars                   |        |                                |
|        3        | ends with                         | does not equal / has rated 3 stars           |        |                                |
|        4        | is                                | is greater than / has rated 2 stars          |        |                                |
|        5        | is not                            | is less than / has rated 1 stars             |        |                                |
|  6 (Text Only)  | sounds like                       |                                              |        |                                |
|  7 (Text Only)  | does not sound like               |                                              |        |                                |
|  8 (Text Only)  | matches regular expression        |                                              |        |                                |
|  9 (Text Only)  | does not match regular expression |                                              |        |                                |
