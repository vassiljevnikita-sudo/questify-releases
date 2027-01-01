# Quest Engine

Quest Engine (called Questify until version 2.0.3) is a German to-do app for Android and the web. Finished tasks earn XP, levels and a place on weekly and monthly leaderboards with your friends.

<p>
  <img src="docs/screenshots/01-start.png" alt="Start screen with the next quests, level, Taler and the chest of the day" width="200">
  <img src="docs/screenshots/03-season-pass.png" alt="Season pass as a map with 30 tiers" width="200">
  <img src="docs/screenshots/07-shop.png" alt="Shop with items, a chest and Taler prices" width="200">
  <img src="docs/screenshots/08-city.png" alt="City built together with friends" width="200">
</p>
<p>
  <img src="docs/screenshots/02-new-quest.png" alt="Editor for a new quest: type, schedule, project" width="200">
  <img src="docs/screenshots/04-leaderboard.png" alt="Monthly leaderboard" width="200">
  <img src="docs/screenshots/09-friends.png" alt="Friends with shared quests and cheers" width="200">
</p>

Screenshots: the app in a phone-sized window, taken with Playwright on 30 Dec 2026 (version 2.0.0, before the new name). They show seed data from the app's test fixtures. The people in them are not real users, and visitors cannot use that data.

## Try it

- Web: https://mastertasker.expo.app/ (sign up with email and password)
- Android: [questify.apk, latest release](https://github.com/vassiljevnikita-sudo/questify-releases/releases/latest/download/questify.apk) (version 2.1.2, about 94 MB)
- Landing page: https://mastertasker.expo.app/willkommen/

## My role

I'm Nikita Vassiljev ([GitHub](https://github.com/vassiljevnikita-sudo)), the solo developer: concept, design and releases. I built the app code with the chatgpt website in Okt. 2025 before there was readely available mcp, tool call or on device agent support and you had to debug the app yourself. In Sep. 2026 Claude Fable 5.1 updatet the techstack to more modern standards.

## Tech stack

- TypeScript; small native Android modules in Kotlin (widget, Quick Settings tile, launcher icon per look, haptics and more)
- React Native and Expo with Expo Router; React Native Web for the web build
- TanStack Query for server state, Reanimated for animation
- Supabase (Postgres, Auth)
- Tests: Vitest and Playwright
- Hosting: web on EAS Hosting (`*.expo.app`), Android APK on GitHub Releases

Exact versions of every dependency are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Limitations

- The source code is private. This repository holds the Android builds, the screenshots and the stack list.
- Android only as an APK outside Google Play, so Android asks you to allow the install. There is no native iOS app; on an iPhone, use the web app in the browser.
- The interface is German only.
- You need an account. The web app has no guest or demo mode; the seed data in the screenshots is not reachable from the live app.
- Solo project: no external security audit, no uptime guarantee.
- The readme releases are for this public facing version only and do not reflect the real developtment cycle.

## Install on Android

1. Open the [APK link](https://github.com/vassiljevnikita-sudo/questify-releases/releases/latest/download/questify.apk) on your Android phone.
2. Open the downloaded `questify.apk`. Android asks whether the browser (or file manager) may install apps. Allow it for this install.
3. Tap Install, open Quest Engine and sign in or create an account.

To update, use the offer in the app (since 1.2.0) or install the newer APK over the old one. Your quests and progress are stored on the server, so nothing is lost.

Release 1.1.0 and later have a `SHA256SUMS` file; 1.0.0 has only the APK. To check a download on a computer:

```bash
sha256sum questify.apk   # compare with the line in SHA256SUMS on the release page
```

## Releases

| Version | Date | Notes |
| --- | --- | --- |
| [2.1.2](https://github.com/vassiljevnikita-sudo/questify-releases/releases/tag/v2.1.2) | 2 Jan 2027 | The city has one close view, the completion message lost its half filled bar |
| [2.1.1](https://github.com/vassiljevnikita-sudo/questify-releases/releases/tag/v2.1.1) | 1 Jan 2027 | Hall of fame after each month, the project bonus comes at completion, the city train no longer jumps, less battery use |
| [2.1.0](https://github.com/vassiljevnikita-sudo/questify-releases/releases/tag/v2.1.0) | 31 Dec 2026 | New name Quest Engine and a locomotive icon in every look, a train in the city, projects can be completed from their list |
| [2.0.3](https://github.com/vassiljevnikita-sudo/questify-releases/releases/tag/v2.0.3) | 30 Dec 2026 | Many tasks ticked off in a row are sent together, far less data, completing a project always pays its full bonus, translucent widget rows |
| [2.0.2](https://github.com/vassiljevnikita-sudo/questify-releases/releases/tag/v2.0.2) | 30 Dec 2026 | Taps show their result at once, far fewer requests, archived quests and projects can be restored |
| [2.0.1](https://github.com/vassiljevnikita-sudo/questify-releases/releases/tag/v2.0.1) | 30 Dec 2026 | Fixes for offline changes in two browser tabs, sign-out during a save, and reminders with more than 400 open tasks |
| [2.0.0](https://github.com/vassiljevnikita-sudo/questify-releases/releases/tag/v2.0.0) | 30 Dec 2026 | Shop and Taler, season pass as a map with 30 tiers, city with friends, shared quests, daily chest, home-screen widget |
| [1.2.0](https://github.com/vassiljevnikita-sudo/questify-releases/releases/tag/v1.2.0) | 20 Nov 2026 | Reminders on Android, updates inside the app, kept drafts |
| [1.1.0](https://github.com/vassiljevnikita-sudo/questify-releases/releases/tag/v1.1.0) | 19 Oct 2026 | Expo SDK 57, four looks, collection and cosmetics, reusable friend invites |
| [1.0.0](https://github.com/vassiljevnikita-sudo/questify-releases/releases/tag/v1.0.0) | 19 Oct 2026 | First public Android build |

## More screens

<p>
  <img src="docs/screenshots/05-looks.png" alt="The four looks: Arena, Bonbon, Sternenstaub, Classic" width="300">
  <img src="docs/screenshots/06-web-sign-in.png" alt="Sign-in page of the web app" width="200">
</p>

Left: the same start screen in the four looks (Arena, Bonbon, Sternenstaub, Classic). Right: the web app's sign-in page.

## Contact

vassiljev.nikita@gmail.com · [Impressum](https://mastertasker.expo.app/website/5/impressum.html) · [Datenschutz](https://mastertasker.expo.app/website/5/datenschutz.html)
