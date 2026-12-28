# Quality Rules: download missing movies and episodes without replacing existing copies

Proposal for discussion, not a shipped setting. The first three sections are a draft for the upstream feature request.

## What you would like

Add **Allow automatic upgrades** to each movie and show Quality Rule. When off, keep searching for missing movies and episodes, but do not automatically replace a file that already fills that Version's slot. Leave quality choices, scoring, language preferences and the Good enough target intact. Let the owner switch upgrades back on without rebuilding the rule.

I would like to implement this if the scope fits. Should the switch also block automatic language corrections and PROPER or REPACK releases? I propose blocking both, while keeping an explicit manual replacement possible. This is intentionally stricter than Radarr and Sonarr for revision upgrades.

## Why it would help you

A library can contain older 720p episodes or locally converted files that score below the current target. I want a new episode to meet today's 1080p requirements without replacing yesterday's copy. Lowering the cutoff or removing a format penalty changes what the rule means. Being below the target and having permission to replace a file are separate decisions.

## How you do it today

Radarr and Sonarr expose `upgradeAllowed` per profile. HolyArrs reads it, but currently translates `false` into the first allowed quality and minimum points. A lower-quality file can still fall below that threshold. The compatibility API also reports `true` for saved profiles. Turning off all automatic downloads stops missing items too. Turning off nightly upgrades does not exclude feed matches. Protecting individual files is stronger than needed and requires managing each file.

Related: [profile import](https://github.com/HolyArrs/HolyArrs/issues/291), [automatic downloads](https://github.com/HolyArrs/HolyArrs/issues/1501), [cutoff versus points](https://github.com/HolyArrs/HolyArrs/pull/2678#issuecomment-7993284520) and [language upgrades](https://github.com/HolyArrs/HolyArrs/pull/2797). This proposal does not change how a file scores.

---

## Reproduction and acceptance cases

Use an isolated config, a disposable library, a fake indexer and a recording downloader. No real services are needed. Seed a movie and a two-episode show with a rule that allows only 1080p WEB and Blu-ray, minimum score 0, target 1080p WEB and a negative score for a matching format. Keep the titles and both episodes monitored. Give the movie a 1080p file with negative points and episode 1 a 720p file. Leave episode 2 empty. Check that the enabled control actually chooses a better release before testing the disabled case.

| Test with upgrades off | Expected result |
| --- | --- |
| Feed offers a better score at the movie's current quality | No automatic grab, even if the score exceeds the minimum gain. |
| Nightly search offers 1080p for episode 1 | No automatic upgrade job for the occupied slot. |
| Feed offers 1080p for episode 2 | Eligible under the unchanged rule. A 720p candidate still fails. |
| A second Version is empty | The file in the first Version does not block the empty one. |
| Season pack contains both episodes | Never replace episode 1. Decline the pack if the importer cannot safely isolate episode 2. |
| One existing file covers multiple episodes | No partial replacement or lost association. |
| File disappears from disk | Respect existing missing-file recovery settings. An absent path alone does not grant permission. |
| Rule changes after selection or during download | Recheck before dispatch and import. Preserve the existing file and send conflicts to review. |
| Manual search and explicit replacement | Show candidates and require explicit confirmation. Never override protected or look-only copies. |
| Toggle off, restart, then toggle on | Recalculate upgrade eligibility in both directions. Keep monitoring, ownership, scores, thresholds and files unchanged. |
| Old stored rule or API payload omits the switch | Preserve previous behavior for stored rules; an omitted edit must not reset an explicit false. |
| Import or compatibility API round trip | Preserve true and false, the original cutoff and the original format score independently. |

## Proposed boundaries for maintainer review

- **State:** add an optional `upgrades_allowed` in `mediafiles.PickRulesBody`. Absent means legacy behavior, not false. Never guess a disabled setting from an existing cutoff: earlier imports discarded that information. Limit the first change to movies and shows, not music.
- **Decision:** centralize eligibility in `mediafiles`. Keep the quality assessment independent. A monitored existing copy can be below target without entering `better_wanted`. Apply the decision to feed, scheduled and bulk searches, release policy overrides, retries, queued grabs and import. A manual search alone is not consent to replace.
- **Compatibility:** preserve explicit `upgradeAllowed` in `migrate` and `arrapi`; stop rewriting cutoffs to encode permission in `library/oldapp_rules.go`. Keep existing profile editing restrictions. Decide how to treat missing fields on old external payloads before changing import defaults.
- **UI:** add the switch in the Quality Rule editor, with English messages and a hint explaining that missing items are still sought. Keep scoring controls available. Test saving, reloading and restoring the previous setting.
- **Verification:** cover the decision in Go, then run the same fixtures through search and import. Assert downloader calls, slot state, file IDs, paths and hashes. Run the editor browser tests and the project's required checks before submission.

Open decisions: revision and language exceptions, how to present held upgrades when a rule is switched off, and whether upstream prefers a stricter missing-only mode or exact compatibility with the old apps. No change to global download settings, cleanup policies or user permissions is proposed.
