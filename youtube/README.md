# YouTube native plugin

Desktop API 2 plugin (`player.youtube`) for macOS, Windows and Linux. Install the
`.player-plugin` for your OS and architecture through Player's plugin manager.
The package contains private yt-dlp and Deno executables: no external installation,
PATH configuration or executable-path setting is required. Activation only resolves
files in the host-provided `runtime.directory`; it never downloads dependencies.
Missing bundled files are an installation error; reinstall the package.
The host verifies and prepares the bundled executables before activation. Plugin
Manager displays Starting during this work; preparation can take several seconds
in an unoptimized development build. Retry is for a stopped activation, not for
one still preparing its files.

## Use

Use Player's global search and press Search under YouTube. Enter words or a
YouTube video URL. Searches run in bounded background workers. Pending searches
leave the result list empty and keep Search busy; failures use the normal search
error display, never synthetic result rows. Each submission returns an explicit
`searchId`, forwarded to `renderSearch` so empty results can refresh independently
without mixing stale submissions. Save imports completed audio into Player's
library. Preview and Save share one download; canceling one intent preserves the
other. Completed sources can be reused during this activation. Saving a playing
preview adopts the imported library track. Closing/disabling the plugin stops its
external processes.
Open the YouTube icon in the player's status area and look under **Cached this
session** to see completed downloads, including previews from earlier searches.
Choose **Save to library** to import the cached audio without downloading it again.
Tracks already saved through the plugin are marked **Saved**.

Search results use yt-dlp's thumbnail metadata and load covers in a separate queue
with at most two workers, without blocking search polling or audio downloads.
yt-dlp writes original JPG/PNG/WebP thumbnails into private staging directories;
no ffmpeg conversion is required. Registered covers are reused across searches in
the current activation and supplied to previews and library imports. Missing or
failed thumbnails leave the existing artwork placeholder, not a loading indicator.
The existing Search button remains busy until the asynchronous search completes.

Audio is sequential WebM/Opus, without conversion, merging or ffmpeg. yt-dlp
writes directly to a stable private `audio.webm` path (`--no-part`, one fragment
worker). Once at least 384 KiB and the EBML/Opus initialization and first cluster
are present, Preview registers that growing file with Player's existing media
source API; it does not wait for the complete track. Completion keeps the same
path. Short tracks below that buffer start when their download completes. Save
still waits for completion before importing. Cancellation, process errors and
timeouts terminate the transfer rather than marking a partial file complete.
YouTube availability, restrictions and extractor changes remain external
dependencies. Only download material you are authorized to access. No
cookies/authentication UI or playlist download is provided.

yt-dlp ignores user configuration, disables plugin directories and remote component
downloads, clears default JavaScript runtimes and explicitly selects the adjacent
private Deno executable. Official standalone yt-dlp includes its EJS challenge
scripts ([upstream installation matrix](https://github.com/yt-dlp/yt-dlp/wiki/EJS));
no `--remote-components` opt-in or separate script download is needed. Updates are
made by rebuilding and reinstalling the plugin, not by self-updating its runtimes.

## Build and package

From the repository root, download the pinned build inputs with Python 3 (standard
library only):

```sh
python3 plugins/youtube/tools/bundle-runtimes.py --target macos-aarch64 --output /tmp/youtube-runtimes
```

Then from the `plugins/` workspace:

```sh
cargo build --locked --release -p player-youtube-plugin
cargo run --locked -p player-plugin-sdk --bin player-plugin-pack -- youtube player.youtube-macos-aarch64.player-plugin macos-aarch64=target/release/libplayer_youtube_plugin.dylib --runtime macos-aarch64:yt-dlp=/tmp/youtube-runtimes/yt-dlp --runtime macos-aarch64:deno=/tmp/youtube-runtimes/deno --runtime macos-aarch64:yt-dlp-LICENSE=/tmp/youtube-runtimes/yt-dlp-LICENSE --runtime macos-aarch64:yt-dlp-THIRD-PARTY-LICENSES.txt=/tmp/youtube-runtimes/yt-dlp-THIRD-PARTY-LICENSES.txt --runtime macos-aarch64:deno-LICENSE=/tmp/youtube-runtimes/deno-LICENSE --runtime macos-aarch64:GPL-3.0.txt=/tmp/youtube-runtimes/GPL-3.0.txt --runtime macos-aarch64:ATTRIBUTION.txt=/tmp/youtube-runtimes/ATTRIBUTION.txt
```

Use the actual target and library: macOS `libplayer_youtube_plugin.dylib`, Linux
`libplayer_youtube_plugin.so`, Windows `player_youtube_plugin.dll`. Windows runtime
filenames must be `yt-dlp.exe` and `deno.exe`. Ship the license files alongside the
two executables. Create separate per-target packages, not one huge six-platform
JSON package. The downloader rejects unexpected archive members, bounds compressed
and extracted files to 256 MiB and verifies pinned published SHA-256 digests before
installing build inputs. GitHub HTTPS redirects must remain HTTPS.

### Pinned official inputs

`tools/runtimes.json` records immutable release URLs and published GitHub release
asset SHA-256 digests, researched from the official release APIs:

- [yt-dlp 2026.10.26](https://api.github.com/repos/yt-dlp/yt-dlp/releases/tags/2026.10.26)
  ([release and SHA2-256SUMS](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.10.26)).
- [Deno 2.9.8](https://api.github.com/repos/denoland/deno/releases/tags/v2.9.8)
  ([release and per-archive sha256sum files](https://github.com/denoland/deno/releases/tag/v2.9.8)).

| Target | yt-dlp asset | Deno archive triple |
| --- | --- | --- |
| macos-aarch64 | yt-dlp_macos (universal) | aarch64-apple-darwin |
| macos-x86_64 | yt-dlp_macos (universal) | x86_64-apple-darwin |
| linux-aarch64 | yt-dlp_linux_aarch64 | aarch64-unknown-linux-gnu |
| linux-x86_64 | yt-dlp_linux | x86_64-unknown-linux-gnu |
| windows-aarch64 | yt-dlp_arm64.exe | aarch64-pc-windows-msvc |
| windows-x86_64 | yt-dlp.exe | x86_64-pc-windows-msvc |

All six targets have native official assets at these pins, including Windows
ARM64 Deno (older Deno 2.6.0 did not). Linux packages target glibc, not musl/Alpine.
Android and other architectures are unsupported. OS compatibility is also limited
by the pinned upstream executables, not merely by Player's native library.

## Licenses and source

See `licenses/ATTRIBUTION.txt` and the accompanying full upstream license texts.
yt-dlp source is Unlicense, but its standalone combined binaries are GPLv3+ and
include third-party dependencies; do not describe those binaries as Unlicense-only.
Redistributors must satisfy the combined work's source/license obligations; retain
and provide corresponding source for the exact upstream binaries and dependencies,
not only this plugin's source. Upstream release/source links are recorded in the
attribution file. Deno is MIT; its pinned source tree also contains third-party
license notices linked in the attribution file. Preserve applicable dependency
notices when redistributing. Deno does not provide a `deno license` subcommand.

The plugin icon uses the YouTube symbol from [YouTube Brand Resources](https://brand.youtube/), rasterized in YouTube red with a transparent play-triangle cutout so host tinting preserves its silhouette. The logo is centered at 52 × 52 within a 64 × 64 transparent canvas; padding is embedded in the asset, not added by the player.

Behavior tests use the SDK TestHost and process fixtures without network access:
`cargo test --locked -p player-youtube-plugin` from `plugins/`.
