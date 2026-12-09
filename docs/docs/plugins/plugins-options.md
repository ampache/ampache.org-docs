---
title: "Plugin Options"
metaTitle: "Ampache Plugin Options"
description: "Every preference a plugin adds and what it means"
---

## Plugin Options

Installing a plugin adds one or more **preferences**.
This page explains what each of those options means, its default value, and who can change it.

For what each plugin does and how to install it, see [Ampache Plugins](/docs/plugins).

## Where the options live

Once a plugin is installed its options appear under the **Plugins** section of a preferences page.

* **Per-user options** are set by each user under their own **Preferences → Plugins**. Every user chooses their own value.
* **Server options** (API keys and service URLs) are set once under **Admin → Server → Preferences → Plugins** and apply to the whole installation.

The **Set by** column below is the lowest access level allowed to change the option:

| Set by          | Meaning                                                 |
|-----------------|---------------------------------------------------------|
| Each user       | Every user sets their own value (`user`)                |
| Content manager | Content managers and administrators (`content_manager`) |
| Manager         | Managers and administrators (`manager`)                 |
| Admin           | Administrators only (`admin`)                           |

![image](/img/1305249/627485392-b18e3401-9b13-4fa9-9238-27b3d4175b91.png)

Several plugins have **no options** and simply work once installed: Bluesky, Facebook, Mastodon, Twitter, Gravatar, Libravatar and ChartLyrics.

## Homepage Plugins

All homepage options are set by each user.

Every homepage plugin shares a **Plugin CSS order** option (`*_order`, default `0`).
The homepage lays its enabled sections out with the CSS `order` property, and this number is that value: lower numbers appear first.
`0` is a special case that leaves the section in its default position, so while every section stays at `0` they keep their built-in order.
To rearrange them, give the sections distinct positive numbers — for example set **Shout Home** to `1` and **Catalog Favorites** to `2` to put the shoutbox above your favorites.

### Catalog Favorites

| Preference             | Default | Set by    | Meaning                                              |
|------------------------|---------|-----------|------------------------------------------------------|
| `catalogfav_max_items` | `5`     | Each user | How many favorite songs to show.                     |
| `catalogfav_gridview`  | Off     | Each user | Show the favorites as an art grid instead of a list. |
| `catalogfav_compact`   | Off     | Each user | Use compact media rows to fit more in less space.    |
| `catalogfav_order`     | `0`     | Each user | CSS order of this section (see above).               |

### Friends Timeline

| Preference      | Default | Set by    | Meaning                                |
|-----------------|---------|-----------|----------------------------------------|
| `ftl_max_items` | `5`     | Each user | How many timeline entries to show.     |
| `ftl_order`     | `0`     | Each user | CSS order of this section (see above). |

### Home Dashboard

| Preference           | Default | Set by    | Meaning                                                                |
|----------------------|---------|-----------|------------------------------------------------------------------------|
| `homedash_max_items` | `6`     | Each user | How many albums each enabled dashboard section shows.                  |
| `homedash_random`    | On      | Each user | Show a **Random** section (random albums).                             |
| `homedash_newest`    | Off     | Each user | Show a **Newest** section (albums most recently added to the library). |
| `homedash_recent`    | Off     | Each user | Show a **Recent** section (albums played recently).                    |
| `homedash_trending`  | On      | Each user | Show a **Trending** section (the most-played albums across all users). |
| `homedash_popular`   | Off     | Each user | Show a **Popular** section (your own most-played albums).              |
| `homedash_order`     | `0`     | Each user | CSS order of this section (see above).                                 |

### Personal Favorites

| Preference              | Default   | Set by    | Meaning                                                                                                                          |
|-------------------------|-----------|-----------|----------------------------------------------------------------------------------------------------------------------------------|
| `personalfav_display`   | Off       | Each user | Show your favorite lists on the homepage.                                                                                        |
| `personalfav_playlist`  | _(empty)_ | Each user | Playlists to feature, as a comma-separated list of playlist ids (for example `3,7`). The id is the number in the playlist's URL. |
| `personalfav_smartlist` | _(empty)_ | Each user | Smartlists to feature, as a comma-separated list of smartlist ids.                                                               |
| `personalfav_order`     | `0`       | Each user | CSS order of this section (see above).                                                                                           |

### RSSView

| Preference          | Default   | Set by    | Meaning                                |
|---------------------|-----------|-----------|----------------------------------------|
| `rssview_feed_url`  | _(empty)_ | Each user | The RSS feed to read items from.       |
| `rssview_max_items` | `5`       | Each user | How many feed items to show.           |
| `rssview_order`     | `0`       | Each user | CSS order of this section (see above). |

### Shout Home

| Preference            | Default | Set by    | Meaning                                |
|-----------------------|---------|-----------|----------------------------------------|
| `shouthome_max_items` | `5`     | Each user | How many recent shouts to show.        |
| `shouthome_order`     | `0`     | Each user | CSS order of this section (see above). |

## Metadata Plugins

These look up art and tag information from an external service, so they need service credentials set once for the server.

### Amazon

| Preference                         | Default                         | Set by  | Meaning                                        |
|------------------------------------|---------------------------------|---------|------------------------------------------------|
| `amazon_base_url`                  | `http://webservices.amazon.com` | Manager | The Amazon web-service endpoint to query.      |
| `amazon_max_results_pages`         | `1`                             | Manager | How many pages of results to fetch per search. |
| `amazon_developer_public_key`      | _(empty)_                       | Manager | Your Amazon Access Key ID.                     |
| `amazon_developer_private_api_key` | _(empty)_                       | Manager | Your Amazon Secret Access Key.                 |
| `amazon_developer_associate_tag`   | _(empty)_                       | Manager | Your Amazon associate tag.                     |

### Discogs

| Preference               | Default   | Set by  | Meaning                       |
|--------------------------|-----------|---------|-------------------------------|
| `discogs_api_key`        | _(empty)_ | Manager | Your Discogs consumer key.    |
| `discogs_secret_api_key` | _(empty)_ | Manager | Your Discogs consumer secret. |

### MusicBrainz

| Preference          | Default | Set by    | Meaning                                                                           |
|---------------------|---------|-----------|-----------------------------------------------------------------------------------|
| `mb_overwrite_name` | Off     | Each user | Overwrite artist names that match a MusicBrainz id with the MusicBrainz spelling. |

### TheAudioDb

| Preference            | Default             | Set by    | Meaning                                                                                     |
|-----------------------|---------------------|-----------|---------------------------------------------------------------------------------------------|
| `tadb_api_key`        | _(shared demo key)_ | Manager   | Your TheAudioDb API key. Replace the bundled shared key with your own for reliable lookups. |
| `tadb_overwrite_name` | Off                 | Each user | Overwrite artist names that match a MusicBrainz id with the TheAudioDb spelling.            |

## Lyric Plugins

### LrcLib

| Preference        | Default   | Set by  | Meaning                                        |
|-------------------|-----------|---------|------------------------------------------------|
| `lrclib_site_url` | _(empty)_ | Manager | The URL of an LrcLib-compatible lyrics server. |

### Lyrist Lyrics

| Preference       | Default   | Set by    | Meaning                                  |
|------------------|-----------|-----------|------------------------------------------|
| `lyrist_api_url` | _(empty)_ | Each user | The URL of the Lyrist instance to query. |

## Statistic Plugins

Analytics keys are set once by an administrator.

### GoogleAnalytics

| Preference                    | Default   | Set by | Meaning                            |
|-------------------------------|-----------|--------|------------------------------------|
| `googleanalytics_tracking_id` | _(empty)_ | Admin  | Your Google Analytics tracking id. |

### Matomo

| Preference       | Default                    | Set by | Meaning                              |
|------------------|----------------------------|--------|--------------------------------------|
| `matomo_site_id` | `1`                        | Admin  | The Matomo site id to report to.     |
| `matomo_url`     | _your web path_ `/matomo/` | Admin  | The URL of your Matomo installation. |

### Piwik

| Preference      | Default                   | Set by | Meaning                             |
|-----------------|---------------------------|--------|-------------------------------------|
| `piwik_site_id` | `1`                       | Admin  | The Piwik site id to report to.     |
| `piwik_url`     | _your web path_ `/piwik/` | Admin  | The URL of your Piwik installation. |

## Scrobble Plugins

Last.FM and Libre.FM connect through a grant link: open the **Grant URL** shown in your preferences to authorize Ampache, and the matching challenge/session value is then stored for you automatically.

### Last.FM

| Preference          | Default   | Set by    | Meaning                                                      |
|---------------------|-----------|-----------|--------------------------------------------------------------|
| `lastfm_grant_link` | _(empty)_ | Each user | The authorization link used to connect your Last.FM account. |

### Libre.FM

| Preference           | Default   | Set by    | Meaning                                                       |
|----------------------|-----------|-----------|---------------------------------------------------------------|
| `librefm_grant_link` | _(empty)_ | Each user | The authorization link used to connect your Libre.FM account. |

### ListenBrainz

| Preference             | Default                | Set by    | Meaning                                                                        |
|------------------------|------------------------|-----------|--------------------------------------------------------------------------------|
| `listenbrainz_token`   | _(empty)_              | Each user | Your ListenBrainz user token.                                                  |
| `listenbrainz_api_url` | `api.listenbrainz.org` | Each user | The ListenBrainz API host to submit to (change it to use a compatible server). |

## Rating Plugins

### RatingMatch

RatingMatch does two independent things, and you can use either or both.

**1. Match a song's rating up to its album and artist.**
When you rate a song at least **Minimum star rating to match** (`ratingmatch_stars`) stars, the plugin raises that song's album and each of its artists to the same rating.
It only ever raises a rating, never lowers one, so a higher existing album/artist rating is left alone.
Set the value to `0` to turn this off.
The matching **When you love a track…** option (`ratingmatch_flags`) does the same thing for flags: flagging (loving) a song also flags its album and artists.

**2. Auto-rate and auto-flag songs from your own play and skip counts.**
The five **star rules** and the **flag rule** watch how many times *you* have played or skipped a song and apply a rating (or a flag) automatically once a rule is met.
A song you have already rated yourself is never touched, so your own ratings always win.

**How a rule is written.**
Each rule is `plays,skips` — the play count first, then the skip count (a single number is treated as the play count alone).
Ampache counts your own plays and skips of the song and matches like this:

| Rule   | Reads as                | Matches once you have…                                    |
|--------|-------------------------|-----------------------------------------------------------|
| `10`   | 10 plays, skips ignored | played it 10 or more times                                |
| `10,0` | 10 plays, skips ignored | played it 10 or more times                                |
| `0,10` | 10 skips, plays ignored | skipped it 10 or more times                               |
| `10,1` | 10 plays **and** 1 skip | both played it 10+ times **and** skipped it at least once |
| `1,10` | 1 play **and** 10 skips | both played it at least once **and** skipped it 10+ times |

A zero on either side means "ignore this side"; two non-zero numbers mean **both** thresholds must be reached.

When more than one star rule matches, the highest matching star wins.
A typical setup puts an easy threshold on a low star and a harder one on a high star — for example `5` on the 3-star rule and `25` on the 5-star rule — so a song creeps up to 5 stars the more you play it.
The flag rule uses the same `plays,skips` format to automatically "love" a song.

| Preference                                          | Default   | Set by    | Meaning                                                                                             |
|-----------------------------------------------------|-----------|-----------|-----------------------------------------------------------------------------------------------------|
| `ratingmatch_stars`                                 | `0`       | Each user | Rate a song at least this many stars to also raise its album and artist to match (`0` disables it). |
| `ratingmatch_flags`                                 | Off       | Each user | When you love a song, also flag its album and artists.                                              |
| `ratingmatch_star1_rule` … `ratingmatch_star5_rule` | _(empty)_ | Each user | Auto-rating rules in `plays,skips` form; the highest matching star is applied.                      |
| `ratingmatch_flag_rule`                             | _(empty)_ | Each user | Auto-flag ("love") rule in `plays,skips` form.                                                      |
| `ratingmatch_write_tags`                            | Off       | Each user | Write ratings back to the file tags when they change.                                               |

## Shortener Plugins

### Bit.ly

| Preference         | Default   | Set by  | Meaning                                      |
|--------------------|-----------|---------|----------------------------------------------|
| `bitly_token`      | _(empty)_ | Manager | Your Bit.ly access token.                    |
| `bitly_group_guid` | _(empty)_ | Manager | The Bit.ly group GUID to create links under. |

### YOURLS

| Preference       | Default   | Set by  | Meaning                                                             |
|------------------|-----------|---------|---------------------------------------------------------------------|
| `yourls_domain`  | _(empty)_ | Manager | The domain name of your YOURLS installation.                        |
| `yourls_use_idn` | Off       | Manager | Encode internationalised domain names (IDN) in the shortened links. |
| `yourls_api_key` | _(empty)_ | Manager | Your YOURLS API signature token.                                    |

## Slideshow Plugins

### Flickr

| Preference       | Default   | Set by  | Meaning                                           |
|------------------|-----------|---------|---------------------------------------------------|
| `flickr_api_key` | _(empty)_ | Manager | Your Flickr API key, used to fetch artist photos. |

## Stream Control Plugins

Enforce a per-user streaming limit measured over a rolling history window: Ampache adds up the last _N_ days of activity and blocks new streams once the maximum is passed.
A maximum below `0` (for example `-1`) means unlimited.

Each plugin also has an `_ip_max` preference. It caps the same rolling window by **source IP** instead of by account, and only applies to a stream played through a public share link — a visitor who isn't logged in has no account of their own to cap, so Ampache falls back to limiting the IP they're streaming from. A direct, logged-in stream is never capped by IP, only by its own account's limit above. The per-IP count is kept in its own small table, separate from a user's play history and stats, so it never shows up in "recently played" or any report; it is cleaned up automatically, and nothing is tracked there at all unless at least one `_ip_max` is actually set below its unlimited default.

### Stream Bandwidth

| Preference                        | Default | Set by          | Meaning                                                                                            |
|-----------------------------------|---------|-----------------|----------------------------------------------------------------------------------------------------|
| `stream_control_bandwidth_max`    | `1024`  | Content manager | Maximum bandwidth in **MB** allowed over the history window (the default `1024` is 1 GB).          |
| `stream_control_bandwidth_days`   | `30`    | Content manager | The history window, in days, the limit is measured over.                                           |
| `stream_control_bandwidth_ip_max` | `-1`    | Content manager | Maximum bandwidth in **MB** allowed from one source IP over the history window, for public shares. |

### Stream Hits

| Preference                   | Default | Set by          | Meaning                                                                  |
|------------------------------|---------|-----------------|--------------------------------------------------------------------------|
| `stream_control_hits_max`    | `-1`    | Content manager | Maximum number of streams allowed over the history window.               |
| `stream_control_hits_days`   | `30`    | Content manager | The history window, in days, the limit is measured over.                 |
| `stream_control_hits_ip_max` | `-1`    | Content manager | Maximum number of streams allowed from one source IP, for public shares. |

### Stream Time

| Preference                   | Default | Set by          | Meaning                                                                  |
|------------------------------|---------|-----------------|--------------------------------------------------------------------------|
| `stream_control_time_max`    | `-1`    | Content manager | Maximum listening time in minutes allowed over the history window.       |
| `stream_control_time_days`   | `30`    | Content manager | The history window, in days, the limit is measured over.                 |
| `stream_control_time_ip_max` | `-1`    | Content manager | Maximum listening time in minutes from one source IP, for public shares. |

## Wanted Plugins

### Headphones

| Preference           | Default   | Set by    | Meaning                                  |
|----------------------|-----------|-----------|------------------------------------------|
| `headphones_api_url` | _(empty)_ | Each user | The URL of your Headphones installation. |
| `headphones_api_key` | _(empty)_ | Each user | Your Headphones API key.                 |

### slskd

This plugin talks to [slskd](https://github.com/slskd/slskd), a headless Soulseek client with a REST API. It does not work with the official Soulseek desktop clients or Nicotine+, which have no API. Only slskd is supported.

| Preference         | Default   | Set by    | Meaning                                                                     |
|--------------------|-----------|-----------|-----------------------------------------------------------------------------|
| `slsk_url`         | _(empty)_ | Manager   | The address of your slskd server, such as `http://localhost:5030`.          |
| `slsk_api_key`     | _(empty)_ | Manager   | An API key created in slskd.                                                |
| `slsk_prefer_flac` | `1`       | Each user | Try FLAC folders first, then MP3. Turn it off to prefer MP3 and save space. |

The plugin does nothing for a user until both the URL and the API key are set.

For each accepted album the plugin searches slskd and picks one folder. It looks at:

* The **track count** MusicBrainz lists for the release. A folder with the wrong number of tracks is not used.
* The **path**, which has to name the album, and the **artist**.
* **Multi-disc** folders, which are joined, so `CD1` and `CD2` count as one album.

When the first search finds nothing it tries again with plainer text. If MusicBrainz has not told Ampache the track count yet, the album waits for it. Without a track count a folder has to name the artist and hold at least four files, so singles are never taken for an album.

Downloads stay in slskd's own downloads folder. Point a catalog at that folder, and once a catalog update adds the album it leaves the wanted list.

The cron command `plugin:slskd:process` does the searching and follows the downloads, and tells the person who asked how it ended. A mixed or incomplete album is flagged in that message.

To see why a folder was or was not chosen, without downloading anything, run the search by hand.

```shell
php bin/cli plugin:slskd:search "Some Artist" "Some Album"
php bin/cli plugin:slskd:search "Some Artist" "Some Album" -m RELEASE_GROUP_ID
```

| Option           | Meaning                                                                 |
|------------------|-------------------------------------------------------------------------|
| `-m`, `--mbid`   | The MusicBrainz release group id, so folders are judged by track count. |
| `-s`, `--search` | Search text to send to slskd instead of the artist and album.           |
| `-u`, `--user`   | Use the slskd settings of this username.                                |
| `-l`, `--limit`  | Most folders to list, `0` for all. Default 15.                          |

Each folder is listed with its user, path, file count, format and a verdict that says why it was used or not. See [Wanted Albums](/docs/configuration/wanted) for the whole flow.

## Geolocation Plugins

### GoogleMaps

| Preference      | Default   | Set by  | Meaning                                                |
|-----------------|-----------|---------|--------------------------------------------------------|
| `gmaps_api_key` | _(empty)_ | Manager | Your Google Maps API key, used to show user locations. |

## Song Preview Plugins

### iTunes and Deezer

Neither preview plugin has any preferences; both use a public search api that needs no key or account.

## User Plugins

### Paypal

| Preference             | Default   | Set by    | Meaning                                             |
|------------------------|-----------|-----------|-----------------------------------------------------|
| `paypal_business`      | _(empty)_ | Each user | Your PayPal ID (the account donations are sent to). |
| `paypal_currency_code` | `USD`     | Each user | The currency code used for the donation button.     |
