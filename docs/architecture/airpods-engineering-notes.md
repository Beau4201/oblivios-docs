# AirPods engineering notes

Durable lessons from the AirPods compatibility work. Decisions are in the
decision log (ADR-106 through ADR-127), validation rows in
`validation-matrix.md`, and protocol and
platform facts in `docs/research/airpods-*.md`. This document keeps only what
a future change in this area must not rediscover. Status and open work:
`status-airpods.md`.

## Design and review

- **Verify the mechanism, not only the build.** Patch `0001` compiled and still
  leaked a device-wide SDP identity override and would have aborted the
  Bluetooth process on first registration. Read every assert, shared buffer
  and persistence path a patch touches in the live source (ADR-115).
- **Check the whole path before choosing a bridge.** `BluetoothDevice.setMetadata()`
  looked like a usable cross-process bridge but stores into a Java-side
  database in the Bluetooth process, unreachable from native SDP/L2CAP code.
  The bridge is a narrow privileged AIDL method behind a dedicated signature
  permission held only by `AirPodsApp`, feeding the existing native interop
  database (ADR-108). A bridge that trusts a peer's self-advertised UUID was
  rejected because any peer can advertise any UUID.
- **Platform assumptions are validated against the source before a plan states
  them.** The OS audio hardening ignores an app's own volume calls, so lowering
  the music volume needs a narrow Bluetooth call (ADR-127), not a privileged
  audio permission. `isMusicActive` stays true about 12 seconds after a pause
  and turns true about 2 seconds after a play key. Error Prone rules apply only
  in the module build, not in the host `javac`.
- **A setting that "has no effect" may be an unimplemented host function.**
  Automatic ear detection is a host function: the pair reports where the pods
  are (`0x0006`) and nothing but the host acts on it. Conversation awareness
  works the same way: the pods never lower the music volume themselves.
- **The AirPods serve one L2CAP client.** A probe run needs the app stopped
  first (`am force-stop`).
- Names in a plan must be read from the tree. The Bluetooth APEX is
  `com.android.bt`, not `com.android.btservices`.
- **A caught exception hides a missing privilege.** `setRemoteAlias` needs a
  companion-device association or `BLUETOOTH_PRIVILEGED`; the app caught the
  `SecurityException` silently, so the rename reached the pair but the phone's
  alias, and the Name row, kept the old value (`AIR-170`). Log or surface a
  refused privileged call, and check the platform API record for the caller's
  privilege before a plan promises a side effect.
- **A page built from SettingsLib needs Settings' base fragment, not only its
  theme.** The theme alone gives the toolbar and colours; the rounded card
  grouping comes from `SettingsBasePreferenceFragment`. The conformance check
  found it as 15 violations in both themes (`AIR-166`).
- **The model number differs between the pods of one pair.** The page showed
  `A3048` where an earlier capture had `A3047`; the two numbers are the left and
  right bud of the AirPods Pro 2 (USB-C) `[assumption]`. A test that compares the
  model number needs both values or the pod that is primary.
- **A build that finishes in a fraction of the planned time is verified in the
  log and on the files before it is believed.** Image `2026100211` took 3.5
  minutes against 80 planned because only five partitions changed; the log, the
  checksum of the flashset and the required-packages check confirmed it.
- **Settings' group adapter draws the cards, and its base fragment moves every
  `FooterPreference` to the end of the page.** A preference that should lie on
  the page colour (the rings) marks itself with `GroupSectionDividerMixin`; room
  between two rows is a `SpacePreference`; a footer that belongs to one section
  cannot stay in it, so the page has one footer for all of them.
- **The notification tap that opens Settings' device details** uses the action
  `com.android.settings.BLUETOOTH_DEVICE_DETAIL_SETTINGS` with the bundle
  `device_address` under `:settings:show_fragment_args`, as Settings' own
  `BluetoothKeyMissingReceiver` does `[verified-in-source]`.
- **SystemUI asks the provider too, not only Settings.** A provider found through metadata key 25 is
  also read by SystemUI's volume panel (setting id 1001, `DEVICE_SETTING_ID_ANC`) as uid 10150, through the
  same SettingsLib repository. An unexported service refuses that bind with a `SecurityException`, which
  SettingsLib did not catch (ADR-182). "Only Settings binds this" needs a check of every caller of the
  shared repository, including the log of `stallion`'s SystemUI, not a check of Settings alone.
- **A report that ear detection "does not act" may be an image without the code.** The owner's reports of
  2026-10-20 matched ADR-172, and the proof was one string: the broadcast action of the receiver was absent
  from the dex of the installed app, while the strings of the older receivers were present. Check the
  installed artefact before reading the source for a cause.
- **The pair ignores every listening mode write while neither pod is in an ear**
  (`AIR-192`). A report that a mode "does not take" starts with the ear state.
- **A bounded new input type is `UnrecognisedMessage`, not an error**, when its
  range comes from third-party notes: a malformed frame ends the session after
  eight in a row.

## Testing

- Run a plan's code before trusting it. Running it in disposable copies found a
  repeated "both out" report that put audio back on pods that were not worn, two
  codec tests asserting the opposite of the new behaviour, and a conversation
  check that missed levels `03` to `05`.
- A test of a lock counts only if removing the lock fails it. The first
  concurrency test passed five of five without the lock.
- A surviving mutation is information: the test has a gap, or two layers guard
  the same thing on purpose. State which.
- Host checks and the compile gate cannot find device defects. Run every open
  row on the flashed image, collect all defects, then build once. Do not
  rebuild per finding.
- Do not start a timed capture until the owner confirms the app is open, and
  syntax-check on-device scripts with `sh -n` first.
- **A page that redraws on a timer never becomes idle.** `uiautomator dump`
  waits for about a second without events and answers `ERROR: could not get
  idle state`, or returns the previous window. A poll must redraw only when
  something changed.
- **A tap from a stale dump hits another row.** One did, and toggled sleep
  detection on the owner's pair. Before every tap compare the top activity and a
  fresh dump of the same screen, and read the setting back afterwards.
  `am force-stop` of the app (every probe read) also closes the open page, so a
  test driver reopens it after each measurement.
- **Native Settings buttons did not react to `adb input tap`** on the device
  page; the same buttons of the own page did. Test through the own page and ask
  the owner for the native one.
- **Never run `git apply` after a glob in an `&&` chain in zsh.** `rm -rf dir/*`
  failed on "no matches", the chain stopped, and the next line applied the
  diffs to the real repository. `git apply -R` with the same diffs restored it.
- **`cmd | tail` hides the exit code.** A failed docs gate was followed by a
  commit. Read the gate's last line before committing, or use `pipefail`.
- **A log filter must match both logcat formats.** `logcat -v time` writes
  `Tag(pid): text` and the default writes `Tag: text`. A pattern with `Tag: `
  counted zero session frames after a restart and produced a wrong "no frames"
  claim that had to be retracted. Count with `Tag.*text`, and count a known-good
  period first.
- **A recording in the camera app does not test the pods' microphone;** it
  records through the phone's own microphone. A valid check is a page that calls
  `getUserMedia` and shows the level, served from the workstation over
  `adb reverse` (`localhost` is a secure context), compared across the settings
  with only one pod in the ear (`AIR-189`: -82.5 against -52.6 dBFS).
- **The volume keys change the speaker volume while the pods are out of the
  ears.** The pods' volume changes only while audio plays through them, so a
  loudness test presses the keys during the sound (`AIR-190`).
- **A Settings page reads the config once and then follows the published
  list.** The provider publishes an empty list when the session ends and the
  values when it is up again, and the config of a recognised pair without a
  session still lists every row, so an open page gets its rows back without
  being reopened (`AIR-194`, 2026-10-05). Before that change the open page kept
  only the default rows after a case cycle. Two `BACK` presses from a page
  opened from the device page can leave Settings.
- **Revoking a runtime permission kills the process.** After `pm grant` the
  session starts again only through a broadcast to `ConnectionReceiver`
  (`AIR-156`).
- **An exception in a Binder method of the app crashes the caller.** Settings
  is the caller of the config provider; a `SecurityException` from
  `BluetoothDevice.isConnected` with `BLUETOOTH_CONNECT` revoked crashed
  `com.android.settings` (`AIR-156 (d)`). Every Bluetooth call on a path that
  Settings can reach catches `SecurityException`.
- **A `user` build logs only the lifecycle lines of the app.** The debug lines are off (`isDebuggableBuild()`), and `onLinkUp` returns without a line when the pair is not recognised, so a missed first connection on `stallion` left no trace (`AIR-197`). Add a log line for the not-recognised return if it recurs. Since platform `78282fa` (not in an image yet) the ear controller logs the ear count and its decisions on every build.
- **A foreground service needs a notification object, not a granted
  `POST_NOTIFICATIONS`.** Without the grant the service stays foreground and
  the package has no notification record, so the app shows none (ADR-138,
  `AIR-172`).
- **Read a control's start value before a test moves it.** The start value of
  the volume-while-speaking slider was lost in `AIR-168` and could not be
  restored.
- **A control that the pair does not report cannot be read back.** Its row is
  proven only by the owner's observation of an effect: toggle it and compare,
  with the other state as the control (`AIR-188`, `AIR-189`: no effect).

## Build and deployment

- Every app change is an image build. `adb install` of a rebuilt system app is
  refused because system package updates need an fs-verity signature, and
  disabling verity would lower security. After a module build, an image with
  the previous numbers takes about 5 minutes; after a Bluetooth module change
  about 80 minutes.
- A named-target build also refreshes the staging copies in `out-lynx`. Use a
  new `BUILD_NUMBER` for every image. A module build reuses the last image's
  `BUILD_NUMBER` and `BUILD_DATETIME`.
- `frameworks/base` and `packages/apps/Settings` are separate git repositories.
  Generate patches with `git format-patch --relative`; tree-root paths make
  `git am` fail and leave `.git/rebase-apply`.
- A component-less `AirPodsApp` made R8 remove every class (no entry points),
  so dexpreopt failed on a missing `classes.dex`. `dex_preopt` was disabled
  temporarily and had to be removed with the first manifest component.
- `check-required-packages.sh` fails on a forbidden package (a test install that can
  linger in `out-lynx` staging). Remove it with `m installclean` (staged product
  output only, not the compile cache), then rebuild.
- `m -k` without a number is keep-going without limit, so one run collects every
  remaining failure.
- `.claude/hooks/check-official-build.py` matches only a bare `m` or
  `m -j<N>`. `m -j6 -k` and `m installclean` are not mechanically enforced;
  set `OFFICIAL_BUILD`, ccache and `OUT_DIR` in the script anyway.
- Flash sets are hardlinked copies (`cp -al old new`, then `rsync` only changed
  files). Verify each with `sha256sum -c` against hashes computed on the server.
- Commands handed to the owner must set every environment variable they need
  (`ANDROID_PRODUCT_OUT`) and use the real `user@host` or none.
- **Search the implementers of an interface, not only its callers.** The compile
  gate found a debug sink that had not been given the new members of
  `AirPodsCommandSink`.
- **A new `@SystemApi` rebuilds about 4000 steps (81 minutes); an app-only change
  takes about 4.5.** Land the platform change first, then iterate on the app.
- **A patch made with `git format-patch` carries the git identity of the
  authoring repository**; the repository copy of a patch gets the build identity
  like the earlier patches, and `SOURCE.md` says so.

## Device handling

- Tap only from a fresh `uiautomator` dump of the same screen, and read back
  from a fresh dump. Blind taps at fixed coordinates changed real settings.
  Find controls by `resource-id`, not by an English content description, so
  pseudolocales work.
- `adb shell settings put global k "a;b"` lets the device shell split at `;`.
- The device masks four bytes of a Bluetooth address in `dumpsys` and logcat.
  The full address is visible in a screenshot of the device page and must
  never be committed. A debug tool that finds the device by name avoids typing
  or logging it.
- `adb` drops when the phone locks, which stops a logcat capture; `logcat -c`
  erases the evidence of the previous step.
- `SubSettings` with the device fragment is not exported. Open the page through
  the gear in the connected-devices list.
- A per-app locale (`cmd locale set-app-locales com.android.settings --user 0
  --locales ar-XB`, reset with `""`) tests Settings' RTL and expansion without
  changing the system language. It does not reach the provider's strings.
- `screenrecord` frames: use `ffmpeg -fps_mode passthrough`; the per-frame luma
  of a crop (`signalstats`) shows a step when a stock drawing appears.
- The app process is cached and frozen after about 30 seconds. Putting the
  AirPods in the case and out again produces an `ACL_CONNECTED` event that wakes it.
- Read `dumpsys activity broadcasts` before relying on a broadcast for a manifest
  receiver: `BOND_STATE_CHANGED` shows `SKIPPED ... Background execution not
  allowed` for the app in the background, while `ACL_CONNECTED`,
  `ACL_DISCONNECTED` and the A2DP and hands-free connection broadcasts are
  delivered (`AIR-199`). A handler for the bond change only ran after the process
  registered the receiver itself; code that sat in the manifest branch never ran.
- On a first pairing the bond completes before the service discovery delivers
  the UUIDs (bond, then UUIDs and the A2DP connect within 0.4 s), so recognising
  the pair at the bond event fails. The first audio profile connection is the
  first event that sees the UUIDs.
- A stock Settings page for a bonded pair with a running session means the
  provider tags (key 25) are missing: read the stored keys in the `Custom
  Metadata` table of `BluetoothStorageManager.Database` in `dumpsys
  bluetooth_manager`. The platform drops all keys of a pair at the unbond.
- With the audio profiles of the pair switched off in Settings the pair raises no
  ACL link, so a session without audio cannot be made that way. After
  `am force-stop` the process starts again from an explicit broadcast of an
  unhandled action to the receiver; the shell cannot send `BOOT_COMPLETED`.

- The pair sends its full settings burst (18 control frames) only while the
  phone holds it as a connected audio device. Check `dumpsys bluetooth_manager`
  for `Connected count: 1` before every read; on a link the probe raises itself
  the pair sends a thin set, and every control then reads `absent`.
- A write can land while every read returns `absent`: a run on a disconnected
  pair still left two controls changed. After such a run read every control in
  a full burst, compare with the starting table and restore the differences.
- The probe's write cycle must stop on `absent`; `aap-write-test.sh` itself
  does not.
- Opcode `0x0017` frames carry the pair's serial number. The probe prints 64
  bytes of them, never the whole frame; decode them in a scratch file and do
  not paste a decoded string into chat.
- A listening-mode change by the owner's long press during a capture changes
  `0D`. Record it as the owner's change, do not restore it without asking.
- Play sound from Find My is not visible on the accessory channel, so it cannot
  be measured from the phone.

## Shell pitfalls

- Never use `pkill -f` with a pattern that appears in the command itself; it
  kills the tool shell (exit 144). Use PIDs.
- In zsh `"$O:core"` is parsed as the modifier `:c`; use `${O}`. An unquoted
  variable is not split in a loop; write a bash script.
- `grep -c` exits 1 on zero matches; guard with `|| true` inside monitors.
- Filter a process check on `args`, not `comm`.
- A monitor expires after 30 minutes. A workstation or link pause can show as a
  false "unreachable".
- **A session end is not a link decision.** `STREAM_ENDED` arrives 4 ms after the
  ACL timeout, before the audio profiles disconnect (37 to 39 ms later). Restoring
  the audio route in the session end handler made the pods the active A2DP device
  just as A2DP went away, and the becoming-noisy broadcast paused the music on the
  phone. State that the stack tracks itself (here the route, forgotten on A2DP and
  hands-free disconnect) is restored only after the link is known to be up
  (ADR-154, `AIR-200`). Read the order of the events in a `logcat` capture before
  fixing a "pauses by itself" report.
- **The session opens before the audio profiles connect.** On `stallion` the first
  frame came 537 ms after the session start and A2DP and HFP became active 0.2 to
  0.3 s later. A route-away driven only by the ear count runs once, finds no active
  device and leaves the app believing the route is gone, so pods that connect out of
  the ears play (ADR-172, `AIR-201`). State kept by the app about a stack-side effect
  is re-applied on the stack event that undoes it, not only on the app-side event
  that caused it.
- **The Bluetooth volume has no software ceiling on the phone.** With absolute
  volume the phone maps the music index linearly to AVRCP (index 12 of 25 is 61 of
  127) and applies no curve; `dumpsys audio` shows the behaviour as
  `DEVICE_VOLUME_BEHAVIOR_ABSOLUTE` and the safe media volume as disabled. A
  report that the maximum is soft is therefore about the pods or the source level,
  not about a phone setting.

## The connection sheet and picture-in-picture (2026-11-02, ended by ADR-277)

- The sheet starts a translucent activity in a new task from a service. `ActivityStarter` sets `mUserLeaving` for every start without `FLAG_ACTIVITY_NO_USER_ACTION`, so the app below gets `onUserLeaveHint`; `TaskFragment.shouldAutoPip` skips auto-enter picture-in-picture when the resuming activity is translucent, so the auto-enter path is not the one a fullscreen video takes `[verified-in-source: frameworks/base/services/core/java/com/android/server/wm]`.
- That a browser enters picture-in-picture on `onUserLeaveHint` is `[assumption]`. The sheet start now carries `FLAG_ACTIVITY_NO_USER_ACTION`; the device row is not run.
- Superseded 2026-11-20 (ADR-277): the owner reported again, on `stallion`, that with a series in picture-in-picture the pods put in send the phone to the home screen and close the window, and chose to remove the sheet instead of waiting for a run of the guess above. `AirPodsRuntime` no longer registers `ConnectionSheetTrigger`; the activity, the trigger, `ConnectionSheetPolicy`, its host check and the `START_ACTIVITIES_FROM_BACKGROUND` declaration and privapp allow-list entry stay in the tree, unused (`USE_FULL_SCREEN_INTENT` was already removed under ADR-137 and is absent from `AndroidManifest.xml` and `privapp-permissions-org.oblivios.airpods.xml`, `[verified-in-source]` 2026-11-30).

## Sound from pods that are out, a stop on insertion and no audio after a reboot (2026-11-20, `AIR-205` to `AIR-207`)

The owner reports three defects on `stallion` `2026110503`: sound sometimes plays from the pods while they are in the case, the audio stops for a moment when a pod has just been put in, and after a reboot with a player running (Spotify) the audio is gone when the screen goes off. They come rarely and cannot be made on demand (owner), so the cause is read from the source and from the log of the day; no cause is established. The candidates, each with what supports it:

- **The ear gate is only in the app `[verified-in-source: airpods/app/src/org/oblivios/airpods/app/EarDetectionController.kt]`.** `ROUTE_AWAY` and the pause run only on an ear report of a running AAP session and on the active-device broadcast. With no session (the first connection after an update, `AIR-197`), a frozen or killed app process, or a report that does not come, nothing takes the pods off the audio route. `[measured: lynx 2026111501, events log]` the app process is frozen (`am_freeze`) and killed as a cached empty process (`am_kill ... empty #39`, 20:27:28) when no session runs; it starts again only for a connection broadcast (`AirPodsSessionHost.resume`), about 14 s after a boot (`AIR-139`), and the stack has the pods active with no gate in that time. `onAudioActive` (`AIR-201`) is in the dex of the app on `stallion` `2026110503` and on `lynx` `2026111501` `[measured: strings of classes.dex, 2026-11-20]` (a first version of this note said it was missing on `stallion`, from the candidate table, which was stale): the owner's reports come with that code installed, so the active-device route-away does not cover them, and the gaps above (no session, a frozen or killed process) stay the candidates.
- **A pause and a route away on a report of zero, with no debounce `[verified-in-source: EarDetectionPolicy.onEars]`.** When the count falls from 1 or 2 to 0 the policy returns `PAUSE_FINAL` and `ROUTE_AWAY`; the pause is final and never resumed, and a later `0 to 1 or 2` only routes back. The only smoothing is the coalescing of the controller (`MIN_GAP_MS` 100 ms). A report of 0 while a pod is being seated, or between two reports, would pause the player and take the pods off the route at once: audible as a stop that the owner has to undo. That the pods report a 0 while a pod is seated is `[assumption]`.
- **A route flap at a connect `[verified-in-source: EarDetectionPolicy.onAudioActive]`.** The pods become the active device when they connect; if the last report is still 0 (the case) the policy routes away, and the first in-ear report routes back: the sound leaves the pods and returns after one A2DP setup.
- **A memory spike at the screen-off `[measured: lynx 2026111501, events log of 2026-11-19]`.** Ten of ten `screen_toggled: 0` were followed within 15 ms by `uc_start_user_internal: [12,0,0]`, the lock-time start of the decoy user, and `[measured: the section "Decoy start, memory and unlock timing" of the Duress notes]` a decoy unlocked in the background starts 38 processes and 2.0 GB PSS in 14 s while the device is locked; `frameworks-base/0014` and `0015` (hold back `BOOT_COMPLETED`, stop the warm decoy at every unlock) are in the `lynx` images since `2026111101`, and `2026110503` is older. On `stallion` swap is full about 30 s after an unlock (`MEM-020`). That this kills the player or the audio path at the screen-off after a boot is `[assumption]`: no kill of a player is in the log, because the events buffer held 70 seconds and no owner session.
- **The freezer kills `com.android.bluetooth` `[measured: lynx 2026111501, events log]`.** Twice in that window: `excessive binder traffic during cached` (20:16:26.866) and `Sync transaction while frozen` (20:17:09.058, after `am_freeze` at 20:17:08.747) at `adj -700`, while the foreground user was the decoy (a Duress switch); the process came back under user 12 and then user 0. A kill of that process ends the A2DP stream until it is back, which would sound like a stop on a connection. Not seen in an owner session, so not shown to be the cause.
- **A user build keeps no evidence.** `EarDetectionController` logged its decisions only when `isDebuggableBuild()`. Platform `78282fa` logs the ear count (`pods in ears: n`) and every list of actions on every build, with no address; the next `stallion` build is the first that can show which of the candidates happens. The log buffer of a `user` build holds minutes, so the owner reads it (`adb logcat -d -s AirPodsEars`) right after an event.

- **`stallion` is not stalled on swap or disk; its 500 percent iowait is a count that matches no I/O `[measured: stallion 2026110503, adb reads of 2026-11-20 02:23 to 02:45]`.** `top` shows 446 to 516 percent iowait on 8 cores, and `/proc/stat` shows `procs_blocked` 34 (35 for a moment under load) in twelve samples over 24 s. The count sits on 7 of the 8 CPUs (cpu0 to cpu6 hold 4.7 to 5.7 million iowait ticks, cpu7 0.03 million), so every idle CPU time but one is booked as iowait. Meanwhile `sda` did about 19 reads and 96 writes in 8 s with `inflight=0` and 0.5 percent busy time, `zram0` 287 reads in 8 s, swap-in ran at 118 pages per second, and `ps` lists no task in `D` but two kernel threads that always sleep there (`decon0_kthread`, `dhd_rpm_state_thread`). Memory is not short: zram holds 5.1 GB in 1.16 GB, 2.5 GB are free or cached, `MemAvailable` is 1.4 GB. So a floor of about 34 tasks is counted as waiting for I/O and does no I/O. Which tasks they are is not found: the block-I/O delay field of every thread reads 0, and `wchan` and the freezer cgroups are not readable from the shell; the 15 `csf_kcpu_worker` threads of the Mali driver and the frozen cached processes are groups that could hold such a count, and neither was tested. It uses no CPU. The idle governor is `teo` (read), which does not read the iowait count, so a shallow idle state because of it is not expected; deep-sleep residency is 37 percent on cpu0, 65 percent on cpu4 and 92 percent on cpu7 (the one CPU without a counted task), which also differs by core for other reasons and proves nothing about the count. The same read on `lynx` would show whether it is the Pixel 10a kernel or the OS: not run, the phone was not attached. A first version of this note read it as a swap stall and as a candidate for all three audio defects; that was wrong and is withdrawn.
- **The events buffer of `stallion` `[measured]`.** The buffer held only 1 h 34 min (00:49 to 02:23): Spotify, `android.process.media` and `firefox:media` died as cached processes at 00:58:29 to 00:58:32 (state 16 and 19, no `am_kill`, so killed by the low-memory killer), and the AirPods app (`org.freeholdos.airpods`; the package was not renamed on this image) stopped its session service at 01:05:14 after 91 minutes, was frozen at 01:05:44, died cached at 01:20:26 and started again for a connection broadcast at 01:28:48 with the service up 0.5 s later. In that 23 minutes no session gated the route. No ear report, route decision or kill of the Bluetooth process fell in the window.
- **What a build of the tree head carries `[measured: read-only over SSH, 2026-11-20]`.** `frameworks/base` of branch `oblivios-2026110200` has 56 commits since the build date of `2026110503` (2026-11-05 18:16 UTC): 55 are the Duress and decoy picture round (ADR-274), among them `0014` and `0015`, and one is the rename to ObliviOS (ADR-224); `packages/modules/Bluetooth` and `vendor/oblivios/airpods` hold only the rename and the re-vendored jar. Platform commits of the day: `5159762` (screen recording hidden), `ca6706f` (no sheet), `78282fa` (ear controller log), `0ce619c` (notice counts for the patch).
- A live capture of `stallion` (`logcat -b all` over USB) was started at 02:27 on 2026-11-20 and stopped by the owner a few minutes later without an event in it: the owner does not keep the phone connected, so the log is read by hand after an event, and the ear controller log of `78282fa` is what a build must add.

No fix was made on 2026-11-20 for the second and third defects: a debounce or a final pause changed on a guess would move the defect.

### Source audit and independent adversarial review (2026-11-30)

Live build-tree inspection (`packages/modules/Bluetooth@8830c44438`, `frameworks/base@4097b1b9040d`, `vendor/oblivios/airpods@b99b418`, `vendor/google_devices/stallion`) and local source audit (`oblivios-platform/airpods@78282fa`, `oblivios-services/airpods-core`), followed by a fresh-context adversarial review whose findings were re-verified line by line against source, established concrete causes for `AIR-201`/`AIR-205`/`AIR-206`, narrowed `AIR-207`, and catalogued remaining AirPods defects.

**Verified root-cause chain for `AIR-201`, `AIR-205` and `AIR-206` (`[verified-in-source]`):**

1. **No stack-side connect gate plus 400 ms synchronous opening sleep:** On case open, `ActiveDeviceManager.profileConnectionStateChanged` (`ActiveDeviceManager.java:395-396`) posts `handleA2dpConnected` (`:478-533`) and `handleHfpConnected` (`:545-610`), which call `setA2dpActiveDevice(device, true)` and `setHfpActiveDevice(device)` immediately. `A2dpService.setActiveDevice` (`A2dpService.java:474-561`) activates the native A2DP route and calls `AudioManager.handleBluetoothActiveDeviceChanged` before `ACTION_ACTIVE_DEVICE_CHANGED` is broadcast later from `handleAudioDeviceAdded` (`:1085`). Meanwhile a frozen/killed `AirPodsApp` cold-spawns (~335 to 536 ms with exec spawning `[measured]`), opens L2CAP PSM `0x1001`, and `AirPodsSession.sendOpeningFrames` (`AirPodsSession.kt:167-173`) sleeps `200 + 200 = 400 ms` synchronously before `readLoop` begins reading.
2. **Cross-profile re-activation plus `A2dpService.mExposedActiveDevice` stale suppression (pods stay permanently active in the case):** If A2DP connects first and is routed away (`mA2dpActiveDevice == null`, while `mA2dpConnectedDevices` still contains `device`), `handleHfpConnected` (`ActiveDeviceManager.java:567-569`) unconditionally re-activates A2DP (symmetrically in `handleA2dpConnected:500-502`). Likewise, `routeAirPodsAway` (`:1893-1908`) runs on a Binder thread while a queued `handleHfpActiveDeviceChanged`/`handleA2dpActiveDeviceChanged` on `mHandler` (`:991-1002`, `:1087-1097`) sees the sibling profile `null` while still connected and re-activates it. Because `A2dpService.removeActiveDevice` (`A2dpService.java:414-442`) does not clear `mExposedActiveDevice` (cleared asynchronously later in `handleAudioDeviceRemoved:1096`), a re-activation arriving before `onAudioDevicesRemoved` hits `device.equals(mExposedActiveDevice)` in `handleAudioDeviceAdded` (`:1068`), returns `false`, and suppresses `ACTION_ACTIVE_DEVICE_CHANGED`, so `EarDetectionController` (`AIR-201`) never hears of the re-activation.
3. **`thinCheck` 10 s restart actively puts out-of-ear pods back on audio:** `AirPodsSessionHost.thinCheck` (`AirPodsSessionHost.kt:148-157`) closes the session after 10 s when `Feature.LISTENING_MODE` has not arrived (always on models without listening-mode reports, or on slow bursts). `ended()` (`:273`) calls `ears?.end()`, `EarDetectionPolicy.end` (`EarDetectionPolicy.java:107-112`) emits `ROUTE_BACK_IF_LINKED`, and because the BR/EDR ACL link is still up `EarDetectionController` calls `setAirPodsAudioRoute(false)` and routes audio back into pods in the case. `ended()` (`:270-296`) also fails to cancel pending `thinCheck` and `retry` callbacks.
4. **Partial-profile disconnect wipes surviving profile tracking:** Both `handleA2dpDisconnected` (`ActiveDeviceManager.java:757`) and `handleHfpDisconnected` (`:780`) call `mAirPodsRoute.forget(address)`, clearing both profile bits; if HFP drops while A2DP is routed away, putting pods in the ears calls `routeAirPodsBack` and finds no record (silent pods). In addition, `routeAirPodsBack` (`:1917-1934`) pops the tracker before checking whether `setHfp/A2dpActiveDevice` succeeded and does not check `mA2dpConnectedDevices`/`mHfpConnectedDevices` or `mPendingActiveDevice`, while `routeAirPodsAway` (`:1896-1906`) records state before checking success.
5. **Death-watch leak and stale-token race:** `AdapterService.setAirPodsAudioRoute` (`AdapterService.java:2423-2427`) installs `watchAirPods` before `routeAirPodsAway` succeeds, never calls `unwatchAirPods("duck:" + address)`, and `unwatchAirPods` is never called on ADR-154 link-drop end, profile disconnect, `BOND_NONE` (`:4720-4725`), `setAirPodsIdentity(false)`, or `cleanup()`. Because `watchAirPods` (`:2465`) returns `true` early when `containsKey(key)` holds, a restarted process's token is ignored and a delayed `binderDied` from the dead process deletes the entry and calls `routeAirPodsBack(device)` over the live hold.
6. **Route-away latency and app-side ear-detection defects:** `EarDetectionController.waitUntilSilent` (`EarDetectionController.kt:152-158,191-200`) polls `audio.isMusicActive` for 500 ms even though Android keeps `isMusicActive` true for about 12 s after pause; `AdapterService.setAirPodsAudioRoute(away=true)` (`:2422`) also blocks behind `restoreAirPodsMusic` fade (up to 920 ms, 23 steps x 40 ms on Pixel 0..25 Bluetooth music range) while holding `AirPodsIdentityTracker.mLock`, compounded by `AirPodsSessionHost.kt:252-254` dispatching `ears?.onEars(0)` and `duck?.onPodsOut()` concurrently. `EarDetectionPolicy.onEars` (`EarDetectionPolicy.java:63-74`) has zero debounce on `1/2 -> 0` (any transient `0` triggers irreversible `PAUSE_FINAL` + `ROUTE_AWAY`, `AIR-206`). `EarDetectionController.route` (`:215-221`) ignores a `false` return value after `EarDetectionPolicy` has already flipped `routedAway`. `AirPodsSessionHost.onLinkUp` (`:112-124,139`) sets `target = device` before `startForegroundService`, so a failed `startForegroundService` or `startForeground` (`AirPodsSessionService.kt:27-33`) leaves `target != null` with `session == null`, permanently wedging `onAudioConnected` (`AIR-197`). `AapCodec.placement` (`AapCodec.java:269-274`) rejects placement bytes outside `0..2`, dropping `EarState` and terminating the session as `PEER_MISBEHAVED` after 9 rejections if a single/disconnected pod reports `0x03`.

**`AIR-207` narrowing (`[verified-in-source]`):**

- Ruled out as direct `ACTION_SCREEN_OFF -> stop audio` paths in live source: `AudioService` (`:1475-1488,12370-12375`, only disables `RotationHelper` and sets `screen_state=off`), Bluetooth `DisplayListener`/`AdapterSuspend` (`DisplayListener.kt:49-60`, `AdapterService.java:1134-1147`, no `bluetooth.suspend.*` property set in `vendor/google_devices/stallion`), `BluetoothService.onUserStarting`, `SystemServerAdapter.registerUserStartedReceiver`, `MediaSessionService.onUserStarting`, `GrabDetectionService`, Compartments/Exit, and `AirPodsApp`.
- Remaining candidates require one on-device capture on `stallion` immediately after reproduction (`adb logcat -b all -d | grep -iE "screen_toggled|am_kill|am_freeze|am_proc_died|AudioService|MediaFocus|BECOMING_NOISY|ActiveDeviceManager|A2dpService|AirPodsEars|spotify"` and `adb shell dumpsys activity exit-info com.spotify.music`): boot-window memory pressure and `lmkd`/freezer on `2026110503` (missing decoy patches `0014`/`0015`, 10-minute `no_kill_cached_processes_post_boot_completed_duration_millis`), Spotify battery optimization or foreground-service promotion post-reboot, delayed `BOOT_COMPLETED` waking `AirPodsApp`, and proprietary Pixel 10a Audio HAL `screen_state=off` interaction with A2DP hardware offload (`vendor/google_devices/stallion/sysprop/vendor.prop:50-51,110`).

**Additional AirPods defects verified in source (2026-11-30):**

- **Uncaught `SecurityException`:** `AirPodsSessionHost.onLinkUp` (`:113`), `onAudioConnected` (`:139`) and `resume` (`:179`) call `device.bondState`, `device.uuids`, and `device.isConnected` outside `try/catch (SecurityException)`, crashing the app if `BLUETOOTH_CONNECT` (`fixed="false"` in `default-permissions-org.oblivios.airpods.xml`) is revoked.
- **`ConversationDuckController` desync and shutdown bugs (`ConversationDuckController.kt:63-69,91-123`):** `policy.onLevel(1)` sets `policy.lowered = true`, then `lower()` returns early when `!audio.isMusicActive` or IPC fails, leaving `ducked == false`, `rearmSilence` unarmed, and `policy.lowered` stuck `true` until an end level arrives. `end()` never cancels the `silence` `ScheduledFuture` and both `ConversationDuckController.end()` and `EarDetectionController.end()` (`:112-119`) guard shutdown with non-atomic `@Volatile ended`.
- **Bluetooth lock-hold, fade desync and lock discipline (`AdapterService.java:2416,2446`, `ActiveDeviceManager.java:1894,1918,1936-1939,1955-2003`):** `AirPodsIdentityTracker.mLock` is held across `ActiveDeviceManager.mLock`, Binder IPC to `AudioManager`, and `fadeAirPodsMusic`'s up-to-920 ms sleep loop (violating `ActiveDeviceManager.setA2dpActiveDevice`'s own lock release); `AirPodsDuckTracker` records the final target before the fade finishes so any interrupted/clamped fade never restores; `forgetAirPodsRoute` runs without `mLock`/`mAirPodsDuckLock`; A2DP disconnect while ducked leaves the lowered volume saved in `AvrcpVolumeManager`.
- **`FindSoundController` TOCTOU and missing `ended` flag (`FindSoundController.kt:55-115`):** `available()` and `buildTrack()` run outside `lock` and `start()` sets `playing = true` without re-checking `available()` or an `ended` flag, allowing a 2093 Hz beep for up to 250 ms into a newly inserted pod or after session end.
- **`AirPodsSessionHost`, `AirPodsSession` and `AirPodsRuntime` lifecycle bugs:** `resume()` (`AirPodsSessionHost.kt:179`) does not check existing `target`/`session` (double `onLinkUp` on cold start) and overwrites `target` if a second AirPods pair connects; `connect()` (`:214-232`) reads five `SharedPreferences` files on the main thread and starts `AirPodsSession` without controllers if `service == null`; `ended()` (`:290-291`) leaves `target` set on `UNSUPPORTED`/`PEER_MISBEHAVED`; `AirPodsSession.kt:116` assigns `output` outside `writeLock` and never interrupts its `refresh`/`watchdog` threads on `close()`; `ConnectionReceiver` (`AirPodsRuntime.kt:101-110`) ignores `BOOT_COMPLETED` when the process already started (`writer != null`, `EXTRA_DEVICE == null`).
- **Main/Binder-thread I/O, metadata cleanup and UI defects:** `AirPodsMetadataWriter` (`:42,62,68`) and `AirPodsRuntime.onConnectionEvent` (`:104`) run synchronous Bluetooth IPC on the main thread (even for non-AirPods broadcasts), never clear battery metadata on disconnect, and never revoke icon URI grants on unbond; `AirPodsSettingsService` (`:32,85-96`) rebuilds bitmaps and pushes Binder callbacks on every battery tick and performs synchronous socket writes on the Binder thread; `AirPodsSettingsFragment` has a null-adapter NPE in `currentName()` (`:546`), stale `pressHoldModes` fast-tap race in `showPressHoldDialog()` (`:496`) that never reaches `size >= 2` in `SessionCommandSink:112-116`, sliders (`CASE_TONE_VOLUME` when `value < 0`, `:429,456`) that do not revert on failure, and duplicate `comfortGroup.isVisible = connected` (`:336,352`); `NativeSettingsFactory.kt:93` (`maxOf(0, ...)`) highlights `Off` when `listeningMode == null`.
- **Correction of stale notes:** `l2c_fcr.cc:1607` (`p_rcb->ertm_info.preferred_mode = 0`) is upstream AOSP, not added by ObliviOS Bluetooth patch `0001`; `USE_FULL_SCREEN_INTENT` is already absent (only `START_ACTIVITIES_FROM_BACKGROUND` remains unused after ADR-277). In `NativeSettingsFactory.kt:93`, `MultiTogglePreference.java:61` forbids negative `state`; the View page (`BluetoothDetailsConfigurableFragment.kt:381`) already overrides `selectedIndex` to `-1` when `!isAllowedChangingState`, whereas Compose `MultiTogglePreference.kt:61` compares `idx == selectedIndex`, so setting `state = modes.size` and `isActive = false` covers both paths.
- **Remediation status as of 2026-11-30, host-tested and type-checked only (patches `0006` and `0007` landed on 2026-12-12; what is open now is in `status-airpods.md`):**
  - `oblivios-platform/airpods/app`: fixed `AirPodsSessionHost` (`SecurityException` handling in `recognised`/`onLinkUp`/`onAudioConnected`/`resume`, `target` rollback on `startForegroundService`/`startForeground` failure via `AirPodsSessionService.onServiceStartFailed`, single-slot guard and `resume` check, `thinCheck` restart preserving route-away state via `EarDetectionController.endForRestart` and `EarDetectionPolicy(enabled, initiallyRoutedAway)`, clearing `target` on `UNSUPPORTED`/`PEER_MISBEHAVED`, cancelling `thinCheck`/`retry` in `ended()`, offloading `setAirPodsIdentity` and the five `SharedPreferences` reads off the main thread, and never starting a session without controllers), `EarDetectionController` (propagating failed `setAirPodsAudioRoute` back to `EarDetectionPolicy.onRouteAwayFailed`/`onRouteBackFailed`, `AtomicBoolean` `ended`), `ConversationDuckController` (`ConversationAwarenessPolicy.onDuckFailed` on early return/IPC failure, cancelling `silence` in `end()`/`giveBack()` with `executeExistingDelayedTasksAfterShutdownPolicy = false`, `AtomicBoolean` `ended`), `FindSoundController` (`ended` flag, lock-guarded `inEar`/`available`/`start` re-check and track start), `AirPodsSession` (`output` assignment under `writeLock`, interrupting `refresh`/`watchdog`/`session` threads on `close()`/`finally`), `AirPodsRuntime` and `AirPodsMetadataWriter` (`BOOT_COMPLETED` calling `resume()` even when already running, single-thread worker for Bluetooth/URI IPC, clearing battery/charging metadata on disconnect, revoking icon URI grants on unbond), `AirPodsSettingsService` (`NativePageLayout.settingsChanged` skipping battery-only ticks, cached icon bitmaps in `NativeSettingsFactory`, off-Binder-thread `io` executor for `updateDeviceSettings`), `NativeSettingsFactory` (`multiToggleState` and `setIsActive`), and `AirPodsSettingsFragment` (null-adapter guard in `currentName()`, local `selected` tracking in `showPressHoldDialog()`, sliders returning `false` and resetting unset `CASE_TONE_VOLUME` to `row.lowest()`, duplicate `comfortGroup.isVisible` removed). Verified by `tools/run-host-checks.sh`, `tools/check-no-hardcoded-text.sh`, and `kotlinc` type-check with planted-error control.
  - `oblivios-platform/airpods/patches/packages-modules-bluetooth/0006-harden-route-duck-watch-lock.patch` (base `packages/modules/Bluetooth@8830c44438`, `git apply --check` clean, awaiting owner `git am`): releases `AirPodsIdentityTracker.mLock` via `isRegistered` before `ActiveDeviceManager`/IPC/fade, tracks fade progress step-by-step in `AirPodsDuckTracker` and restores `mStorage.setAvrcpVolume` on A2DP disconnect while untouched by the owner, guards `forgetAirPodsRoute` under `ActiveDeviceManager.mLock`, replaces `AdapterService`'s watch map with `AirPodsDeathWatch` (entry-identity guard on token replacement/death, post-success installation, and unwatch on disconnect/reset/`BOND_NONE`/unregister/`cleanup`), splits `AirPodsRouteTracker` per-profile disconnect (`forgetA2dp`/`forgetHfp`), and checks connected devices/`mPendingActiveDevice`/return values in `routeAirPodsAway`/`routeAirPodsBack`. Verified by 54 host JUnit tests, 4/4 mutations killed, and `javac` type-check with planted-error control.
  - `oblivios-platform/airpods/patches/packages-modules-bluetooth/0007-stack-side-ear-gate.patch` (ADR-372, on top of `0006`, awaiting owner `git am`): gates incoming A2DP/HFP auto-connects for bonded AirPods candidates while `USER_SYSTEM` is foreground (`mUserManager.isUserForeground()`) with a 4000 ms fallback timeout, suppresses cross-profile auto-activation while held/routed away, and adds manual Output Switcher override via `ActiveDeviceManager.setActiveDevice` (amending ADR-172). App side releases the gate immediately on baseline `inEar >= 1`, `0 -> >=1`, and controller start when ear detection is off; keeps `1/2 -> 0` immediate (no debounce); caps per-link L2CAP reconnect retries at `Backoff.MAX_ATTEMPTS = 5` and stops redundant `requestNotifications()` retries after 1 retry once `batterySeen` is true. Verified by 58 Bluetooth host JUnit tests, `javac` + `kotlinc` type-checks with planted-error controls, and `git am` of `0006`+`0007` onto `8830c44438`.
  - `oblivios-services/airpods-core@12a18b0` (ADR-372, re-vendored jar SHA-256 `738260e8a73aab29a855a58b911d0add3ee55aba048dde15268f58f2ef2a3b63`): `AapCodec.decodeEarState` returns `UnrecognisedMessage` for placement bytes outside `0..2` (57 tests, 0 failures, reproducible across two clean builds).
  - Still open (awaiting device capture or later cleanup): `AIR-207` on-device capture on `stallion`, measuring background `UnrecognisedMessage` rate from `0x4D 00 FF`/`0x0F FF FF FF FF` before considering narrower notification masks, dead-bud capture if `0x03` should later map to `OUT_OF_EAR`, unused `START_ACTIVITIES_FROM_BACKGROUND`, `IBluetooth.aidl` transaction ordering, `setAirPodsIdentity` binder test, and unbond-while-dead disk cleanup.

**Design constraints applied in the stack-side ear gate (ADR-372, patches `0006` and `0007`, from the 2026-11-30 adversarial review):**

1. Gate connections only when the foreground user is `USER_SYSTEM` (`mUserManager.isUserForeground()`, never in the Duress decoy user, where `AirPodsApp` exits under `!runsInThisUser()`).
2. Distinguish explicit manual `setActiveDevice` (Output Switcher) from auto-connect activation; manual selection sets an override until `inEar >= 1`, another device is selected, or all classic audio profiles disconnect.
3. Track explicit `HELD_AT_CONNECT` per `(address, profile)` in `AirPodsRouteTracker`, checking `mA2dpConnectedDevices`/`mHfpConnectedDevices` and `mPendingActiveDevice`, with a 4000 ms fallback timeout if `AirPodsApp` fails to respond.
4. `output = s.outputStream` is moved under `writeLock` (the 200 ms opening-frame gap stays per the measured battery requirement); real hardware still needs to confirm that connected-but-inactive A2DP/HFP yields the full AAP settings burst.
5. `AirPodsIdentityTracker.mLock` is released before sleeps (`fadeAirPodsMusic`) and `ActiveDeviceManager` calls; `ActiveDeviceManager` state mutations run under `mLock` / `mHandler`.
6. `HeadsetService.getActiveDevice` does not tell whether a selection took effect (`[verified-in-source]` on `2026121600`, `HeadsetService.java:1303-1308`): where the audio framework manages SCO it returns `mExposedActiveDevice` and not `mActiveDevice`. Judge a selection by the return value of the activation call.
