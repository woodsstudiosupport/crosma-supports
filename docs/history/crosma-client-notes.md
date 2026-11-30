# Crosma — current state (remake lineage)

ACTIVE LINEAGE: the remake/overlay tree (LeviLauncher-fork baseline + Crosma_launch).
The 0.7x "build_apk.sh" launcher lineage is retired and was removed from the workspace and Drive on
2026-11-23 at the user's request ("use our new sources not ur new one").

CURRENT BUILD: 0.4.5, versionCode 59736246, 2026-11-23.
  Builds/CrosmaClient-0.4.5.apk            = 1hM4ZCOpqHox45WP2_8IvA813-vlUfPoc
    sha256 bcceb93a6ed42f9f5d0712fa5017e4fdc1ea55f360047b70cb2bffcc05b289c0, 46,951,356 B
  Builds/Crosma-0.4.5-BUILD_NOTES.md       = 1sqlqhtwwQLl1T_fESHM-47x6jKWz1nUU
  Builds/CrosmaClient-0.4.5-source.zip     = 14c9ftkFMbSUSN7_uuSyP4oGuo5c6AYan
  Signing cert SHA-1 cc5d908904caa42a31fd38792b82afb4a4c13abf6 (same as every 0.4.x) -> installs over
  0.4.5-launch. Keys live in workspace Crosma-0.4.5/keys/crosma-debug.jks (store/key pass crosma,
  alias crosma) and are NOT in the source zip.

WHAT 0.4.5 IS:
  * Launch = Play's own Minecraft, started as its own app. MinecraftLauncher's Launch callback is
    patched to call com.crosma.client.shell.ShellLaunch.start(); hosted preparation is no longer on
    the path. No preloader, no injected lib, no signature patch, no hosted copy.
  * Crosma's own pack (assets/crosma_mod, uuid b7d1f2a4-3c5e-4d6f-8a90-112233445501 v1.0.0) is
    copied to games/com.mojang/resource_packs/crosma_client on every launch and enabled per world via
    world_resource_packs.json. No import button, no mod manager.
  * Manifest now declares MANAGE_EXTERNAL_STORAGE (+ WRITE_EXTERNAL_STORAGE) because writing into
    games/com.mojang needs it; the Play dialog offers "Allow access" until granted. It never blocks
    launching.

THE 0.4.5 CRASH (settled): no libpreloader.so in the APK -> UnsatisfiedLinkError -> MinecraftActivity
  onCreate returned without super.onCreate -> SuperNotCalledException -> process killed. The preloader
  is Levi's signature-rule patcher; the user is not allowed to ship it, so the hosted architecture is
  gone on purpose. Triaged in Dump/CROSMA_0.4.5_CRASH_TRIAGE_2026-11-23.md.

CHECKS THIS BUILD: check_android, check_new_invokes (10 refs, 0 errors), check_fixed_policy,
  check_launch_contracts, check_friendly_text (311 strings), test_dense (178 checks), apksigner,
  zipalign -P 16 4, aapt2 badging/permissions. Phone test: NOT RUN — unbounded risk, needs the moto g84.

NUMBERS THAT MATTER: min28 / target35; classes.dex 10215->10216 classes (+DiscordPresenceNative),
  classes2.dex byte-identical, classes3.dex 47 classes; gxcore still hash-pinned via
  patch_native_identity.py; libpreloader.so and libinbuiltmods.so still absent by design.

FACTS THAT KEEP COMING BACK (do not re-litigate):
  * Play Licensing validates the signature of the asking app. Crosma hosting Minecraft always fails,
    whatever the ownership. Patching/stubbing it, re-signing the game, or restoring Levi's preloader
    to fake it: refused, final.
  * versionCode must only go up. 0.4.5-launch was 59736245; this is ...246.
  * The NDK is no longer needed: the Crosma stub .so is carried unchanged.

WORKSPACE: Crosma-0.4.5/ (Crosma_launch, baseline, reports, out, keys). Docs: BUILD_NOTES.md in the
  tree, Dump index, triage file. uploads/ = user screenshots.

NEXT CANDIDATES: fill the pack with real content (textures/texts/UI), rebrand the remaining secondary
  screens, instance bookkeeping, and a phone test of this launch path.
