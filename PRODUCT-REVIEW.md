# Good Gut · staging review

## Scope
- Dependent diaries: create by nickname, switch between diaries, isolate logs, trends and CSV export. Existing entries without a profile ID remain in Me.
- Multiple food / medicine items: add rows in the same form; shared date, time and notes, separate entries with individual portions or amounts.
- App icon: illustrated warm cream and brown smiling mark; SVG favicon and 180px Apple touch icon.
- First launch opens a blank personal diary; the sample is available from Me.
- Keep existing illustrations, palette, mobile layout, navigation, poop CTA and check-ins.

## Preview
Open this branch in a GitHub Codespace. Open the forwarded port 8000 in the Ports tab. If the server has not started, run `python -m http.server 8000 --bind 0.0.0.0` in its terminal. Keep the port private. Use synthetic data only. Stop the Codespace when done to avoid usage charges. Preview and production use separate local storage keys.

## Verification
JavaScript syntax and 12 simulated-browser checks passed: legacy data, empty dependent, batch food, batch medicine, check-in, diary isolation, sample isolation, return from sample, edit, original views, batch controls, persistence.
Actual mobile layout, tap flows, export download, and home-screen installation still need browser/device verification.

## Owner review
- [ ] New diary and profile switching
- [ ] Multi-item food and medicine, remove row, edit/delete individual entry
- [ ] Poop, water, symptoms, check-ins, calendar and trends still work
- [ ] Home-screen icon on iPhone
- [ ] Owner explicitly approves production release

Do not merge or deploy without explicit approval. Do not record personal health information in this public repository.
