---
name: spencer-app-style
description: Spencer's house design standard for every app Spencer builds (iOS/SwiftUI, Expo/React Native, and logged-in web apps/dashboards such as UTern, Perch, Budtender, ThreadFit, BallotWatch iOS, openStudy, voiceTrivia). Load BEFORE designing, styling, redesigning or reviewing any app screen, onboarding, chat UI, tab bar, app icon or dashboard. Builds on spencer-web-style, which must be loaded too.
---

# Spencer's App Style

**Read [`ABOUT.md`](../ABOUT.md) first** (who Spencer is, the products, mascots and why these rules exist).

**Load `spencer-web-style` first. Every rule there applies to apps too** (bans, color, type, pills, Title Case, 16px minimum, no lines as separators, no arrows in buttons, transparent logos, assistant, consistency, preview-first, check-before-showing). This file adds the app-specific rules and wins where the two differ (notably: apps also offer a dark mode, which the person turns on).

**Make each screen as simple to understand and use as possible.** Ask one clear question at a time. Accept extra details the person gives freely. Keep the answer and its action together. Let people review or correct earlier answers without making them read a second version of what they are typing.

**The feel in one line:** a polished, native-feeling app with the website's brand: as few screens as possible, a named character to talk to, one clear action per screen, instant feedback on every tap, and a dark mode that looks as good as light when someone turns it on.

Quality bar, in Spencer's words: *"like Triumph or any other app that's been designed and looks really good."*

---

## 1. Structure

- **As few screens as possible.** Fold features into the chat or the main screen before adding a page. Cut any page that isn't clearly useful ("The nav pages aren't very useful... keep it to chat features"). Each feature gets one or two buttons or a chat entry point, not a new section.
- **Navigation depends on the concept.** Decide per app and say why:
  - Assistant-led apps (Perch, ThreadFit): the chat is the home screen; secondary actions live in the chat's `+` menu or as starter prompts. No tab bar.
  - Content/social apps (Budtender): a tab bar of 3–5 tabs, each earning its place, in a locked order (e.g. Feed, Strains, My list, Search, Profile).
  - Never more than 5 tabs. Tab labels are plain words with outline icons.
- **Settings and profile open as a sheet** (pop-up over the current screen), never a separate full page. Sheets over stacked pages everywhere.
- **Never state the obvious** (Spencer, 2026-12-21). Let the controls and labels do their job. For example, go straight from sign-in providers to the email field. Keep accessibility labels, requirements, disclosures and useful recovery steps.
- **Sign in or sign up first** (Spencer, 2026-12-21). The public website can have a landing page. The app never does. On a signed-out launch, show the actual authentication form with both sign-in and sign-up available immediately. Keep onboarding, previews, sample data, navigation and product screens behind authentication. No guest or skip path. This applies to native and web apps.
- Restore a valid session directly into the product. While checking a saved session, keep product content hidden. If the check fails offline, offer retry or sign-in. Sign-out and expired sessions return to authentication. A deep link must pass the same check before showing its destination.
- **Signed in is its own portal, on every platform** (Spencer, 2026-12-27: "I shouldn't see the nav anymore ... That shouldn't happen on any platform either."). The website's nav and footer never appear on a signed-in screen. The profile picture at the top right opens a panel with the person's profile info, settings and every account option. The rail or tab bar fits whole on the smallest screen, with long names and larger text, and never covers the page's last button. Full rule: web 5f.
- **Stats, ranks and friends** (Spencer, 2026-12-27: "The stats, we need to make clearer to see"). One big number first, plain words for every number, one time switch, ranks that always show people, and who to follow right below the invite. Full rule: web 5g.
- **App-native feel, website brand.** Same colors, font, mascot and voice as the website, but native patterns: sheets, tab bars, swipe gestures, pull to refresh, haptics, system share sheet. It should not look like the website squeezed onto a phone.

## 2. Onboarding and sign-up

- **Fewest fields possible.** Sign-up is email + password (add name or birthday only when the product truly needs it, e.g. age-gated). Google/Apple sign-in above email. No extra profile questions at sign-up.
- **Onboarding is a conversation with the character.** One question at a time; the person picks or types a quick answer (Yes / No, or 2–4 choices) and it becomes their reply (see section 4). 5 steps max.
- Ask each personal preference once here (style goals, allergy profile, voice on/off, price range), then never ask again; it's editable in the settings sheet.
- **Type it once, saved everywhere** (Spencer, 2026-12-05: "It should all be something that saves."). Onboarding and profile answers (name, phone, website, LinkedIn, preferences) save to the person's account and show up filled in on the website, the app and the desktop app. Never ask for them again on another platform.
- Every step is skippable only if the app works without it. No "Skip this step" buttons on core steps; offer a better action instead ("Show me another").

## 3. The character (assistant)

- **Every app has a named character** with a real personality (Birdee, Pip, Budzy, Sherlock), drawn as the brand's own mascot. Never an orb, blob, generic sparkle, or a photo-real person.
- Small personality moments are welcome and on-brand (Budzy's replies drifting off as smoke). One or two, not everywhere.
- **The app icon is the mascot**, transparent and tightly cropped in the source art, no added frame or colored square beyond what the platform requires.
- In web apps and dashboards, the character sits bottom-right as a small round face (see web rules). It starts closed: pressing it opens the chat, and nothing opens it for the person (Spencer, 2026-12-24). Where the app shows agents, jobs or threads, this one bot controls them; there is no second chat panel, and none at the top right.

## 4. Chat UI

- The chat bar looks natural and quiet: one text field, a send pill, at most one `+` for attachments/scan. No voice button unless the user turned voice on in onboarding.
- **The chat bar is the best-made thing on the screen** (Spencer, 2026-12-05: "Make the chat bar way easier to read and use."). It is easy to read (16px+ text, strong contrast) and easy to use, moves smoothly as it grows with the text and as a message sends, and looks like the website's chat bar. Quiet means few controls, never plain.
- Messages are readable and consistent: 16px+ text, comfortable bubble width, nothing flattened, squished or out of proportion, the same layout every time.
- Links inside replies are plain text. Tapping one opens that exact item (job, strain, product), with similar items listed below it. Primary action on that item first (e.g. Apply), secondary after.
- Rich results (cards for jobs, products, places) use one standard card format everywhere in the chat.
- **Chat choices are replies** (Spencer, 2026-12-17: "Have that just be options that the user can respond with in the chat, as Claude gives options"). Choices in a chat, starter prompts included, are clear answers the person can pick or type, the way Claude offers options, and the pick becomes their reply. Never a loose row of buttons that reads like text, and never pill tags.
- Loading lives inline next to the message: the character's own loading animation plus short steps that get checkmarks, shown once.

## 5. Feel, motion and feedback

- **Every tap gets instant feedback.** Loading appears the moment something is tapped. Confirmations slide down as a short banner ("Moved to Saved"). Correct answers get a checkmark. Light haptic on primary actions, success and errors. No dead taps, no silent failures.
- **Great transitions everywhere:** native push/sheet transitions, smooth list insertions, shared-element or zoom transitions into detail views. Spring animations are fine in apps when they are subtle (no visible bounce overshoot).
- **One signature moment per app** that makes it memorable (Budtender's zoom from the phone into the bud as THC/CBD/terpenes light up). Polished and fast, never blocking.
- Respect Reduce Motion (cross-fade instead).

## 6. Screens and content

- **One clear primary action per screen.** Remove every option that isn't needed (an extra "Symptoms" button, a voice button, "Skip this step").
- **Not everything at once** (Spencer, 2026-12-27: "there's still way too much going on here"). When a screen feels overwhelming, show what matters now. Let people open the remaining details when needed.
- **Images at the right size and accurate.** Thumbnails sized so several fit on screen, never oversized. Images must actually show the thing (the right product, the right style), with no text baked into images and no zooming in on the wrong detail. As realistic as possible.
- **Never show the same thing twice:** no repeated items in a feed or recommendations, and vary formats (openStudy questions mix concepts, not always fill-in-the-blank).
- **Feeds look like real posts** in one standard format (who, what, the item, the reaction). When the feed is empty, show clearly labeled preview posts, never fake ones presented as real.
- Lists use settings-style rows: small label over a 16px+ value, separated by space, not lines.
- Empty states are specific to the screen and point to the one next action.
- **Never an empty screen over data you have.** If a filter or a goal leaves nothing, show the nearest things that do exist and say plainly why they are a weak match. "Found 6, none close" over a blank page is a bug.
- **Tools sit above the work.** Whatever a person needs to start (drawing tools, the run button, the composer) is in view without scrolling, and the canvas or editor fits the window. A blank box with its tools below the fold reads as broken.
- **One continuous nav.** A rail or tab bar of five or fewer items is one list. No "More" disclosure and no gap that splits it in two.

## 7. Gamification: per app

Decide per app and state the choice in the project's DESIGN.md. When an app uses it (Budtender, voiceTrivia), keep it simple: checkmarks, rankings, lists that fill up, satisfying feedback. When it doesn't (UTern, BookSaver), no streaks, points, badges, confetti or party emoji. Never gamify by default.

## 8. Dark mode: offered, never the default

White is the standard background (Spencer, 2026-11-07: "keep the standard background white not black"). Every app opens light, even when the phone or computer is in dark mode. Every app still ships a designed dark mode that the person turns on in the settings sheet. It is designed, not inverted.

```css
/* light: use the spencer-web-style tokens */
:root[data-theme="dark"], .dark {
  --bg: #0E0E10;
  --surface: #17171A;       /* cards, sheets */
  --surface-dim: #1F1F23;   /* inputs, hover, segmented controls */
  --card-edge: #2A2A2F;     /* a raised surface's own outline only */

  --ink: #F2F2EF;           /* text + primary buttons (button text is --bg) */
  --ink-2: #B4B2AC;
  --ink-3: #8C8A84;         /* lightest text grey, AA on --bg */

  --accent: var(--ink);     /* or the brand accent, lifted for dark (e.g. blue #2563EB -> #60A5FA, gold #b8860b -> #d4b46a) */
  --ok: #4CC38A; --warn: #F5A524; --bad: #F2555A;
}
```

- Same token names in both themes; components never hardcode colors. In SwiftUI, every color lives in the asset catalog with Any + Dark appearances (or one `Theme.swift`), never inline `Color(red:...)`.
- Depth in dark comes from lighter surfaces, not shadows. No pure `#000` backgrounds, no pure `#FFF` text.
- Check every screen in both themes: AA contrast, mascot and images readable, no invisible borders or icons, accent still legible.

## 9. Platform specifics

- **iOS/SwiftUI:** use the project font (Geist/Satoshi bundled) with Dynamic Type support; SF Symbols in regular/outline weights; 44pt minimum tap targets; respect safe areas; native sheets with `.presentationDetents`; haptics via `sensoryFeedback`.
- **Expo/React Native:** same tokens in one theme file, dark mode from the settings choice, not `useColorScheme` alone, native stack and sheet navigation, expo-haptics.
- **Web apps and dashboards:** follow spencer-web-style fully, plus this file's structure, chat, feedback and dark-mode rules.

## 10. Business / enterprise apps

Professional and minimal. Pipelines (candidates, tips, orders) use a board with columns (e.g. Sourced, Interviewing, Offer) that open into detail sheets. Information as settings-style rows, not boxes. Same brand, calmer: no signature animations, no gamification.

**List views and a path (2026-11-11, "design it like Salesforce").** Records a person scans (roles, people, orders) are table rows under plain sentence-case column headings, with the pipeline as number columns read down the page, 13 to 14px, tabular numbers, a hairline between rows. The name in the first column opens the record. An open record shows one path across the top: every stage with its count, stages passed in the light accent, the furthest stage reached in the solid accent. On a phone the number columns drop and the path wraps. This is a restrained pass on the existing platform, never a rebuild.

## 11. Shipping

- When a build is ready, open it in the iOS Simulator for Spencer, then offer TestFlight to Spencer's phone (team ID in global CLAUDE.md).
- Screenshot every changed screen in light and dark at iPhone SE and iPhone Pro Max sizes before reporting done; fix overlap, crowding, clipping and off-center items first.

## 12. App pre-ship checklist

All of the spencer-web-style checklist that applies, plus:

- [ ] The first screen works without an example. A person can answer, correct a mistake and continue without instructions.
- [ ] Remove any line that simply narrates the screen. Check both sign-in and sign-up forms for redundant captions.
- [ ] Fewest screens; every tab/page clearly useful; nav choice (chat-only vs tabs) justified by the concept.
- [ ] Signed in, no screen shows the website's nav or footer; the profile picture at the top right opens the account panel; the rail or tab bar fits at every size (web 5f).
- [ ] Stats, ranks and friends follow web 5g.
- [ ] Settings and profile are sheets.
- [ ] Test a fresh install, sign-out, expired credentials and a signed-out deep link. Sign in and Sign up come first without a flash of product content, landing page, guest preview or tabs. A valid session goes straight into the app.
- [ ] Sign-up is minimal; onboarding is a one-question-at-a-time chat, 5 steps max; answers save to the account and show up on every platform.
- [ ] Create account opens a popup with the actual terms of service and privacy statement, a scroll to bottom button, then Agree; the account is made after they agree.
- [ ] Named character present; app icon is the mascot with no added background.
- [ ] Chat bar quiet but polished: easy to read, smooth, and like the website's; messages consistent and unsquished; links open the exact item.
- [ ] Chat choices are answers the person can pick or type, and the pick becomes their reply; no loose row of buttons that reads like text.
- [ ] Every tap has instant visual (and haptic) feedback; loading shows checkmarked steps once.
- [ ] One primary action per screen; no unneeded options.
- [ ] No screen feels overwhelming: it shows what matters now, and the remaining details open when needed.
- [ ] Images correctly sized, accurate, realistic; nothing repeated in feeds/recommendations.
- [ ] Gamification choice recorded in DESIGN.md and followed.
- [ ] Opens light (white) even on a device in dark mode; dark mode designed, offered in settings, and checked on every screen.
- [ ] Opened in the simulator for Spencer.
