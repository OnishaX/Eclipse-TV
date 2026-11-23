# Eclipse Android TV

**Marketplace** is a built-in tile in **All Inputs & Apps**. Use the sidebar to
browse **Featured**, **Apps**, **Inputs**, and **Plugins**. Select a listing
to open its detail page, with its install or uninstall action focused. Press
Right to browse screenshots or scroll details, and Back to return to the
same listing. Matching TV inputs are downloaded automatically;
explicitly removed inputs are not downloaded again unless manually installed.
Uninstall deletes the downloaded bundle folder, leaving shared TV code and
your tile preferences intact. Installed bundles stay available offline.
Settings and Marketplace remain built in, and Android app installation is
unchanged. Marketplace uses original bundle names, icons, and catalog order.
Official disc, USB, and other native inputs have built-in catalog icons before
installation; installed bundles keep their original artwork.
The built-in Settings and Marketplace tiles do not appear in the catalog.
The catalog and its detail pages share the top-right clock.
The catalog's divider stays in place, and a second breadcrumb divider slides in
beside it as the details fade and slide into place. The Back chevron
fades in with the centered spinner and “Loading” label. Press Back to reverse
the transition to the catalog.
Once the details and icon are ready, the icon and listing information fade
in place on the left, the right pane fades and slides in, and the focus glow and
particles transition to the bundle colour. If a listing fails to load, its
detail page still opens with available information and an error. App titles can
wrap to two lines, with an ellipsis if the title is still too long.
Installed apps can be opened from their detail page without first returning
to Home. The detail-page glow moves between actions and the right pane as
you navigate.
After selecting Install, the label slides and fades through Installing to
Uninstall. Installing stays visible for at least one second and until the
download finishes. If installation fails, Install is available again.
The catalog focus uses Marketplace's manifest colour. Detail pages keep the
particles on a black backdrop and use the selected bundle's first manifest
colour for the focus glow, independently of Home tile colours. Focus underlines
and breadcrumb dividers are white. Separators peak at 25% opacity, except for
the focus underline. The catalog's divider keeps its scroll position while the
listing's divider shows how far the details are scrolled.

### GitHub bundles

The official catalog is [OnishaX/EclispeOS-tv-marketplace](https://github.com/OnishaX/EclispeOS-tv-marketplace).
Its `repository-v2.json` contains `schemaVersion: 1` and a `bundles` array, with
`id`, `title`, `type`, and optional `featured` and `version` fields for each listing. Each
listed bundle's manifest lives at `bundles/<id>/manifest.json`. Eclipse uses
the same commit for the catalog, the manifests, and the icons.
It resolves main through GitHub's small branch-reference endpoint, not the
full commit response with file patches, so large artwork/source commits do
not exceed a download limit during catalog refresh. The catalog retains its
32 KiB limit and runtime artwork retains its existing safety limits.
The original `repository.json` and download paths remain available for older
launchers. Existing installs and saved preferences still work under the new IDs.

Publish a bundle folder in a public GitHub repository. In **Marketplace →
Featured → Install from GitHub URL**, enter the raw URL to its `manifest.json`, pinned to a
specific commit:

```text
https://raw.githubusercontent.com/OWNER/REPOSITORY/40_CHARACTER_COMMIT_SHA/path/to/manifest.json
```

```json
{
  "schemaVersion": 1,
  "id": "example-app-hello-tv",
  "title": "Hello TV",
  "developer": "Example",
  "type": "app",
  "version": "0.1",
  "entryPoint": { "handler": "screen", "message": "Welcome to Hello TV" },
  "icons": [{ "iconName": "Hello", "path": "icons/hello.png" }],
  "colours": [{ "colourName": "Violet", "hex": "#6819A8" }],
  "customisation": { "title": true, "colour": true },
  "capabilities": { "liveThumbnail": false, "nowPlaying": false },
  "settings": [
    { "key": "profile", "settingTitle": "Profile", "settingType": "string" },
    { "key": "enabled", "settingTitle": "Enabled", "settingType": "bool" },
    { "key": "count", "settingTitle": "Count", "settingType": "number" },
    {
      "key": "level",
      "settingTitle": "Level",
      "settingType": "slider",
      "iconLowPath": "icons/low.png",
      "iconHighPath": "icons/high.png",
      "iconOffPath": "icons/off.png"
    }
  ]
}
```

Third-party `app` and `plugin` bundles use Eclipse's built-in `screen` handler.
Only the official catalog's known input and native app bundles may select their
existing Eclipse handlers. No bundle loads native code. Icons must be PNGs no
larger than 512 × 512 pixels and 256 KiB. Paths are relative to the manifest.
`iconOffPath` is optional; the slider stores an integer percentage. Bundle
settings are saved in the current Eclipse profile. Uninstall a GitHub bundle
before importing a new revision with the same ID. Official installed bundles
with compatible handlers, artwork paths and settings update automatically
when their catalog version changes, preserving tile names, order and install
choices. Update downloads are validated before replacing artwork. An explicit
uninstall still prevents automatic reinstallation. Native packaged apps use
the updated Eclipse APK; Marketplace never downloads executable Kotlin.
`minimumHostVersionCode` declares the minimum compatible Eclipse APK version.

New bundle IDs use lowercase slugs:

| Bundle | ID format | Example |
|---|---|---|
| App or input | `developer-type-title` | `eclipse-app-airplay`, `eclipse-input-hdmi-1` |
| Plugin | `developer-plugin-pluginType-title` | `example-plugin-screen-help` |
| Compatibility plugin | `developer-plugin-compatibility-compatibilityType-title` | `eclipse-plugin-compatibility-tv-jvc-g24` |

`pluginType` is required for plugins; `compatibilityType` is required when
`pluginType` is `compatibility`. Both are top-level manifest fields.

Listings read their presentation metadata from
`bundles/<id>/marketplace/marketplace-manifest.json`, separate from the
runtime `manifest.json`:

```json
{
  "schemaVersion": 1,
  "tagline": "Cast status at a glance",
  "description": "View the TV's network status and get help with casting.",
  "features": ["Remote-friendly Cast help"],
  "capabilities": ["Network status"],
  "screenshots": [{"path": "screenshots/status.png", "caption": "Ready to Cast"}],
  "rating": 4
}
```

Apps can show screenshots and the tagline. Inputs show description and
capabilities; plugins add features, while compatibility plugins focus on
capabilities. Eclipse reads the listing manifest and screenshots on demand
from the same Git commit as the runtime manifest. Installation never fetches
or saves the `marketplace/` folder; keep runtime icons and programs outside it.
Supply up to six PNG or JPEG screenshots, at most 2 MiB and 3840 × 2160 each,
using paths relative to `marketplace/marketplace-manifest.json`. Listing
descriptions, ratings, and screenshots may be unavailable offline.
Screenshots load one by one after the listing appears. Each placeholder flips
over (right edge towards you, then to the left) to reveal its screenshot.

#### Eclipse bundle programs

Set `"program": "program.json"` inside `entryPoint` to download a small
program alongside the manifest and artwork. A version 1 program defines a
`start` page and a `pages` object. Each page has `draw` instructions (`label`,
`icon`, `pulse`) and optional `keys` bindings (`up`, `down`, `left`, `right`,
`select`) to `open` another page, `refresh` its labels, or `close` the program.
Back always returns to Eclipse. Programs are limited to 16 KiB, eight pages,
and 16 draw instructions per page. They cannot run shell commands, load DEX,
or make network requests. Device and network status labels are available only
to the official Google Cast bundle.

[Google Cast's status program](./app/src/main/assets/bundles/eclipse-google-cast/program.json)
is the first official example. It does not replace Android's Cast receiver.
For an older Cast install, select it in Marketplace and choose **Update**.
Uninstall deletes the program along with the bundle files. AirPlay's receiver
and shared TV tuning stay in Eclipse.

The [source bundle folders](./app/src/main/assets/bundles) contain the source
manifests, vector icons, and native implementations where applicable. Hardware
bundles declare the input handler and Channel Mapping setting; the tuning
implementation is shared. Each shipped folder matches its manifest ID, with
`developer` set to `Eclipse`. Previously installed third-party bundles remain
readable; new imports must follow the typed ID format.

Tile settings show **Input** for HDMI, Composite, Component, Antenna, Cable, and
Satellite, **App** for Eclipse apps, **Android App** for installed Android apps,
and **Plugin** for plugin tiles. Input detail cards in Marketplace use the same
widescreen shape as app cards. Marketplace detail cards use Home's radial
tile gradient with each listing's accent colour.

The installed Twitch app uses the Twitch wordmark and Twitch Purple by default.
The wordmark is also available under **Icon → Logos** in tile settings.

Composite and Component each support three separate ports. Eclipse auto-installs
only detected or manually mapped inputs, and the original Composite mapping and
saved tile preferences carry over to Composite 1.

#### TV compatibility plugins

These are managed in **Marketplace → Plugins** and do not add a Home tile.
On the launcher's first catalog check, Eclipse downloads the official plugin
that exactly matches the local Android model, product, and SDK level. Matching
happens on the TV; those values are not sent to GitHub. Eclipse applies the
plugin before checking for supported inputs. If the first download is
unavailable, Eclipse uses generic TV behavior; restart Eclipse or select
**Featured → Refresh catalog** to try again. Installed compatibility works
offline. Uninstall disables the quirks and blocks automatic reinstall; manual
installation re-enables them.

The official catalog lists TV compatibility plugins under `eclipse-plugin-compatibility-tv-` IDs,
with a `device` object in the index and an identical `compatibility.device`
object in the bundle manifest. These plugins can only select supported
compatibility options, not supply executable code or arbitrary settings keys.
The [JVC G24 plugin](https://github.com/OnishaX/EclispeOS-tv-marketplace/tree/main/bundles/eclipse-plugin-compatibility-tv-jvc-g24)
enables the shared digital tuner fallback and the JVC panel backlight backend.
Its `compatibility.capabilities` contains display, sound, OS, remote, buffer,
verification and recommendation sections. Eclipse reads model-specific display
size, default UI buffer resolution, HDR-driver restrictions, additional Settings
keys and TV-input settle times from this profile, rather than recognizing JVC
model strings in those consumers. Explicit user resolution preferences take
precedence. `os.firmwareBuild` scopes measured facts and recommendations;
`firmwareProfiles` can preserve up to eight other firmware snapshots.
The Marketplace listing manifest can contain a profiler-generated
`capabilityReport`, displayed by category using the profiler's report format.
Contributions update it from the merged, firmware-scoped scan while preserving
other listing metadata. Human-authored `capabilitySections` and older
`capabilities` lists remain supported when no report is supplied. Unknowns and
verification caveats remain visible.

Marketplace `icons/apps`, `icons/devices`, `icons/inputs` and `icons/generic`
contain SVG icon manifests and artwork. Brands include named colours and app
package mappings. CD, DVD and Blu-ray appear under both Device and Input and
can be assigned to any tile. The picker refreshes at a pinned Marketplace
revision; selected icons and their metadata remain available offline, including
older cached PNG logos. Marketplace manifests and icons expire from the download
cache after 30 minutes. Use Refresh catalog or Install from GitHub URL in
Marketplace's app settings; manual refresh clears the download cache.
Older Eclipse APKs cannot refresh the reorganized catalog and must be updated. Fresh installs
need a connection to obtain brand artwork; until a catalog is available,
installed apps remain visible with their own icons. Built-in screen artwork
stays packaged.

#### Compatibility Profiler

Install **Compatibility Profiler** from Marketplace. Its developer is
**Eclipse**, its colour is Settings' **Graphite (#4A505C)**, and it uses the
supplied profiler artwork and Eclipse's shared dual-pane layout.
Choose **Scan this TV** to review Display, Sound, OS, Remote and Buffers.
Use the D-pad to navigate categories and report rows, and Select to open
details or activate an action. Back closes a dialog or returns to a parent
report page; it never exits the app from its root. Use Home to return to the dashboard.
**Authorize local ADB** uses the existing localhost-only ADB connection;
the scanner's fixed, read-only probes never change display or audio settings.
Unsuccessful probes are marked unavailable. Codec limits, key presence and
audio-policy declarations are observations, not playback or key-delivery tests.
SurfaceFlinger timing, when available for the profiler's own surface, is
reported separately from the display's requested refresh rate.

To contribute, review the report, choose **Contribute → Sign in with GitHub**
and scan the QR code on a phone. Enter the displayed GitHub device code and
authorize public-repository access. Sign-in alone uploads nothing; **Create
public pull request** is a separate action. The app creates a branch (and a
fork for non-owners), updates the plugin and catalog, and opens a reviewable PR,
never a direct write to main. Retrying the same report reuses its branch/PR.
Same-firmware scans preserve verified recommendations and unknown values.
Raw dumps, serial numbers, SSIDs, network addresses, account details and tokens
are excluded from published reports. The OAuth token stays in memory and is
cleared on cancellation, sign-out or leaving the app; no client secret is used.
The OAuth App must have GitHub Device Flow enabled.
The native profiler requires Eclipse 1.1 (version code 2) or later.

Press Select on **Colour** to open the picker; Left and Right don't change the
colour directly from the settings row. **Title** editing is disabled for
Marketplace, Settings, AirPlay, and Google Cast.
The mapped Settings button opens tile settings from Home. Inside an Eclipse
app (including Music, Settings, Marketplace, and bundle screens), it flips the
running app in place to reveal that app's settings, without the tile zoom.
Fullscreen inputs hosted by Eclipse flip to their settings in the same way;
protected or unavailable video uses an icon when its frame cannot be copied.
Both fullscreen faces are GPU-cached before the flip starts, including on return.
The app face is an independent frozen image, so hiding or refreshing the live
app cannot blank its side of the flip.
On return, its GPU drawing is rebuilt from that retained image before warm-up,
so settling on the settings page cannot leave the returning app face blank.
Back or Settings flips back to the same app and page. When Eclipse receives Home
while app settings is open, it completes the return flip before going Home.
Inputs and external Android apps retain their own settings behavior.
App Settings opens on **Tile**, with pinning, title, icon, colour, live thumbnail
and visibility options. Inputs keep Channel Mapping in a separate **Input** tab;
other bundle-specific options use an **App** tab when present. Music, Movies
and Shows put their layout choices in **View** (eye icon) and keep **Refresh library**
in the left pane's footer below the tabs; Marketplace keeps **Refresh catalog** there
too. Left returns from a non-adjustable row to the tabs; Up from the first row also
reaches them, while adjustable rows retain Left/Right changes. Left on the tabs
does not close settings; use Back.
Eclipse app screens use a black base with app-coloured particles and focus
accents. The app tile's fill fades to black as it expands to fullscreen.
Focus underlines are white throughout Eclipse apps and settings; Home screens
and the user sign-in screen retain their existing focus colours. All horizontal
and vertical separators are white.

### Breadcrumb dividers

Vertical pane dividers are navigation breadcrumbs, applied across every
two-pane screen in Eclipse:

- Each divider is one navigation level. Tabs on the same level (for example
  Music's Artists, Albums, Songs, Playlists and Now playing queue, or the
  Settings categories) share one divider.
- Opening anything that Back returns from adds a divider just to the right.
  Examples: an artist, an album, a Settings sub-page, the colour or icon
  picker, a Marketplace listing, or a Wi-Fi network.
- Every divider shows its own level's scroll position as a bright point that
  moves from top to bottom.
- Parent dividers keep the scroll position they had when you went deeper, and
  are dimmed.
- Back removes the right-most divider, and its parent becomes live again.
- The dividers stay centred on the pane divider, gliding as levels are added
  or removed, so a deep stack doesn't push into the right pane.
- At most five dividers show. A sixth level slides the oldest one out to the
  left as the new one slides in, and Back brings it back in from the left.
- Opening the Now playing queue from an album returns to a single divider.
  Back from the queue restores the album page and its dividers.
- Dialogs, keyboards and toasts don't add dividers. Home has no pane dividers.
- During page transitions, the dividers stay in place while the panes slide.
Scrollable lists and grids across Home, media apps, Settings, Control Centre,
Marketplace and tile pickers fade transparently through their top and bottom
padding instead of ending at a hard clipping edge. Top and bottom fades reach
full transparency at the corresponding screen edges, including behind fixed
headers and footer buttons.
The main viewport stays opaque; fixed headers, footers, controls and scroll
indicators are drawn separately and are not faded.
Text inside parentheses, including the parentheses themselves, uses 75% of the
surrounding text's opacity throughout Eclipse. Nested parentheses are dimmed
once; square and curly brackets are unchanged. Layout, focus effects and
accessibility text are preserved.
Music, AirPlay, Google Cast, Settings, and Marketplace share the same 350 ms
tile expansion, fading glyph, easing, and 280 ms page reveal.
Inputs retain their existing preview and no-signal colours. Android apps
control their own appearance after Eclipse hands off.
Press **Home** to shrink a fullscreen app or input back into its
tile, preserving the selected tile and Home layout. Only pressing **Home**
while already on Home returns to the first tile, in Coverflow, Grid, or List.
**Back** still navigates within pages such as Settings and Marketplace,
but does not exit an Eclipse app or input to Home. Native media apps and Android
apps launched from Eclipse also use the shrink animation when Home brings
Eclipse back, without requiring Remote overrides. Android apps and inputs delegated
to the TV's own player control their own Back behavior.

Settings, Music, Movies, Shows, and Marketplace use the shared dual-pane
list spacing, aligned sidebar/content margins, and vertical separator. Right-pane
footer actions match sidebar footer text, row spacing and centered separators.
The icon picker uses four columns; the colour picker uses five.
These layouts retain Eclipse's black styling; Home layouts and button mapping
keep their own geometry.

In **Control Centre → Sound**, Left and Right adjust media volume by five
steps per tap or hold repeat. Select still toggles mute.
**Settings → Sound** uses the same slider for **TV volume** and for
**Interface volume**, which sets Eclipse's own sounds separately from the TV
(40% by default; Select mutes or unmutes either). While a slider is focused the
glow rests on it, moving to the volume-down or volume-up icon as it changes. Eclipse sounds also respect Android's sound-effects
setting. Checkbox rows play a check sound when ticked and an uncheck sound when cleared. When something takes a moment to load (a Marketplace listing or the catalogue, the Music, Movies or Shows library, or a movie's information page or a person's or studio's titles) Eclipse loops a loading sound (easing down after two seconds) until it finishes, then plays a loaded sound if it succeeded or an error sound if it failed or timed out after 30 seconds; quick loads stay silent, as do background checks and reloads when the TV wakes. Music, Movies and Shows show the same right-pane spinner and "Loading" label as the Marketplace. In the list and grid Home layouts, moving focus across the hairline between favourites and other apps plays the swipe sound. The Sound page lists available outputs; use the Android Sound or
Bluetooth settings shortcuts to manage audio routing.
Only the mapped Input button opens and closes Control Centre; Settings never
opens it. The controls and their panel
slide and fade from the left, while the 50% full-screen dim layer and clock fade
in place. Behind the controls, the two layers combine to 95% black. The right
padding matches the gap from the vertical divider to the volume-down icon.
Control Centre sparkles cover the full screen, including over Eclipse.
Eclipse's own sparkles crossfade with Control Centre's during opening and closing;
the underlying glow is unchanged.
Its entrance waits for the overlay surface's first presented frame, so slow
window/surface creation cannot consume the animation before it becomes visible.
Control Centre submits a transparent frame before removing its window to avoid a
last-frame flash on the JVC.
Now playing, Media volume, and Connected to have no static separator below
them; focus underlines and footer dividers remain visible.
Bottom-aligned action rows in Settings, Control Centre, and Marketplace use
the same vertical spacing as Control Centre's **Close app**, **Settings**, and
**Sleep** shortcuts.
Right-pane footer dividers stay within the right pane and fade outward from the center.
Marketplace listing details scroll smoothly with repeated remote presses.
The Marketplace's Blu-ray, CD and DVD tiles map manually to a TV passthrough
input in App Settings. Cassette, VHS and Vinyl are selectable tile icons;
previously installed input tiles remain available until uninstalled.
USB 1–3 each remember a selected
drive or folder per user; Android TV does not reliably identify physical USB
ports, so select the drive for each tile. Adjacent folders appear on the left,
and the current folder's contents on the right. Files open in an installed
compatible player or viewer. These input bundles require Eclipse 1.0 (build 3) or newer.
Footer labels across these screens match the text size of **Network settings**.
The Control Centre footer's **Settings** shortcut opens Eclipse Settings.
**Display settings** and the other system-specific shortcuts still open the TV's settings.
In **Control Centre → Network**, the current Wi-Fi network appears under
**Connected to**, not in **Nearby**. Nearby networks are listed without checkboxes.
**Now playing** appears only when a media session offers a playback control
that Control Centre can show. **Close app** remains available over an app.

## JVC G24 Control Centre backlight

With the JVC G24 compatibility plugin installed on `SW8_JVC_NZ` (Android 11),
**Control Centre → Display** can change the
TV's manual panel backlight. Left and Right adjust it (hold to repeat), and
Select toggles between minimum (0%) and the previous nonzero level. On this TV,
0% dims the picture; it does not switch the panel off.

After installing Eclipse, opt in on the connected TV with:

```sh
adb shell pm grant com.example.eclipse android.permission.WRITE_SECURE_SETTINGS
```

This Android permission is broader than backlight control; Eclipse uses it here
to write the JVC backlight and picture mode settings. To revoke it:

```sh
adb shell pm revoke com.example.eclipse android.permission.WRITE_SECURE_SETTINGS
```

Without the grant, or with the TV's automatic backlight enabled, use the
**Display settings** shortcut instead.

### Bright picture

The JVC firmware switches to Game picture mode when no video decoder is running
and to a darker video mode as soon as one starts, so Movies and Shows used to
dim a moment after loading. With the same plugin and grant, Eclipse keeps the
TV in **Game** picture mode while any Eclipse screen is visible, including
Eclipse video playback. It steps aside while an HDMI or tuner input is live so
those sources keep their own picture mode, and it stops reapplying Game if the
TV changes the mode more than six times in 30 seconds. Because the TV remembers
the picture mode per source, other apps' video may also open in Game mode
afterwards; choose a different picture mode in the TV's settings to change
that.

## SurfaceView interface output

Eclipse's own activities, Settings, Marketplace, user/onboarding screens, input
dialogs, and Control Centre render through hardware-accelerated `SurfaceView`
buffers. Display-native buffer sizes use AndroidX's physical-display-size workarounds, including
TVs that expose a 1080p Android UI on a 3840 x 2160 panel. Layouts and remote
navigation retain their existing logical coordinates; text and vector drawing
are rasterized at the selected buffer resolution. Partial-window dialogs use
proportionally sized buffers. **Settings > Display > Interface resolution**
switches between display-native buffers and the lower-cost Android window
resolution (the default), immediately across open Eclipse windows. This device-wide choice
persists across user profiles and restarts. A native-sized buffer does not
guarantee native-resolution panel scanout: the TV's compositor may downscale it.

The interface surface redraws only when its content changes, rather than on
every vsync. **Settings > Display > Interface output** chooses the display mode
Eclipse windows request: Auto (the highest refresh rate of the
highest-resolution mode Android exposes) or any specific mode the TV lists. This cannot unlock a panel mode hidden
by the TV firmware, and a requested refresh rate is not a measured frame rate.
Video, TV-input, and AirPlay surfaces remain independent compositor layers.
External apps, the keyboard, permission prompts, and Android-owned settings
retain their own renderers.

On displays **and EGL drivers** exposing HDR10/BT.2020-PQ and suitable buffers,
the interface uses an HDR graphics pass with FP16 or 10-bit output. The original
sRGB artwork is converted to BT.2020/ST 2084; white is 203 nits and bright,
coloured accents can extend to the reported panel peak, capped at 1000 nits.
This does not turn SDR artwork into an HDR source or add detail absent from it.
Black and transparency remain black/transparent, including native-video holes.
Unsupported HDR configurations explicitly fall back to SDR at the selected resolution.
Rendering failures are logged and surfaced instead of leaving a black window.
**Settings > Display** reports the active resolution, requested refresh rate,
and HDR/SDR output.

The tested JVC firmware reports a 3840 x 2160 panel, a 1080p Android UI,
50/60 Hz app display modes, and Dolby Vision/HDR10/HLG video support. Its EGL
driver does not expose an HDR UI colour space, so Eclipse uses SDR interface
output there. Its compositor also combines the tested 4K UI buffers into a
1080p graphics target before upscaling to the panel. The 4K-buffer test measured
about 19 presented frames/second, not 60 fps. Android window resolution is
therefore selected on this JVC, while display-native/HDR support remains
available for compatible devices. HDR video capability is separate from HDR
interface capability.

## Music

App Settings separates tile customisation into a **Tile** tab. Music's **View**
tab offers independent **Artists layout**, **Albums layout** and
**Playlists layout** choices: **List** (the default) or **Grid**, saved per user.
Grids show five columns; Songs always use a list. Open an artist, album or playlist for Marketplace-style
details: artwork, title and information on the left, and tracks on the right.
Album details use square artwork.
Only album track lists, including albums opened through an artist, show track
numbers and each song's contributing artists instead of the note icon and
artist/album subtitle. Missing track numbers display a dash.
Artist artwork is circular in grids, lists and the artist details pane,
including loading placeholders. Album, TV-show and movie artwork shares the
app tiles' proportional rounded corners.
When artwork finishes loading while its placeholder is on screen, the
placeholder flips over (right edge towards you, then to the left) to reveal it.
Artwork that is already cached appears without a flip. Movie and show information pages
and the person and studio pages flip their chapter and episode cards, cast and crew photos,
and person and studio images in the same way.
Selecting an artist shows their albums first, using the Albums layout setting;
selecting an album opens its full track list. Back restores the album selection
and scroll position, then the original artist selection.
Back restores the previous collection selection and scroll position.
Artists use the source's plural artist credits, so collaborations appear under
each contributing artist rather than a combined display name. Sources without
separate credits, including Android's local MediaStore, retain their single
artist entry; names are never guessed by splitting punctuation.

While Music plays, its Live Thumbnail shows artist photographs with slow Ken
Burns movement and crossfades between distinct images. Artist images from all
credited artists are considered. If none are available, album artwork is used.
The same slideshow timeline continues through the tile expansion into Music,
where it appears at 25% opacity behind the focus glow. Pause hides the live
artwork; resuming fades it back in. Starting playback fades artwork in, and
artwork changes crossfade over one second, retaining the previous image during
buffering and image loading. Songs sharing an artist gallery keep its continuous
motion. Home's Live Thumbnail switch controls the tile
independently of the in-app backdrop. Downloads are bounded, each gallery has
at most eight decoded images, and artwork changes keep one bounded outgoing
frame rather than a chain of previous galleries. Public artist-image
hosts never receive the media server's authentication headers or credentials.

**Music**, by **Eclipse**, is available in Marketplace's Featured and Apps pages.
It uses the supplied music-note icon and **#EC31BD** accent. This native app is
included in Eclipse; installing its Marketplace listing enables its launcher tile
without another APK or download.

Allow music/file access to browse locally indexed music on the TV and connected
storage. Artists, Albums, Playlists, Songs and opened collections use native
list rows with artwork thumbnails. Local file changes refresh automatically;
visible libraries also check Jellyfin and Navidrome for updates every 30 seconds.
The headerless two-pane view matches Settings' typography, outline sidebar icons,
black particle background, subtle moving focus glow, and fading one-pixel
underlines and separators, including on the grouped playback and mode controls.
Artist portraits use the artist's own primary image, never their first album;
missing portraits show the artist placeholder. Albums retain album artwork.
Covers, posters, thumbnails and artist artwork are cached on disk per profile for
up to 30 days, subject to Android cache cleanup.
Browse covers and portraits are kept in memory as 16-bit images of at most
448 px, in a cache sized to the TV's app memory (an eighth of it, up to 40 MB),
so scrolling back through a large grid keeps its artwork loaded. Library
refreshes keep showing the current artwork while it reloads, and artwork that
was already shown never flips in again. Anything evicted reloads when revisited.
Pending requests are deduplicated; missing or failed images have a 30-second
retry cooldown rather than being requested on every frame. Manual library
refresh clears that cooldown.
The focus underline moves immediately; only the ambient focus glow animates.
Outside Home, the focus glow is one shared light with the same 250 ms ease-out
everywhere: Music, Movies and Shows (grids, detail and credits pages), Settings,
the Quick panel, tile settings and Marketplace. Within an app it keeps the same
soft spot size and intensity on rows, text and thumbnails alike, simply gliding to
the centre of whatever is focused. The focused image itself gets Home's crisp
1.4 px rim in the app's colour (posters, covers, artist portraits, episode and
chapter cards, cast and crew photos, studio and genre boxes). Media apps light in
the app's colour, Settings in the profile colour, and Marketplace in the
listing's colour; tile settings' icon picker keeps its own tight, tile-coloured
spot.
Every one of these uses the same light intensity (about 24% at the centre,
scaled by the "Everywhere else" glow setting); dark colours such as the grey
Settings tile are lifted to at least 60% lightness so their light still shows.
Music, Movies and Shows scroll their lists and grids smoothly; held or
reversed D-pad input continues from the currently displayed position.
Home handoffs wait for the UI renderer to present the final expanded-tile
frame. Media interfaces reveal only after their first rendered frame and fade
away before a handled Home return; Music's artwork backdrop stays continuous.
Home waits for its renderer before shrinking the tile and reloads media tiles
after the return animation, rather than rebuilding them mid-animation.
When playback controls have focus, including Music's Shuffle, Favourite and
Repeat buttons, five seconds without input fades the interface and clock away.
The artwork/particle backdrop remains. In Music, hiding is allowed only while
a song is playing: pausing, stopping or loading the next song immediately
restores the UI and clock. Each new track restarts the five-second deadline.
The first remote press or touch gesture that wakes Music only reveals the UI;
its release and held-key repeats cannot activate a control. Subsequent input
works normally. Browsing lists, grids and the queue never auto-hides.
Music's icon-only heart sits between Shuffle and Repeat. It cycles from an
outline heart (unset), to a filled heart (favourite), to a filled broken heart
(dislike), then back to unset. Ratings are saved per song and Eclipse user,
locally in Eclipse; they do not sync server ratings or skip disliked tracks.
The right pane has Eclipse's breadcrumb dividers. Hold a D-pad direction
to continue navigating and scrolling without repeated individual presses.
Pressing Home while a movie or show plays keeps it playing: the same player
shows the video inside the Movies/Shows tile wherever that tile is (focused,
in the stack or in the drawer), and its outline and glow stay in the tile's
own colour. Moving to other tiles or the drawer keeps the video and sound
playing. A paused video shows its current frame in the tile. Home renders the
video without tunnelling so the tile can show it; the fullscreen player goes
back to tunnelled playback. Leaving Home for anything other than the playing app
pauses the video; it resumes on returning Home or to that app. A video you paused yourself stays paused. Inputs are not tuned
until playback stops. Turning
off the tile's **Live Thumbnail** keeps playback going but shows the normal
icon instead. Select the tile to return to fullscreen without restarting the
video. Back exits playback and returns to the Movies/Shows app, as when the
video was started there; the media notification also provides a Stop action.

The left footer's previous/play/next controls form **one focus target**:
Left skips back, Select plays/pauses, and Right skips forward. Down moves to
one grouped Shuffle/Favourite/Repeat row: Left toggles shuffle, Select cycles
the heart, and Right cycles repeat (off, all, one). A held arrow shifts the glow
to that button; release returns it to the centre without firing again.
The separator sits above the now-playing title and artist. That text is a
Queue tab, reached with Up from playback controls. Focusing it leaves the current
page in place like any other tab; Right or Select opens the queue and enters its
song list, initially positioned at the current track with Up next below it.
Scroll up for previously played entries in the current queue. Select a queued
song without rebuilding its shuffle order; Back restores the previous browser
page and selection. This is the current in-memory queue, not a persistent
listening history. On an artist's page, each album shows its release year
(from the file tags or the media server) instead of the artist name.
Under Playlists, select New playlist; hold Select on a song to add it to a
playlist. Playlists are stored locally and do not modify the source files.

Music, Movies and Shows report Jellyfin playback to the server (start, every ten
seconds, on pause, resume and seek, and on stop), so Jellyfin's resume points,
played state and watch/listen history stay in sync with other Jellyfin clients.
An episode that Jellyfin has partly watched resumes from its saved position
(movies offer Play or Resume on their information page); one marked played starts from the beginning. Eclipse waits up to 1.5
seconds for that position before starting the video. Reports run in the background,
so an offline server never interrupts playback. Local and Navidrome media are not reported.

Playback continues when leaving Music, with Android audio focus, media-session
controls and a playback notification. Stop it through the notification's Stop
action. Uninstalling Music's tile also stops playback. LibVLC handles audio
decoding, including local files and your connected Jellyfin and Navidrome libraries.

## Shows and Movies

Install **Shows** and **Movies**, by **Eclipse**, from Marketplace's Featured
or Apps page. They share Music's native two-pane browser, grouped previous /
play-pause / next transport, launch animation and fullscreen app-settings flip.
Each has its own launcher tile. Shuffle, repeat and playlists remain exclusive
to Music.

- **Shows:** Choose a list or five-column portrait-poster grid (the default).
  Shows that share a name (such as an original and its remake) stay separate.
  Selecting a show opens its information page (below); Back restores the show selection and scroll.
- **Movies:** Choose a list (the default) or five-column grid independently for
  Movies, Genres and Collections. Movie grids use portrait posters.

These layout choices are saved separately for each user.

Allow video/file access to browse Android MediaStore-indexed files on the TV
and connected storage. Episode names such as `Example.Show.S02E03.mkv`, or
files inside `TV Shows/Example Show/Season 2/`, appear under Shows. Other
videos appear in Movies. Local movie folders become collections; Jellyfin
supplies movie genres and box-set collections. Local videos without genre
metadata appear under Uncategorised. Jellyfin movies show their release year when
available. Movies and Shows use server sort titles where available, and Music
uses them for songs, albums and artists; otherwise titles are used. Movie
collection grids use portrait posters, and their contents can be switched
between grid (default) and list in Movies' View settings. Collection contents
are ordered by release date, with undated movies last. Album, show and movie
titles wrap to two lines where needed; in lists only rows whose title wraps grow to twice the
normal height. Shows list their episode count, plus the number of seasons when there is more than one. The native video list rows use portrait poster thumbnails,
and Jellyfin shows use their series poster rather than an episode still.
Local changes refresh automatically, and visible libraries check connected media servers
every 30 seconds. When local file access is missing, select Allow videos access.
Jellyfin remains usable without local
storage permission.

All three media apps have **Refresh library** below a horizontal separator in the
left pane of their App settings. It refreshes in the background without closing settings, changing
the current screen or interrupting playback. Libraries also reload when opened
and when a media connection changes. Manual refresh updates cached artwork.

Selecting a movie opens its information page instead of playing it. The left
pane shows the poster, title, year, length and age rating, with **Play** (from
the beginning) and **Resume** (skip-forward icon, shown with the saved time when
Jellyfin has a resume point) at the bottom. The movie's backdrop fills the
screen behind the page, dimmed like Music's artwork and fixed while the page scrolls. The right pane shows the Jellyfin logo (left blank when there isn't one), the tagline with
audio-language, 4K/HD/SD, HDR/Dolby Vision, 3D and rating badges, the overview (up to four lines, its height following the text), and
horizontally scrolling rows: **Chapters** (a cascading card stack; Select plays
from that chapter), **Cast**, **Crew** (directors, writers and producers, each with their job), **Studios**, **Genres** (Select opens
that genre) and **More like this** (movies in your library; Select opens their
page). The logo is right-aligned at the top, and the dimmed tagline starts level with the title under the poster; a focused row scrolls up to a fixed line about a third of the way down the screen, keeping the header above it in view. Up from the first row focuses the overview and scrolls back to the top, and selecting it opens the full overview in an overlay under the movie's logo (or its title) (Up and Down scroll long ones; Back or Select closes it); rows run to the screen edge
and fade out at both ends. Crew that Jellyfin stores as cast with a crew role (such
as "Screenplay" or "Book") appear under Crew instead. Select a person
or studio (on a movie's or a show's page) for what they worked on or made across your apps: a poster grid per app,
each headed by that app's tile and name, with the app you are in first and the others after it alphabetically
(Movies, Music, Shows). Movies and shows (including guest roles on episodes) come from Jellyfin, newest first;
Music lists albums by an artist of the same name (not for studios); apps with nothing are left out. Select opens a
title from this app in place, or switches to its app and opens it there (Back returns to that app's browser).
Up and Down move between rows, Left from a row's first item returns to
Play / Resume, and Back returns to the previous page. Chapters appear only when
Jellyfin has chapters for that file. Local movies show the left pane only. The page re-reads the
resume point when you come back from the player.

A show's information page uses the same layout, opening on Jellyfin's next-up
episode. In place of Chapters, a **Seasons** row of season names (hidden for
single-season shows; specials come last) sits above an **Episodes** card stack
that runs through every season. The two follow each other: choosing a season jumps
to its first episode, and moving into another season's episodes moves the season.
The current season keeps a faint tab-style underline while focus is elsewhere. Select on a season moves to its episodes, and Select on an episode plays it (from its
resume point). The left pane shows the show's poster and name with the focused
episode's season, number and length, and Play / Resume act on that episode. There is
no tagline line: the episode's language, quality and rating badges sit right-aligned level with the episode
title under its card, and the overview, badges, rating and Crew belong to the episode. Focusing Seasons scrolls
back to the top of the page. Cast lists its guest stars first, then the show's regular cast.
The episode's overview sits under the Episodes row (Down from Episodes focuses it). The backdrop follows the focused episode: its own, else its season's, else the show's, cross-fading as it changes. Watched episodes show a seal check on the title line, aligned to the card's right edge. Local
shows list their episodes without the extra details.

Select an episode, or Play / Resume / a chapter on a movie's page, for built-in fullscreen playback. While the controls
are hidden, every button except Back, Home, Settings, volume/mute and power only
brings the controls back, without its usual action (holding it does nothing more).
The controls show the title, a timeline with elapsed and
remaining time, and a row of Previous, Back 10 seconds, Play/Pause, Forward
10 seconds and Next, with Video mode on the left and Subtitles and Picture on
the right. Left/Right move
between buttons and Up focuses the timeline, where Left/Right seek ten seconds
(thirty while held). The app's animated focus glow follows the focused button,
playhead or subtitle row. Previous and Next (and the remote's media keys) move
between the video's Jellyfin chapters: Previous restarts the current chapter
when more than three seconds in, otherwise goes to the one before; past the
first or last chapter, or for videos without chapters, they move to the
previous or next video. Subtitles
opens a menu of the video's subtitle tracks plus Off; it is dimmed when the
video has none. The choice is remembered and applied to later videos, matched
by language and then by track position. Picture switches between Letterbox (the whole picture, with
bars for other aspect ratios) and Fill (cropped to cover the screen), and is
remembered. Video mode switches between Bright (tunnelled playback on the
TV's hardware video plane, below) and Smooth (Media3 without tunnelling), and is
also remembered: the TV's tunnelled decoder drops frames on some files, and
Smooth plays them at their full frame rate at the cost of the graphics plane's
dimmer picture. Back closes the subtitles menu, then hides the controls; with the
controls hidden it returns to the library. Controls hide while watching, sliding
in and out from the bottom edge of the screen. Video soundtracks get a
loudness lift that raises quiet dialogue without clipping loud scenes: with
Media3, surround soundtracks are mixed to stereo with the centre (dialogue)
channel weighted up (the TV cannot open a tunnelled multichannel output), then
a compressor adds up to 12 dB to quiet passages, easing off on loud scenes,
ahead of a peak limiter; LibVLC uses its own compressor. Playback pauses when leaving the player; its
footer resumes the current video.
Fullscreen Movies and Shows play through **Media3 ExoPlayer 1.4.1**, in Bright
mode with tunnelled playback: the TV's decoder sends the picture straight to its hardware
video plane, the same path its own apps and inputs use, so video gets the
panel's full brightness, picture processing and HDR/Dolby Vision mode switching
instead of being composited into the dimmer graphics plane. If the TV still
refuses a tunnelled audio output, Media3 retries that video without tunnelling
before giving up. The player's
interface layer stays SDR while video is fullscreen. Files whose picture or
sound Media3 cannot decode, or that fail to play, switch automatically to the
bundled **LibVLC 3.6.5** engine, which also plays Music and Home's video
previews; no separate VLC app is required. Because tunnelled video cannot be
captured, App settings opened during playback shows a black backdrop. Smooth
playback of demanding formats still depends on the TV's hardware. Jellyfin
streams are direct-play files;
server-side transcoding and offline downloads are not implemented.
This version preserves the project's compile SDK 34 and Android 11 target.
LibVLC is distributed under the
[LGPL 2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.en.html);
its [upstream source and build instructions](https://code.videolan.org/videolan/libvlcjni)
are available from VideoLAN.

## Connections: Jellyfin and Navidrome

Plugins are offered only in Marketplace until installed; media-app listings do not
advertise optional plugins. **Settings > Connections** lists only installed
connection plugins. Install plugins from **Marketplace > Plugins**.
App and plugin installations are Eclipse-wide: installing or uninstalling one
affects every profile. Existing per-profile installations are merged on upgrade;
an installation retained by any profile remains installed. Home layouts, hidden
tiles, pins and tile customisation remain personal.

**Settings > Connections** manages shared server addresses only.
**Settings > Users > select a user** now has **Profile** and **Connections**
tabs. Profile contains the existing name, PIN, sign-in, reset and delete settings.
Connections lists installed connection plugins and manages accounts for that
selected profile, without switching the active user. Existing PIN protection
still applies. Resetting home settings keeps accounts, shared servers and installs;
deleting a profile removes its accounts.

### Jellyfin

Jellyfin uses the shared Jellyfin logo and Jellyfin Blue (`#00A4DC`) branding.
Add shared servers in **Settings > Connections > Jellyfin**. Opening this page
automatically searches the local network using Jellyfin's UDP discovery protocol
(port 7359); **Search for servers** repeats the search. Discovery collects
multiple servers without automatically trusting or installing them. Select a
discovered server to verify and add it, or use **Add server URL** (for example
`https://media.example.com/jellyfin`). Discovery is local-only; remote servers
require a URL and servers with discovery disabled may not appear.

Then open **Users > your profile > Connections > Jellyfin > select a server**,
enter a username and choose **Sign in / Reconnect** to enter your password.
Alternatively choose **Quick Connect**, approve the displayed code from another
signed-in Jellyfin device, and Eclipse saves the approved account for that profile.
Quick Connect must be enabled on the server. It polls automatically, times out
after five minutes, and cancelling or leaving the page prevents saving a late
approval. Neither Quick Connect secrets nor passwords are saved.
The address field uses URL input without automatic capitalization and accepts
case-insensitive HTTP/HTTPS schemes. Enter a full text password, not a profile PIN.
HTTP servers are supported for local installations, but HTTP sends passwords,
tokens and media without transport encryption; prefer HTTPS with a trusted
certificate. Automatic redirects are rejected during sign-in/library requests;
enter the final server URL.

Each profile can connect to multiple shared Jellyfin servers simultaneously,
with a separate account/token per server. Music, Shows and Movies combine
local files with all of that profile's connected Jellyfin libraries. Item IDs,
artwork and playback authentication remain scoped to the originating server/account.
Existing servers and encrypted accounts are preserved on upgrade, including
profiles previously using different server addresses.
Library requests are paginated and retry inconsistent pages using another sort
order; a server that continues returning inconsistent results reports an
error without hiding usable items from another source. Open media libraries
refresh automatically after connecting. Editing another profile's account does
not interrupt the active profile's playback.
Only the session token is retained, encrypted with Android Keystore; passwords
are never saved and tokens are not placed in media URLs.
Authenticated playback uses a temporary, loopback-only byte-range relay because
LibVLC 3 does not support custom authorization headers; Media3 uses the same
relay so both engines behave identically. Its random local URL
contains no server credentials; the relay supplies authentication only to the
configured server and rejects redirects. Seeking remains supported.
**Disconnect** removes only that profile's account for the selected server.
Removing a shared server removes every profile's account for it; uninstalling
the plugin removes all profiles' Jellyfin accounts and the shared server list.
Playback from an affected connection stops, while other profiles/servers remain
unaffected. This forgets the local connection, not other
Jellyfin devices or server sessions; revoke sessions on your server if needed.

### Navidrome (Music only)

Install **Navidrome**, add its final base URL in **Settings > Connections**
(for example `https://music.example.com/navidrome`), then open your user's
**Connections > Navidrome**, select the shared server, enter your username and
choose **Sign in / Reconnect**. Navidrome still supports one account/server
per profile; signing into another replaces that profile's previous connection.
It is an independently removable connection plugin with Navidrome's
blue (`#0084FF`) record logo, represented by a native vector asset
([official brand artwork](https://github.com/navidrome/website/blob/master/static/brand/navidrome-logo.svg)).
It adds songs and cover art to
**Music**, alongside local files and Jellyfin; it never supplies Movies or Shows.
Music refreshes on opening/connection changes, every 30 seconds while visible,
and through App settings > **Refresh library**. A failed source reports an error without
removing another source's usable songs.

The client uses Navidrome's [Subsonic 1.16.1 API](https://www.navidrome.org/docs/developers/subsonic-api/):
`ping`, paginated `search3` with an empty query, `getCoverArt`, and direct-play
`stream` with `format=raw`. It uses
[OpenSubsonic token authentication](https://opensubsonic.github.io/docs/api-reference/#token-md5)
(`md5(password + random salt)`), not a browser/session token.
Unlike Jellyfin, this requires retaining the password to create fresh request
tokens; the password is saved **only encrypted with Android Keystore in the
active Eclipse profile**. Passwords and authentication tokens are never placed
in public song/artwork URLs, player URLs, preferences in plaintext, UI, or logs.
Authentication is attached only at request time to the configured endpoint.
LibVLC receives a random loopback relay URL; the relay preserves byte-range
seeking, adds fresh authentication for upstream requests, and refuses redirects.
Prefer HTTPS: HTTP exposes token authentication and media to the network.
**Disconnect** or uninstalling Navidrome removes the current profile's saved
secret and stops connected music playback; it does not delete your server account.
Server-side transcoding, API-key login, scrobbling and remote playlists are not implemented.

## Updating the JVC without interrupting Remote overrides

The default APK remains universal. For a smaller device-targeted transfer, use
`./gradlew :app:assembleDebug -PeclipseTargetAbi=armeabi-v7a` on the tested JVC.
Only select an ABI listed by that TV's OS; its observed ABI list is recorded
in the compatibility plugin. Omit the property for universal builds.

Update the installed app with `adb install -r` to preserve its data and remote
mapping. Run Android instrumentation tests on an emulator or a separate test
device. On the JVC G24, instrumenting Eclipse force-stops its process and can
leave the Remote overrides accessibility service disconnected even though it
is still registered. If that happens, re-enable Remote overrides from
**Settings → Permissions → Remote overrides**. Quick access now playing is
also under **Permissions**. The remote button mapper is under **Devices**.

Every **Permissions** row (Remote overrides, Quick access now playing, Local
folders & files, Local ADB controls) is an on/off checkbox showing whether
access is currently granted. Android only lets you grant or revoke the first
three yourself, so selecting them opens the matching Android setting; Local ADB
controls opens its own setup. **Local
folders & files** asks for storage access directly the first time, and the
checkboxes update when you come back.

The Settings sidebar lists Appearance, Apps, Devices, Network, Permissions, and Users
alphabetically, with **Android Settings** and **About** in the sidebar footer. Its sizing
and separator spacing match **Display settings** in Control Centre.
Settings opens with focus on **Appearance**, the first sidebar entry.

**About** shows the Eclipse version and a **Check for updates** row. It reads
the latest published release from
[github.com/OnishaX/Eclipse-TV](https://github.com/OnishaX/Eclipse-TV/releases),
compares its tag (for example `v1.3`) with the installed version, and reports
**Up to date** or **No releases yet**. When a newer release exists, the row
changes to **Install x.y**. Selecting it downloads the release's `.apk`
(preferring an asset named for the TV's ABI, such as `armeabi-v7a`, or else a
universal APK) and opens Android's installer. The first time, Android asks you
to allow Eclipse to install apps. Releases must be signed with the same key as
the installed build. The page also credits Phosphor Icons (phosphoricons.com),
uisfx (uisfx.com) for sound effects, the open-source libraries Eclipse uses
(AndroidX, Media3, LibVLC, AdbLib, ZXing, AndroidSVG, Kotlin) and the
Marketplace, Jellyfin and Navidrome projects. Back returns focus to **About**.

**Network** shows the active connection and nearby Wi-Fi networks,
strongest first, with signal-strength icons shared with Control Centre. Wi-Fi
discovery requires location permission and Android Location enabled; Android
may throttle refresh scans. Selecting a connection opens an animated two-pane
detail page. IP addresses, gateway and DNS are shown for the active connection;
IP mode, static addressing, DNS and existing auto-connect settings are edited
through **Configure in Android**. Eclipse does not pretend to save restricted
Android settings.

Optional **Settings → Permissions → Local ADB controls** can connect to and forget Wi-Fi networks when
the device exposes those shell commands. New connections offer an auto-connect
choice. Enable TCP ADB yourself (for example, from an already authorized computer:
`adb tcpip 5555`), enter the port, and approve Eclipse's debugging key on the TV,
selecting **Always allow from this computer** if offered. Eclipse saves the
opt-in, port, and key, and shares one authorized connection across Settings and
Network page visits instead of authenticating for every command. Disabling
Local ADB closes that connection.
The client only connects to `127.0.0.1`; pairing-code/TLS wireless debugging is
not supported. It uses `com.tananaev:adblib:1.3` (BSD-3-Clause). Keys stay in
app-private, non-backed-up storage. This is a separate authorization from your
computer's ADB key, is off by default, and grants powerful debugging access.
TCP ADB can expose the TV to its network; disable debugging when no longer
needed. Turning Eclipse's controls off does not disable Android debugging or
revoke authorization; use Developer options for that. Reboots/network changes
may require reconnecting; some firmware disables TCP ADB after reboot and Eclipse
cannot re-enable it without privileged access. Forgetting the active Wi-Fi
network disconnects the TV.

A user's page contains the reset action for that user's Home preferences and a sidebar
action to delete the user. Name and colour changes save immediately, and setting a new
PIN opens a confirmation prompt before saving. The selected user colour is used for
their profile and, when automatic glow is off, their static glow.
In **Settings → Users**, the active user appears first and **Other users** appear
alphabetically; **New User** stays in the footer. Open **User switcher** to choose
alphabetical or most-recent-sign-in order for the switcher only. Most recent is the
default; an existing saved choice is retained. The remote's user switcher opens at
the first profile in that order. Signing
in plays the **Welcome, [username]** animation with its welcome sound, then the Home reveal sound as
that user's Home appears with the first tile focused. The same sound plays
whenever Home appears after the Welcome intro, including launch, app updates and
waking the TV. Opening the switcher signs
out the current profile. Select a profile and enter its PIN if set, even when
returning to the same profile. Manage users in **Settings → Users** after signing in.

**Show users on startup** in **User switcher** is off by default. When on,
Eclipse opens the user picker on TV startup, wake, or when the launcher restarts after an app update. When off, Eclipse continues
the current session without showing the picker, unless the previous session
was signed out. Back and Home do not restore a signed-out session.

Under **Settings → Apps**, **Unhide apps & inputs** lists only hidden Eclipse
apps, TV inputs, and Android apps for the current user. Select a tile once to
restore it. **Map TV inputs** changes port assignments, and live previews are
controlled per input through **Tile settings → Live Thumbnail**.
On a fresh installation, choose Eclipse as the default Home app and enable
**Eclipse remote shortcuts** in Accessibility settings when prompted. Eclipse
then guides you through remote button mapping,
the first user (with an optional PIN), and a Home layout. The initial Select
press has no timeout and is also mapped. Other unavailable remote buttons are
skipped after 15 seconds; mapping can be adjusted later in
**Settings → Devices**. Setup resumes after interruption.
Outside Eclipse, Settings retains its normal behavior, and a mapped Back button
performs Android Back. Some TV firmware intercepts buttons before
Android can deliver them to Eclipse.
Some devices may still launch another Home app even after selecting Eclipse;
check the device's Home settings if setup reports this.
Settings and Marketplace are favourites by default. Existing users keep their
saved favourites. The Android Settings app tile is always hidden, while the
Android Settings shortcuts remain available.
Other Android apps are hidden by default unless Eclipse has a matching built-in
icon. They can be restored via **Settings → Apps → Unhide apps & inputs**;
existing users keep their current app visibility.
The Coverflow drawer shows only non-favourites, without a favourites separator;
standalone Grid and List layouts retain their sections.

