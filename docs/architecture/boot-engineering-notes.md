# Boot picture engineering notes

Short, actionable lessons from authoring the boot picture of ADR-152, for the
next change to `branding/boot` in `oblivios-platform`. The design and the
renderer constraints are in
`2026-10-11-boot-picture-design.md`;
the evidence rows are `BOOT-*` in the validation matrix.

- **Simulate the renderer, do not read it once.** The renderer draws only two
  copies of the scrolling texture, so a texture narrower than the right edge of
  the window leaves part of the bar blank at some offsets. The first simulation
  used the wrong composite mode (`-compose Src`) and showed a full bar at every
  offset, so it hid the defect; a simulation needs a case that must fail before
  it is trusted. The package test now composes the renderer's drawing at twelve
  offsets and is mutation-checked with the narrow texture.
- **A test that passes first time is not yet a test.** Mutate each assertion.
  Two of the checks here were too weak: the name check was met by the mint word
  alone, and the texture-width defect was caught by an earlier unrelated check.
  Both were found only by removing the thing under test.
- **ImageMagick noise at this amplitude does nothing.** `-attenuate` with
  `+noise Uniform` changed no pixel for values up to 0.08 on an 8-bit image
  (maximum difference 0). Use `-fx` with a function of the pixel position; it is
  deterministic, and the measured maximum difference is one 8-bit level.
  `-fx` rejects built-in single letters as user symbols (`t`, `k`); use a longer
  name.
- **Check a font generator against a known output.** The glyph and kerning code
  reproduced the width of the old Aegis lockup exactly (242.3 px) before it was
  used for the new name.
- **Headless Chromium captures animation phases.** `--virtual-time-budget`
  advances SVG animation time, so a still can be taken at any phase of a loop.
- **Author renderer-facing patches twice and compare.** The package patches are
  based on the stock files; the build tree carries the earlier ADR-019 commits,
  so a delta commit is landed there. Compare `git rev-parse HEAD:<path>` of both
  routes before landing.
- **Measure the geometry the simulation assumes.** The first simulation put the
  loading texture at the top of the mask and the test passed; the renderer puts
  every texture on the bottom edge (`drawTexturedQuad` maps y upwards), so the bar
  was hidden and the picture still. A simulation counts only after one frame of
  it equals a frame captured from the real renderer on a device; this one was
  checked afterwards (5e-8 of the pixels differ on the bottom edge, 8e-5 on the
  top edge).
- **Replay the boot animation on a `userdebug` device instead of building to look
  at it.** With `adb root`: `setprop service.bootanim.exit 1` and wait until
  `init.svc.bootanim` is `stopped`, then `setprop service.bootanim.exit 0` and
  `setprop ctl.start bootanim`, and `screencap` frames 0.37 s apart. A service
  that still runs ignores `ctl.start`, which gave six identical frames and a
  false negative once. To try an asset without an image, bind-mount a copy of
  `framework-res.apk` over `/system/framework/framework-res.apk` for the replay
  (rewrite the zip with the entry replaced and run `zipalign -p 4`), confirm in
  `/proc/<pid>/maps` that the process mapped the copy (the inode of the copy),
  and `umount` and compare the hash of the original afterwards. `adb unroot`
  when done.
- **A pixel equal to the clear colour is no evidence of a drawn texture.** The
  edge colour of the loading texture equals the clear colour, so an empty window
  looked the same as a window that showed texture rows of the wrong place. Give a
  test texture a colour that cannot be the background (the track `#1A3B35` is not).
- **Replay of the boot animation on a running phone** (2026-11-03, `lynx` `2026110203`, `adb root`): `setprop service.bootanim.exit 1` and wait until `getprop init.svc.bootanim` reads `stopped`, then `setprop service.bootanim.exit 0` and `setprop ctl.start bootanim`; `ctl.start` does nothing while the previous replay still runs. The service stays up until `service.bootanim.exit` is set to 1 again. `screencap -p` of eight frames 0.37 s apart shows the segment (`#4AC2A3`, 34 pixels wide in the row 2154) in four frames and the track alone in the other four, so a check that needs the segment reads several frames. The replay is not the boot: 2.5 s after the start the process has 33 MB PSS (84 MB RSS, 71 MB of graphics in `dumpsys meminfo`, 0.72 to 0.75 s of CPU), a figure for no comparison with the stock image until one is read the same way.
- **A `bootanimation.zip` on the device hides the textures of `framework-res.apk`** (2026-11-05, `lynx` `2026110501`, tag `2026110200`): `BootAnimation.cpp` plays `/product/media/bootanimation.zip` (lookup: the apex, then `/product/media/`, `/oem/media/`, `/system/media/`) before it falls back to the built-in textures `android-logo-mask.png` and `android-logo-shine.png`, so a correct `framework-res.apk` (the two PNGs equal to the source, read with `unzip -p framework-res.apk assets/images/<name> | sha256sum`) can still boot with another picture. Tag `2026110200` added the upstream project `branding`, whose `bootanimation_zip` (a GrapheneOS logo, 540 frames of 433 x 586, 3615757 bytes) `base_product.mk` installs in every product (ADR-219). First read on a device: `adb shell ls -l /product/media` and `unzip -l` of the pulled zip; look at one frame (`part2/00040.png`). The replay of the service then shows the window pixels `000000` in every frame instead of the track `1A3B35`. Hide the zip for one replay with `adb root`, `mount -t tmpfs tmpfs /product/media`, the replay, `umount /product/media`, the hash of the zip read before and after, `adb unroot`: the same replay then showed the track in every frame and the segment `4AC2A3` in two of six. A check that reads only `framework-res.apk` passes while the real boot is wrong (the replay of `BOOT-009` does catch it); read `/product/media` first on the first image of every new tag.
- **Trimmed `bootanimation.zip` mechanics and Soong `prebuilt_media` packaging** (2026-12-14, tag `2026110200`, ADR-450): verified in `frameworks/base/cmds/bootanimation/BootAnimation.cpp` and `branding/Android.bp`. (1) A part with `count == 1` skips `glGenTextures` and reuses one texture slot (`BootAnimation.cpp:1573-1580`), so a 60 fps intro costs a single trimmed frame in GPU RAM; only looping parts (`count == 0`) cache their frames and free them via `glDeleteTextures` at exit (lines 1694-1700). (2) `f`-type parts fade out smoothly through `uFade` over `framesToFadeCount` frames on `service.bootanim.exit=1` (lines 1585-1590), and `PAUSE` holds the final frame with zero extra textures while polling exit every 50 ms (lines 1670-1680). (3) Every ZIP entry must be `ZIP_STORED` (lines 1262-1285), and `trim.txt` lets a `desc.txt` canvas carry empty bottom padding for optical vertical centring at zero GPU memory cost (`animationY = (display.height - animation.height) / 2`, lines 1600-1615). (4) `findBootAnimationFile()` (lines 663-688) looks separately for `bootanimation-dark.zip` (`ro.boot.theme=1`), `userspace-reboot.zip` and `shutdownanimation.zip`; Soong's `prebuilt_media` (`build/soong/etc/prebuilt_etc.go:74`, `branding/Android.bp:12-25`) installs `/product/media/bootanimation.zip` plus `symlinks: ["bootanimation-dark.zip", "userspace-reboot.zip"]` in one module.
- **Ink Press A1 deterministic generator pitfalls and measured host budgets** (2026-12-14, `oblivios-platform/branding/boot`, ADR-450): (1) **ImageMagick 7 `-compose Atop` leaks into `-border`:** blending `mark_muted` and `mark_color` with `-compose Atop -composite` leaves `Atop` as the active compose operator; a subsequent `-bordercolor none -border N` then composites the image onto a transparent canvas with `Atop`, zeroing alpha (`r_max=0`) on every blurred/warmed frame (`p0_0018`, `shut_0020`). Always reset `-compose Over` immediately after `-compose Atop -composite` before `-border`, and pin it with a pixel regression test (`test_mid_intro_and_shutdown_frames_render_visible_mark`) plus a visual contact sheet. (2) **ImageMagick 7 `-trim` and `fx:maxima` on `PNG32:`:** `%X`/`%Y` already include a leading `+` (use `%wx%h%X%Y`, not `%wx%h+%X+%Y`), and `fx:maxima` on opaque RGBA returns `1.0` from the alpha channel even on pure `#000000` frames (pass `-alpha off` before `fx:maxima` or `-colorspace Gray`). (3) **Headless Chromium in a restricted sandbox:** Chromium 156 fails without writable profile/XDG paths (`Failed to create headless user data directory container`, `chrome_crashpad_handler: --database is required`); set `HOME`, `XDG_CONFIG_HOME`, `XDG_CACHE_HOME` and `--user-data-dir` to a temp directory alongside `--headless=new --no-sandbox --disable-gpu --disable-dev-shm-usage --disable-crash-reporter --force-device-scale-factor=1 --default-background-color=00000000`. (4) **Measured 60 fps host outputs** (Python 3.13.5, ImageMagick 7.1.1-43, Chromium 156.0.8078.149): `bootanimation.zip` 7,519,371 bytes (`part0` max 0.68 MiB, `part1` 81 trimmed frames = 54.74 MiB GPU RAM <= 63 MB budget), `shutdownanimation.zip` 1,267,157 bytes (`part0` max 0.68 MiB, `part1` 16x16), `android-logo-mask.png` 60,947 bytes (`452 x 428`), `android-logo-shine.png` 81 bytes (`16 x 16`); two independent runs produce identical SHA-256 hashes. (5) **`frameworks/base` stock blobs offline:** the superseded `0002` binary patch carried reverse `literal` hunks matching tag `2026110200` (`ad133394d443`) blobs `5512c0ad8a83` and `c5d126392eeb` byte-for-byte; `vendor-adevtool/0001` and `device-generic-goldfish/0001` were authored against the Dec 12 post-Guardian baselines (`90c97be40e20` and `b630dd1ea016`) and should be checked against live build-server HEAD before `git am` at Task 5.
- **A generator is checked against the reference page, not only against the text of the spec** (2026-12-14, `branding/boot`): the spec quoted `clip-path: inset(0 0 100% 0 → 0)` (top down) while the approved reference keeps the bottom of its clip rect fixed and grows it upwards. The generator followed the quoted CSS and every timing, geometry and hash test passed; a contact sheet of intro frames showed the word cut at the wrong edge. `test_wordmark_reveals_from_the_baseline_up` pins the direction. The clip is computed in wordmark viewBox units with the values of the reference and of `wordmark-dark.svg` written out in `render_ink_press.py` (`WORD_VB_Y`, `WORD_VB_H`): change them with the SVG.
