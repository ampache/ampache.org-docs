---
title: "XML Methods"
metaTitle: "XML Methods"
description: "API documentation"
---

## API4 XML Methods

Lets go through come calls and examples that you can do for each XML method.

Remember that Binary data methods will not return xml; just the file/data you have requested.

## Non-Data Methods

### handshake

This is the function that handles verifying a new handshake Takes a timestamp, auth key, and username.

| Input       | Type    | Description                                                                                     | Optional |
|-------------|---------|-------------------------------------------------------------------------------------------------|---------:|
| 'auth'      | string  | $passphrase (Timestamp . Password SHA hash) OR (API Key)                                        |       NO |
| 'user'      | string  | $username (Required if login/password authentication)                                           |      YES |
| 'timestamp' | integer | UNIXTIME() (Timestamp used in seed of password hash. Required if login/password authentication) |      YES |
| 'version'   | string  | $version (API Version that the application understands)                                         |      YES |

* return

```XML
<root>
    <auth/> <api/> <session_expire/> <update/> <add/> <clean/> <songs/> <albums/> <artists/> <playlists/> <videos/> <catalogs/> <users/> <tags/> <podcasts/> <podcast_episodes/> <shares/> <licenses/> <live_streams/> <labels/>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/handshake.xml)

### ping

This can be called without being authenticated, it is useful for determining if what the status of the server is, and what version it is running/compatible with

| Input     | Type   | Description                                                                | Optional |
|-----------|--------|----------------------------------------------------------------------------|---------:|
| 'auth'    | string | (Session ID) returns version information and extends the session if passed |      YES |
| 'version' | string | $version (API Version that the application understands)                    |      YES |

* return

Without a valid `auth` only `server`, `version` and `compatible` are returned. With a valid session `session_expire` is added first and `api`, `update`, `add`, `clean` plus the same server counts as `handshake` follow.

```XML
<root>
    <server/> <version/> <compatible/>
</root>
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/ping.xml)

### goodbye

Destroy a session using the auth parameter.

| Input  | Type   | Description                                    | Optional |
|--------|--------|------------------------------------------------|---------:|
| 'auth' | string | (Session ID) destroys the session if it exists |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/goodbye.xml)

### url_to_song

This takes a url and returns the song object in question

| Input | Type   | Description                                                   | Optional |
|-------|--------|---------------------------------------------------------------|---------:|
| 'url' | string | Full Ampache URL from server, translates back into a song XML |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <song id="">
        <title/> <name/> <artist id=""/> <album id=""/> <albumartist id=""/> <disk/> <track/> <tag id="" count=""/> <filename/> <playlisttrack/> <time/> <year/> <bitrate/> ...
    </song>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/url_to_song.xml)

## Data Methods

### advanced_search

#### Changes to text searches

* 'is not' has been added shifting values down the list.
  0=contains, 1=does not contain, 2=starts with, 3=ends with
  4=is, 5=is not, 6=sounds like, 7=does not sound like
* rule_1['name'] is depreciated. Instead of rule_1['name'] use rule_1['title'] (I have put a temp workaround into the search rules to alleviate this change for any existing apps)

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
  * type = (string) `song`, `album`, `artist`, `playlist`, `user`, `video` (default `song`)
  * random = (integer) `0`, `1` (random order of results; default to 0)
  * offset = (integer)
  * limit = (integer)

* return

The shape depends on `type`: `song` (default) returns songs, `album` albums, `artist` artists, `playlist` playlists, `video` videos and `user` the `users` element. Any other type, including `song_artist`, `album_artist` and `label`, is rendered as songs. No match returns `total_count` 0; this method does not report errors for bad rules.

```XML
<root>
    <total_count>0</total_count>
    <song id="">...</song>
</root>
```

SONG

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/advanced_search%20\(song\).xml)

ARTIST

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/advanced_search%20\(artist\).xml)

ALBUM

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/advanced_search%20\(album\).xml)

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

* return

```XML
<root>
    <total_count>0</total_count>
    <album id="">
        <name/> <artist id=""/> <time/> <year/> <tracks/> <songcount/> <type/> <disk/> <tag id="" count=""/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> <mbid/> ...
    </album>
</root>
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/albums.xml)

### album

This returns a single album based on the UID provided

| Input     | Type    | Description                                     | Optional |
|-----------|---------|-------------------------------------------------|---------:|
| 'filter'  | integer | UID of Album, returns album XML                 |       NO |
| 'include' | string  | `songs` (include child objects in the response) |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <album id="">
        <name/> <artist id=""/> <time/> <year/> <tracks/> <songcount/> <type/> <disk/> <tag id="" count=""/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> <mbid/> ...
    </album>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/album.xml)

### album_songs

This returns the songs of a specified album

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of Album, returns song XML                   |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <song id="">
        <title/> <name/> <artist id=""/> <album id=""/> <albumartist id=""/> <disk/> <track/> <tag id="" count=""/> <filename/> <playlisttrack/> <time/> <year/> <bitrate/> ...
    </song>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/album_songs.xml)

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

* return

```XML
<root>
    <total_count>0</total_count>
    <artist id="">
        <name/> <albums/> <albumcount/> <songs/> <songcount/> <tag id="" count=""/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> <mbid/> <summary/> ...
    </artist>
</root>
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/artists.xml)

### artist

This returns a single artist based on the UID of said artist

| Input     | Type    | Description                                               | Optional |
|-----------|---------|-----------------------------------------------------------|---------:|
| 'filter'  | integer | UID of Artist, returns artist XML                         |       NO |
| 'include' | string  | `albums`, `songs` (include child objects in the response) |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <artist id="">
        <name/> <albums/> <albumcount/> <songs/> <songcount/> <tag id="" count=""/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> <mbid/> <summary/> ...
    </artist>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/artist.xml)

### artist_albums

This returns the albums of an artist

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of Artist, returns Album XML                 |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <album id="">
        <name/> <artist id=""/> <time/> <year/> <tracks/> <songcount/> <type/> <disk/> <tag id="" count=""/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> <mbid/> ...
    </album>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/artist_albums.xml)

### artist_songs

This returns the songs of the specified artist

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of Artist, returns Song XML                  |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <song id="">
        <title/> <name/> <artist id=""/> <album id=""/> <albumartist id=""/> <disk/> <track/> <tag id="" count=""/> <filename/> <playlisttrack/> <time/> <year/> <bitrate/> ...
    </song>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/artist_songs.xml)

### catalogs

* **NEW** in 4.2.0

This searches the catalogs and returns... catalogs

| Input    | Type    | Description                                                                             | Optional |
|----------|---------|-----------------------------------------------------------------------------------------|---------:|
| 'filter' | string  | `music`, `clip`, `tvshow`, `movie`, `personal_video`, `video`, `podcast` (Catalog type) |      YES |
| 'offset' | integer | Return results starting from this index position                                        |      YES |
| 'limit'  | integer | Maximum number of results to return                                                     |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <catalog id="">
        <name/> <type/> <gather_types/> <enabled/> <last_add/> <last_clean/> <last_update/> <path/> <rename_pattern/> <sort_pattern/>
    </catalog>
</root>
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/catalogs.xml)

### catalog

* **NEW** in 4.2.0

Return catalog by UID

| Input    | Type    | Description    | Optional |
|----------|---------|----------------|---------:|
| 'filter' | integer | UID of Catalog |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <catalog id="">
        <name/> <type/> <gather_types/> <enabled/> <last_add/> <last_clean/> <last_update/> <path/> <rename_pattern/> <sort_pattern/>
    </catalog>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/catalog.xml)

### catalog_action

Kick off a catalog update or clean for the selected catalog

| Input     | Type    | Description                                                       | Optional |
|-----------|---------|-------------------------------------------------------------------|---------:|
| 'task'    | string  | `add_to_catalog`, `clean_catalog`, `verify_catalog`, `gather_art` |       NO |
| 'catalog' | integer | $catalog_id                                                       |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example: clean_catalog](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/catalog_action%20\(clean_catalog\).xml)

[Example: add_to_catalog](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/catalog_action%20\(add_to_catalog\).xml)

[Example: error](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/catalog_action%20\(error\).xml)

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

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/catalog_file.xml)

### flag

This flags a library item as a favorite

* Setting flag to true (1) will set the flag
* Setting flag to false (0) will remove the flag

| Input  | Type    | Description                                                                  | Optional |
|--------|---------|------------------------------------------------------------------------------|---------:|
| 'type' | string  | `song`, `album`, `artist`, `playlist`, `podcast`, `podcast_episode`, `video` |       NO |
| 'id'   | integer | $object_id                                                                   |       NO |
| 'flag' | boolean | `0`, `1`                                                                     |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/flag.xml)

### followers

This gets a user's followers

| Input      | Type   | Description                                        | Optional |
|------------|--------|----------------------------------------------------|---------:|
| 'username' | string | Username of the user for who to get followers list |       NO |

* return

```XML
<root>
    <users>
        <user id="">
            <username/>
        </user>
    </users>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/followers.xml)

### following

This get the user list followed by a user

| Input      | Type   | Description                                         | Optional |
|------------|--------|-----------------------------------------------------|---------:|
| 'username' | string | (Username of the user for who to get following list |       NO |

* return

```XML
<root>
    <users>
        <user id="">
            <username/>
        </user>
    </users>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/following.xml)

### friends_timeline

This get current user friends timeline

| Input   | Type    | Description                         | Optional |
|---------|---------|-------------------------------------|---------:|
| 'limit' | integer | Maximum number of results to return |      YES |
| 'since' | integer | UNIXTIME()                          |      YES |

* return

```XML
<root>
    <timeline>
        <activity id="">
            <date/> <object_type/> <object_id/> <action/> <user id=""><username/></user>
        </activity>
    </timeline>
</root>
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/friends_timeline.xml)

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

* return

Index entries for the requested `type`: `song` (title, name, artist, album, albumartist, disk, track), `album` (name, artist) and `artist` (name and its albums) are reduced; other types return their full objects. `include` returns full `artist` and `album` objects with child songs.

```XML
<root>
    <total_count>0</total_count>
    <song id="">
        <title/> <name/> <artist id=""/> <album id=""/> <albumartist id=""/> <disk/> <track/>
    </song>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

SONGS

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/get_indexes%20\(song\).xml)

ARTIST

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/get_indexes%20\(artist\).xml)

ALBUM

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/get_indexes%20\(album\).xml)

PLAYLIST

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/get_indexes%20\(playlist\).xml)

### get_similar

* **NEW** in 4.2.0

Return similar artist id's or similar song ids compared to the input filter

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'type'   | string  | `song`, `artist`                                 |       NO |
| 'filter' | integer | artist id or song id                             |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

Reduced `artist` or `song` index entries (as `get_indexes`) for the similar items found; `total_count` 0 when there are none.

```XML
<root>
    <total_count>0</total_count>
    <artist id="">...</artist>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/get_similar.xml)

### last_shouts

This get the latest posted shouts

| Input      | Type    | Description                                       | Optional |
|------------|---------|---------------------------------------------------|---------:|
| 'username' | string  | Username of the user for who to get latest shouts |       NO |
| 'limit'    | integer | Maximum number of results to return               |      YES |

* return

```XML
<root>
    <shouts>
        <shout id="">
            <date/> <text/> <user id=""><username/></user>
        </shout>
    </shouts>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/last_shouts.xml)

### licenses

* **NEW** in 4.2.0

This returns the licenses based on the specified filter

| Input    | Type    | Description                                                                   | Optional |
|----------|---------|-------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for returned results, may be more than one letter/number |      YES |
| 'exact'  | boolean | if true filter is exact rather then fuzzy                                     |      YES |
| 'offset' | integer | Return results starting from this index position                              |      YES |
| 'limit'  | integer | Maximum number of results to return                                           |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <license id="">
        <name/> <description/> <external_link/>
    </license>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/licenses.xml)

### license

* **NEW** in 4.2.0

This returns a single license based on UID

| Input    | Type    | Description                         | Optional |
|----------|---------|-------------------------------------|---------:|
| 'filter' | integer | UID of license, returns license XML |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <license id="">
        <name/> <description/> <external_link/>
    </license>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/license.xml)

### license_songs

* **NEW** in 4.2.0

This returns a list of songs based on the filter ID

| Input    | Type    | Description                      | Optional |
|----------|---------|----------------------------------|---------:|
| 'filter' | integer | UID of license, returns song XML |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <song id="">
        <title/> <name/> <artist id=""/> <album id=""/> <albumartist id=""/> <disk/> <track/> <tag id="" count=""/> <filename/> <playlisttrack/> <time/> <year/> <bitrate/> ...
    </song>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/license_songs.xml)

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

* return

```XML
<root>
    <total_count>0</total_count>
    <playlist id="">
        <name/> <owner/> <items/> <type/> <art/> <flag/> <preciserating/> <rating/> <averagerating/>
    </playlist>
</root>
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/playlists.xml)

### playlist

This returns a single playlist

| Input    | Type   | Description                           | Optional |
|----------|--------|---------------------------------------|---------:|
| 'filter' | string | UID of playlist, returns playlist XML |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <playlist id="">
        <name/> <owner/> <items/> <type/> <art/> <flag/> <preciserating/> <rating/> <averagerating/>
    </playlist>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/playlist.xml)

### playlist_songs

This returns the songs for a playlist

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | string  | UID of Playlist, returns song XML                |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <song id="">
        <title/> <name/> <artist id=""/> <album id=""/> <albumartist id=""/> <disk/> <track/> <tag id="" count=""/> <filename/> <playlisttrack/> <time/> <year/> <bitrate/> ...
    </song>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/playlist_songs.xml)

### playlist_create

This create a new playlist and return it

| Input  | Type   | Description                                                                 | Optional |
|--------|--------|-----------------------------------------------------------------------------|---------:|
| 'name' | string | Playlist name                                                               |       NO |
| 'type' | string | `public`, `private` (Playlist type; any other value is treated as `public`) |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <playlist id="">
        <name/> <owner/> <items/> <type/> <art/> <flag/> <preciserating/> <rating/> <averagerating/>
    </playlist>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/playlist_create.xml)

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

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/playlist_edit.xml)

### playlist_delete

This deletes a playlist

| Input    | Type   | Description     | Optional |
|----------|--------|-----------------|---------:|
| 'filter' | string | UID of Playlist |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/playlist_delete.xml)

### playlist_add_song

This adds a song to a playlist. setting check=1 will not add duplicates to the playlist

| Input    | Type    | Description                                                   | Optional |
|----------|---------|---------------------------------------------------------------|---------:|
| 'filter' | integer | UID of Playlist                                               |       NO |
| 'song'   | integer | UID of song to add to playlist                                |       NO |
| 'check'  | boolean | `0`, `1` Whether to check and ignore duplicates (default = 0) |      YES |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/playlist_add_song.xml)

### playlist_remove_song

This remove a song from a playlist.
Previous versions required 'track' instead of 'song'.

| Input    | Type    | Description                                                             | Optional |
|----------|---------|-------------------------------------------------------------------------|---------:|
| 'filter' | string  | UID of Playlist                                                         |       NO |
| 'song'   | integer | UID of song to remove from playlist                                     |      YES |
| 'track'  | integer | Track number to remove from playlist                                    |      YES |
| 'clear'  | integer | `0`, `1` (if true clear the whole playlist; ignores `song` and `track`) |      YES |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/playlist_remove_song.xml)

### playlist_generate

Get a list of song XML, indexes or id's based on some simple search criteria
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

* return

`format=song` (default) returns `song` elements, `format=index` the reduced song index entries and `format=id` one `<id index="">` element per song.

```XML
<root>
    <total_count>0</total_count>
    <song id="">...</song>
</root>
```

SONG

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/playlist_generate%20\(song\).xml)

INDEX

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/playlist_generate%20\(index\).xml)

ID

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/playlist_generate%20\(id\).xml)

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

* return

```XML
<root>
    <total_count>0</total_count>
    <podcast id="">
        <name/> <description/> <language/> <copyright/> <feed_url/> <generator/> <website/> <build_date/> <sync_date/> <public_url/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> ...
    </podcast>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/podcasts.xml)

### podcast

* **NEW** in 4.2.0

Get the podcast from it's id.

| Input     | Type   | Description                                           | Optional |
|-----------|--------|-------------------------------------------------------|---------:|
| 'filter'  | string | UID of podcast, returns podcast XML                   |       NO |
| 'include' | string | `episodes` (include podcast_episodes in the response) |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <podcast id="">
        <name/> <description/> <language/> <copyright/> <feed_url/> <generator/> <website/> <build_date/> <sync_date/> <public_url/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> ...
    </podcast>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/podcast.xml)

### podcast_create

* **NEW** in 4.2.0

Create a podcast that can be used by anyone to stream media.
Takes the url and catalog parameters.

| Input     | Type    | Description                        | Optional |
|-----------|---------|------------------------------------|---------:|
| 'url'     | string  | rss url for podcast                |       NO |
| 'catalog' | integer | $catalog_id of the podcast catalog |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <podcast id="">
        <name/> <description/> <language/> <copyright/> <feed_url/> <generator/> <website/> <build_date/> <sync_date/> <public_url/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> ...
    </podcast>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/podcast_create.xml)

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

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/podcast_edit.xml)

### podcast_delete

* **NEW** in 4.2.0

Delete an existing podcast.

| Input    | Type   | Description              | Optional |
|----------|--------|--------------------------|---------:|
| 'filter' | string | UID of podcast to delete |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/podcast_delete.xml)

### podcast_episodes

* **NEW** in 4.2.0

This returns the episodes for a podcast

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | string  | UID of podcast                                   |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <podcast_episode id="">
        <title/> <name/> <description/> <category/> <author/> <author_full/> <website/> <pubdate/> <state/> <filelength/> <filesize/> <filename/> <mime/> <public_url/> <url/> <catalog/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> <played/>
    </podcast_episode>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/podcast_episodes.xml)

### podcast_episode

* **NEW** in 4.2.0

Get the podcast_episode from it's id.

| Input    | Type   | Description               | Optional |
|----------|--------|---------------------------|---------:|
| 'filter' | string | podcast_episode ID number |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <podcast_episode id="">
        <title/> <name/> <description/> <category/> <author/> <author_full/> <website/> <pubdate/> <state/> <filelength/> <filesize/> <filename/> <mime/> <public_url/> <url/> <catalog/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> <played/>
    </podcast_episode>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/podcast_episode.xml)

### podcast_episode_delete

* **NEW** in 4.2.0

Delete an existing podcast_episode.

| Input    | Type   | Description                      | Optional |
|----------|--------|----------------------------------|---------:|
| 'filter' | string | UID of podcast_episode to delete |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

### rate

This rates a library item

| Input    | Type    | Description                                                                  | Optional |
|----------|---------|------------------------------------------------------------------------------|---------:|
| 'type'   | string  | `song`, `album`, `artist`, `playlist`, `podcast`, `podcast_episode`, `video` |       NO |
| 'id'     | integer | library item id                                                              |       NO |
| 'rating' | integer | rating between 0-5                                                           |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/rate.xml)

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

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/record_play.xml)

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

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/scrobble.xml)

### search

Alias of [advanced_search](#advanced_search): the `search` action runs the `advanced_search` handler, so it takes the same parameters and returns the same results.

* return

The shape depends on `type`: `song` (default) returns songs, `album` albums, `artist` artists, `playlist` playlists, `video` videos and `user` the `users` element. Any other type, including `song_artist`, `album_artist` and `label`, is rendered as songs. No match returns `total_count` 0; this method does not report errors for bad rules.

```XML
<root>
    <total_count>0</total_count>
    <song id="">...</song>
</root>
```

### search_songs

This searches the songs and returns... songs

| Input    | Type    | Description                                                                               | Optional |
|----------|---------|-------------------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for Song Title, Artist Name, Album Name, Genre Name returns song XML |       NO |
| 'offset' | integer | Return results starting from this index position                                          |      YES |
| 'limit'  | integer | Maximum number of results to return                                                       |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <song id="">
        <title/> <name/> <artist id=""/> <album id=""/> <albumartist id=""/> <disk/> <track/> <tag id="" count=""/> <filename/> <playlisttrack/> <time/> <year/> <bitrate/> ...
    </song>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/search_songs.xml)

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

* return

```XML
<root>
    <total_count>0</total_count>
    <share id="">
        <name/> <user/> <allow_stream/> <allow_download/> <creation_date/> <lastvisit_date/> <object_type/> <object_id/> <expire_days/> <max_counter/> <counter/> <secret/> <public_url/> <description/>
    </share>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/shares.xml)

### share

* **NEW** in 4.2.0

Return shares by UID

| Input    | Type    | Description                     | Optional |
|----------|---------|---------------------------------|---------:|
| 'filter' | integer | UID of Share, returns share XML |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <share id="">
        <name/> <user/> <allow_stream/> <allow_download/> <creation_date/> <lastvisit_date/> <object_type/> <object_id/> <expire_days/> <max_counter/> <counter/> <secret/> <public_url/> <description/>
    </share>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/share.xml)

### share_create

* **NEW** in 4.2.0

Create a public url that can be used by anyone to stream media.
Takes the file id with optional description and expires parameters.

| Input         | Type    | Description                                   | Optional |
|---------------|---------|-----------------------------------------------|---------:|
| 'filter'      | string  | UID of object you are sharing                 |       NO |
| 'type'        | string  | `song`, `album`, `artist`                     |       NO |
| 'description' | string  | description (will be filled for you if empty) |      YES |
| 'expires'     | integer | days to keep active                           |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <share id="">
        <name/> <user/> <allow_stream/> <allow_download/> <creation_date/> <lastvisit_date/> <object_type/> <object_id/> <expire_days/> <max_counter/> <counter/> <secret/> <public_url/> <description/>
    </share>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/share_create.xml)

### share_edit

* **NEW** in 4.2.0

Update the description and/or expiration date for an existing share.
Takes the share id to update with optional description and expires parameters.

| Input         | Type    | Description                        | Optional |
|---------------|---------|------------------------------------|---------:|
| 'filter'      | string  | UID of Share                       |       NO |
| 'stream'      | boolean | `0`, `1`                           |      YES |
| 'download'    | boolean | `0`, `1`                           |      YES |
| 'expires'     | integer | number of whole days before expiry |      YES |
| 'description' | string  | update description                 |      YES |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/share_edit.xml)

### share_delete

* **NEW** in 4.2.0

Delete an existing share.

| Input    | Type    | Description            | Optional |
|----------|---------|------------------------|---------:|
| 'filter' | integer | UID of Share to delete |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/share_delete.xml)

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

* return

```XML
<root>
    <total_count>0</total_count>
    <song id="">
        <title/> <name/> <artist id=""/> <album id=""/> <albumartist id=""/> <disk/> <track/> <tag id="" count=""/> <filename/> <playlisttrack/> <time/> <year/> <bitrate/> ...
    </song>
</root>
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/songs.xml)

### song

returns a single song

| Input    | Type    | Description                   | Optional |
|----------|---------|-------------------------------|---------:|
| 'filter' | integer | UID of Song, returns song XML |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <song id="">
        <title/> <name/> <artist id=""/> <album id=""/> <albumartist id=""/> <disk/> <track/> <tag id="" count=""/> <filename/> <playlisttrack/> <time/> <year/> <bitrate/> ...
    </song>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/song.xml)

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

* return

`song`, `artist` or `album` elements depending on `type`. An empty result is answered with a `404` error; an unsupported `type` returns an empty response.

```XML
<root>
    <total_count>0</total_count>
    <album id="">...</album>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

SONG

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/stats%20\(song\).xml)

ARTIST

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/stats%20\(artist\).xml)

ALBUM

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/stats%20\(album\).xml)

### tags

This returns the tags (Genres) based on the specified filter

| Input    | Type    | Description                                                                   | Optional |
|----------|---------|-------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for returned results, may be more than one letter/number |      YES |
| 'exact'  | boolean | if true filter is exact rather then fuzzy                                     |      YES |
| 'offset' | integer | Return results starting from this index position                              |      YES |
| 'limit'  | integer | Maximum number of results to return                                           |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <tag id="">
        <name/> <albums/> <artists/> <songs/> <videos/> <playlists/> <stream/>
    </tag>
</root>
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/tags.xml)

### tag

This returns a single tag based on UID

| Input    | Type    | Description                 | Optional |
|----------|---------|-----------------------------|---------:|
| 'filter' | integer | UID of tag, returns tag XML |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <tag id="">
        <name/> <albums/> <artists/> <songs/> <videos/> <playlists/> <stream/>
    </tag>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/tag.xml)

### tag_artists

This returns the artists associated with the tag in question as defined by the UID

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of tag, returns artist XML                   |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <artist id="">
        <name/> <albums/> <albumcount/> <songs/> <songcount/> <tag id="" count=""/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> <mbid/> <summary/> ...
    </artist>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/tag_artists.xml)

### tag_albums

This returns the albums associated with the tag in question

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of tag, returns album XML                    |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <album id="">
        <name/> <artist id=""/> <time/> <year/> <tracks/> <songcount/> <type/> <disk/> <tag id="" count=""/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> <mbid/> ...
    </album>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/tag_albums.xml)

### tag_songs

returns the songs for this tag

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of tag, returns song XML                     |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <song id="">
        <title/> <name/> <artist id=""/> <album id=""/> <albumartist id=""/> <disk/> <track/> <tag id="" count=""/> <filename/> <playlisttrack/> <time/> <year/> <bitrate/> ...
    </song>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/tag_songs.xml)

### genres

This returns the genres based on the specified filter. `tags` is the deprecated alias of this method and still works.

| Input    | Type    | Description                                                                   | Optional |
|----------|---------|-------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for returned results, may be more than one letter/number |      YES |
| 'exact'  | boolean | if true filter is exact rather then fuzzy                                     |      YES |
| 'offset' | integer | Return results starting from this index position                              |      YES |
| 'limit'  | integer | Maximum number of results to return                                           |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <tag id="">
        <name/> <albums/> <artists/> <songs/> <videos/> <playlists/> <stream/>
    </tag>
</root>
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/genres.xml)

### genre

This returns a single genre based on UID. `tag` is the deprecated alias of this method and still works.

| Input    | Type    | Description                     | Optional |
|----------|---------|---------------------------------|---------:|
| 'filter' | integer | UID of genre, returns genre XML |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <tag id="">
        <name/> <albums/> <artists/> <songs/> <videos/> <playlists/> <stream/>
    </tag>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/genre.xml)

### genre_artists

This returns the artists associated with the genre in question. `tag_artists` is the deprecated alias.

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of genre, returns artist XML                 |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <artist id="">
        <name/> <albums/> <albumcount/> <songs/> <songcount/> <tag id="" count=""/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> <mbid/> <summary/> ...
    </artist>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/genre_artists.xml)

### genre_albums

This returns the albums associated with the genre in question. `tag_albums` is the deprecated alias.

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of genre, returns album XML                  |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <album id="">
        <name/> <artist id=""/> <time/> <year/> <tracks/> <songcount/> <type/> <disk/> <tag id="" count=""/> <art/> <flag/> <preciserating/> <rating/> <averagerating/> <mbid/> ...
    </album>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/genre_albums.xml)

### genre_songs

This returns the songs associated with the genre in question. `tag_songs` is the deprecated alias.

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of genre, returns song XML                   |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <song id="">
        <title/> <name/> <artist id=""/> <album id=""/> <albumartist id=""/> <disk/> <track/> <tag id="" count=""/> <filename/> <playlisttrack/> <time/> <year/> <bitrate/> ...
    </song>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/genre_songs.xml)

### timeline

This gets a user's timeline

| Input      | Type    | Description                                       | Optional |
|------------|---------|---------------------------------------------------|---------:|
| 'username' | string  | Username of the user for whom to get the timeline |       NO |
| 'limit'    | integer | Maximum number of results to return               |      YES |
| 'since'    | integer | UNIXTIME()                                        |      YES |

* return

```XML
<root>
    <timeline>
        <activity id="">
            <date/> <object_type/> <object_id/> <action/> <user id=""><username/></user>
        </activity>
    </timeline>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/timeline.xml)

### toggle_follow

This follow/unfollow a user

| Input      | Type   | Description                             | Optional |
|------------|--------|-----------------------------------------|---------:|
| 'username' | string | Username of the user to follow/unfollow |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `405` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/toggle_follow.xml)

### update_art

Updates a single album or artist running the gather_art process
Existing art is replaced unless you send overwrite=0, which keeps whatever is already there.

| Input       | Type    | Description                                           | Optional |
|-------------|---------|-------------------------------------------------------|---------:|
| 'id'        | integer | $object_id                                            |       NO |
| 'type'      | string  | `artist`, `album`                                     |       NO |
| 'overwrite' | boolean | `0`, `1` (existing art is replaced unless set to `0`) |      YES |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/update_art.xml)

### update_artist_info

Update artist information and fetch similar artists from last.fm
Make sure lastfm_API_key is set in your configuration file

| Input | Type    | Description | Optional |
|-------|---------|-------------|---------:|
| 'id'  | integer | $artist_id  |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/update_artist_info.xml)

### update_from_tags

Update a single album, artist, song from the tag data

| Input  | Type    | Description                     | Optional |
|--------|---------|---------------------------------|---------:|
| 'type' | string  | `song`, `artist`, `album`       |       NO |
| 'id'   | integer | $artist_id, $album_id, $song_id |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/update_from_tags.xml)

### update_podcast

Sync and download new podcast episodes

| Input | Type    | Description | Optional |
|-------|---------|-------------|---------:|
| 'id'  | integer | $object_id  |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/update_podcast.xml)

### user

This gets a user's public information

| Input      | Type   | Description                                 | Optional |
|------------|--------|---------------------------------------------|---------:|
| 'username' | string | Username of the user for who to get details |       NO |

* return

```XML
<root>
    <user id="">
        <username/> <auth/> <email/> <access/> <fullname_public/> <validation/> <disabled/> <create_date/> <last_seen/> <link/> <website/> <state/> <city/> <fullname/>
    </user>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401`, `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/user.xml)

### users

This returns all valid users (public information). It takes no parameters. An empty list is answered with a `404` error.

* return

```XML
<root>
    <users>
        <user id="">
            <username/>
        </user>
    </users>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `404` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/users.xml)

### user_create

Create a new user. (Requires the username, password and email.)

| Input      | Type    | Description               | Optional |
|------------|---------|---------------------------|---------:|
| 'username' | string  | $username                 |       NO |
| 'password' | string  | hash('sha256', $password) |       NO |
| 'email'    | string  | e.g. `user@gmail.com`     |       NO |
| 'fullname' | string  |                           |      YES |
| 'disable'  | boolean | `0`, `1`                  |      YES |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/user_create.xml)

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

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/user_update.xml)

### user_delete

Delete an existing user.

| Input      | Type   | Description | Optional |
|------------|--------|-------------|---------:|
| 'username' | string |             |       NO |

* return

```XML
<root>
    <success code="1">
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/user_delete.xml)

### videos

This returns video objects!

| Input    | Type    | Description                                                                   | Optional |
|----------|---------|-------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for returned results, may be more than one letter/number |      YES |
| 'exact'  | boolean | if true filter is exact rather then fuzzy                                     |      YES |
| 'offset' | integer | Return results starting from this index position                              |      YES |
| 'limit'  | integer | Maximum number of results to return                                           |      YES |

* return

```XML
<root>
    <total_count>0</total_count>
    <video id="">
        <title/> <mime/> <resolution/> <size/> <tag id="" count=""/> <time/> <url/> <art/> <flag/> <preciserating/> <rating/> <averagerating/>
    </video>
</root>
```

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/videos.xml)

### video

This returns a single video

| Input    | Type    | Description                     | Optional |
|----------|---------|---------------------------------|---------:|
| 'filter' | integer | UID of video, returns video XML |       NO |

* return

```XML
<root>
    <total_count>0</total_count>
    <video id="">
        <title/> <mime/> <resolution/> <size/> <tag id="" count=""/> <time/> <url/> <art/> <flag/> <preciserating/> <rating/> <averagerating/>
    </video>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `401` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/video.xml)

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

* throws

```XML
<root>
    <error code="">
</root>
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

* throws

```XML
<root>
    <error code="">
</root>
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

* throws

```XML
<root>
    <error code="">
</root>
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

* return

```XML
<root>
    <localplay>
        <command>
            <next>|<prev>|<stop>|<play>|<pause>|<add>|<volume_up>|<volume_down>|<volume_mute>|<delete_all>|<skip>|<status>
        </command>
    </localplay>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `405` (see [Errors](/api/api-4/api-errors)).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/localplay.xml)

[Example (status)](https://raw.githubusercontent.com/ampache/python3-ampache/api4/docs/xml-responses/localplay%20\(status\).xml)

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

```XML
TBC
```

All XML Documents that have a ```<tag></tag>``` element may have 0 or more tag elements associated with them. Each tag element has an attribute "count" that indicates the number of people who have specified this tag.

Artists XML Document. ID's are Ampache's unique Identifier for the artist.

```XML
<root>
<artist id="12039">
        <name>Metallica</name>
        <albums># of Albums</albums>
        <songs># of Songs</songs>
        <tag id="2481" count="2">Rock & Roll</tag>
        <tag id="2482" count="1">Rock</tag>
        <tag id="2483" count="1">Roll</tag>
        <preciserating>3</preciserating>
        <rating>2.9</rating>
</artist>
<artist id="129348">
        <name>AC/DC</name>
        <albums># of Albums</albums>
        <songs># of Songs</songs>
        <tag id="2481" count="2">Rock & Roll</tag>
        <tag id="2482" count="2">Rock</tag>
        <tag id="2483" count="1">Roll</tag>
        <preciserating>3</preciserating>
        <rating>2.9</rating>
</artist>
</root>
```

Album XML Document. ID's are Ampache's unique identifier for the album and artist associated.

```XML
<root>
<album id="2910">
        <name>Back in Black</name>
        <artist id="129348">AC/DC</artist>
        <year>1984</year>
        <tracks>12</tracks>
        <disk>1</disk>
        <tag id="2481" count="2">Rock & Roll</tag>
        <tag id="2482" count="1">Rock</tag>
        <tag id="2483" count="1">Roll</tag>
        <art>http://localhost/image.php?id=129348</art>
        <preciserating>3</preciserating>
        <rating>2.9</rating>
</album>
</root>
```

Single Song XML document, includes references to its parent objects.

```XML
<root>
<song id="3180">
        <title>Hells Bells</title>
        <artist id="129348">AC/DC</artist>
        <album id="2910">Back in Black</album>
        <tag id="2481" count="3">Rock & Roll</tag>
        <tag id="2482" count="1">Rock</tag>
        <tag id="2483" count="1">Roll</tag>
        <track>4</track>
        <time>234</time>
        <url>http://localhost/play/index.php?oid=123908...</url>
        <size>Song Filesize in Bytes</size>
        <art>http://localhost/image.php?id=129348</art>
        <preciserating>3</preciserating>
        <rating>2.9</rating>
</song>
</root>
```

Tag XML Document, includes counts for it's child objects

```XML
<root>
<tag id="2481">
        <name>Rock & Roll</name>
        <albums>84</albums>
        <artists>29</artists>
        <songs>239</songs>
        <video>13</video>
        <playlist>2</playlist>
        <stream>6</stream>
</tag>
</root>
```

Playlist XML Document, includes counts for it's child objects

```XML
<root>
<playlist id="1234">
        <name>The Good Stuff</name>
        <owner>Karl Vollmer</owner>
        <items>50</items>
        <tag id="2481" count="2">Rock & Roll</tag>
        <tag id="2482" count="2">Rock</tag>
        <tag id="2483" count="1">Roll</tag>
        <type>Public</type>
</playlist>
</root>
```

Video XML Document -- Attention UIDs for video elements are non-unique against song.id

```XML
<root>
<video id="1234">
          <title>Futurama Bender's Big Score</title>
          <mime>video/avi</mime>
          <resolution>720x288</resolution>
          <size>Video Filesize in Bytes</size>
          <tag id="12131" count="3">Futurama</tag>
          <tag id="32411" count="1">Movie</tag>
          <url>http://localhost/play/index.php?oid=123908...</url>
</video>
</root>
```

* return

`vote` and `devote` return the method and result, `play` the URL and `playlist` the songs with an added `vote` count.

```XML
<root>
    <method/> <result/>
</root>|<root>
    <url/>
</root>|<root>
    <song id="">...<vote/></song>
</root>
```

* throws

```XML
<root>
    <error code="">
</root>
```

Codes: `400`, `401`, `405` (see [Errors](/api/api-4/api-errors)).
