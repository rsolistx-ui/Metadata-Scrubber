# Metadata Scrubber - GitHub-backed rules

This repo hosts your personal scrubbing ruleset for the Metadata Scrubber app.

## How it works

1. Your Scrubber app polls the raw URL of `rules.json` in this repo on a schedule (default daily).
2. If the SHA256 of the content has changed since last poll, it runs the built-in self-test corpus against the new rules.
3. If the self-test passes, the new rules are hot-applied. The previous version is archived for one-click rollback.
4. No signature is required because this is your own repo.

## Setup (one time)

1. Create a public GitHub repo (private works too but the raw URL needs a token).
2. Drop `rules.json` into the repo root.
3. Get the raw URL: click `rules.json` in GitHub, click the `Raw` button, copy that URL.
   Example: `https://raw.githubusercontent.com/YOURUSERNAME/YOURREPO/main/rules.json`
4. Stop the Scrubber server (close the cmd window).
5. Open `update_config.json` in the Metadata Scrubber project folder. Set:
   ```json
   {
     "enabled": true,
     "feed_url": "https://raw.githubusercontent.com/YOURUSERNAME/YOURREPO/main/rules.json",
     "feed_mode": "raw",
     "require_signature": false,
     "check_interval_hours": 24
   }
   ```
6. Save. Restart the Scrubber server. It will check on next interval.

## Editing rules

Edit `rules.json` directly in GitHub (pencil icon -> commit). The next poll picks it up automatically.

If you want to force a check immediately without waiting, you can hit the admin endpoint `/api/update/check?force=true` with your admin token, OR re-enable the admin UI by removing the `.admin { display: none }` rule in `style.css`.

## What the rules control

- `image.*` - which EXIF/XMP/IPTC fields get stripped from images, whether to rebuild from raw pixels
- `pdf.*` - which dictionary keys get removed, whether to clear XMP, deterministic ID generation
- `ooxml.*` - which OOXML internal files get removed/emptied, which app.xml fields get stripped, revision attribute patterns
- `odf.*` - similar for OpenDocument
- `audio.*` - tag clearing for MP3/FLAC/M4A/OGG/WAV

Add new fields to the strip lists as new metadata schemas emerge. The self-test gate prevents anything from going live that would break the existing test corpus.
