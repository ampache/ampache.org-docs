---
title: "Advanced Search"
metaTitle: "Advanced Search"
description: "API documentation"
---

## API4 Advanced Search

Advanced search is the API method to access the search rules used in the WEB UI. It can be confusing to process how the rules are generated so this has been split into it's own page.

## Using advanced_search

Perform an advanced search given passed rules. This works in a similar way to the web/UI search pages.
You can pass multiple rules as well as joins to create in depth search results

Rules must be sent in groups of 3 using an int (starting from 1) to designate which rules are combined.
Use operator ('and'|'or') to choose whether to join or separate each rule when searching.

* Rule arrays must contain the following:
  * rule name (e.g. rule_1['title'], rule_2['album'])
  * rule operator (e.g. rule_1_operator[0], rule_2_operator[3])
  * rule input (e.g. rule_1_input['Prodigy'], rule_2_input['Land'])

### Available search rules

Select the type of search based on the type of data you are searching for. (songs, playlists, etc)

Some older rule names are still accepted as aliases of the current names (e.g. `artist` is `song_artist` for a song search, `tag` is `genre`, `album_tag` is `album_genre` and `artist_tag` is `artist_genre`).
Names are matched per search type and an unknown rule name is silently ignored.
Some rules only exist when a server setting is enabled:

* `ratings`: every rating, favorite and popularity rule (`myrating`, `rating`, `albumrating`, `artistrating`, `songrating`, `podcastrating`, `podcast_episoderating`, `my_flagged_*`, `favorite*`, `weight_*` and `other_user*`)
* `licensing`: `license` and `no_license`
* `enable_custom_metadata`: `metadata`
* `video`: `video_count` (genre search)
* `album_art_store_disk`: `waveform` is only offered when this is **off**


| rule_1                     | Title                               | Type              |                              Valid Items                              |
|----------------------------|-------------------------------------|-------------------|:---------------------------------------------------------------------:|
| anywhere                   | Any searchable text                 | text              |                                  song                                 |
| none                       | None                                | is_true           |                                  song                                 |
| title                      | Title / Name                        | text              | song, artist, album, playlist, label, genre, podcast, podcast_episode |
| album                      | Album Title                         | text              |                              song, artist                             |
| song_artist                | Song Artist                         | text              |                              song, album                              |
| album_artist               | Album Artist                        | text              |                              song, album                              |
| composer                   | Composer                            | text              |                                  song                                 |
| track                      | Track                               | numeric           |                                  song                                 |
| year                       | Year                                | numeric           |                              song, album                              |
| time                       | Length (in minutes)                 | numeric           |             song, artist, album, podcast, podcast_episode             |
| label                      | Label                               | text              |                                  song                                 |
| comment                    | Comment                             | text              |                                  song                                 |
| lyrics                     | Lyrics                              | text              |                                  song                                 |
| id                         | Database ID                         | numeric           |     song, artist, album, playlist, label, podcast, podcast_episode    |
| myrating                   | My Rating                           | numeric           |             song, artist, album, podcast, podcast_episode             |
| rating                     | Rating (Average)                    | numeric           |             song, artist, album, podcast, podcast_episode             |
| albumrating                | My Rating (Album)                   | numeric           |                              song, artist                             |
| artistrating               | My Rating (Artist)                  | numeric           |                              song, album                              |
| my_flagged_song            | My Favorite Songs                   | boolean           |                          song, artist, album                          |
| my_flagged_album           | My Favorite Albums                  | boolean           |                          song, artist, album                          |
| my_flagged_artist          | My Favorite Artists                 | boolean           |                          song, artist, album                          |
| favorite                   | Favorites                           | text              |             song, artist, album, podcast, podcast_episode             |
| favorite_album             | Favorites (Album)                   | text              |                                  song                                 |
| favorite_artist            | Favorites (Artist)                  | text              |                                  song                                 |
| weight_song                | Song popularity score               | numeric           |                          song, artist, album                          |
| weight_album               | Album popularity score              | numeric           |                          song, artist, album                          |
| weight_artist              | Artist popularity score             | numeric           |                          song, artist, album                          |
| other_user                 | Another User                        | user_numeric      |             song, artist, album, podcast, podcast_episode             |
| other_user_album           | Another User (Album)                | user_numeric      |                                  song                                 |
| other_user_artist          | Another User (Artist)               | user_numeric      |                                  song                                 |
| played_times               | # Played                            | numeric           |             song, artist, album, podcast, podcast_episode             |
| skipped_times              | # Skipped                           | numeric           |             song, artist, album, podcast, podcast_episode             |
| played_or_skipped_times    | # Played or Skipped                 | numeric           |             song, artist, album, podcast, podcast_episode             |
| play_skip_ratio            | Played/Skipped ratio                | numeric           |                                  song                                 |
| last_play                  | My Last Play                        | days              |             song, artist, album, podcast, podcast_episode             |
| last_skip                  | My Last Skip                        | days              |             song, artist, album, podcast, podcast_episode             |
| last_play_or_skip          | My Last Play or Skip                | days              |             song, artist, album, podcast, podcast_episode             |
| played                     | Played                              | boolean           |             song, artist, album, podcast, podcast_episode             |
| myplayed                   | Played by Me                        | boolean           |             song, artist, album, podcast, podcast_episode             |
| myplayedalbum              | Played by Me (Album)                | boolean           |                                  song                                 |
| myplayedartist             | Played by Me (Artist)               | boolean           |                              song, album                              |
| myplayed_times             | # Played by Me                      | numeric           |             song, artist, album, podcast, podcast_episode             |
| myskipped_times            | # Skipped by Me                     | numeric           |             song, artist, album, podcast, podcast_episode             |
| myplayed_or_skipped_times  | # Played or Skipped by Me           | numeric           |             song, artist, album, podcast, podcast_episode             |
| recent_played              | Recently Played                     | recent_played     |             song, artist, album, podcast, podcast_episode             |
| genre                      | Genre                               | text              |                          song, artist, album                          |
| album_genre                | Album Genre                         | text              |                                  song                                 |
| artist_genre               | Artist Genre                        | text              |                                  song                                 |
| no_genre                   | No Genre                            | is_true           |                          song, artist, album                          |
| genre_count_song           | Song Count                          | numeric           |                          song, artist, album                          |
| genre_count_album          | Album Count                         | numeric           |                          song, artist, album                          |
| genre_count_artist         | Artist Count                        | numeric           |                          song, artist, album                          |
| playlist                   | Playlist                            | boolean_subsearch |                          song, artist, album                          |
| smartplaylist              | Smart Playlist                      | boolean_subsearch |                              song, album                              |
| playlist_name              | Playlist Name                       | text              |                          song, artist, album                          |
| file                       | Filename                            | text              |          song, artist, album, video, podcast, podcast_episode         |
| bitrate                    | Bitrate                             | numeric           |                                  song                                 |
| added                      | Date Added                          | date              |                 song, album, podcast, podcast_episode                 |
| updated                    | Date Updated                        | date              |                 song, album, podcast, podcast_episode                 |
| license                    | Music License                       | boolean_numeric   |                                  song                                 |
| no_license                 | No Music License                    | is_true           |                                  song                                 |
| recent_added               | Recently Added                      | recent_added      |                              song, album                              |
| recent_updated             | Recently Updated                    | recent_updated    |                                  song                                 |
| days_added                 | Added                               | days              |             song, artist, album, podcast, podcast_episode             |
| days_updated               | Updated                             | days              |                     song, podcast, podcast_episode                    |
| possible_duplicate         | Possible Duplicate                  | is_true           |                          song, artist, album                          |
| duplicate_tracks           | Duplicate Album Tracks              | is_true           |                              song, album                              |
| possible_duplicate_album   | Possible Duplicate Albums           | is_true           |                              song, artist                             |
| orphaned_album             | Orphaned Album                      | is_true           |                                  song                                 |
| catalog                    | Catalog                             | boolean_numeric   |                          song, artist, album                          |
| waveform                   | Waveform                            | boolean           |                                  song                                 |
| mbid                       | MusicBrainz ID                      | text              |                          song, artist, album                          |
| mbid_album                 | MusicBrainz ID (Album)              | text              |                              song, artist                             |
| mbid_artist                | MusicBrainz ID (Artist)             | text              |                              song, album                              |
| song                       | Song Title                          | text              |                             artist, album                             |
| summary                    | Summary                             | text              |                                 artist                                |
| yearformed                 | Year Formed                         | numeric           |                                 artist                                |
| placeformed                | Place Formed                        | text              |                                 artist                                |
| album_count                | Album Count                         | numeric           |                              artist, tag                              |
| song_count                 | Song Count                          | numeric           |                           artist, album, tag                          |
| songrating                 | My Rating (Song)                    | numeric           |                             artist, album                             |
| song_genre                 | Song Genre                          | text              |                             artist, album                             |
| has_image                  | Local Image                         | boolean           |                             artist, album                             |
| image_width                | Image Width                         | numeric           |                             artist, album                             |
| image_height               | Image Height                        | numeric           |                             artist, album                             |
| mbid_song                  | MusicBrainz ID (Song)               | text              |                             artist, album                             |
| original_year              | Original Year                       | numeric           |                                 album                                 |
| release_type               | Release Type                        | text              |                                 album                                 |
| release_status             | Release Status                      | text              |                                 album                                 |
| version                    | Release Comment                     | text              |                                 album                                 |
| barcode                    | Barcode                             | text              |                                 album                                 |
| catalog_number             | Catalog Number                      | text              |                                 album                                 |
| disk_count                 | Disk Count                          | numeric           |                                 album                                 |
| duplicate_mbid_group       | Duplicate MusicBrainz Release Group | is_true           |                                 album                                 |
| type                       | Type                                | boolean_numeric   |                                playlist                               |
| category                   | Category                            | text              |                                 label                                 |
| artist_count               | Album Count                         | numeric           |                                  tag                                  |
| video_count                | Video Count                         | numeric           |                                  tag                                  |
| episode_count              | Episode Count                       | numeric           |                                podcast                                |
| podcast_episode            | Podcast Episode                     | text              |                                podcast                                |
| state                      | Status                              | boolean_numeric   |                        podcast, podcast_episode                       |
| podcastrating              | My Rating (Podcast)                 | numeric           |                        podcast, podcast_episode                       |
| podcast_episoderating      | My Rating (Podcast Episode)         | numeric           |                        podcast, podcast_episode                       |
| my_flagged_podcast         | My Favorite Podcasts                | boolean           |                        podcast, podcast_episode                       |
| my_flagged_podcast_episode | My Favorite Podcast Episodes        | boolean           |                        podcast, podcast_episode                       |
| weight_podcast             | Podcast popularity score            | numeric           |                        podcast, podcast_episode                       |
| weight_podcast_episode     | Podcast Episode popularity score    | numeric           |                        podcast, podcast_episode                       |
| pubdate                    | Publication Date                    | date              |                        podcast, podcast_episode                       |
| podcast                    | Podcast                             | text              |                            podcast_episode                            |
| metadata                   | Metadata                            | metadata (mixed)  |                                  song                                 |
| username                   | Username                            | text              |                                  user                                 |

### Available search operators

Select your operator (integer only!) based on the type or your selected search

| rule_1_operator | Text / Tags / Metadata            | Numeric / user_numeric                       | Date   | Boolean / Days                |
|:---------------:|-----------------------------------|----------------------------------------------|--------|-------------------------------|
|        0        | contains                          | is greater than or equal to / has loved      | before | is true / before (x) days ago |
|        1        | does not contain                  | is less than or equal to / has rated 5 stars | after  | is false / after (x) days ago |
|        2        | starts with                       | equals / has rated 4 stars                   |        |                               |
|        3        | ends with                         | does not equal / has rated 3 stars           |        |                               |
|        4        | is                                | is greater than / has rated 2 stars          |        |                               |
|        5        | is not                            | is less than / has rated 1 stars             |        |                               |
|  6 (Text Only)  | sounds like                       |                                              |        |                               |
|  7 (Text Only)  | does not sound like               |                                              |        |                               |
|  8 (Text Only)  | matches regular expression        |                                              |        |                               |
|  9 (Text Only)  | does not match regular expression |                                              |        |                               |

Rules of type `boolean_numeric` and `boolean_subsearch` (`playlist`, `smartplaylist`, `license`, `catalog`) use `0` = is, `1` = is not.
Rules of type `user_numeric` (`other_user`) also accept `6` = has not rated.
Rules of type `is_true` (`none`, `no_genre`, `no_license`, `possible_duplicate`, `duplicate_tracks`, `possible_duplicate_album`, `orphaned_album`, `duplicate_mbid_group`) only accept `0` = is true.
Rules of type `recent_played`, `recent_added` and `recent_updated` use operator `0` and the input is the number of items to return.
A `|` in `rule_1_input` splits it into one rule per value (except for the regular expression operators, which keep the `|`).

Send the correct input based on the type of search.

| rule_1_input |
|--------------|
| text         |
| integer      |
| boolean      |

**NOTE** To search metadata you need to add a 4th rule "rule_X_subtype"
Operators for metadata are using the text/tag types **AND** numeric types in a single list as they can be ints/strings/dates.
Currently there is not a simple way to identify what metadata types you have saved. New methods will be created for this.

### Metadata operator table

| rule_1_operator | Metadata                          |
|:---------------:|-----------------------------------|
|        0        | contains                          |
|        1        | does not contain                  |
|        2        | starts with                       |
|        3        | ends with                         |
|        4        | is                                |
|        5        | is not                            |
|  6 (Text Only)  | sounds like                       |
|  7 (Text Only)  | does not sound like               |
|  8 (Text Only)  | matches regular expression        |
|  9 (Text Only)  | does not match regular expression |
|        10       | is greater than or equal to       |
|        11       | is less than or equal to          |
|        12       | is                                |
|        13       | is not                            |
|        14       | is greater than                   |
|        15       | is less than                      |

To search a mixed type like metadata you must search using 4 rules.

* Search rule 1 for band containing 'Prodigy', Search Rule 2 for bbm > 120
  * rule name (e.g. rule_1['metadata'], rule_2['metadata'])
  * rule operator (e.g. rule_1_operator[0], rule_2_operator[12])
  * rule input (e.g. rule_1_input['Prodigy'], rule_2_input['120'])
  * rule subtype (e.g. rule_1_subtype['4'], rule_2_subtype['9'])

### advanced_search parameters

@param array $input

INPUTS

* operator = (string) `and`|`or` (whether to match one rule or all; default `and`)
* rule_1 = (string) rule name; send `rule_N`, `rule_N_operator` and `rule_N_input` as separate parameters for each rule (N = 1, 2, 3...)
* rule_1_operator = (integer) operator code; the codes depend on the rule type
* rule_1_input = (string) the value you are searching for
* type = (string) `song`, `album`, `artist`, `song_artist`, `album_artist`, `playlist`, `user`, `video` (default `song`)
  * Other search types (`label`, `genre`, `tag`, `podcast`, `podcast_episode`) are accepted but their results are rendered as songs, so API4 cannot return them usefully
* random = (integer) `0`, `1` (random order of results; default to 0)
* offset = (integer)
* limit = (integer)
