# Security Policy

## Security Architecture

TripNotes implements defense-in-depth across local storage and optional Shared Trips synchronization:

- **No Privileged Credentials in Client:** Only public/anon Supabase keys are bundled in the mobile client. `service_role` keys are never shipped in the APK or public repositories.
- **Row-Level Security & RBAC:** All Shared Trips tables (`trips`, `trip_members`, `trip_invitations`, `trip_attachments`, and child entities) enforce Postgres RLS and `SECURITY DEFINER` RPCs with locked `search_path`.
- **Hashed Invitation Tokens:** Raw invitation tokens are never stored in plaintext in the database; only SHA-256 hashes are persisted.
- **Encrypted Credential Storage:** Auth sessions and optional user-provided AI keys are stored in Android Keystore-backed `expo-secure-store`.
- **Deep-Link Validation:** Incoming invitation tokens are strictly validated (`/^[a-zA-Z0-9_-]{8,256}$/`) before any RPC call or redirect.

## Reporting a Vulnerability

If you discover a security vulnerability in TripNotes or this portal, please report it responsibly:

1. **Do not** open a public GitHub issue with exploit details or credentials.
2. Contact the maintainer via GitHub security advisories (**Security -> Advisories -> Report a vulnerability**) on this repository.
3. Include steps to reproduce, affected version, and potential impact. We will acknowledge and investigate promptly.
