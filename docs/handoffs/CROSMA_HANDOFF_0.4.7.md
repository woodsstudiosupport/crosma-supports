# Crosma Client — state at 0.4.7 (2026-11-23, for the next AI)

## What's in Drive → Builds (`1PvWaAzFqMf1ig_idyS_s1DVvBUFfg8rD`)

`CrosmaClient-0.4.7.apk` — id `1eP9vco4HGybdP_D3A-jhihAgKnSRnmuw`
46,951,356 B · sha256 `8e7083036cb54f5bf88ed27c92896831a73648002a458f1caceaa167066245a7`
package `com.crosma.client` · versionName `0.4.7` · versionCode `59736248`
signer cert SHA-1 `cc5d908904caa42a31fd38792b82afb4a4c13abf6` (same key as every 0.4x and 0.2.0 build)

Verified by downloading the Drive copy back out: size and sha256 match the build exactly, zip valid,
1,787 entries, `classes3.dex` present.

## What it does

Launch = **Play's own Minecraft, started as its own app** (`com.crosma.client.shell.ShellLaunch`).
Before starting it, Crosma copies `assets/crosma_mod/*` to `games/com.mojang/resource_packs/crosma_client/`
and adds the pack UUID `b7d1f2a4-3c5e-4d6f-8a90-112233445501` to every world's
`world_resource_packs.json`. Needs *All files access* once; Play works without it, the pack is skipped.

Nothing of Crosma's enters the game's process. No preloader, no injected lib, no signature patch,
no store stub.

## Why hosting is dead (do not re-open this)

1. `SuperNotCalledException` — wrapper returned before `super.onCreate()` because `libpreloader.so`
   was absent. That library is Levi's native patcher (`nativeConfigureSignatureRules`,
   `SetMemoryPermission`, `pl::patch::writeBytes`). Owner rules forbid shipping, restoring or
   rebuilding it.
2. With a loader present, the hosted `libminecraftpe.so` aborts:
   `ClassNotFoundException: com.mojang.minecraftpe.store.StoreFactory` — the game's own Java classes
   are not on Crosma's class loader. The upstream answers are the deleted store stub or running the
   game under another signature; both are the licence bypass this project does not do.

A `libcrosma_preloader.so` does exist in the tree (`Crosma_launch/native/loader.cpp`, ~80 lines) but
it is **not** a preloader: it inspects an ELF mod file and can `dlopen` one that exports
`crosma_mod_query_v1`, then calls its `start`/`stop` with no game hooks. Its own success string is
`"Active (Crosma lifecycle only; no game hooks)"`. Nothing on the launch path calls it.

Game library policy: always the **official** `libminecraftpe.so` from the user's Play-installed
`com.mojang.minecraftpe`, extracted at runtime (`GamePackageManager.kt` reads the game's
`sourceDir`/split APKs + `nativeLibraryDir` into `files/minecraft_libs/<profile>`). Levi ships no copy
either. A bundled copy would break on the next Play update.

## The open problem: it will not install over the phone's current build

Everything checkable offline is clean: valid v3 signature with the historical key, no stale
`META-INF/*.RSA|*.SF`, `zipalign -c -P 16 4` passes, versionCode `59736248` is higher than
0.4.6-hostfix (59736247), 0.2.0-icon (59736237) and 0.63.0 (71).

So an install failure points at the *installed* app, not this file:

- **"package conflicts with an existing package" / signatures do not match** → the installed Crosma
  was signed with a different key at some point. Uninstall, then install 0.4.7. Worlds live in
  `games/com.mojang`, not app data, so they survive; only launcher settings and the signed-in account
  are lost.
- **"newer version already installed"** → some installed build carries a version code above
  59736248 (a timestamp-derived code, e.g. a 0.2.0-icon rebuild from later in the day). Cut the next
  build with a higher `CROSMA_VERSION_CODE`.
- **Plain "App not installed"** → usually Play Protect; retry and choose "Install anyway".
- Owner also reported the phone showing a package `com.crosmaclient`. Nothing in this project or any
  APK uses that name — every build is `com.crosma.client` (verified with `aapt2 dump badging`). If
  such an app is installed, it came from somewhere else and can sit alongside 0.4.7.

Ask for the installer's exact wording before rebuilding; that decides which of the three it is.

## Rebuilding 0.4.7 from scratch (reproduced here, works)

Sources: `CrosmaClient-0.4.5-source.zip` from Builds (`14c9ftkFMbSUSN7_uuSyP4oGuo5c6AYan`) — the
`Crosma_launch/` tree plus `baseline/CrosmaClient-0.2.0-startupfix.apk`
(sha256 `ca3debe8653dd0b7abe97865cec84ad8075501231b69f3f99f654d092d7d4b89`).

Tooling: JDK 21 (`$HOME/tc/amazon-corretto-21.0.13.1.2-linux-x64`), `android-sdk/build-tools/36.0.0`,
`platforms/android-35/android.jar`, NDK `28.2.13676358`, apktool 2.11.1 jar.

The only source change made for 0.4.7, in `Crosma_launch/tools/`:

- `package_android.py`: reads `CROSMA_VERSION` (default `0.4.5`) and `CROSMA_VERSION_CODE`
  (default `59736246`) from the environment; version name, versionCode, changelog and
  `assets/crosma/build.json` all use them.
- `build_android.sh`: `OUT_APK` env var for the output name.

Then run `build_android.sh` with `BASELINE_APK`, `ANDROID_JAR`, `ANDROID_TOOLS`, `NDK`,
`APKTOOL_JAR`, `KEYSTORE` (`crosma-debug.jks`, alias `crosma`, pass `crosma`),
`KEY_PASSWORD`, `OUTPUT_DIR`, `OUT_APK`, `CROSMA_VERSION`, `CROSMA_VERSION_CODE`.

Keystore that matches the shipped builds: `drive/src049/CrosmaClient/keystore/crosma-debug.jks`
(also `drive/src/CrosmaClient/keystore/crosma-debug.jks`). There is no other key for these builds.

All five audits pass on the result (`check_android.py`, `check_new_invokes.py` 10 refs,
`check_fixed_policy.py`, `check_friendly_text.py` 311 strings, `check_launch_contracts.py`), plus
apksigner and zipalign. **No phone test was ever run** — that is the one thing still unknown.

## Getting a 46 MB APK out of a cloud sandbox into Drive

What fails: catbox truncates this file at 1,531,904 B deterministically; litterbox/temp.sh 500;
pixeldrain wants an API key; uguu and filebin reject `.apk`; tmpfiles serves HTML from `/dl/`;
x0.at stores it but bans Google's IP; `GOOGLEDRIVE_UPLOAD_FILE` needs an s3key staged in the session.

What works:

1. `curl -X PUT --upload-file file.zip https://filebin.net/<bin>/file.zip` (bin name arbitrary; the
   `.zip` extension is required, `.apk` is refused). filebin keys the object by the file's sha256.
2. `curl -sSI https://filebin.net/<bin>/file.zip` → follow the `location:` value; that signed
   `storage.filebin.net` URL is the direct link (valid 900 s).
3. `GOOGLEDRIVE_UPLOAD_FROM_URL` with that signed URL, `name` = `CrosmaClient-0.4.7.apk`,
   mime `application/vnd.android.package-archive`. Passing the filebin URL itself makes Drive store a
   5,408-byte HTML page — it does not follow the redirect.
4. Verify with `GOOGLEDRIVE_DOWNLOAD_FILE` → s3url → sha256 compare.

## Where the working tree is

- `crosma045/` — extracted 0.4.5 remake sources (`Crosma_launch/`), baseline APK, the 0.4.5 APK.
- `delivery047/` — the 0.4.7 APK plus every audit JSON.
- `Crosma_0.4.7_README.md` — the plain-worded owner-facing notes.
- `crosma/` — the older LeviLauncher-Android fork checkout (0.2.0-icon lineage); `FORK_NOTES.md` has
  a correction at the end saying the preloader drop-in was wrong.
