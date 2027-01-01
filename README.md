# Yolks

The container images [Beacon](https://beaconhosting.org) runs game servers, bots and databases on.

They are copies of the images the [Pterodactyl](https://github.com/pterodactyl/yolks) and
[Pelican](https://github.com/pelican-eggs/yolks) communities build, unchanged, so each one has the same digest here as
at its source. Having our own copy means a server still starts if the original is moved or deleted.

```sh
docker pull ghcr.io/beaconhosting/yolks:java_21
```

## Images

All are tags of `ghcr.io/beaconhosting/yolks`.

| For | Tags |
| --- | --- |
| Java | `java_8`, `java_11`, `java_16`, `java_17`, `java_18`, `java_19`, `java_21`, `java_22`, `java_23`, `java_24`, `java_25`, `java_26`, `java_27` |
| Bun | `bun_latest` |
| .NET and Mono | `dotnet_6`, `dotnet_8`, `dotnet_9`, `mono_latest` |
| MariaDB | `mariadb_10.3`, `mariadb_10.4`, `mariadb_10.5`, `mariadb_10.6`, `mariadb_10.7`, `mariadb_11.2`, `mariadb_11.3`, `mariadb_11.4`, `mariadb_11.5`, `mariadb_11.6` |
| MongoDB | `mongodb_4`, `mongodb_5`, `mongodb_6`, `mongodb_7`, `mongodb_8` |
| PostgreSQL | `postgres_9`, `postgres_10`, `postgres_11`, `postgres_12`, `postgres_13`, `postgres_14`, `postgres_16`, `postgres_17`, `postgres_18` |
| Redis | `redis_5`, `redis_6`, `redis_7`, `redis_8` |
| SteamCMD | `steamcmd-dotnet`, `steamcmd-proton`, `steamcmd-sniper`, `steamcmd-ubuntu` |
| Games | `games_source`, `games-dayz`, `games-arma3`, `games-valheim`, `games-rust`, `games-source` |
| Wine | `wine_devel`, `wine_latest`, `wine_staging` |
| Plain Debian | `debian` |

Tags ending in a digest, such as `nodejs_24-9bea7a00f841`, are fixed versions that Beacon Panel runs. They never change.

## How it works

[`mirror.txt`](mirror.txt) lists every image and the tag it gets here. The
[Mirror images](.github/workflows/mirror.yml) workflow copies them every Monday, and whenever the list changes.

To add an image, add a line to `mirror.txt`:

```
ghcr.io/parkervcp/yolks:java_21 java_21
```

Live servers run these tags, so don't publish anything else under them, and don't remove a fixed version that a server
may still use.

## Credits

The images are the work of the Pterodactyl and Pelican maintainers and contributors. This repository is under the
[MIT licence](LICENSE); the software inside each image keeps its own.
