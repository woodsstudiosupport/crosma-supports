# Crosma — saved owner decisions

## Latest explicit instruction
“Yes awesome also keep the Google Play connecter and stuff from Levi. Save that too.”

The owner approved the new Crosma UI direction and explicitly wants the Google Play connector preserved. “Remove Levi assets / do not use their preloader” does NOT mean deleting functional Play integration or wholesale deleting upstream features.

## Preserve during the rebuild
- Google Play connection/account integration and related game download/version-management screens and behavior, subject to correctness/security review.
- Existing Play Store install-source validation and real purchase/licence checks. Do not silently remove gates to make hosting appear successful.
- Existing Microsoft/Xbox account functionality and game/instance/world management as preservation targets, unless the owner approves changing them. These are the conservative interpretation of “and stuff”; major removals must be discussed.
- Existing data and safe account migration. Do not export passwords, Google/Microsoft tokens, cookies, account databases or private worlds into development bundles or Drive research dumps.
- Required upstream licence/attribution notices, separate from front-facing Crosma branding.

## Replace
- Front-facing Levi branding/artwork with original Crosma assets.
- Main UI with the approved old-Crosma-inspired, cleaner violet/mint layout preview.
- Levi's preloader implementation with Crosma-owned loader code. Existing mod compatibility remains a goal, not an implemented claim.

## Important limits
- Google Play connection, installer source, purchase ownership and Xbox sign-in are separate states. An installed-from-Play flag is not a live proof of purchase; a method named isLicenseVerified does not change that.
- The inherited PlayClient is third-party integration code, not proof of an officially endorsed Google API or guaranteed current service access. Preserve it while auditing its security, requirements and compatibility.
- Preserving account features is NOT permission to imitate another app identity, fake licence responses or bypass purchase checks.
- Keep the startup-resource repair: the launcher must not auto-initialize Firebase with the game bridge library's inherited cloud configuration. This is distinct from the Play connector and does not require removing it.

## Source references
Preserved fork source with startup-resource fix:
https://drive.google.com/file/d/1hIs2lbo4VAwKbf9I71IOa-TG0aQsKe7v/view

Relevant existing files in that source:
- app/src/main/java/org/levimc/launcher/core/play/PlayClient.java
- app/src/main/java/org/levimc/launcher/core/play/PlayAccountStore.java
- app/src/main/java/org/levimc/launcher/core/play/PlayDevice.java
- app/src/main/java/org/levimc/launcher/core/play/PlayException.java
- app/src/main/java/org/levimc/launcher/util/PlayStoreValidator.java
- app/src/main/java/org/levimc/launcher/ui/dialogs/PlayStoreValidationDialog.java
- app/src/main/java/org/levimc/launcher/core/auth/

Exact local source hashes are saved in research/preserved-integration-hashes.json. No connector implementation has been deleted or changed by this development-foundation work. The preview/native foundation is separate; no integrated replacement APK has been released.
