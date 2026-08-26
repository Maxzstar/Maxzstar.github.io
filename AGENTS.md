# AGENTS.md - The Cookie Factory Website

Universal agent guide and project memory for this repository.

This file is the shared project guide for future Codex/agent work. Keep it up to
date when we discover important problems, decisions, rules, workflows, or
release notes for the project.

## How Tools Find This File

- This `AGENTS.md` lives in the repository root and applies to the whole project.
- If a future subfolder gets its own `AGENTS.md`, the more specific file should
  override root-level instructions for that subfolder.
- Agents should read this file before making project changes.
- When something important is learned during work, add it here before finishing.
- Never store passwords, tokens, private keys, session cookies, or other secrets
  in this file.

## Documents (Where Things Live)

- `index.html` - public website for The Cookie Factory.
- `styles.css` - all visual styling for the public site and owner tool.
- `script.js` - build download state and public patch note rendering.
- `data/patch-notes.js` - public patch notes feed.
- `owner.html` - owner patch note composer page.
- `owner.js` - owner composer logic.
- `assets/` - website images and icons.
- `assets/cookie-factory-hero.png` - current generated hero image.
- `assets/collapsed-storage.jpg`, `assets/pipe-corridor.jpg`, and
  `assets/ventilation-passage.jpg` - current gameplay/media screenshots.
- `assets/website-preview.png` - generated screenshot preview of the website
  hero, displayed in the Media section.
- `assets/favicon.svg` - favicon.
- `assets/favicon-cookie-32.png` and `assets/favicon-cookie-180.png` - PNG
  favicon/touch icon files used to avoid browsers falling back to the default
  globe icon.
- `video/` - local web video/trailer files.
- `video/IUISIDAS.mov` - original trailer export from DaVinci Resolve.
- `video/IUISIDAS.mp4` - archived compressed trailer; it is no longer displayed
  on the public website.
- `builds/` - reserved for packaged Unreal Engine game builds.
- `publish/index.html` - bundled one-file version for easier GitHub web upload.
- `README.md` - user-facing setup and update notes.
- `.git/` exists, but normal `git` was not available in this environment.

## Communication

- The owner/user may speak Bulgarian. Reply in Bulgarian when the user writes in
  Bulgarian unless they ask otherwise.
- Keep explanations simple and practical.
- Use non-technical wording when possible, but include exact file paths and
  steps when they help.
- Be direct about blockers instead of pretending something was uploaded or
  published.
- If GitHub asks for 2FA, email verification, captcha, or other human
  confirmation, stop and ask the owner to complete it.

## How To Work (Before You Build)

- Read the current files before changing them.
- Keep the website static unless the owner explicitly asks for a backend.
- Preserve the existing game-focused style and project identity.
- Keep changes small and scoped to the requested feature.
- Do not remove user-created files or unrelated work.
- Do not commit or write secrets anywhere.
- Prefer simple HTML/CSS/JS for this project.
- If publishing to GitHub Pages, confirm the target repository and branch first.

## After Changes

Before finishing meaningful changes, verify:

- `index.html` loads.
- The hero image appears.
- Patch notes render from `data/patch-notes.js`.
- `owner.html` can generate a patch note preview and output.
- Desktop layout has no horizontal overflow.
- Mobile layout has no horizontal overflow.
- Any new game build link points to an existing file.

If browser verification is not possible, say what was checked and what was not.

## Code & Architecture

- This is a static GitHub Pages site, not a framework app.
- Public patch notes are stored as `window.patchNotes` in
  `data/patch-notes.js`.
- `script.js` reads `window.patchNotes` and renders the public timeline.
- The build download button is controlled by this object in `script.js`:

```js
const build = {
  file: "",
  version: "",
  size: "",
};
```

- Empty `build.file` means the public button remains "Build coming soon".
- Once a game build exists, place it in `builds/` and update `build.file`,
  `build.version`, and `build.size`.
- `owner.html` is only a helper for preparing patch notes. Because GitHub Pages
  is static, it cannot save to the server by itself.

## UI / UX

- The first viewport must clearly show The Cookie Factory as a game website.
- Avoid generic SaaS/landing-page sections.
- Keep the design modern, moody, energetic, and game-focused.
- Maintain responsive behavior for desktop and mobile.
- Avoid horizontal scrolling.
- Do not add visible instructions that explain obvious UI controls unless the
  owner asks for a tutorial/help section.
- Keep cards and panels restrained; avoid nesting cards inside cards.
- Use real visual assets where possible. Current hero art is a local PNG.
- Keep the top creator credit visible: "Originally made by Maxzstar" with the
  copyleft-style icon. Do not remove it unless the owner asks.

## i18n

- Current public website copy is English.
- Owner-facing conversation can be Bulgarian.
- Do not translate the public site unless the owner asks.
- If localization is added later, keep language strings organized rather than
  scattering duplicated copy across files.

## Project / Release

- Project name: The Cookie Factory.
- Purpose: modern GitHub Pages website for an Unreal Engine game.
- GitHub username: `Maxzstar`.
- Intended GitHub Pages repository:
  `https://github.com/Maxzstar/The-Cookie-Factory`
- Intended public URL:
  `https://maxzstar.github.io/The-Cookie-Factory/`
- The owner wants the site published as a project site for The Cookie Factory,
  not as the root `Maxzstar.github.io` user site.
- On 2026-07-04, the GitHub repository was renamed from
  `Maxzstar/Maxzstar.github.io` to `Maxzstar/The-Cookie-Factory`. GitHub Pages
  showed the project as live. Immediately after rename,
  `https://maxzstar.github.io/The-Cookie-Factory/index.html` loaded the site,
  while `https://maxzstar.github.io/The-Cookie-Factory/` still returned a cached
  404 and may need a little time to update.
- On 2026-07-04, the live GitHub repo contained only root-level text files and
  was missing `assets/`, `data/`, `owner.html`, and `builds/`, so GitHub Pages
  showed broken images and the old disabled download state. A self-contained
  `index.html` was uploaded through the GitHub web editor in commit `2ff5231`
  (`Update public site media`) so the live site can render CSS, patch notes, and
  embedded media screenshots without needing those missing folders.
- The game zip is still not hosted publicly. Keep the public download button
  disabled until the `1.36 GB` build is uploaded to GitHub Releases, itch.io,
  Google Drive, or another reachable download host.
- The owner chose this Google Drive folder as the build upload/download folder:
  `https://drive.google.com/drive/folders/14omRsSEkmT3bWtHfZLQqj9rmDjAfbykU?usp=sharing`.
  Use this link for the public download button unless the owner provides a
  newer direct build link.
- Public download links should open in a new tab/window with `target="_blank"`
  and `rel="noopener"`.
- The first game build has been added:
  `builds/TheCookieFactory-Windows.zip`.
- The site currently points the public download button to the Google Drive build
  folder for version `0.1`, with package field `Google Drive`.
- On 2026-07-06, the public Google Drive build folder link was changed to
  `https://drive.google.com/drive/folders/14omRsSEkmT3bWtHfZLQqj9rmDjAfbykU?usp=sharing`
  and published through GitHub Pages.
- The `0.1.0` public patch note is titled "The factory doors are open" and
  announces that players can explore the factory and avoid the monster.
- On 2026-07-06, a `0.1.1` patch note titled "Fresh factory update" was added
  for the owner's newest game update.
- The `0.1.1` patch note was published to the live GitHub Pages `index.html`
  on 2026-07-06 in GitHub commit `29538a1` ("Revise patch notes for The Cookie
  Factory updates").
- On 2026-07-06, a `0.1.1` patch note titled "Bug fix update" was added for a
  game bug-fix build after the owner found and fixed the game issue.
- The `0.1.1` bug-fix patch note was published to the live GitHub Pages
  `index.html` on 2026-07-06. The live Updates section was verified to show
  `0.1.1 - Bug fix update` and no `0.1.2` entry.
- On 2026-07-18, a trailer section was added locally before the media section.
  It references `video/IUISIDAS.mp4`, so the `video/` folder must be uploaded
  with the site for the live trailer to play. GitHub web upload rejected the
  original `.mov` because it was over 25 MB, so the web version was compressed
  with ShareX's bundled FFmpeg.
- On 2026-07-18, the compressed trailer `video/IUISIDAS.mp4` and updated root
  `index.html` were published through GitHub's web upload flow. The public page
  was verified at
  `https://maxzstar.github.io/The-Cookie-Factory/index.html#trailer` with the
  `Trailer` nav link, the "Step inside the factory." heading, and
  `video/IUISIDAS.mp4` as the video source. The root `index.html` publish commit
  was `08f0ccb` ("Add trailer section to public site").
- On 2026-07-19, the public build version label was updated locally from
  `0.1.1` to `1.0.1` for the owner's bigger game update. The Google Drive build
  folder link stayed the same because the owner said the Drive folder was
  already updated.
- On 2026-07-19, the version `1.0.1` update was published through GitHub's web
  upload flow in commit `9a98dfd` ("Update public build version to 1.0.1").
  The live page was verified to show meta version `1.0.1` and displayed build
  version `1.0.1`.
- On 2026-08-01, the public site was redesigned locally and published through
  GitHub's web upload flow in commit `b4be58f` ("Polish public website
  design"). The update gave the page a cleaner, more professional game-launch
  style inspired by Discord-style polish: pill navigation, stronger hero copy,
  rounded CTAs, release badges, sharper cards, and updated trailer/media/play
  section headings. The live page was verified with no horizontal overflow at
  desktop `1440x1000` and mobile `390x844`.
- On 2026-08-01, `assets/website-preview.png` was generated from the polished
  live hero view and added locally to the Media section as "Website preview".
- On 2026-08-01, `assets/website-preview.png` was uploaded to GitHub and the
  root `index.html` was republished through GitHub's web upload flow in commit
  `445a017` ("Show website preview on public page"). The live Media section was
  verified to show captions for "Factory floor", "Security lock", "Cookie
  sign", and "Website preview", with no horizontal overflow and version
  `1.0.1` still displayed.
- On 2026-08-01, PNG favicon assets `assets/favicon-cookie-32.png` and
  `assets/favicon-cookie-180.png` were generated, uploaded, and wired into the
  public page so browsers should stop falling back to the default globe icon.
  Asset commit: `1eb157d` ("Add PNG favicon assets"). Root page commit:
  `1c3341c` ("Use PNG favicon on public page"). The live page was verified to
  include PNG favicon links and the direct PNG URL loaded successfully.
- On 2026-08-03, the public build version label was changed from `1.0.1` to
  `0.1`, keeping the same Google Drive build folder link. The update was
  published through GitHub's web upload flow in commit `578fa5d` ("Set public
  version to 0.1"). The live page was verified to show meta version `0.1` and
  displayed build version `0.1`.
- On 2026-08-03, the three gameplay screenshots in the Media section were
  replaced with "Collapsed storage", "Pipe corridor", and "Ventilation
  passage". The self-contained root page was published through GitHub's web
  upload flow in commit `cf7c9bf` ("Update gameplay screenshots"). GitHub Pages
  deployment run `24` completed successfully, and the live page was verified
  to load all four Media images at full resolution with no horizontal overflow.
- On 2026-08-05, a Contact section was added near the bottom of the public
  page with a large row link for `Maxzstar1@outlook.com` and a visible "Join
  our Discord server" row. The email row uses `mailto:Maxzstar1@outlook.com`.
  The Discord row is intentionally not linked until the owner provides the real
  invite URL. The self-contained root page was published through GitHub's web
  upload flow in commit `74d278b` ("Add contact links section"). GitHub Pages
  deployment completed successfully, and the live page was verified to show the
  Contact section with no horizontal overflow.
- On 2026-08-05, the Contact section's Discord row was connected to the public
  invite link `https://discord.gg/g8qy9ggeVm`, opening in a new tab safely with
  `rel="noopener"`. The self-contained root page was published in commit
  `d834bca` ("Connect Discord server link"). GitHub Pages deployment run `26`
  completed successfully, and the live link was verified with no horizontal
  overflow.
- On 2026-08-13, the public trailer section was removed and replaced with a
  Chapter 2 announcement stating that a new teaser is coming soon. The old
  trailer video remains in `video/` as an archive but is not loaded by the site.
  The self-contained root page was published in commit `f0da98f` ("Announce
  Chapter 2 teaser"). GitHub Pages deployment run `27` completed successfully,
  and the live page was verified on desktop and mobile with no horizontal
  overflow.
- On 2026-08-13, GitHub displayed a notice that the `Maxzstar` account must
  enable two-factor authentication before 2026-08-20 or account actions may be
  restricted. The owner should complete this before being away for a month.
- On 2026-08-26, a Windows security notice was prepared locally for the
  Play/download panel. It
  explains that the unsigned indie build may be blocked by Smart App Control,
  tells players to use only the official Google Drive copy, and links to
  Microsoft's Smart App Control help. The notice advises turning protection
  back on after playing.

## Patch Notes Workflow

To add a patch note manually:

1. Open `data/patch-notes.js`.
2. Add a new object at the top of `window.patchNotes`.
3. Keep the shape:

```js
{
  date: "2026-07-04",
  version: "0.1.0",
  title: "First public build",
  summary: "The first playable build is available.",
  changes: [
    "Added the first Windows build.",
    "Updated the website download button."
  ]
}
```

The owner can also use `owner.html` to write and preview a patch note, then copy
the generated output into `data/patch-notes.js`.

## Game Build Workflow

When the owner sends the packaged Unreal Engine build:

1. Put the packaged file in `builds/`.
2. Update `script.js`:

```js
const build = {
  file: "builds/TheCookieFactory-Windows.zip",
  version: "0.1.0",
  size: "850 MB",
};
```

3. Verify the download link works.
4. Add a patch note announcing the build.

## Unreal Packaging Workflow

For a final Windows build from Unreal Engine:

1. Set the playable map in Unreal: `Edit > Project Settings > Maps & Modes >
   Game Default Map`.
2. Set the package build configuration to `Shipping` for a release build:
   `Edit > Project Settings > Packaging > Build Configuration`.
3. Package from Unreal: `Platforms > Windows > Package Project`.
4. Choose an empty output/staging folder outside the project.
5. Test the generated `.exe` from the packaged folder before uploading.
6. For the website, zip the whole packaged folder and place that `.zip` in
   `builds/`.
7. If a real `Setup.exe` installer is needed later, create it from the packaged
   folder with a Windows installer tool after the Unreal package is tested.

Remember: the Unreal packaged output is usually a folder containing the game
`.exe` plus required content files. Do not upload only the `.exe`; upload/zip the
whole packaged output folder.

If the owner is on `Project Settings > Platforms > Windows`, that screen is
mostly target/shader settings. Usually leave the default Windows shader settings
alone unless there is a specific graphics compatibility problem. For making a
final build, go to `Maps & Modes`, then `Packaging`, then use
`Platforms > Windows > Package Project`.

If Unreal shows `Zen`, `Zen Store`, `Zen Streaming`, or `Zen Storage Server`
while packaging, do not treat it as the main build step. For the first simple
Windows release, leave Zen-related settings at their default. If packaging fails
with a Zen server/storage error, try disabling the Zen Store/Zen-related
packaging option, restart Unreal, and package again.

## Publishing Workflow

Preferred publishing target:

- Repository: `https://github.com/Maxzstar/The-Cookie-Factory`
- Branch: `main`
- Site root: `/`

Known environment facts:

- `git` was not available on PATH during earlier work.
- GitHub CLI `gh` was not available on PATH during earlier work.
- Browser login to GitHub succeeded for the `Maxzstar` account.
- GitHub API password authentication was rejected, as expected.
- GitHub web editor/upload pages were slow and repeatedly stalled browser
  automation.
- Node network requests could reach GitHub successfully.
- A one-file publish artifact exists at `publish/index.html` for easier browser
  upload if multi-file upload is difficult.

If GitHub browser upload is unreliable:

1. Rebuild `publish/index.html`.
2. Upload it as the repository root `index.html`.
3. Later, when `git` or GitHub Desktop is available, upload the full multi-file
   project.

## Git Strategy

- Do not run destructive Git commands.
- Do not use `git reset --hard` or discard changes unless the owner explicitly
  asks.
- Commit messages should be short and descriptive when committing is possible.
- Keep deploy changes separate from unrelated design or code changes.
- If `git` is unavailable, report that clearly and use GitHub web upload or
  GitHub Desktop as the fallback.

## Known Problems & Solutions

- Problem: GitHub Pages is static, so `owner.html` cannot directly save patch
  notes to the live repo.
  Solution: `owner.html` generates the updated patch notes content for copying.

- Problem: GitHub web editor/upload can be slow or stall in browser automation.
  Solution: Use the bundled `publish/index.html` for a single-file upload, or
  use GitHub Desktop / local Git when available.

- Problem: `https://maxzstar.github.io/` and
  `https://maxzstar.github.io/The-Cookie-Factory/` showed GitHub 404 before the
  project site was successfully published.
  Solution: Confirm the exact GitHub repository name, upload the site files to
  that repository, then enable GitHub Pages from `Settings > Pages` with branch
  `main` and folder `/root`. The public project URL must match the repository
  name, for example `https://maxzstar.github.io/The-Cookie-Factory/`.

- Problem: Immediately after renaming the repository to `The-Cookie-Factory`,
  the project root URL could still show a GitHub Pages 404 while
  `/index.html` worked.
  Solution: Use `https://maxzstar.github.io/The-Cookie-Factory/index.html`
  while GitHub Pages/CDN catches up. Recheck
  `https://maxzstar.github.io/The-Cookie-Factory/` after a few minutes.

- Problem: Live GitHub Pages showed broken images and the old "Build coming
  soon" state because the GitHub repo did not contain the local `assets/`,
  `data/`, and updated site files.
  Solution: Upload either the full folder structure or a self-contained
  `index.html`. Do not enable the public download button until the game build
  is actually hosted somewhere public.

- Problem: Official GitHub API does not accept account password authentication.
  Solution: Use a personal access token, GitHub Desktop, web upload, or a
  verified browser session. Never store credentials in the repo.

- Problem: Earlier icon characters displayed with encoding artifacts in files.
  Solution: Use ASCII-safe HTML entities for special symbols in HTML/JS.

- Problem: Unreal packaging failed with `Platform Win64 is not a valid platform
  to build. SDK validation failed` and `SDK: not found. Required version
  10.0.19041.0`.
  Solution: Install or modify Visual Studio 2022 with C++ game/desktop
  development tools, MSVC v143 build tools, and Windows 10/11 SDK
  10.0.19041.0 or newer. Then restart Unreal and package again.

- Problem: The Unreal log showed `clientconfig=Development` and
  `serverconfig=Development`.
  Solution: Development builds are okay for testing, but final public builds
  should use `Shipping` after the SDK issue is fixed.

- Problem: Unreal packaging cooked successfully, then failed during staging with
  `Failed to create directory 'D:\Games\The Cookie Factory\builds\Windows'`.
  Solution: Choose a simple writable empty output folder, preferably outside the
  website repo and outside protected/odd paths, such as
  `C:\Users\maxny\Desktop\TheCookieFactoryBuild`. Avoid packaging directly into
  the website `builds/` folder. After packaging succeeds, zip the output and copy
  the zip into the website `builds/` folder.

- Problem: Unreal Editor Diagnostics showed only about `4.27GB` free for both
  Engine Dir and Project Dir, while Unreal expected at least `5GB`.
  Solution: Free disk space before packaging. For reliable Windows packaging,
  aim for at least `20GB` free, preferably more. Low disk space can cause staging
  and directory creation failures even after cooking succeeds.

- Problem: Unreal packaging ended with `PackagingResults: Error: Unknown Cook
  Failure` / `ExitCode=25`.
  Solution: Treat this as a summary only. The real cause is earlier in
  `Log.txt`, usually the first `Error:` before `Cook failed`. Ask the owner to
  copy the first red error lines above `Unknown Cook Failure`, or use the
  Output Log filter set to `Error`. Common causes include low disk space, broken
  Blueprint compile errors, missing assets/maps, redirectors, or invalid
  references.

- Problem: Unreal cook logs showed `CachedAssetRegistry_...bin: delete failed
  (orphaned but still in use)` before `Unknown Cook Failure`.
  Solution: This cache cleanup message is usually not the real fatal error. If
  it repeats, close Unreal/Epic processes or reboot, then clean generated Unreal
  folders such as `Saved/Cooked`, `Saved/StagedBuilds`, and `Intermediate`.
  Never delete `Content`, `Config`, `Source`, or the `.uproject`.

- Problem: Full Unreal log showed the real cook failure:
  `Content\Lvl_Horror.umap: [Compiler] Couldn't find object for bound event node
  On Actor Begin Overlap (None)`.
  Solution: Open `Lvl_Horror.umap`, open its Level Blueprint, find the broken
  `On Actor Begin Overlap (None)` event bound to a deleted actor, then delete it
  or rebind it to an existing actor. Compile the Level Blueprint, save the map,
  then package again.

- Problem: Unreal PIE/runtime log showed
  `Ensure condition failed: !World->bIsTearingDown` and
  `Widget Class You_died_C - Attempting to be created while tearing down the
  world 'Lvl_Horror'`.
  Solution: Some Blueprint logic creates the `You_died` widget while
  `Lvl_Horror` is unloading, probably during death/restart/main-menu transition
  or from a delayed timer. Find all `Create Widget` references to `You_died` in
  `Lvl_Horror`, player character, game mode, player controller, and death logic.
  Do not create the widget after `Open Level`, `Restart Level`, `EndPlay`, or
  actor destruction. Clear timers before level changes and gate widget creation
  with a boolean such as `IsChangingLevel` / `DeathScreenAlreadyShown`.

- Problem: Packaged build launches but crashes after packaging succeeds.
  Solution: Treat this as a runtime packaged-game crash, not a packaging error.
  First reproduce with a `Development` packaged build and run the `.exe` with
  `-log`. Check `%LOCALAPPDATA%\Thecookiefactory\Saved\Logs` and
  `%LOCALAPPDATA%\Thecookiefactory\Saved\Crashes` for the real error. Common
  causes in this project are bad default/start map, missing cooked map, broken
  level blueprint logic, editor-only asset references, `You_died` widget being
  created during level teardown, or PlayerStart/GameMode setup issues.

- Problem: Packaged build exited on start with log lines showing
  `UEngine::Browse Started Browse: "/Game/Main_menuLvl_Horror?Name=Player"` and
  `The map specified on the commandline '/Game/Main_menuLvl_Horror' could not
  be found`.
  Solution: `Config\DefaultEngine.ini` had `LocalMapOptions=Lvl_Horror` under
  `[/Script/EngineSettings.GameMapsSettings]`. `LocalMapOptions` is not for a
  map name; Unreal appends it to `GameDefaultMap`, creating the invalid combined
  path. Set it to empty (`LocalMapOptions=`) in Project Settings > Maps & Modes
  or edit the `.ini`, then package again. The packaged manifest confirmed
  `Content/Main_menu.umap` and `Content/Lvl_Horror.umap` were included.

## Maintenance Rule

Whenever a future agent learns a useful project fact, hits a blocker, fixes a
non-obvious issue, changes the release process, or adds a rule the owner wants
remembered, update this `AGENTS.md` in the same turn.
