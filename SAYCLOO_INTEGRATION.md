# SayCloo 3.5 integration

This repository is a source fork of WhiskeySockets/Baileys tag `v7.1.1` (commit `46c93ffb2c1d90400abcb14a4c31b7e4be732e66`). Preserve the upstream MIT license and credit when distributing.

The supplied SayCloo 3.5 source currently depends on `"ourin": "npm:ichigokurosaki-baileys@^1.1.7"`, a different Baileys fork. It does **not** use the small SayCloo bot scaffold previously created in this conversation.

## Migration checkpoints

1. The fork's package name is `@sayclomd/baileys` (npm package names are lowercase). Confirm ownership of the `sayclomd` scope before publishing.
2. The library builds with the published `protococktail`, `libsignal`, and `@whiskeysockets/baileys-core` packages. Run `corepack pnpm install --frozen-lockfile`, then `corepack pnpm --filter @sayclomd/baileys pack --pack-destination <output-folder>` to create a portable npm tarball.
3. For the bundled SayCloo 3.5 copy, place that tarball at `vendor/sayclomd-baileys-7.1.1.tgz` and set `"ourin": "file:vendor/sayclomd-baileys-7.1.1.tgz"`. The alias keeps existing imports in plugins valid. The copy's lockfile has been regenerated and `npm ci --ignore-scripts` completed successfully. To use npm publishing later, change the alias to `"ourin": "npm:@sayclomd/baileys@^7.1.1"` and regenerate its lockfile.
4. The bot has 23 named imports from `ourin`; all resolved against the built fork, and the SayCloo pairing wrapper imported successfully. This checks module compatibility, not every bot feature or WhatsApp connection.
5. Test the actual connection, pairing code, message serialization, plugin loading, media, groups, and sub-bot features before using the new dependency. Core connection (`src/connection.js`), socket helpers (`src/lib/ourin-socket.js`), serialization (`src/lib/ourin-serialize.js`) and sub-bot manager are obfuscated, and cannot be verified by import-name matching.
6. The bot has a `lib/saycloo-pairing-wrapper.mjs` that calls `requestPairingCode(number, 'SAYCLOMD')`. The upstream API accepts an optional custom code, but a live pairing test is needed. Keep the package alias `ourin` so its loader hook continues to see it.
7. Do not copy bot `src/.seal`, `assets/.seal`, `lib/.seal`, sessions, environment files, or runtime databases into the public fork. This fork contains upstream library code only.

The new library should keep receiving upstream security patches. A fork without updates can lose protocol compatibility.
