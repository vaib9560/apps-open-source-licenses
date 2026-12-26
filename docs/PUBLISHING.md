# Publishing rules

These rules apply to every project that discloses source here, now and in the future.

## Scope

Publish only third-party source code, the applicable modifications to it, licence texts and required notices.

Never publish our independently developed proprietary source code, or a complete application or interpreter repository. Never change the visibility of a private repository to meet a disclosure obligation.

## Versioning and reuse

- One release per unique engine or component build, tagged `<component>-v<upstream-version>-r<revision>`.
- Applications that ship the identical build link to the same release. Do not upload a second copy.
- Any change to the source, however small, gets a new revision.
- Never move or reuse a tag, replace or delete a published asset, or force-push.
- Keep releases available for as long as the matching application versions are distributed.

## Release contents

- Complete source for every covered file, matching the distributed version, including our modifications to those files.
- Full licence texts, with original copyright and licence notices intact.
- A SOURCE.md naming the upstream project, its version, the licence and the changes made.
- A SHA-256 checksum for each archive.

## Review before publishing

1. Every file is third-party code, a required modification, a licence text or a notice.
2. No credentials, keys, tokens or signing material.
3. No personal information, confidential comments or internal paths.
4. No proprietary code, build output or version-control history.
5. Licence obligations are met for the exact version being distributed.
6. The exact file list and checksums are approved by the repository owner before upload.

## After publishing

1. Add the licence texts and notices under [components/](../components/).
2. Record the application version under [apps/](../apps/).
3. Put the release download URL in the application's licence screen on every platform.
4. Check that the URL downloads without signing in and matches the recorded checksum.
