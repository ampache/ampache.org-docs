---
title: "Standards"
metaTitle: "Standards"
description: "API documentation"
---

## API Standards

These are the rules every API8 response follows, why they exist, and the exceptions that are known and kept.

API8 is intended to be the stable API for several years as is now marked as final.

An Ampache API marked as final must follow these rules:

* An existing method **never** changes what it already does. It can gain optional parameters and extra response fields.
* A response field is never renamed, retyped, moved into a different shape or removed.
* Error codes and the order errors are checked in do not change.
* A deprecated parameter or method keeps working. The replacement is added beside it.
* Anything that cannot be fixed without breaking a client waits for the net major release (API9) and is listed under [Known exceptions](#known-exceptions).

API3 to API6 are already frozen. Nothing in this document changes how they answer.

## Rules regarding objects and data

* ID is a string for all objects, in every format.
* Everything that has an ID should include this in the response.
* All other integers are cast to int
* Same thing for doubles
* Booleans are `true`/`false` in JSON and `0`/`1` in XML.
* null and empty values may be returned. (for example XML will always return an object but it may not have any value)

**Why?** A client can key a map on `id` without checking its type, and a numeric field is always safe to do math on.

These rules are checked, not just written down. `Api8StandardsTest` reads the OpenAPI spec and fails when an id is not a string,
a date is the wrong format, a list lacks `total_count` or `md5`, or a single item is a list. The spec is itself checked against a live server by
`verify_openapi_shapes.py`, and the XML builders against the JSON ones by `verify_live_xml.py`. An exception to the id, date, list or single-item rules is an allowlist
entry in that test, so adding one means editing both.

## Rules regarding lists and single items

This is the rule that matters most for client authors.

* A **list** is an object with `total_count`, `md5` and one key named for the type: `{"total_count": 2, "md5": "...", "song": [...]}`.
* A **single item** is the item itself, a flat object: `{"id": "1", "name": "..."}`. It is never a list of one, it is not wrapped in a key, and it has no `total_count` or `md5`.
* `total_count` is the size of the whole result before `limit` and `offset` are applied. It is never the size of the library. JSON and XML report the same number.
* `md5` is a hash of the ids in the result. JSON and XML use the same ids.
* Lists accept `limit` and `offset`. The default limit is 5000. A negative `limit` or `offset` is ignored.
* A list with nothing in it is still a list, with `total_count` 0.
* `users`, `now_playing`, `timeline`, `last_shouts`, `democratic`, `following`, `followers`, `index` and the preference lists carry `total_count` and `md5` like any other list.
* A few lists are still bare, with no `total_count` or `md5`: `sonic_match`, `search_rules` and `localplay_songs`. They are lists of records rather than library objects.

**Why?** A single item and a list used to need different parsing for every type. With one rule a client has one code path for reading a list and one for reading an item.

**XML** follows the same split. A list is `<total_count>`, `<md5>`, then repeated type elements. A single item is just the element. Both are inside `<root>`.

## XML attributes and elements

* Any object that has an ID will add that as an attribute to the response
* All other information is to be returned as an element

```XML
<album id="2">
    <name><![CDATA[Colorsmoke EP]]></name>
</album>
```

The exception to this is for success & error messages which return a code attribute.

```XML
<success code="1"><![CDATA[successfully updated: temp_user]]></success>
```

The message is also not an element.

```XML
<error code="400"><![CDATA[User does not have access to this function]]></error>
```

## Rules regarding dates

There are 2 date formats used in the API:

* [Unix epoch time](https://www.php.net/manual/en/function.time.php) (e.g. 1629345129)
* [ISO 8601 date](https://www.iso.org/iso-8601-date-and-time-format.html) (e.g. 2004-02-12T15:19:21+00:00)

The Ampache handshake method returns dates in ISO 8601

```JSON
{
    "session_expire": "2021-08-20T12:20:26+10:00",
    "update": "2021-07-21T12:51:36+10:00",
    "add": "2021-08-03T10:04:14+10:00",
    "clean": "2021-08-03T10:05:54+10:00",
}
```

Podcasts, Podcast Episodes and Videos also return ISO dates for the following fields

* podcast object "build_date" and "sync_date"
* podcast_episode object "pubdate" and "last_played"
* video object "last_played"

```JSON
{
    "build_date": "1970-01-01T10:00:00+10:00",
    "sync_date": "2021-08-20T11:08:30+10:00",
    "podcast_episode": [
        {
            "pubdate": "2021-08-17T23:00:00+10:00",
        }
    ]
}
```

All remaining Ampache dates should be returned as an integer using Unix epoch time

```JSON
{
    "last_add": 1627949046,
    "last_clean": 1627949154,
    "last_update": 1626835896
}
```

## Rules regarding errors and access

* Every method checks the caller's access level first, then validates the parameters, then looks anything up.
  A caller who may not use a method is refused before they learn whether an object exists.
* A missing required parameter answers `4710`. An unknown id answers `4704`.
* A failure is never an empty `200`. See [Errors](/api/api-errors) for the codes.
* An object a user is not allowed to see reports not found rather than access denied (collections work this way).
* API8 maps an error onto an HTTP status as well as the error body. API3 to API6 always answer `200`.

*Why:* checking access first stops a method leaking which ids exist, and one validation order means one set of error codes to handle.

## Decisions

These are choices that were made on purpose. Each one is kept, so a client can rely on it.

### Requests and parameters

* **The REST path wins.** In a REST request the values in the path (`version`, `action`, `type`, `filter`, `catalog`) replace any query or body parameter of the same name. A query string cannot redirect a path.
* **A bad value is passed through.** Unless a parameter is a required type, an unknown `sort`, `cond`, `mode` or an odd `limit` is accepted, not refused. Ampache only rejects input that would break the request.
* **REST verbs are not enforced.** A `GET` may reach a method that is documented as `POST`. This keeps older clients working, and a stricter check may come in a later version.
* **Usernames can be numbers.** A user may be named `2`. `username` always means a name. `filter` is read as an id first, so send `username` to look up a number-named account.
* **Aliases keep working until API9.** `podcast_update` (for `update_podcast`), `catalog_create` (for `catalog_add`) and `playlist_remove_song` (for `playlist_remove`) are still accepted, and all three are removed in API9.

### Responses

* **A missing item is a 404 on API8.** A `bookmark`, `share` or art that does not exist, or one the caller may not see, answers `4704` and HTTP `404`. API6 and older keep answering `200`.
* **`user_create` returns the user.** API8 answers with the new user object, and no `success` message. API6 still answers `success`.
* **Total counts are the result size.** `collection_items` does not report a total for the whole collection, because a collection is a mixed ordered list.
* **Smartlist ids are kept.** A smartlist is addressed as `smart_N` in lists and `N` in the smartlist methods. `search` and `smartlist` are both accepted as its type.
* **Play queues use a numeric id.** A queue can also be addressed by the name of the client that saved it.
* **Following and followers are user lists.** They accept the user `cond` and `sort` values plus `follow_date`. Disabled accounts are hidden from everyone but an admin.

### Access

* **Guests are real accounts.** A guest has a username and password at level 5. Paths and objects are not hidden from a guest because of that level.
* **API access is an admin setting.** An administrator can turn the API off for an account with `api_force_version` set to `-1`. The account then answers HTTP `403`. Turning off a version with `api_enable_N` is a user preference, and an administrator can raise its level to stop users changing it.
* **QuickConnect `version` is the API version.** `quickconnect_initiate` reads the client's own version from `app_version`.

## Rules for changing the API

* New methods are added to API8 only. Older versions never gain a method.
* A new object type gets its own version-scoped lists. It is never appended to a type list that API5 and API6 also use,
  because an older version cannot render it. `album_disk` is the pattern to copy.
* A new parameter is optional and its default is the old behavior.
* A new response field may appear in an object. Clients must ignore fields they do not know.
* A deprecation names the replacement and says the old form still works. A removal version is only written down when removal
  is decided. `playlist_remove_song`, `podcast_update`, `catalog_create` and the `filter` replacements for `catalog`, `id`, `username`, `url` and `oid`,
  and `object_type` for `type`, are the ones decided for **API9**.
* Every parameter and response a method has is documented in the OpenAPI spec and the method reference. Both are generated
  and checked, so the docs cannot drift from the code.

## Known exceptions

These are where API8 does not follow the rules above. Each is kept on purpose because fixing it would change a response
that clients already read. They are the first things to fix in API9.

| Where                                                                                      | What is different                                                                                      | Rule it breaks                        | Why it stays                                                                                |
|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------|---------------------------------------------------------------------------------------------|
| `bookmark`, `get_bookmark`, `bookmarks`, `bookmark_create`, `bookmark_edit` with `include` | The included `song`, `podcast_episode` or `video` is a one-element list inside the bookmark            | A single item is a flat object        | Clients read it as a list today, so changing it breaks them                                 |
| `collection_items`, `playlist_folder_items`                                                | The container is wrapped in its own key (`{"collection": {...}}`) and its members are under `contents` | A single item is not wrapped in a key | The members are a mixed, ordered list that a flat object cannot hold                        |
| `deleted_songs`, `deleted_videos`, `deleted_podcast_episodes`                              | Each item has its own `total_count`, which is its play count                                           | `total_count` only describes a list   | It is the stored play count and has always been there                                       |
| `localplay_songs`                                                                          | `id` is an integer                                                                                     | ID is a string                        | It is the position in the playlist, not an object id                                        |
| `collection_items`                                                                         | Each member's `track_id` is an integer                                                                 | ID is a string                        | It is the membership row, and `collection_remove` and `collection_edit` take it as a number |
| Handshake and `ping` `session_expire`                                                      | `0` for a perpetual session, an ISO date otherwise                                                     | A date is one format                  | A perpetual session never expires, so there is no date to give                              |
| `song_tags` and other tag metadata maps                                                    | Values are strings, including numbers                                                                  | Other integers are cast to int        | The names and values are whatever the file tags hold                                        |
| Deprecated parameters (`catalog`, `id`, `username`, `url`, `oid`, `type`)                  | Still accepted next to `filter` and `object_type`                                                      | n/a                                   | Nothing is removed before API9                                                              |

## History

### Tag is being renamed into Genre

Ampache 5.0.0 renamed all tag objects into genre and removed the old genre element from the object.

### Genre will provide a genre ID as well as the name

```XML
<genre id="20">
    <name><![CDATA[Metal]]></name>
</genre>
<genre id="37">
    <name><![CDATA[Hard Rock]]></name>
</genre>
```

```JSON
        "genre": [
            {
                "id": "4",
                "name": "Electronic"
            },
            {
                "id": "77",
                "name": "Experimental"
            }
        ],
```

### Remove spaces from advanced_search rule names. (Backwards compatible with old names)

These rules have been changed to make sure everything has no spaces.
The backward compatible names were **removed** in Ampache 5.0.0

* 'has image' => 'has_image'
* 'image height' => 'image_height'
* 'image width' => 'image_width'
* 'filename' => 'file' (Video search)
