# Regression checks

From the repository root, with Python 3.13+, PHP 8.2+, and FFmpeg/FFprobe:

```sh
python -m venv .venv
.venv/bin/python -m pip install -r optimizer-service/requirements.txt
.venv/bin/python -m unittest discover -s tests -v
php tests/test_plugin.php
```

The Python suite uses HTTPX mock streaming responses to check absolute download deadlines,
cancellation, size limits, terminal-job expiration, and CRF validation through the API.
Security tests verify authentication before body reads, actual request byte limits,
patched Range parsing, rejection of reference-bearing media manifests, and successful
MP4/MOV/WebM/MKV/AVI processing. Network tests check that downloads and callbacks only reach
public addresses (including through redirects and mixed DNS answers), that redirect and callback
response bodies are never read, redirect limits, callback deadlines, and that connection errors
don't reveal which hosts the service can reach. Fairness tests cover taking queued jobs from
each API key in turn, the image job and image download deadlines, and the per-key caps on
unfinished jobs. Dashboard tests cover the GitHub sign-in flow (with GitHub
mocked), CSRF checks, API key hashing and revocation, per-key job isolation, and usage that
outlives expired jobs. Image tests cover the JPEG/PNG-only decoder allowlist, the pixel limit,
EXIF orientation, colour profiles, transparency and CMYK in WebP versions, pixel-exact lossless PNG
recompression, pngquant (skipped when it isn't installed), per-file failures that don't sink the
other files, and the image job API. Probe tests cover ffprobe ratios in both notations (`30000/1001`
frame rates, `16:11` sample aspect ratios) and that anamorphic video is widened to its display size. Media tests skip when FFmpeg is unavailable locally;
CI also runs the suite inside the production image, where FFmpeg is installed.
The PHP suite runs the actual plugin classes with WordPress HTTP, metadata-cache, and mutex
test doubles. It checks stale responses, poll fairness, retry followed by successful file
replacement, permanent errors, duplicate finalization, settings validation and partial
updates, bulk queueing, and for images: which files are sent, installing WebP versions and smaller
PNG files all-or-nothing with backups, files that changed meanwhile, restoring, and dropping WebP
versions when something rewrites the files, which images and files the WebP test tab loads, and that stored paths outside an attachment's own folder are
never read, moved or deleted, and that a busy service (HTTP 429) leaves files waiting without
using up their attempts. It also checks that results wait for one of the few download slots,
so a bulk run can't tie up every PHP worker, that an image's results download six at a time,
that "optimize all" starts the poller
without running it in its own request, and that "re-optimize all" queues every file exactly once over
several requests, even when files finish again while the run is still going. Re-optimizing sends
the kept original of a video or PNG, counts savings against it, keeps the earlier optimized video when
the new settings would not save enough, and puts the original PNG back when no smaller PNG comes back. It creates and cleans up its own temporary files; it does not
access a live WordPress site.

From `wordpress-plugin/jcore-pakkaus`, run `pnpm install --frozen-lockfile`,
`pnpm test:security`, and `pnpm audit --audit-level high` to verify the build
dependencies. Only high and critical advisories fail the audit: the JavaScript
dependencies are build tools that never ship with the plugin. The local
`braces@3.0.3` patch bounds parser and AST recursion to address
GHSA-vfj7-8cjw-p6xm, for which no upstream patch is published. Its four regressions
exercise the actual build dependency, including direct AST input. This single
advisory is excluded from the version-based registry audit because the lockfile
applies the patch; all other high and critical advisories remain enforced.
Remove the patch and exception together when a tested upstream fix is available.
