---
title: "JSON Methods"
metaTitle: "JSON Methods"
description: "API documentation"
---

## API4 JSON Methods

Lets go through come calls and examples that you can do for each JSON method.

Remember that Binary data methods will not return JSON; just the file/data you have requested.

## Non-Data Methods

### handshake

This is the function that handles verifying a new handshake Takes a timestamp, auth key, and username.

| Input       | Type    | Description                                                                                     | Optional |
|-------------|---------|-------------------------------------------------------------------------------------------------|---------:|
| 'auth'      | string  | $passphrase (Timestamp . Password SHA hash) OR (API Key)                                        |       NO |
| 'user'      | string  | $username (Required if login/password authentication)                                           |      YES |
| 'timestamp' | integer | UNIXTIME() (Timestamp used in seed of password hash. Required if login/password authentication) |      YES |
| 'version'   | string  | $version (API Version that the application understands)                                         |      YES |

* return object

```JSON
"auth": "",
"api": "",
"session_expire": "",
"update": "",
"add": "",
"clean": "",
"songs": 0,
"albums": 0,
"artists": 0,
"playlists": 0,
"videos": 0,
"catalogs": 0,
"users": 0,
"tags": 0,
"podcasts": 0,
"podcast_episodes": 0,
"shares": 0,
"licenses": 0,
"live_streams": 0,
"labels": 0
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/handshake.json)

### ping

This can be called without being authenticated, it is useful for determining if what the status of the server is, and what version it is running/compatible with

| Input     | Type   | Description                                                                | Optional |
|-----------|--------|----------------------------------------------------------------------------|---------:|
| 'auth'    | string | (Session ID) returns version information and extends the session if passed |      YES |
| 'version' | string | $version (API Version that the application understands)                    |      YES |

* return object

Without a valid `auth` only `server`, `version` and `compatible` are returned. With a valid session `session_expire` is added first and `api`, `update`, `add`, `clean` plus the same server counts as `handshake` follow.

```JSON
"server": "",
"version": "",
"compatible": ""
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/ping.json)

### goodbye

Destroy a session using the auth parameter.

| Input  | Type   | Description                                    | Optional |
|--------|--------|------------------------------------------------|---------:|
| 'auth' | string | (Session ID) destroys the session if it exists |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/goodbye.json)

### url_to_song

This takes a url and returns the song object in question

| Input | Type   | Description                                                    | Optional |
|-------|--------|----------------------------------------------------------------|---------:|
| 'url' | string | Full Ampache URL from server, translates back into a song JSON |       NO |

* return array

```JSON
[{"id": "", "title": "", "name": "", "artist": {"id": "", "name": ""}, "album": {"id": "", "name": ""}, "albumartist": {"id": "", "name": ""}, "disk": 0, "track": 0, "filename": "", "tag": [], "playlisttrack": 0, "time": 0, "year": 0, "bitrate": 0, ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/url_to_song.json)

## Data Methods

### advanced_search

#### Changes to text searches

* 'is not' has been added shifting values down the list.
  0=contains, 1=does not contain, 2=starts with, 3=ends with
  4=is, 5=is not, 6=sounds like, 7=does not sound like
* rule_1['name'] is depreciated. Instead of rule_1['name'] use rule_1['title'] (I have put a temp workaround into the search rules to alleviate this change for any existing apps)
* Metadata Search is combined with text and numeric. Meaning that changes to text lists push the numeric fields down.

#### Using advanced_search

Perform an advanced search given passed rules. This works in a similar way to the web/UI search pages.
You can pass multiple rules as well as joins to create in depth search results

Rules must be sent in groups of 3 using an int (starting from 1) to designate which rules are combined.
Use operator ('and'|'or') to choose whether to join or separate each rule when searching.

Refer to the [Advanced Search](/api/api-4/api-advanced-search) page for details about creating searches.

* INPUTS
  * operator = (string) `and`|`or` (whether to match one rule or all; default `and`)
  * rule_1 = (string) rule name; send `rule_N`, `rule_N_operator` and `rule_N_input` as separate parameters for each rule (N = 1, 2, 3...)
  * rule_1_operator = (integer) operator code; the codes depend on the rule type
  * rule_1_input = (string) the value you are searching for
  * type = (string) `song`, `album`, `artist`, `song_artist`, `album_artist`, `playlist`, `user`, `video` (default `song`)
  * random = (integer) `0`, `1` (random order of results; default to 0)
  * offset = (integer)
  * limit = (integer)

* return array|object

The shape depends on `type`: `song` (default) returns songs, `album` albums, `artist` artists (JSON also uses artists for `song_artist` and `album_artist`; XML renders those as songs), `playlist` playlists, `video` videos and `user` the users object (`{"user": [...]}`). Any other type, including `label`, is rendered as songs. No match returns an empty list; this method does not report errors for bad rules.

```JSON
[{"id": "", "title": "", "name": "", ...}]
```

SONG

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/advanced_search%20\(song\).json)

ARTIST

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/advanced_search%20\(artist\).json)

ALBUM

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/advanced_search%20\(album\).json)

### albums

This returns albums based on the provided search filters

| Input     | Type       | Description                                                                                                          | Optional |
|-----------|------------|----------------------------------------------------------------------------------------------------------------------|---------:|
| 'filter'  | string     | Value is Alpha Match for returned results, may be more than one letter/number                                        |      YES |
| 'exact'   | boolean    | if true filter is exact rather then fuzzy                                                                            |      YES |
| 'add'     | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'add' date newer than the specified date                      |      YES |
| 'update'  | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'update' time newer than the specified date                   |      YES |
| 'offset'  | integer    | Return results starting from this index position                                                                     |      YES |
| 'limit'   | integer    | Maximum number of results to return                                                                                  |      YES |
| 'include' | string     | `songs` (include child objects in the response)                                                                      |      YES |
| 'cond'    | string     | Apply additional filters to the browse using `;` separated comma string pairs (e.g. 'filter1,value1;filter2,value2') |      YES |
| 'sort'    | string     | Sort name or comma-separated key pair. Order default 'ASC' (e.g. 'name,ASC' and 'name' are the same)                 |      YES |

* return array

```JSON
[{"id": "", "name": "", "artist": {"id": "", "name": ""}, "time": 0, "year": 0, "tracks": 0, "songcount": 0, "type": "", "tag": [], "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "mbid": "", ...}]
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/albums.json)

### album

This returns a single album based on the UID provided

| Input     | Type    | Description                                     | Optional |
|-----------|---------|-------------------------------------------------|---------:|
| 'filter'  | integer | UID of Album, returns album JSON                |       NO |
| 'include' | string  | `songs` (include child objects in the response) |      YES |

* return array

```JSON
[{"id": "", "name": "", "artist": {"id": "", "name": ""}, "time": 0, "year": 0, "tracks": 0, "songcount": 0, "type": "", "tag": [], "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "mbid": "", ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/album.json)

### album_songs

This returns the songs of a specified album

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of Album, returns song JSON                  |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

```JSON
[{"id": "", "title": "", "name": "", "artist": {"id": "", "name": ""}, "album": {"id": "", "name": ""}, "albumartist": {"id": "", "name": ""}, "disk": 0, "track": 0, "filename": "", "tag": [], "playlisttrack": 0, "time": 0, "year": 0, "bitrate": 0, ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/album_songs.json)

### artists

This takes a collection of inputs and returns artist objects.

| Input     | Type       | Description                                                                                        | Optional |
|-----------|------------|----------------------------------------------------------------------------------------------------|---------:|
| 'filter'  | string     | Value is Alpha Match for returned results, may be more than one letter/number                      |      YES |
| 'exact'   | boolean    | if true filter is exact rather then fuzzy                                                          |      YES |
| 'add'     | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'add' date newer than the specified date    |      YES |
| 'update'  | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'update' time newer than the specified date |      YES |
| 'offset'  | integer    | Return results starting from this index position                                                   |      YES |
| 'limit'   | integer    | Maximum number of results to return                                                                |      YES |
| 'include' | string     | `albums`, `songs` (include child objects in the response)                                          |      YES |

* return array

```JSON
[{"id": "", "name": "", "albums": 0, "albumcount": 0, "songs": 0, "songcount": 0, "tag": [], "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "mbid": "", "summary": "", ...}]
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/artists.json)

### artist

This returns a single artist based on the UID of said artist

| Input     | Type    | Description                                               | Optional |
|-----------|---------|-----------------------------------------------------------|---------:|
| 'filter'  | integer | UID of Artist, returns artist JSON                        |       NO |
| 'include' | string  | `albums`, `songs` (include child objects in the response) |      YES |

* return array

```JSON
[{"id": "", "name": "", "albums": 0, "albumcount": 0, "songs": 0, "songcount": 0, "tag": [], "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "mbid": "", "summary": "", ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/artist.json)

### artist_albums

This returns the albums of an artist

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of Artist, returns Album JSON                |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

```JSON
[{"id": "", "name": "", "artist": {"id": "", "name": ""}, "time": 0, "year": 0, "tracks": 0, "songcount": 0, "type": "", "tag": [], "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "mbid": "", ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/artist_albums.json)

### artist_songs

This returns the songs of the specified artist

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of Artist, returns Song JSON                 |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

```JSON
[{"id": "", "title": "", "name": "", "artist": {"id": "", "name": ""}, "album": {"id": "", "name": ""}, "albumartist": {"id": "", "name": ""}, "disk": 0, "track": 0, "filename": "", "tag": [], "playlisttrack": 0, "time": 0, "year": 0, "bitrate": 0, ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/artist_songs.json)

### catalogs

* **NEW** in 4.2.0

This searches the catalogs and returns... catalogs

| Input    | Type    | Description                                                                             | Optional |
|----------|---------|-----------------------------------------------------------------------------------------|---------:|
| 'filter' | string  | `music`, `clip`, `tvshow`, `movie`, `personal_video`, `video`, `podcast` (Catalog type) |      YES |
| 'offset' | integer | Return results starting from this index position                                        |      YES |
| 'limit'  | integer | Maximum number of results to return                                                     |      YES |

* return array

```JSON
[{"id": "", "name": "", "type": "", "gather_types": "", "enabled": 0, "last_add": "", "last_clean": "", "last_update": "", "path": "", "rename_pattern": "", "sort_pattern": ""}]
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/catalogs.json)

### catalog

* **NEW** in 4.2.0

Return catalog by UID

| Input    | Type    | Description    | Optional |
|----------|---------|----------------|---------:|
| 'filter' | integer | UID of Catalog |       NO |

* return array

```JSON
[{"id": "", "name": "", "type": "", "gather_types": "", "enabled": 0, "last_add": "", "last_clean": "", "last_update": "", "path": "", "rename_pattern": "", "sort_pattern": ""}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/catalog.json)

### catalog_action

Kick off a catalog update or clean for the selected catalog

| Input     | Type    | Description                                                       | Optional |
|-----------|---------|-------------------------------------------------------------------|---------:|
| 'task'    | string  | `add_to_catalog`, `clean_catalog`, `verify_catalog`, `gather_art` |       NO |
| 'catalog' | integer | $catalog_id                                                       |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example: clean_catalog](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/catalog_action%20\(clean_catalog\).json)

[Example: add_to_catalog](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/catalog_action%20\(add_to_catalog\).json)

[Example: error](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/catalog_action%20\(error\).json)

### catalog_file

* **NEW** in 4.2.0

Perform actions on local catalog files.
Single file versions of catalog add, clean, verify and remove (delete)
Make sure you remember to urlencode those file names!

| Input     | Type    | Description                        | Optional |
|-----------|---------|------------------------------------|---------:|
| 'file'    | string  | FULL path to local file            |       NO |
| 'task'    | string  | `add`, `clean`, `verify`, `remove` |       NO |
| 'catalog' | integer | $catalog_id                        |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/catalog_file.json)

### flag

This flags a library item as a favorite

* Setting flag to true (1) will set the flag
* Setting flag to false (0) will remove the flag

| Input  | Type    | Description                                                                  | Optional |
|--------|---------|------------------------------------------------------------------------------|---------:|
| 'type' | string  | `song`, `album`, `artist`, `playlist`, `podcast`, `podcast_episode`, `video` |       NO |
| 'id'   | integer | $object_id                                                                   |       NO |
| 'flag' | boolean | `0`, `1`                                                                     |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/flag.json)

### followers

This gets a user's followers

| Input      | Type   | Description                                        | Optional |
|------------|--------|----------------------------------------------------|---------:|
| 'username' | string | Username of the user for who to get followers list |       NO |

* return object

```JSON
{"user": [{"id": "", "username": ""}]}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/followers.json)

### following

This get the user list followed by a user

| Input      | Type   | Description                                         | Optional |
|------------|--------|-----------------------------------------------------|---------:|
| 'username' | string | (Username of the user for who to get following list |       NO |

* return object

```JSON
{"user": [{"id": "", "username": ""}]}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/following.json)

### friends_timeline

This get current user friends timeline

| Input   | Type    | Description                         | Optional |
|---------|---------|-------------------------------------|---------:|
| 'limit' | integer | Maximum number of results to return |      YES |
| 'since' | integer | UNIXTIME()                          |      YES |

* return object

```JSON
{"timeline": [{"id": "", "date": 0, "object_type": "", "object_id": "", "action": "", "user": [{"id": "", "username": ""}]}]}
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/friends_timeline.json)

### get_indexes

This takes a collection of inputs and returns ID + name for the object type

| Input         | Type       | Description                                                                                           | Optional |
|---------------|------------|-------------------------------------------------------------------------------------------------------|---------:|
| 'type'        | string     | `song`, `album`, `artist`, `album_artist`, `playlist`, `podcast`, `podcast_episode`, `share`, `video` |       NO |
| 'filter'      | string     | Value is Alpha Match for returned results, may be more than one letter/number                         |      YES |
| 'exact'       | boolean    | if true filter is exact rather then fuzzy                                                             |      YES |
| 'add'         | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'add' date newer than the specified date       |      YES |
| 'update'      | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'update' time newer than the specified date    |      YES |
| 'offset'      | integer    | Return results starting from this index position                                                      |      YES |
| 'limit'       | integer    | Maximum number of results to return                                                                   |      YES |
| 'include'     | integer    | `0`, `1` (if true include songs if available for that object)                                         |      YES |
| 'hide_search' | integer    | `0`, `1` (if true do not include searches/smartlists in the result)                                   |      YES |

* return array|object

An array of the full objects for the requested `type` (the same fields as the matching list method). `include` adds the child songs (and albums for artists) when the type has them. `podcast_episode` returns the bare episode list.

```JSON
[{"id": "", "name": "", ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

SONGS

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/get_indexes%20\(song\).json)

ARTIST

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/get_indexes%20\(artist\).json)

ALBUM

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/get_indexes%20\(album\).json)

PLAYLIST

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/get_indexes%20\(playlist\).json)

### get_similar

* **NEW** in 4.2.0

Return similar artist id's or similar song ids compared to the input filter

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'type'   | string  | `song`, `artist`                                 |       NO |
| 'filter' | integer | artist id or song id                             |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

Full `artist` or `song` objects (the same fields as `artists`/`songs`) for the similar items found; an empty array when there are none.

```JSON
[{"id": "", "name": "", ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

### last_shouts

This get the latest posted shouts

| Input      | Type    | Description                                       | Optional |
|------------|---------|---------------------------------------------------|---------:|
| 'username' | string  | Username of the user for who to get latest shouts |       NO |
| 'limit'    | integer | Maximum number of results to return               |      YES |

* return array

```JSON
[{"id": "", "date": 0, "text": "", "user": {"id": "", "username": ""}}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/last_shouts.json)

### licenses

* **NEW** in 4.2.0

This returns the licenses based on the specified filter

| Input    | Type    | Description                                                                   | Optional |
|----------|---------|-------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for returned results, may be more than one letter/number |      YES |
| 'exact'  | boolean | if true filter is exact rather then fuzzy                                     |      YES |
| 'offset' | integer | Return results starting from this index position                              |      YES |
| 'limit'  | integer | Maximum number of results to return                                           |      YES |

* return array

```JSON
[{"id": "", "name": "", "description": "", "external_link": ""}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/licenses.json)

### license

* **NEW** in 4.2.0

This returns a single license based on UID

| Input    | Type    | Description                          | Optional |
|----------|---------|--------------------------------------|---------:|
| 'filter' | integer | UID of license, returns license JSON |       NO |

* return array

```JSON
[{"id": "", "name": "", "description": "", "external_link": ""}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/license.json)

### license_songs

* **NEW** in 4.2.0

This returns a list of songs based on the filter ID

| Input    | Type    | Description                       | Optional |
|----------|---------|-----------------------------------|---------:|
| 'filter' | integer | UID of license, returns song JSON |       NO |

* return array

```JSON
[{"id": "", "title": "", "name": "", "artist": {"id": "", "name": ""}, "album": {"id": "", "name": ""}, "albumartist": {"id": "", "name": ""}, "disk": 0, "track": 0, "filename": "", "tag": [], "playlisttrack": 0, "time": 0, "year": 0, "bitrate": 0, ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/license_songs.json)

### playlists

This returns playlists based on the specified filter

| Input         | Type       | Description                                                                                                          | Optional |
|---------------|------------|----------------------------------------------------------------------------------------------------------------------|---------:|
| 'filter'      | string     | Value is Alpha Match for returned results, may be more than one letter/number                                        |      YES |
| 'exact'       | boolean    | if true filter is exact rather then fuzzy                                                                            |      YES |
| 'add'         | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'add' date newer than the specified date                      |      YES |
| 'update'      | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'update' time newer than the specified date                   |      YES |
| 'cond'        | string     | Apply additional filters to the browse using `;` separated comma string pairs (e.g. 'filter1,value1;filter2,value2') |      YES |
| 'sort'        | string     | Sort name or comma-separated key pair. Order default 'ASC' (e.g. 'name,ASC' and 'name' are the same)                 |      YES |
| 'offset'      | integer    | Return results starting from this index position                                                                     |      YES |
| 'limit'       | integer    | Maximum number of results to return                                                                                  |      YES |
| 'hide_search' | integer    | `0`, `1` (if true do not include searches/smartlists in the result)                                                  |      YES |
| 'show_dupes'  | integer    | `0`, `1` (if true ignore 'api_hide_dupe_searches' setting)                                                           |      YES |

* return array

```JSON
[{"id": "", "name": "", "owner": "", "items": 0, "type": "", "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0}]
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/playlists.json)

### playlist

This returns a single playlist

| Input    | Type   | Description                            | Optional |
|----------|--------|----------------------------------------|---------:|
| 'filter' | string | UID of playlist, returns playlist JSON |       NO |

* return array

```JSON
[{"id": "", "name": "", "owner": "", "items": 0, "type": "", "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/playlist.json)

### playlist_songs

This returns the songs for a playlist

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | string  | UID of Playlist, returns song JSON               |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

```JSON
[{"id": "", "title": "", "name": "", "artist": {"id": "", "name": ""}, "album": {"id": "", "name": ""}, "albumartist": {"id": "", "name": ""}, "disk": 0, "track": 0, "filename": "", "tag": [], "playlisttrack": 0, "time": 0, "year": 0, "bitrate": 0, ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/playlist_songs.json)

### playlist_create

This create a new playlist and return it

| Input  | Type   | Description                                                                 | Optional |
|--------|--------|-----------------------------------------------------------------------------|---------:|
| 'name' | string | Playlist name                                                               |       NO |
| 'type' | string | `public`, `private` (Playlist type; any other value is treated as `public`) |       NO |

* return array

```JSON
[{"id": "", "name": "", "owner": "", "items": 0, "type": "", "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/playlist_create.json)

### playlist_edit

This modifies name and type of a playlist
Previously name and type were mandatory while filter wasn't. this has been reversed.

| Input    | Type    | Description                                                             | Optional |
|----------|---------|-------------------------------------------------------------------------|---------:|
| 'filter' | string  | UID of Playlist                                                         |       NO |
| 'name'   | string  | Playlist name                                                           |      YES |
| 'type'   | string  | `public`, `private` (Playlist type)                                     |      YES |
| 'items'  | string  | comma-separated song_id's (replace existing items with a new object_id) |      YES |
| 'tracks' | string  | comma-separated playlisttrack numbers matched to items in order         |      YES |
| 'sort'   | integer | `0`, `1` (sort the playlist by 'Artist, Album, Song')                   |      YES |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/playlist_edit.json)

### playlist_delete

This deletes a playlist

| Input    | Type   | Description     | Optional |
|----------|--------|-----------------|---------:|
| 'filter' | string | UID of Playlist |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/playlist_delete.json)

### playlist_add_song

This adds a song to a playlist. setting check=1 will not add duplicates to the playlist

| Input    | Type    | Description                                                   | Optional |
|----------|---------|---------------------------------------------------------------|---------:|
| 'filter' | integer | UID of Playlist                                               |       NO |
| 'song'   | integer | UID of song to add to playlist                                |       NO |
| 'check'  | boolean | `0`, `1` Whether to check and ignore duplicates (default = 0) |      YES |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/playlist_add_song.json)

### playlist_remove_song

This remove a song from a playlist.
Previous versions required 'track' instead of 'song'.

| Input    | Type    | Description                                                             | Optional |
|----------|---------|-------------------------------------------------------------------------|---------:|
| 'filter' | string  | UID of Playlist                                                         |       NO |
| 'song'   | integer | UID of song to remove from playlist                                     |      YES |
| 'track'  | integer | Track number to remove from playlist                                    |      YES |
| 'clear'  | integer | `0`, `1` (if true clear the whole playlist; ignores `song` and `track`) |      YES |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/playlist_remove_song.json)

### playlist_generate

Get a list of song JSON, indexes or id's based on some simple search criteria
'recent' will search for tracks played after `stats_threshold` days
'forgotten' will search for tracks played before `stats_threshold` days
'unplayed' added in 400002 for searching unplayed tracks

| Input    | Type    | Description                                                      | Optional |
|----------|---------|------------------------------------------------------------------|---------:|
| 'mode'   | string  | `recent`, `forgotten`, `unplayed`, `random` (default = 'random') |      YES |
| 'filter' | string  | string LIKE matched to song title                                |      YES |
| 'album'  | integer | $album_id                                                        |      YES |
| 'artist' | integer | $artist_id                                                       |      YES |
| 'flag'   | integer | `0`, `1` (get flagged songs only. default = 0)                   |      YES |
| 'format' | string  | `song`, `index`, `id` (default = 'song')                         |      YES |
| 'offset' | integer | Return results starting from this index position                 |      YES |
| 'limit'  | integer | Maximum number of results to return                              |      YES |

* return array

`format=song` (default) returns the song objects, `format=index` the same song objects and `format=id` a bare array of song IDs.

```JSON
[{"id": "", "title": "", "name": "", ...}]|[1, 2, 3]
```

SONG

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/playlist_generate%20\(song\).json)

INDEX

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/playlist_generate%20\(index\).json)

ID

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/playlist_generate%20\(id\).json)

### podcasts

* **NEW** in 4.2.0

Get information about podcasts

| Input     | Type       | Description                                                                                        | Optional |
|-----------|------------|----------------------------------------------------------------------------------------------------|---------:|
| 'filter'  | string     | Value is Alpha Match for returned results, may be more than one letter/number                      |      YES |
| 'exact'   | boolean    | if true filter is exact rather then fuzzy                                                          |      YES |
| 'add'     | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'add' date newer than the specified date    |      YES |
| 'update'  | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'update' time newer than the specified date |      YES |
| 'offset'  | integer    | Return results starting from this index position                                                   |      YES |
| 'limit'   | integer    | Maximum number of results to return                                                                |      YES |
| 'include' | string     | `episodes` (include podcast_episodes in the response)                                              |      YES |

* return array

```JSON
[{"id": "", "name": "", "description": "", "language": "", "copyright": "", "feed_url": "", "generator": "", "website": "", "build_date": "", "sync_date": "", "public_url": "", "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "podcast_episode": []}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/podcasts.json)

### podcast

* **NEW** in 4.2.0

Get the podcast from it's id.

| Input     | Type   | Description                                           | Optional |
|-----------|--------|-------------------------------------------------------|---------:|
| 'filter'  | string | UID of podcast, returns podcast JSON                  |       NO |
| 'include' | string | `episodes` (include podcast_episodes in the response) |      YES |

* return array

```JSON
[{"id": "", "name": "", "description": "", "language": "", "copyright": "", "feed_url": "", "generator": "", "website": "", "build_date": "", "sync_date": "", "public_url": "", "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "podcast_episode": []}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/podcast.json)

### podcast_create

* **NEW** in 4.2.0

Create a podcast that can be used by anyone to stream media.
Takes the url and catalog parameters.

| Input     | Type    | Description                        | Optional |
|-----------|---------|------------------------------------|---------:|
| 'url'     | string  | rss url for podcast                |       NO |
| 'catalog' | integer | $catalog_id of the podcast catalog |       NO |

* return array

```JSON
[{"id": "", "name": "", "description": "", "language": "", "copyright": "", "feed_url": "", "generator": "", "website": "", "build_date": "", "sync_date": "", "public_url": "", "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "podcast_episode": []}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/podcast_create.json)

### podcast_edit

* **NEW** in 4.2.0

Update the description and/or expiration date for an existing podcast.
Takes the podcast id to update with optional description and expires parameters.

| Input         | Type   | Description        | Optional |
|---------------|--------|--------------------|---------:|
| 'filter'      | string | UID of podcast     |       NO |
| 'feed'        | string | feed rss xml url   |      YES |
| 'title'       | string | title string       |      YES |
| 'website'     | string | source website url |      YES |
| 'description' | string |                    |      YES |
| 'generator'   | string |                    |      YES |
| 'copyright'   | string |                    |      YES |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/podcast_edit.json)

### podcast_delete

* **NEW** in 4.2.0

Delete an existing podcast.

| Input    | Type   | Description              | Optional |
|----------|--------|--------------------------|---------:|
| 'filter' | string | UID of podcast to delete |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/podcast_delete.json)

### podcast_episodes

* **NEW** in 4.2.0

This returns the episodes for a podcast

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | string  | UID of podcast                                   |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

```JSON
[{"id": "", "name": "", "description": "", "category": "", "author": "", "author_full": "", "website": "", "pubdate": "", "state": "", "filelength": "", "filesize": "", "mime": "", "filename": "", "public_url": "", "url": "", "catalog": "", "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "played": ""}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/podcast_episodes.json)

### podcast_episode

* **NEW** in 4.2.0

Get the podcast_episode from it's id.

| Input    | Type   | Description               | Optional |
|----------|--------|---------------------------|---------:|
| 'filter' | string | podcast_episode ID number |       NO |

* return object

```JSON
{"podcast_episode": [{"id": "", "name": "", "description": "", "category": "", "author": "", ...}]}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/podcast_episode.json)

### podcast_episode_delete

* **NEW** in 4.2.0

Delete an existing podcast_episode.

| Input    | Type   | Description                      | Optional |
|----------|--------|----------------------------------|---------:|
| 'filter' | string | UID of podcast_episode to delete |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

### rate

This rates a library item

| Input    | Type    | Description                                                                  | Optional |
|----------|---------|------------------------------------------------------------------------------|---------:|
| 'type'   | string  | `song`, `album`, `artist`, `playlist`, `podcast`, `podcast_episode`, `video` |       NO |
| 'id'     | integer | library item id                                                              |       NO |
| 'rating' | integer | rating between 0-5                                                           |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/rate.json)

### record_play

Take a song_id and update the object_count and user_activity table with a play. This allows other sources to record play history to ampache

**NOTE** Ampache 4.3.0

* 'user' has been made optional
* 'user' can be the user id (e.g 20) **or** the username (e.g generic_user)
* 'date' has also been added as an optional parameter

| Input    | Type           | Description           | Optional |
|----------|----------------|-----------------------|---------:|
| 'id'     | integer        | $object_id            |       NO |
| 'user'   | integer/string | $user_id OR $username |      YES |
| 'client' | string         | $agent                |      YES |
| 'date'   | integer        | UNIXTIME()            |      YES |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/record_play.json)

### scrobble

Search for a song using text info and then record a play if found. This allows other sources to record play history to ampache

| Input        | Type    | Description                                   | Optional |
|--------------|---------|-----------------------------------------------|---------:|
| 'song'       | string  | $song_name                                    |       NO |
| 'artist'     | string  | $artist_name                                  |       NO |
| 'album'      | string  | $album_name                                   |       NO |
| 'songmbid'   | string  | $song_mbid (`song_mbid` is also accepted)     |      YES |
| 'artistmbid' | string  | $artist_mbid (`artist_mbid` is also accepted) |      YES |
| 'albummbid'  | string  | $album_mbid (`album_mbid` is also accepted)   |      YES |
| 'date'       | integer | UNIXTIME()                                    |      YES |
| 'client'     | string  | $agent                                        |      YES |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/scrobble.json)

### search

Alias of [advanced_search](#advanced_search): the `search` action runs the `advanced_search` handler, so it takes the same parameters and returns the same results.

* return array|object

The shape depends on `type`: `song` (default) returns songs, `album` albums, `artist` artists (JSON also uses artists for `song_artist` and `album_artist`; XML renders those as songs), `playlist` playlists, `video` videos and `user` the users object (`{"user": [...]}`). Any other type, including `label`, is rendered as songs. No match returns an empty list; this method does not report errors for bad rules.

```JSON
[{"id": "", "title": "", "name": "", ...}]
```

### search_songs

This searches the songs and returns... songs

| Input    | Type    | Description                                                                                | Optional |
|----------|---------|--------------------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for Song Title, Artist Name, Album Name, Genre Name returns song JSON |       NO |
| 'offset' | integer | Return results starting from this index position                                           |      YES |
| 'limit'  | integer | Maximum number of results to return                                                        |      YES |

* return array

```JSON
[{"id": "", "title": "", "name": "", "artist": {"id": "", "name": ""}, "album": {"id": "", "name": ""}, "albumartist": {"id": "", "name": ""}, "disk": 0, "track": 0, "filename": "", "tag": [], "playlisttrack": 0, "time": 0, "year": 0, "bitrate": 0, ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/search_songs.json)

### shares

* **NEW** in 4.2.0

This searches the shares and returns... shares

| Input    | Type       | Description                                                                                        | Optional |
|----------|------------|----------------------------------------------------------------------------------------------------|---------:|
| 'filter' | string     | Value is Alpha Match for Share Title                                                               |      YES |
| 'exact'  | integer    | `0`, `1` boolean to match the exact filter string                                                  |      YES |
| 'add'    | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'add' date newer than the specified date    |      YES |
| 'update' | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'update' time newer than the specified date |      YES |
| 'offset' | integer    | Return results starting from this index position                                                   |      YES |
| 'limit'  | integer    | Maximum number of results to return                                                                |      YES |

* return array

```JSON
[{"id": "", "name": "", "owner": "", "allow_stream": 0, "allow_download": 0, "creation_date": 0, "lastvisit_date": 0, "object_type": "", "object_id": "", "expire_days": 0, "max_counter": 0, "counter": 0, "secret": "", "public_url": "", "description": ""}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/shares.json)

### share

* (MINIMUM_API_VERSION=420000)

Return shares by UID

| Input    | Type    | Description                      | Optional |
|----------|---------|----------------------------------|---------:|
| 'filter' | integer | UID of Share, returns share JSON |       NO |

* return array

```JSON
[{"id": "", "name": "", "owner": "", "allow_stream": 0, "allow_download": 0, "creation_date": 0, "lastvisit_date": 0, "object_type": "", "object_id": "", "expire_days": 0, "max_counter": 0, "counter": 0, "secret": "", "public_url": "", "description": ""}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/share.json)

### share_create

* (MINIMUM_API_VERSION=420000

Create a public url that can be used by anyone to stream media.
Takes the file id with optional description and expires parameters.

| Input         | Type    | Description                                   | Optional |
|---------------|---------|-----------------------------------------------|---------:|
| 'filter'      | string  | UID of object you are sharing                 |       NO |
| 'type'        | string  | `song`, `album`, `artist`                     |       NO |
| 'description' | string  | description (will be filled for you if empty) |      YES |
| 'expires'     | integer | days to keep active                           |      YES |

* return array

```JSON
[{"id": "", "name": "", "owner": "", "allow_stream": 0, "allow_download": 0, "creation_date": 0, "lastvisit_date": 0, "object_type": "", "object_id": "", "expire_days": 0, "max_counter": 0, "counter": 0, "secret": "", "public_url": "", "description": ""}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/share_create.json)

### share_edit

* (MINIMUM_API_VERSION=420000

Update the description and/or expiration date for an existing share.
Takes the share id to update with optional description and expires parameters.

| Input         | Type    | Description                        | Optional |
|---------------|---------|------------------------------------|---------:|
| 'filter'      | string  | UID of Share                       |       NO |
| 'stream'      | boolean | `0`, `1`                           |      YES |
| 'download'    | boolean | `0`, `1`                           |      YES |
| 'expires'     | integer | number of whole days before expiry |      YES |
| 'description' | string  | update description                 |      YES |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/share_edit.json)

### share_delete

* (MINIMUM_API_VERSION=420000

Delete an existing share.

| Input    | Type    | Description            | Optional |
|----------|---------|------------------------|---------:|
| 'filter' | integer | UID of Share to delete |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/share_delete.json)

### songs

Returns songs based on the specified filter

| Input    | Type       | Description                                                                                        | Optional |
|----------|------------|----------------------------------------------------------------------------------------------------|---------:|
| 'filter' | string     | Value is Alpha Match for returned results, may be more than one letter/number                      |      YES |
| 'add'    | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'add' date newer than the specified date    |      YES |
| 'update' | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'update' time newer than the specified date |      YES |
| 'exact'  | boolean    | if true filter is exact rather then fuzzy                                                          |      YES |
| 'offset' | integer    | Return results starting from this index position                                                   |      YES |
| 'limit'  | integer    | Maximum number of results to return                                                                |      YES |

* return array

```JSON
[{"id": "", "title": "", "name": "", "artist": {"id": "", "name": ""}, "album": {"id": "", "name": ""}, "albumartist": {"id": "", "name": ""}, "disk": 0, "track": 0, "filename": "", "tag": [], "playlisttrack": 0, "time": 0, "year": 0, "bitrate": 0, ...}]
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/songs.json)

### song

returns a single song

| Input    | Type    | Description                    | Optional |
|----------|---------|--------------------------------|---------:|
| 'filter' | integer | UID of Song, returns song JSON |       NO |

* return array

```JSON
[{"id": "", "title": "", "name": "", "artist": {"id": "", "name": ""}, "album": {"id": "", "name": ""}, "albumartist": {"id": "", "name": ""}, "disk": 0, "track": 0, "filename": "", "tag": [], "playlisttrack": 0, "time": 0, "year": 0, "bitrate": 0, ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/song.json)

### stats

Get some items based on some simple search types and filters.
This method has partial backwards compatibility with older api versions but should be updated to follow the current input values.
(Changed in 400001 `filter` added)

| Input      | Type    | Description                                                                 | Optional |
|------------|---------|-----------------------------------------------------------------------------|---------:|
| 'type'     | string  | `song`, `album`, `artist`                                                   |       NO |
| 'filter'   | string  | `newest`, `highest`, `frequent`, `recent`, `forgotten`, `flagged`, `random` |       NO |
| 'user_id'  | integer | User ID to get the stats of (default is the current user)                   |      YES |
| 'username' | string  | Username to get the stats of (takes priority over `user_id`)                |      YES |
| 'offset'   | integer | Return results starting from this index position                            |      YES |
| 'limit'    | integer | Maximum number of results to return                                         |      YES |

* return array

Songs, artists or albums depending on `type`. An empty result is answered with a `404` error; an unsupported `type` returns an empty response.

```JSON
[{"id": "", "name": "", ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

SONG

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/stats%20\(song\).json)

ARTIST

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/stats%20\(artist\).json)

ALBUM

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/stats%20\(album\).json)

### tags

This returns the tags (Genres) based on the specified filter

| Input    | Type    | Description                                                                   | Optional |
|----------|---------|-------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for returned results, may be more than one letter/number |      YES |
| 'exact'  | boolean | if true filter is exact rather then fuzzy                                     |      YES |
| 'offset' | integer | Return results starting from this index position                              |      YES |
| 'limit'  | integer | Maximum number of results to return                                           |      YES |

* return object

```JSON
{"tag": [{"id": "", "name": "", "albums": 0, "artists": 0, "songs": 0, "videos": 0, "playlists": 0, "stream": 0}]}
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/tags.json)

### tag

This returns a single tag based on UID

| Input    | Type    | Description                  | Optional |
|----------|---------|------------------------------|---------:|
| 'filter' | integer | UID of tag, returns tag JSON |       NO |

* return object

```JSON
{"tag": [{"id": "", "name": "", "albums": 0, "artists": 0, "songs": 0, "videos": 0, "playlists": 0, "stream": 0}]}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/tag.json)

### tag_artists

This returns the artists associated with the tag in question as defined by the UID

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of tag, returns artist JSON                  |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

```JSON
[{"id": "", "name": "", "albums": 0, "albumcount": 0, "songs": 0, "songcount": 0, "tag": [], "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "mbid": "", "summary": "", ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/tag_artists.json)

### tag_albums

This returns the albums associated with the tag in question

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of tag, returns album JSON                   |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

```JSON
[{"id": "", "name": "", "artist": {"id": "", "name": ""}, "time": 0, "year": 0, "tracks": 0, "songcount": 0, "type": "", "tag": [], "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "mbid": "", ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/tag_albums.json)

### tag_songs

returns the songs for this tag

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of tag, returns song JSON                    |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

```JSON
[{"id": "", "title": "", "name": "", "artist": {"id": "", "name": ""}, "album": {"id": "", "name": ""}, "albumartist": {"id": "", "name": ""}, "disk": 0, "track": 0, "filename": "", "tag": [], "playlisttrack": 0, "time": 0, "year": 0, "bitrate": 0, ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/tag_songs.json)

### genres

This returns the genres based on the specified filter. `tags` is the deprecated alias of this method and still works.

| Input    | Type    | Description                                                                   | Optional |
|----------|---------|-------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for returned results, may be more than one letter/number |      YES |
| 'exact'  | boolean | if true filter is exact rather then fuzzy                                     |      YES |
| 'offset' | integer | Return results starting from this index position                              |      YES |
| 'limit'  | integer | Maximum number of results to return                                           |      YES |

* return object

```JSON
{"tag": [{"id": "", "name": "", "albums": 0, "artists": 0, "songs": 0, "videos": 0, "playlists": 0, "stream": 0}]}
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/genres.json)

### genre

This returns a single genre based on UID. `tag` is the deprecated alias of this method and still works.

| Input    | Type    | Description                      | Optional |
|----------|---------|----------------------------------|---------:|
| 'filter' | integer | UID of genre, returns genre JSON |       NO |

* return object

```JSON
{"tag": [{"id": "", "name": "", "albums": 0, "artists": 0, "songs": 0, "videos": 0, "playlists": 0, "stream": 0}]}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/genre.json)

### genre_artists

This returns the artists associated with the genre in question. `tag_artists` is the deprecated alias.

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of genre, returns artist JSON                |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

```JSON
[{"id": "", "name": "", "albums": 0, "albumcount": 0, "songs": 0, "songcount": 0, "tag": [], "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "mbid": "", "summary": "", ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/genre_artists.json)

### genre_albums

This returns the albums associated with the genre in question. `tag_albums` is the deprecated alias.

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of genre, returns album JSON                 |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

```JSON
[{"id": "", "name": "", "artist": {"id": "", "name": ""}, "time": 0, "year": 0, "tracks": 0, "songcount": 0, "type": "", "tag": [], "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0, "mbid": "", ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/genre_albums.json)

### genre_songs

This returns the songs associated with the genre in question. `tag_songs` is the deprecated alias.

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of genre, returns song JSON                  |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return array

```JSON
[{"id": "", "title": "", "name": "", "artist": {"id": "", "name": ""}, "album": {"id": "", "name": ""}, "albumartist": {"id": "", "name": ""}, "disk": 0, "track": 0, "filename": "", "tag": [], "playlisttrack": 0, "time": 0, "year": 0, "bitrate": 0, ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/genre_songs.json)

### timeline

This gets a user's timeline

| Input      | Type    | Description                                       | Optional |
|------------|---------|---------------------------------------------------|---------:|
| 'username' | string  | Username of the user for whom to get the timeline |       NO |
| 'limit'    | integer | Maximum number of results to return               |      YES |
| 'since'    | integer | UNIXTIME()                                        |      YES |

* return object

```JSON
{"timeline": [{"id": "", "date": 0, "object_type": "", "object_id": "", "action": "", "user": [{"id": "", "username": ""}]}]}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/timeline.json)

### toggle_follow

This follow/unfollow a user

| Input      | Type   | Description                             | Optional |
|------------|--------|-----------------------------------------|---------:|
| 'username' | string | Username of the user to follow/unfollow |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `405` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/toggle_follow.json)

### update_art

Updates a single album or artist running the gather_art process
Existing art is replaced unless you send overwrite=0, which keeps whatever is already there.

| Input       | Type    | Description                                           | Optional |
|-------------|---------|-------------------------------------------------------|---------:|
| 'id'        | integer | $object_id                                            |       NO |
| 'type'      | string  | `artist`, `album`                                     |       NO |
| 'overwrite' | boolean | `0`, `1` (existing art is replaced unless set to `0`) |      YES |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/update_art.json)

### update_artist_info

Update artist information and fetch similar artists from last.fm
Make sure lastfm_API_key is set in your configuration file

| Input | Type    | Description | Optional |
|-------|---------|-------------|---------:|
| 'id'  | integer | $artist_id  |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/update_artist_info.json)

### update_from_tags

Update a single album, artist, song from the tag data

| Input  | Type    | Description                     | Optional |
|--------|---------|---------------------------------|---------:|
| 'type' | string  | `song`, `artist`, `album`       |       NO |
| 'id'   | integer | $artist_id, $album_id, $song_id |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/update_from_tags.json)

### update_podcast

Sync and download new podcast episodes

| Input | Type    | Description | Optional |
|-------|---------|-------------|---------:|
| 'id'  | integer | $object_id  |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/update_podcast.json)

### user

This gets a user's public information

| Input      | Type   | Description                                 | Optional |
|------------|--------|---------------------------------------------|---------:|
| 'username' | string | Username of the user for who to get details |       NO |

* return object

```JSON
{"user": {"id": "", "username": "", "auth": "", "email": "", "access": "", "fullname_public": "", "validation": "", "disabled": "", "create_date": 0, "last_seen": 0, "website": "", "state": "", "city": ""}}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/user.json)

### users

This returns all valid users (public information). It takes no parameters. An empty list is answered with a `404` error.

* return object

```JSON
{"user": [{"id": "", "username": ""}]}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/users.json)

### user_create

Create a new user. (Requires the username, password and email.)

| Input      | Type    | Description               | Optional |
|------------|---------|---------------------------|---------:|
| 'username' | string  | $username                 |       NO |
| 'password' | string  | hash('sha256', $password) |       NO |
| 'email'    | string  | e.g. `user@gmail.com`     |       NO |
| 'fullname' | string  |                           |      YES |
| 'disable'  | boolean | `0`, `1`                  |      YES |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/user_create.json)

### user_update

Update an existing user.

| Input        | Type    | Description                   | Optional |
|--------------|---------|-------------------------------|---------:|
| 'username'   | string  | $username                     |       NO |
| 'password'   | string  | hash('sha256', $password)     |      YES |
| 'email'      | string  | e.g. `user@gmail.com`         |      YES |
| 'fullname'   | string  |                               |      YES |
| 'website'    | string  |                               |      YES |
| 'state'      | string  |                               |      YES |
| 'city'       | string  |                               |      YES |
| 'disable'    | boolean | `0`, `1`                      |      YES |
| 'maxbitrate' | integer | max transcode bitrate in kbps |      YES |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/user_update.json)

### user_delete

Delete an existing user.

| Input      | Type   | Description | Optional |
|------------|--------|-------------|---------:|
| 'username' | string |             |       NO |

* return object

```JSON
{"success": ""}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/user_delete.json)

### videos

This returns video objects!

| Input    | Type    | Description                                                                   | Optional |
|----------|---------|-------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for returned results, may be more than one letter/number |      YES |
| 'exact'  | boolean | if true filter is exact rather then fuzzy                                     |      YES |
| 'offset' | integer | Return results starting from this index position                              |      YES |
| 'limit'  | integer | Maximum number of results to return                                           |      YES |

* return array

```JSON
[{"id": "", "title": "", "mime": "", "resolution": "", "size": 0, "tag": [], "time": 0, "url": "", "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0}]
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/videos.json)

### video

This returns a single video

| Input    | Type    | Description                      | Optional |
|----------|---------|----------------------------------|---------:|
| 'filter' | integer | UID of video, returns video JSON |       NO |

* return array

```JSON
[{"id": "", "title": "", "mime": "", "resolution": "", "size": 0, "tag": [], "time": 0, "url": "", "art": "", "flag": 0, "preciserating": 0, "rating": 0, "averagerating": 0}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/video.json)

## Binary Data Methods

### stream

Streams a given media file. Takes the file id in parameter with optional max bit rate, file format, time offset and estimate content length option.

| Input     | Type    | Description                                                   | Optional |
|-----------|---------|---------------------------------------------------------------|---------:|
| 'id'      | integer | $object_id                                                    |       NO |
| 'type'    | string  | `song`, `podcast`                                             |       NO |
| 'bitrate' | integer | max bitrate for transcoding in bits per second (192000=192Kb) |      YES |
| 'format'  | string  | `mp3`, `ogg`, `raw`, etc (raw returns the original format)    |      YES |
| 'offset'  | integer | time offset in seconds                                        |      YES |
| 'length'  | boolean | `0`, `1` estimated Content-Length (unreliable if transcoding) |      YES |

* return

A `302` redirect (`Location` header) to the media play URL, so use `curl -L`; nothing is returned in the body on success.

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

Example: `curl -L -H "Authorization: Bearer $AUTH" -o song.mp3 "http://localhost/ampache/server/json.server.php?action=stream&type=song&id=123&format=mp3"`

### download

Downloads a given media file. set format=raw to download the full file

| Input    | Type    | Description                                                | Optional |
|----------|---------|------------------------------------------------------------|---------:|
| 'id'     | integer | $object_id                                                 |       NO |
| 'type'   | string  | `song`, `podcast`, `podcast_episode`                       |       NO |
| 'format' | string  | `mp3`, `ogg`, `raw`, etc (raw returns the original format) |      YES |

* return

A `302` redirect (`Location` header) to the media play URL, so use `curl -L`; nothing is returned in the body on success.

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

Example: `curl -L -H "Authorization: Bearer $AUTH" -OJ "http://localhost/ampache/server/json.server.php?action=download&type=song&id=123&format=raw"`

### get_art

Get an art image. The image itself is returned, not JSON/XML.

| Input  | Type    | Description                                                | Optional |
|--------|---------|------------------------------------------------------------|---------:|
| 'id'   | integer | $object_id                                                 |       NO |
| 'type' | string  | `song`, `artist`, `album`, `playlist`, `search`, `podcast` |       NO |
| 'size' | string  | image size, default `original`                             |      YES |

* return

The image data. A missing `id` or `type` also sets the HTTP status to `400`.

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

Example: `curl -H "Authorization: Bearer $AUTH" -o art.jpg "http://localhost/ampache/server/json.server.php?action=get_art&type=album&id=42"`

## Control Methods

### localplay

This is for controlling localplay

| Input     | Type    | Description                                                                                                               | Optional |
|-----------|---------|---------------------------------------------------------------------------------------------------------------------------|---------:|
| 'command' | string  | `next`, `prev`, `stop`, `play`, `pause`, `add`, `volume_up`, `volume_down`, `volume_mute`, `delete_all`, `skip`, `status` |       NO |
| 'oid'     | integer | $object_id                                                                                                                |      YES |
| 'type'    | string  | `song`, `video`, `podcast_episode`, `broadcast`, `live_stream` (default = `song`)                                         |      YES |
| 'clear'   | boolean | `0`, `1` (Clear the current playlist before adding)                                                                       |      YES |

* return object

```JSON
{"localplay": {"command": {}}}
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `405` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/localplay.json)

[Example (status)](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/localplay%20\(status\).json)

### democratic

This is for controlling democratic play

* ACTION
  * method
    * vote
      * oid (Unique ID of the element you want to vote on)
    * devote
      * oid (Unique ID of the element you want to vote on)
    * playlist (Returns an array of song items with an additional \<vote>[VOTE COUNT]\</vote> element)
    * play (Returns the URL for playing democratic play)

| Input    | Type    | Description                                                         | Optional |
|----------|---------|---------------------------------------------------------------------|---------:|
| 'oid'    | integer | Unique ID of the song to vote on (required for `vote` and `devote`) |      YES |
| 'method' | string  | `vote`, `devote`, `playlist`, `play`                                |       NO |

* return object|array

`vote` and `devote` return the method and result, `play` the URL and `playlist` the songs with an added `vote` count.

```JSON
{"method": "", "result": true}|{"url": ""}|[{"id": "", "title": "", "vote": 0, ...}]
```

* throws object

```JSON
{"error": {"code": "", "message": ""}}
```

Codes: `400`, `401`, `405` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/democratic%20\(play\).json)
[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/democratic%20\(vote\).json)
[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/json-responses/democratic%20\(playlist\).json)
