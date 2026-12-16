# Client IP Detection for Multi-Currency Orders

- **Sprint:** Sprint 103
- **Date:** 2026-12-16
- **Category:** Backend / Functional / Geolocation
- **Status:** PASSED / QA Signed Off

## Scope
Verified a fix for order geolocation and IP capture where the platform previously recorded the **server IP** instead of the actual **client IP**.

## What Was Tested
- **Supported Currencies** — Verified order creation passes and records the real client IP, country, and region accurately (e.g., local currency pricing matched client region).
- **Unsupported Currencies** — Verified orders from regions with unsupported currencies still pass the real client IP and correctly fall back to default USD pricing without losing client location metadata.
- **Admin Orders View** — Confirmed captured country, region, and currency fields reflect the client's actual location rather than the server's location.

## Result / Impact
Confirmed the server-IP fallback bug is resolved across both supported and unsupported currency flows. Approved with QA signoff.
