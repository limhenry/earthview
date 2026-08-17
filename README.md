# Earth View Wallpaper Changer — moved

> **This repository is archived and no longer developed.**
>
> **The project continues at
> [AlperSakarya/earthview-wallpaper](https://github.com/AlperSakarya/earthview-wallpaper).**

## Why it moved

This began in 2016 as a fork of
[limhenry/earthview](https://github.com/limhenry/earthview), a script that set a
random Google Earth View satellite photo as the desktop wallpaper. One source,
one list, one action.

It has since outgrown that scope. What used to be a Google Earth View wallpaper
script is now a plugin-based engine spanning seven image providers, with live
satellite feeds, source locking, scenic fly-over routes, time-aware selection
and a proper Debian package.

Since it is no longer a variation on the original project, keeping it as a fork
misrepresented both sides. It now stands as its own repository.

| then | now |
|---|---|
| 1 source (Google Earth View) | 7 providers, plugin based |
| a static bundled list | every image discovered at run time |
| set a wallpaper | live satellite feeds, fly-over routes, time-aware selection |
| no settings | source locking, collections, favourites, history, notifications |
| a loose script | Debian package, logging, man page, lintian clean |

## Where to go

- **Code, releases and issues:**
  [AlperSakarya/earthview-wallpaper](https://github.com/AlperSakarya/earthview-wallpaper)
- **Download the latest package:**
  [releases](https://github.com/AlperSakarya/earthview-wallpaper/releases/latest)

```bash
sudo apt install ./earthview-wallpaper_2.4.0_all.deb
```

## Sources in the current version

| Source | API key |
|---|---|
| Google Earth View | no |
| Wikimedia Commons | no |
| NASA EPIC | no |
| NOAA GOES-19 / GOES-18 | no |
| Himawari-8 | no |
| NASA APOD | optional |
| Unsplash | required |

Six of the seven need no key.

## Credit

Thanks to [Henry Lim](https://github.com/limhenry) for the original
[earthview](https://github.com/limhenry/earthview) project and the Earth View
data set this grew out of. Google Earth View is still one of the sources in the
current version.

## License

MIT
