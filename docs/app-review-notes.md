# App Review — Reply & Notes (Guideline 2.1, Information Needed)

Paste the "Reply" section below into App Store Connect → Resolution Center, and
the "Notes" section into App Review Information → Notes (it stays there for
future submissions).

---

## Reply to Resolution Center

Hello, and thank you for reviewing Momento. Answers to all six points follow.

**1. Screen recording**

A screen recording captured on a physical iPhone running the latest iOS is
attached. It begins with launching the app and shows the complete typical user
flow: creating a moment, adding photos from the Photos library, tagging people
and a location, choosing a presentation layout, exporting to a Photos album,
sealing and opening a time capsule, and unlocking a private moment with Face ID.

Regarding the specific items you listed:

- **Account registration, login, and account deletion:** not applicable. Momento
  has no accounts, no login, and no sign-up of any kind. There is nothing to
  register for and therefore no account to delete. All data lives on the device
  in the app's own container and is removed entirely when the user deletes the
  app.
- **User-generated content:** not applicable in the sense of Guideline 1.2.
  Users write titles, notes and stories, and select their own photos, but this
  content is strictly private and local. There is no network upload, no sharing,
  no feed, no comments, no messaging, no profiles, and no way for one user to see
  another user's content. Because no content is ever distributed to other users,
  there is nothing for other users to report or block.
- **Paid content or features:** not applicable. The app is free, has no in-app
  purchases, no subscriptions, and no paid tier. Every feature is available
  immediately on first launch.

**2. Purpose and target audience**

*Problem:* a camera roll is chronological, not meaningful. An evening at the
lake, a trip, a birthday all dissolve into one endless scroll, and the photos
that belong together are never grouped as the experience they came from.

*What Momento does:* it lets a person gather the photos that belong together
into a "moment" — a title, a date range, a mood, a written story, the people who
were there, a place on the map, and the photos themselves. A moment can then be
presented in one of six layouts (Story, Timeline, Collage, Favorites Only, Photo
Dump, Before/After), exported as a real album in Apple Photos, hidden behind
Face ID as a private moment, or sealed as a "time capsule" that cannot be opened
until a date the user chooses.

*Target audience:* general consumers who take a lot of photos and want to keep
personal memories with context rather than only a timeline — roughly ages 13 and
up. It is a personal journaling and memory-keeping app, not a social app.

*Value:* it turns a passive archive into something worth revisiting, while
keeping everything private on the device.

**3. Setting up and accessing the main features**

No login credentials, demo account, or sample files are required — the app is
fully functional on first launch with no setup.

On first launch the library is empty by design, so please create a moment first:

1. Open the app. On the **Momento** tab, tap the **+** button.
2. Enter a title (e.g. "Weekend at the lake") and a date or date range.
3. Tap **Add Photos** and select a few photos from the Photos library (grant the
   photo permission when prompted). Any photos on the device work; the simulator
   or device sample images are fine.
4. Optionally add a mood, a story, people from Contacts, and a location from the
   map search.
5. Save. Tap the moment to open it; the layout picker at the top switches
   between the six presentation layouts.
6. **Export:** in the moment's detail view, tap the export button to create an
   album in Apple Photos (all photos, or favourites only).
7. **Time capsule:** in the moment's detail view, seal it with a future unlock
   date. To see the unlocked state without waiting, go to
   **Settings → Time Capsules** and tap **Open Now** next to the capsule.
8. **Private moment:** mark a moment as private while editing it. It then
   disappears from the main library and is reachable only via
   **Settings → Private Moments**, which requires Face ID / Touch ID. (On a
   device without biometrics enrolled, the system passcode fallback is used.)

**4. External services, tools, and platforms**

Momento uses **no third-party services and no third-party SDKs**. It has no
backend of its own, no analytics, no advertising, no authentication provider, no
payment processor, and no AI services. There are no runtime dependencies beyond
Apple's own frameworks:

- **PhotoKit / PhotosUI** — picking photos the user selects, loading them for
  display, and creating albums on export.
- **MapKit** — searching for and selecting a location for a moment. This is the
  only feature that contacts the network, and it does so only against Apple's
  Maps service, only while the user is typing in the location search field.
- **LocalAuthentication** — Face ID / Touch ID for private moments.
- **Contacts / ContactsUI** — letting the user pick people to tag in a moment.
- **UserNotifications** — local notifications when a time capsule unlocks.
- **SwiftData** — on-device storage.

No user data is transmitted off the device by the app. Photos are never copied or
uploaded: the app stores only Photos asset identifiers, so deleting a moment
never affects the user's photos.

**5. Regional differences**

There are none. The app behaves identically in every region and on every
storefront. There is no region-gated content, no region-specific feature, and no
server-side configuration that could vary by location. The app's interface is in
English; dates and numbers follow the device locale. MapKit location search
results naturally reflect whatever the user searches for, but the feature itself
is available everywhere.

**6. Regulated industries / third-party material**

Not applicable. The app does not operate in a regulated industry and contains no
protected third-party material. All content in the app is created by the user on
their own device from their own photos. All assets shipped in the app (icon,
colours, SF Symbols) are original or provided by Apple.

Thank you — please let me know if anything else would help.

---

## App Review Information → Notes

Momento is a free, local-first personal memory-keeping app for grouping
camera-roll photos into "moments" (title, date range, mood, story, people,
location, photos), presenting them in six layouts, exporting them as Apple Photos
albums, hiding them behind Face ID, or sealing them as time capsules until a
chosen date.

- No account, no login, no sign-up — therefore no account deletion flow. Demo
  credentials are not applicable.
- No in-app purchases, no subscriptions. All features are free and available on
  first launch.
- No user-to-user content, sharing, feed, messaging or profiles — all content is
  private to the device, so content reporting/blocking is not applicable.
- No third-party SDKs or services, no analytics, no backend. Apple frameworks
  only. The only network use is Apple MapKit location search.
- Functions identically in all regions.

How to see the main features (the library is intentionally empty on first launch):
1. Momento tab → "+" → add a title and date → "Add Photos" → pick any photos →
   Save.
2. Open the moment → use the layout picker to switch presentation layouts.
3. Export button → creates an album in Apple Photos.
4. Seal the moment as a time capsule with a future date; to view the unlocked
   state immediately, use Settings → Time Capsules → "Open Now".
5. Mark a moment private while editing → find it under Settings → Private
   Moments (requires Face ID / Touch ID or the device passcode).

Permissions used: Photos (adding and exporting photos the user selects),
Contacts (tagging people in a moment), Face ID (private moments), Notifications
(local time capsule unlock reminders). Each is requested only when the related
feature is first used, and every feature except the one requiring it works if
permission is denied.
