# Firebase Test Lab vs Google Play closed testing (12 testers, 14 days)

**Short answer: no.** Running tests on Firebase Test Lab does **not** count toward Google Play's requirement of **12 opted-in testers for 14 consecutive days**.

Developers often confuse the two because both are made by Google and both run on Android devices. They solve completely different problems.

## Side-by-side comparison

| Criteria | Firebase Test Lab | Google Play closed testing |
|---|---|---|
| **Counts for the 12 testers / 14 days rule?** | **No** | **Yes** (mandatory for personal accounts created after Nov 13, 2023) |
| **Who runs the app?** | Automated Robo crawler or instrumentation scripts | Real people with personal Google accounts opted in via the closed track link |
| **Duration** | Minutes per test run | 14 continuous days of active opt-in |
| **What it catches best** | Startup crashes, Espresso/UI regressions, device-matrix compatibility checks in CI | Real user flows, confusing UX, login/payment friction, update regressions, real feedback for the Play Console production form |
| **Helps answer the Play Console production form?** | Only indirectly (crash metrics) | Directly — Google asks how you recruited testers, what feedback they gave, and what you changed |

## Why Firebase Test Lab cannot replace closed testers

To unlock the **Apply for production** button on a new personal developer account, Play Console checks that:

1. At least **12 real Google accounts** opted into your **closed testing track** via the official opt-in link.
2. Those accounts stayed opted in continuously for **14 days**.
3. Real engagement happened and you can describe real tester feedback and updates in the production access form.

Firebase Test Lab spins up ephemeral cloud devices for automated runs. Those devices never opt in to your closed track with persistent Google accounts, so your Play Console tester counter stays at **0**.

## How to use both together

The cleanest workflow for an indie Android developer:

1. **Before uploading to Play Console**: run a quick Firebase Test Lab Robo test (or Play Console's built-in Pre-launch report) to catch instant startup crashes, missing permissions, and fatal exceptions.
2. **For the 14-day closed test**: get at least 12 real testers (aim for 14–15 if self-recruiting) on varied physical phones — ideally plus a real tablet — to use the app over 14 days, report real issues, and verify your fixes on updated builds.
3. **Before applying for production**: check Android vitals, ship at least one build addressing tester feedback, and write specific answers in [PRODUCTION-ACCESS.md](PRODUCTION-ACCESS.md).

## Further reading

- [Firebase Test Lab vs Google Play closed testing (detailed guide)](https://playtesterhub.com/en/guides/firebase-test-lab-vs-closed-testing)
- [Google Play 12 testers guide (14-day rule explained)](https://playtesterhub.com/en/google-play-12-testers-guide)
- Official docs: [App testing requirements for new personal developer accounts](https://support.google.com/googleplay/android-developer/answer/14151465) · [Firebase Test Lab](https://firebase.google.com/docs/test-lab)

---

Back to [README](README.md) · En français : [Firebase Test Lab vs test fermé](fr/FIREBASE-TEST-LAB-VS-TEST-FERME.md)
