---
title: "Advanced Search"
metaTitle: "Advanced Search"
description: "API documentation"
---

## API5 Advanced Search

Advanced search is the API method to access the search rules used in the WEB UI.

It can be confusing to process how the rules are generated so this has been split into it's own page.

**NOTE** We have also condensed this page into subpages for each search type as well so you can focus on the objects you want.

## Search Types

You can search for multiple object types in advanced_search.

This is passed as a type argument and will only return this object in results

* [song](/api/advanced-search/song-advanced-search)
* [album](/api/advanced-search/album-advanced-search)
* [artist](/api/advanced-search/artist-advanced-search)
* song_artist (**NOTE** same rules as artist but only returns song artists) (**5.5.2+**)
* album_artist (**NOTE** same rules as artist but only returns album artists) (**5.5.2+**)
* [label](/api/advanced-search/label-advanced-search)
* [playlist](/api/advanced-search/playlist-advanced-search)
* [podcast](/api/advanced-search/podcast-advanced-search) (**Ampache 5.5.0+**)
* [podcast_episode](/api/advanced-search/podcast-episode-advanced-search) (**Ampache 5.5.0+**)
* [genre](/api/advanced-search/genre-advanced-search)
* tag (*Alias of genre)
* [user](/api/advanced-search/user-advanced-search)
* [video](/api/advanced-search/video-advanced-search)

## advanced_search parameters

@param array $input

| Input    | Type    | Description                                                                                                                                            | Optional |
|----------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------|---------:|
| operator | string  | and, or (whether to match one rule or all; default `and`)                                                                                              |      YES |
| rule_*   | array   | [`rule_1`, `rule_1_operator`, `rule_1_input`]                                                                                                          |       NO |
| rule_*   | array   | [`rule_2`, `rule_2_operator`, `rule_2_input`], [etc]                                                                                                   |      YES |
| type     | string  | `song`, `album`, `artist`, `song_artist`, `album_artist`, `label`, `playlist`, `podcast`, `podcast_episode`, `genre`, `user`, `video` (default `song`) |      YES |
| random   | boolean | `0`, `1` (random order of results; default to 0)                                                                                                       |      YES |
| offset   | integer | Return results starting from this index position                                                                                                       |      YES |
| limit    | integer | Maximum number of results to return                                                                                                                    |      YES |

## Using advanced_search

Perform an advanced search given passed rules. This works in a similar way to the web/UI search pages.

You can pass multiple rules as well as joins to create in depth search results

Rules must be sent in groups of 3 using an int (starting from 1) to designate which rules are combined.

Use operator ('and', 'or') to choose whether to join or separate each rule when searching.

* Rule arrays must contain the following:
  * rule name (e.g. rule_1['title'], rule_2['album'])
  * rule operator (e.g. rule_1_operator[0], rule_2_operator[3])
  * rule input (e.g. rule_1_input['Prodigy'], rule_2_input['Land'])

### Available search rules

Select the type of search based on the type of data you are searching for. (songs, playlists, etc)

Searching 'anywhere' searches song title, song filename, song genre, album title, artist title, label title and song comment

Some rules only exist when a config option is set:

* `ratings`: `myrating`, `rating`, `songrating`, `albumrating`, `artistrating`, `podcastrating`, `podcast_episoderating`, `favorite`, `favorite_album`, `favorite_artist`, `my_flagged_*`, `weight_*`, `other_user`, `other_user_album` and `other_user_artist`
* `licensing`: `license` and `no_license`
* `album_art_store_disk`: `waveform` is only available when this is disabled
* `video`: `video_count`

| rule_1                     | Title                                   | Operator Type     |                              Valid Types                              |
|----------------------------|-----------------------------------------|-------------------|:---------------------------------------------------------------------:|
| anywhere                   | Any searchable text                     | text              |                                  song                                 |
| title                      | Title / Name                            | text              | song, album, artist, playlist, label, podcast, podcast_episode, genre |
| name                       | (*Alias of title)                       |                   |                                                                       |
| id                         | Database ID                             | numeric           |     song, album, artist, playlist, label, podcast, podcast_episode    |
| song                       | Song Title                              | text              |                             album, artist                             |
| song_title                 | (*Alias of song)                        |                   |                                                                       |
| album                      | Album Title                             | text              |                              song, artist                             |
| album_title                | (*Alias of album)                       |                   |                                                                       |
| artist                     | Artist                                  | text              |                          song, album, artist                          |
| artist_title               | (*Alias of artist)                      |                   |                                                                       |
| podcast                    | Podcast                                 | text              |                            podcast_episode                            |
| podcast_title              | (*Alias of podcast)                     |                   |                                                                       |
| podcast_episode            | Podcast Episode                         | text              |                                podcast                                |
| podcast_episode_title      | (*Alias of podcast_episode)             |                   |                                                                       |
| album_artist               | Album Artist                            | text              |                              song, album                              |
| album_artist_title         | (*Alias of album_artist)                |                   |                                                                       |
| song_artist                | Song Artist                             | text              |                              song, album                              |
| song_artist_title          | (*Alias of song_artist)                 |                   |                                                                       |
| composer                   | Composer                                | text              |                                  song                                 |
| track                      | Track                                   | numeric           |                                  song                                 |
| year                       | Year                                    | numeric           |                              song, album                              |
| original_year              | Original Year                           | numeric           |                                 album                                 |
| summary                    | Summary                                 | text              |                                 artist                                |
| yearformed                 | Year Formed                             | numeric           |                                 artist                                |
| placeformed                | Place Formed                            | text              |                                 artist                                |
| release_type               | Release Type                            | text              |                                 album                                 |
| release_status             | Release Status                          | text              |                                 album                                 |
| barcode                    | Barcode                                 | text              |                                 album                                 |
| catalog_number             | Catalog Number                          | text              |                                 album                                 |
| version                    | Release Comment                         | text              |                                 album                                 |
| myrating                   | My Rating                               | numeric           |             song, album, artist, podcast, podcast_episode             |
| rating                     | Rating (Average)                        | numeric           |             song, album, artist, podcast, podcast_episode             |
| songrating                 | My Rating (Song)                        | numeric           |                             album, artist                             |
| albumrating                | My Rating (Album)                       | numeric           |                              song, artist                             |
| artistrating               | My Rating (Artist)                      | numeric           |                              song, album                              |
| podcastrating              | My Rating (Podcast)                     | numeric           |                        podcast, podcast_episode                       |
| podcast_episoderating      | My Rating (Podcast Episode)             | numeric           |                        podcast, podcast_episode                       |
| favorite                   | Favorites                               | text              |             song, album, artist, podcast, podcast_episode             |
| favorite_album             | Favorites (Album)                       | text              |                                  song                                 |
| favorite_artist            | Favorites (Artist)                      | text              |                                  song                                 |
| my_flagged_song            | My Favorite Songs                       | boolean           |                          song, album, artist                          |
| my_flagged_album           | My Favorite Albums                      | boolean           |                          song, album, artist                          |
| my_flagged_artist          | My Favorite Artists                     | boolean           |                          song, album, artist                          |
| my_flagged_podcast         | My Favorite Podcasts                    | boolean           |                        podcast, podcast_episode                       |
| my_flagged_podcast_episode | My Favorite Podcast Episodes            | boolean           |                        podcast, podcast_episode                       |
| weight_song                | Song popularity score                   | numeric           |                          song, album, artist                          |
| weight_album               | Album popularity score                  | numeric           |                          song, album, artist                          |
| weight_artist              | Artist popularity score                 | numeric           |                          song, album, artist                          |
| weight_podcast             | Podcast popularity score                | numeric           |                        podcast, podcast_episode                       |
| weight_podcast_episode     | Podcast Episode popularity score        | numeric           |                        podcast, podcast_episode                       |
| played_times               | # Played                                | numeric           |             song, album, artist, podcast, podcast_episode             |
| skipped_times              | # Skipped                               | numeric           |             song, album, artist, podcast, podcast_episode             |
| played_or_skipped_times    | # Played or Skipped                     | numeric           |             song, album, artist, podcast, podcast_episode             |
| myplayed_times             | # Played by Me                          | numeric           |             song, album, artist, podcast, podcast_episode             |
| myskipped_times            | # Skipped by Me                         | numeric           |             song, album, artist, podcast, podcast_episode             |
| myplayed_or_skipped_times  | # Played or Skipped by Me               | numeric           |             song, album, artist, podcast, podcast_episode             |
| play_skip_ratio            | Played/Skipped ratio                    | numeric           |                                  song                                 |
| last_play                  | My Last Play                            | days              |             song, album, artist, podcast, podcast_episode             |
| last_skip                  | My Last Skip                            | days              |             song, album, artist, podcast, podcast_episode             |
| last_play_or_skip          | My Last Play or Skip                    | days              |             song, album, artist, podcast, podcast_episode             |
| played                     | Played                                  | boolean           |             song, album, artist, podcast, podcast_episode             |
| myplayed                   | Played by Me                            | boolean           |             song, album, artist, podcast, podcast_episode             |
| myplayedalbum              | Played by Me (Album)                    | boolean           |                                  song                                 |
| myplayedartist             | Played by Me (Artist)                   | boolean           |                              song, album                              |
| album_count                | Album Count                             | numeric           |                             artist, genre                             |
| disk_count                 | Disk Count                              | numeric           |                                 album                                 |
| episode_count              | Episode Count                           | numeric           |                                podcast                                |
| song_count                 | Song Count                              | numeric           |                          album, artist, genre                         |
| artist_count               | Artist Count                            | numeric           |                                 genre                                 |
| video_count                | Video Count                             | numeric           |                                 genre                                 |
| time                       | Length (in minutes)                     | numeric           |             song, album, artist, podcast, podcast_episode             |
| genre                      | Genre                                   | text              |                          song, album, artist                          |
| tag                        | (*Alias of genre)                       |                   |                                                                       |
| song_genre                 | Song Genre                              | text              |                             album, artist                             |
| song_tag                   | (*Alias of song_genre)                  |                   |                                                                       |
| album_genre                | Album Genre                             | text              |                                  song                                 |
| album_tag                  | (*Alias of album_genre)                 |                   |                                                                       |
| artist_genre               | Artist Genre                            | text              |                                  song                                 |
| artist_tag                 | (*Alias of artist_genre)                |                   |                                                                       |
| no_genre                   | No Genre                                | is_true           |                          song, album, artist                          |
| no_tag                     | (*Alias of no_genre)                    |                   |                                                                       |
| genre_count_song           | Song Count (Genre)                      | numeric           |                          song, album, artist                          |
| genre_count_album          | Album Count (Genre)                     | numeric           |                          song, album, artist                          |
| genre_count_artist         | Artist Count (Genre)                    | numeric           |                          song, album, artist                          |
| other_user                 | Another User                            | user_numeric      |             song, album, artist, podcast, podcast_episode             |
| other_user_album           | Another User (Album)                    | user_numeric      |                                  song                                 |
| other_user_artist          | Another User (Artist)                   | user_numeric      |                                  song                                 |
| label                      | Label                                   | text              |                                  song                                 |
| license                    | Music License                           | boolean_numeric   |                                  song                                 |
| no_license                 | No Music License                        | is_true           |                                  song                                 |
| playlist                   | Playlist                                | boolean_subsearch |                          song, album, artist                          |
| smartplaylist              | Smart Playlist                          | boolean_subsearch |                              song, album                              |
| playlist_name              | Playlist Name                           | text              |                          song, album, artist                          |
| type                       | Playlist Type (0 = public, 1 = private) | boolean_numeric   |                                playlist                               |
| comment                    | Comment                                 | text              |                                  song                                 |
| lyrics                     | Lyrics                                  | text              |                                  song                                 |
| file                       | Filename                                | text              |          song, album, artist, video, podcast, podcast_episode         |
| state                      | File state (completed, pending skipped) | boolean_numeric   |                        podcast, podcast_episode                       |
| bitrate                    | Bitrate                                 | numeric           |                                  song                                 |
| waveform                   | Waveform                                | boolean           |                                  song                                 |
| added                      | Added                                   | date              |                 song, album, podcast, podcast_episode                 |
| updated                    | Updated                                 | date              |                 song, album, podcast, podcast_episode                 |
| days_added                 | Added (days ago)                        | days              |             song, album, artist, podcast, podcast_episode             |
| days_updated               | Updated (days ago)                      | days              |                     song, podcast, podcast_episode                    |
| pubdate                    | Publication Date                        | date              |                        podcast, podcast_episode                       |
| recent_played              | Recently Played                         | numeric_limit     |             song, album, artist, podcast, podcast_episode             |
| recent_added               | Recently Added                          | numeric_limit     |                              song, album                              |
| recent_updated             | Recently Updated                        | numeric_limit     |                                  song                                 |
| catalog                    | Catalog                                 | boolean_numeric   |                          song, album, artist                          |
| mbid                       | MusicBrainz ID                          | text              |                          song, album, artist                          |
| mbid_album                 | MusicBrainz ID (Album)                  | text              |                              song, artist                             |
| mbid_artist                | MusicBrainz ID (Artist)                 | text              |                              song, album                              |
| mbid_song                  | MusicBrainz ID (Song)                   | text              |                             album, artist                             |
| metadata                   | Metadata                                | metadata (mixed)  |                                  song                                 |
| has_image                  | Local Image                             | boolean           |                             album, artist                             |
| image_height               | Image Height                            | numeric           |                             album, artist                             |
| image_width                | Image Width                             | numeric           |                             album, artist                             |
| possible_duplicate         | Possible Duplicate                      | is_true           |                          song, album, artist                          |
| possible_duplicate_album   | Possible Duplicate Albums               | is_true           |                              song, artist                             |
| orphaned_album             | Orphaned Album                          | is_true           |                                  song                                 |
| duplicate_tracks           | Duplicate Album Tracks                  | is_true           |                              song, album                              |
| duplicate_mbid_group       | Duplicate MusicBrainz Release Group     | is_true           |                                 album                                 |
| username                   | Username                                | text              |                                  user                                 |
| category                   | Category                                | text              |                                 label                                 |

### Available operator values

Select your operator (integer only!) based on the type or your selected search

**NOTE** with the numeric_limit and is_true operators the operator is ignored, but still required

| rule_1_operator | text                              | numeric                     | user_numeric      | date   | boolean  | boolean_numeric, boolean_subsearch | days                |
|:---------------:|-----------------------------------|-----------------------------|-------------------|--------|----------|------------------------------------|---------------------|
|        0        | contains                          | is greater than or equal to | has loved         | before | is true  | is                                 | before (x) days ago |
|        1        | does not contain                  | is less than or equal to    | has rated 5 stars | after  | is false | is not                             | after (x) days ago  |
|        2        | starts with                       | equals                      | has rated 4 stars |        |          |                                    |                     |
|        3        | ends with                         | does not equal              | has rated 3 stars |        |          |                                    |                     |
|        4        | is                                | is greater than             | has rated 2 stars |        |          |                                    |                     |
|        5        | is not                            | is less than                | has rated 1 star  |        |          |                                    |                     |
|        6        | sounds like                       |                             | has not rated     |        |          |                                    |                     |
|        7        | does not sound like               |                             |                   |        |          |                                    |                     |
|        8        | matches regular expression        |                             |                   |        |          |                                    |                     |
|        9        | does not match regular expression |                             |                   |        |          |                                    |                     |

Send the correct input based on the type of search.

| rule_1_input |
|--------------|
| text         |
| integer      |
| boolean      |

**NOTE** To search metadata you need to add a 4th rule "rule_*_subtype"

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
|       10        | is greater than or equal to       |
|       11        | is less than or equal to          |
|       12        | is                                |
|       13        | is not                            |
|       14        | is greater than                   |
|       15        | is less than                      |

To search a mixed type like metadata you must search using 4 rules.

* Search rule 1 for band containing 'Prodigy', Search Rule 2 for bbm > 120
  * rule name (e.g. rule_1['metadata'], rule_2['metadata'])
  * rule operator (e.g. rule_1_operator[0], rule_2_operator[12])
  * rule input (e.g. rule_1_input['Prodigy'], rule_2_input['120'])
  * rule subtype (e.g. rule_1_subtype['4'], rule_2_subtype['9'])

### Example URLs

Here are some example calls that might help you get an idea of the URL required to create an advanced search.

Artist `https://music.com.au/server/xml.server.php?action=advanced_search&auth=eeb9f1b6056246a7d563f479f518bb34&operator=or&type=artist&offset=0&limit=4&random=0&rule_1=favorite&rule_1_operator=0&rule_1_input=%25&rule_2=artist&rule_2_operator=2&rule_2_input=Car`

Album `https://music.com.au/server/xml.server.php?action=advanced_search&auth=eeb9f1b6056246a7d563f479f518bb34&operator=or&type=album&offset=0&limit=4&random=0&rule_1=favorite&rule_1_operator=0&rule_1_input=%25&rule_2=artist&rule_2_operator=0&rule_2_input=Men`

Song `https://music.com.au/server/xml.server.php?action=advanced_search&auth=eeb9f1b6056246a7d563f479f518bb34&operator=or&type=song&offset=0&limit=4&random=0&rule_1=favorite&rule_1_operator=0&rule_1_input=%25&rule_2=title&rule_2_operator=2&rule_2_input=Dance`
