# Field Relay: rebuild around the reconciliation operator

The target user is an operations analyst comparing the latest partner export against yesterday's trusted export. The current tool has useful mechanics but looks and reads like a generic portfolio demo. Make the real work the default experience.

## Product decisions
- Start directly in an editable reconciliation workspace, with a compact input strip, real column mapping and exception count. Avoid a decorative landing hero occupying the first viewport.
- Use a persistent master/detail exception layout: keyboard navigable list, change category, ID, changed field, previous/current value, review state. Keep a consistent table density and focus ring.
- Provide a review queue with saved dispositions and a useful handoff report. Make exact row evidence accessible without requiring a modal for every action.
- Use sample exports that look like realistic messy operational data: partial shipments, currency/quantity formats, repeated IDs, reordered columns, blanks and harmless formatting differences. Label all sample data synthetic. Never imply actual customer use.
- Give the separate delivery lab a clear link and dedicated narrative; never suggest the browser CSV comparison actually dispatches orders.
- Make the failure/recovery case the engineering centerpiece: lost acknowledgement, stable identity, persisted state, bounded retries, reconciliation, manual hold. Show actual recorded local evidence, not invented traces.

## Acceptance checks before merge
1. Fresh visitor can load a sample, find a changed quantity, inspect both rows, save a review and export in under three minutes in an observed usability test; report observed results, not invented scores.
2. Imported files work without outbound transmission; verify existing limits and duplicate/blank ID cases.
3. No change to delivery approval semantics or idempotency without new regression tests.
4. Run existing npm QA, keyboard/accessibility checks, and 390px/768px/1440px browser screenshots. Compare the old and new UI. No claims of passed checks until actually run.
5. Ask two real users to attempt the workflow; capture feedback and iterate rather than fabricate personas or adoption.

## Stage 1
Task-specific wording in the existing workspace. The substantial layout and workflow work remains a separate implementation stage.
