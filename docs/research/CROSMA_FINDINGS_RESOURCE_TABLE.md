# Crosma - the resource-table wall: full findings (for any new engineer or AI)

Written 2026-11-22 by an outside AI. Supersedes CROSMA_HANDOFF_FOR_ANOTHER_AI.md section 6 where the two disagree. Every claim below was verified against the real artifacts with the commands shown.

## The bug in one sentence

Minecraft resolves the accessibility-disclosure layout **by name**, `getIdentifier` returned **0** because the hosted activity's `AssetManager` had Crosma's APK merged in first - and both APKs use resource package id **0x7f**, so the package name `com.mojang.minecraftpe` was not addressable - therefore `LayoutInflater.inflate(0, null)` threw `Resources$NotFoundException: Resource ID #0x0`.

## Evidence chain (all reproducible)

**1 - The game's own resources DO carry names.** Not stripped, not shrunk. From the Play bundle (`com.mojang.minecraftpe_1.26.66.1.apks` -> `base.apk`, 24 MB):

```bash
unzip -o mc.apks base.apk -d b
aapt2 dump resources b/base.apk > res.txt
grep -E "layout/accessibility_disclosure_popup|style/AppTheme" res.txt
```

```
resource 0x7f0b001c layout/accessibility_disclosure_popup
resource 0x7f0e0006 style/AppTheme
resource 0x7f0e0007 style/AppTheme.SplashScreen
type layout id=0b entryCount=110          <- 110 named layouts
```

`aapt2 dump badging b/base.apk` -> `package: name='com.mojang.minecraftpe' versionCode='972606601' versionName='1.26.66.1'`. `aapt2 dump resources` reports `Package name=com.mojang.minecraftpe id=7f`.

**2 - The crash site is a name lookup whose package argument is `getPackageName()`.** From `classes3.dex`, `MainActivity.initAccessibilityDisclosurePopup`:

```bash
unzip -o -q b/base.apk classes3.dex -d b
dexdump -d b/classes3.dex > d3.txt     # ~128 MB
```

```
invoke-virtual {v7}, MainActivity;->getResources()Landroid/content/res/Resources;   -> v0
const-string v1, "layout"
invoke-virtual {v7}, MainActivity;->getPackageName()Ljava/lang/String;              -> v2
const-string v3, "accessibility_disclosure_popup"
invoke-virtual {v0, v3, v1, v2}, Resources;->getIdentifier(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;)I
invoke-static {v7}, LayoutInflater;->from(Landroid/content/Context;)Landroid/content/Context;
invoke-virtual {v1, v0, v2}, LayoutInflater;->inflate(ILandroid/view/ViewGroup;)Landroid/view/View;
```

So: `inflate(getResources().getIdentifier("accessibility_disclosure_popup", "layout", getPackageName()), null)`. **Two** preconditions must hold, and 0.41.0 broke the second:

* `getPackageName()` must answer `com.mojang.minecraftpe`;
* the table behind `getResources()` must map the package name `com.mojang.minecraftpe` to the game's `0x7f` table.

`strings classes3.dex | grep -i disclosure` shows the sibling lookups too (`accessibility_disclosure_agree_button` by type `id`, `..._body`, `..._title` by `string`), which is why no-oping the popup only moves the crash to `findViewById(0)`.

**3 - Why the name lookup returned 0.** Crosma's APK is `Package name=com.crosma.client id=7f` (`aapt2 dump resources dist/CrosmaClient-*.apk`). 0.41.0's `ResourceSwap` built one `AssetManager` with `addAssetPath(crosma.apk)` first, then game base + 5 splits, and installed it as `ContextThemeWrapper.mResources`. One `AssetManager` cannot hold two packages with id `0x7f`: the first table claims the id->name binding, so `getIdentifier(..., "com.mojang.minecraftpe")` returned 0 **on every table, including the freshly built one** - exactly the 0.41.0 report line `resources: ... AppTheme=0; splash=0` sitting next to `activity.getTheme() = {id=0x7f0e0006 com.mojang.minecraftpe:style/AppTheme, ...}`. Id lookups still worked because they fall through to whichever table owns the id; name lookups do not fall through, they need the package mapping.

## The fix (0.42.0)

`host/ResourceSwap.install()` no longer builds a table:

* take `GameRuntime.gameContext().getResources()` - the framework-built table from `createPackageContext("com.mojang.minecraftpe", INCLUDE_CODE)`, which already contains base + all splits with the correct `0x7f -> com.mojang.minecraftpe` mapping and the complete name pool;
* if the activity is not already holding that exact object, set it into `ContextThemeWrapper.mResources` and into the `InstanceContext` base (`useResources`);
* never merge Crosma's APK. Crosma's own resources are not needed inside the hosted activity; the game theme is applied by id afterwards, so the 0.37.0 AppCompat fix is untouched.

Property worth keeping: if the reflection into `mResources` ever fails, the fallback is still the game's table, because `InstanceContext` (wrap of the game package context) answers `getResources()` with `gameContext.getResources()` whenever no override is set. The fix does not depend on the reflection succeeding.

## Verification the next report must show

`resources: ...; AppTheme(game pkg)=0x7f0e0006; AppTheme(crosma pkg)=0; AppTheme(null pkg)=0x7f0e0006; ...; layout accessibility_disclosure_popup=0x7f0b001c` then `resources: verdict NAMES-OK`, then `activity: onCreate returned` (never seen yet), then the target `activity: resumed`.

If instead: `verdict CROSMA-TABLE-IN-USE` -> the replacement did not take (ordering / `Activity.getResources()` re-initialised later); `verdict NAMES-ONLY-WITH-NULL-PACKAGE` -> the asset manager has names but no package-name mapping; `verdict NAMES-ABSENT` -> still the wrong table.

## Dead ends and traps (do not redo these)

* **Do not merge Crosma's APK into the game's `AssetManager`** "so the activity keeps our theme". That is the exact cause of this bug (two `0x7f` packages). Apply the game's theme by id instead.
* **Rebuilding the table from more paths cannot fix a name lookup.** If `getIdentifier` returns 0 on a table that has the ids, the problem is the id->name binding, not the path list. 0.40.0 -> 0.41.0 spent a version on that.
* **Play does not strip resource names** for this title (checked: 110 named layouts, `style/AppTheme` present). Do not re-open that hypothesis.
* **No-oping `initAccessibilityDisclosurePopup`** hides one crash and reveals `findViewById(0)` one line later - the same broken binding feeds `id/accessibility_disclosure_*`.
* Hand-mapping the game's libraries still kills the process (0.29/0.30); the game's own class loader with the game's `nativeLibraryDir` is what works.
* A library named `libminecraftpe.so` was proven not to be a cause; keep not shipping one.

## How to inspect a device report for this class of bug

Look for the pair: a working **id** (`activity.getTheme()` printing Minecraft style names) together with a failing **name** (`getIdentifier(...) = 0`). That combination is always an `AssetManager` package-mapping problem, never a missing resource. Log `getIdentifier` under three package arguments - the game's, the launcher's, and `null` - because they answer different questions: game = the mapping is right, launcher = the wrong table is installed, `null` = primary package only.
