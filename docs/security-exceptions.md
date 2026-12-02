# Security Exceptions

[日本語](security-exceptions.ja.md)

## SEC-2026-12-02-01 tar

- Reason: High-severity advisories affecting `tar` versions earlier than 8.0.0 (16 advisories, including GHSA-25mm-r35j-6hgm and GHSA-mhqm-9wj8-w7r4) apply to the locked 7.5.22 and make `task audit` fail. Every fixed 8.x release is still within the seven-day publication hold.
- Resolution: Pin 8.0.4 through `resolutions` and add only this package to `npmPreapprovedPackages`. Version 8.0.4 was published on 2026-11-30.
- Impact: Reached through `node-gyp`, which Yarn adds implicitly to Vite's optional macOS-only dependency `fsevents`. Because `enableScripts: false` is set, `node-gyp` never runs, and it is not included in the application runtime bundle.
- Expires: 2026-12-08. After expiry, remove the `tar` preapproval from `.yarnrc.yml` and keep the pin and audit.
- Approver: Pending project owner confirmation.

## Resolved: SEC-2026-08-10-01 nanoid

- Reason: Version 3.3.17 was initially believed to fix high-severity vulnerability GHSA-2v37-7h3g-55p8 and was still within the seven-day publication hold when introduced. The advisory was later expanded to include versions earlier than 3.3.18.
- Resolution: Pin 3.3.18 through `resolutions`. It was published on 2026-08-07 and had passed the seven-day hold by 2026-08-15, so the `nanoid` entry was removed from `npmPreapprovedPackages`.
- Impact: Development dependency reached from Vite through PostCSS; it is not included in the application runtime bundle.
- Resolved: 2026-08-15.
- Approver: Project owner.
