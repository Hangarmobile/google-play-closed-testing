# Testing on a real tablet during your Google Play closed test

Passing Google Play's closed testing rule requires **12 opted-in testers for 14 consecutive days**. Testing on 12 phones checks that box — but if every tester uses a similar mid-range phone, you miss an entire category of real-world bugs: **large screens and tablets**.

Adding at least one real Android tablet to your test matrix catches layout, rotation, and Play Store large-screen quality issues before you apply for production access.

## Why 12 phones alone are not enough

Google Play actively checks **large-screen app quality** for tablets and foldables. Apps that break in landscape mode, stretch a phone layout across a 10-inch screen, or clip buttons on tablets can receive lower Play Store visibility warnings on large-screen devices — and generate 1-star reviews right after launch.

On real hardware, a tablet immediately exposes issues that look fine on a 6-inch phone:

- **Forced portrait or broken rotation**: screens that reset state, lose form input, or crash when rotated to landscape.
- **Over-stretched layouts**: full-width buttons, distorted images, or unreadable single-column text spanning the whole width.
- **Clipped dialogs and bottom sheets**: modals sized with fixed pixel heights that hide confirmation buttons when the on-screen keyboard opens.
- **Navigation bars and touch targets**: bottom tabs crowded or misaligned on wider viewports.
- **Camera, sensors, and hardware assumptions**: crashes when an app assumes a SIM card, rear flash, or phone-only feature exists on a Wi-Fi tablet.

## Practical tablet checklist (before applying for production)

Run through these checks on at least one physical Android tablet during your 14-day closed test:

- [ ] Launch the app in **both portrait and landscape** orientations and rotate mid-screen (especially on login, onboarding, and forms).
- [ ] Open the on-screen keyboard on every text input and verify the submit button stays reachable.
- [ ] Check all dialogs, pop-ups, and bottom sheets for clipped text or hidden action buttons.
- [ ] Verify images, cards, and lists keep clean proportions instead of stretching edge to edge.
- [ ] Test permissions and hardware flows (camera, files, notifications) on a Wi-Fi-only tablet.
- [ ] Check Android vitals and Play Console pre-launch reports for any large-screen warnings.

## How to build a balanced device mix

Instead of 12 testers on identical phones, aim for variety across your closed test:

| Dimension | Why it matters |
|---|---|
| **Multiple brands** (Samsung, Xiaomi, Pixel, OnePlus, etc.) | OEM skins (One UI, HyperOS/MIUI) kill background tasks and handle permissions differently |
| **Older and newer Android versions** | Catches scoped storage, notification permissions (Android 13+), and edge-to-edge UI changes (Android 15+) |
| **Budget and mid-range phones** | Exposes slow cold starts, memory pressure, and ANRs you never see on a flagship dev phone |
| **At least 1 physical tablet** | Catches landscape, rotation, density, and large-screen layout bugs before release |

## Further reading

- [How to test an Android app on a tablet for Google Play](https://playtesterhub.com/en/test-android-app-on-tablet-google-play)
- [Which Android devices to test your app on](https://playtesterhub.com/en/which-android-devices-to-test-your-app)
- Official docs: [Android large screen app quality guidelines](https://developer.android.com/docs/quality-guidelines/large-screen-app-quality)

---

Back to [README](README.md) · En français : [Tester sur tablette](fr/TEST-TABLETTE.md)
