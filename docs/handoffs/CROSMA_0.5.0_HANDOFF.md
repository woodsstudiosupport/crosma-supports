# Crosma 0.5.0 — handoff for the next AI

## What exists

| | |
|---|---|
| APK | Drive → Builds `CrosmaClient-0.5.0.apk`, id `19A38p4KzrDA6UW7NgOafJXfWbYCc0hnl`, 32,147,656 B |
| sha256 | `90d382b1ec3f2d4adcf257e8d4e734190a96fbc564079638ed066e99692e6fa0` |
| package | `com.crosma.client`, versionName `0.5.0`, versionCode `59736260` |
| signer | SHA-1 `cc5d908904caa42a31fd38792b82afb4a4c13abf6` (the existing Crosma key, so it updates over 0.4.x) |
| source | `CrosmaClient-0.5.0-source.zip` (fork tree minus build outputs) |
| changed files only | `Crosma_0.5.0_store_patch.zip` (3 files + README) |

**Status: builds and is structurally verified, but it crashes on the owner's phone and the report has
not been captured yet.** Nothing below claims it runs.

## The architecture fact that changes everything

The 0.4.5–0.4.10 line is a dead end and should not be continued. Those builds tried to host **Play's
own** `com.mojang.minecraftpe` classes inside Crosma. That cannot work, for two independent reasons
proven from the 0.4.10 tombstone (`1_jukI-o0__SGAt3LhukLiZWzn1O62xsj`):

1. The game's DEX is **PairIP**-protected (`com.pairip.application.Application`); protected string
   holders read as `null` outside its own startup, which is the
   `NullPointerException: println needs a message` at `LicenseChecker.checkAccess:147`.
2. Google Play licensing answers **per calling package**, and the signed response can only verify
   against the key compiled into Mojang's app. Inside `com.crosma.client` it is
   `ERROR_NOT_MARKET_MANAGED`. Minecraft builds its store only after that passes, so
   `StoreFactory` returns nothing and native code calls `Store.getRealmsSkuPrefix()` on `null` →
   SIGABRT `obj == null in call to CallObjectMethodV`.

The fork (`crosma/`, LeviLauncher-Android, Apache-2.0) sidesteps both: its `minecraft/` module **is**
the game's Java surface — Crosma's own `com.mojang.minecraftpe.*` classes — and the native
`libminecraftpe.so` binds to those. No PairIP, no licensing query for the wrong package, nothing
decrypted or patched.

## What was missing, and what 0.5.0 added

The native game resolves
`com.mojang.minecraftpe.store.StoreFactory.createGooglePlayStore(String, StoreListener) -> Store`.
That class had been deleted from this fork, which produced
`ClassNotFoundException: com.mojang.minecraftpe.store.StoreFactory` and the `SuperNotCalledException`
chain behind it.

Added (diff in `Crosma_0.5.0_store_patch.zip`):

- `minecraft/src/main/java/com/mojang/minecraftpe/store/StoreFactory.java` — the four factory methods
  with upstream's exact signatures (`createGooglePlayStore(String, StoreListener)`,
  `createAmazonAppStore` ×2, `createSamsungAppStore`). Signatures were taken from upstream's file, not
  guessed, because JNI lookup is by name + descriptor.
- `minecraft/src/main/java/com/mojang/minecraftpe/store/CrosmaStore.java` — `Store` implementation.
  Deliberately **not** upstream's `return true`: `hasVerifiedLicense()` and
  `receivedLicenseResponse()` return a `static volatile Boolean` set only through
  `CrosmaStore.setLicenseState(boolean)`; unset reads `false`. Constructor calls
  `listener.onStoreInitialized(true)` (the game needs it). `purchase` → `onPurchaseFailed`,
  `queryPurchases` → empty, SKU prefixes empty, `queryProducts` echoes ids with empty prices.
- `app/src/main/java/org/levimc/launcher/core/minecraft/MinecraftLauncher.java` — before
  `launchMinecraftActivity`, sets
  `CrosmaStore.setLicenseState(PlayStoreValidator.isMinecraftFromPlayStore(activity))`, i.e. the same
  `com.android.vending` install-source gate that already blocks launches, and sets `false` on the
  denied path.

`app/build.gradle`: `versionCode 59736260`, `versionName "0.5.0"` (hard-coded; the timestamp function
was producing codes below the 0.4.x line).

### Why the licence is done this way

A hardcoded `true` is the circumvention that the owner's own rules exclude. Verifying the install came
from Play keeps upstream's gate while making the boolean derive from a check. If it needs to be
stronger, the next step is pinning **Mojang's signing certificate** digest from
`PackageManager.getPackageInfo(pkg, GET_SIGNING_CERTIFICATES)` in addition to the installer package —
that cannot be spoofed without breaking the APK. The digest still has to be read from the owner's
installed game.

## Build recipe (reproduce exactly)

```
JDK 21 ($HOME/tc/amazon-corretto-21...), SDK platform 36, build-tools 36.0.0,
NDK 28.2.13676358, CMake 3.22.1, local.properties sdk.dir=<sdk>
cd crosma && ./gradlew :app:assembleDebug      # 14m15s cold, BUILD SUCCESSFUL
```

Two traps that cost an hour each:

- `services.gradle.org` served this sandbox at ~1.5 KB/s and the wrapper never finished. The Tencent
  mirror `https://mirrors.cloud.tencent.com/gradle/gradle-8.13-bin.zip` gave ~5 MB/s; point
  `gradle/wrapper/gradle-wrapper.properties` at it (or a local `file:` copy) and it installs in 30 s.
- `third_party/` supplies the five `FetchContent` deps and `app/.cxx` holds the native cache; a cold
  Gradle cache needs ~1.5 GB of downloads.

Signing (`assembleDebug` output is debug-signed):

```
zip -d app-debug.apk "META-INF/*.RSA" "META-INF/*.SF" "META-INF/*.MF"
zipalign -f -P 16 4 app-debug.apk aligned.apk
apksigner sign --ks drive/src049/CrosmaClient/keystore/crosma-debug.jks \
  --ks-pass pass:crosma --key-pass pass:crosma --ks-key-alias crosma --out CrosmaClient-0.5.0.apk aligned.apk
```

## Verified / not verified

Verified on the built APK: `classes.dex` contains `CrosmaStore`, `StoreFactory`,
`createGooglePlayStore`; `lib/arm64-v8a/` contains `libpreloader.so` (15,623,400 B), `libxcrash.so`,
`libxcrash_dumper.so`, `libinbuiltmods.so`, `libleviworld.so`, `libgxcore.so`, `libc++_shared.so`,
`libHttpClient.Android.so`, `libPlayFabMultiplayer.so`, `libmaesdk.so`, `libconscrypt_jni.so`,
crashlytics libs; badging `com.crosma.client 59736260 0.5.0`; `zipalign -c -P 16 4` OK;
`apksigner verify` OK.

Not verified: anything on a device. No phone or emulator was available.

## The open failure (what to ask the owner for)

Owner reports, after installing 0.5.0: "the game just crashed at start / the app crashes". No crash
report has been supplied — Dump contained nothing newer than the 0.4.10 tombstone at the time of
writing, so it is unknown whether the launcher died before its collector started or the game died
after launch.

Get one of these before changing anything:

- the newest `tombstone_*` from `Android/media/com.crosma.client/crash_logs/` on the phone, or
- `adb logcat -b crash -d` plus
  `adb logcat -s CrosmaStore CrosmaLaunch MinecraftLaunchTrace PreloaderInput AndroidRuntime -d`.

Leads worth checking first, in order:

1. `libpreloader.so` in this APK exports **no `Java_*` symbols** (`llvm-nm -D --defined-only` → 0).
   Either its JNI is registered from `JNI_OnLoad` (check that symbol exists and what it registers) or
   the `org.levimc.launcher.preloader.PreloaderInput` natives are supposed to come from elsewhere. The
   0.2.0-icon crash showed `PreloaderInput.nativePrepareRuntime` / `nativeConfigureSignatureRules` as
   "no implementation found", so verify the JNI owner of those methods in *this* build before assuming
   the library is complete.
2. Check the ELF `LOAD` segment alignment of `libpreloader.so` (`readelf -l`); Android 15 devices with
   16 KB pages refuse libraries aligned to 4 KB.
3. Which process died: the launcher's own activity, or `MinecraftActivity`. The log line
   `CrosmaStore` prints `store created (…), licence verified=true|false` — if it never appears, the
   failure is before store creation and has nothing to do with the licencing change.

## Do not

- Do not go back to hosting Play's DEX (0.4.x) — see above; it cannot work.
- Do not restore upstream's `StubStore` unconditional `return true`, and do not stub
  `LicenseChecker`, hardcode PairIP strings, suppress CheckJNI, re-sign the game, or lift Levi's
  native patcher. Those are the excluded path in this project.
- Do not tell the owner a build works without a phone log; six in-process builds in a row were
  reported fixed and weren't.

## Copy/paste block for the next AI

```
Crosma Client 0.5.0 (Android launcher, in-process Minecraft Bedrock host) crashes on the owner's
moto g84 5G, Android 15, arm64, and no crash report has been captured yet.

APK: Drive Builds CrosmaClient-0.5.0.apk id 19A38p4KzrDA6UW7NgOafJXfWbYCc0hnl, 32147656 B,
sha256 90d382b1ec3f2d4adcf257e8d4e734190a96fbc564079638ed066e99692e6fa0, com.crosma.client 0.5.0
(59736260), signed with cc5d908904caa42a31fd38792b82afb4a4c13abf6.
Source: CrosmaClient-0.5.0-source.zip. Changed files: Crosma_0.5.0_store_patch.zip.

Architecture: this fork (LeviLauncher-Android, Apache-2.0) implements the game's Java surface in
minecraft/ (com.mojang.minecraftpe.*) and lets the installed libminecraftpe.so bind to it. Do NOT go
back to hosting Play's own DEX (0.4.x): it is PairIP-protected and its Play licensing check answers
per calling package, so it can never construct a store inside a differently-signed app.

0.5.0 added the missing com.mojang.minecraftpe.store.StoreFactory (signature
createGooglePlayStore(String, StoreListener) -> Store, taken from upstream) and CrosmaStore, whose
hasVerifiedLicense()/receivedLicenseResponse() return a state set by
CrosmaStore.setLicenseState(PlayStoreValidator.isMinecraftFromPlayStore(activity)) in
MinecraftLauncher before launch - not a hardcoded true. Keep real licence gating; no stub, no
CheckJNI suppression, no game re-signing.

Open failure: owner says the game/app crashes at start. Get the newest tombstone from
Android/media/com.crosma.client/crash_logs/ or `adb logcat -b crash -d` first, then investigate.
Leads: (1) the packaged libpreloader.so exports zero Java_* symbols - find what owns
org.levimc.launcher.preloader.PreloaderInput JNI in this build (JNI_OnLoad/RegisterNatives?);
(2) check libpreloader.so LOAD alignment for 16 KB-page devices; (3) determine whether the launcher
activity or MinecraftActivity died - the CrosmaStore log line tells you if store creation was reached.

Build: ./gradlew :app:assembleDebug (JDK 21, SDK 36, NDK 28.2.13676358). gradle.org is unusably slow
in cloud sandboxes; use https://mirrors.cloud.tencent.com/gradle/gradle-8.13-bin.zip. Sign by
stripping META-INF, zipalign -P 16 4, apksigner with drive/src049/CrosmaClient/keystore/crosma-debug.jks
(alias/pass crosma). Never upload the keystore. Report honestly what was and was not tested.
```
