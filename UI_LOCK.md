# ANIMALVERSE STUDIO — UI LOCK
UI LOCK ID: AVS-UI-LOCK-001
BASELINE: Current published layout and visual design on the main branch
STATUS: LOCKED

## Protected UI
The following are frozen and must not be redesigned, rearranged, renamed, removed, or restyled without the owner's explicit approval:

- Overall page structure, header, branding, status indicators and navigation.
- Story and Scenes tabs, mode selector, episode/short selector and workflow order.
- Story input, scene breakdown input, build controls and scene editor.
- Scene list, prompt editor, character/voice/location libraries and master-lock area.
- Save, autosave, backup, restore and reset controls.
- Typography, colors, spacing, borders, panel treatments, buttons, icons and visual hierarchy.
- Desktop, tablet and mobile responsive breakpoints and layouts.
- Existing URL hash navigation, browser-local workspace persistence and saved UI position.

## Allowed changes without UI approval
Only internal bug fixes that do not change visible layout, labels, styling, navigation, interaction flow or stored user data. Security, accessibility and compatibility fixes must preserve the current appearance and workflow wherever practical.

## Changes requiring explicit approval
Any visual redesign, new or removed UI section, changed control, changed label, altered workflow, changed responsive behavior, or change to persistence/backup behavior. Ask before making such a change; do not infer approval from a general request to update the app.

## Update safety checklist
1. Read this file before editing the application.
2. Preserve all existing IDs, control hooks, local-storage keys, backup structure and URL navigation unless the owner explicitly approves a migration.
3. Keep current desktop and mobile layout behavior.
4. Do not replace or clear user workspace data during deployment.
5. Test Story and Scenes views, mode switching, scene selection, prompt editing/copying, autosave, JSON export/restore, and mobile layout.
6. Update this lock document only when the owner explicitly approves a new UI baseline.

## Important limitation
This is a source-controlled change-control lock, not a technical access-control barrier. GitHub repository administrators can still edit files. The live website cannot prevent a future source-code change; this document makes the approved baseline and required approval explicit.
