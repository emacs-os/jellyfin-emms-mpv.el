# jellyfin-emms-mpv.el

Browse and play music/video from a Jellyfin server via EMMS + mpv. Tracks playback position and reports to Jellyfin so "Continue Watching" stays in sync.

<p align="center"><a href="https://github.com/sponsors/a-schaefers"><img alt="Sponsor me on GitHub" src="https://img.shields.io/badge/Sponsor%20me-on%20GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white"></a></p>

![Movie poster gallery from jellyfin-browse-movies-gallery](screenshots/movies-gallery.png)

![Album queued in the EMMS playlist with cover art](screenshots/emms-playlist.png)

## Requirements

- A Jellyfin server
- [jellyfin.el](https://github.com/emacs-os/jellyfin.el), the API client this package is built on
- EMMS (music)
- mpv (video)
- [mpv-canvas](https://github.com/emacs-os/mpv-canvas), which plays video inside Emacs where canvas images exist (Emacs 32); elsewhere video opens in an mpv window

## Usage

| Command | Description |
|---------|-------------|
| `M-x jellyfin-browse-movies` | Pick a movie by typing in minibuffer, play in mpv |
| `M-x jellyfin-browse-movies-gallery` | Poster grid (GUI only), point and click or cursor and RET |
| `M-x jellyfin-browse-shows` | Series -> season -> episode by typing in minibuffer, plays through end of season |
| `M-x jellyfin-browse-shows-gallery` | Poster grid drill-down (GUI only), `q`/`^` to go back |
| `M-x jellyfin-browse-continue-watching` | Resume where you left off by typing in minibuffer |
| `M-x jellyfin-browse-albums` | Artist -> album by typing in minibuffer, queue in EMMS |
| `M-x jellyfin-browse-playlists` | Pick playlist by typing in minibuffer, queue in EMMS |
| `M-x jellyfin-browse-songs` | Dired-like song picker, keybinds shown in header line |

With `jellyfin-completing-read-preview` enabled, minibuffer commands show poster previews as you type. Gallery commands always show posters (GUI only) and cache metadata and images to disk on first run - use the corresponding `*-refetch-metadata` command after changing media on the server.

## Installation

Add credentials to `~/.authinfo` or `~/.authinfo.gpg`:

```
machine your-server.example.com login USERNAME password PASSWORD
```

Declare `jellyfin` and `mpv-canvas` before `jellyfin-emms-mpv` as shown below. They aren't on MELPA, so your package manager needs their recipes to install them as dependencies. mpv-canvas installs on any Emacs; where canvas images are missing (before Emacs 32, or in a terminal) it stays idle and video opens in an mpv window, so when you upgrade Emacs, movies start playing inside it with no config change. Upgrading from an earlier version? Add the `jellyfin` and `mpv-canvas` blocks; nothing else in your config changes.

If your server uses a custom port (e.g. `http://your-server.example.com:8096`), include `port` in the `machine` entry:

```
machine your-server.example.com port 8096 login USERNAME password PASSWORD
```

Credentials are looked up via `auth-source`, so any backend works. For example, to use [pass](https://www.passwordstore.org/), add `(auth-source-pass-enable)` to your config and create an entry named after the server host:

```
pass insert -m your-server.example.com
PASSWORD
user: USERNAME
```

<table><tr>
<td>

**Elpaca**
```elisp
(use-package jellyfin
  :defer t
  :ensure (:host github
           :repo "emacs-os/jellyfin.el"))

(use-package mpv-canvas
  :defer t
  :ensure (:host github
           :repo "emacs-os/mpv-canvas"
           :files ("*.el" "native/*.c"
                   "native/Makefile")))

(use-package jellyfin-emms-mpv
  :defer t
  :ensure (:host github
           :repo "emacs-os/jellyfin-emms-mpv.el")
  :config
  (setq jellyfin-server-url
        "https://your-server.example.com"
        jellyfin-completing-read-preview t
        jellyfin-preferred-language "eng"
        jellyfin-subtitles nil
        jellyfin-emms-cover-art t
        jellyfin-elcava-emms-experimental nil))
```

</td>
<td>

**straight.el**
```elisp
(use-package jellyfin
  :defer t
  :straight (:host github
             :repo "emacs-os/jellyfin.el"))

(use-package mpv-canvas
  :defer t
  :straight (:host github
             :repo "emacs-os/mpv-canvas"
             :files ("*.el" "native/*.c"
                     "native/Makefile")))

(use-package jellyfin-emms-mpv
  :defer t
  :straight (:host github
             :repo "emacs-os/jellyfin-emms-mpv.el")
  :config
  (setq jellyfin-server-url
        "https://your-server.example.com"
        jellyfin-completing-read-preview t
        jellyfin-preferred-language "eng"
        jellyfin-subtitles nil
        jellyfin-emms-cover-art t
        jellyfin-elcava-emms-experimental nil))
```

</td>
</tr></table>

### mpv

All streams are direct play (no transcoding). To play inside Emacs, mpv-canvas also needs libmpv's headers (included in the `mpv` package on Arch; `libmpv-dev` on Debian/Ubuntu, `mpv-devel` on Fedora), a C compiler and `make`. It builds its small C module by itself the first time a video plays; without these, video opens in an mpv window.

```bash
# Arch
sudo pacman -S mpv

# Debian / Ubuntu
sudo apt-get install mpv

# Fedora / RHEL
sudo dnf install mpv
```

### EMMS

Example config used during development. Press `!` on a song in the EMMS playlist to open an overview showing artist name, album, song title, duration, artist metadata, and the rest of the artist's discography (GUI Emacs only).

<table><tr>
<td>

**Elpaca**
```elisp
(use-package emms
  :ensure t
  :defer t
  :config
  (require 'emms-setup)
  (emms-all)
  (setq emms-player-list
        '(emms-player-mpv))
  (setq emms-player-mpv-parameters
        '("--no-video")))
```

</td>
<td>

**straight.el**
```elisp
(use-package emms
  :straight t
  :defer t
  :config
  (require 'emms-setup)
  (emms-all)
  (setq emms-player-list
        '(emms-player-mpv))
  (setq emms-player-mpv-parameters
        '("--no-video")))
```

</td>
</tr></table>

## Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `jellyfin-server-url` | `string` | `nil` | Jellyfin server URL (e.g. `"https://host.example.com"`). Defined by jellyfin.el |
| `jellyfin-completing-read-preview` | `boolean` | `nil` | `t` to show poster previews during minibuffer completion (GUI Emacs only). `jellyfin-preview` is a deprecated alias |
| `jellyfin-preferred-language` | `string` or `nil` | `nil` | ISO 639-2 three-letter audio language code: `"eng"`, `"fre"`, `"jpn"`, etc. Passed as `--alang` to mpv |
| `jellyfin-subtitles` | `boolean` | `nil` | `t` to show subtitles matching `jellyfin-preferred-language` (`--slang`). Requires `jellyfin-preferred-language` to be set |
| `jellyfin-emms-cover-art` | `boolean` | `t` | `t` to show album cover art in the EMMS playlist buffer (GUI Emacs only) |
| `jellyfin-video-player` | `symbol` | `'auto` | `'auto` plays movies and shows inside Emacs when it can (a graphical frame with canvas images, as in Emacs 32, plus libmpv), with mpv's keys, subtitles and on-screen controller, and in a separate mpv window otherwise. `'canvas` always tries inside Emacs first; `'external` always uses the mpv window. If playing inside Emacs fails, the mpv window is used. Resume and progress reporting work the same either way |
| `jellyfin-elcava-emms-experimental` | `boolean` | `nil` | `t` to show an embedded spectrum visualizer in the EMMS playlist. Requires [elcava](https://github.com/emacs-os/elcava) + `parec`. Linux only |
| `jellyfin-volume-step` | `integer` | `5` | Percent per press of `+` or `-` on the volume line under the visualizer (`=` sets 100). Uses mpv volume |

## How it works

**Video** bypasses EMMS and plays in mpv directly: libmpv inside an Emacs buffer where canvas images exist, a separate mpv process otherwise (see `jellyfin-video-player`). Either way playback is tracked over mpv's IPC socket and reported to Jellyfin every 30s, and the final position is reported when playback stops. Shows generate an m3u playlist from the chosen episode through end of season. Resume seeks to the saved position. mpv shows the item names as titles, never the stream URL (which carries the access token).

**Audio** uses EMMS normally. Track metadata (title, artist, album, track number) is set via `emms-info-functions` so it works with the playlist display, modeline, etc.

**Server API** calls (authentication, library queries, stream URLs, playback reporting) go through [jellyfin.el](https://github.com/emacs-os/jellyfin.el).

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
