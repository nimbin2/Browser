# browser-mini / browser-big

Two WebKitGTK 6.0 (GTK4) browsers sharing one core.

**100% Vibecode but tested.** Builds warning-free with `-Wall -Wextra`.
Used for real video calls on WebKitGTK 2.54.0 with GStreamer 1.28.7.

- **browser-mini**: a plain, fast page viewer.
- **browser-big**: the same, plus camera, microphone and WebRTC repairs and
  diagnostics.

## Files

| File | What it is |
| --- | --- |
| `browser_core.c` / `.h` | Window, keys, history, downloads, profiles, config |
| `browser-mini.c` | Fills in the hooks and calls `browser_main()` |
| `browser-big.c` | Camera, GStreamer and WebRTC repairs, diagnostics |
| `patches/` | Three upstream fixes for WebKitGTK and GStreamer (see *Patches*) |
| `HANDOVER.md` | Background: each upstream bug and workaround, with evidence |

## Build

Debian or any Linux distro:

```
apt install build-essential pkg-config libgtk-4-dev libwebkitgtk-6.0-dev \
            libsoup-3.0-dev libgstreamer1.0-dev
make                # build both
make install        # into /usr/bin (PREFIX=... to change)
make uninstall
make clean
make version        # 4.55.0 (build …), md5 of the sources
```

## Usage

```
browser-mini [URL] [options]
browser-big  [URL|PATH|diag] [options]
```

No address opens the start page. No scheme means https; a path opens as a
file. `-h` lists every option and key.

## Keys

| Key | Action |
| --- | --- |
| `Ctrl+O`, `Ctrl+L` | Address (history below it) |
| `Ctrl+H` | History |
| `Ctrl+J` / `Ctrl+Shift+J` | Back / forward |
| `Ctrl+F` | Find |
| `Ctrl+S` | Download directory for page, site or everything |
| `Ctrl+K` | Search keywords |
| `Ctrl+D` | Recent downloads |
| `Ctrl+P` / `Ctrl+Y` | Show / copy the URL |
| `Ctrl+G` / `Ctrl+Shift+G` | Top / bottom |
| `Ctrl+R`, `F5` | Reload |
| `Ctrl+plus/minus/0` | Zoom |
| `F1` | Key list |
| `F2` | Media mode (`Ctrl+click` sends videos to `player`, images to `image_viewer`) |
| `F6` | Redraw without reloading |
| `F12` | Developer tools |

`--mod alt|super|meta` moves the modifier off Ctrl. browser-big adds
`Ctrl+Shift+M` (diagnostics page), `Ctrl+Shift+T` (web process threads),
`Ctrl+Shift+V` (video element state), `Ctrl+Shift+C` / `X` (warm / release
the camera).

## Features

- **History** survives restarts; back and forward continue into it.
  `--private` keeps nothing.
- **Downloads**: `Ctrl+S` sets a directory per page, site or everything;
  the narrowest rule wins.
- **Search keywords**: `g` (default), `d`, `w`, `s`. `w tree` searches
  Wikipedia. Add one with `Ctrl+K`: `k https://example.org/?q={}`.
- **Lock**: `--lock-page` or `--lock-site` refuses other addresses.
- **Popups**: `--allow-popups` lets pages open windows without a click
  (Zoom needs it).
- **Errors** show top right in red for 10 s, and on stderr.

## Paths

`browser-mini --paths` prints them all.

| Path | What |
| --- | --- |
| `~/.config/swov/config` | Shared palette, read first |
| `~/.config/browser-{mini,big}/config` | Settings |
| `~/.local/share/wkview/<profile>/` | Cookies, history, search keywords, permissions |
| `~/.local/share/wkview/download-dirs.tsv` | Download rules (all profiles) |
| `~/.cache/wkview/<profile>/` | Cache, safe to delete |

`--clear-data` wipes the profile. `--forget-permissions` drops camera and
microphone answers.

## Config

`key = value`, `#` comments, colours as `RRGGBB[AA]`. The command line wins.
Every key is also an option: `--hl=ff8800`. `-c PATH` reads one file only,
`-n` reads none.

## When "download all" saves one file of four

A page that offers several files clicks a download link per file in one
loop. WebKit keeps only the last: a programmatic click on a download
link replaces the download the gesture already asked for. Measured on a
four-file page - 1 arrived from a plain loop, 4 once the clicks were
150 ms apart.

So the clicks are queued and let through one at a time, and a `blob:`
url whose click is still waiting is held back from `revokeObjectURL`,
since a page that revokes as it clicks would leave a dead url in the
queue.

`--no-download-queue`, or `download_queue = no`, hands them to WebKit
all at once again.

## Popups

Pages may open windows without a click. A refusal is silent - WebKit
returns null and nothing is logged - and a click stops counting once
the page has waited on a fetch, so blocking cost more than it saved.

```
popups = block
```

or `--no-popups`. `allow`, `block`, `deny`, `yes` and `no` are all
understood.

## Media mode

`F2` toggles it, and a frame round the window shows it is on. While it is
on, `Ctrl+click` hands a link to an external player instead of following
it. Nothing happens until a player is set:

```
player = mpv-extended -n
image_viewer = imv
media_mode = yes
```

`player` on its own only names the player, leaving `F2` to turn the mode
on. `media_mode = yes` starts in it; `--player PROG` on the command line
does both at once, which is what a launcher wants.

The config file is `~/.config/<binary>/config` - `browser-mini/config`
or `browser-big/config`. `--app-id` names the Wayland app_id and does
not move the config. Give the player as an absolute path if the window
runs as another user, since its `PATH` is not yours.

Every link goes to the player by default - the player is what knows
what it can play, and mpv with yt-dlp behind it covers far more sites
than a list here could. So a YouTube video, a playlist, an
ardmediathek.de page and a bare `.mp4` all work.

`player_match` narrows it to comma separated parts of the address, with
the word `youtube` standing for YouTube videos, shorts, live and
playlists:

```
player_match = youtube, ardmediathek.de
```

Files ending in a video extension always match. Images, and links to
images, go to `image_viewer` instead, downloaded first.

## Safari version

WebKitGTK derives the `Version/` token from its own release numbers, so
2.54 reports `Version/60.5` - no Safari that ever shipped. Sites that
look the version up print "Could not identify this version of Safari"
and may take a fallback path.

```
safari_version = 18.6
```

That rewrites only the token and keeps the platform string and the rest
of the agent as WebKit built it. `--ua-safari` instead replaces the
whole agent with a macOS one; `--ua-chrome` and `--ua-firefox` avoid
claiming to be Safari at all, which needs no upkeep.

Nothing can keep the number current on its own - it is one line to bump.

## Patches

Video calls need three upstream fixes. They are real bugs in current
releases, not configuration, and none is upstream yet.

| File | Applies to | Without it |
| --- | --- | --- |
| `webkit-videorate-skip-to-first.patch` | WebKitGTK 2.52 / 2.54 | Own camera freezes or goes black, hundreds of frames per second, CPU pinned (WebKit PR 74373) |
| `webkit-caps-normalize.patch` | WebKitGTK 2.54 | Camera modes listed as `640 x {480, 360}` are ignored. Many laptop cameras get no 4:3 mode, so 16:9 with black bars |
| `gst-glupload-null-meta.patch` | GStreamer 1.28 (gst-plugins-base) | Web process crashes on a site's second camera request |

Apply in the source tree, then rebuild and reinstall that package:

```
cd webkitgtk-2.54.0
patch -p1 < /path/to/patches/webkit-videorate-skip-to-first.patch
patch -p1 < /path/to/patches/webkit-caps-normalize.patch

cd gstreamer-1.28.x/subprojects/gst-plugins-base   # or the plain gst-plugins-base tarball
patch -p1 < /path/to/patches/gst-glupload-null-meta.patch
```

Add `--dry-run` first to check. Without the GStreamer patch,
`WEBKIT_GST_DISABLE_GL_SINK=1` avoids the crash at some CPU cost.

Check that they work:

- Videorate: the WebRTC sample `pc1` (below) encodes about 90 frames per
  3 s report, not hundreds.
- Caps: `--rtc-trace` shows a 4:3 camera track (`aspectRatio 1.333`) on a
  site that asks for one.

## Video calls

browser-big repairs these WebKit problems by default:

| Repair | Why |
| --- | --- |
| libnice ICE | librice finds no public address, so nothing connects past the LAN. `ice = rice` undoes it |
| VP8 first | WebKit encodes the first codec of its own offer and ignores the answer. `video_codecs = native` undoes it |
| Real SSRC and payload type | WebKit writes no `a=ssrc` lines. mediasoup sites get the values WebKit really sends |
| `RTCRtpSendParameters.codecs` | WebKit requires it; some libraries omit it |
| Camera without sound | A remote stream with silent audio is shown video-only, since WebKit's player waits for audio |
| Permission state | Answered from remembered permissions, so sites see device labels |
| Camera frame rate | WebKit only takes modes with the exact requested frame rate. A soft limit is dropped. `cam_size_fix = no` undoes it |

`--no-fix-webrtc` turns off the SSRC, parameters and silent-audio repairs.
`--no-cam-fix` injects nothing.

**Permissions.** A request asks at the top of the window: `Enter` allows,
`Esc` denies, remembered per site. `media = ask|allow|deny` in the config.

**Per machine:**

```
# ~/.config/browser-big/config
audio = alsa                     # no sound server
mic_match = ThinkPad             # mic whose label contains this text
feature = OffscreenCanvas=off    # Zoom
web_compat = yes                 # Zoom: screen.orientation
```

`mic_match` / `cam_match` pick a device by label. `mic_match` overrides the
microphone a site asks for. `arecord -l` lists microphones.

## When a call does not work

```
browser-big URL --rtc-trace 2>&1 | tee /tmp/bb.log
```

| Line | Means |
| --- | --- |
| `sdp` | Each description, codecs as `payload-type name` |
| `ssrc-real`, `ssrc-ws`, `pt-fixed` | The server got the real SSRC and payload type |
| `rtc-stats` | Every 3 s: `out-*` sent, `far-*` server report, `in-*` received |
| `video-state` | Every `<video>` with a source, camera or file: size, `ct`/`dur`, `loop`, `seeking`, `frames` shown, `dframes` and `ddropped` since last tick |
| `stuck: true` | On `rtc-stats` or `video-state`: counters stopped moving |
| `video-audio-split` | A silent-audio stream shown video-only |
| `codec-mismatch` | We encode something the far end did not agree to |

- `out-video.enc` climbing, no `far-video`: the server drops our stream.
- `in-video.dec` climbing, `video-state.frames` at 0: decoded, never shown.
- `in-video.fir` climbing, `keys` still: no keyframe arrives.

**A frozen picture, audio still playing.** Grep for `stuck`. The
receive path is checked at three points and `stuck` names the one that
stopped:

| `stuck` | Where it stopped |
| --- | --- |
| `nothing arriving` | No bytes. Page or server stopped sending |
| `arriving, no frame assembled` | Packets arrive, never form a frame |
| `assembled, not decoding` | Whole frames arrive, decoder will not advance |

A fourth point is the element itself: `video-state` with `stuck: true`
and `dframes: 0` while `in-video.dec` still climbs means frames decode
and are never presented.

Supporting counters on `in-video`: `recv` frames assembled (`-1` if
WebKit does not report it), `fdrop` dropped, `jbd`/`jbe` jitter buffer
delay and frames out, `dectime` total decode ms, `frz`/`frzms` freeze
count and duration, `rtx` retransmits received.

The timestamp on the first `stuck` line is when the picture froze.

**Without a server:**
`browser-big https://webrtc.github.io/samples/src/content/peerconnection/pc1/ --rtc-trace`.
If that works, WebKit's WebRTC is fine and the problem is site-specific.

**Camera:** `browser-big --list-cameras` shows every mode each camera
offers. Check `ls -l /dev/video*` and membership in group `video`.

**Crash:** attach gdb before starting the camera:

```
gdb -p $(pgrep -nx WebKitWebProcess) -batch \
    -ex 'handle SIGUSR1 SIGUSR2 SIGPIPE SIG34 SIG35 nostop noprint pass' \
    -ex continue -ex 'thread apply all bt 30' > /tmp/bt.txt 2>&1
```

## browser-big options

| Option | |
| --- | --- |
| `--rtc-trace` | Every WebRTC step, stats, video elements |
| `--media-trace` | Every `getUserMedia` call and result |
| `--media-debug` | Verbose media, permission and capture logs |
| `--list-cameras` | Camera modes, then exit |
| `--gst-debug SPEC` | GStreamer logging, e.g. `webrtc*:5` |
| `--gst-rank SPEC` | Append to `GST_PLUGIN_FEATURE_RANK` |
| `--cam-share` | A repeated request gets the camera already open |
| `--no-mic` | Camera only |
| `--audio-alsa` | ALSA instead of PulseAudio |
| `--no-hw-decode`, `--no-va` | Software decoding / no VA-API |

## When a page renders badly

Try one at a time; the first that helps names the layer:

```
browser-mini URL --no-jit          # JavaScript JIT
browser-mini URL --no-dmabuf       # WebKit's dmabuf renderer
browser-mini URL --no-compositing
browser-mini URL --no-gpu
browser-mini URL --gsk cairo       # GTK renderer (default gl)
```

`--feature NAME[=on|off]` sets a WebKit runtime feature, `--list-features`
lists them. `--gl-info` checks the graphics stack.

These are turned on here, because WebKit ships them off outside Cocoa
and a page that stores data cannot see the API at all without them:

| feature | without it |
| --- | --- |
| `StorageAPI` | `navigator.storage` undefined |
| `StorageAPIEstimate` | `navigator.storage.estimate()` undefined |
| `FileSystem` | `navigator.storage.getDirectory()` undefined |
| `AccessHandle` + `FileSystemWritableStream` | `createWritable()` absent, so OPFS is read-only |
| `ScreenOrientationAPI` | `screen.orientation` undefined |
| `ScreenOrientationLockingAPI` | its `lock()` and `unlock()` undefined |

`createWritable` needs both of the last two: it is declared
`[EnabledBySetting=AccessHandleEnabled&FileSystemWritableStreamEnabled]`,
so one alone changes nothing. `--feature StorageAPI=off` still wins.

## When a gallery of GIFs freezes

It does not any more. WebKit used to suspend a muted video that scrolled
out of the viewport and resume it on the way back, by setting the
GStreamer pipeline's state from the main thread inside the scroll's own
layout. If the pipeline's sinks were still prerolling they held the
state lock and waited for that change to finish, so the main thread
blocked on the lock and the page never answered another key.

Every "GIF" site serves muted autoplay videos, so a dozen items were
enough. The process slept rather than spun, and no watchdog saw it.

The suspend is off by default now. Offscreen videos keep decoding, which
costs CPU on a long scroller. `--media-suspend`, or `media_suspend = yes`,
hands it back to WebKit.

## When the camera picture is grey

A laptop with an infrared camera beside the colour one exposes several
v4l2 nodes under one identical label, and the greyscale node is the IR
sensor. A page that takes the first camera can get that one, which
looks like a camera that starts and shows nothing.

`cam_match` takes a label, a deviceId prefix, or `#1`, `#2` to pick by
position - position being the only thing that separates two devices
with the same name. Run once with any value set and the `cam-pin`
event lists every candidate with its number and id:

```
cam-pin match:"#1" found:true have:[
  {n:1, id:"D30C3CBF", label:"Integrated RGB Camera: Integrat"},
  {n:2, id:"9F8E7D6C", label:"Integrated RGB Camera: Integrat"}]
```

Check which node is which with `v4l2-ctl -d /dev/videoN --all`: the one
whose pixel format is `GREY` is the infrared camera. `mic_match` works
the same way.

## When a call connects but has no microphone or camera

WebKit refuses a TURN url that carries a query string it does not like:

```
turn:turnfra02.fra.zoom.us:3478?transport=udp
  -> SyntaxError: Invalid TURN URL query string
```

That url is what RFC 7065 specifies. The throw comes out of the
`RTCPeerConnection` constructor, inside the page's own promise, so all
the page reports is that the call failed. It only shows up when a
direct connection fails and the page retries through a relay - which
is the moment a call needs one most.

The query says no more than the scheme already does, udp for `turn:`
and tcp for `turns:`, so it is dropped and the connection retried. The
page's own config is tried first and only stripped once WebKit has
refused it. `--rtc-trace` logs `ice-servers`, `rtc-new-threw` and
`turn-url-fix`. `--no-turn-fix`, or `turn_fix = no`, turns it off.

## When a looping clip flickers or sticks on one frame

A second, unrelated bug with the same pages. WebKit's `loop` attribute
wedges on a short clip: it seeks back to zero at the end and the seek
never finishes, so `currentTime` stops, `seeking` stays true, and the
element keeps showing one stale frame.

A seek from script completes every time. So the attribute is taken off
and the loop runs in the shim, which is on by default. Measured on a
1.7 s clip over 24 s:

| | loops | `currentTime` | `seeking` |
| --- | --- | --- | --- |
| default | 12 | advancing | false |
| `--no-loop-fix` | 1 | stuck at 0 | true |

`--rtc-trace` logs a `loop-fix` line per element. `--no-loop-fix`, or
`loop_fix = no`, leaves it to WebKit.

Native `loop` fires no `ended` event and this does, so the shim stops
the event rather than letting a page see one it never expected.
