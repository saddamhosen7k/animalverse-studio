# ANIMALVERSE STUDIO

A static cinematic animal story and Image-to-Video prompt production workspace. The studio creates per-scene opening-frame image prompts and integrated I2V + audio commands; the generated still is attached manually in the external video tool.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The included workflow `.github/workflows/pages.yml` deploys the site automatically after pushes to `main`.
4. Open the Actions tab and wait for **Deploy ANIMALVERSE STUDIO to GitHub Pages** to finish successfully.

Expected URL: https://saddamhosen7k.github.io/animalverse-studio/

## Included

- Long Video and Short Video modes.
- Story command builder and scene-by-scene opening-frame image prompt plus Image-to-Video + audio command builder.
- Text-only Character, Voice, and Location libraries with stable IDs.
- Master identity, outfit, voice, location, prop, camera, continuity, realism and output locks.
- Previous-scene continuity notes and final-frame handoff fields.
- Copy prompt, TXT download, JSON project export, and browser-local autosave.
- Responsive two-column workspace; story/scenes on the left and libraries/locks on the right.

## Important

This studio does not generate images or upload scene images. Each scene stores its own image prompt and video prompt; generate the opening-frame still externally, then attach that exact still manually as frame 0 when running the matching scene in Google Flow/Veo or PixVerse. The I2V command requires the supplied still, preserves its composition and visible state, and forbids a Text-to-Video fallback. Character identity, lip-sync and voice consistency still depend on the external video/TTS model and its reference-conditioning capabilities.

Project autosave is local to the current browser. Export JSON backups regularly.

Deployment note: If the first deployment reports that Pages is not configured, open **Settings → Pages**, select **GitHub Actions**, then rerun the Pages workflow from the **Actions** tab.

## Character Library change control

- The Character Manager and Master Log are read-only; users do not need to manually add, edit, or delete profiles.
- ChatGPT is the change-control assistant. It must identify the exact profile and proposed changes, explain continuity impact, and obtain explicit approval before modifying permanent canon.
- Approved permanent Character, Voice, and Location changes are made in the source-controlled Master Library and reach the live page only after the GitHub Pages deployment succeeds.
- Permanent IDs are never silently changed or reused. Destructive deletion requires explicit confirmation; retiring a profile is preferred when existing stories may reference it.
- This GitHub Pages app has no live ChatGPT write API. Changes are committed and deployed through the connected repository, not written directly into an open browser session.

## Permanent UI lock

- The current published UI is the approved baseline and is frozen.
- Do not change the layout, visual styling, labels, navigation, controls, responsive behavior, or save/backup workflow without the owner's explicit approval.
- Internal fixes are allowed only when they preserve the visible UI and existing user data.
- Before any future update, follow the protected areas and safety checklist in [UI_LOCK.md](./UI_LOCK.md).
- This is a source-controlled change-control policy, not a technical barrier against repository administrators editing the source.
