---
title: "Python Client"
metaTitle: "Python Client"
description: "Use the Ampache API from python with python3-ampache"
---

`python3-ampache` is the python library for the Ampache API. It talks to any Ampache API release (3, 4, 5, 6 and 8) in XML or JSON, and it is the client the API test harness uses to capture the example responses on this site.

* Source and issues: [github.com/ampache/python3-ampache](https://github.com/ampache/python3-ampache)
* Package: [pypi.org/project/ampache](https://pypi.org/project/ampache/)
* Every function: the [Python Client Manual](/api/python-client-manual)

## Install

```bash
pip3 install -U ampache
```

## Connect

Once you connect with your passphrase or api key the url and auth token are stored, so later calls do not need them.

```python
import ampache
import sys
import time

ampache_connection = ampache.API()

# the library defaults to the newest API; call set_version() if your server runs an older one
ampache_connection.set_version('8.1.1')
ampache_connection.set_url('https://music.example.com')
ampache_connection.set_user('myusername')
ampache_connection.set_key('mypassword')

# password auth needs a timestamp to encrypt the key; an api key does not
session = ampache_connection.execute('handshake', {'timestamp': int(time.time())})
if not session:
    session = ampache_connection.execute('handshake')
if not session:
    sys.exit('Failed to connect to ' + ampache_connection.AMPACHE_URL)

artists = ampache_connection.execute('artists', {'limit': 10})
for artist_id in ampache_connection.get_id_list(artists, 'artist'):
    print('ID:', artist_id)
```

`execute()` takes an API action name and a dictionary of its parameters, so any method in the [JSON](/api/api-json-methods) or [XML](/api/api-xml-methods) method list can be called the same way. Each action also has a function of its own, listed in the manual.

## Keep your settings

The connection details can be saved to a json file and loaded again, so a script does not hold a password.

* `set_config_path()` picks the folder the config lives in
* `get_config()` loads it and sets the connection details
* `save_config()` writes the current details, including the session, so a script can reconnect to a session it already has

## Saved play queues

API 8.6.0 can keep the queue a client is playing so another client can pick it up. Saving again with the same `client` name replaces that queue, and an empty list clears it.

```python
# save the queue, naming the song being played and how far in it is
ampache_connection.play_queue_save(['12', '34', '56'], client='phone', name='Road trip', current=2, position=90)

# every saved queue, then the latest one or a named one
ampache_connection.play_queues()
ampache_connection.play_queue()
ampache_connection.play_queue('phone')
```

`play_queue_edit`, `play_queue_remove` and `play_queue_delete` rename a queue, drop one item, or delete the queue. Items of different types are written as `type:id`, for example `song:12` and `video:3`.

## Things to know

* The default `AMPACHE_VERSION` follows the newest API, so call `set_version()` when your server is older.
* HTTP error responses are returned rather than `False`; `set_return_http_errors(False)` restores the old behavior.
* `get_indexes`, `playlist_add_song`, `playlist_remove_song` and `user_update` still work. `index`, `playlist_add`, `playlist_remove` and `user_edit` are their replacements.
* The [changelog](https://github.com/ampache/python3-ampache/blob/api8/CHANGELOG.md) lists what each release changed, including parameter order changes in `users()`, `stream()`, `download()` and `get_indexes()`.

## Examples

Small scripts for scrobbling, playlists, genre and tag updates, and a command line client (`ampyche.py`) are in the [examples folder](https://github.com/ampache/python3-ampache/tree/api8/docs/examples).
