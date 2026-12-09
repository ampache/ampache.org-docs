---
title: "Writing Plugins"
metaTitle: "Writing Plugins"
description: "Writing Ampache Plugins"
---

## Writing Ampache Plugins

It can be a bit daunting to write a plugin for Ampache but this page will help people with a bit of knowledge take the plunge and write a plugin!

## About

Plugins are called by Ampache to perform a specific function. There are display, media notification, art searching, wanted list, notification and command line plugins, and more, that help extend what Ampache can do.

A plugin is one PHP class in `src/Plugin`, in the `Ampache\Plugin` namespace. The name of the class must be prefixed with `Ampache`, so `AmpacheDummy` lives in `src/Plugin/AmpacheDummy.php`.

Plugins are **not** found by scanning a folder. Every plugin has to be listed in `PluginEnum::LIST` (`src/Plugin/PluginEnum.php`), keyed by the lower case name it is stored under in the database.

```php
public const array LIST = [
    // ...
    'dummy' => AmpacheDummy::class,
];
```

Copying an existing plugin is the easiest way to write a new one.

There is an empty example template available here [AmpacheExample.php](https://github.com/ampache/ampache/blob/develop/docs/examples/AmpacheExample.php).

This should let you expand and develop your own plugin quickly.

## Required Methods

Extend `AmpachePlugin` and declare these public properties:

* (string) name
* (string) description
* (string) categories - groups the plugin's preferences in the interface
* (string) url
* (string) version - This plugin's version
* (string) min_ampache - Minimum Ampache DB version required
* (string) max_ampache - Maximum Ampache DB version supported

```php
    public string $name        = 'Dummy Plugin';
    public string $description = 'Dummy Plugin to hopefully explain this a bit better';
    public string $categories  = 'home';
    public string $url         = '';
    public string $version     = '000002';
    public string $min_ampache = '860001';
    public string $max_ampache = '999999';
```

The following public methods must be implemented:

* install()        - This is usually used to insert preferences like API keys or other values the plugin needs
* uninstall()      - Remove all the things you install here
* load(User $user) - Loads the preferences you have installed to the database, and returns false when the plugin is not set up for this user

These functions should all return a boolean on success/failure.

## Additional Methods

The following public methods may be implemented:

* upgrade() - If you make an update that requires new preferences use upgrade to insert the missing preferences without having to reinstall.

## Possible Plugin methods

Finally, for the plugin to actually be useful one or more of the following hooks should be implemented as a public method. Each hook is matched to a plugin type by its method name, so the name has to match exactly. Most hooks also have an interface in `src/Plugin`; implement it so the call sites can type check the plugin.

| Method                                                                                              | Interface                                                                                                  |
|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| `display_home(): void`                                                                              | `PluginDisplayHomeInterface`                                                                               |
| `display_map(array $points): bool`                                                                  | `PluginLocationInterface`                                                                                  |
| `display_on_footer(): void`                                                                         | `PluginDisplayOnFooterInterface`                                                                           |
| `display_user_field(?library_item $libitem = null): void`                                           | `PluginDisplayUserFieldInterface`                                                                          |
| `external_share(string $url, string $text): string`                                                 | `PluginExternalShareInterface`                                                                             |
| `gather_arts(string $type, ?array $options = [], ?int $limit = 5): array`                           | `PluginGatherArtsInterface`                                                                                |
| `get_avatar_url(User $user, ?int $size = 80): string`                                               | `PluginGetAvatarUrlInterface`                                                                              |
| `get_cli_commands(): list<Command\|class-string<Command>>`                                          | `PluginCliInterface`                                                                                       |
| `get_external_metadata(library_item $object, string $object_type): bool`                            | none                                                                                                       |
| `get_location_name(float $latitude, float $longitude): string`                                      | `PluginLocationInterface`                                                                                  |
| `get_lyrics(Song $song): ?array`                                                                    | `PluginGetLyricsInterface`                                                                                 |
| `get_metadata(array $gather_types, array $media_info): array`                                       | `PluginGetMetadataInterface`                                                                               |
| `get_photos(string $search, string $category = 'concert'): array`                                   | none                                                                                                       |
| `get_sonic_similar_songs(Song $song, int $limit): array`                                            | `PluginSonicAnalysisInterface` (also requires `get_sonic_path(Song $start, Song $end, int $limit): array`) |
| `get_song_preview(string $track_mbid, string $artist_name, string $title): list<SongPreviewResult>` | `PluginSongPreviewInterface`                                                                               |
| `notify(User $user, string $subject, string $message): bool`                                        | `PluginNotifyInterface`                                                                                    |
| `process_wanted(Wanted $wanted): bool`                                                              | `PluginProcessWantedInterface`                                                                             |
| `save_mediaplay(Song $song, ?int $date = null): bool`                                               | `PluginSaveMediaplayInterface`                                                                             |
| `save_rating(Rating $rating, int $new_rating): void`                                                | none                                                                                                       |
| `set_flag(Song $song, bool $flagged): void`                                                         | `PluginSaveMediaplayInterface`                                                                             |
| `shortener(string $url): ?string`                                                                   | `PluginShortenerInterface`                                                                                 |
| `stream_control(array $media_ids, ?string $ip = null, bool $isGuest = false): bool`                 | `PluginStreamControlInterface`                                                                             |

`PluginStreamControlInterface` also requires `tracksIp(): bool`, which answers whether the plugin's current configuration would ever read the per-IP guest activity history. Streaming skips writing that history when every stream control plugin says no.

## Adding bin/cli commands

`PluginCliInterface` adds commands to `bin/cli` while the plugin is installed. `get_cli_commands()` returns the
commands, and a command can be built right there in the plugin file, so a plugin stays one self-contained class.

A command has to be named `plugin:<plugin name>:<action>`, where the plugin name is its `name` in lower case with
anything other than letters and digits removed. A command named any other way is skipped and logged, so a plugin
can never take over a core command.

```php
use Ahc\Cli\Input\Command;
use Ahc\Cli\IO\Interactor;

class AmpacheExample extends AmpachePlugin implements PluginCliInterface
{
    public string $name = 'Example';

    public function get_cli_commands(): array
    {
        $client = $this->client();

        return [
            new Command('plugin:example:sync', 'Sync everything with the example service')
                ->option('-l|--limit', 'Most items in one run', 'intval', 20)
                ->action(function (int $limit) use ($client): void {
                    (new Interactor())->green(sprintf('Synced %d', $client->sync($limit)), true);
                }),
        ];
    }
}
```

```shell
php bin/cli plugin:example:sync -l 50
```

* The action takes its options and arguments as parameters named after them. `-l|--limit` arrives as `$limit`.
* Write to the terminal with a new `Interactor`. The action is bound to its command, so it cannot be `static`,
  and anything else it needs comes in through `use`, as `$client` is above.
* A plugin has no constructor injection, so ask the container for a service with `global $dic` inside the
  action, as the plugin's `process_wanted()` does. The bundled slskd plugin builds both its commands this way.
* A command that needs several services is easier to write as its own class. Return its class name instead,
  such as `ExampleSyncCommand::class`, and the container builds it with its constructor arguments.
* A command runs without a signed in user. Read settings with `load()` per user, as `wanted:scan` does, or from a
  system preference.
* Commands only exist while the plugin is installed. Run `php bin/cli` with no arguments to see them.

## Notifications

`PluginNotifyInterface` delivers a message to a user by the plugin's own channel, such as a chat service or a
push notification. `notify()` returns true when the message was sent.

```php
class AmpacheExample extends AmpachePlugin implements PluginNotifyInterface
{
    public function notify(User $user, string $subject, string $message): bool
    {
        return $this->client->post($this->webhook, $subject . "\n" . $message);
    }
}
```

* Ampache sends its own message first, as a private message, an email or both, by the user's
  `wanted_notify` preference. Then it calls `notify()` on every notify plugin that loads for that user.
* `load(User $user)` has to return false for a user who has not set the plugin up, which is how a user opts in.
  Keep the plugin's own preferences per user so each person can point it at their own channel.
* `notify()` is called from anything that reports to a user. Today that is the wanted scan and the wanted
  downloads, so a plugin hears about both with no extra work.
* A failure should return false and log, never throw. A message that cannot be sent must not stop the others.

## Wanted list plugins

`process_wanted(Wanted $wanted): bool` is called for each wanted album when it is accepted, whether a manager
accepted it, `wanted_auto_accept` did, or `wanted:scan` did. A plugin that fetches albums, like Headphones or
slskd, starts the work here and reports back through a notification when it is finished.

* The album belongs to `$wanted->user`, the person who asked, so notify and record results against them rather
  than the manager who pressed accept.
* Return false for an album the plugin cannot handle. The others still get their turn.
* For work that takes time, record the request here and finish it from a `plugin:<name>:<action>` command run by cron.
  `plugin:slskd:process` does this: it searches, follows the downloads and messages the requester.

See [Wanted Albums](/docs/configuration/wanted) for how users reach this.
