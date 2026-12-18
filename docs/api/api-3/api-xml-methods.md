---
title: "XML Methods"
metaTitle: "XML Methods"
description: "API documentation"
---

## API3 XML Methods

Lets go through come calls and examples that you can do for each XML method.

## Non-Data Methods

### handshake

This is the function that handles verifying a new handshake Takes a timestamp, auth key, and username.

| Input       | Type    | Description                                                                                     | Optional |
|-------------|---------|-------------------------------------------------------------------------------------------------|---------:|
| 'auth'      | string  | $passphrase SHA256(timestamp . SHA256(password)) OR (API Key)                                   |       NO |
| 'user'      | string  | $username (Required if login/password authentication)                                           |      YES |
| 'timestamp' | integer | UNIXTIME() (Timestamp used in seed of password hash. Required if login/password authentication) |      YES |
| 'version'   | string  | $version (API Version that the application understands, `350001` or higher)                     |      YES |

The timestamp must be within 30 minutes of the server time. See [API3](/api/api-3/api-3) for a curl example.

Failures:

* A wrong password, unknown or disabled user, or an API key that does not match returns error 401 (`Error Invalid Handshake - Invalid Username/Password`).
* A `timestamp` more than 30 minutes from the server time returns error 401 (`Error Invalid Handshake - Login Failed: timestamp out of range`).
* A `version` below `350001` ("version too old") is refused with **no XML at all**: the response body is empty and the reason is only written to the server log.

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/handshake.xml)

### ping

This can be called without being authenticated, it is useful for determining if what the status of the server is, and what version it is running/compatible with

| Input     | Type   | Description                                                                | Optional |
|-----------|--------|----------------------------------------------------------------------------|---------:|
| 'auth'    | string | (Session ID) returns version information and extends the session if passed |      YES |
| 'version' | string | $version (API Version that the application understands)                    |      YES |

Returns `server` (Ampache version), `version` and `compatible`; a valid `auth` also returns `session_expire`.

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/ping.xml)

### url_to_song

This takes a url and returns the song object in question

| Input | Type   | Description                                                   | Optional |
|-------|--------|---------------------------------------------------------------|---------:|
| 'url' | string | Full Ampache URL from server, translates back into a song XML |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/url_to_song.xml)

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

Refer to the [Advanced Search](/api/api-advanced-search) page for details about creating searches.

* INPUTS
  * operator = (string) 'and'|'or' (whether to match one rule or all)
  * rule_1, rule_1_operator, rule_1_input (then `rule_2`, `rule_2_operator`, `rule_2_input`, etc) = rules sent as separate request parameters
  * type = (string) `song`, `album`, `artist` (default `song`). API3 can only return songs, albums or artists; any other type is returned as songs
  * random = (integer) `0`, `1` (random order of results; default to 0)
  * offset = (integer)
  * limit = (integer)

`search` is an alias of this method.

```URL
http://localhost/ampache/server/xml.server.php?action=advanced_search&auth=AUTH&type=song&operator=and&rule_1=title&rule_1_operator=0&rule_1_input=love
```

SONG

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/advanced_search%20\(song\).xml)

ARTIST

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/advanced_search%20\(artist\).xml)

ALBUM

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/advanced_search%20\(album\).xml)

### albums

This returns albums based on the provided search filters

| Input     | Type       | Description                                                                                        | Optional |
|-----------|------------|----------------------------------------------------------------------------------------------------|---------:|
| 'filter'  | string     | Value is Alpha Match for returned results, may be more than one letter/number                      |      YES |
| 'exact'   | boolean    | if true filter is exact rather then fuzzy                                                          |      YES |
| 'add'     | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'add' date newer than the specified date    |      YES |
| 'update'  | set_filter | ISO 8601 Date Format (2020-09-16) Find objects with an 'update' time newer than the specified date |      YES |
| 'offset'  | integer    | Return results starting from this index position                                                   |      YES |
| 'limit'   | integer    | Maximum number of results to return                                                                |      YES |
| 'include' | string     | `songs` (include child objects in the response)                                                    |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/albums.xml)

### album

This returns a single album based on the UID provided

| Input     | Type    | Description                                                                                                              | Optional |
|-----------|---------|--------------------------------------------------------------------------------------------------------------------------|---------:|
| 'filter'  | integer | UID of Album, returns album XML                                                                                          |       NO |
| 'include' | array   | Array specified using GET convention, can contain `songs` and will include the corresponding XML nested in the album XML |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/album.xml)

### album_songs

This returns the songs of a specified album

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of Album, returns song XML                   |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/album_songs.xml)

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
| 'include' | string     | `albums`, `songs` (include child objects in the response, comma separated)                         |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/artists.xml)

### artist

This returns a single artist based on the UID of said artist

| Input     | Type   | Description                                                                                                                           | Optional |
|-----------|--------|---------------------------------------------------------------------------------------------------------------------------------------|---------:|
| 'filter'  | string | UID of Artist, returns artist XML                                                                                                     |       NO |
| 'include' | array  | Array specified using GET convention, can contain `albums` or `songs` and will include the corresponding XML nested in the artist XML |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/artist.xml)

### artist_albums

This returns the albums of an artist

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of Artist, returns Album XML                 |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/artist_albums.xml)

### artist_songs

This returns the songs of the specified artist

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of Artist, returns Song XML                  |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/artist_songs.xml)

### followers

This gets a user's followers. Requires the `sociable` feature; returns an empty response when it is disabled.

| Input      | Type   | Description                                        | Optional |
|------------|--------|----------------------------------------------------|---------:|
| 'username' | string | Username of the user for who to get followers list |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/followers.xml)

### following

This get the user list followed by a user. Requires the `sociable` feature.

| Input      | Type   | Description                                         | Optional |
|------------|--------|-----------------------------------------------------|---------:|
| 'username' | string | (Username of the user for who to get following list |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/following.xml)

### friends_timeline

This get current user friends timeline. Requires the `sociable` feature.

| Input   | Type    | Description                         | Optional |
|---------|---------|-------------------------------------|---------:|
| 'limit' | integer | Maximum number of results to return |      YES |
| 'since' | integer | UNIXTIME()                          |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/friends_timeline.xml)

### last_shouts

This get the latest posted shouts. Requires the `sociable` feature. `limit` defaults to the server `popular_threshold` setting (10 unless changed), not 5000.

| Input      | Type    | Description                                       | Optional |
|------------|---------|---------------------------------------------------|---------:|
| 'username' | string  | Username of the user for who to get latest shouts |      YES |
| 'limit'    | integer | Maximum number of results to return               |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/last_shouts.xml)

### playlists

This returns playlists based on the specified filter

| Input    | Type    | Description                                                                   | Optional |
|----------|---------|-------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for returned results, may be more than one letter/number |      YES |
| 'exact'  | boolean | if true filter is exact rather then fuzzy                                     |      YES |
| 'offset' | integer | Return results starting from this index position                              |      YES |
| 'limit'  | integer | Maximum number of results to return                                           |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/playlists.xml)

### playlist

This returns a single playlist

| Input    | Type   | Description                           | Optional |
|----------|--------|---------------------------------------|---------:|
| 'filter' | string | UID of playlist, returns playlist XML |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/playlist.xml)

### playlist_songs

This returns the songs for a playlist. A `random` parameter is accepted but ignored; songs are always returned in playlist order.

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | string  | UID of Playlist, returns song XML                |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/playlist_songs.xml)

### playlist_create

This create a new playlist and return it. `type` defaults to `public`, and any value other than `private` or `public` is treated as `public`.

| Input  | Type   | Description                         | Optional |
|--------|--------|-------------------------------------|---------:|
| 'name' | string | Playlist name                       |       NO |
| 'type' | string | `public`, `private` (Playlist type) |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/playlist_create.xml)

### playlist_delete

This deletes a playlist. Returns `success`, or error 401 if you do not own the playlist.

| Input    | Type   | Description     | Optional |
|----------|--------|-----------------|---------:|
| 'filter' | string | UID of Playlist |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/playlist_delete.xml)

### playlist_add_song

This adds a song to a playlist. Returns `success`, or error 401 if you cannot edit the playlist.

| Input    | Type    | Description                    | Optional |
|----------|---------|--------------------------------|---------:|
| 'filter' | integer | UID of Playlist                |       NO |
| 'song'   | integer | UID of song to add to playlist |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/playlist_add_song.xml)

### playlist_remove_song

This remove a song from a playlist. Returns `success`, or error 401 if you cannot edit the playlist.

**NOTE** In API3 this function does not allow `song` parameters. A `clear` parameter is accepted but ignored; only the `track` is removed.

| Input    | Type    | Description                          | Optional |
|----------|---------|--------------------------------------|---------:|
| 'filter' | string  | UID of Playlist                      |       NO |
| 'track'  | integer | Track number to remove from playlist |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/playlist_remove_song.xml)

### rate

This rates a library item. Returns `success`, error 401 (`Wrong library item type.`) for an unknown type or id `0`, or error 404 if the item does not exist.

| Input    | Type    | Description                                                                                             | Optional |
|----------|---------|---------------------------------------------------------------------------------------------------------|---------:|
| 'type'   | string  | library item type, for example `song`, `album`, `artist`, `playlist`, `video`                           |       NO |
| 'id'     | string  | library item id                                                                                         |       NO |
| 'rating' | integer | rating between 0-5                                                                                      |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/rate.xml)

### search_songs

This searches the songs and returns... songs

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | string  | Text to find in any song field, returns song XML |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/search_songs.xml)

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

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/songs.xml)

### song

returns a single song

| Input    | Type    | Description                   | Optional |
|----------|---------|-------------------------------|---------:|
| 'filter' | integer | UID of Song, returns song XML |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/song.xml)

### stats

Get some items based on some simple search types and filters.

**NOTE** In API3 this function only returns albums. Any other `type` returns random albums (`limit` defaults to the server `popular_threshold` setting, 10 unless changed). When there are no results the response is empty.

When `username` is another user, that user must allow their recent activity to be shown or the response is empty.

| Input      | Type    | Description                                                      | Optional |
|------------|---------|------------------------------------------------------------------|---------:|
| 'type'     | string  | `newest`, `highest`, `frequent`, `recent`, `flagged`, `random`   |       NO |
| 'username' | string  | Show the stats of this user (needed for `recent` of one user).   |      YES |
| 'offset'   | integer | Return results starting from this index position                 |      YES |
| 'limit'    | integer | Maximum number of results to return                              |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/stats%20\(album\).xml)

### tags

This returns the tags (Genres) based on the specified filter

**NOTE** For API3 forward compatability, this function is also called with `genres`

| Input    | Type    | Description                                                                   | Optional |
|----------|---------|-------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for returned results, may be more than one letter/number |      YES |
| 'exact'  | boolean | if true filter is exact rather then fuzzy                                     |      YES |
| 'offset' | integer | Return results starting from this index position                              |      YES |
| 'limit'  | integer | Maximum number of results to return                                           |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/tags.xml)

### tag

This returns a single tag based on UID

**NOTE** For API3 forward compatability, this function is also called with `genre`

| Input    | Type    | Description                 | Optional |
|----------|---------|-----------------------------|---------:|
| 'filter' | integer | UID of tag, returns tag XML |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/tag.xml)

### tag_artists

This returns the artists associated with the tag in question as defined by the UID

**NOTE** For API3 forward compatability, this function is also called with `genre_artists`

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of tag, returns artist XML                   |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/tag_artists.xml)

### tag_albums

This returns the albums associated with the tag in question

**NOTE** For API3 forward compatability, this function is also called with `genre_albums`

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of tag, returns album XML                    |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/tag_albums.xml)

### tag_songs

returns the songs for this tag

**NOTE** For API3 forward compatability, this function is also called with `genre_songs`

| Input    | Type    | Description                                      | Optional |
|----------|---------|--------------------------------------------------|---------:|
| 'filter' | integer | UID of tag, returns song XML                     |       NO |
| 'offset' | integer | Return results starting from this index position |      YES |
| 'limit'  | integer | Maximum number of results to return              |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/tag_songs.xml)

### timeline

This gets a user's timeline. Requires the `sociable` feature, and the user must allow recent activity to be shown.

| Input      | Type    | Description                                       | Optional |
|------------|---------|---------------------------------------------------|---------:|
| 'username' | string  | Username of the user for whom to get the timeline |       NO |
| 'limit'    | integer | Maximum number of results to return               |      YES |
| 'since'    | integer | UNIXTIME()                                        |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/timeline.xml)

### toggle_follow

This follow/unfollow a user. Requires the `sociable` feature.

| Input      | Type   | Description                             | Optional |
|------------|--------|-----------------------------------------|---------:|
| 'username' | string | Username of the user to follow/unfollow |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/toggle_follow.xml)

### user

This gets a user's public information

| Input      | Type   | Description                                 | Optional |
|------------|--------|---------------------------------------------|---------:|
| 'username' | string | Username of the user for who to get details |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/user.xml)

### videos

This returns video objects!

| Input    | Type    | Description                                                                   | Optional |
|----------|---------|-------------------------------------------------------------------------------|---------:|
| 'filter' | string  | Value is Alpha Match for returned results, may be more than one letter/number |      YES |
| 'exact'  | boolean | if true filter is exact rather then fuzzy                                     |      YES |
| 'offset' | integer | Return results starting from this index position                              |      YES |
| 'limit'  | integer | Maximum number of results to return                                           |      YES |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/videos.xml)

### video

This returns a single video

| Input    | Type    | Description                     | Optional |
|----------|---------|---------------------------------|---------:|
| 'filter' | integer | UID of video, returns video XML |       NO |

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/video.xml)

## Control Methods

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

| Input    | Type    | Description                                 | Optional |
|----------|---------|---------------------------------------------|---------:|
| 'oid'    | integer | UID of Song object (needed for vote/devote) |      YES |
| 'method' | string  | `vote`, `devote`, `playlist`, `play`        |       NO |

`vote` and `devote` return the `method` and a `result`; `play` returns a `url`. An unknown `method` returns error 405, and an `oid` that is not a song returns error 400 (`Media Object Invalid or Not Specified`).

```XML
<root>
    <method><![CDATA[vote]]></method>
    <result><![CDATA[1]]></result>
</root>
```

[Example (vote)](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/democratic%20\(vote\).xml)

### localplay

This is for controlling localplay. The user needs the `localplay_level` access and a localplay controller must be configured and reachable.

| Input     | Type   | Description                    | Optional |
|-----------|--------|--------------------------------|---------:|
| 'command' | string | `next`, `prev`, `stop`, `play` |       NO |

* return (the element is named after the command you sent)

```XML
<root>
    <localplay>
        <command>
            <next><![CDATA[1]]></next>
        </command>
    </localplay>
</root>
```

Other commands, or a user without access, return an error (405 / 400).

[Example](https://raw.githubusercontent.com/ampache/python3-ampache/api3/docs/xml-responses/localplay.xml)
