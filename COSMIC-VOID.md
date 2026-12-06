# COSMIC desktop on Void Linux (xbps-src templates)

Working COSMIC (Wayland) session on Void Linux, built from source with xbps-src.
Posted as-is, no promises. Tested on one machine only.

- Tested: 2026-12-06 (COSMIC 1.12.0, built 2026-12-03); the 1.10.0 build was
  tested 2026-10-17 and the earlier 1.0.8 build 2026-10-07. x86_64 glibc.
- COSMIC version built: 1.12.0 (Epoch tag of 2026-11-24). cosmic-wallpapers 1.0.0
  and cosmic-theme-editor 1 are not epoch-tagged and were not bumped. The fork
  credited below has since moved to Codeberg
  (https://codeberg.org/Bella109/void-packages). Its GitHub master had reached
  1.5.0 when I last looked; I have not tested that.
- Based on void-packages master as merged in early December 2026 (I did not
  record the commit hash); mesa was 26.2.8 when I tested. The 1.10.0 snapshot
  (branch `cosmic-bump`) was based on e4c6b0edce7 and the 1.0.8 snapshot
  (branch `cosmic-fresh`) on c8c61057d26.
- Starting point: the COSMIC templates from the COSMIC-Desktop branch of
  MtFBella109/void-packages on GitHub (the project has since moved to
  https://codeberg.org/Bella109/void-packages), rebased onto current
  upstream. Credit to that author, who did much heavy lifting.

## What's new: COSMIC Epoch 1.12.0 (updated 2026-12-06)

Updated from Epoch 1.10.0. The 1.12.0 work is on branch `cosmic-1.12`;
`cosmic-bump` remains the 1.10.0 snapshot and `cosmic-fresh` the 1.0.8 snapshot.

- Every package in the build loop under "Building" is at 1.12.0. Besides the
  version and checksum bumps, the one template fix I needed was
  `libzstd-devel` in cosmic-settings' makedepends (a new zstd-sys crate; the
  build fails with "No package 'libzstd' found" without it).
- Rust: several components (cosmic-bg, cosmic-comp, cosmic-files, cosmic-greeter,
  cosmic-settings, xdg-desktop-portal-cosmic) now need Rust 1.95 or newer. Void's
  rust was 1.99.0 when I checked (2026-12-06). The build chroot has its own Rust,
  so the host `rust` package is not needed.
- Merge current void-packages master before building (see Building). With a
  stale tree, `xbps-src` no longer matched the binary repository and tried to
  compile base packages such as curl from source, which failed on libpsl.
- cosmic-comp 1.12 defaults touchpads to natural scrolling when nothing is
  configured (see Known issues).
- Verified on 1.12.0: the session starts and stays up; cosmic-settings-daemon
  is idle after login (with the patch in place); cosmic-monitor's Details pages
  draw correctly (see Known issues).
- Not tested: cosmic-desktop-full, and whether the PipeWire-first patch is
  still needed. I only tested the upgrade from 1.10.0.

## Earlier: COSMIC Epoch 1.10.0 (2026-10-17)

Updated from Epoch 1.0.8. The 1.10.0 work is on branch `cosmic-bump`;
`cosmic-fresh` remains the 1.0.8 snapshot.

- New packages: `cosmic-osk` (on-screen keyboard; cosmic-session now starts it),
  `cosmic-viewer` (image viewer) and `cosmic-sound-theme`.
- `cosmic-monitor` is now at 1.10.0 with the rest.
- Build changes: three components moved from Makefiles to `just` (cosmic-comp,
  cosmic-settings-daemon, xdg-desktop-portal-cosmic), plus new development
  dependencies (dav1d, PipeWire, xkbcommon, libde265). Details under "What's
  in this branch".
- The PipeWire-first `start-cosmic` patch was re-anchored for the new script.
- Verified on 1.10.0: the session starts and stays up; cosmic-settings-daemon
  is idle after login (with the patch in place); the Power & Battery and
  Bluetooth panels work; the on-screen keyboard types; cosmic-viewer opens JPEG
  and HEIC.
- Not tested: cosmic-desktop-full, and whether the PipeWire-first patch is
  still needed (see Known issues).

## Build environment and effort

- Hardware: Intel Core i5-4210U laptop, 16 GB RAM, Void Linux x86_64 glibc.
  The build completed successfully on this machine.
- Time: roughly 12-15 hours in total for the original 1.0.8 build, including
  working through dependency problems, rebasing, and a few dead ends that meant
  starting over. The 1.0.8 to 1.10.0 update took about 7 1/4 hours from starting
  the main build to its finish. The 1.10.0 to 1.12.0 update took 7 hours 32
  minutes of wall-clock time from starting the build loop to the last package
  (15:02 to 22:34), roughly 7 hours of it compiling, including a restart after
  one build failure. None of these is a clean compile time; I have not timed a
  clean run of the final branch.
- AI disclosure: I used an AI assistant (Claude) to help sort out dependency
  problems and to explain things I did not understand, including during the
  1.10.0 and 1.12.0 updates. I built and ran the result myself.

## What's in this branch (cosmic-1.12)

1. COSMIC desktop packages (cosmic-*, xdg-desktop-portal-cosmic) at 1.12.0 and
   two meta packages: cosmic-desktop-minimal (the one I built and tested) and
   cosmic-desktop-full (included, not built or tested by me)
2. pop-* packages needed by COSMIC: pop-fonts, pop-icons, pop-launcher,
   pop-sounds-theme
3. Template fixes found while building the 1.0.8 snapshot from the
   COSMIC-Desktop branch of that fork. Its current master (1.5.0) has changed
   these templates in ways that make the fixes unnecessary there:
   - cosmic-osd: use clang19-devel
   - cosmic-settings-daemon: add openssl-devel to makedepends
   - cosmic-wallpapers: add git to hostmakedepends
4. Template changes needed for 1.10.0:
   - cosmic-comp, cosmic-settings-daemon, xdg-desktop-portal-cosmic: upstream
     removed the Makefile, so `gnu-makefile` fails with "No targets specified
     and no makefile found". These templates now use `build_style=cargo` with
     `just` in hostmakedepends and a `do_install` that runs `just ... install`.
     cosmic-comp keeps its default features. cosmic-workspaces-epoch still has
     a Makefile and is unchanged.
   - cosmic-bg, cosmic-settings: add libdav1d-devel (new dav1d-sys crate)
   - cosmic-settings-daemon: add pipewire-devel, clang19-devel and
     libxkbcommon-devel (new cosmic-pipewire crate and Wayland client crates).
     I copied clang19-devel from the applets and osd templates and did not test
     whether it is strictly required.
5. New packages for 1.10.0:
   - cosmic-sound-theme: meson, data only, no dependencies
   - cosmic-osk: needs eudev-libudev-devel and libxkbcommon-devel. cosmic-session
     starts it, so it is in both meta packages.
   - cosmic-viewer: cmake and nasm in hostmakedepends, libde265-devel in
     makedepends. Without libde265, HEIC files fail silently (see Known issues).
   - cosmic-monitor, cosmic-viewer, cosmic-osk and cosmic-sound-theme are in
     cosmic-desktop-full; the minimal meta package has only cosmic-osk and
     cosmic-sound-theme, so install the others separately (see Building).
6. Template change needed for 1.12.0:
   - cosmic-settings: add libzstd-devel to makedepends (new zstd-sys crate)
7. cosmic-session: a patch so start-cosmic starts PipeWire before the session
   (see Known issues: cosmic-settings-daemon at 100% CPU). Re-anchored for
   1.10.0: upstream changed `[[ ... ]]` to `[ ... ]` in the last block of the
   script, which made the old hunk fail.
8. cosmic-monitor 1.12.0 (COSMIC's system monitor app). Builds and runs; see
   Known issues for the graph problems on Haswell graphics.

## Building

Packages are written to `hostdir/binpkgs/<branch name>`, so on this branch the
repository is `hostdir/binpkgs/cosmic-1.12`.

    git clone -b cosmic-1.12 https://github.com/KurtBWNews/void-packages.git
    cd void-packages
    git remote add upstream https://github.com/void-linux/void-packages.git
    git fetch upstream
    git merge upstream/master
    ./xbps-src binary-bootstrap
    for p in cosmic-comp cosmic-settings-daemon cosmic-settings cosmic-session \
      cosmic-panel cosmic-applets cosmic-launcher cosmic-applibrary cosmic-bg \
      cosmic-edit cosmic-files cosmic-idle cosmic-monitor cosmic-notifications \
      cosmic-osd cosmic-osk cosmic-player cosmic-randr cosmic-screenshot \
      cosmic-term cosmic-viewer cosmic-workspaces-epoch xdg-desktop-portal-cosmic \
      cosmic-desktop-full cosmic-desktop-minimal; do ./xbps-src pkg $p || break; done

(Rust builds are slow and memory hungry. Expect hours on a laptop; the full
loop took about 7 hours here.) The loop stops at the first failure, so you can
fix it and run it again; packages that already built are skipped.

Start from a current void-packages checkout, and merge upstream master right
before you build, as above. On an older base, libsoup3 failed to link with
`libnghttp2.a ... recompile with -fPIC`, and on a stale 1.12 tree curl was
compiled from source and failed on libpsl; merging upstream master fixed both.

To install, point xbps at the local repository and install the meta package:

    echo "repository=$HOME/void-packages/hostdir/binpkgs/cosmic-1.12" | sudo tee /etc/xbps.d/cosmic-local.conf
    sudo xbps-install -S cosmic-desktop-minimal

cosmic-monitor and cosmic-viewer are not in the minimal meta package, so
install them separately: `sudo xbps-install cosmic-monitor cosmic-viewer`.

**Upgrading from 1.10.0.** I only tested this path. The meta packages have
unversioned dependencies, so a plain upgrade of `cosmic-desktop-minimal` will
not pull in the new versions. Name the packages explicitly. Run this from a
text console (Ctrl+Alt+F2) with COSMIC logged out, then reboot.

Optional dry run first: add `n` to the flags (`-Sun`) to list the transaction
without changing anything.

    sudo xbps-install -Su cosmic-applets cosmic-applibrary cosmic-bg cosmic-comp \
      cosmic-edit cosmic-files cosmic-idle cosmic-launcher cosmic-monitor \
      cosmic-notifications cosmic-osd cosmic-osk cosmic-panel cosmic-player \
      cosmic-randr cosmic-screenshot cosmic-session cosmic-settings \
      cosmic-settings-daemon cosmic-term cosmic-viewer cosmic-workspaces-epoch \
      xdg-desktop-portal-cosmic cosmic-desktop-minimal

Keep a copy of your old binpkgs and `~/.config/cosmic` as a rollback.

## Running it

Services enabled: dbus, elogind, seatd, polkitd, NetworkManager,
bluetoothd, power-profiles-daemon, greetd.

Also install `bluez` and `power-profiles-daemon`; without them COSMIC
Settings shows "backend not found" messages (see Known issues). Install
`libspa-bluetooth` too, for Bluetooth audio.

On Intel graphics, install `mesa-vulkan-intel`. Without a Vulkan driver, COSMIC's
wgpu apps fall back to OpenGL (see the cosmic-monitor entry in Known issues).
Mesa warns that Haswell Vulkan support is incomplete.

greetd with tuigreet (`sudo xbps-install greetd tuigreet`), configured in
/etc/greetd/config.toml:

    [terminal]
    vt = 7

    [default_session]
    command = "tuigreet --time --remember --remember-session --cmd cosmic-session"
    user = "_greeter"

The cosmic-session package installs /usr/share/wayland-sessions/cosmic.desktop,
which runs /usr/bin/start-cosmic.

cosmic-greeter is not part of this branch. The fork author reports he could
not get it working with elogind on Void, so a text greeter (tuigreet) is used
here.

On-screen keyboard: cosmic-session starts cosmic-osk. Show it with
`cosmic-osk show` and hide it with `cosmic-osk hide` (or the X on its top bar).
`show` is persistent: it sets an "always shown" option that survives logins until
you hide it. It types without extra configuration here.

## Optional extras

- cosmic-monitor and cosmic-viewer are not in the minimal meta package; install
  them separately (see Building).
- iPhone file transfer with KDE Connect: `sudo xbps-install kdeconnect` works
  under COSMIC without Plasma. It adds nothing to COSMIC Settings; use
  `kdeconnect-app` and `kdeconnect-settings` from the launcher. Received files
  land in `~/Downloads`.
- Launch order matters when sending from an iOS device: open the KDE Connect
  app on the iOS device first, after ensuring you've installed KDE Connect on the Void machine.
  When everything is configured, the iOS app finds the COSMIC/Void box on its
  own. You may need to tap "Refresh devices" in the iOS app. Both devices must
  be on the same Wi-Fi network. This is the only issue I have noticed so far.
- Prebuilt packages: the fork author also publishes an x86_64 binary
  repository (glibc and musl); see the README at the Codeberg link above for
  the current URL. I built from source and have not used it, so I cannot
  vouch for it.

## Known issues

- **cosmic-settings-daemon pins one CPU core at 100% from login.** Fixed in
  this branch (cosmic-session 1.0.8_2); this is what to look for if you're on
  an older build. On 1.10.0 the daemon is idle after login with the patch in
  place. Symptom: `top` shows cosmic-settings-daemon near 100%
  (about 25% of total CPU on a 4-thread chip) for as long as you're logged
  in. Cause: the daemon's sound code waits for the PulseAudio server
  (pipewire-pulse) in a loop that never sleeps, and never stops if the
  server wasn't running when the daemon started. cosmic-session starts the
  daemon before it runs autostart entries, so if PipeWire is started from
  autostart (the Void Handbook suggests linking pipewire.desktop into
  /etc/xdg/autostart), it loses that race every time. The fix: a patch to
  start-cosmic that starts PipeWire inside the session's D-Bus, waits up to
  5 seconds for the PulseAudio socket, then starts cosmic-session.
  - With this branch: remove the autostart link if you made one
    (`sudo rm /etc/xdg/autostart/pipewire.desktop`); start-cosmic starts
    PipeWire now. Leaving it should be harmless (a second copy finds one
    already running), but I removed it.
  - PipeWire itself still needs the usual Void setup (wireplumber and
    pipewire-pulse in /etc/pipewire/pipewire.conf.d). Check with
    `pactl info`, which should say "PulseAudio (on PipeWire ...)".
  - The fix only applies when COSMIC is started through start-cosmic. See
    the greetd note below.
  - Quick check on an affected build: `pkill -f cosmic-settings-daemon`,
    then `cosmic-settings-daemon &` once you're logged in. If CPU drops to
    near 0, it's this. cosmic-session does not restart the daemon by itself.
  - 1.10.0 and 1.12.0 status: the daemon is linked against libpipewire (no
    PulseAudio client library in its detected dependencies), so the old race may
    be gone. On 1.12.0 it is idle after login with the patch in place. I have not
    tested a build without the patch, so I am keeping it.
- **cosmic-monitor graphs draw in the wrong place (no Vulkan driver).** Tables
  and numbers are correct, but the graphs come out oversized and offset across
  the window. Seen on Haswell graphics (i5-4210U) on both 1.0.8 and 1.10.0;
  display scaling is not the cause. Cause: Void does not install a Vulkan driver
  by default. With only the virtio ICDs present, wgpu finds no adapter
  (`enumerate_adapters: Initialization of an object has failed` in the log) and
  falls back to OpenGL, where the graphs draw wrongly. My earlier suspicion of
  Mesa's incomplete Haswell Vulkan driver was wrong, since no Vulkan driver was
  installed at all, and `WGPU_BACKEND=gl` does not help because that is the path
  it was already on. Fix: `sudo xbps-install mesa-vulkan-intel`. Even with that
  installed, a default launch still seemed to use the OpenGL adapter here, so
  force Vulkan with `WGPU_BACKEND=vulkan cosmic-monitor`. To make it permanent,
  copy `/usr/share/applications/com.system76.CosmicMonitor.desktop` to
  `~/.local/share/applications/` and change `Exec=` to
  `env WGPU_BACKEND=vulkan cosmic-monitor`. Mesa prints "Haswell Vulkan support
  is incomplete" at startup.
- **cosmic-monitor detail pages (CPU, Network, etc.) flickered** on 1.10.0, with
  stale, offset graph strips left on screen; it happened at the default window
  size and when maximized, and on both the software renderer and Vulkan. On 1.12.0
  the Details pages draw correctly here. I do not know what fixed it: the kernel
  update to 7.3.8_1 and a Mesa update (26.2.8) landed around the same time, and I
  only noticed after the kernel update, without checking in between.
- **Touchpad scrolling direction changed after updating to 1.12.0.** cosmic-comp
  1.12 defaults touchpads to natural scrolling when there is no explicit setting.
  Flip it with the scrolling toggle in COSMIC Settings' touchpad options.
- **cosmic-viewer shows an empty window when given a bare filename** from the
  terminal (`cosmic-viewer photo.jpg`). Use `./photo.jpg` or an absolute path.
  HEIC files need libde265 at build time (it is in this branch's template);
  without it they fail silently and the window stays on "No image selected". A
  brief "No image selected" while a HEIC decodes is normal.
- **Display scaling in COSMIC Settings only works when increasing.** Going
  from 100% down to 90% does nothing. Workaround: pick a lower value first
  (e.g. 75%), then scale up to 90%. Seen on one machine; not checked whether
  it is specific to Void or to COSMIC itself.
- **No time zone selector in Settings > Time & Language.** There is no
  `org.freedesktop.timedate1` service on the system bus without systemd,
  which is the likely cause (not confirmed against COSMIC's source). The
  clock and zone are fine. To change zones:
  `sudo ln -sf /usr/share/zoneinfo/<Region/City> /etc/localtime`
- **"Backend not found" / "Is BlueZ installed?" in Settings** until you
  install and enable `power-profiles-daemon` (Power & battery) and `bluez`
  (Bluetooth). With both services enabled, power profiles and Bluetooth
  (pairing, renaming the controller) worked.
- **WirePlumber logs "PipeWire's BlueZ SPA plugin is missing or broken"** until
  you install `libspa-bluetooth`. It is a dependency of cosmic-desktop-full but
  not of the minimal package.
- **Locally built packages aren't rebuilt by system updates.** After
  `xbps-install -Su`, run `ldd` on the COSMIC binaries and rebuild anything
  that reports `not found`. A full update with point-release library bumps
  caused no breakage here.
- **greetd launch path:** logging in through tuigreet with the config above
  starts COSMIC. It can go through `--cmd cosmic-session` or through the
  installed session file (`/usr/bin/start-cosmic`), depending on whether a
  session is picked. Going through start-cosmic matters now: it sets up the
  session's D-Bus and starts PipeWire first (see the CPU issue above), and
  plain `cosmic-session` skips both. Using `--cmd start-cosmic` in the
  tuigreet line is probably the safer choice; I have not tested that change.
- **COSMIC's log output goes to tty7.** cosmic-session writes its own
  messages and those of every COSMIC component to its terminal, which with
  greetd is the console under the desktop (`vt = 7`), so you never see
  them. To read the last screenful:
  `sudo cat /dev/vcs7 | fold -w 160 | grep -v '^ *$' | tail -40`
  (adjust 160 if the lines wrap oddly). Harmless messages you'll see there:
  "Failed to sync with greeter. Permission denied", "failed to start
  cosmic-greeter" (not installed; tuigreet is used instead), "Failed to
  connect to journald", "unable to start systemctl --user set-environment"
  (cosmic-session trying systemd tools), RTKit "ServiceUnknown" errors from
  PipeWire, WirePlumber's missing logind module, and
  `xdg_toplevel_icon_manager_v1 is not supported`.
- Build warnings (unused variables in cosmic-panel, dead code in cosmic-osd,
  a future-incompat note for proc-macro-error2, and for cosmic-settings-daemon a
  future-incompat note for `nom v3.2.1`, which may break a later Rust release
  until upstream moves off it) are harmless today.

## Licenses

COSMIC is mostly GPL-3.0. Void templates are BSD-2-Clause per void-packages.