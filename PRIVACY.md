# TripNotes Privacy Policy

**Effective Date:** December 3, 2026

TripNotes is built with a **local-first, privacy-first** architecture.

## 1. Personal Trips (Offline & Login-Free)
- All Personal Trips, itineraries, bookings, notes, checklists, expenses, and attachments are stored **exclusively on your device** in a local SQLite database.
- Personal Trips **do not require an account** and are **never uploaded** to any server automatically.

## 2. Shared Trips (Optional Cloud Collaboration)
- Cloud synchronization is **opt-in per trip**. Only a trip where you explicitly tap **Activate Sharing** (or accept an invitation) is synchronized via Supabase.
- To collaborate on Shared Trips, TripNotes stores your authentication email, display name, and the shared trip records/attachments needed to synchronize with invited trip members.
- Access is enforced server-side with Row-Level Security (RLS) and role-based permissions (`owner`, `admin`, `member`).
- If your access to a Shared Trip is removed, live cloud sync stops immediately while your local historical copy remains read-only on your device.

## 3. TripBuddy AI Assistant (Optional BYOK)
- TripBuddy is disabled from external calls unless you explicitly enable it and supply your own API key (BYOK).
- API keys are stored locally in encrypted device storage (`expo-secure-store`) and are never sent to TripNotes servers.

## 4. No Ads, No Tracking, No Data Selling
- TripNotes contains **no third-party advertising SDKs**, **no behavioral analytics**, and **does not sell or rent user data**.

## 5. Data Deletion
- Deleting a Personal Trip or uninstalling the app removes local device data.
- Removing a Shared Trip or signing out revokes active cloud sessions; you can request account deletion by contacting the repository maintainer.
