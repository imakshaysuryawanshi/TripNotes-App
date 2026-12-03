# TripNotes Web & Invitation Portal

Public web and deep-link invitation portal for **TripNotes** — a local-first Android travel planning, itinerary, bookings, and shared group expense management application.

## What Is Hosted Here

- **Landing Page (`index.html`)**: Overview of TripNotes and links to privacy & security documentation.
- **Invitation Redirect (`invite/index.html`)**: Converts clickable `https://` shared-trip invitation links (`https://imakshaysuryawanshi.github.io/TripNotes-App/invite?token=...`) into `tripnotes://invite?token=...` app deep links on Android.
- **Privacy Policy ([`PRIVACY.md`](./PRIVACY.md) / `privacy/index.html`)**: Details how Personal Trips stay 100% local on-device and how optional Shared Trips sync data.
- **Security Policy ([`SECURITY.md`](./SECURITY.md))**: Architecture safeguards and responsible vulnerability disclosure.
- **License ([`LICENSE`](./LICENSE))**: Apache License 2.0.

## Enabling GitHub Pages

1. Go to **Settings -> Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`, then click **Save**.
4. Your invite portal will be live at `https://imakshaysuryawanshi.github.io/TripNotes-App/`.
