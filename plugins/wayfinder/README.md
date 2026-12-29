# Wayfinder

A bundled web plugin for folder spaces. Open **Wayfinder** from the plugin
picker. It reads existing `.plan/maps/<slug>/map.md` files and their numbered
Markdown tickets and launches ready tickets through Agent.

The opening screen is a grid of maps with resolution progress. Open a map to
explore its constellation; **Back** returns to the picker. The map title at the
top left opens its material, destination and ready frontier. Click a star to read
its rendered Markdown, blockers, assets, claim and warnings. The map itself is
the ticket picker.

The renderer carries over the original Wayfinder camera, palette, collision-aware
labels and star animations: layered parallax, breathing stars, selection flares,
claim rings and particles flowing along resolved dependency paths. Drag to pan;
scroll or pinch to zoom around the pointer. Both Ctrl-wheel pinch and macOS
WebKit gestures are supported, along with touch panning and two-finger pinch.
Camera moves ease with the original 120 ms time constant. Fog, including patches
without a valid ticket anchor, moves and scales in world coordinates.

Selecting a star centers it in the space beside the full-height detail pane.
Drag the shared seam to resize the pane, or focus the seam and use arrow keys
(Home/End set its limits; double-click resets its size). It docks right in wide
panes and below the map in narrow or tall panes, remembering each side's size.
Closing details preserves the camera. Use **F** or the recenter control to fit,
left/right arrows to select tickets, and Escape to close details or return to
the picker while the map is focused.

Links to Markdown files, in the asset list or in ticket and map text, open in a
window over the map, whatever the system's default Markdown app is. Links inside
it open in the same window with a **Back** button, section links jump to their
heading, and the file refreshes when it changes on disk. **Open file** hands it to
the system's default app; Escape closes the window. Other files and web links
open in their usual app.

Files refresh every two seconds without resetting the camera, scroll position or
operator note. Status-only updates do not change star geometry. Cameras are
remembered when changing maps inside the open pane, but are not persisted across
application restarts. Animation pauses on the picker and in hidden documents;
reduced-motion settings remove continuous animation and camera easing.

## Prerequisites

Wayfinder requires Agent and Skill sources to be enabled. Once those plugins are
available, map browsing needs only a folder; launch also needs their configuration:

- **Agent**: enable it and register a launch definition under **Agents…**.
- **Skills**: enable it and register an enabled local or Git source under
  **Skill sources…**. For the supplied methods, register
  `https://github.com/rengwu/chartr-skills` through the Skills settings.

Dependencies are listed by feature in `chartr-plugin.toml` and Settings. Nothing
is installed, fetched or enabled automatically. Missing agent registrations or
usable skills leave browsing available with setup guidance. Disabling a required
provider also disables Wayfinder and closes its panes; reenable the providers and
then Wayfinder in Settings to restore it. The setup buttons open provider settings.
The source repository and agent definitions remain owned by their providers.

## One launcher, automatic methods

There is no four-role binding table. A general dispatcher uses each ticket's
type: grilling interviews the human, prototype explores a throwaway artifact,
research gathers primary-source evidence, and task performs its stated work.
The automatic prompt includes the enabled `wayfinder` skill when available and
the matching `grill`, `prototype`, `research` or `implement` skill when available.
It does not require all four. A source with only `wayfinder` can drive the flow;
a ticket can also run with its matching method alone.

The method picker can pin any discovered `source/skill`. A missing pin refuses
launch rather than silently switching to another source. Bare automatic names
respect Skills' enabled source order. Supporting files are resolved from their
source directory; ticket launch writes no skill mirror or generated `chartr.md`.

Wayfinder also declares a `brief` prompt template in its manifest. It includes
the workflow brief and complete tracker convention, so Markdown Prompt can
include it without relying on legacy `.chartr/TRACKER-CONVENTION.md` files.
The host exports it only while Wayfinder is enabled.

**Review & launch** shows the dispatcher, source provenance, selected methods,
tracker convention, map, ticket, resolved blockers and optional operator note.
The launch path rescans sources and revalidates the map to reject stale context.
An explicit method override changes the method, not the selected ticket's scope.

## Claims and sessions

The host prepares a real shell first. Wayfinder rechecks the on-disk frontier
under an OS lock, then atomically records the actual session ID in `claimed_by`
and an RFC 3339 `claimed_at`. Agent supplies the adapter-specific input; the host
delivers it to the normal terminal in the same space. No external agent runs
until these steps succeed. A failed delivery releases only the claim it created.
Long or multiline launch commands are sourced from an owner-only temporary
script, avoiding interactive-shell history limits. The script unlinks itself
when read; session cleanup removes it if the shell never reads it.
The prepared shell may remain open after a failure so the failure does not
silently destroy a terminal.

One claimed ticket is permitted per space, including across maps. Work is
explicitly launched; there is no automatic queue or worktree manager. A
non-empty Answer or Ruled out closes the ticket, so a leftover claim on a closed
ticket does not block the frontier. Claimed tickets show their session identity,
**Open session**, and **Release claim…** in the detail pane. Release opens a
confirmation dialog and clears only the claim that was shown when it opened;
a newer claim cannot be cleared by a stale confirmation. This works after the
session has ended. The release bridge itself does not need provider services, but
the bundled pane requires both provider plugins to be enabled. Releasing a claim does not stop
a running agent. The ticket becomes launchable again when its blockers allow it.

The complete file contract is [TRACKER-CONVENTION.md](TRACKER-CONVENTION.md).
Ordinary agent sessions outside Wayfinder are not serialized by this plugin;
the advisory lock coordinates Wayfinder's own launches and claim updates.

## Implementation and validation

The frontend is plain HTML, CSS and two JavaScript modules, with no framework,
bundler, network calls or runtime dependencies. It loads through chartr's normal
web-plugin host. The old GPUI pane and native canvas are removed. The same plugin
ID preserves existing pane restoration and enablement settings.

Map parsing, safe Markdown rendering, prompts and atomic claims remain under
`src/`, compiled into the host as the narrow `wayfinder.*` bridge. Its explicit
`permissions.wayfinder` grant allows map/source reads, claim updates and
registered-agent launching (which can execute commands as the user). It does
not expose arbitrary native service calls, process commands or terminal bytes.
Project Markdown never executes as HTML. See [the API](../../docs/plugins.md#wayfinder-workflow).

Tests cover closing-heading parsing, legacy numbers, missing/ruled-out blockers,
cycles, duplicate IDs, stable layout, camera/input regression checks, source changes, claim-before-input ordering,
failed-delivery cleanup, document-bound previews and disabled providers. Browser
smoke tests cover responsive geometry and the complete preview/launch flow with
a fixture host. Real Herdr smoke
tests cover direct attachment and backend recovery. The original implementation
and the role simplification are discussed in
[ADR 0006](../../docs/wiki/decisions/adr/0006-native-plugin-services-and-wayfinder.md).

The tab and interface icons use Hugeicons' free Stroke Rounded collection.
`icons/ui.svg` packages the original named exports from
`@hugeicons/core-free-icons` 4.3.0 as a local sprite; geometry is unchanged and
no icon package or remote request is needed at runtime. Attribution and the
MIT license are in [icons/HUGEICONS_NOTICE.md](icons/HUGEICONS_NOTICE.md).

Wayfinder inherits Chartr's active theme, interface and monospace fonts, and UI
scale through the host's CSS tokens. At the default scale, body text and detail
titles are 12 px, form controls are 28 px, icons are 14 px, and spacing follows
Chartr's 3.5 px increments. Headers and action bars use the shared compact dialog
spacing. The right-hand detail pane fills the full height; narrow windows retain
the resizable bottom dock. Overflowing reading panes keep visible scrollbars.
Map labels also follow the interface font and scale. Blocker and frontier rows
keep ticket numbers and statuses in fixed columns while titles wrap.

Use the [Wayfinder feature record](../../docs/wiki/features/wayfinder.md) for the
development recipe and [shared setup](../../docs/wiki/verification/setup.md) for
test commands and evidence. Those recipes were not executed during migration.
For browser QA, install Playwright in a separate dev environment and run
`node plugins/wayfinder/tests/browser.mjs`; `PLAYWRIGHT_MODULE` can point to its
`index.mjs` and `SCREENSHOT_DIR` to an existing output directory. These tests use
fixtures, not real agents or the user's project files. No frontend build is needed.

Set `BROWSER=webkit` to run the browser suite against WebKit as well as the
default Chromium. Screenshots include the picker, full map and responsive details.
