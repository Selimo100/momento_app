# App Review — Reply & Notes (Guideline 2.1, Information Needed)

Paste the "Reply" section below into App Store Connect → Resolution Center, and
the "Notes" section into App Review Information → Notes (it stays there for
future submissions).

---

## Reply to Resolution Center

Plain text, 3,985 characters — the field caps at 4,000 and does not render Markdown.

```text
Thank you for reviewing Momento. Answers to the six points:

1. SCREEN RECORDING
A recording captured on a physical iPhone on the latest iOS is attached. It begins at app launch and shows the typical flow: creating a moment, adding photos, tagging people and a location, switching layouts, exporting to a Photos album, sealing and opening a time capsule, and unlocking a private moment with Face ID.
- Account registration/login/deletion: not applicable. Momento has no accounts, no login and no sign-up. All data is stored locally in the app container and is removed when the app is deleted, so there is no account to delete.
- User-generated content: not applicable under Guideline 1.2. Users write titles, notes and stories and select their own photos, but this stays private and on-device. There is no upload, sharing, feed, comments, messaging or profiles, and no way for one user to see another's content. As nothing is distributed to other users, there is nothing to report or block.
- Paid content: not applicable. The app is free with no in-app purchases or subscriptions. All features are available on first launch.

2. PURPOSE AND TARGET AUDIENCE
A camera roll is chronological, not meaningful: a trip or a birthday dissolves into an endless scroll. Momento lets a person gather the photos that belong together into a "moment" with a title, date range, mood, story, the people who were there, a place on the map, and the photos. A moment can be shown in six layouts, exported as an Apple Photos album, hidden behind Face ID, or sealed as a time capsule until a chosen date. The audience is general consumers (roughly 13+) who want memories kept with context. It is a private journaling app, not social.

3. SETTING UP AND ACCESSING MAIN FEATURES
No credentials, demo account or sample files are needed; the app works fully on first launch. The library is empty at first by design, so please create a moment:
1) Momento tab, tap "+" for a new moment.
2) Enter a title, turn on "Set a date", and optionally add a mood, story, people and a location.
3) Tap Save, then tap the new moment to open it.
4) In its Photos section tap "Add Photos" and select any photos on the device.
5) The layout picker in that section switches the six layouts.
6) Export: the "..." menu at top right > "Export to Photos" creates an Apple Photos album.
7) Time capsule: "..." > "Open Later" seals the moment until a future date. To see it unlocked immediately, use Settings > Time Capsules > "Open Now", or "..." > "Unlock Early".
8) Private: "..." > "Move to Private". The moment leaves the main library and is reachable only via Settings > Private Moments, requiring Face ID/Touch ID or the passcode.

4. EXTERNAL SERVICES, TOOLS AND PLATFORMS
Momento uses no third-party services and no third-party SDKs. It has no backend of its own, no analytics, advertising, authentication provider, payment processor or AI services. Only Apple frameworks are used: PhotoKit/PhotosUI (picking the photos the user selects, loading them, creating albums on export), MapKit (location search; the only networked feature, against Apple Maps only, while the user types), LocalAuthentication (Face ID/Touch ID for private moments), Contacts/ContactsUI (tagging people), UserNotifications (local time-capsule notifications) and SwiftData (on-device storage). No user data leaves the device. Photos are never copied or uploaded; only asset identifiers are stored, so deleting a moment never affects the user's photos.

5. REGIONAL DIFFERENCES
None. The app behaves identically in every region and storefront, with no region-gated content or features and no server-side configuration. The interface is in English; dates and numbers follow the device locale.

6. REGULATED INDUSTRY / THIRD-PARTY MATERIAL
Not applicable. The app is not in a regulated industry and contains no protected third-party material. All content is created by the user from their own photos; all shipped assets are original or provided by Apple.
```

---

## App Review Information → Notes

App Store Connect → My Apps → Momento → the version in the sidebar → bottom of
the page → App Review Information → Notes. Plain text, 1,865 characters.

```text
Momento is a free, local-first personal memory-keeping app for grouping camera-roll photos into "moments" (title, date range, mood, story, people, location, photos), presenting them in six layouts, exporting them as Apple Photos albums, hiding them behind Face ID, or sealing them as time capsules until a chosen date.

- No account, no login, no sign-up, and therefore no account deletion flow. Demo credentials are not applicable.
- No in-app purchases and no subscriptions. All features are free and available on first launch.
- No user-to-user content, sharing, feed, messaging or profiles. All content is private to the device, so content reporting and blocking are not applicable.
- No third-party SDKs or services, no analytics, no backend. Apple frameworks only. The only network use is Apple MapKit location search.
- Functions identically in all regions.

How to see the main features (the library is intentionally empty on first launch):
1. Momento tab, tap "+", add a title and a date, tap Save.
2. Tap the new moment. In its Photos section tap "Add Photos" and pick any photos. The layout picker in that section switches between the six layouts.
3. The "..." menu at top right > "Export to Photos" creates an album in Apple Photos.
4. "..." > "Open Later" seals the moment as a time capsule. To view the unlocked state immediately, use Settings > Time Capsules > "Open Now", or "..." > "Unlock Early".
5. "..." > "Move to Private", then find it under Settings > Private Moments (requires Face ID / Touch ID or the device passcode).

Permissions used: Photos (adding and exporting photos the user selects), Contacts (tagging people in a moment), Face ID (private moments), Notifications (local time capsule unlock reminders). Each is requested only when the related feature is first used, and every other feature keeps working if a permission is denied.
```
