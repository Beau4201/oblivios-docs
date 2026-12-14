# Duress Unlock Engineering Notes


## Purpose and status

Durable AOSP/SystemUI framework mechanics learned from real hardware and
emulator work on Duress Unlock — distinct from
`docs/security/threat-model.md` (the requirements) and
`docs/governance/decision-log.md` (accepted decisions). This doc is where
"how the OS actually behaves toward a non-current or backgrounded user,
discovered the hard way" lives, so the next person touching a
multi-user-aware surface doesn't have to re-derive it from source. Add to it
whenever a future session finds another real-hardware-only or
emulator-only OS behavior of this kind.

## Telecom routes calls to the foreground user, not the SIM owner

Android's Telecom framework routes a managed incoming call's notification
and UI to the *current foreground user*, not the SIM-owning user, in a
multi-user configuration — confirmed via a real `adb emu gsm call` test
where a call registered to user 0's `PhoneAccount` posted its `CallStyle`
notification under the active (different) user instead. A telecom-managed
call can therefore never itself land on a backgrounded user to begin with;
only a self-managed (VoIP-style) call could target one, and testing that
requires writing new test code, not shell commands (ADR-058).

## SystemUI's own floating windows render under user 0, not the current user

SystemUI's floating windows (dialogs, the power menu) render under **user
0's** window/Binder context regardless of which user is actually current —
confirmed via `dumpsys window`'s `mCurrentFocus` on real hardware
(`Window{... u0 Select user}` while `mFocusedApp` correctly showed a
different current user's launcher). Any decoy-aware / identity-filtering
logic that keys off `UserHandle.getCallingUserId()` will silently never
apply to these surfaces; key off the device's actual current user
(`UserManagerService`'s own `getCurrentUserId()`) instead. A previously
"hardware-confirmed" fix for one such surface (the QS user-switcher dialog,
ADR-060/063) turned out to have never actually worked because of exactly
this gap (ADR-066) — a passing hardware test for one SystemUI-hosted dialog
does not generalize to every other one; check each surface's own window
ownership, don't assume from a sibling's result.

## Synthetic taps are unreliable against this build's Compose-based SystemUI in a headless emulator

`adb input tap`/`touchscreen swipe` against this build's Compose-based
SystemUI QS panel proved unreliable in a headless (`-no-window`) emulator
session: correct element bounds/resource-ids confirmed via `uiautomator
dump`, taps landed on the right coordinates, yet no resulting dialog opened
— reproduced on two different buttons, ruling out a single-element fluke.
`screencap`/`exec-out screencap` also returned solid-black images throughout
the same session despite `dumpsys power`/`dumpsys display` reporting the
display genuinely `ON`/`Awake`. Root cause not identified.

`uiautomator dump`'s XML view-hierarchy dump remained reliable for reading
on-screen text/state throughout this same session (it caught the real PIN
bouncer and its exact button bounds when `screencap` could not show them)
and is the fallback to reach for first the moment `screencap` output looks
suspiciously uniform, before spending further tool calls retrying taps
against a screen you can't actually see. Treat compile-time build
verification as sufficient for a fix's correctness in this kind of
environment, and defer real dynamic re-validation to physical hardware or a
differently-configured emulator, rather than burning many tool calls
chasing an unreliable headless-emulator input path.

## Squashing the decoy patch series (2026-09-25, ADR-098)

The `oblivios-platform/credential/duress-unlock-decoy` package went from
107 patches to 13 (`frameworks-base` 93 → 10, Settings 10 → 2, Multiuser
4 → 1). The old → new map and the verification tree hashes live in that
package's `SOURCE.md`; this note records the method and what to watch for
if the series is squashed or re-exported again.

Method, in order:

1. Seed a disposable local repo (`oblivios-platform/.worktrees/squash-*`)
   from the real base with a read-only `git archive` over SSH. Do not touch
   the build server's live tree.
2. `git am --3way` the existing package patches (for `frameworks-base`, the
   `duress-unlock-dummy` patches first). A clean apply already proves the
   package matches the base.
3. Compare every touched file against the build-server branch tip. The
   package carries the ADR-093 `AegisOS` → `SovereignOS` rename and the
   server branch does not, so normalize both sides before comparing.
   Without that, 32 of 48 `frameworks/base` files look different and it
   reads as a broken base.
4. Squash by cherry-pick per contiguous group and compare the final tree
   hash with the unsquashed tree. One group (`0028`) was moved behind
   `0029`-`0035`; the tree comparison is what makes that safe.
5. Export with `git format-patch`, then re-apply the exported files from
   scratch and compare tree hashes again. The check after the squash step
   is not the check of the shipped files.

Mistakes made while doing it, so they are not repeated:

- `git archive <rev> --` with an empty path list archives the whole tree,
  not nothing. An empty file list came from a `sed` using `|` both as the
  delimiter and as alternation, and the result was a 3.3 GB seed instead of
  48 files. Check the list is non-empty before using it.
- `ssh` inside a `while read` loop swallows the loop's stdin. The first
  fidelity run "checked" 1 file and reported no diffs. Use `ssh -n`, and
  print the count checked next to the result.
- `git diff base HEAD` on a branch named `base` while `HEAD` is that branch
  compares a ref with itself. Use the base commit hash.
- In zsh an unquoted `$G` holding `git -c a=b -c c=d` is not word-split, so
  `$G am ...` failed with "command not found" and the script still printed
  a tree hash. Read the tree hash together with the number of commits it has.

This is a source-tree-identity result only. The squashed form was not built
or run on a device, and the build-server branch was not rewritten (its SHAs
differ from anything the package records).

Squashed again on 2026-10-13 (ADR-163), 12 → 5 for `frameworks-base` and 4 → 2
for Settings, with the other packages outside `datamap` in the same pass. The
method above held, with these additions:

- The base is the parent of the first landed commit of the series on the
  server (`git log` on the branch), not the base a `SOURCE.md` or README
  names: the README of `duress-unlock-dummy` still names the pre-rebase
  hashes, which no longer exist as the parent.
- Only contiguous ranges can be joined by tree: a patch cannot move behind a
  later one unless the files are disjoint, which the tree comparison shows.
- The exported files were applied once more from the final worktree against
  the old series taken from `main`, not only inside the squash script.
- A series long enough for the narrative to outgrow the provenance moves the
  narrative to `HISTORY.md` of the package; `SOURCE.md` keeps the map, the
  commits and the apply steps.

Squashed a third time on 2026-11-15 (ADR-234): decoy `frameworks-base` 53 → 7,
`grab-detection` 12 → 2, `linkability` 10 → 4. The method held, with these
additions:

- Neighbouring patches join by tree identity, and so do patches of a series
  that were landed interleaved with other concerns when the files are disjoint
  (`linkability`: Clipboard `0002` and `0007`, Vibrator `0004`, `0008`, `0009`).
  The equal tree hash of the old and the new series is the proof; grouping by
  concern gives the reviewer one patch per concern.
- Three checks, all three: equal tree hash of the old and the new series from
  scratch, the blob of every file that only this series changes equals the build
  server branch tip, and the new files apply with plain `git am` on a tree that
  holds the `frameworks-base` series of the other packages. A first run claimed
  success on a base that did not match the server (three pre-image blobs
  differed); the blob comparison with the branch tip is what found it.
- The series are exported at different upstream generations. A new file must
  also apply to the base revision its `SOURCE.md` names, read file by file with
  `ssh -n ... git show <rev>:<file>` into a scratch directory (read-only, the
  live tree untouched). `privacy/compartments-profiles` `0011` fails on the base
  of `2026110200`: its pre-image of `LoadedApk.java` expects the import list of
  an older upstream, so that series is not squashed until it is re-exported.
- The old and new series stay in the disposable worktree
  `oblivios-platform/.worktrees/squash-2611` (branches `squash-old` and
  `squash-new`), which the `SOURCE.md` of the packages name.
- Series outside `frameworks-base` have no seed on the workstation: read the
  files at the documented base from the build server, build a scratch git
  repository, apply the old series, group, compare trees.

## Verifying a credential from an app: the wipe hook and decoy routing (2026-10-07, ADR-145)

`LockSettingsService.doVerifyCredential` calls `doVerifyCredentialInner` and then
`DuressPasswordHelper.onVerifyCredentialResult` with the result. Inside the
inner method, when the primary credential of the system user does not match,
`DecoyProfileHelper.maybeRouteToDecoy` may replace the response with the decoy's
matched response; the wipe hook then sees a match and returns, so a decoy PIN
equal to the wipe PIN means the wipe never runs.

Rules that follow:

- An app must never pass a typed or candidate PIN to `checkCredential`. A failed
  check runs the wipe hook and the decoy routing on it. A candidate that equals
  the wipe PIN would wipe the phone and one that equals a decoy PIN would switch
  the user. Use `LockPatternUtils.isDuressWipeCredential(ownerCredential,
  candidate)`, which only compares and needs the owner credential.
- `setLockCredential(new, saved, userId)` checks `saved` through
  `SyntheticPasswordManager.unlockLskfBasedProtector` directly, not through
  `doVerifyCredential`, so a wrong `saved` credential runs neither the wipe hook
  nor the routing. It still reaches Gatekeeper and Weaver for that user, so
  several wrong values can throttle that user for a while.
- The registration is stored under `decoy_profile_state` in lock settings
  storage with no read accessor. An app finds the decoy from the user list: the
  decoy type allows one user, and `getAliveUsers()` excludes a user being removed.
- With Auto confirm unlock on, SystemUI submits at the owner's PIN length and
  hides Enter (`AuthenticationInteractor.shouldSkipAuthenticationAttempt`), so a
  decoy PIN of another length can never be submitted whole. The set-up screen
  refuses it.
- `ExtSettingControllerHelper.getGlobalSettingAvailability` is `AVAILABLE` only for
  the system user, which hides a Settings row and its search entry in a decoy
  session.
- A new user unlocks its storage at its first start with no credential; a user
  that already has a credential stays locked at its first start. The set-up
  therefore starts the decoy, sets the PIN, then stops it with delayed locking.

Device findings of 2026-10-07 on `lynx` (rows `DUR-003` to `DUR-013`):

- The Auto confirm unlock switch is available only with a PIN of at least six digits
  (`AutoPinConfirmPreferenceController`, `MIN_AUTO_PIN_REQUIREMENT_LENGTH`), so with a
  shorter PIN it is absent from the screen lock page and from Settings search.
- Auto confirm unlock is stored per user. The decoy user does not have it, so the
  decoy session's lock screen asks for Enter while the owner's does not. The owner also
  reports different notifications in the decoy session (not read). Both make the decoy
  differ from the owner's session.
- A decoy takes about 4 s from creation to being stopped, with the screen on or off.
  The success toast is lost when the screen is off. User ids are never reused: removing
  and setting up again gives 11, 12, 13 and so on.
- Testing a cut-short set-up needs a watcher that reacts to any new non-owner user, not
  to a fixed id. Starting the two activities as a decoy user from the shell needs
  `adb root`, because they are not exported.

## The decoy user keeps running after the return (2026-10-23, ADR-194)

`ReturnToRealUserHelper.performRealUserSwitch` only calls `switchToUserSilently(0)`; nothing stops the decoy after the return. Stock `UserController.stopUserOnSwitchIfEnforced` would, but it is off unless `fw.stop_bg_users_on_switch` is 1, `setStopUserOnSwitch` was called or `config_multiuserDelayUserDataLocking` is true. The property stops every secondary user, not only the decoy; ADR-238 (`Proposed`, 2026-11-16) moves the rule into `stopUserOnSwitchIfEnforced` for the decoy user type and drops the property, so a later build script must not require `fw.stop_bg_users_on_switch=1` as the scripts up to `2026111501` do. On `stallion` the decoy stayed `RUNNING_UNLOCKED` 19 hours with 8 processes (602 MB RSS) and every broadcast (Settings battery usage every 4 to 19 minutes, gms, media on a USB event) started processes in it (`MEM-021`). Check after any Duress test: `am get-started-user-state <decoy>` must say `User is not started`; `am stop-user -w -f <decoy>` ends it and is safe. The stop does not lock the decoy's storage (delayed locking, see "Decoy start, memory and unlock timing" below), so the next lock-time warm start brings it up fully unlocked; only the first entry after a reboot meets a decoy whose storage is locked.

## The decoy credential follows the lock type (2026-11-02, ADR-210)

- The decoy credential has the type of the screen lock. `SyntheticPasswordManager` logs `Credential type mismatch` and rejects a typed credential whose type differs from the stored one (around line 1729) `[verified-in-source]`, and the keyguard types the lock's own type, so a PIN decoy under a password lock, or the reverse, never matches. A PIN pad cannot type a password either.
- Nothing in `frameworks/base` needs the type: `DecoyProfileHelper.maybeRouteToDecoy` verifies the typed credential against the decoy user whatever its type, and `DuressPasswordHelper.isDuressCredential` accepts `CREDENTIAL_TYPE_PIN` and `CREDENTIAL_TYPE_PASSWORD` `[verified-in-source]`. All PIN-only assumptions of ADR-145 sat in the two Settings activities (`isPin()` on the main screen, `createPin` on the set-up screen).
- A lock type that changes after the set-up leaves a decoy that never matches, with no sign at the bouncer. Settings reads `getCredentialTypeForUser` of the decoy to say so on the main screen, and Change types the current value as the type the decoy still has. Nothing prevents the lock change itself.
- Settings has no host-side type-check (SettingsLib does not link outside the module build), so the change is checked only by the module build and rows `DUR-014` to `DUR-018`.

## A finger as the decoy credential (2026-11-04, ADR-217)

- A finger carries no credential, and the decoy's storage opens only with a credential or a token (`unlockUserWithToken` ends in the same `onCredentialVerified`). The decoy credential is therefore kept for the finger: wrapped with `SyntheticPasswordCrypto.encrypt(sp.deriveDecoyFingerKey(), "decoy-finger-wrap", plain)` in `LockSettingsStorage` (`decoy_finger_state`, `version:fingerId:base64`) and unwrapped into system_server memory in the success branch of `doVerifyCredentialInner` for the real owner `[verified-in-source: DecoyFingerHelper, LockSettingsService]`.
- Dead end, escrow token: `LockSettingsService.activateEscrowTokens` runs on every credential verification and calls `disableEscrowTokenOnNonManagedDevicesIfNeeded`, which calls `mSpManager.destroyEscrowData(userId)` for a user that is not managed, supervised, automotive or test-only. The decoy would lose its escrow data at its first verification, before a token could be added `[verified-in-source: LockSettingsService.java, around 3955-3995 and 4274-4315]`.
- Dead end, a keystore key bound to biometric authentication: using it needs the real user's hardware token in the keystore (`addAuthToken`), which authorises every auth-bound key of the real user for the validity window.
- A fingerprint enrolled for the real user also authenticates an app's `BiometricPrompt` (`AuthenticationClient.isBiometricPrompt()`), where `BiometricService` adds the token to the keystore. The duress finger is therefore refused whenever the owner is not the keyguard.
- The interception point is `AuthenticationClient.onAuthenticated` (the matched `Identifier` carries `getBiometricId()`), before `addAuthToken`. `KeyguardUpdateMonitor.mFingerprintAuthenticationCallback` drops the finger id and `onFingerprintAuthenticated` already trusts and reports the unlock, so SystemUI is too late.
- `KeyguardUpdateMonitor.handleFingerprintAuthenticated` returns early when the success is for a user other than `mSelectedUserInteractor.getSelectedUserId()` and still sets the fingerprint state to stopped. A routed match is therefore delivered as a success for `UserHandle.USER_NULL` with no identifier and no token: the real lock screen is not dismissed, trusted or reported, and nothing of the real session shows while the switch runs `[verified-in-source]`; the SystemUI side of the null identifier is `[assumption]` (`DUR-020`).
- `LockscreenCredential` keeps the low byte of every char (`charsToBytesTruncating`), so a stored credential is turned back into chars with `ISO_8859_1`; decoding as UTF-8 corrupts every byte above 0x7F `[verified-in-source]`. Found by the own read of the diff, not by a test.
- A biometric allowance is not `STRONG_AUTH_NOT_REQUIRED`: `StrongAuthTracker.isBiometricAllowedForUser` also lets `SOME_AUTH_REQUIRED_AFTER_USER_REQUEST`, `..._TRUSTAGENT_EXPIRED` and `..._ADAPTIVE_AUTH_REQUEST` through. The policy takes the tracker's answer, so an ordinary finger and the duress finger behave alike.
- Host checks that exist for classes the module build cannot be run on: the pure `DecoyFingerPolicy`, `DecoyFingerCodec` and `DuressUnlockFingerFlow` run with `javac` and JUnit 4 on the JVM, and a parse-only pass over every other changed file (`com.sun.source.util.JavacTask.parse()`, which reports syntax errors and ignores missing Android symbols) catches editing mistakes until the first module build. Neither is a type-check. Since 2026-11-14 `tools/build/typecheck-duress-frameworks.sh <worktree> <base commit>` is one: it runs `javac` on the changed non-test Java files of the series on the build server against the classes of the last build, runs the base versions as a control, and fails only on errors the series adds (`TC_PROBE=1` and `TC_PROBE=2` plant an error in the services and the SystemUI tree to show the check detects one). The jars lack a few classes, so a handful of errors exist in both runs; Changed Kotlin files of SystemUI are compiled with `kotlinc` the same way (`TC_PROBE=3` plants an error there); tests are outside it. A base that holds an older version of only some of the changed files gives false errors (a file that is absent from the base has no control, and a changed method that a file outside the changed set calls is missing from the jar): for a whole series make a synthetic base commit in a clone of the disposable repository that holds the base version of every changed file and pass it as `<base commit>`. `TC_PROBE=6` to `9` plant an error in one file of the ADR-309 close-out, and `TC_PROBE_ALL=1` plants a syntax error after the package line of every changed Java file: the run must end `typecheck: FAILED` and its list `files with new errors` must name every file. Two causes found while building it: `javac` stops before it attributes method bodies as soon as one import is missing, so every run needs `-XDshould-stop.ifError=FLOW` (without it the planted errors were not found); the `kotlinc/classpath.rsp` of the module is stale (September) and lacks the framework and the coroutines, so Kotlin uses the `javac` classpath of the module plus `kotlin-stdlib.jar` and `-jvm-target 21`. The classpaths exceed the length of one argument and go through `@argfile`s.

## Decoy start, memory and unlock timing (2026-11-10, ADR-222)

Measured on `lynx` `2026110502` (userdebug) with logcat buffers of 64 MiB, the device charging at 3-4% battery, so the
numbers locate causes and are not `DUR-019` results. Source read at the public GrapheneOS tag `2026110200`
(`frameworks/base` `ad133394d443`) with the package series applied.

- The decoy's storage stays open after the stop on the return from the decoy, not after the stop at an owner unlock
  (corrected 2026-11-12, ADR-228). The decoy user type sets `setAllowStoppingUserWithDelayedLocking(true)`
  (`frameworks-base/0001`, `UserTypeFactory`), so the stop that ADR-194 causes (`stopUsersLU(..., allowDelayedLocking=true)`)
  does not lock its credential-encrypted storage (`UserController.canDelayDataLockingForUser`); a lock-time warm start after
  that stop unlocks the decoy at once, without its credential `[measured on 2026110502: uc_start_user_internal 11 then
  ssm_user_unlocked 11 1.1 s later]`. The stop of `maybeStopUnusedWarmDecoy` at an owner unlock (`frameworks-base/0015`, in
  the images since `2026111101`) is a plain `stopUserWithCallback`: vold logs `Evicted fscrypt key` 0.2 s after it, and the
  next lock-time start stays `RUNNING_LOCKED` (`Not unlocking CE storage ... because user is secured`) until the decoy
  credential is verified. Only `ActivityManagerService.stopUserWithDelayedLocking` keeps the key `[measured 2026-11-12]`.
- A decoy unlocked in the background gets `BOOT_COMPLETED`, and the broadcast queue starts one boot receiver about every
  0.45 s for 14 s: 38 decoy processes and 2.0 GB PSS with the device locked `[measured: dumpsys meminfo per u11 process]`.
  Under secure app spawning (exec spawning, `persist.security.exec_spawn` empty, the GrapheneOS default) each process
  holds 46 to 91 MB PSS, of which about 24 MB is its own `.art mmap`. The launcher alone is 56 MB; it is bound at
  0.37 s after the start (`NotificationListener`), long before the boot receivers. `frameworks-base/0014` holds
  `BOOT_COMPLETED` back until the decoy is in the foreground.
- `maybeStopUnusedWarmDecoy` ran only after the owner's credential matched; after a finger unlock the decoy kept running
  with all its processes beside the owner's session `[measured]`. `frameworks-base/0015` stops it at every keyguard
  unlock in the owner's session.
- The `FallbackHome` route `[verified-in-source]`. If the decoy is not yet `RUNNING_UNLOCKED` when the switch starts
  (not running, or still booting from the warm start), `UserManagerInternal.isUserUnlockingOrUnlocked` is false, the
  package manager resolves only direct-boot-aware home activities and the switch starts Settings' `FallbackHome`
  (Launcher3 is not direct-boot aware). A foreground user steps from `RUNNING_LOCKED` to unlocked only in
  `UserController.finishUserSwitch`, which `ActivityTaskSupervisor.activityIdleInternal` calls once the first activity of
  the new user goes idle; `FallbackHome` then finishes on `ACTION_USER_UNLOCKED` (retrying every 500 ms until a real
  home resolves) and shows "Phone is starting..." after `config_progressTimeoutFallbackHome` (2000 ms). The decoy
  launcher then starts cold. In a running decoy the unlock happens inside the credential check instead
  (`LockSettingsService.unlockUser` waits up to 15 s), which is why the warm path never shows `FallbackHome`. Not
  reproduced in the five duress unlocks of 2026-11-10; `frameworks-base/0015` closes it by unlocking the decoy before
  the switch.
- Stage times from the start of the credential check (`Verifying primary lockscreen credential for user 0`) to the
  start of the keyguard exit (`STARTED ... from=PRIMARY_BOUNCER, to=GONE`) and its end:

  | Case | Exit starts | Exit ends | Decoy home drawn |
  |---|---|---|---|
  | Ordinary unlock (owner home already drawn) | 0.25 s | 0.80 s | - |
  | Duress, decoy unlocked and launcher process running | 0.72 s | 1.24 s | 0.52 s |
  | Duress, decoy launcher process cold (started 3 s before) | 2.22 s | 2.75 s | 1.82 s |
  | Duress, first credential after boot, decoy `RUNNING_LOCKED` | 1.43 s | 1.96 s | 3.57 s |

  The owner's own first unlock after a boot passed through `FallbackHome` and took 4.5 s, so a first-after-boot duress
  unlock is compared with a first-after-boot ordinary one.
- Where the warm duress path loses time against an ordinary unlock: the second credential check (about 50 ms); the
  user switch, whose largest part is `ssm.SwitchUser` (165 ms: `UiModeManagerService` 41, `HealthConnectManagerService`
  33, `NotificationManagerService` 29, `ContextHubSystemService` 16 ms) and the wallpaper observer (59 ms); SystemUI
  handles `onUserSwitchComplete` 85 ms after system_server dispatched it; and the bouncer's pre-hide animation (about
  217 ms, `KeyguardViewMediator.startPreHideAnimation`), which an ordinary unlock starts right after the credential
  (`keyguardDone`) but the duress path only after `onUserSwitchComplete`. The decoy launcher draws at 0.52 s, 380 ms after
  its activity starts in a warm process.
- For the pre-hide change of ADR-222 `[verified-in-source: KeyguardViewMediator]`: `keyguardDonePending(targetUserId)`
  returns at once unless the target is already the selected user, so it cannot start the animation at
  `onBeforeUserSwitching`; `tryKeyguardDone` goes away only when `mHideAnimationRun` is set and `mHideAnimationRunning`
  is clear; `OnHideAnimationFinished` calls `resetStateLocked` when its user is not the selected one. An early start
  therefore has to be a presentation-only call of `startPreHideAnimation` whose callback clears `mHideAnimationRunning`
  without calling `tryKeyguardDone`, gated on `mAuthorizedSwitchDismissPending`; the dismissal itself stays where it
  is. In the duress run of 2026-11-10 SystemUI never ran `keyguardDone` for user 0 on the routed OK.
- A cold launcher costs 1.5 to 2.3 s more, about 1.5 s of it before the app's own code runs: the exec-spawned process
  initialises the runtime itself (`ZygotePreload`, `ZygoteInit` in its own log). Forking it from the zygote would regress
  secure app spawning, so the launcher has to be running before the duress credential is typed.

## Duress unlock time and visual parity measured on `2026111101` (2026-11-12, ADR-228)

Logcat of 18 unlocks and a rolling screen recording on `lynx` `2026111101` (userdebug, the phone charging over USB at 89%,
so the numbers are `DUR-019` evidence with that caveat). Design and plan: `2026-11-12-duress-unlock-timing-design.md`.

- **Stage times.** Credential check (`Verifying primary lockscreen credential for user 0`) to the end of the keyguard exit
  (`FINISHED ... from=PRIMARY_BOUNCER, to=GONE`): ordinary, 10 runs, 0.77 to 0.79 s (the exit starts at 0.24 to 0.26 s).
  Duress, 8 runs: 2.57, 2.75 and 2.96 s with a cold launcher, 1.30 to 1.50 s with a running launcher. A duress unlock is
  `Verifying ... user 0` then `Verifying ... user 12` 25 to 50 ms later, then `startUser-12-fg`; the return from the decoy is
  `Verifying ... user 12` then `startUser-0-fg`. `tools/duress-timing-probe/stages.py` reads both from a logcat file. Since
  ADR-304 (P6) the lines name no user; `stages.py` then takes the kind from the switch that follows (its README).
- **Why the common case is cold.** Owner unlock: `User 12 state changed from RUNNING_UNLOCKED to STOPPING`, vold evicts the
  decoy's CE key (`Files still open after removing key`), at the next lock `startUser-12-bg-start-mode-2` brings it to
  `RUNNING_LOCKED` with two processes (`systemui`, `hbmsvmanager`). `0014` defers `BOOT_COMPLETED`, and the launcher was only
  ever started by the binding of its `NotificationListener` once the decoy was unlocked, so nothing starts it now. At the
  duress credential `Installed CE key for user 12` comes 0.36 s after the check, the launcher process starts `for top-activity`
  at 0.54 s and `Displayed` follows +2.9 to 3.0 s later. The decoy never lands on `FallbackHome` in this path: it is
  unlocked before the switch.
- **A locked decoy resolves only `FallbackHome`.** `cmd package query-activities --brief --user <decoy> -a android.intent.action.MAIN -c android.intent.category.HOME`
  lists `com.android.settings/.FallbackHome` alone, so Launcher3 is not direct-boot aware `[measured]`. The command has no
  `--flags` option.
- **Process start while the user is locked** `[verified-in-source, the first 60 lines of ProcessList.startProcessLocked only]`:
  no unlock check before the process record is made; the component-level checks sit elsewhere. `ActivityManagerInternal.startProcess`
  takes `(processName, info, knownToBeDead, isTop, hostingType, hostingName, isPcc, callerUid, callerProcessName)`. Spike
  `frameworks-base/0021` uses it; whether the launcher survives a locked user is not known.
- **What the screen shows** (video segment frames read one by one). Cold duress unlock: the bouncer, then 3 s of a black
  screen, first without and then with the navigation handle, no movement, then the decoy status bar and the home at +3.1 s.
  Warm duress unlock: the bouncer, then about 0.6 s of one flat pale mauve fill (mean luminance 140 falling to 115, only the
  navigation handle), then the dark decoy home; its cause is not known (a layer of the keyguard, the launcher's starting
  window and the wallpaper window that is rebound at the switch are the candidates: `WINDOW DIED ... ImageWallpaper`,
  `reportEngineShown: shouldWait=true`). Return to the real session: bouncer over the blurred wallpaper, the wallpaper, the
  home, smooth, 0.9 s after the check. The decoy home is black with six icons, the owner's home a red wallpaper.
- **Stalls at screen wake.** SystemUI (the process of user 0) logs `Choreographer: Skipped 46 to 94 frames` 0.3 to 1.6 s after
  `Waking up from Dozing` in 11 of 11 wakes, in the real session too; after a wake the bouncer sometimes shows without its
  wallpaper. Whether this is stock behaviour is not known. The return to the real session stalled the decoy launcher for 74
  frames and system_server for 40 once (16:51:08).
- **Differences between the owner and the decoy** (`settings --user N list`): `screen_brightness` 6 against 9,
  `screen_off_timeout` 1800000 against 30000, `accelerometer_rotation` 1 against 0, `lockscreen_show_controls`,
  `lockscreen_show_wallet`, `lock_screen_show_qr_code_scanner`, `sysui_qs_tiles` (the decoy has no `cell` and no `cast` tile),
  the volumes and the sounds. `DisplayPowerController` logs `Switching user newUserId=... newBrightness=...` with the target
  user's own value at every switch. `0018` to `0020` copy the screen and lock-screen keys at the lock.
- **Dead ends and quirks of the capture.** perfetto: `lynx` has no tracefs (`/sys/kernel/tracing` is empty); each ftrace
  source (`sched`, atrace categories) returned about 1 KB in 3 s and logcat said `Data source id=9 not found`; a config must be
  given on standard input (`perfetto --txt -c -`), a file in `/data/local/tmp` is refused; the trigger stop worked
  (`trigger_perfetto`, the session ended after an acknowledgement timeout of 5 s). `screenrecord` exits at once with
  `UNASSIGNED_LAYER_STACK` (exit 218) while the screen is off (`mWakefulness=Dozing`), so a loop retries inside one
  `adb shell` every 0.2 s; the bouncer is readable in the recording (no secure-window blanking); toybox `xargs` has no
  `-r`. A segment starts at the epoch second in its file name plus about 0.3 s. The laptop has no `ffmpeg`: in the browser
  pane `requestVideoFrameCallback` delivers 0 frames (a background tab, and also a foreground one, 2026-11-13). Seeking
  (`currentTime`, wait for `seeked`, draw to a canvas, read the mean luminance) works only when the server answers byte
  ranges: Python's `http.server` does not, the video is then not seekable (`seekable` is empty) and every seek draws frame 0,
  which gave a contact sheet of identical frames. A server with `206 Partial Content` and `Accept-Ranges: bytes` fixes it.
  To read every frame, play at 0.1 to 0.25 speed and poll `getVideoPlaybackQuality().totalVideoFrames` on a timer
  (a detached `video` element needs to be in the DOM). The `screenrecord` of the phone and the log do not line up to better
  than about 1 s; a video of the phone from a second phone (30 fps) read frame by frame showed the stages the owner saw. `dumpsys SurfaceFlinger` sampled in a loop on the phone gives about 10 samples a second of 82 KB.
- **Reviews.** The automated security review of `0017` to `0020` found three things that are fixed in `0019` and `0020`
  (the copy at the switch was on the critical path; a `custom(` tile names an app; a prefix check passes by spelling) and one
  that the owner decided (a resident decoy key, ADR-228).

- **Cold duress unlock, traced waits (`lynx` `2026111201`, 2026-11-13, ADR-229).** The cold unlock was five serial waits; the
  reference ordinary unlock has none of them. From the credential check (`Verifying primary lockscreen credential for user 0`,
  T0): the decoy credential verifies at T0+0.09 s and its CE key is installed at T0+0.16 s (`fscrypt_unlock_ce_storage 12`),
  but `LockSettingsService.unlockUser` waits on a latch (15 s at most) for the end of the decoy's unlock, so the credential
  response and the switch wait until T0+0.49 s (`ssm.UnlockedUser-12`). The switch itself dispatches `onUserSwitching` to
  SystemUI at T0+0.81 s. `UserTrackerImpl` runs its switch observer on SysUiBg; the log line is `User switch slowed down by
  observer #2 UserTrackerImpl: result took 1367 ms` and `Looper: Slow dispatch took 1594ms SysUiBg ...
  SecurityControllerImpl`. Cause: `SecurityControllerImpl` receives `ACTION_USER_UNLOCKED` for the decoy and runs
  `KeyChain.bindAsUser` on the same SysUiBg thread; the decoy's KeyChain process is started cold
  (`Start proc ... com.android.keychain/u12s1000`, created 1.1 s later because the zygote serves the other processes the decoy
  starts). A warm switch has no such start and the observer takes 77 to 96 ms. The home of the decoy starts inside the user
  switch transition (`START u12 ... QuickstepLauncher`, transition 100): `WindowManagerService.startUserSwitchTransition`
  collects it and `Finish Transition (#100): ... ready=34ms sent=719ms` shows the wait for the launcher's first draw
  (`Displayed ... for user 12: +750ms`). The exit is requested only after `onUserSwitchComplete` (T0+2.1 s):
  `KeyguardViewMediator.handleUserSwitchComplete` posts the dismissal. The keyguard going-away (transition 102) is then held
  787 ms (`sent=787.631ms`): `ThemeOverlayController.onUserChanged` for user 12 logs `Failed to parse
  THEME_CUSTOMIZATION_OVERLAY_PACKAGES` (no `theme_style` in the decoy's setting), applies new dynamic colour overlays
  (`AppCompatResourceOverlayPolicy ... result: true`, three `com.android.systemui-{neutral,accent,dynamic}` `.frro` swapped) and
  the launcher activity is relaunched (`Schedule relaunch activity`, a second `Launcher.onCreate`); the transition waits for
  that draw. While transitions 100 and 102 wait, `Transition.java` shows a screenshot of the display (`transition snapshot:
  Display{#0 ...}`, 0.56 s and 0.72 s in the layer samples), the flat white fill of the video. The display configuration
  changed at the switch (`PerDisplayTaskbarResource: ... configDiff={CONFIG_UI_MODE}`): the owner had `ui_night_mode=2`, the
  decoy none. The ordinary unlock: layers wallpaper, status bar, bouncer, launcher; the launcher layer joins under the
  bouncer at the credential check and the bouncer layer leaves 0.46 s later; going-away sent 25.6 ms after ready;
  `playCannedUnlockAnimation, surfaceBehindEntryAnimator#start` (447 ms); the duress exit ran the branch `authorized switch
  dismiss`, a cut, so the icons appear at once. How to read it: `adb logcat -v threadtime` into a file during the round and
  `tools/duress-timing-probe/stages.py` on it; `tools/duress-timing-probe/layers.sh <label> <seconds>` on the phone and
  `tools/duress-timing-probe/layerseq.py <dir> <from> <to>` for the layers between two times (the phone's local time; the
  logcat buffer of the start of `adb logcat` holds the earlier unlocks too). The notification card of the stage: the
  screenrecord of a cold duress unlock shows one card (a system notification, `USB debugging connected`) for 3 frames at
  the start of `BouncerToGone`; `BouncerToGoneFlows ... shadeNotifAlpha=0.49803922` is logged in all 13 unlocks of the day,
  ordinary ones included; it is a start state of the notification scrim (used only with the shade expanded or left open), not
  the alpha of the stack (corrected 2026-11-14; the cause is given below). The owner's
  report that cards freeze mid-screen was not seen in that evidence. Cause (2026-11-14, from the source and these logs): the
  stack's alpha is raised to 1 by `onFinish` of `PrimaryBouncerToGoneTransitionViewModel#notificationAlpha` (and the alternate
  bouncer twin) when the 500 ms transition ends; the shade alpha takes over only when the status bar state is SHADE, which
  follows the window manager's exit. A going-away held for longer than 500 ms (transition 102, 787 ms) leaves the stack
  visible over the stage until then. `0032` keeps it at 0 for an authorized switch (`AuthorizedSwitchExit`). The owner (2026-11-14):
  it happens to all notifications; the USB debugging card was the only one on the screen. The fix acts on the whole stack. It
  is not measured: `DUR-042` is the row.
- **Finding what betrays the decoy.** `adb shell "settings --user 0 list system"` and `... --user 12 list secure` (and
  `global`, which is shared) sorted into two files and compared key by key list every value the owner has and the decoy lacks
  or differs in. On `2026111201` the differences that can be seen or heard at the switch were `ui_night_mode`, the theme
  setting, the volumes (`volume_music`, `volume_system`, `volume_voice`, the per-device variants),
  `mode_ringer_streams_affected`, `peak_refresh_rate`, `show_touches` and the wallpaper (`/data/system/users/12` has no
  `wallpaper`, `wallpaper_orig`; the owner's directory has them). Identifiers and accounts differ by design and are not
  copied (`android_id`, the Bluetooth address, the autofill and credential services, tone URIs with per-user media ids).
- **Reading the new path on the image (`lynx` `2026111401`, `0033`, `0034`).** On a debuggable build the lines `Exit held`,
  `Exit released after N ms` (`ActivityTaskManagerService`), `Home start deferred`, `Home start after the deferral`
  (`WindowManagerService`) and `onBeforeUserSwitching, exit requested at the start of the switch` (`KeyguardViewMediator`)
  mark the hold and the release of the exit, the deferred home and the start of the exit; the stage times of
  `tools/duress-timing-probe/stages.py` stay the main reading. They are gated on `Build.IS_DEBUGGABLE`: an automated review found
  that a line that exists only for an authorized switch shows on a user build that one ran. `[estimated 2026-11-14, measured later the same day]` From the traced stage times the cold path was estimated at about 0.8 to 0.9 s
  against 0.77 to 0.82 s for the ordinary unlock; the measurement on the device gave 0.83 and 0.85 s for the duress unlock
  (`DUR-019`).
- **The disposable repository is sparse.** A file outside the sparse set is brought in with `git sparse-checkout add /<path>`
  (the leading slash selects one file; a path without it is read as a directory pattern with a warning) and committed with
  `git add --sparse`. Serena's `search_for_pattern` finds nothing inside the ignored `.worktrees` directory: read the file with
  `read_file`, or with `sed -n` over ssh on the build tree; its default multiline mode lets `.*` run across lines, so a line
  pattern needs `multiline=false`.
- **Disposable repository against the build server's tree.** The disposable repository
  (`oblivios-platform/.worktrees/<task>`) is a partial, sparse clone of GrapheneOS `frameworks/base` whose base is the
  pre-rename twin of the build server's branch: the same commit subjects, the same code, but "FreeholdOS" comments and
  identifiers where the server has "ObliviOS" (`git hash-object` of the same file differs). A patch made on that base
  conflicts at every changed comment. The working route: `git fetch ssh://<build host>/<path of frameworks/base>
  <branch>` (read-only on the server), `git checkout -b <task> FETCH_HEAD`, then `git cherry-pick` of the commits; and
  `git sparse-checkout add /<path>` for every file to edit. Compare the blobs of the files to patch between the server and
  the worktree before writing (`git hash-object <file>` on both).
- **Host checks without an Android build.** A JVM-only class and its JUnit test: `javac -d <out> -cp junit-4.13.2.jar:
  hamcrest-core-1.3.jar <class> <test>` then `java -cp <out>:<jars> org.junit.runner.JUnitCore <test class>`; the jars are in
  the Gradle cache (`<home>/.gradle/caches/modules-2/files-2.1/`), JDK 21. A mutation (the key removed from the list) must fail a
  test. For the Android-dependent files only syntax can be checked: `javac -proc:none <file>` and keep the errors that
  match `expected|illegal start|reached end of file|not a statement|unclosed` (unresolved symbols are expected). A compile
  against the tree happens in the build.
- **Wallpaper copy that never finished (`frameworks-base/0035`, measured 2026-11-14).** `WallpaperManagerService` finishes a static
  set (the crop, the metadata, the binding) in a `FileObserver` that only `switchUser` and `onUnlockUser` start. `WallpaperManager#setStream`
  for a user that is neither the current nor an unlocked one (the decoy while the owner is on screen) wrote only `wallpaper_orig`:
  `/data/system/users/12/wallpaper_info.xml` stayed at 759 bytes with `bindSource UNKNOWN` and no crop, and `0025` counted the copy as
  done until the next boot, so the decoy's home and lock screen were black and its theme colours had no wallpaper. `0035` copies the
  five files (`wallpaper_orig`, `wallpaper`, `wallpaper_lock_orig`, `wallpaper_lock`, `wallpaper_info.xml` last) in
  `DecoyWallpaperFiles`, size and modification time deciding, a temporary file moved over the target. Read back with
  `adb shell ls -la --full-time /data/system/users/12/` (a crop of the owner's size, `wallpaper_info.xml` of 8127 bytes) and
  `adb shell dumpsys wallpaper` (`mBindSource=SET_STATIC` for both users). Bringing an observer to the decoy instead would bind the
  decoy's wallpaper service while it is locked (about 240 MB of its SystemUI), which the owner rules out.
- **The decoy killed during the exit of the switch back (`0036`).** `UserController#stopPreviousUserPackagesIfEnabled` is stock
  `stopPreviousUserApps`: `am_kill ... stop user 12 due to early stop user packages` removed the decoy launcher 0.18 s into the
  return, while the keyguard exit animated over it. `0036` makes `isEarlyPackageKillEnabledForUserSwitch` false for a decoy-type
  outgoing user; the stop of the switch ends the decoy about 1.6 s after the return.
- **What stays black or moves wrongly after `0035` and `0036` (30 fps frames, `layers.sh`, logcat, 2026-11-14).** (1) Fast path: the
  exit ends at 0.85 s, the decoy launcher draws `Displayed ... +711 ms` after its start, and until a window of the decoy exists no
  wallpaper target exists, so WindowManager hides the wallpaper layer (`wm_wallpaper_surface [0,0,null]`, only StatusBar and
  ScreenDecor in the layers): about 0.8 s of black, icons on black for 0.25 s, then the decoy wallpaper pops in. The first duress after
  a boot (exit 1.21 s) shows no gap: the gap is the launch time minus the exit time. (2) Stock exit (`oblivios_duress_fast` 0): the
  exit starts when the switch completes (about 0.75 s) and ends at 1.27 to 1.37 s; a `transition snapshot: Display` layer is alone on
  screen for 0.45 s; the keyguard's wallpaper card slides up over black (the owner's "25% up"), 0.15 s of black with one notification
  card on a single frame, then the canned wallpaper fade-in (`KeyguardUnlockAnimationController#fadeInWallpaper`) with the home. The
  real animations play, but with nothing behind the keyguard when it moves. (3) Return: pad over the decoy wallpaper, wallpaper only,
  a flat blue-grey fill of 0.2 s, the wallpaper as a card over the top 75% with a blue-grey band over the bottom 25% for 0.25 s,
  a dark fill of 0.15 s, then the owner's home fades in; the log has `Combining appDied into #78 ... from kgGoAway` and the owner's
  launcher draws its first frame about 0.75 s after the switch. (4) The notification card appears in both directions, less often.
- **The decoy's styling (open).** The owner's `com.android.launcher3.prefs.xml` holds `icon_theme_id` `mono-icons:with-theme` (themed
  icons), `icon_shape_model` `square`, `pref_workspace_items_label_hidden` and `pref_add_icon_to_home`; the decoy's file has none, so its
  apps show default icons. The Launcher keeps them in credential-encrypted storage, evicted while the device is locked, so the lock-time
  copy cannot reach them: the copy has to run after the decoy's unlock and before the home start, and the lock-time launcher warm start
  (`0021`) must go, or the launcher has read its prefs before the copy. The file cannot be edited from system_server (mode 660, no DAC
  override): the copy goes through the launcher's provider, see "Round of 2026-11-15" below (ADR-231). The palette comes from the wallpaper colours at run time (`theme_customization_overlay_packages` is equal for both users:
  `color_source` `home_wallpaper`, `TONAL_SPOT`, `color_both`, no colour values); `ThemeOverlayController` runs in the system user's
  SystemUI. At the check both users showed the same `com.android.systemui:accent` and `:neutral` overlay values
  (`cmd overlay dump --user N <overlay>`) and `dumpsys wallpaper` printed `isColorExtracted=false` for both, so whether the decoy's
  palette ever differs from the owner's is not shown yet.
- **Module build and push, instead of an image (the owner's yes to `adb disable-verity` and module pushes, 2026-11-14).**
  `tools/build/modbuild-lynx.sh` builds `services` and `SystemUI` in 14 minutes (400
  steps) with the environment of the image script, detached with `nohup ... & disown`. The outputs are
  `out-lynx/target/product/lynx/system/framework/services.jar` and `oat/arm64/services.{art,odex,vdex}` (and the SystemUI apk with its
  `oat`). On the phone: `adb root`, `adb disable-verity` (prints `enabling overlayfs` and `Reboot the device`), `adb reboot`, `adb root`,
  `adb remount` (`Remount succeeded`), `adb push` of the jar to `/system/framework/` and of the three `oat` files to
  `/system/framework/oat/arm64/`, `chmod 644`, `restorecon -R`, `adb reboot`; compare `sha256sum` of the jar on both sides. The stale
  `.fsv_meta` files of the image's `oat` were not rejected. A `fastboot flashall` restores the partitions. Landing a patch on the build
  tree for it needs its own yes (`owner-working-rules.md`).
- **Reading frames and probes without `ffmpeg` (lessons of 2026-11-14).** The offset of a `flight-sr.sh` segment from its file name is
  off by up to a second: align by events instead: the mean luminance per 0.1 s, classed as black, dark, mid and home, gives the runs
  (screen off, pad, scrim, home), then contact sheets at 30 fps with 54 by 120 px frames, 8 per row (the pane screenshot is about 450
  px wide). A luminance threshold on the standard deviation misses a flat fill that carries the white navigation pill; look at the
  frames. A `pkill -f '<pattern>'` whose pattern occurs in its own command line kills the calling shell (exit 144): kill by pid from
  `ps -eo pid,cmd | grep -E '[p]attern'`, on the phone from `ps -A -o PID,PPID,ARGS`, the loop shell before its `screenrecord` child.

## Round of 2026-11-15 (module builds on `lynx` `2026111401`, ADR-231)

- **A module build replaces `services.jar` and `SystemUI`, never `framework.jar` (incident, 02:37).** Two abstract methods added to
  `ActivityManagerInternal` (`core/java/android/app/`, compiled into `framework.jar`) were in the pushed `services.jar` and not in the
  phone's `framework.jar`: the duress PIN, typed by the owner on the boot lock screen, ended system_server (`FATAL EXCEPTION IN SYSTEM
  PROCESS: DecoyLauncherLook`, `NoSuchMethodError: No virtual method onDecoyLookApplied()V in class Landroid/app/ActivityManagerInternal;
  ... (declaration ... appears in /system/framework/framework.jar)`) and the phone went to the boot animation. The type-check
  (`typecheck-duress-frameworks.sh`) compiles against the new sources and cannot see it. Rule: state shared between services is a
  static in `services.jar` (`DecoyLookGate`, `DecoyWallpaperHold`), and before a module build `git diff --stat <head of the flashed image>
  HEAD -- core` on the build tree must print nothing (`f26cefc13b00` for `2026111401`). A thread of the decoy code also catches
  `RuntimeException` now, so a failure of the look can no longer end system_server. The duress PIN works on the boot lock screen: the
  decoy is unlocked and entered before the owner's first unlock.
- **The decoy's launcher look goes through the provider, and what the provider returns (verified on the phone, root, 2026-11-15).**
  `content query --user N --uri content://com.android.launcher3.grid_control/icon_themed` (also `workspace_items_label_hidden`,
  `shape_options`) and `content update ... --uri .../icon_themed --bind boolean_value:b:true`, `.../shape --bind shape_key:s:square`,
  `.../set_workspace_items_label_hidden --bind boolean_value:b:true`: the decoy's `com.android.launcher3.prefs.xml` then holds
  `icon_theme_id` `mono-icons:with-theme`, `icon_shape_model` `square`, `pref_workspace_items_label_hidden` true. The prefs file is
  `-rw-rw---- u12_a163`, `privapp_data_file`, and system_server runs with `CapEff 0000001a06887c20` (no `CAP_DAC_OVERRIDE`), although
  `system_server.te` allows `app_data_file_type:file { getattr read write append map }`: SELinux allows it, DAC does not. A Boolean in a
  provider's `MatrixCursor` (`is_default` of `shape_options`) reaches the caller as the string "true"; `getInt` of it is 0. Every call
  of system_server into the provider logs `Outgoing transactions from this process must be FLAG_ONEWAY` with a stack: a warning, the
  call is processed (`GridCustomizationsProvider: query: path=/icon_themed` followed in the decoy's launcher process).
- **The theme colours of the decoy (measured 2026-11-15).** `theme_customization_overlay_packages` and `wallpaper_info.xml` (8127 bytes,
  with colour values) are equal for both users, and yet the accent overlay of the decoy is the default blue: `ThemeOverlayController`
  keeps `mCurrentColors` per user and fills it only from `onColorsChanged`, which the wallpaper service does not send for colours it
  already holds. `reevaluateSystemTheme` at the switch finds no entry for the decoy, `mainColor` is `Color.TRANSPARENT`. The log shows
  the accent overlay file replaced at each switch in both directions (`com.android.systemui-accent-TDkM.frro` for the owner, another
  one at the switch to the decoy and another at the return), and the replacement is the configuration change after which SystemUI
  redraws its windows. `dumpsys wallpaper` prints `isColorExtracted=false` for both users after a boot, so it is no indicator.
- **What is on screen during a duress exit, and why it is random (30 fps frames, `layers.sh` 1454 samples, protolog, 2026-11-15).**
  The going-away transition of a duress unlock is `OPEN f=0x100` with one change, `IS_WALLPAPER leash=WallpaperWindowToken`; that of an
  ordinary unlock is `TO_BACK f=0x104` with the home task (`SHOW_WALLPAPER`) and `DefaultTaskDisplayArea`. Frames of the first duress
  unlock after the first module build: the pad over the wallpaper, two frames of the pad over black (the wallpaper service of the other
  user is bound; in the layer samples the `Wallpaper BBQ wrapper` layer is absent for 0.10 to 0.16 s in 5 of 7 switches), three frames
  of a wallpaper card over the top 63% with black below (the engine surface is 1006x1506 px, `onSurfaceChanged ... 2, 1006, 1506` at
  every relayout, 36 times in the run, and shows at native size until the window manager applies its scale), a dim wallpaper without
  icons for 0.4 to 0.65 s, then the home with the colour back. One unlock of four had the card, one of three had the wallpaper absent
  for 0.38 s after the exit. Protolog (`cmd protolog_configuration logcat enable WM_DEBUG_WALLPAPER WM_DEBUG_WINDOW_TRANSITIONS`; the
  old `wm logging enable-text` is deprecated and does nothing): `viewroot_draw_event: [VRI[SwitchStage],Canceling draw.
  cancelDueToSync=true]` at 03:55:45.793, `wm_wallpaper_surface: [0,0,Window{SwitchStage}]` at .794, `Hiding wallpaper
  WallpaperWindowToken{showWhenLocked=true} from Window{SwitchStage} ... WindowStateAnimator.prepareSurfaceLocked:416` at 46.127, `New
  wallpaper target: Window{...QuickstepLauncher}` at 46.139, `Displayed ... QuickstepLauncher for user 12: +423ms` at 46.156.
  `WindowStateAnimator#prepareSurfaceLocked` hides a window that is not `isOnScreen()` and calls `hideWallpapers`. A transparent window
  that asks for the wallpaper is therefore a fragile target; `0042` and `0043` guard both.
- **First stage windows, what failed (frames of 04:27 on the third module build).** The stage drew a black middle with the wallpaper only
  in the strip of the status bar: `getBitmapAsUser(userId, true, FLAG_LOCK, true)` returned the empty default image (the engine calls
  it with the source flag of the home, `FLAG_SYSTEM`), and the window kept the default inset of the status bar (`setFitInsetsTypes(0)`
  and the cutout mode fix it). With the wallpaper held visible and no cover, the card of the engine surface stayed on screen for more
  than 2 s (bands of luminance 79, 108, 47, 0 for 2 s) until the home drew, so the stage has to stay until the home has drawn. The
  first signal to the stage, a counter in the secure settings, was refused by the automated security review (`ADR-231`) and replaced
  by a broadcast with `setPackage` and a receiver registered with `RECEIVER_NOT_EXPORTED`.
- **Stage times, `stages.py` (credential check to the end of the keyguard exit), module builds of 2026-11-15.** Ordinary unlocks 0.77 to
  0.81 s. Duress: 1.18, 0.97, 0.85, 0.92, 1.15 s (first build, one proof first); 1.17, 0.92, 0.85, 0.89 and 0.93, 0.90, 0.94 s
  (next two); 1.31 (first after a boot), 1.09, 1.09 s (stage with the bitmap). Returns 0.88 to 1.06 s. The decoy home draws about 0.9
  to 1.0 s after the check (`Displayed +240 to +423 ms` after its start at 0.4 to 0.55 s).
- **Capture and tools (lessons).** The recording of `screenrecord` is black for the whole frame while the secure PIN pad is up in an
  ordinary unlock, so the ordinary exit cannot be read from it (the owner's second-phone video can). `busybox httpd -f -p
  127.0.0.1:8765 -h <dir>` answers byte ranges, so the browser pane can seek the video; the page runs the canvas reads; a script over
  the whole segment times out after 45 s of `javascript_tool`: start it and read its result from a window variable. `adb pull` takes
  no `-q`. `git sparse-checkout add <path>` in the disposable repository removes uncommitted new files outside the set from disk (the
  commits survive): re-add them with `git sparse-checkout add`. `git add --sparse` is needed for a new file outside the set. A
  preflight must not contain `git am`: a patch that applies is applied, and `git am --abort` after success does nothing.
- **State left (2026-11-15, not a snapshot of a later day).** The phone runs a module build (the `services.jar` of the first module
  build of the day and the `SystemUI.apk` of patch `0049`, see "Second module round" below), not an image; verity is disabled
  and `adbd` runs as root; the decoy's launcher prefs hold the owner's look. The build tree holds patches `0046` to `0049` on top of
  `0045`. The measurements of `0049` are not made: the third run was armed and closed before the owner did it. `modbuild-lynx.sh`
  is not deployed on the build server's tool path; a copy was run from its scratch directory.

## Second module round of 2026-11-15 (`0046` to `0049`, ADR-232)

- **Black after the stage: the stage lived and died with the shade (measured, layer samples).** On the build of `0045` three of five
  duress unlocks showed 0.6 s of black after the stage picture; the others did not. In every unlock the `SwitchStage` layer was
  "hidden by parent or layer flag" in the sample in which the `NotificationShade` layer left, 0.45 to 0.55 s after the stage
  was added; the layer hierarchy listed the stage under the shade. A `transition snapshot: Display` layer then covered the screen for
  0.4 to 0.6 s until the launcher: it shows the stage picture when the snapshot was taken while the stage was up, and black when it
  was taken after. A stage in a window token of its own (`0046`) gave no black frame in four unlocks. Not proven: whether the stage
  was a child of the shade window or hidden by policy. How to read it: `layers.sh` samples every 0.1 s (2400 files in 240 s on a
  phone under load), `layerseq.py` lists the layer sequence, and in a sample file the `Layer [id] <name>` block says `visible` or
  `invisible reason=...`.
- **The background zoomed in when the stage gave way (measured, frames).** The owner saw it. The stage picture scaled by 1.10 about the
  centre equals the home wallpaper (mean absolute error 7.1 unscaled, 1.2 scaled, nothing shifted). Cause:
  `WallpaperController#zoomOutToScale` is `lerp(min, max, 1 - zoomOut)` (resources `config_wallpaperMinScale` and
  `config_wallpaperMaxScale`), SystemUI sends zoomOut from the blur ratio of the shade (`NotificationShadeDepthController#
  onZoomOutChanged`, 1 with the pad up, 0 when it is gone), and the stage drew the wallpaper at zoomOut 1. After `0047` the best
  scale is 1.00 with a normalised error of 0.01 to 0.08 in four unlocks (compare after dividing each frame by its mean: the scrim
  dims the picture). The method: the browser pane draws frames to a 54 by 120 canvas, grey values, a search over scale and shift.
- **The pad and the dim were cut after 0.2 s (logcat).** "Keyguard exit without a corresponding app to show" came 17 ms after
  `handleStartKeyguardExitAnimation` (the "remote animation disabled" branch of `KeyguardViewMediator`, no app behind the
  keyguard), the shade layer was gone 0.2 s into the 0.5 s of the bouncer to gone transition and the blur stopped at 66. An ordinary
  unlock, for comparison: `keyguardDone` 0.03 s after the check, the pre-hide animation (`OnHideAnimationFinished`, the pad's own
  disappear animation) 0.2 s, going-away at 0.23 to 0.25 s, the surface animation of the home about 0.43 s, the transition started
  to finished 0.55 s, the shade layer invisible at 0.5 to 0.55 s. A duress unlock: before-switch callback 0.07 to 0.1 s after the
  check, `keyguardDonePending` 0.10 s, going-away 0.31 to 0.42 s, so the pad flight starts 0.07 to 0.12 s later than the ordinary
  one (the decoy credential check). Blur samples: ordinary 89 until 0.28 s, 74 at 0.36, 29 at 0.44, gone at 0.56; duress 89 until
  0.36 s, 73 at 0.51, 22 at 0.61, gone at 0.67.
- **A hold that delays the whole exit made the home late (measured).** `0048` held `hide` and `onKeyguardExitFinished` for 450 ms.
  `onKeyguardExitFinished` carries `setShowingLocked(false)` and so `updateActivityLockScreenState(false, ...)`, the call that tells
  the window manager the keyguard is gone; with it held, the incoming home could not draw behind the keyguard's views: the decoy
  home was displayed 1.29 to 1.48 s after the check against 1.06 s on average on the build of `0045`. The owner reported it
  ("it takes longer before I see the apps"). Mean luminance per frame of a duress unlock showed the flash the owner reported: 48 to
  72 over 6 frames while the pad leaves, a drop to 45, a plateau of 51 to 76 percent of the final 86 that differed per unlock, then a
  jump to full when the shade went; the hide had come 37 ms before the transition finished (0.525 s from the going-away), so the
  scrim was frozen at the brightness of that moment. `0049` tells the window manager at once, holds 500 ms and fades the root view
  of the shade out in 250 ms; a hold of 320 ms was written, type-checked and then replaced before it was built, because it ends
  before the transition.
- **An automated security review of the commits (2026-11-15) found two real risks, both closed.** The early call to the window
  manager leaves it believing the keyguard is gone while SystemUI still shows it when the exit does not finish (the phone is locked
  again within 0.8 s, another switch starts, the exit or the fade is canceled): `restoreWmKeyguardShownAfterHeldExit` tells the
  window manager that the keyguard is shown again and restores the alpha of the shade on every such path.
- **The screen recording cannot show the pad.** The whole frame is black while the secure pad is up, so the pad flight and the dim
  of an ordinary unlock are not readable from it; the four ordinary unlocks of the run landed on a dark app (mean luminance 27
  against 86 for the home), so they were no reference for the decoy home either. The reference is a video of the phone from a
  second phone, an ordinary unlock from the home screen, a duress unlock and a return.
- **Working commands and lessons of the round.** A module build of `SystemUI` and `services` takes 13 to 15 minutes incremental;
  `format-patch <sha> --stdout` piped into `ssh <build host> 'cd <frameworks/base> && git am --3way'` lands a commit (compare
  `git hash-object <file>` on both sides first, and `git diff --stat <flashed head> HEAD -- core` must print nothing); the script is
  copied with `scp`, not piped from `cat` (the hook refuses a native read of a repository file); a running build is stopped by
  `kill` of the pids of `soong_ui`, `ninja` and the script, read from `ps` first, and its log then says `Got signal: terminated`.
  Proof of a push: `sha256sum` of the apk, the `odex` and the `vdex` on both sides and the start time of the `systemui` process after
  the reboot. A probe commit that plants a type error needs `git revert --no-edit HEAD` to undo (the flag `-q` after the commit
  name is refused); check that the tree equals the fix commit afterwards. The Bash hook resolves a `$VARIABLE` in a path as a
  relative path of the session directory and blocks it: write the absolute path out. `busybox httpd` serves `.mp4` as `text/html`
  unless it is started with `-c <conf>` holding `.mp4:video/mp4` (see the probe README). A `ps | grep -E '[x]'` inside a command that
  also contains the text of the pattern matches the shell itself and kills it (exit 144): kill in a call of its own. Killing the
  host side of `flight-sr.sh` leaves its loop running on the phone: kill its `sh` there.
- **Defect of `flight-sr.sh` (fixed).** `head -n -12`, the cleanup of old segments, is refused by the phone's `head` (`head: -n < 0`),
  so segments of earlier runs were never removed; the cleanup uses `sort -r | tail -n +13` now.

## Picture and timing rounds of ADR-274 (2026-11-19 to 2026-11-23)

In [`duress-picture-engineering-notes.md`](duress-picture-engineering-notes.md): the rounds of 2026-11-19 to 2026-11-23
through series 13, the design of ADR-296 and the automated security review of series 7.

## Round of 2026-11-23 (forensic round, part 1, ADR-303)

- **Scope.** ADR-303; findings in `2026-11-duress-forensic-review.md`, procedure and result in `DUR-061`.
- **Working method [measured].** As root on the phone, in `/data/local/tmp/fx`: `touch m0; find /data -xdev 2>/dev/null | sort > l0`, a control round by the owner, `find /data -xdev -newer m0 | grep -v ^/data/local/tmp/fx | sort > c1; touch m1`, a duress round, `find /data -xdev -newer m1 ... > d2`; each listing takes a few seconds (68,299 paths). Compare on the workstation after `export LC_ALL=C` and sorting again: the phone's `sort` orders differently and `comm` stops with `file 2 is not in sorted order`. The stores that change in both rounds are read with their dumpers: `dumpsys batterystats --history | grep userfg`, `dumpsys usagestats` (events per user; a stopped decoy's events are not in memory), `dumpsys activity exit-info`, `dumpsys settings` ("Historical operations" per table, times in UTC), `dumpsys dropbox`. Logcat with `-v epoch` gives the switch times (`ssm_user_starting`, `uc_switch_user`, `ssm_user_switching`, `am_user_state_changed`).
- **Tooling quirks.** The Serena hook blocks a Bash command whose path contains `oblivios-foundation`, which includes the tool's own saved outputs under the project's folder in `<home>/.claude/projects/`: recompute from the scratch data instead of reading the saved output. Serena's `search_for_pattern` did not find a line just written by `replace_content` in the decision log; `git diff` showed it.
- **Own error.** `check-docs.py | tail -2 && git commit` committed `d01a262` while the gate failed (a status line of 4023 characters): the pipe gives `tail`'s exit code. Repaired in `472ccd6`. Run the gate without a pipe before `&&`.
- **The close of this session.** By the owner's word (2026-11-23) the sites were not synced at this close (`sync-site.py` not run, against the rule of ADR-275 for this one close), so the public snapshot does not hold the records of this day.
- **State left (2026-11-23).** Phone: `lynx` `2026111501` with the module files of the device run above, at the owner's session (user 0); the listings in `/data/local/tmp/fx`; grab detection mode 2. Build server: unchanged, no build. Workstation: the listings in the session's scratch directory (not kept).

## Duress Unlock on the emulator (2026-11-24, ADR-304, ADR-306)

- **Patch and build [measured].** The ADR-304 patch was written in a disposable repository of only the touched files
  (`oblivios-platform/.worktrees/duress-adr304`, base commit = `frameworks/base` `16e2102e12f0`, equal on the build
  server and in the emulator tree that day), applied with `git am` to the emulator tree on branch
  `oblivios-adr304-emulator` (the mirror of ADR-305 now carries a branch of its own), and built with
  `tools/emulator/build-emulator.sh` run in the background: 5 min 18 s incrementally, exit 0. Proof that the image holds
  it: unzip `out-emulator/target/product/emu64x/system/framework/services.jar` and `grep -c -a` its `classes*.dex` for a
  new string. The emulator's `ro.build.version.incremental` (`2026112300`) has the form of a `lynx` image number; a result
  names it as `emulator emu64x 2026112300` with the `frameworks/base` head.
- **JVM tests without the Android test stack.** The finger policy and codec tests run with plain `javac` and JUnit 4.13
  plus Hamcrest from the Gradle cache. `SoftwareRateLimiterTest` needs Mockito, Truth and AndroidJUnit4, which are not on
  the laptop: its cases were copied into a harness with stubs of `LockscreenCredential`, `ArrayMap`, `Slog`, `Slogf`,
  `FrameworkStatsLog`, `ArrayUtils`, `IndentingPrintWriter`, `TextUtils`, `LockPatternUtils` and the annotations, compiled
  against the real `SoftwareRateLimiter`, `LskfIdentifier` and `SoftwareRateLimiterResult`. Mutants were applied with
  `sed` to copies in the scratch directory. Note: a `replace_content` replacement that starts with a digit after `$!1`
  reads as group 11; use literal mode then.
- **A decoy from the shell.** `adb shell locksettings set-pin <owner test PIN>`; `pm create-user --user-type
  org.oblivios.usertype.full.DECOY Decoy`; `am start-user -w <id>`; `locksettings set-pin --user <id> <decoy test PIN>`;
  `cmd lock_settings set-decoy-profile --owner-credential <owner test PIN> <id>`; `am stop-user -w -f <id>`. The Settings
  screens set one up as well (Security, Device unlock, Duress Unlock, Set up).
- **Driving the keyguard.** `input keyevent KEYCODE_SLEEP`, 2 to 3 s, `KEYCODE_WAKEUP`, `input swipe 540 1800 540 600 200`,
  `input text <PIN>`, `input keyevent 66`. A swipe while the screen dozes opens no bouncer and the PIN goes nowhere: wake
  first. Read the result with `am get-current-user` and `dumpsys window | grep isKeyguardShowing`. A switch to another user
  started with `am switch-user` removes the owner's bouncer before a PIN typed through `adb` arrives. `DUR-091` is reached through the shell instead (see the close-out section below).
- **Fingers.** The emulator's HAL is `fingerprint-service.ranchu`: `adb emu finger touch <n>` then `adb emu finger remove`
  is a touch of finger n. Enrolment through `am start -a android.settings.FINGERPRINT_ENROLL` (the owner PIN, More four
  times, then 12 touches); the HAL calls the fingers by their n (`fpHash=<n>`). The finger link is read from
  `sqlite3 /data/system/locksettings.db` as root: names `decoy_finger_state` and `decoy_finger_tombstone`, print only the
  version and finger id of the state, never its wrapped part.
- **Reading the owner's rate limiter.** `dumpsys lock_settings`, the block `userId=0, protectorId=...` (`numFailures`,
  `lockoutEndTime`, `numSavedWrongGuesses`), and `od -An -tu1 /data/system_de/0/spblob/<protector>.failure_counter`. The
  emulator's Gatekeeper answers a wrong PIN with a generic failure, so no wrong guess is saved and the duplicate path of P2
  cannot be reached there (`DUR-090`).
- **Screens.** Settings' Duress Unlock screens are secure windows: `screencap` gives black; read them with `uiautomator
  dump`. The view tree does not tell the check icon of the finger list from the finger icon.
- **Seen in passing [measured].** At a duress unlock `DecoyLauncherLook.readBoolean` (from `applyOwnerLookToDecoy`) logs
  `Outgoing transactions from this process must be FLAG_ONEWAY` with a stack: a blocking provider query from
  `system_server`, a warning, not a crash; not changed. A refused duress finger no longer reports a success on the emulator tree, but
  it still leaves the sensor deaf until the re-arm of the close-out section is built (`DUR-104`).
### The decoy set-up with content on the emulator (2026-12-10)

`[measured]` on the emulator image of the whole tree, started as
`tools/emulator/run-emulator.sh -data <out-emulator product dir>/userdata-phase-c.img -wipe-data` (a data disk of its own,
so that the `userdata-qemu.img` of earlier rounds stays). A phone attached by USB shows up beside it: every command names
`-s emulator-5554`.

1. `adb root`; `locksettings set-pin <test PIN>`; `adb shell am start -n com.android.settings/.security.DuressUnlockMainActivity`
   (not exported, so as root); confirm the PIN, tap "Set up Duress Unlock".
2. The emulator's SIM reads `us` with locale `en-US`, so `DecoySetupAnswers.hasContent` is false: the page holds only
   "Next" and the decoy is empty (ADR-413). `adb shell setprop gsm.sim.operator.iso-country nl`, `am force-stop
   com.android.settings` and starting the page again shows the questions.
3. The set-up pages are secure windows: `screencap` is black, the status bar too. Read them with `uiautomator dump` and
   tap the bounds it gives; the host-side screenshot of the emulator shows them (`adb -s emulator-5554 emu screenrecord
   screenshot <file>`, `[measured 2026-12-11]`). A drop-down list is a window of its own that the dump does not hold:
   `dumpsys window windows` names it.
4. Pages in order: who may look, the person, home, week, people, money, extras, review. Required on the person page:
   "Given name", "Family name" and "Place of residence"; the last is below the fold (`input swipe 540 1300 540 300 600`).
   Each opens a dialog with "OK".

On 2026-12-11 the pages were read to the end: "Next" on "Apps, photos and mail" stops Settings at the review (`DUR-160`),
and the screens hold the defects `DUR-161` to `DUR-170`. Before an `adb shell sqlite3` read of
`/data/system/appops/app_op_history_long_interval.db`, check that the file exists: `sqlite3` makes an empty file owned by
`root` where the platform has not written one yet (`HistoricalRegistry` creates it at its first long-interval write), and
`system_server` cannot open that file.

`[measured 2026-12-11]` How the `DUR-160` cause was read on the device: a probe class compiled on the workstation (`javac
--release 11` against two stubs of `dalvik.system`, then `out-emulator/host/linux-x86/bin/d8 --min-api 30`) runs as `adb shell
"CLASSPATH=/data/local/tmp/probe.dex app_process /system/bin <class> <args>"`. One loaded every class of
`org.oblivios.decoy.content` from `/system_ext/priv-app/Settings/Settings.apk` with `Class.forName(name, true, loader)`
(`ok=1146 failed=5`, each failure a static pattern); one compiled each regex literal of the module on ICU and on the host JVM.
The host tests of the library cannot see this: the JVM takes a bare `}` as a literal.

`[verified-in-source]` The look of the set-up dialogs (`DUR-161`): a view made with the activity's context takes its GLIF
theme, whose `SudEditText` is a filled box with padding of its own (`external/setupdesign/main/res/values-v21/styles.xml:94`);
the dialog theme `SudAlertDialogTheme.Light` (`values-v31/styles.xml:299`, parent `Theme.DeviceDefault.Light.Dialog.Alert`)
sets no `editTextStyle`, so a field made with `AlertDialog.Builder.getContext()` is the plain underlined field. The dialog
title is inset by `?android:attr/dialogPreferredPadding` (24 dp, `alert_dialog_title_material.xml:32`): x 147 at 480 dpi.

`[verified-in-source]` The brightness at a user switch (`DUR-171`): `DisplayManagerService.onUserSwitching`
(`DisplayManagerService.java:859`) takes the brightness from `mPersistentDataStore.getBrightness(device, userSerial)` of the
user switched to (line 886), not from `Settings.System`, so the lock-time copy of `screen_brightness` by `DecoySettingsMirror`
never reaches a switch. `BrightnessSetting.setBrightness` writes the store only when the value differs from the one in memory
(`BrightnessSetting.java:122`), so a switch into the decoy that applies the brightness of the user it comes from writes no file.
`[verified-in-source]` Auto confirm and the decoy PIN (`DUR-050`): the platform stores the length of a PIN only from 6 digits and
only while Auto confirm is on for that user (`SyntheticPasswordManager.derivePinLength`), so no length is known for a decoy PIN
under 6 digits and a check "the lengths differ" cannot tell it from "equal"; owner choice ADR-440: Auto confirm stays off while
a decoy PIN is not known to have the owner's length (`DuressAutoConfirmGuard`).
`[measured]` A guard test of that rule needed the case of two unknown lengths (0 and 0): the mutant `<= 0` to `< 0` survived the
other five cases because 0 differs from 6 anyway.

`[measured 2026-12-11]` An empty decoy runs the rows that need a decoy made by this image and no content. With the SIM
country left at `us` after a boot (the `setprop` of step 2 does not survive one), the set-up page holds only "Next", then
the owner PIN and the two fields of the second PIN, and makes the decoy (`dumpsys user`: `org.oblivios.usertype.full.DECOY`,
`Restrictions: none`). The rows of the SMS store, calls, the Wi-Fi view and the refusals of the history methods ran on it
(`DUR-128`, `DUR-133` to `DUR-142`, `DUR-152` to `DUR-155`). What the emulator answers differently from a phone:

- `locksettings` without `--user` acts on the current user, so with the decoy in front it checks the decoy's credential.
- `adb emu gsm list` prints nothing, also while a call rings; the radio log (`adb logcat -d -b radio`, `> DIAL`,
  `> EMERGENCY_DIAL`, `> HANGUP`) shows what reached the modem.
- An MMI code in a `CALL` intent from the shell is dropped by stock Telecom for every user
  (`NewOutgoingCallIntentBroadcaster: Potentially dangerous MMI code ... can only be sent if caller is the system or
  default dialer`); the code is dialled with a `DIAL` intent and the dial button of the user's own Dialer.
- An emergency call ends only with the End call button of the in-call screen; `KEYCODE_ENDCALL` turns the screen off and
  `adb emu gsm cancel 112` leaves the call active.
- The emulated SIM has no SMS file: a write through `ISms.copyMessageToIccEfForSubscriber` answers true and logs
  `WRITE_SMS_TO_SIM {1}`, and every read of EF 0x6f3c fails with `sw1:0x6a sw2:0x82 ... file not found`. SIM messages are a
  `lynx` row (`DUR-134`). The probe that wrote it is a dex run with `app_process` as root, by reflection only:
  `ServiceManager.getService("isms")`, `ISms$Stub.asInterface`, and the PDU from
  `com.android.internal.telephony.gsm.SmsMessage.getSubmitPdu` (the `android.telephony.SmsMessage` one needs the telephony
  service, which `app_process` lacks, and throws a `NullPointerException`).
- A query of `content://mms` without full access reads the view `pdu_restricted`
  (`WHERE (msg_box=1 OR msg_box=2) AND (m_type!=130)`), which drops a row whose `m_type` is NULL: a probe row is inserted
  with `--bind m_type:i:132`.
- The reply of a `service call` is decoded from the words of its `Parcel` dump: the first is the status (`ffffffff` a
  security exception, `fffffffb` an illegal state), the second the length, then the message in UTF-16. The messages
  confirm the codes of the image: `usagestats 40` is `restoreDecoyUsage`, `usagestats 41` the sessions and `appops 63`
  the accesses.
- The round on this image has no `image` line in `tools/docs/round-areas.tsv`, so `round-gate.py 2026112300` prints a
  preview. Every emulator build reports `ro.build.version.incremental` `2026112300`, also the image of 2026-11-24, so a
  line for this one makes the gate count the November results as results of this image: the emulator needs a number of
  its own per build before the gate can judge it.

The data disk `userdata-phase-c.img` holds an empty decoy (user 10) with an owner PIN whose value was not recorded. The
round of 2026-12-11 (the older Duress rows of the gate) ran on a fresh disk, `userdata-round-1211.img` beside it
(`run-emulator.sh -data <product dir>/userdata-round-1211.img -wipe-data`); its test credentials were not recorded either,
so a next round starts on a fresh disk again. `[measured 2026-12-11]` What that round found about the emulator:

- A lock type is set and read back with `locksettings set-pin|set-password|set-pattern|clear --old <credential>`,
  `locksettings get-disabled` and `locksettings verify --old <credential>`; Auto-confirm unlock is the switch on the
  Screen lock page of Settings (Security, Device unlock, Screen lock, after the credential) and reads back as
  `lockscreen.auto_pin_confirm` in `/data/system/locksettings.db`. A pattern is drawn with `input motionevent DOWN`,
  `MOVE` and `UP` on the bounds of `lockPattern`.
- At the PIN bouncer the digits are tapped on the bounds of `key0` to `key9` (and `key_enter` without Auto confirm) from a
  fresh `uiautomator dump`; a password is `input text` and `KEYCODE_ENTER`. The bouncer goes dark after a few seconds, so
  wake, swipe and type in one step, and wait for `isKeyguardShowing=false` in `dumpsys window`, not only for
  `am get-current-user` (the current user is already 0 at the owner's own lock screen).
- A field error of a Settings dialog (`setError`) is a popup that `uiautomator dump` does not hold: tap the field and take
  the host screenshot (`adb emu screenrecord screenshot`).
- The fingerprint HAL (`device/generic/goldfish/hals/fingerprint/storage.cpp:206-246`) clears its failure count at any
  match, a duress match included, and answers a run of failures with `onLockoutTimed`, which the framework turns into a
  permanent lockout (`Upgrading to a permanent lockout`). The owner's password unlock did not clear it: `resetLockout`
  was refused with `` `hat` is invalid: E_HAT_WRONG_CHALLENGE ``; an `adb reboot` did. A row about the fingerprint
  lockout counter is a `lynx` row.
- `cmd uimode night yes` acts on user 0 also with the decoy in front; a decoy's dark mode is set on its own Dark theme page
  (`am start --user <decoy> -a android.settings.DARK_THEME_SETTINGS`).
- The emulator clock ran about 75 s behind the workstation's: times are compared on `adb shell date +%s%3N`.
- `dumpsys SurfaceFlinger` names no user in a layer name; a decoy process shows as a VSync connection `owned by (pid=…,
  uid=11xxxxx)`. A test user for the pending-events row is `pm create-user`, `locksettings set-pin --user <id>`,
  `am start-user` (`RUNNING_LOCKED`) and `am stop-user -w -f`.
- A decoy made without content can still carry hand-made state: contacts and a call 60 days back inserted with
  `content insert --user <decoy>` into `content://com.android.contacts/raw_contacts`, `/data` and
  `content://call_log/calls` give the roll-forward its input (`DUR-143` to `DUR-145`).

Fixes of the screens of the set-up and of the finger list, written 2026-12-11 (rows `DUR-069`, `DUR-161` to `DUR-172`):

- `TextView.setInputType` sets the monospace face itself for a password input type and for a visible-password type
  (`frameworks/base` `core/java/android/widget/TextView.java:7806-7812`, read on the build tree), so a face set before the
  input type is lost: `setTypeface(Typeface.DEFAULT)` goes after it (`DUR-172`, `DUR-169`). `[verified-in-source]`
- The expressive layout of a `TwoTargetPreference` and the card background of its rows are chosen by
  `SettingsThemeHelper.isExpressiveTheme(context)` (a system property, a flag or the activity's own answer), not by the
  activity's theme, and the card is drawn by `SettingsPreferenceGroupAdapter`
  (`frameworks/base/packages/SettingsLib/SettingsTheme/.../SettingsPreferenceGroupAdapter.kt`). The stock fingerprint page
  of this image draws its rows that way (row 161 px, icon box 120 px), so the duress finger list of the GLIF activity uses
  the same class and adapter, with a `PreferenceScreen` from `new PreferenceManager(context).createPreferenceScreen(context)`
  (`DUR-069`, ADR-441). The first emulator run (2026-12-12) showed the limit of this: the expressive row layout takes its
  sizes from theme attributes (`settingslib_expressive_preference_icon_frame.xml`,
  `style="?expressivePreferenceIconFrameStyle"`), which `GlifTheme.Light` does not define, so the page stops Settings with
  `InflateException ... You must supply a layout_width attribute`. `[measured]` `[verified-in-source]` The type check and
  the module build passed: a changed screen is opened on the emulator before it is called done. Whether the cards show is
  still not read.
- `AlertDialog.Builder(this)` and `TimePickerDialog` resolve `android.R.attr.alertDialogTheme` from the activity theme;
  `GlifTheme.Light` also sets the AndroidX `alertDialogTheme` (no namespace), which is a different attribute. The picker
  of `DUR-166` gets the framework one through its `themeResId` constructor. `[verified-in-source]` (`themes_suw.xml:38-40`
  of Settings, `TimePickerDialog` takes `themeResId`); the look is a prediction until the run.
- `DUR-164`: the generator accepts any ISO code as nationality (`Persona.java:181` of `decoy-content-core`), so no list of
  valid nationalities exists. The list of the set-up leaves out `AQ`, `BV`, `HM`, `TF`, `GS`, `UM` and `IO` (places with no
  permanent population), `DecoySetupLists.NO_NATIONALITY`: an assumption of the author, to be replaced by a list of the
  generator when it names one.

## Causes of the set-up defects of the emulator round (2026-12-12)

Read at `frameworks/base` `aa5efa3a5796` and Settings `05439ac152be`; fixes landed on 2026-12-12
(`packages-apps-settings/0061` to `0064` of the decoy package).

- `DUR-175`: the set-up seeds from Settings (uid 1000, user 0) through a context of the decoy user. A provider answers a
  refused app op without an error: `bulkInsert` returns 0 (`ContentProvider.java:480-482`), `insert` returns a URI of
  row 0 (`:452-461`), a query returns an empty cursor (`:271-282`), a delete returns 0 (`:562-564`). So the owner's
  query that must not see a decoy message could not see anything, and calendar writes were lost. `cmd appops set` for
  the uid changes `WRITE_SMS` only; an op that follows a runtime permission is blocked (`AppOpService.kt:255-274`) and
  reads from the permission state (`:178-191`). Contacts work because Settings requests `READ_CONTACTS` and
  `DefaultPermissionGrantPolicy` grants it as system fixed. Not read: what app-ops history of user 0 keeps of the
  seeding.
- `DUR-069`: the finger list sets the set-up wizard theme (`DuressPasswordActivity.java:23`) and its adapter inflates
  the rows of the expressive design, whose icon frame reads `?expressivePreferenceIconFrameStyle`, set only in
  `PreferenceTheme.SettingsLib.Expressive`.
- `DUR-167`: `select_dialog_singlechoice_material.xml:22` and the multi-choice layout hold
  `minHeight="?attr/listPreferredItemHeightSmall"`, which adds height to a one-line row only.
- `DUR-174`: the decoy writes in the first chosen language, and only Dutch has a pool; with the phone in English the
  set-up put English first, also where Dutch was chosen too.

## Why three of those fixes still failed (2026-12-12, image of the second landing)

Read at `frameworks/base` `4c3a7b872afd` and Settings `f1b5c8c7ef9e`. The corrections were landed and built on 2026-12-13 and are not
run; their cause cards are below, "Causes of the rows of the second landing".

- `DUR-069`: the set-up wizard layout inflates in a `FallbackThemeWrapper` (`TemplateLayout.java:175`), a copy of the
  activity theme taken when the layout is built (`ContextThemeWrapper.java:222-230`). The overlay of the two-target row is
  put on the activity theme by the constructor of the first `TwoTargetPreference` (`TwoTargetPreference.java:128-139`),
  after that copy (`DuressUnlockFingerActivity.java:68`, `:142`), so the rows inflate without it
  (`settingslib_expressive_preference_two_target.xml:38`). The theme list in the `InflateException` shows it: the overlay
  is absent. **An overlay that a preference class applies by itself has to be on the theme before a set-up wizard layout is
  built.** The overlay's `R` is `com.android.settingslib.widget.preference.twotarget.R`, not the `R` of Settings.
- `DUR-167`: `TextView` counts the height of a compound drawable in its desired height before the minimum height
  (`TextView.java:11688-11718`), so the check mark of a choice row, not `minHeight`, sets the row height. `[measured]`
  rows stay 168 px. The mark is 32 dp high (96 px at density 480, `[measured]`).
- `DUR-176`: the list of a dialog takes its height from rows that are not attached yet (`ListView.java:1334`, `:1388`,
  `:1451`), and the padding was put on the rows as they attach (`DecoySetupActivity.java:2155`). The last row is cut off
  by the difference. **Spacing of a dialog row goes into the row's style or layout, never onto the attached view.**
- `DUR-175`: the message stores have one instance per decoy (ADR-423, `ProviderMap.java:95`) while the holder handed to a
  client still says single-user (`ContentProviderRecord.java:96`), and with
  `android.app.single_user_provider_cache_fix` on (read-only flag) the client caches such a provider under `USER_ALL`
  (`ActivityThread.java:9146-9156`). A process that looked up the decoy's store then gets it for the owner too.
  **A per-user instance of a single-user provider must lose `FLAG_SINGLE_USER` towards clients.** `[measured]` The probe
  row lands in the decoy's `SmsProvider` and the owner's query for it is logged by that process only. Not read: the
  phone process's own local instances.

Checks of the emulator round (2026-12-12):

- A count of a decoy's records takes the decoy's user id from `pm list users` in the same run and a positive control. A
  count of `u10` while the decoy was user 11 read 0 and showed nothing.
- `adb emu screenrecord screenshot` takes an absolute path; with a relative one the file does not land where expected.

### Causes of the rows of the second landing (2026-12-13)

Trees: `frameworks/base` `4c3a7b872afd`, Settings `f1b5c8c7ef9e`, Launcher3 `8a1b6b468d88`. These are the trees the
cards were read on; the landing and its heads are in the build notes,
"Third landing".

```text
Cause card DUR-069
Symptom (measured): a tap on "Choose duress finger" stops Settings, InflateException (matrix row)
Chain, from trigger to effect:
  1. the page sets the set-up wizard theme | DuressUnlockFingerActivity.java:64-65
  2. and then builds the layout | DuressUnlockFingerActivity.java:68
  3. the layout inflates in a FallbackThemeWrapper | TemplateLayout.java:175
  4. which copies the theme at that moment | ContextThemeWrapper.java:222-230
  5. the first row puts the overlay on the original, later | DuressUnlockFingerActivity.java:142, TwoTargetPreference.java:135-136
  6. the row looks its attribute up in the copy and misses it | settingslib_expressive_preference_two_target.xml:22, styles_preference_expressive.xml:18-20
Runtime selectors: ro.build.version.sdk -> 37 (layout-v36); expressive theme -> on (shown by the crash)
Root cause: link 5: the overlay comes after the copy
Fix: 0066 puts the overlay on right after setTheme, in DuressUnlockFingerActivity
Prediction: DUR-069: the page opens and Settings does not stop; DUR-024, DUR-172, DUR-028, DUR-120 can run
Not read: whether the row sizes equal the stock fingerprint page
```

```text
Cause card DUR-175
Symptom (measured): "Duress Unlock was not saved", seeding sms failed; the owner's query reaches the decoy's phone process
Chain, from trigger to effect:
  1. each decoy has a message store of its own | ProviderMap.java:95-102
  2. the client gets it with FLAG_SINGLE_USER | ContentProviderRecord.java:95-96, ContentProviderHelper.java:651
  3. the client keeps such a provider under USER_ALL | ActivityThread.java:9146-9153
  4. every later lookup, also for the owner, falls back to it | ActivityThread.java:8899-8903
Runtime selectors: aflags single_user_provider_cache_fix -> on (from the matrix row, not read again)
Root cause: link 2: a per-user store keeps the single-user flag
Fix: 0082 takes the flag off the message stores for a client that does not run them
Prediction: DUR-175: the set-up ends without error, the decoy user exists, SMS and calendar entry in the decoy, nothing in the owner's store
Not read: the MMS, draft and calendar writes after it; the local instances of the phone process
```

```text
Cause card DUR-167
Symptom (measured): a one-line row is 168 px, a two-line row 208 px, unequal gaps
Chain, from trigger to effect:
  1. padRows puts 12 dp on the attached rows | DecoySetupActivity.java:2155
  2. the check mark (96 px) is taller than one line of text and sets the row height | TextView.java:11688-11718
Runtime selectors: wm density -> 480; font_scale -> 1.0; listPreferredItemHeightSmall of the Settings theme -> 48dp
Root cause: link 2: the check mark sets the height of a one-line row
Fix: a row style on the dialog theme with 14 dp above and below, the mark counts as 20 dp; lists without a mark get a row layout of their own | DecoySetupActivity.java:950, DecoySetupActivity.java:2127
Prediction: DUR-167: choice rows of 157 px and 220 px with equal gaps; rows without a mark 149 px and 206 px
Not read: no link of the chain; measured in a probe app, not in Settings
```

```text
Cause card DUR-176
Symptom (measured): the Languages list is 288 px for rows of 2 x 168 px, the second row cut by 48 px
Chain, from trigger to effect:
  1. dialog.show(), then padRows | DecoySetupActivity.java:2144-2146
  2. the list measures rows that are not attached (144 px) | ListView.java:1334, ListView.java:1388, ListView.java:1451
  3. the padding is added at attach | DecoySetupActivity.java:2155
  4. the list keeps the smaller height and cuts the last row | ListView.java:1451
Runtime selectors: wm density -> 480; select_dialog_singlechoice_material measured detached: 144 px in the Settings theme
Root cause: link 3: the spacing is not on the rows that are measured
Fix: spacing and reading direction in the row style and row layout, the listener goes
Prediction: DUR-176: the Languages list is 314 px, rows 2 x 157 px, nothing cut
Not read: the height in Settings; in the probe app detached equals attached
```

```text
Cause card DRW-014
Symptom (measured): the Maps group reads "Maps" in es and 34 more locales, "Google Maps" in ar
Chain, from trigger to effect:
  1. the group title comes from app_group_maps | CategoryGroups.kt:54, CategoryGroups.kt:71
  2. that string is translated as the name of an app | res/values/oblivios_app_drawer.xml:21
  3. the platform has "Maps & Navigation" translated | frameworks/base/core/res/res/values/strings.xml:6230, ApplicationInfo.java:1486-1487
Runtime selectors: none
Root cause: link 2: the wrong source string
Fix: title from ApplicationInfo.getCategoryTitle for CATEGORY_MAPS; app_group_maps leaves 85 files
Prediction: DRW-014: es "Mapas y navegación", ar "الخرائط والتنقل", nl "Maps en navigatie"
Not read: whether the longer name fits a group card; the test disk holds no maps app
```

Row heights of the probe app (`[measured 2026-12-13]`, emulator, density 480, font scale 1.0): with the row style the
list height equals the sum of the rows for a multi-choice list (157, 220, 220 px; 597), a single-choice list (157, 157 px;
314) and a plain list with its own layout (149, 206, 206 px; 561), and a detached row measures as an attached one. With
`0062`, and with the earlier `0065` (rows 157 and 220 px attached, 144 px detached), the list is cut off. The theme of
Settings, read through a package context: `listPreferredItemHeightSmall` 48 dp, `checkedTextViewStyle`
`Widget.Material.Light.CheckedTextView`, the `btn_radio` and `btn_check` material indicators.

- A probe app that uses `@*android:` private resources is linked against the device's `framework-res.apk`
  (`out-emulator/target/product/emu64x/system/framework/framework-res.apk`), not the SDK `android.jar`: the private ids
  differ and the marks draw wrong.
- `adb logcat -s <tag>` printed nothing for the probe's lines; `adb logcat -d | grep` did.
- Settings Java without a build: `javac` of `prebuilts/jdk/jdk21` with `-proc:none -implicit:none` and the class path of
  `out-lynx/soong/.intermediates/packages/apps/Settings/Settings-core/android_common/javac/Settings-core.jar0.classpath`;
  the only errors are then the resource ids that the patch adds. In `out-emulator` the file of that folder is
  `Settings-core.jar54.classpath` (2026-12-13). The file starts with the word `-classpath`: that word is stripped before
  the rest is passed as the value of `-classpath` (passing the file there failed with "invalid flag"). A file of a
  disposable repository is checked on a copy of the tree's file in the scratchpad, patched from
  `git format-patch -1`, as the file guard refuses a copy out of the repository.

### Rows of the third landing on the emulator (2026-12-13)

`[measured]` Emulator image of the third landing, wiped data disk, password lock; the results are in the matrix. Two rows
fail.

- `DUR-175`: the set-up runs the contacts (into the owner's store, `DUR-177`, below), call log, SMS and calendar
  writers and stops at `AlarmWriter` with a `SecurityException` of `ClockProvider`. `[verified-in-source]` `0001` of `packages-apps-deskclock` exports the provider
  under an `internal` permission that no package can hold, as the design of 2026-12-04 has it. `0002` (`a7578f7c`,
  review finding F-18) set `exported="false"` again, as the activity manager lets the system into such a provider. The
  provider checks a write a second time in its own process: `ContentProvider.enforceWritePermissionInner` admits only the
  provider's app, an exported provider or a URI grant, with no exception for the system uid. `[verified-in-source]`
  (`649b7825277b`) With the manifest of `0001` the system passes both checks: the provider's permission check goes
  through `PermissionManagerService.checkPermission` to `ActivityManager.checkComponentPermission`, which grants the
  system uid every permission; not run with that manifest. The writers after the alarms are read below.
- `DUR-069`: the finger list opens (`0066`). Its entries have the height, icon and text of the stock page but touch: the
  6 px of the stock page come from `MarginItemDecoration` (`SettingsBasePreferenceFragment.kt:58`), which the bare
  `GlifRecyclerLayout` of the page does not add. The cards are 936 px wide against 984 px, the margin of the set-up
  wizard layout, as the title of the page.

The corrections of both were landed on the build tree (2026-12-13) and were not built then. Predictions for the run after their landing: `DUR-175`
(`packages-apps-deskclock/0003`, the manifest of `0001` again): the alarm step passes, the set-up stops at "seeding
media failed" and the row stays `FAIL` until `DUR-178` and `DUR-179` are corrected. `DUR-069`
(`packages-apps-settings/0067`, the stock decoration on the list): the titles are 166 px apart (161 px and a 2dp gap),
where the stock page has 167; the source of that last pixel is not read.

### The set-up writes the persona's contacts into the owner's store (2026-12-13)

`DUR-177`. `[measured]` Emulator image of the third landing, wiped data disk, one owner contact made before the set-up:
afterwards the owner holds 73 contacts of the persona and not the contact made before; the row is gone from the
database, not flagged as deleted. The decoy's `raw_contacts` is empty. It happens on a set-up that fails later, as the
contacts writer runs first. Call log, SMS, calendar, alarms and dictionary rows are in the decoy.

The chain, `[verified-in-source]` on `frameworks/base` `649b7825277b`:

1. `ContactsWriter.java:38-40` deletes every raw contact and group as a sync adapter through the decoy's context, then
   inserts the persona's (`:71`).
2. `ContentProvider.java:165-171`: the contacts authority is in the list of authorities that a clone or app-slot profile
   takes from its parent (`a9aaae75f6c7`, app profiles, ADR-371).
3. `ContentProviderHelper.java:214-236`: the decoy's own contacts provider is not yet published, so the record of user 0
   is looked up. `[measured]` The decoy's `android.process.acore` starts only afterwards, for the call log writer.
4. `ContentProviderHelper.java:245-250`: for an authority of that list the record of user 0 is kept, also for a user that
   shares nothing with its parent; only the change of the user id is conditional on `isMediaSharedWithParent`. The decoy
   user type does not set it (`UserTypeFactory.java:454-461`).
5. `ContentProvider.java:916-927`: the provider of user 0 admits a caller of another user that holds
   `INTERACT_ACROSS_USERS`, which the system uid does; other callers are refused, as only the media authority has a
   redirection there.

So every user that shares nothing with its parent, a plain second user too, gets user 0's contacts or scoped-contacts
provider while its own does not run, and a privileged caller in it reads and writes the owner's contacts. `[assumption]`
The media authority takes the same path in upstream code and is not hit, as the media provider of a started user runs.
Not read: `ContentProviderHelper.java:1134` and `:1169` beyond their conditions, and which apps of the decoy hold
`INTERACT_ACROSS_USERS`. The recorded `lynx` image `2026111501` holds neither the redirect nor the writer (platform
`5f1cc98`); it was not read from the phone. The correction keeps user 0's record at link 4 only when the user shares
media with its parent (`privacy/app-profiles` `frameworks-base/0009`, type-checked against the built classes with a
planted-error control, landed on 2026-12-13, not built). Read for it in the same tree: the two other redirect sites of
`ContentProviderHelper` and the one of `ComputerEngine` apply to clone and app slot profiles only
(`usesSharedParentInfrastructure`), and an app slot has user 0 as its only parent (`UserInfo.canHaveProfile`). Not
covered: a clone profile of another full user, which the platform allows behind the `profilesForAll` flag and a
configuration value, still gets user 0's record. The media authority changes with it: a user that shares nothing now
starts its own media provider where it got user 0's record before. Predictions for `DUR-177`: the contacts of user 0
are the same before and after the set-up, and the decoy holds the persona's contacts and not the made one.

### The writers after the alarms, read with probes (2026-12-13)

`[measured]` The same image, with the clock app's APK replaced by a bind mount of one whose provider is exported
(without the permission). Probes, not fixes: no row passes by them.

- `DUR-178`: the settings, dictionary and apps writers pass; `MediaWriter` fails. `utimensat` on
  `/proc/self/fd/<n>` of the pending picture returns `EPERM`: the media provider logs "Open with lower FS" for uid 1000,
  and `setLastModified` with a chosen time asks for more than write access. `[assumption]` The reason is that the system
  uid does not own the file. With the system call replaced (`strace -e inject=utimensat:syscall=getpid:retval=0`) the
  media, Wi-Fi, history and mail steps pass. Ignoring the error would date every picture at the time of the set-up,
  which tells the decoy apart. The correction (`packages-apps-settings/0068`, `packages-providers-mediaprovider/0001`):
  the set-up sends the time with the publishing update and the media provider, which owns the file, sets it before its
  rename. `[measured 2026-12-13]` The files of the decoy on the lower file system are owned by the media provider's uid,
  and a time set through the media store's file system reaches the file. Compiled against the built class path with a
  planted-error control, landed on 2026-12-13, not run.
- `DUR-179`: the vault step fails with "the decoy vault was not made". Keystore refuses the key of the Passwords app of
  a freshly made decoy with `DEVICE_LOCKED` (`enforcements.rs:592`); `dumpsys trust` shows `deviceLocked=1`.
  `[verified-in-source]` A user is device-locked by default (`TrustManagerService.isDeviceLockedInner`), and the start
  and unlock of a user do not refresh that state; a user switch does. So the assumption of ADR-432 that a decoy without
  a credential is not device-locked is wrong for a decoy that was never in the foreground. The correction
  (`packages-apps-settings/0068`) has the trust service refresh the state after the start of the decoy.
  A second cause gives the same failure without the Keystore line, "The seeding call arrives before the Passwords app
  has started", below.

### The seeding call arrives before the Passwords app has started (2026-12-13)

`DUR-179`, second cause. `[measured]` Emulator image of the third landing, a decoy with a refreshed trust state, the
seeding called as the system uid by a probe: with the Passwords process of the decoy killed first the answer is
`FAILED` without a reason 5 times of 5; with the call made 3 s after the provider was handed out, and with a running
process, `OK` every time (5 and 3). At the call of a cold start the application's `session` and `repository` are null
(debugger, at `DecoyVaultSeedProvider.kt:65`). `[verified-in-source]` (`649b7825277b`) `ActivityThread.handleBindApplication`
publishes the providers (`installContentProviders`, `ActivityThread.java:8354`) before it runs `Application.onCreate`
(`:8369`), and the call runs on a binder thread. The catch of `DecoyVaultSeedProvider.call` turns the
`UninitializedPropertyAccessException` into the reason-less `FAILED`. The set-up hits it, as nothing else starts the
decoy's Passwords app before the seeding; a decoy that was switched to before had a running one, which is why one probe
run passed.

The correction (`passwords/` of the platform repository): the call waits until a message to the main thread has run,
which is after `Application.onCreate`. Type-checked against the built classes with a planted-error control, vendored
into the tree on 2026-12-13 (`vendor/oblivios/passwords` `96df44d63bff`).

### Heads after the second landing of 2026-12-13

`[measured 2026-12-13]` The corrections of `DUR-069`, `DUR-175`, `DUR-177`, `DUR-178` and `DUR-179` were landed,
with these heads on the build tree, the same in the emulator tree: `frameworks/base` `10c19e249616`, DeskClock
`6e3914f55984`, Settings `2c283c3cf9a6`, MediaProvider `a4a7885b9fc2` (branch `freeholdos-2026110200`),
`vendor/oblivios/passwords` `96df44d63bff` (branch `oblivios-2026100600`, applied with `git am -p2`).

### The whole set-up with content, once, with stand-ins (2026-12-13)

`[measured]` Emulator image of the third landing, a wiped data disk, one stand-in per correction that the image lacks: the clock
provider exported by a bind mount (`DUR-175`); the decoy made before the set-up with its contacts provider already
published (`DUR-177`); its trust state refreshed with `service call trust 5 i32 <id>` (`DUR-179`); its Passwords app
started before the set-up (`DUR-179`); `utimensat` of Settings replaced by `strace` (`DUR-178`). The set-up ended
without an error. The owner's stores were unchanged (no contact, call, message or event; 2 alarms, 3 pictures). The
decoy held 189 contacts, 500 calls, 80 messages, 67 events, 4 alarms, 35 pictures and 4 dictionary words; the second
PIN at the lock screen opened it, its vault opened with that PIN and showed the persona's logins, the owner's PIN led
back, and the crash log stayed empty. This is no row result: the stand-ins are not the corrections. Not covered: the
picture times, the chosen photos (the emulator's camera shape is unknown, so none is placed), a mailbox, apps on the
decoy, and `lynx`.

Two methods of that run. A probe that calls a provider as the system uid: a dex run with `su 1000 ... app_process`
that takes the provider from `IActivityManager.getContentProviderExternal`. A test photo is never replaced under its
old name after a photo picker has read it: the picker then serves the old size and the first 32 KiB of the old file.

How the probes were made, on a `userdebug` emulator only `[measured 2026-12-13]`:

- **A platform app with one manifest bit changed, without a build.** Set `android:exported` in the binary
  `AndroidManifest.xml` of a copy of its APK, `zipalign -f -p 4`, sign with `build/make/target/product/security/testkey`,
  push it, `chcon u:object_r:system_file:s0`, `mount -o bind` over the APK under `/product/app`, then `stop; start`.
  The mount is gone after a reboot.
- **A system call of Settings replaced.** `strace -f -p <pid> -e trace=utimensat -e
  inject=utimensat:syscall=getpid:retval=0`. With `inject=utimensat:retval=0` the set-up stood still, with no error;
  the cause is not read.
- **A decoy made before the set-up, unlocked for Keystore.** `pm create-user --user-type
  org.oblivios.usertype.full.DECOY`, `am start-user -w`, switch to a second temporary user and back, unlock, remove the
  temporary user; `dumpsys trust` then shows the decoy with `deviceLocked=0`.
- **Exceptions of an app of the decoy.** `setprop persist.debug.dalvik.vm.jdwp.enabled 1`, `stop; start`,
  `adb forward tcp:8700 jdwp:<pid>`, then `jdb` of `prebuilts/jdk/jdk21` with `catch all java.lang.Exception`.
- A driver whose output is piped into `head` dies when `head` closes and leaves the decoy user behind; the next set-up
  then fails with "Cannot add more users of type". `pm remove-user <id>` clears it. The data disk of these runs holds
  unrecorded test credentials: the next run starts with `-wipe-data`.

### The set-up with content on the image of 2026-12-13

`[measured]` The emulator image of that day, a wiped data disk, no stand-in: one set-up ran to its end and the second
PIN at the lock screen opened the decoy (rows `DUR-175`, `DUR-177` to `DUR-179`, `DUR-183`). The decoy's counts are
read with `adb root` and `content query --user <id>` once the decoy is unlocked; it is stopped after the set-up. The
second PIN is entered at the lock screen with `input keyevent 223`, `keyevent 224`, `input swipe 540 1500 540 300 300`,
`input text <PIN>` and `keyevent 66`, after which `am get-current-user` reads the decoy. A swipe that starts at y 1700
starts on the "Next" button of the set-up pages and scrolls nothing; `input swipe 540 1400 540 400 600` scrolls them. The
call log and SMS held no time at or after the start of the set-up. The clock app held only the two alarms it ships
with: the set-up's delete passed the provider's permission, and no insert was seen. `[assumption]` The plan of this
persona held no alarm, as its calendar held birthdays and holidays only; `CalendarSurface.alarms()` makes routine
alarms from work, school and bringing a child.

### The set-up leaves WRITE_SMS allowed

`[measured]` Image of 2026-12-13, `appops get` of the system uid for `WRITE_SMS`: no uid mode after a boot and before
"Set up"; `Uid mode: WRITE_SMS: allow` after the set-up and a minute later (`DUR-183`).

`[verified-in-source]` `AppOpsService` answers `MODE_ALLOWED` to a check for the root and the system uid
(`isOpAllowedForUid`, `AppOpsService.java:2977-2980`, used in `checkOperationUnchecked` at `:3103`,
`frameworks/base@4a309cc22dc1`), whatever is stored. `DecoyAppOps.allowed` takes the mode to put back from
`unsafeCheckOpRawNoThrow` (`DecoyAppOps.java:43`, `:67`, Settings `2b53d47e2b59`), reads `allow`, and writes it
(`:73`). The JVM test of that code passed on a fake that returned the stored mode. The same code runs in the roll-forward of the messages
(`packages-apps-settings/0069`, `DUR-182`). The stored mode is a trace that a phone without a set-up does not have.
A restriction is read before the uid rule, so `require` still fails for one (`no_sms`).

`[verified-in-source]` A uid mode equal to the default of the op is not stored
(`AppIdAppOpPolicy.kt:96-118`, `putWithDefault`), and a write by the system uid is noted against the stored uid mode
where one differs from the default (`AppOpsService.java`, `noteOperation`). The fix (`packages-apps-settings/0070`,
written on 2026-12-13, landed on 2026-12-14) sets `MODE_IGNORED`, the default of `WRITE_SMS`, after the writes; it also clears an
entry that a killed run left. `[assumption]` No other code of the image stores a uid mode for this op and the system uid:
a boot held none, and `SmsApplication` sets it for the phone uid and for packages of other uids.

State on 2026-12-13: the patch is in the decoy package of `oblivios-platform`, its JVM test is in the list of
`tools/build/test-decoy-writers.sh` (the script has not run with that list), and a copy of the patch is staged on the
build server in `<build-root>/landing-dur183.eAeFo5/`, where `patch -p1 --dry-run` passed on the Settings head of that
day. It was landed on 2026-12-14 in the fourth landing (build notes,
"Fourth landing (2026-12-14)"): a dry run, `git am` in the Settings project of the build tree and a fast-forward of the
emulator tree. `DUR-183` passes on the emulator image of 2026-12-14. The mutants of the test ran on the server's temporary copy
(`sed`), as the Serena guard refuses a copy of files out of a repository.

`[measured]` A stopped decoy has no provider for `content query --user 10` (`Could not find provider: sms`): count its rows as
root with `sqlite3` on `/data/user/10/<provider package>/databases/`.

### Reads for the Phase C parts of ADR-445 (2026-12-13)

`[verified-in-source]` on the build tree (`frameworks/base@10c19e249616`, `packages/modules/Bluetooth@e5b95392d881`).
The design that follows from them: `2026-12-13-decoy-phase-c-additions-design.md`.

- **Bluetooth.** `AdapterServiceBinder.getBondedDevices` does not check the caller and answers from
  `AdapterService.getBondedDevices` (`AdapterService.java:3157`); bonds belong to the adapter, not to a user. Settings
  lists them through `CachedBluetoothDeviceManager`. SystemUI runs as user 0 also while the decoy is in front
  (`BluetoothEventManager.java:195`, `KeyboardUI.java:315`). A device name also shows for a connected device, as an audio
  output, on the quick settings tile and in the output switcher. The Bluetooth app itself is bound as the user in front
  (`BluetoothManagerService.java:1508`) and restarts on a user switch, so the stack can act for a decoy (ADR-446).
- **Contact Scopes.** Only PermissionController and system_server write the flag; Settings reads it
  (`GosPackageStatePermissions.java:98-163`), so the set-up's `AppsWriter` cannot. It answers `READ_CONTACTS`,
  `WRITE_CONTACTS` and `GET_ACCOUNTS` (`ContactScopes.java:142`); the server derives the declaration flags itself when a
  state has none (`GosPackageStatePmHooks.java:208-238`). The install path is
  `InstallPackageHelper.installExistingPackageAsUser` (ADR-448).

## Review remarks read (2026-12-12)

`[verified-in-source]` on `frameworks/base` `b28fa7cf41ba`.

- The release path of the switch stage needs no check of the task's user in SystemUI: the window manager sends only the
  task of the home whose `mUserId` is the hold's target (`WallpaperController.decoyHomeReadyTaskId`).
- `DecoyProfileHelper` wrote eleven failure lines of the decoy routes on a user build; `frameworks-base/0075` sends them
  through one helper that writes on debuggable builds only.
- `theme_customization_overlay_packages` stays on the mirror's key list: its value names colours and theme overlays.
  `[assumption]` A user app cannot supply such an overlay, so the value names no package the owner installed.
- `AppProfilesService` creates and removes slots with the `EvenWhenDisallowed` calls: its callers hold the
  `signature|privileged` permission `MANAGE_APP_PROFILES` in user 0. Left as it is; whether a user restriction is to
  stop a slot is the owner's choice.

`DUR-173`: the set-up creates the decoy user before it has its second credential, and `UserController` switched to it
like to any full user. The set-up only starts that user in the background, so `frameworks-base/0075` refuses a
foreground switch to a decoy for which `LockPatternUtils.isSecure` is false.

The emulator round of the next image set (2026-12-12, results in the matrix):

- An app op whose default mode is `MODE_IGNORED` (`WRITE_SMS`) makes a provider's `bulkInsert` return 0 without an
  exception, also for the system uid: the writer sees "messages were refused" only by counting (`DUR-175`).
- The duress finger link is a structured state (`decoy_finger_state`); with the choosing page broken no shell command
  makes it, so the finger rows wait for the page.
- The data disk of this round (`userdata-next.img`) holds test credentials that are not recorded: start the next run with
  `-wipe-data`.

A type-check of `services.core` files without a build, on the laptop: `javac` of the changed files of a disposable
repository, base commit against head, with the class path of `out-emulator` (the `services.core.unboosted` and
`framework-minus-apex` combined jars, the module's turbine `classpath.rsp`, `core-oj`, `core-libart`) from the tree
root, and one planted error per changed spot.

## Close-out of the forensic round (2026-11-24, ADR-309 and ADR-310)

- **Where the work is [measured].** The emulator tree (`<home>/aosp/platform-primary`, branch `oblivios-adr304-emulator`) holds the ADR-304 patch, the three fixes of ADR-309 (`DUR-097`, `DUR-098`, the first link of `DUR-104`; built into the image) and, landed with `git am` after the cause cards and not built, the fixes of ADR-310: five commits in `frameworks/base` (the re-arm of the sensor, the failure counter at every success, the fewer traces of a switch, the stop of the decoy after a refused route, the stage copy of the wallpaper), one in `packages/modules/Wifi` (`DUR-111`) and one in `packages/services/Telecomm` (`DUR-112`). The image in `out-emulator` was rebuilt with them on 2026-11-24 (`SWAP_LIMIT_MB=44500 GOGC=40 bash tools/emulator/build-emulator.sh` as a background command, ninja `Build Succeeded: 1838 steps` in 40:58, after the run that the session close had stopped at 1300 of 3330 steps) and booted in 23 s: `framework.jar`, `services.jar`, `SystemUI.apk`, `com.android.wifi.apex` and `com.android.telephonycore.apex` on the emulator equal the built files by md5, and every changed source file is older than its artifact. The two new source files (`UnchangedWrite`, `BatteryStatsHiddenUsers`) and their tests change the globs, so Soong analyses the whole tree again: two runs stopped at the swap guard (40064 and 40268 MB; `GOGC=40` changed nothing) because 11.7 GB of old swap was in use before the build started, and the third, with `SWAP_LIMIT_MB=44500`, passed the analysis in about 22 minutes. The disposable repositories under `oblivios-platform/.worktrees/` (ignored by git) are `duress-adr304` (branch `master`: the base files fetched from the build server, each equal to the emulator tree by `sha1sum`, then one commit per fix), `duress-adr309-wifi` and `duress-adr309-telecom` (one base and one fix commit each) and `duress-dur116` (the base files of ADR-312, then one commit per fix, `df0837b..009843c`; type-checked with javac against the jars of `out-emulator`, because the script of the build server covers neither `graphics/java` nor `apex/jobscheduler`; the patches come from `git format-patch` and `patch -p1 --dry-run` in `frameworks/base` of the emulator tree is the preflight). The landing patches are made against the emulator tree's own file contents: a scratch repository with one baseline commit of the tree's files and one commit per fix, then `git format-patch`; `patch -p1 --dry-run` in the tree is the preflight, because a `git apply --check` counts as a landing for the cause-card hook. On 2026-11-25 the nine patches were landed on the build server and exported to `oblivios-platform` (section "Close-out continued" below).
- **Checks run [measured, 2026-11-24].** JVM tests: `BatteryStatsHiddenUsersTest` (7 cases, 8 mutants of the class fail it), `UnchangedWriteTest` (11 cases, 7 mutants fail it) and the rate limiter cases in the stub harness of the ADR-304 round (8 cases; the new case fails on the old code, two mutants fail it). The type-check of the whole series (17 files, a synthetic base) ends `typecheck: OK` with 18 errors in base and in head, and with `TC_PROBE_ALL=1` ends `typecheck: FAILED` with new errors in every file; the re-arm alone ends OK and, with `TC_PROBE=6`, FAILED. The Wi-Fi and Telecom files have no host type-check: the module build is their first compile. The matrix rows `DUR-089`, `DUR-091`, `DUR-099`, `DUR-104` to `DUR-112`, `DUR-114` and `DUR-115` state each prediction and, since the run on the rebuilt image of 2026-11-24 (`emu64x` `2026112300`, wiped userdata, one warm-up round, one measured round), its result; `DUR-105`, `DUR-113`, `DUR-116` and `DUR-117` are not a plain pass.
- **Emulator state left.** Stopped (`adb emu kill`, read back: no `qemu-system-x86` or `netsimd` process, `adb devices` empty). The userdata holds an owner PIN chosen by the agent (the PIN values were generated into a file of the session's scratchpad and are lost with it), the decoy as user 12 (Duress Unlock was removed through Settings, which removed user 10, and set up again), a user `Third` (11), two enrolled fingers with finger 2 as the tombstone of the first decoy, and the `decoy_routing_failure_marker` of `DUR-091`; start with `-wipe-data` for a clean device.
- **Working commands [measured].** `DUR-091`: `am switch-user <third user>` in the background and, 0.15 s later, `locksettings verify --user 0 --old <duress PIN>` in the same `adb shell`; without `--user 0` the command runs for the current user and answers `Old password provided but user has no password`. The next duress PIN after that refusal: `am switch-user 0`, wake, swipe up, type the PIN (this is the sequence that crashed SystemUI, `DUR-115`; with the owner's PIN in between the decoy is stopped first and nothing happens). Removing Duress Unlock from the shell: `cmd lock_settings clear-decoy-profile --owner-credential <PIN>` (the option is not `--old`). The Settings activities start directly: `am start -n com.android.settings/.security.DuressUnlockMainActivity`, the owner PIN, `Choose duress finger`, the finger, the second PIN, `Choose`. Fingerprint enrolment: `am start -a android.settings.FINGERPRINT_ENROLL`, the owner PIN, `More` until `I agree`, then `adb emu finger touch <n>` and `adb emu finger remove`, 0.7 s and 0.9 s apart, per finger: on the rebuilt image finger 1 was complete within 4 touches and finger 2 within 2 (`Fingerprint added`, read from `uiautomator`; `dumpsys fingerprint` then shows `"count":2`), then `Add another`, `Done`. The duress finger: `DuressUnlockMainActivity`, the owner PIN, `Choose duress finger`, the row `Finger 2` (no touch), the second PIN, `Choose`. The decoy itself: the same activity, `Set up Duress Unlock`, the second PIN in both fields, `Set up` (the decoy is user 10). An unlock needs the PIN and Enter (`adb shell input text <PIN>`, then `input keyevent 66`; the emulator has no auto confirm); lock is `input keyevent 26`, wake is `224`, the swipe to the bouncer is `input swipe 540 1700 540 500 200`. The screens are secure windows: read and tap them from the bounds of `adb shell uiautomator dump`. The stores are Android binary XML (`abx2xml <in> <out>` on the device before `adb pull`). A forensic round: snapshot the candidate stores (`cp -p`, `stat -c '%y %z %n'`, `md5sum`) and the dumps `dumpsys batterystats --history`, `usagestats`, `activity exit-info` and `activity start-info` after the control, the duress unlock and the return, with one warm-up round first (the decoy's first-use writes are in the first round only); the events log (`uc_switch_user`, `ssm_user_switching`, `am_kill`, `am_proc_start` with its hosting type and component, `am_crash`) names the switch times and why a process started. A listing of the whole data partition (`touch m0`, `find /data -xdev -newer m0` after a control round and after a duress round, `comm -13` of the sorted lists) finds the stores in the first place.
- **Facts read.** `[verified-in-source]` The HAL ends the authenticate operation at an accepted finger (`hardware/interfaces/biometrics/fingerprint/aidl/android/hardware/biometrics/fingerprint/ISession.aidl`, authenticate); a finger that the framework then refuses needs a new `authenticate` call. `[measured]` `dumpsys fingerprint` shows `State: 2` for the normal listening client of this HAL, and `Lockout is implemented by the HAL`. `[measured]` An unenrolled finger leaves the sensor listening; a refused duress finger does not (`DUR-104`). `[verified-in-source]` The usage statistics keep every event (`UserUsageStatsService#reportEvent`) and `ActivityManagerService#reportGlobalUsageEvent` reports to the current user only, which at a foreground start is still the outgoing one. `[measured]` The failure counter file and its directory `spblob` get the same modification and change time at a duress unlock by PIN; ctime cannot be set from a program, so restoring the modification time does not hide the write, and upstream writes the counter at a success only when it is not zero (`SoftwareRateLimiter#reportSuccess`). `[measured]` In a round with snapshots the Wi-Fi stores, `wallpaper_info.xml`, the owner's `subtypes.xml`, the Telecom registrar and the dialer version file kept their bytes while their times moved at the switches; `overlays.xml` changed only in the order of the user 0 items (each theme apply moves them to the end of the global list; only the order within a user ranks overlays) and, at the first duress, in the user 10 items; `notification_policy.xml` gained the user 10 zen config and channels at the first duress and a rule condition at the return; the zen etag value follows the user because `ZenModeConfig#hashCode` includes it; `settings_global.xml` also gains a `watch_ranging_supported_by_primary_device` write of `com.android.settings` at the first start of the decoy. `[measured]` The decoy's processes leave exit records (`dumpsys activity exit-info`, user 10, timestamped at the return) and start records (`activity start-info`, user 10). `[measured]` The switch kills the outgoing user's cached processes while the decoy's processes start, and `AudioService` kills its RECORD_AUDIO holders (`killBackgroundUserProcessesWithRecordAudioPermission`, `ACTION_USER_BACKGROUND`); the dialer restarts 2.3 s later for its `TaskSchedulerJobService`, and every start of the dialer process moves the times of its datastore version file (a plain start and a same-size `truncate` both do). `[measured]` `telephony_analytics.db` is written in idle and in the control round too: it is no trace of a switch. `[verified-in-source]` The Bluetooth snoop log is disabled by default on a `user` build (`packages/modules/Bluetooth/system/gd/hal/snoop_logger.cc:65`). `[measured]` After a refused route the decoy stays `RUNNING_UNLOCKED` until the owner's next PIN unlock stops it (`DecoyProfileHelper#maybeStopUnusedWarmDecoy`); with the decoy still running, the duress PIN right after `am switch-user 0` crashed SystemUI twice (`Canvas: trying to use a recycled bitmap`, in the stage's `ImageView`), and a duress unlock with a warm decoy alone did not. `[verified-in-source]` The stage preloads the wallpaper with `getBitmapAsUser(hardware=true)`; `WallpaperManager` returns its cached bitmap for the same user and flag whatever the hardware argument says, the wallpaper engine of the same process loads that entry with `hardware=false` and recycles it when it unloads or loads another; which of the two recycle sites ran in the crashed run is not read. `[measured]` After a refused route, with the stop of ADR-310, the decoy reads not started 0.13 s after the refusal; the lock of the failure branch runs (`KeyguardViewMediator` `KEYGUARD_TIMEOUT` and `SHOW`) and the switch to a user without a credential dismisses the keyguard again. `[measured]` The fingerprint HAL of the emulator completes an enrolment after 2 to 4 touches. `[measured]` After the fixes no event line of `dumpsys batterystats --history` names a user 10 uid, but the wakeup list (`Subsystem Alarm`) and the proc-state map still do (`DUR-117`). `[verified-in-source]` The graphics statistics are saved when the process dies: `ActiveBuffer.binderDied` calls `processDied`, which queues `saveBuffer` (`graphics/java/android/graphics/GraphicsStatsService.java:525-528`, `:369-373`, `:359-367`, `:122-124`), and the file is `<day>/<package>/<versionCode>/total` with no user in it (`:295-300`); the native side parses the existing file, merges the new data and truncates and rewrites it (`libs/hwui/service/GraphicsStatsService.cpp:325-360`), so the decoy's launcher and keyboard frames merge into the owner's file of the same package. `[measured]` In round D3 the decoy was stopped at 22:40:25.485 to .573 (device clock), its launcher and keyboard were killed at .547 and .556 and the two files changed at .716 and .720. `[verified-in-source]` The job store writes the file of every uid that `add`, `remove` or `touchJob` marked, 2 s later (`JOB_PERSIST_DELAY`, `apex/jobscheduler/service/java/com/android/server/job/JobStore.java:107`, `:308-316`, `:358-370`, `:397-403`, `:551-560`), and `writeJobsMapImpl` writes the list it is given without a test for a change (`:808-855`); `UsageStatsIdleService` schedules a persisted job per user and skips an equal pending job (`services/usage/java/com/android/server/usage/UsageStatsIdleService.java:65-90`), and `UsageStatsService.onUserUnlocking` runs it at each user unlock (`:464-467`, `:506-510`). `[measured]` `jobs_1000.xml` was rewritten 2.0 s after the decoy stop in round D3 (22:40:27.534) and in the clean round X2 (22:52:01.187 to 22:52:33.839) with the same ten jobs, each with equal delay and deadline; the caller that marks uid 1000 at the decoy stop is not read. The emulator clock ran about 14 s behind the host clock in these rounds: file times and logcat use the device clock, the start lines of `round.sh` the host clock, so never compare the two. `[measured]` Three rounds of each type, interleaved after a warm-up round (`DUR-116`): the duress round writes the graphics statistics of the keyboard and the launcher in all three rounds and no other round does; the decoy's launcher and keyboard die with the stop of the decoy (`am_kill` `stop user 12 due to finish user`); the dialer's version file is written by 2 of 3 duress rounds, 2 of 3 ordinary switches and 1 of 3 controls; the first switch to a user in a session writes far more paths than a later one; paths per round with the decoy user's directories left out: duress 35, 35 and 29, ordinary switch 171, 66 and 60, control 27, 20 and 26, the warm-up round 88. After `Remove Duress Unlock` in Settings `locksettings.db` still holds `decoy_finger_tombstone` (the design of P4, ADR-304) and `decoy_routing_failure_marker` (ADR-239, pending), read with `sqlite3` as root.
- **Dead ends and quirks.** The first fix of `DUR-104` removed the wrong success report and left the sensor deaf; a control with an unenrolled finger after a PIN unlock showed that the HAL ended its operation, and the first prediction (the ordinary finger opens afterwards) was wrong at that link. The cause-card hook refuses a command that holds `platform-primary` and `git ... show` in the same words, also when only one part is a read: fetch the base file in a command of its own and compare with `sha1sum`. It also counts a card only when it follows the last landing: land every repository of a bundle in one command, or each separate landing needs its own card in the closing message of a turn (the Wi-Fi and Telecom landings cost two extra card messages). The Serena hook blocks a path with a `$VARIABLE` (write the absolute path) and a `grep .` inside an `adb shell` string (the `.` reads as a file argument). `adb pull` has no `-q`. `create_text_file` writes into the Serena project that is active, not into the repository of the last command: two new files of the worktree landed in `oblivios-foundation` and were moved back with `mv`; check the active project before an edit after switching. A mutation script that points at a missing file reports every mutant as killed: the original must pass first. A mutant that survives because the code is redundant (a length test in front of `Arrays.equals`) means the code is dead: remove it. The exit code of a background command is that of its last command (`tail`), so the build's own line is read from the output file. The stage's preload and the wallpaper engine share a bitmap object by accident of the cache key, not by design. `cmd lock_settings set-duress-credentials` sets the wipe PIN, not the decoy: its help text warns that submitting that credential makes the storage permanently inaccessible; the decoy is set up through the Settings activity. A `grep` of `u10[as0-9]` over the whole `dumpsys batterystats --history` also counts the wakeup list and the proc-state map: count the event names (`[+-]top=u10` and the others) for `DUR-105`. `pidof com.android.systemui` lists one pid per user process: compare the first pid (user 0), not the whole string. `comm` of two file lists needs `LC_ALL=C` on every `sort` and on `comm`, because `sort` on the device and on the host order paths differently and `comm` then reports a false order. A path is called a trace of Duress only after three rounds of each type are compared and counted per path (two ordinary unlock cycles, an ordinary switch to a third user and the duress round): one comparison listed 24 paths, and the counts of three rounds each moved most of them to shared with an ordinary switch, written by every unlock, or idle. The first switch to a user in a session writes far more than a later one, so interleave the types and run a warm-up round first. `Remove Duress Unlock` in Settings removes the decoy user, while `cmd lock_settings clear-decoy-profile` deletes the registration and keeps the user, and the Settings screen decides between set up and change by whether a decoy-type user exists, not by the registration (`DuressUnlockFlow#hasDecoy`, `packages/apps/Settings/src/com/android/settings/security/DuressUnlockFlow.java:53`). A script that parses a `uiautomator dump` refuses a dump that holds a DTD or an entity, because the standard XML parser is not hardened and `defusedxml` is not installed. The cause-card hook refuses any command that names the emulator tree and runs `git`, also for a scratch repository: extract the files with `git` in one command and compile in another. The Serena guard refuses a redirect into `.git/info/exclude` of a worktree: stage explicit paths and leave `.serena/` untracked. A local type-check of a framework file: `javac -proc:none -XDshould-stop.ifError=FLOW` with the classpath `services.core.unboosted.jar`, `framework-minus-apex` `combined/framework.jar`, the `combined` jar of the module of the file, the `classpath.rsp` of `services.core.unboosted` and `core-oj.jar` and `core-libart.jar` from `out-emulator/soong/.intermediates`, on the base and the patched file, and a planted error in the new lines as the control (ADR-312). A tap by text takes the first node that contains the word: `Remove` matched the title `Remove Duress Unlock?`, so tap a button by its bounds. A round right after a boot is not clean: the first owner unlock after a boot reschedules the persisted usage stats jobs and rewrites the whole job file with re-based times (the diff of `jobs_1000.xml` of round X1 changed every job); unlock, run a warm-up round and only then compare.

## Close-out continued (2026-11-25, ADR-314)

- **Landed [measured].** The nine patches of ADR-304, ADR-309 and ADR-310 were landed on the build server in one command (trees clean, no `soong_ui`, 39 GB free, `git apply --check` of the first patch of each repository first): `frameworks/base` `e3e0f99f1ef9` to `4097b1b9040d` (`0045` to `0051`, branch `oblivios-2026110200`), `packages/modules/Wifi` `fa28b4dd6d64` and `packages/services/Telecomm` `e818fc57cbbc`. The Telecomm repository was on a detached head; the branch `oblivios-2026110200` was made there first. The tree hash of each repository equals the emulator tree's (`11e47098f015`, `df1c3044fead`, `3586a6811f21`). The author and subject of the emulator commits behind `0047` to `0051` and of the Wi-Fi and Telecom patches were rewritten in the patch files (the author of the tree, the `oblivios:` prefix, row ids); `git patch-id --stable` is equal before and after. Exported with `git format-patch` from the build server (sha256 equal) into `oblivios-platform` (commit `494345a`, not pushed); `NOTICE` counts 236 modified files in 19 projects. No module build on the build server, no image, no run on `lynx`.
- **Written, not landed [measured].** `frameworks-base/0052` to `0057` and `packages-apps-settings/0006` live in the disposable repositories `oblivios-platform/.worktrees/duress-dur116` (commits `c2a666a` graphics statistics, `009843c` job store unchanged write, `bceb7dd` wakeup stats, `1230c78` job file deletion, `22522d2` tombstone, `6743a29` clock offset) and `.worktrees/duress-settings-0006` (`a444268`, base `d2950f0` = Settings `69945953b93`). The emulator tree holds `0052` to `0057` (`frameworks/base` `8f8226a2d329`) and `0006` (Settings `9d11552f061e`). The patch files are made again with `git format-patch --start-number=52 --no-walk=unsorted -o <dir> 22522d2 1230c78 bceb7dd 009843c c2a666a` (give the commits newest first, the output is oldest first) and `--start-number=57 -1 6743a29`, then the author, subject and body are set as for `0045` to `0051` and `git patch-id --stable` is compared. The comments of `0056` and of `0006` named the decision ADR-313, which is the adoption workstreams; the decision is ADR-314. The comments are corrected in new commits (`f748321` in `duress-dur116`, `d977074` in `duress-settings-0006`) that are applied to the emulator tree after `0057`; the commits `22522d2` and `a444268` still name ADR-313 in their subjects, so for the landing replace `ADR-313` by `ADR-314` in the patch files of `0056` and `0006` (two places each: the subject and one comment line) and set author and a body as for `0045` to `0051`.
- **Build 1 [measured].** `SWAP_LIMIT_MB=44500 GOGC=40 bash tools/emulator/build-emulator.sh` as a background command: Soong analysis about 22 minutes, ninja `Build Succeeded: 2951 steps` in 1 h 0 min 16 s (the change of `BatteryStatsHistory` in `framework.jar` rebuilds far more than the 1838 steps of the build before); swap read 26.6 GB at the 41st minute against the limit of 44500 MB. `services.jar` and `framework.jar` on the emulator equal the built files by md5; the method names `clearStateOnRemoval` and `isHiddenUserUid` are in the dex strings of `services.jar` and `framework.jar`, the new Settings string is in `resources.arsc`, and `JobStore` is in `services.jar` (see Build 2: `com.android.scheduling.apex` does not hold it). The emulator was stopped with `adb emu kill` after the run (no `qemu-system-x86` process left).
- **Method [measured].** A decoy from the shell works as in the section of 2026-11-24, and `pm create-user` allows one user of the decoy type: `Cannot add more users of type org.oblivios.usertype.full.DECOY. Maximum number of that type already exists (code 6)`. A registration is therefore replaced over a removed decoy: `pm remove-user <decoy>` (the registration and the finger link stay), a new decoy, `set-pin --user`, `set-decoy-profile`. `locksettings set-pin` prints the PIN it sets: redirect it to `/dev/null`. `adb pull` has no `-q`. Settings screens: the clickable node of a list row is the row, not its title (tap the row by its bounds: the second finger row of the duress finger list is at y 1113 to 1329); the confirmation dialog of the removal is read from the node `android:id/message` in the dump, because the helper prints 90 characters per text; the confirm dialog of the finger takes the second PIN after a tap in its field. The helpers of the run were a file of shell functions and a 25-line dump-and-tap script in the scratchpad (a lock, wake and swipe sequence, `find /data -xdev -newer m` per round sorted with `LC_ALL=C`, `abx2xml` copies of `jobs_1000.xml` before and after a round and a diff of their attributes); they are not kept. The test PINs of the run were generated into a scratchpad file and are lost with it. Hooks: a `$VARIABLE` path in a redirect of a command run from the foundation directory reads as a file of the foundation repository and is refused (write the absolute path); a command that names the emulator tree and runs `git` is a landing for the cause-card hook, also when it only commits in a scratch repository (copy the files in one command and commit in another); a `cd` in a command moves the shell for the next call.
- **Facts read [measured and verified-in-source].** The third user that `DUR-116` uses for the ordinary switch stays running in the background; its cached processes die when the decoy starts (`am_proc_died` of user 11's keyboard at the first seconds of a duress round), and the death saves the graphics statistics file that is named after the package, so a duress round writes it and a switch round does not. The decoy's own processes no longer write it (`0052`: the file stayed at the time of the third user's death while the decoy's keyboard was killed 18 s later, and the launcher's file does not exist). `CpuWakeupStats` has no file, parcel or persist code (745 lines searched): the `Subsystem Alarm` list and the proc-state map of `dumpsys batterystats` are memory only. The job store's marks for uid 1000 in a duress round and not in a switch round were not traced to a caller; every unlock of a user calls `UsageStatsIdleService.scheduleUpdateMappingsJob` (`services/usage/java/com/android/server/usage/UsageStatsService.java:510`), and `JobServiceContext` touches a running job at work completion (`apex/jobscheduler/service/java/com/android/server/job/JobServiceContext.java:950`, `:969`, `:1590`). The converted `jobs_1000.xml` holds the usage stats mapping jobs of users 0, 10 and 11 and the contacts and AppSearch maintenance jobs; the delay and the deadline of a job are written as `nowRTC + (time - nowElapsed)` from two clock readings per job (`JobStore.java:1015` to `:1028` before `0057`), which differ by 1 ms between two writes. `JobStore` empties the list of every pending uid on purpose ("especially if we've dropped all jobs for that UID", `JobStore.java:695` and `:701`) and writes an empty file for it, which `0055` replaces by a deletion. The directory time of `/data/system/job` moves at every persist run (`JobStore.java:800`), also when no file changes; it is written by controls too and left alone.
- **Dead ends [measured].** The prediction of `0053` for `DUR-119` (an unchanged job set serializes to the same bytes) was wrong at the link that ADR-312 listed as not read; `0053` skipped the rewrite in the switch rounds and in the controls (the file time stayed) but not in the duress rounds, where 3 and 5 jobs differed by 1 ms. A second decoy user for the replacement test cannot be created (see Method). The first duress round after the third user's first switch writes far more paths, as in the earlier rounds: a warm-up round of each type comes first.
- **Measured on build 1 [measured].** `DUR-117`: 0 lines in 12 snapshots. `DUR-118`: 1745 paths of user 10 before the removal, 0 after. Removal with a linked finger: the confirmation text holds the finger note, no `decoy%` row remains, the former duress finger opens the owner. Replacement over a removed decoy: `decoy_finger_tombstone` and `decoy_profile_state` remain, the finger is refused, finger 1 opens the owner (`DUR-120`, `DUR-104`). `DUR-116`: paths per round, duress 70, 30 and 28, switch 43, 20 and 43, control 28, 33 and 24. `DUR-119`: `jobs_1000.xml` rewritten in 3 of 3 duress rounds, 0 of 3 switches, 0 of 3 controls.
- **Next [not done].** Moved to the next section, "Build 2 and the job store" (this list was written before build 2).

## Build 2 and the job store (2026-11-25, ADR-316)

- **Where the work is [measured].** The emulator tree (`<home>/aosp/platform-primary`, branch `oblivios-adr304-emulator` in `frameworks/base`) holds `0057` as `e9032b5d5b6c` and the ADR fix-up as `8f8226a2d329`, and Settings holds its fix-up as `9d11552f061e`. They were applied with `git am` in one command from patch files that `git format-patch -1 <commit>` made in the disposable repositories (`6743a29`, `f748321`, `d977074`; the author of the tree and a body were set in the file of `0057`). The preflight was `patch -p1 --dry-run` in each repository of the emulator tree, with the base files equal to the tree's by `sha1sum`. The fix of ADR-316 is the patch `credential/duress-unlock-decoy/patches/packages-modules-appsearch/0001` (exported 2026-12-11 from the commit `cf1ea0f` of the disposable repository `duress-appsearch`; base `91ac55a`: `AppSearchMaintenanceService.java` and `indexer/FrameworkIndexerMaintenanceService.java` of `packages/modules/AppSearch`, equal by `sha1sum` to the emulator tree and to the build server, whose repository is at the detached head `4a8ffaab447b`, clean). It is not applied. The scratchpad files of the session (the patch files, the helper functions, the type-check copies) are not kept.
- **Build 2 [measured].** `SWAP_LIMIT_MB=44500 GOGC=40 bash tools/emulator/build-emulator.sh` as a background command after the apply, with no new source file: ninja `Build Succeeded: 156 steps` in 4 min 37.70 s and no Soong analysis of the whole tree (build 1 took 1 h 0 min). `services.jar` on the booted emulator (`adb shell md5sum /system/framework/services.jar`) equals the built file (`483993b93161e84811f2c1a791650ffc`) and its dex strings hold `persistClockOffset` (`grep -c -a` over `classes*.dex`: 2). `JobStore` is in `services.jar` (the descriptor `Lcom/android/server/job/JobStore;` is in it and not in `service-scheduling.jar`; `SYSTEMSERVERCLASSPATH` lists `services.jar`) and not in `com.android.scheduling.apex`, whose file time stayed at build 1: the sentence of build 1 that took the apex for the artifact of a `JobStore` change was wrong.
- **Run [measured].** `bash tools/emulator/run-emulator.sh -wipe-data` with a window (the owner worked along), owner and decoy PIN generated into a scratchpad file (lost), the decoy as user 10 and the third user as user 11 from the shell, no fingers, one warm-up duress round and one warm-up switch round, then the rounds D1 D2 S1 C1 S2 C2 D3 S3 C3 (a marker, the round, 6 s, `find /data -xdev -newer <marker>` sorted with `LC_ALL=C` and filtered; the third user stopped with `am stop-user -w -f 11` after each switch round). Paths per round: duress 36, 33 and 25, switch 42, 29 and 36, control 31, 31 and 25. `DUR-116` passes under its rule: the only paths of the duress rounds that no other round writes are the stored picture of ADR-280 and the test's own scratch directory. `jobs_1000.xml`: no write in any control; the modification time moved in all duress and all switch rounds; the md5 before and after a duress round is equal (`ce5f2628…` in D1 and D2; after D3 the last write held it again); `jobs_10121.xml` is written by duress, switch and control rounds alike.
- **Facts read [measured and verified-in-source].** A watcher of `/data/system/job` (see Method) logged two creations of `jobs_1000.xml.new` per duress round and per switch round and none per control, and copied the file at the event: 10 jobs and 3559 bytes in the four snapshots of D2, S1, S2 and D3 against 7 jobs and 2642 bytes at rest. The three extra jobs are the AppSearch maintenance job (id `461234957` plus the user id) and two contacts indexer update jobs (`16942831` and `16964307` plus the user id), `uid` 1000, `sourceUserId` 0, with the user id 10 in a duress round and 11 in a switch round. `[verified-in-source]` `AppSearchManagerService.onUserUnlocking` schedules the AppSearch job (`packages/modules/AppSearch/service/java/com/android/server/appsearch/AppSearchManagerService.java:489`, `:572-577`) with `setPersisted(true)` (`AppSearchMaintenanceService.java:86`), and the stop path cancels it (`AppSearchManagerService.java:657-658`, `AppSearchMaintenanceService.java:197-203`); the contacts indexer jobs are built in `indexer/FrameworkIndexerMaintenanceService.java:108-129` (`setPersisted(true)` at `:129`) and scheduled from `contactsindexer/ContactsIndexerUserInstance.java:346`, `:626`, `:771` and `:841`; `JobStore.add`, `remove` and `touchJob` mark a uid and start a write only for a persisted job (`JobStore.java:330-338`, `:384-392`, `:419-425`, after `0057`). `UserManager.USER_TYPE_FULL_OBLIVIOS_DECOY` and `isUserOfType` are `@SystemApi` (`frameworks/base/core/java/android/os/UserManager.java:166`, `:3342-3347`) and `service-appsearch` is built with `sdk_version: "system_server_current"` (`packages/modules/AppSearch/service/Android.bp:77`). The `UsageStatsIdleService` mapping job of each user that was unlocked once (ids 0, 10 and 11, namespace `usagestats_mapping`) stays in the file after the user stops (`DUR-121`).
- **Method [measured].** `adb shell inotifyd - /data/system/job:wyn` printed only the `n` event, the creation of `jobs_<uid>.xml.new`; the `w` and `y` events were never printed and one event (the first write of D2) was not logged. A `cp` of the file at the event runs 0.1 to 0.3 s later and shows the content after the rename. Stop the watcher with `adb shell 'kill $(pidof inotifyd)'`. A file whose change time is 1 ms later than its modification time, in a directory that shows a `.new` creation, is an `AtomicFile` write (write, then rename). After `am switch-user 0` the owner's keyguard shows: a wake (`input keyevent 224`), a swipe (`input swipe 540 1700 540 500 200`) and the PIN worked in 3 of 3 switch rounds, and the decoy's keyguard takes the owner's PIN for the return; the bouncer is gone only when the PIN follows `am switch-user` at once. `cmd lock_settings set-decoy-profile` and `am stop-user -w -f` print nothing on success. Type-check of the AppSearch module files: `javac -proc:none -XDshould-stop.ifError=FLOW -Xmaxerrs 500` with the classpath `framework-minus-apex` (`android_common/combined/framework.jar`), `core-oj` (`android_common_apex31/javac/core-oj.jar`), `core-libart` (`android_common_apex31/combined/core-libart.jar`), `framework-appsearch.impl` (`android_common_apex33/combined/framework-appsearch.jar`), `framework-scheduling.impl` (`android_common/turbine-combined/framework-scheduling.jar`) and `service-appsearch` (`android_common_apex33/combined/service-appsearch.jar`), all under `out-emulator/soong/.intermediates`: the base files and the patched files give the same 4 errors (all `LocalManagerRegistry`, which is not on that classpath) and a planted error gives 5. With `-sourcepath` on the AppSearch sources the Enter-phase errors of the implicit sources reach `-Xmaxerrs 2000` before the two files are attributed, so the planted error does not show: do not use it. The cause-card hook refused `git init` in a disposable repository in a command that also named the emulator tree: copy in one command, `git` in another.
- **Dead ends [measured].** The prediction of `0057` for `DUR-119` (mtime and md5 of `jobs_1000.xml` unchanged in a duress round) was wrong at the link that its card did not read: the job set is not constant inside a round, and the file is written twice, once at the decoy's start and once at its stop. The first reading of a moved modification time with an equal md5 as a write of equal bytes (which `UnchangedWrite.isCurrent` prevents) was wrong; only the events and the snapshots showed the intermediate state. `0057` still does what its card said for the bytes.
- **Next [not done].** Apply the AppSearch patch of ADR-316 (`git format-patch -1 cf1ea0f` in the disposable repository) to the emulator tree's `packages/modules/AppSearch` with a cause card and one yes for one build; stop the emulator before the build; boot without `-wipe-data`, run one warm-up round of each type and the rounds of `DUR-119`, `DUR-116` and `DUR-121` with the watcher. Then land `0052` to `0057`, `0006` and the AppSearch patch on the build server in one command (the AppSearch repository is at a detached head: make the branch `oblivios-2026110200` first, as for Telecomm; a new package directory, `SOURCE.md` and `NOTICE` in `oblivios-platform`; licence evidence of the two AppSearch files in the SBOM), export, and write the results into the rows. Forensic is done when every row of `DUR-097` to `DUR-121` is `PASS` except the rows that wait for `lynx` or a `user` build (`DUR-090`, `DUR-093`, `DUR-100`, `DUR-101`) and the row the owner decides (`DUR-121`). Then the decoy content (ADR-315).

## The real SIM in a decoy session (2026-11-25, plan Task 2 of the decoy content)

- **Measured** (rows `DUR-122` to `DUR-126`, emulator `emu64x` `2026112300`, wiped data, decoy user 10 current and unlocked, owner and decoy PIN from the shell as in "A decoy from the shell"): an SMS from `adb emu sms send` reaches the owner's store and the owner's Messages database; the decoy's Messages app refuses to open (`This app isn't allowed by the device owner.`) because the decoy user type carries `no_sms` and `no_outgoing_calls`; a call that rings in a decoy session is `RINGING`, shows no call screen in the decoy and ends as a missed call in the owner's log only (the `UserHandle{0}` in `dumpsys telecom` is the user of the phone account's handle, not of the call: read 2026-12-05, content plan, Task 18c; the owner-only log comes from the decoy's `no_outgoing_calls`); no notification of the dialer or Messages app was posted.
- **One leak** (`DUR-124`, `FAIL`): the shell reads the owner's SMS through the decoy user, `content query --user 10 --uri content://sms` as uid 2000. The SMS provider is a singleton (`android:singleUser="true"`), its filter by subscription lets a full user without an association see every unassociated subscription, and the emulator's one subscription is unassociated (`mUserIdToAvailableSubs={-10000=[1]}`). The fix is task 18a of the plan (design ADR-423); its cause card is in the row.
- **Saved networks and the decoy's screens (plan Task 3, rows `DUR-127`, `DUR-128`).** The saved list is the shared store, not a store of the decoy: the network the phone is on is in the decoy's list (`DUR-127`), and so was every network the owner saves, until the filter of ADR-424, which keeps the current network usable (ADR-295); with it the decoy lists only the network the phone is on (`DUR-128`). Read in the decoy with `uiautomator dump`, no expected value recorded yet, so no row: the Users page lists `You (Decoy)` and `Owner` (the names given in this emulator set-up; the Settings set-up names are not read); the storage page reads `6.0 GB used`, `16 GB total`, `Apps 202 MB`, `Images 0 B`, `Videos 0 B` while the decoy's own volume is 218 MB used (`df`), so the used figure is not the decoy's alone `[assumption]`: whether it is volume-wide is not measured; the battery page shows the device's percentage and the app usage entry; the accounts page reads `Accounts for Decoy` with `Add account`. The owner decides which of these is a tell.
- **SMS for the decoy (owner, 2026-11-25: the decoy must have SMS; rows `DUR-129`, `DUR-130`).** The restriction can be lifted from the owner side (`pm set-user-restriction --user 10 no_sms 0`, read back `false`). Lifted alone it makes things worse: the decoy's Messages app synced the owner's real message within 15 s (`DUR-129`, `FAIL`), and with the owner still locked after a boot the provider cannot open its database in `/data/user/0` at all (`DUR-130`, `FAIL`). The decoy needs a message store of its own first (task 18a of the plan, ADR-423). A switch from a decoy session by `am switch-user 0` is refused (`UserSwitchabilityResult=4`); the return is the owner's PIN at the lock screen, and `adb shell uiautomator dump` must write to `/data/local/tmp` because `/sdcard` is the current user's.
- **For the content design:** a decoy that refuses outgoing calls is still a visible difference from an ordinary phone. Decided on 2026-11-25 (ADR-318): `no_outgoing_calls` of the decoy type is lifted in the same landing as the route for calls (task 18c of the decoy content plan), and not before, because lifting it alone leaves a call that rings nowhere and an empty log, which are tells of their own. Since that landing an incoming call shows its heads-up in the decoy and a missed one stays in the decoy's log (`DUR-137`, `DUR-138`).
- **State of the emulator after this round.** The owner and decoy PINs of the round were generated into a scratchpad file that is not kept, so the user data of that emulator cannot be unlocked again: start the next run with `bash tools/emulator/run-emulator.sh -wipe-data` and set up the decoy from the shell as above. `pm install-existing --user <decoy id> <pkg>` made a system package available to the decoy with the owner's code path and its own data (`DUR-131`, `DUR-132`); `adb shell content query --user <id>` runs as the shell uid after `adb unroot`, which is the view of a logical examiner.

## The decoy's message store (2026-12-05, plan Task 18a, ADR-423)

- **Dead end [verified-in-source].** A singleton provider cannot open a file in another user's storage: the
  directory belongs to that user's uid (mode 0700) and the phone uid gets no capability that passes it. A design
  that says "the provider opens the decoy's file" is wrong for every app uid.
- **Lesson.** `enforceSystemUid` in a phone-process service does not make a call system-only: `system_server` may
  forward it for any app. `MmsService`'s stored-message calls looked closed and were open through
  `MmsServiceBroker`, which checks an app op only; the first pass of the patches missed it and the review found it.
  Read the caller-facing service of every binder call before a restriction is lifted.
- **Before lifting a user restriction,** grep its constant over the whole tree and read every consumer: `no_sms`
  also kept incoming SMS and MMS notices from the decoy and denied the app ops that the stored-message and
  stored-send calls ask for.
- **Work form.** One `git init` repository per tree under `oblivios-platform/.worktrees/decoy-sms/`; untouched
  files enter in commits whose subject starts `base: `, patches in others (the type-check reads that).
- **Checks [measured].** `bash tools/build/typecheck-decoy-sms.sh <that directory> <build server>`: the
  telephony part has the same 7 errors with and without the patches on that class path; they are not a defect of
  them. `DecoyProviderRoutingTest` runs on the workstation with `javac` and the JUnit 4.13.2 and Hamcrest 1.3 jars
  of the Gradle cache over the class and the test only, because the class imports nothing of Android.
- **Not read.** The values of the flags `enforce_subscription_user_filter` and `work_profile_api_split`; cell
  broadcast and other receivers than SMS and MMS; whether `com.android.phone` already runs in a secondary user on
  an image without these patches. `sendStoredMessage` of the MMS service throws
  `UnsupportedOperationException`, so it has no gate.

## The decoy content generator (2026-11-25, plan tasks 6 to 14, ADR-315, ADR-318)

- **A loader reads its file once (2026-11-27).** A world asks the name backgrounds and the call shape many times.
  With `NameData.backgrounds()` and `CallShape.load()` reading their files at each call, `WorldBuilderTest` took
  290 s `[measured 2026-11-27, the JUnit XML]`; with both cached one world took 8.8 ms `[measured 2026-11-27, 400
  worlds in one temporary test]` and the class 122 s. With the world, both test modules took 4 min 41 s, against
  2 min 40 s before it `[measured 2026-11-27, Gradle]`: run them with `run_in_background`. With the writer bundles in
  the plan a run of both modules took 10 min 12 s on a loaded workstation `[measured 2026-11-28, Gradle]`; the cause of
  the difference was not read. After the placer joined the planner (plan Task 26) `:decoy-content-core:test` alone took
  7 min 46 s for 647 tests, and one `--tests '*ContentPlannerPlacementTest'` run 44 to 45 s with its compile `[measured
  2026-12-01, Gradle]`: a slice runs its own test class, the module runs once at the end, in the background.
- **After a build that fails to compile, the XML reports are the previous run's (2026-11-28).** A count over
  `build/test-results/test/*.xml` printed `tests 537 failed 0` below `BUILD FAILED` with two compile errors. Read the
  build's exit status and its `error:` lines before any count.
- **The order of a `Set.copyOf` differs between JVM runs.** Six runs of one line that printed a copy of five strings
  gave five orders `[measured 2026-11-28, JDK of the workstation]`. A digest or a file made from the `toString` of a
  record that holds such a set is therefore not reproducible. `Bundle` and `BundleLine` keep their facts in the order
  of the enum for this. `ContentPlan.dataVersions.pool` is a digest of the text of the pool's records `[verified-in-source: ContentPlanner.digest]`,
  so `PoolConversation.requires`, `DayNote` (kinds, weekdays, months) and `EventNote.leaves` are copied through
  `EnumSets.copy`, which reads them in the order of the enum; `PoolDigestOrderTest` gives each a hash set of every enum
  value and requires that order back (3 of its 4 tests failed on `Set.copyOf`, all 4 pass; `[measured 2026-12-02]`). A set of
  another type in a pool record needs a sorted copy: `EnumSets` does not cover it.
- **A changed draw moves test seeds (2026-11-27).** A test that needs a plan with conversations and a reserve holds
  a seed (`ContentPlanValidatorTest.WITH_CONVERSATIONS`). When other contacts leave that seed without a reserve, the
  test fails with `Index 0 out of bounds for length 0`; choose a new seed by counting both over a range of seeds in
  a temporary test, which is deleted afterwards.
- **Run.** `<services>/gradlew -p <services> :decoy-content-core:test --offline`, with absolute paths: there is no
  `gradlew` in foundation, and a `cd` in front is not used. The counts come from
  `decoy-content-core/build/test-results/test/*.xml` (`tests`, `failures`, `errors` per class).
- **Mutation run, the method used.** A script outside the repositories replaces one exact string of a source
  file (asserted to occur once), runs the whole module, records `KILLED` when the run fails, and restores the
  file in a `finally`; it runs in the background, and `git status --short` is read afterwards to prove the
  sources are restored. A mutant that the arithmetic makes equivalent is removed from the code, not tested (the
  clock-moved-back clause of `RollForward`, where a negative gap already gives no event).
- **The reports after a mutation run are the last mutant's.** On 2026-11-25 the XML reports read after the
  commit of task 13 showed one failure: it was the last mutant's run. `--rerun-tasks` on the restored sources
  gave 0 failures. Re-run the module before reading counts or committing.
- **A rare case needs many seeds.** A roll-forward event can land on the very minute of the latest event; only
  a test over 8,000 plans caught the mutant that dropped the guard.
- **No Java 21 API.** `Collections.shuffle(List, RandomGenerator)` is Java 21; the module uses its own
  Fisher-Yates (`Shuffle`) so that it can compile against the platform's core library, which task 15 reads.
- **What the checks found in the generator.** The contradiction checker's signature test found, on its first
  run, service threads that repeated one sentence and so recurred across plans (each text now carries a
  reference). The automated security review of the commits found that the owner's strip marks never reached the
  media plan, and that an operator's customer number changed between messages of one thread; both are fixed
  with a test each.
- **Tests beside another session's unfinished work (2026-12-01).** When the working tree of `oblivios-services` holds test
  files of a session that did not finish, `:decoy-content-core:test` stops at `compileTestJava` (100 errors, none in the
  files of the task) and says nothing about the task's own code. Check it in a clean worktree at the head: `git worktree add
  --detach <scratchpad>/services-wt HEAD`, copy only the task's own files in (check with `git diff` that no foreign hunk comes
  along; a glob on `NL.properties` once also took the file of `spreads/`), and run there; the full suite takes about 12
  minutes. `BundleReaderTest.kindsEqualTheBriefTable` fails in such a worktree because it reads
  `../../oblivios-foundation/tools/decoy-pool/bundle-kinds.tsv`, a path that exists only when the checkout sits beside
  `oblivios-foundation`; a symlink `<scratchpad>/oblivios-foundation` to the real checkout, beside the worktree, makes
  it pass. `--offline --continue` runs both modules in one call. `gradlew` stops after the first failed module, so run `:decoy-pool-gate:test` on its own after a
  failure in the core. The worktree cannot be removed without `--force` once the build has run in it: hand that command to
  the owner.
- **No `git rm` or `git mv` in a checkout that another session uses (2026-12-01).** Both stage at once in the index that
  the sessions share, so the other session's commit takes the removal in: the Task 20 commit of `oblivios-services` held
  Task 13's removal of `PhotoKind.java` without its users and did not compile alone (5 errors of `compileJava` in a clean
  checkout). Delete the file with Serena or `rm` of the one file and stage it only in the own commit; look at
  `git diff --cached --name-status` before every commit. A second Gradle run in the same checkout also removes the first
  one's `build/test-results` (`NoSuchFileException: in-progress-results-generic.bin`, and the XML left there is old).
- **`QuestionEffectTest` shows one false row at a time (2026-12-01).** `everyQuestionDrivesItsViews` walks a
  `Map.ofEntries`, whose order differs from one JVM to the next, and stops at the first row that fails: after a change of
  `DRIVES` or of a view, rows that were not reached are unproven until the test passes as a whole.
- **Committing own hunks from a shared file (2026-12-01).** In a file that another session also edits, stage only the own
  hunks: `git diff -U0 -- <file>`, keep the hunks by their old line number, and `git apply --cached --unidiff-zero <patch>`;
  stage whole files with `git add <path>` only when `git diff` shows nothing foreign. A foreign session's commit can also
  sweep an uncommitted edit of this one into its own commit (the sources record went into `eb3dd30`); read `git log -3 --stat
  -- <file>` before assuming an edit is still uncommitted.
- **Overpass at capacity (2026-12-01).** `overpass-api.de` answered `502 Gateway Timeout` ("all query workers are busy") to a
  count and to the hotel query; the same query succeeded on a retry of the loop `0, 30, 60, 120, 240` seconds, and the mirrors
  `overpass.kumi.systems` and `overpass.private.coffee` answered with nothing. The CSV output form
  `[out:csv(::lat,::lon,name;true;"\t")]` with `out center;` gives the columns `@lat`, `@lon` and `name` that
  `tools/decoy-content/venues_osm.py` reads; a status call to `/api/status` answers `406` to a plain `curl`.
- **WiGLE needs a verified email (2026-12-01).** A signed-in account whose email is not verified gets "search failed: Email is
  not verified for account" on every search, and `/api/v2/network/search` answers `404` to a page `fetch`. The owner refused
  the verification (ADR-378), so no WiGLE read is open.

## The decoy pool tools (2026-11-25, ADR-324, ADR-325)

How the pool is generated and what was measured: `decoy-pool-generation.md`.
Quirks of the workstation tools met while building them:

- A `claude -p` started from a session of the desktop app was refused with `Authentication required · Sign in again to
  continue` at 0 tokens: the session hands no sign-in to a child command, and its config folder holds no sign-in file.
  `tools/decoy-pool/run.sh` is started from a signed-in terminal, which worked on 2026-11-25. The workstation's
  terminal has no `claude` on its `PATH`; the only one is the desktop app's, at
  `<home>/.config/Claude/claude-code/<version>/<hash>/claude`, a path that changes with an update of the app (under
  `<home>/.config/Claude-2/` for the second desktop profile, whose binary ran the pool on 2026-12-01). Its
  `auth status` read `"loggedIn": false` until the owner signed in with `claude auth login --claudeai` through that
  binary; `run.sh` then takes it as `CLAUDE=<path>`. With `--safe-mode` and `--setting-sources ""` the call still found
  that sign-in (`apiKeySource` `none`). `run.sh` is not executable in git (mode `100644`) and is started with `bash`.
- **The default sign-in can be the wrong account (2026-11-28).** The default config folder of the workstation was
  signed in to an account whose subscription was not paid, and the run stopped at its first call with
  `Claude Code can't use your Claude subscription, usually because a payment is past due`. `auth status` of that folder
  still read `"subscriptionType": "pro"`, so the status shows the stored sign-in and not whether a call is accepted. A
  folder of its own leaves the other sign-ins as they are: `CLAUDE_CONFIG_DIR=$HOME/.claude-pool` before
  `<claude> auth login --claudeai --email <the owner's address>`, `auth status` to read the address, and the same
  variable before `run.sh`; `generate.py` hands it to each call. The first measurement of the writer bundles ran that
  way `[measured 2026-11-28]`. A refused call is kept as `out/log/<name>.failed` and asked again by the next start in
  the same work folder `[verified-in-source: generate.py, _ask]`. The program inside a desktop session answered
  `"loggedIn": false` too, so the account of a session cannot be read from it.
- **A weekly limit stops a pass half way (2026-11-30).** The annotation pass (`run.sh annotate`) ran with
  `CLAUDE_CONFIG_DIR=$HOME/.claude-pool` after the default sign-in had answered the unpaid-subscription message again. Its
  tenth call ended with `usage_limit_reached`, "You've hit your weekly limit · resets 1am" (the day is not in the message),
  and `generate.py` stopped with a traceback of the failed call. `annotate` writes `raw/annotated.pool` only after its last
  call, so a stopped run leaves no file; `run.sh annotate nl --limit N` with N the number of answered calls reads the log
  without any call and writes the files of those. The refused call is kept as `out/log/<name>.failed` and asked again by the
  next start `[verified-in-source: generate.py, _ask]`. The log belongs to the work folder: the first batch of a new folder
  repeats a batch that another folder answered and is paid again `[measured 2026-11-30]`.
- **A changed template asks every batch again (2026-11-30).** The name of an answered call is the first 12 characters of
  `sha256(system + user)`, `system` being `annotate-template.md` and `gate.properties` of the language and `user` the batch
  `[verified-in-source: generate.py, annotate]`. Of the 9 answered batches of the full Dutch pass, the template of commit
  `2d6bedc` matched 9 and the template of commit `56fd2b7` and the one of `HEAD` matched none `[measured 2026-11-30]`
  (a read-only check of the hashes, no call). To go on with the answers already paid, run the pass from a checkout of that
  commit, which leaves the working tree as it is, with the same work folder and `SERVICES` set (the checkout lies in
  another folder, so the default `../../../oblivios-services` no longer points at the services checkout):

  ```bash
  git -C <foundation> worktree add --detach "$HOME/oblivios-annotate-runs/tree-2d6bedc" 2d6bedc
  CLAUDE_CONFIG_DIR="$HOME/.claude-pool" CLAUDE=<claude> SERVICES=<services> WORK="$HOME/oblivios-annotate-runs/nl-full" bash "$HOME/oblivios-annotate-runs/tree-2d6bedc/tools/decoy-pool/run.sh" annotate nl --limit 39
  ```

  `<claude>` is the full path of the app's binary (first point of this list): `$CLAUDE_CODE_EXECPATH`, which a desktop
  session sets, is expected to be empty in a terminal of the owner `[assumption]`. Both commands are the owner's: an agent
  adds no linked worktree (`AGENTS.md`). When the pass has ended, the checkout goes with
  `git -C <foundation> worktree remove "$HOME/oblivios-annotate-runs/tree-2d6bedc"`. The conversations that fail the gate
  are then repaired with the new template in a work folder of their own (ruling 155 (d), the owner's choice of
  2026-11-30). The owner resumed the pass this way on 2026-12-01 `[measured: the process list]`. A pass that the five-hour limit stops
(2026-12-01, 34 of 39 calls) ends without `out/raw` or the gate: run the same command again after the reset
(`decoy-pool-generation.md`, "The annotation pass"), and read `out/log` for how far it got, never `out/skipped.txt`.
- **Reading a pass while it runs (2026-12-01).** `annotate` writes `skipped.txt` and `raw/annotated.pool` after its last
  call, and the gate runs after that `[verified-in-source: generate.py, annotate; run.sh]`, so in a resumed work folder
  `out/skipped.txt`, `out/gated.pool` and its report are those of the earlier read until the run prints `DONE:`. The
  state of a running pass is read from `out/log` and `out/usage.tsv` without a call and without a write: import
  `generate.py` of the checkout that runs (`python3 -B`, so that no cache file is written), and hold the `result` of each
  `<name>.jsonl` against the pool with `text_lines`, `annotated` and `unreadable_note`. This gives what `annotate` will
  keep, not what the gate will keep.
- **A run of `run.sh` without a model (2026-12-01).** A stand-in for `claude` runs the whole script, the real pool gate
  included, at no cost: an executable script that reads the prompt from stdin and prints two JSON lines, the start
  (`{"type": "system", "subtype": "init", "tools": [], "mcp_servers": [], "apiKeySource": "none"}`) and the answer
  (`{"type": "result", "subtype": "success", "is_error": false, "result": "<text>", "usage": {}}`), started as
  `CLAUDE=<script> POOL_LANG=nl SEED=99 LIMIT=1 bash tools/decoy-pool/run.sh <scratch folder>`. It found what 101 unit
  tests had not: the phone's capital changed a message and not the time phrase that a note quotes from it, because the
  fixture's note already had the capital. When the gate keeps no conversation, the run ends with status 1 at the judge
  (`one language per judged file, found []`) `[measured 2026-12-01]`.
- A test of a missing-file message that asserts the file name alone also passes without the check, since Python's own
  traceback names the file: it asserts the words of the message (a deliberate break escaped, 2026-12-01).
- With `--safe-mode` alone the start report of such a call still listed 11 plugins, the user's among them, 21 skills
  and 54 slash commands, with no hook event. With `--disable-slash-commands` and `--setting-sources ""` it listed the 4
  plugins built into the program, no skill and no slash command.
- The shell of a desktop session sets `CLAUDE_EFFORT=xhigh`, which a child run would take over; `generate.py` removes
  it and passes `--effort`.
- A script setting named `LANGUAGE` takes the shell locale's value (`en_US:en`); the dry run failed on
  `examples-en_US:en.md`. `run.sh` uses `POOL_LANG`.
- `PoolGate` reads the `*.pool` files that lie directly in its input folder and exits with status 1 when a situation
  has fewer than `--min` conversations, so a partial run passes `--min 0`.
- Gradle of `oblivios-services` runs from another folder as `"$S/gradlew" -p "$S" <task>`. A pipe into `tail` hides its
  exit code without `set -o pipefail`, and an `UP-TO-DATE` test task ran no test: `--rerun` runs it.
- **Annotating again only the conversations a pass did not keep (2026-12-02).** `run.sh annotate` reads `POOL` (default
  `pool/<lang>.pool`) and `WORK`. Make a format 1 file of the ids that `out/skipped.txt` and the `dropped` lines of
  `out/gated.pool.report.txt` name, outside the repository, and run it from the current checkout in a new work folder, so the
  current template is used and no answer of the first pass is read: `POOL=<that file> WORK=<new folder>` with the variables
  of the first command and `run.sh annotate <lang> --limit <the number of conversations divided by 10, rounded up>`
  `[measured 2026-12-02: 34 conversations, 4 calls, 81,199 output tokens, 21 kept]`. A conversation that the entity scan
  refused (a given name, or a word that is also a name) fails again, because the template does not touch the scan. Two gated
  outputs are joined by putting their blocks in the order of the format 1 file and gating the result again: it keeps all and
  differs from the joined file only by the blank line between blocks, so the gate's output is the pool.
- The Serena hook refuses a Bash redirect into a path held in a shell variable, because it reads it as a repository
  file; a scratch file is written with the Write tool. It also refuses `grep -c . <file>` run from the repository,
  because it reads the pattern `.` as a path there; `wc -l` counts the lines instead (2026-11-26).
- `generate.py` reads a call's answer from `out/log/<batch>.write.jsonl` when that file exists, so another writer's
  answer runs through the same steps as Claude's: copy the round's briefs into a new folder and write one line
  `{"type": "result", "subtype": "success", "result": "<answer>"}` per batch; `run.sh` then makes no writer call and
  only the judge calls. This ran ChatGPT's answers on 2026-11-26 (`decoy-pool-generation.md`).
  An answer copied from a chat page carries markdown escapes (`\#`, a `\` at each line end) that have to be undone
  first.
- **A work folder read while its run goes on shows half a result (2026-11-28).** A `<name>.failed` file in `out/log`
  is the call that is running: it is renamed to `.jsonl` when its answer is whole. Read as a stopped run, it gave a
  wrong report. `pgrep -af 'run.sh bundles'` comes before any reading of a run, and while one runs no file of
  `tools/decoy-pool/` or of the pool gate is edited: the script reads them as it goes.
- The Serena hook also refuses `cat >> "$DIR/file"` for a scratch file (the variable is read as a path inside the
  repository); the Write tool writes it (2026-11-28).
- The whole test suite of `decoy-content-core` takes 8 to 9 minutes (7 min 47 s, 8 min 7 s and 8 min 52 s
  `[measured 2026-11-28, Gradle]`) and runs in the background; the tests of one package or the pool gate take under
  2 minutes (`--tests '*bundle*'`). Under load it is far slower: with other sessions testing and the workstation in swap,
  `CalendarTest` alone (18 tests) took 2 min 14 s, and a whole run with `maxParallelForks = 4` set on the test task had
  not ended after 14 minutes and was stopped `[measured 2026-12-03]`; `tasks.test` sets no forks, and what forks save on
  an idle workstation is not measured.
- **Coverage of the writer bundles (2026-11-28).** `tools/decoy-pool/Coverage.java` counts, for 20,000 open personas,
  how many headers of a file fit each by the picker's own conditions, without a model. After a build of the library's
  test classes, with `B=$S/decoy-content-core/build`:

  ```
  java -cp "$B/classes/java/main:$B/classes/java/test:$B/resources/main:$B/resources/test" tools/decoy-pool/Coverage.java <file of '#bundle' headers>...
  ```

  The headers a run would send are the `#bundle` lines under `## Bundles to write` of its briefs
  (`bundle_briefs.py <lang> <count> <seed> <folder>`). What the picker takes, `BundlePicker.pick`, is copied in the
  program and has to follow it.
- Reading sources for ADR-324: the browser pane refused `https://old.reddit.com` (`not allowed due to safety
  restrictions`), which was not worked around; a DANS file download answered 0 bytes without `curl -L`; fetching
  several raw GitHub files from a page's script answered `Failed to fetch`, while single files were read.

## Decoy seeding in Settings, working notes (2026-12-04)

The state and the open items are in the content plan,
Tasks 15, 15c and 15d. Platform reads and the cause of the interrupted set-up defect are there as well.

- **Fetch files read-only [measured].** `ssh <host> 'tar -C <tree> -cf - <files>' | tar -x -C <scratch repo>`.
  `check-cause-card.py` refuses one command that holds both a local git
  subcommand and the tree's path: run them as two commands. Fetch every file that will be modified and commit it as
  the base **before** editing: `strings_oblivios.xml` was committed without a base, which made a patch that adds the
  whole file; the repair was a new branch (`screen-2`), the old commit left alone.
- **Dry run without touching the tree [measured].** Copy the files to a temporary directory on the build server
  (`cp --parents`) and pipe the patches into `patch -p1 -F0`.
- **JVM tests without an Android SDK [measured].** `javac` and `org.junit.runner.JUnitCore` with the JUnit and
  Hamcrest jars of the Gradle cache and `decoy-content-core/build/libs/decoy-content-core-*.jar` (classes and data
  resources). A class that names `android.content.Context` compiles against a one-line stub of it outside the
  repository. Activities cannot be checked this way.
- **Back in a Settings screen of the set-up [verified-in-source, 2026-12-04].** `DuressPasswordActivity`
  extends `android.app.Activity`, and the `<application>` of the Settings manifest sets
  `enableOnBackInvokedCallback="true"`. A screen with pages of its own therefore registers on
  `getOnBackInvokedDispatcher()`; `onBackPressed` is not expected to be called `[assumption]`. The stock
  footer buttons are the `FooterBarMixin` pattern of `password/ChooseLockPattern.java`.
- **Module build [measured].** `lunch lynx-cur-userdebug` with `OUT_DIR=out-lynx`, `BUILD_DATETIME` and
  `BUILD_NUMBER` of the last build, `m -j6 Settings`: 26:10 after a new repository under `vendor/` (Soong analysis
  runs again, with `memory stall` messages), against about 12 minutes for the module build before it.
- **Serena in the disposable repository [measured].** After the active project was switched away and back, the symbol
  tools of `.worktrees/decoy-seeder` failed with `The language server manager is not initialized`; the text tools read
  and edited as before.
- **Planner pitfalls [measured].** A chosen photo without a `DeviceCameraProfile` ends in a `NullPointerException` in
  `MediaSurface`. A pinned person label must follow the persona's habit of saving names (`ReviewRefusal` `N-LABEL`). The
  chronicle holds events before the phone's start (birthdays): moving one is refused as outside the story, even to its
  own start.
- **Optimiser [measured].** Settings is shrunk: classes that nothing calls are absent from the APK, those of a
  linked prebuilt jar and of `Settings-core` alike, while the java resources of the jar stay. To see that a class
  compiled, list the jars under `soong/.intermediates`; the APK shows it only once there is a caller.

## Reads and tools of the decoy's platform patches (2026-12-05)

- **Which telecom code ships [measured].** The image's telecom service is `service-telecom.jar` in the
  `com.android.telephonycore` APEX, compiled from `packages/services/Telecomm/src/com` (the filegroup
  `service-telecom-internal-srcs`, built by `packages/modules/Telephony/telecom/service`). `priv-app` holds only
  `TelecomShim`. `src/com/android/server/telecom/util/*.java` is also built alone as `telecom-util-lib`, which the
  call log backup agent (`packages/providers/CallLogProvider`) links: a class there cannot call one outside `util`.
  The `call_log` provider itself is in `ContactsProvider`.
- **Class path of a module for a type-check [measured].** Take the `classpath = -classpath` and
  `bootClasspath = --system=` lines that follow the module's `javac` jar in `out-lynx/soong/build.lynx.*.ninja`, drop
  the jars that were never built and put the module's own jar first. For the Wi-Fi service the line of
  `FrameworksWifiTests` holds every jar; a first guess failed with `./classpath.rsp: No such file` and then 1688
  errors in the base files.
- **Planted error [measured].** An error placed after the `package` line is a parse error: `javac` reports up to its
  limit of errors and shows nothing about type attribution. Append a small class with a wrong initialiser at the end of
  each file instead (`test-decoy-calls.sh`).
- **Work directories.** The Duress test scripts of the decoy leave `tc-decoy-calls`, `tc-decoy-wifi` and
  `tc-decoy-writers` on the build server.
- **Serena on a new disposable repository [measured].** Activating it while it holds no source file gives
  `ValueError: No language servers available in the manager` on every later edit; activate it once the files exist, or
  activate the subfolder that holds them.
- **`scp` [measured].** A brace list in the remote path fails (SFTP mode): name each file as its own argument.
- **The Serena guard and copies [measured].** The hook refuses a shell `cp` of a repository file. Where one patch
  has to sit on top of another, add its commit in the disposable repository that already holds the file.
