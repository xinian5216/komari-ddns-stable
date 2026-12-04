# Changes

## 0.1.6-stable.1

- Add dark mode support (system default with browser-saved light/dark toggle) and horizontal log table scrolling on narrow screens from upstream `v0.2.1`, keeping the Cloudflare-only UI.
- Write `records.json` and `state.json` atomically with explicit UTF-8 encoding and `0600` file permissions.
- Patch the build-only `cross-spawn` dependency to 7.1.2.
- Fix the copy-paste line in `UPSTREAM.md` and document the admin UI theme/scroll improvements in `README.md`.

## 0.1.5-stable.1

- Synchronize TTL-only changes; use automatic TTL for proxied Cloudflare records.
- Replace records and state through temporary files, preserving existing files on write failure.
- Coalesce overlapping manual and scheduled synchronization requests.
- Patch the build-only brace-expansion dependency to 2.1.7 and audit development dependencies in CI.
- Publish complete draft releases before applying GitHub's immutable release protection.

## 0.1.4-stable.1

- Establish a separately maintained Stable fork from yunjianj/Komari-DDNS@v0.1.3.
- Require confirmed node online status and stop DNS synchronization after status-query failure.
- Lock independent build dependencies, validate deterministic release packages and retain original plugin identity.
