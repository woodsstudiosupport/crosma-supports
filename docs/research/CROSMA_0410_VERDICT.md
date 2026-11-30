# Crosma 0.4.10 crash — what it actually is, and the only ways past it

## Verdict

In-process hosting of the Play-installed Minecraft cannot get through the licence step inside an app
signed as `com.crosma.client`. The 0.4.10 crash is that gate closing, not a defect in the loader.
Two independent mechanisms enforce it, and both are the ones the owner's rules forbid defeating.

## What the report proves

On `MINECRAFT MAIN`, immediately before the abort:

```
java.lang.NullPointerException: println needs a message
  android.util.Log.println_native
  android.util.Log.i(Log.java:196)
  com.googleplay.licensing.LicenseChecker.checkAccess(LicenseChecker.java:147)
  com.mojang.minecraftpe.store.googleplay.GooglePlayStore.<init>(GooglePlayStore.java:132)
  com.mojang.minecraftpe.store.StoreFactory.createGooglePlayStore(StoreFactory.java:9)
```

then `SIGABRT` — `JNI DETECTED ERROR IN APPLICATION: obj == null in call to CallObjectMethodV`,
with the null receiver being the store that native code (*libminecraftpe.so*, BuildId
`e96ddd68541814923c35460f8b99f27a66c51232`) calls `Store.getRealmsSkuPrefix()` on.

So: the store constructor threw at its licence step, `StoreFactory` therefore produced nothing,
and the native layer dereferenced the empty store. Everything after that is consequence.

Look at the pattern across the last six builds — it is the signature of fighting a gate, not fixing
bugs:

| build | failure |
|---|---|
| 0.4.2 | `SuperNotCalledException` — wrapper never reached `super.onCreate` |
| 0.4.6-hostfix | `ClassNotFoundException: com.mojang.minecraftpe.store.StoreFactory` |
| 0.4.10 | reached store construction, died at the licence check |
| next | would reach store construction again and die one call later |

Each build makes the game get one call further and then hits the same wall from a new angle.

## Wall 1 — Play licensing is per *package name*, and the answer is "not licensed"

From Google's own documentation for the Licence Verification Library:

- The licence request carries "its package name" — the package of the app doing the checking.
- Play "checks the user identity against purchase records **for your application**" and returns a
  signed response; the response is signed with a key pair "shared exclusively between the Google
  Play server and you", and the client verifies it with the public key "embedded in your application".
- If the package name is unknown to Play, the response is `ERROR_NOT_MARKET_MANAGED`: "the application
  (package name) was not recognized by Google Play".

Inside Crosma the request identifies `com.crosma.client`. That package has no purchase record for
Minecraft, and the response's signature cannot validate against a key compiled into Crosma, because
that key belongs to Mojang's published app. There is no permission, manifest entry, class you can add
or JNI shim that changes this: Play answers for the caller's package, full stop. Minecraft's store is
constructed only after that check passes, which is exactly why the constructor throws and the store
ends up null.

Sources: developer.android.com/google/play/licensing/overview,
developer.android.com/google/play/licensing/client-side-verification,
developer.android.com/google/play/licensing/licensing-reference.

## Wall 2 — PairIP: the game's own strings are not readable outside its own startup

The reference build declares `com.pairip.application.Application`; its VM decrypts protected string
and field data during that Application's startup, and its integrity verdicts are bound to the app's
package and signing certificate (Play Integrity `appRecognitionVerdict` compares
`certificateSha256Digest` against Play's records, and anything else is `UNRECOGNIZED_VERSION`).

Crosma hosts the installed DEX but never instantiates that Application, so protected holders read as
`null`. `LicenseChecker.checkAccess:147` passes one of them as a log message — hence
`NullPointerException: println needs a message`, which is not a licence failure at all but an
uninitialised string. Fix the log call and the very next protected string does the same thing, one
frame later.

Actually starting `com.pairip.application.Application` does not help either: its integrity checks
would then evaluate Crosma's certificate, which is the signature spoofing the rules exclude, and its
response would be `UNRECOGNIZED_VERSION` — the game treats that as tampering.

## Why Levi can do it and this project cannot

Levi's in-process launch works by defeating precisely these two checks: it ships a native patcher
(`nativeConfigureSignatureRules`, `SetMemoryPermission`, `pl::patch::writeBytes`) that rewrites the
game's signature and licence decisions in memory, and a store path that does not consult Play. Its
"own loader" is a licence-bypass loader. Copying it, rebuilding it, or replacing it with an
equivalent is the thing the owner's rules forbid — and it is also why a loader that only extracts
libraries and `dlopen`s the game binary can never get past this point, no matter how correct the
Java compatibility layer is.

## What is legitimately possible

1. **Launch the Play copy as its own app** — the 0.4.7 design. Play starts Minecraft, so the licence
   and PairIP checks run in their own process, under their own package and certificate, and pass
   normally. Crosma keeps the UI, instances/files, and resource-pack injection (it copies its pack
   into `games/com.mojang/resource_packs/` and registers the UUID in each world's
   `world_resource_packs.json`). This is the only route that works today, and it needs no bypass.
   What it cannot give you is Java-level hooks or in-game overlays, because those need code inside
   the game's process.
2. **A Bedrock build that carries no Google licensing** (for example the Amazon Appstore/Fire
   release, if you own it). It removes Wall 1 only; it still has its own store and integrity path,
   so it is a maybe, not a promise, and it must be tested before anyone claims it works.
3. **Allow the bypass** — re-sign or patch the game, stub the store. Out of scope for me: it is
   illegal-ish and it is exactly what the project rules exclude.

There is no fourth option. The "own loader with Flarial-style mods" feature lives entirely inside
Wall 1 and Wall 2: mods that hook the game require running inside the game's process, and the game's
process is the licensed one.

## For the next AI (copy/paste)

```
Stop building in-process hosting of Play Minecraft inside Crosma. It is structurally blocked, and
0.4.11 would only move the crash one call further.

Confirmed chain (read the full tombstone 1_jukI-o0__SGAt3LhukLiZWzn1O62xsj):
NullPointerException "println needs a message" at
com.googleplay.licensing.LicenseChecker.checkAccess:147 -> GooglePlayStore.<init>:132 ->
StoreFactory.createGooglePlayStore:9, then SIGABRT "obj == null in call to CallObjectMethodV"
because native libminecraftpe.so (BuildId e96ddd68541814923c35460f8b99f27a66c51232) calls
Store.getRealmsSkuPrefix() on the store that constructor never produced.

Two walls, both structural:
1. Play licensing answers per package name. Inside com.crosma.client the licence request is for
   com.crosma.client, which Play does not recognise for Minecraft (ERROR_NOT_MARKET_MANAGED), and
   the signed response can only verify against Mojang's embedded public key. No manifest entry,
   permission, class or JNI shim changes that.
2. The build is PairIP protected (com.pairip.application.Application). Protected string/field
   holders are null unless that Application's VM startup runs, and its integrity verdict compares
   the running certificate against Play's records - Crosma's certificate is UNRECOGNIZED_VERSION.

Consequence: the only code that can run Minecraft's store is code running as com.mojang.minecraftpe
with Mojang's certificate. Levi gets there by patching signature/licence decisions in native code,
which is forbidden here. Do not: fabricate a store, stub Play Licensing, hardcode protected strings,
suppress CheckJNI, re-sign the game, or copy Levi's preloader.

Legitimate work that is still open:
A. External launch of the Play copy (the 0.4.7 design) + resource-pack injection into
   games/com.mojang. Works, licence checks pass normally. Cannot provide in-game Java mods.
B. Evaluate a Bedrock build with no Google licensing path (Amazon/Fire), tested on device first.
C. Ask the owner to decide whether the bypass is allowed. Do not decide it for them.

Deliverables when a build is made: package com.crosma.client, monotonic versionCode, the existing
signer (SHA256 473c16e2bdfbb82cc51c91064d86a835123201f975d5239f9baab00f4287dd95), direct APK plus
Drive backup, source ZIP, hashes, and an honest "not phone tested" statement.
```

## Files

- Full tombstone: Drive `1_jukI-o0__SGAt3LhukLiZWzn1O62xsj` (886,012 B).
- 0.4.10 source/rebuild ZIP: Drive `19o07wkU9khIRTSOc95xumXiPKyhs8UI2`.
- Broken 0.4.10 APK (comparison only): Drive `1iJlrKFQPsgwl5s7qHKuUS5smujXjKMrF`, sha256
  `92f51f798a0201242e9e3a7a924d28025377aa1e6eb52efd2c3483f2a3db99f0`.
- Working external-launch build: Drive Builds `CrosmaClient-0.4.7.apk`
  (`1eP9vco4HGybdP_D3A-jhihAgKnSRnmuw`).
