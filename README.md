# darling-rsync

## Upstream URL

https://github.com/apple-oss-distributions/rsync/tree/rsync-184

The `rsync/` directory tracks Apple's tree. Four files are deliberately kept at
their older revision, because the newer versions describe or serve Apple's
openrsync, which Darling does not build: `rsync/clientserver.c` (the iOS-only
`password_enabled()` gate, compiled out here), `rsync/rsync.1` (the
openrsync/`CHOSEN_RSYNC` documentation), `rsync.plist` (rewritten to describe
openrsync) and `rsync.txt` (replaced with openrsync's ISC licence text).

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).