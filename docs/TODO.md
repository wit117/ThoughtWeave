# ThoughtWeave – TODO

Open tasks. Remove an item (or move it to CLAUDE.md as a decision) once it is done.

## Legal (provider details filled 2026-11-25: wit117, axiswit117@gmail.com, Republic of Korea)
- [ ] **AI agreement legal review.** Both agreement assets now name the provider, contact and governing law and
      describe voice input (section 3). After review, remove `STATUS: DRAFT` and the "not reviewed" sentence from
      both, update `AgreementFlowTest` (it expects the DRAFT marker), and bump `CURRENT_AGREEMENT_VERSION` only if
      anyone outside testing accepted version 1.
- [ ] **Privacy policy.** Draft in `docs/legal/privacy-policy.md` (English and Korean). Review it with the agreement,
      fill in the effective date, publish it at a public URL and enter that URL in Play Console.
- [ ] **Play Data safety form.** No data collected or shared: memos, schedules and audio stay on the phone. Check
      Play's current guidance on Android Auto Backup (`allowBackup="true"`, memos included) before submitting.

## Play Console testing (after the legal items)
- [ ] **Internal testing track.** Local testing turns fast-follow into on-demand, so test on Play: download after
      install without opening the app, opening during the download, mobile data (`WAITING_FOR_WIFI`, confirmation
      dialog), and an app update over an older version.
- [ ] **Phones below the RAM minimum.** Play downloads fast-follow packs on every device, so phones under
      `MIN_TOTAL_RAM_BYTES` still get the 584 MB model they cannot use. Decide between Play device targeting (AGP 8.10+,
      `android.experimental.enableDeviceTargetingConfigApi`; verify before use) and removing the pack in the app.

## Exhibition panel (`docs/05_캡스톤디자인_전시회_판넬_ThoughtWeave.pptx`)
Built from `docs/05_캡스톤디자인_전시회_판넬.pptx` (2026-11-18). Screens are Korean emulator captures of sample
memos and schedules seeded into the database; diagrams are PowerPoint shapes. Updated 2026-11-25 with the team
photo (`docs/images/20261125_103559.jpg`), the S02-C fact check, the 6 GB RAM requirement and the S23 Ultra timings.
The filled panel and the photo are gitignored and kept only locally (user decision, 2026-11-25); the panel commit
of 2026-11-18 (45bbce7, no photo) stays in history.
- [ ] **Keep in sync.** Retake the S01–S04 captures after the UI rework, and update the test count (244 on
      2026-11-25), the benchmark figure (188/209 facts) and the timings (CLAUDE.md, Inference) if they change.

## UI (added 2026-11-18)
- [ ] **UI rework.** Rework the screens' look and layout (scope to be decided with the user before starting).
