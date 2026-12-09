---
title: "Wanted Albums"
metaTitle: "Wanted Albums"
description: "Find the albums you are missing, ask for them and have a plugin fetch them"
---

## Wanted Albums

The wanted list is Ampache's list of albums you do not have yet. You look an artist up on MusicBrainz, see everything they released, ask for the albums you want, and a plugin such as [slskd or Headphones](/docs/plugins/plugins#wanted-plugins) goes and gets them.

The whole path from a name to a download:

1. **Find the artist** by name with the *Missing Artists* search.
2. **See their releases** and pick the types you care about.
3. **Add them to the wanted list**, or let a scan add them for your favorite artists.
4. A manager **accepts** them, or they are accepted for you automatically.
5. A **wanted plugin** searches for and downloads each accepted album.
6. Once a catalog update adds the album to your library it leaves the list, and you get a **notification**.

## Turn it on

Wanted is off by default. Set these in `config/ampache.cfg.php`.

| Setting              | Default                      | Meaning                                                                                            |
|----------------------|------------------------------|----------------------------------------------------------------------------------------------------|
| `wanted`             | `"false"`                    | Turns the wanted list on. Without it there is no Missing Artists search and no Wanted Albums page. |
| `wanted_types`       | `"album,single,ep,official"` | The release types a scan asks for. See [Release types](#release-types).                            |
| `wanted_auto_accept` | `"false"`                    | Accept every request as it is made, so no manager has to agree first.                              |

```conf
wanted = "true"
wanted_types = "album,ep"
wanted_auto_accept = "true"
```

Ampache needs to reach `musicbrainz.org` to list releases. Everything it learns is kept for a week, so looking at the same artist again does not ask MusicBrainz again. If MusicBrainz is busy or unreachable Ampache shows the last answer it kept instead of an empty list.

## Find an artist

Pick **Missing Artists** in the search type list of the top search bar, type a name and search. Ampache asks MusicBrainz and lists the artists it knows with that name.

Artists that share a name are told apart by MusicBrainz's own note beside each one, such as *Swedish metal band*, so check it before you open one.

Open the artist you meant. If you already own them you go to their normal page instead, where the **Missing albums** link lists the same releases.

## See the releases

An artist's page lists **every** release MusicBrainz knows for them, whatever its type, with a **Type** column so you can tell them apart:

| Type           | What it is                       |
|----------------|----------------------------------|
| `Album`        | A studio album                   |
| `EP`           | An extended play                 |
| `Single`       | A single                         |
| `Album + Live` | An album with a secondary type   |
| `Compilation`  | A collection of earlier releases |

Releases you already own are left out. The type is kept with each wanted album, so it shows in the Wanted Albums list as well.

Press **Add to wanted list** on the ones you want.

## The Wanted Albums list

**Wanted Albums** in the account section of your preferences sidebar lists the albums you asked for. **Wanted** under Information in the home sidebar lists the whole wanted list for a manager, and your own albums for anyone else.

| Column     | Meaning                                                          |
|------------|------------------------------------------------------------------|
| Album      | The release. The link opens its page on the missing albums list. |
| Artist     | The artist, linked to their page when you own them.              |
| Type       | The MusicBrainz release type.                                    |
| Year       | The year of its first release.                                   |
| User       | Who asked for it.                                                |
| Status     | `Pending`, `Accepted` or `Ignored`.                              |
| Date Added | When it was asked for.                                           |

The buttons on a row depend on who you are.

| Button  | Who                                                           | What it does                                                                              |
|---------|---------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Accept  | Manager                                                       | Agrees to the request and hands the album to the wanted plugins.                          |
| Ignore  | Manager                                                       | Keeps the album on the list but stops it being fetched. Use it for albums you never want. |
| Restore | Manager                                                       | Puts an ignored album back to pending.                                                    |
| Remove  | Manager, or the person who asked while it is not yet accepted | Takes the album off the list.                                                             |

`wanted:clean` ignores albums you added to your library some other way, so the list does not keep asking for what you have.

## Scan your favorite artists

Rather than add albums one by one, mark the artists you love as favorites and let a scan do it. For each user, `wanted:scan` goes through their favorite artists, lists the releases of the types in `wanted_types` that are not in the library, adds them to that user's wanted list and accepts them. The wanted plugins then start fetching.

```shell
php bin/cli wanted:scan
php bin/cli wanted:scan -u username
```

Nothing is searched or downloaded by the scan itself. It only fills the list and hands the albums on. You are told what was added, see [Notifications](#notifications).

### Release types

`wanted_types` takes a comma separated list from `album`, `compilation`, `single`, `ep`, `live`, `remix` and `promotion`. A release is asked for when its main type and **all** of its secondary types are in the list.

| `wanted_types`      | `Album` | `Single` | `Album + Live` | `Album + Compilation` |
|---------------------|---------|----------|----------------|-----------------------|
| `album`             | yes     | no       | no             | no                    |
| `album,single`      | yes     | yes      | no             | no                    |
| `album,live`        | yes     | no       | yes            | no                    |
| `album,compilation` | yes     | no       | no             | yes                   |

`official` appears in the example config but is not a MusicBrainz type, so it has no effect.

The artist page always shows every type. `wanted_types` only decides what a scan picks, so you can still add a single by hand.

## Fetching the albums

A wanted plugin is told about each album when it is accepted.

* **slskd** uses your [slskd](https://github.com/slskd/slskd) server, a headless Soulseek client and the only one supported, to pick the best folder and download it. See the [plugin options](/docs/plugins/plugins-options#slskd).
* **Headphones** hands the album to your Headphones server.

Searching and following a download takes time, so a plugin finishes the work from a command run by cron. For slskd that is `plugin:slskd:process`.

## Notifications

When something happens to your wanted albums, Ampache tells you. Choose how in **Preferences → Options → Feature → Wanted Notification Method**.

| Choice                    | What you get                                                     |
|---------------------------|------------------------------------------------------------------|
| Private message           | A message from yourself in your inbox                            |
| Email                     | An email, which needs mail set up and an address on your account |
| Private message and email | Both                                                             |

An email that cannot be sent falls back to a private message, so a notification is never lost.

You are told when a scan adds albums for you and when a download finishes, fails or finds nothing. Any installed **notify plugin** that you have set up is told as well, so a message can also reach a chat service or a push app. See [Writing Plugins](/docs/plugins/writing-plugins#notifications) to make one.

## Cron

Run these from cron on the server, as the web user. A good order is to scan first, then process.

```shell
# every night, add the missing albums of favorite artists
15 2 * * * www-data cd /var/www/html && php bin/cli wanted:scan

# every 15 minutes, search for pending albums and follow the downloads
*/15 * * * * www-data cd /var/www/html && php bin/cli plugin:slskd:process
```

## Commands

| Command                | What it does                                                                                                                     |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| `wanted:scan`          | Add and accept the missing albums of favorite artists. `-u username` limits it to one user.                                      |
| `wanted:clean`         | Ignore the wanted albums the library already holds.                                                                              |
| `wanted:report`        | List the latest download attempts and how they ended.                                                                            |
| `plugin:slskd:process` | Search slskd for pending albums and follow the downloads. `-l` sets the most searches in one run, `0` for no limit. Default 20.  |
| `plugin:slskd:search`  | Show how slskd's results for an album are judged without downloading anything. See [slskd](/docs/plugins/plugins-options#slskd). |

Plugins can add their own `plugin:<name>:<action>` commands. They only exist while the plugin is installed.

See [CLI commands](/docs/help/troubleshooting/cli-commands) for every command.
