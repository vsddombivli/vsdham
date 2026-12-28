# VSD GitHub demo replacement files

This ZIP contains every changed file and the bundled assets those files reference. Keep each file at the same repository-relative path shown in the ZIP. Replace the existing `pages` HTML files, add `content.json` at the repository root, and overwrite the included `assets` files if prompted.

## Included corrections

- Repairs CMS image defaults and legacy saved paths, including the Tribal Upliftment hero image.
- Includes a root `content.json` baseline for all pages.
- Shows saved uploaded images and attachments in the admin; attachment files are retained as data URLs and can be opened or downloaded.
- Removes the Supabase client/configuration from this static demo.
- Makes the admin save message accurately describe browser-local storage and adds a direct `Download content.json` action.
- Keeps the existing layout, colors, typography, and general page format.

## Upload

1. Extract this ZIP.
2. In GitHub, upload/replace the extracted `pages` and `assets` files at their matching paths. Add `content.json` at the repository root.
3. Commit the changes.
4. If the browser has old demo content saved, use Reset/Discard in Admin once, then reload so the pages load the corrected repository `content.json`.

Admin edits are local to the current browser until you download `content.json` and commit it to GitHub. The demo uses browser local storage; large uploads can exceed its quota, in which case use smaller files and export before continuing.
