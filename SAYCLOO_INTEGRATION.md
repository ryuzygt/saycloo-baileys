# SayCloo 3.5 integration

This repository is a source fork of WhiskeySockets/Baileys tag `v7.1.1` (commit `46c93ffb2c1d90400abcb14a4c31b7e4be732e66`). Preserve the upstream MIT license and credit when distributing.

The supplied SayCloo 3.5 source currently depends on `"ourin": "npm:ichigokurosaki-baileys@^1.1.7"`, a different Baileys fork. It does **not** use the small SayCloo bot scaffold previously created in this conversation.

## Migration checkpoints

1. The fork's package name is `@sayclomd/baileys` (npm package names are lowercase). Confirm ownership of the `sayclomd` scope before publishing.
2. Publish the library and its workspace dependencies with their licenses intact. Installing the monorepo's `master` URL directly as an npm dependency is not a supported release workflow.
3. In SayCloo 3.5 change the npm alias for `ourin` to the published fork: `"ourin": "npm:@sayclomd/baileys@^7.1.1"`. The alias keeps existing imports in plugins valid. Regenerate `package-lock.json` with `npm install` in the bot directory.
4. The bot has 23 named imports from `ourin`; these names are present in upstream source exports. This checks *names only*, not runtime behavior or version compatibility.
5. Test the actual connection, pairing code, message serialization, plugin loading, media, groups, and sub-bot features before using the new dependency. Core connection (`src/connection.js`), socket helpers (`src/lib/ourin-socket.js`), serialization (`src/lib/ourin-serialize.js`) and sub-bot manager are obfuscated, and cannot be verified by import-name matching.
6. The bot has a `lib/saycloo-pairing-wrapper.mjs` that calls `requestPairingCode(number, 'SAYCLOMD')`. The upstream API accepts an optional custom code, but a live pairing test is needed. Keep the package alias `ourin` so its loader hook continues to see it.
7. Do not copy bot `src/.seal`, `assets/.seal`, `lib/.seal`, sessions, environment files, or runtime databases into the public fork. This fork contains upstream library code only.

The new library should keep receiving upstream security patches. A fork without updates can lose protocol compatibility.
