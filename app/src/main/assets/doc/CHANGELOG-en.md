******

### Release History

******

## v3.5.2

###### 2026/12/03

* `Fixed` When the plugin appearance differs from the system (for example a light system with the plugin following a dark AutoJs6), a cold start first showed the system's night mode and language and then jumped to the plugin's. The plugin now remembers the last AutoJs6 language, night mode and theme color, so the first screen of a cold start already uses them; on Android 12 and later it also tells the system its appearance, so from the second start after installation the splash screen uses it right away too (on Android 11 and earlier the splash screen still follows the system)
* `Fixed` The Undo buttons of the bar shown after deleting images and of the editor used a word for revoking (for cancelling a download in Arabic) in the French, Spanish, Russian and Arabic interfaces
* `Improved` Updated the links to autojs6.com to their GitHub addresses (the domain expires in March 2027)

## v3.5.1

###### 2026/11/20

* `Improved` The release history page expands and collapses by version: a collapsed version shows its date and the number of entries per category, an expanded one names each category once; all versions can be expanded or collapsed at once, and the newest one opens expanded
* `Improved` The release history page is titled "Release history" with the plugin name as the subtitle; "Release history" in the menus of the viewer and the editor opens this page (it used to show the raw text in a dialog)
* `Improved` Rewrote the instructions shown in Plugin Center in five parts: getting started, main features, using it in scripts, requirements and FAQ

## v3.5.0

###### 2026/11/17

* `Hint` With PNG output, gallery.convert in scripts now writes a lossily compressed PNG when quality is given (quality used to be ignored and PNG was always lossless); leave quality out or set it to 100 for a lossless PNG
* `Added` Lossy PNG compression: with PNG as the format, the converter, batch conversion and the editor's save dialog offer a "Lossy compression" switch (off by default); turning it on enables the quality slider and allows slight color differences for a smaller file. The difference is bounded (at most 1 level per color channel at quality 90 and above), transparency is unchanged, and the image is not reduced to 256 colors
* `Added` Lossily compressed PNG can use "Target file size", which picks the highest quality that stays within the target
* `Improved` gallery.convert in scripts accepts targetBytes for PNG output (AutoJs6 6.8.1 or later when the options name format "png"); with quality given and PNG as the save format, gallery.edit opens the save dialog with "Lossy compression" on

## v3.4.4

###### 2026/11/16

* `Fixed` Appearance settings reported AutoJs6 as unavailable even when installed and enabled, preventing its language, night mode and theme color from being followed

## v3.4.3

###### 2026/11/07

* `Fixed` In the AutoJs6 file manager, the options "View as album" and "Convert images" of this plugin no longer appear in English in other interface languages

## v3.4.2

###### 2026/11/07

* `Improved` The AutoJs6 file manager groups the menu options of this plugin under the submenu "3-Maple Image", named as in the Plugin Center (requires AutoJs6 6.8.1 or later)

## v3.4.1

###### 2026/11/04

* `Fixed` 3-Maple Image and file names appeared in the wrong order in Arabic interface titles
* `Improved` Release history entries support keyboard focus and are read as complete versions by screen readers

## v3.4.0

###### 2026/10/15

* `Hint` The AutoJs6 script object gallery requires AutoJs6 6.8.0 (build 5439) or later; viewing, editing and converting in the file manager still require build 5352
* `Hint` Through gallery a script only handles files it can access itself: AutoJs6 opens the images and hands them to the plugin, AutoJs6 writes the results, and a pick only returns images the script can read
* `Added` Pick images from scripts: AutoJs6 scripts can call gallery.pick to open the 3-Maple Image picker and let you choose one or more images (the script can limit the count and the image types); the script receives each image's path, dimensions, size and capture time. Without photo access the plugin asks you first
* `Added` View from scripts: gallery.view opens the images a script names in the 3-Maple Image viewer; the script learns which one you are looking at and can close the viewer
* `Added` Edit from scripts: gallery.edit opens an image in the 3-Maple Image editor; after you save, AutoJs6 writes the result (by default next to the original as name_edited), and leaving without saving gives the script null
* `Added` Convert from scripts: gallery.convert converts an image without showing anything, with the converter's options (format, quality, size, target file size, background color, keep EXIF), by default next to the original as name_converted

## v3.3.0

###### 2026/10/15

* `Hint` The settings are regrouped into Appearance, Albums and grid, Viewer, Editing and output, Media management, Storage and About; your existing choices are kept
* `Hint` Location is still hidden by default and still removed when saving; turn on Settings > Viewer > Show location when you need it
* `Added` Slideshow: viewer menu (top right) > Slideshow, with an interval (1 to 60 seconds), in order or random, play backwards, loop, include animated GIFs, and a transition (None, Fade, Slide); while it plays the buttons hide and the screen stays on, and a tap pauses it
* `Added` Set as wallpaper: viewer menu > Set as wallpaper; a crop frame with the shape of the screen chooses what shows, on the Home screen, the Lock screen or Both
* `Added` Share a copy: viewer menu > Share a copy shares a full-size copy without metadata (camera, date, location and so on) or a copy made smaller by its long edge (1080, 1920 or a custom number of pixels); the menu also adds Edit with another app
* `Added` Show location (Settings > Viewer): the details show the coordinates of where a photo was taken, with Open in map; while it is on, saving from the editor, the converter and batch conversion offers Keep location
* `Added` Extended details (Settings > Viewer): the chosen details show as text at the bottom of the viewer and hide with the buttons: path, resolution, file size, date taken, date modified, camera, shutter and aperture, focal length, ISO and location
* `Added` Viewer gestures (Settings > Viewer): One-finger zoom (double tap, keep the finger down and drag up or down), double tap zooms to 2.5x or actual pixels, maximum zoom (5x, 10x or actual pixels), tap the edges to turn pages, swipe down to close, swipe on the left for brightness
* `Added` Viewer display (Settings > Viewer): screen orientation (follow the system, keep the orientation it opened in, follow the image shape), black background, maximum brightness, hide the system bars, keep the screen on, thumbnail strip, highest quality
* `Added` Albums and grid (Settings > Albums and grid): album and image columns (separately for portrait and landscape), thumbnail corners and spacing, crop thumbnails to squares, file type badges, image counts, album names on one line, play animated thumbnails, and album covers from the newest or the oldest image; an album can also have its own: select one image in it and choose More > Set as album cover
* `Added` Tablets, foldables and landscape: in a wide enough window the home screen shows the albums on the left and the open album on the right; in landscape the viewer's thumbnail strip moves to the right side; folding, unfolding, rotating or split screen keeps the open album
* `Added` Keyboards and remote controls: the focused image or album in a grid has a clear outline; in the viewer the left and right arrow keys and Page Up / Page Down turn pages; the delete key (Backspace or Delete) deletes the current image, and in an image grid the selected or the focused images
* `Fixed` On Android 11 and later, undoing an overwrite or a saved rotation asked for the system confirmation twice for the same image
* `Fixed` Double tapping and dragging to zoom first jumped to 2.5x before zooming
* `Fixed` On Android 7, renaming an album left an album with the old name in the list, whose images could not open
* `Improved` Screen readers (TalkBack): each image in a grid reads its file name and date; the settings group titles are headings to jump between
* `Improved` The text in the viewer's top bar and at its bottom is now pure white, so it stays readable over bright images
* `Improved` With Remove animations turned on in the system, page turns by key and slideshow transitions in the viewer no longer animate either
* `Improved` The thumbnail cache size follows the phone's free space (smaller when space is low, at most 250 MB); when memory runs low or the app has been in the background for a while, the gallery releases the memory it holds

## v3.2.0

###### 2026/10/15

* `Hint` Requires AutoJs6 6.8.0 (a development build from 2026-10-15 or later, or a stable build, with build number 5352 or higher); earlier development builds also numbered 5352 do not meet this requirement
* `Hint` Hosts without protocol v24 ignore all of this plugin's file manager actions, including viewing an image, viewing selected images, browsing a folder as an album, editing, conversion and batch conversion
* `Hint` An overwrite can be undone once, from its notice: when editing or converting in this app, a backup of the original is kept until the next overwrite (images over 256 MiB warn first that undo is not possible); when editing or converting from the AutoJs6 file manager, undo is available for 8 seconds
* `Added` Redesigned editor: the top bar has Undo, Redo, Compare (hold to show the original) and Save; tools are grouped into Transform, Adjust, Filters, Draw, Annotate and Text; the canvas can be zoomed with two fingers and dragged
* `Added` Filters: 14 of them (such as Mono, Sepia, Vintage, Film, Fade), with adjustable intensity, and they combine with adjustments
* `Added` Adjust adds Exposure, Hue, Highlights, Shadows, Sharpen and Vignette
* `Added` Transform adds Resize: by percentage, by long edge or to a custom width and height (with locked aspect ratio)
* `Added` Annotate: rectangles, ellipses, arrows and lines, drawn by dragging on the image, then moved and resized; rectangles and ellipses can be outlined or filled
* `Added` Long-press the canvas to pick a color: a magnifier shows the pixels under your finger and the color value, which becomes the brush and annotation color when you lift
* `Added` Saving offers Overwrite the original (off by default) and Keep capture details (camera, date and exposure settings; location is always removed), and shows the file name that will be saved
* `Added` Rotated images can be saved from the viewer: JPEG only gets a new orientation tag and is not recompressed; PNG and WebP are re-encoded. This can be turned off in Settings > Viewer > Offer to save rotations
* `Added` The converter uses the same settings layout as batch conversion, and it can overwrite the original too
* `Added` From the AutoJs6 file manager: Edit image and Convert image can overwrite the original; View image can delete the opened or selected images, which go to the AutoJs6 Trash and can be restored with Undo (other images of the folder reached by swiping cannot be deleted)
* `Fixed` "Edit image" and "Convert image" missing from image files' "More" menus in the AutoJs6 file manager
* `Fixed` On Android 15, renaming or deleting images on a storage card asked for a system confirmation, even for images saved by this app
* `Fixed` On a phone in landscape, an editor tool panel (such as Brush) could fill the screen and hide the image and the OK button; panels now take at most half the screen and scroll the rest

## v3.1.2

###### 2026/10/14

* `Hint` Batch conversion from the AutoJs6 file manager needs an AutoJs6 version with a More button in its selection bar, which the released AutoJs6 versions do not have yet; until then, convert in batches from the albums of this plugin
* `Added` Batch conversion: select images in an album and choose More > Convert to convert them all with one set of settings (format, quality, original size / percentage / long edge, clockwise rotation, JPEG background for transparency, whether to keep safe EXIF data)
* `Added` Batch-converted images are saved next to their originals as <name>_converted and never replace them; albums that Android does not let apps add images to (such as Download) save into a folder of the same name under Pictures
* `Added` A batch shows its progress and can be cancelled at any time (the image being converted is saved completely or not at all); images that could not be converted are listed with the reason and can be retried with the same settings
* `Added` In the AutoJs6 file manager, Convert images works on selected images: the new images are saved next to the originals, and only when every image converts, so a failure leaves no new file
* `Fixed` After opening an image from an album, the next or previous image sometimes kept loading, and Print stayed unavailable

## v3.1.1

###### 2026/10/14

* `Hint` Hiding an album puts a .nomedia file into its folder, so other gallery apps no longer show its images either (nothing is deleted); on Android 11 and later it needs All files access first. To leave an album out of this gallery only, use Exclude
* `Hint` Exclude only affects this gallery: excluded albums disappear from the album list, all images, favorites and search, the files on the device stay as they are, and Settings > Excluded folders brings them back
* `Added` Multi-select in the album list: long-press an album to pin, exclude, hide, delete whole albums (to the recycle bin, with undo) or rename an album
* `Added` Pinned albums come right after Favorites, before the other albums, with a pin mark
* `Added` Settings > Hidden folders lists hidden folders and shows them again, and can list them at the end of the album list (browse and share only)
* `Added` Sorting moves to a dialog: random order and groups by day or by month (the group title stays at the top), optionally for the current album only; the album list sorts by name, date modified, date taken or number of images and remembers it
* `Added` Search: the home screen searches album names and file names, and an opened image pages through the results; inside an album the search filters by file name
* `Fixed` Moving an image from a storage card into an album on the internal storage (or the other way round) left it on its old storage, in another album with the same name, and copies always went to the internal storage; both now land in the chosen album
* `Fixed` On Android 7-10 deleting, moving or renaming images on a storage card could leave copies behind or create stray folders on the internal storage; these versions do not let apps change a storage card, so such images now stay as they are with a message

## v3.1.0

###### 2026/10/14

* `Hint` Deleted images go to a recycle bin first: on Android 11+ the system's (other gallery apps see it too), cleared by the system after about 30 days; on Android 7-10 the app's own, kept for 30 days and using at most a tenth of the free space (up to 2 GiB), removed together with the app. It can be switched off in Settings > Recycle bin; deleting then asks first and cannot be undone
* `Hint` On Android 11+ the system confirms each batch that deletes, moves or renames images saved by other apps; turning on Media management (Android 12+) in Settings > Storage permission removes these confirmations
* `Added` The image grid supports multi-select: long press an image to start, tap to add or remove, keep the finger down after the long press and drag to select a range (the grid scrolls near the top or bottom), select all or invert; share, favorite, move, copy or delete several images at once, rename one or show details
* `Added` A deletion can be undone from the bar at the bottom; the home screen menu gains Recycle bin, which shows the days left for each image and restores, deletes forever or empties
* `Added` Move and copy offer an album or a new album in Pictures, with recently used albums first; when the target already has images with the same names they ask once: keep both (a number is added to the new name), skip, or replace (the existing images go to the recycle bin); batches show progress and can be cancelled; moving and renaming can be undone
* `Added` Favorites: favorite images are gathered in the Favorites album at the top of the album list; on Android 11+ Sync system favorites in Settings lets other gallery apps see them
* `Added` Opened from an album, the viewer gains a heart button in the top bar, and Delete replaces Open with in the bottom bar; Open with, Rename, Move and Copy are in the top right menu
* `Added` Images in authorized folders can be deleted (for good, after a confirmation, without the recycle bin) and renamed
* `Dependency` Added Room 2.8.1 to keep the favorites and the Android 7-10 recycle bin records

## v3.0.0

###### 2026/10/13

* `Hint` Launched on its own, the app asks once for photo access (photos and videos on Android 13+, storage on older versions) to show your albums; if you refuse it never asks again by itself, viewing, editing and converting keep working through the system picker, and you can grant access later from the home screen or Settings > Storage permission. Opening images from AutoJs6 or other apps never asks for any permission
* `Added` The home screen becomes an album view: images on the device grouped by folder (cover, name, count), or a flat view of all folder contents; the image grid offers 3-6 columns (menu or pinch), sorting by name, date modified, date taken or size remembered per album, a fast scroller with a date hint and pull to refresh
* `Added` The viewer pages through the whole album with left and right swipes, a thumbnail strip jumps to a page on tap, and the grid returns to the last image viewed
* `Added` Rotate an image with two fingers; it snaps to the nearest quarter turn on release, changes the display only, can be undone and can be turned off in Settings > Viewer
* `Added` A new Storage permission page in Settings shows the current access, grants it again, manages selected photos on Android 14+, adds or removes authorized folders (shown as albums even without photo access) and offers the optional All files access
* `Added` The folder menu of the AutoJs6 file manager gains View as album, which shows the folder's images as a grid and opens its subfolders
* `Dependency` Added Navigation Compose 2.10.2 for navigation between the home screen and album pages

## v2.1.0

###### 2026/10/13

* `Hint` The APK now carries libandroidx.graphics.path.so, a native library bundled with Jetpack Compose (about 10 KB each for arm64-v8a, armeabi-v7a, x86_64 and x86); the plugin itself still contains no native code and remains one universal APK
* `Hint` The first few launches after installation are a little slower on older devices until the system finishes its background optimization
* `Added` The whole interface moves to Material 3 (Jetpack Compose): home, settings, about, release history, viewer, editor and converter are rebuilt, follow the theme color and dark mode, and support large fonts and right-to-left layouts
* `Added` The editor toolbar becomes grouped tool strips with icons and labels (transform, adjust, draw, text); the parameter panel follows the active tool, and the text, save and palette dialogs are rebuilt
* `Added` The converter turns from a dialog into a full page form that shows only the inputs of the current resize mode, with the output resolution, estimated size and suffix pinned at the bottom
* `Added` The viewer bottom bar now offers Details, Rotate, Edit, Share and Open with; images opened from the standalone home or from another app can go straight to the editor and save the result
* `Fixed` The in-app release history page was blank (the ## version headings of the generated file were not recognized)
* `Fixed` After switching the app language to Arabic, pages that were already open kept a left-to-right layout
* `Fixed` In light mode the status bar icons of the viewer and editor followed the page theme and turned dark, so they were invisible over the dark canvas
* `Improved` Plugin Center icons use the sizes, positions, light and dark artwork, and circular backgrounds adjusted in Icon Studio, retaining reproducible sources and parameters
* `Improved` Android App info icons share Icon Studio artwork and light/dark backgrounds while preserving transparent Plugin Center artwork and existing launcher choices
* `Improved` Icons are unified as Material 24 dp vectors; bitmap icons and unused color, style and string resources are removed
* `Improved` A built-in startup baseline profile lowers the home cold start cost of the interface migration once the system has run its background optimization
* `Dependency` Added Jetpack Compose BOM 2026.09.00 for the user interface migration
* `Dependency` Added the Glide Compose integration 1.0.0-beta10 for image loading in Compose screens
* `Dependency` Upgraded Glide 5.0.5 -> 5.0.9
* `Dependency` Upgraded the AutoJs6 Gradle Platform Versions and Native Alignment plugins 1.9.0 -> 1.9.1

## v2.0.0

###### 2026/10/04

* `Hint` The application ID changes from io.github.supermonster003.autojs6.plugin.imageviewer / io.github.supermonster003.autojs6.plugin.imagetools to io.github.supermonster003.autojs6.plugin.three.maple.image. Android installs this as a separate app; existing apps and data can remain, and settings are not migrated automatically
* `Added` Image Viewer and Image Tools are combined in 3-Maple Image, with viewing, editing and format conversion in one app
* `Added` A standalone home screen opens local images, starts editing or conversion, and saves the result to a chosen destination
* `Added` Language, dark mode, theme color and four launcher icon choices are available in the shared settings layout

## v1.3.1

###### 2026/09/19

* `Fixed` SDK XML v4 parsing warnings with AGP 9.1 and APK native alignment checks incorrectly triggered by JVM unit-test assembly tasks, using shared build plugins 1.8.3
* `Improved` Raise compileSdk and targetSdk to 37 (Android 17); the plugin's behavior does not depend on the new target

## v1.3.0

###### 2026/09/13

* `Added` Local release history is available from the interface, with localized text and an English fallback
* `Improved` Release packages are checked for a complete signing configuration, exact APK contents and reproducible documentation

## v1.2.0

###### 2026/09/12

* `Added` Redesigned the viewer as an immersive full-bleed screen: the image now fills the whole window under the status and navigation bars, and the top and bottom bars are translucent overlays that hide or return with a single tap
* `Added` Overlay title bar with the file name, a `3 / 12` style page counter while browsing a folder or a selection, and a top-right menu hosting `Reset zoom` and `Print / Save PDF`
* `Added` Bottom action bar with icon buttons for `Details`, `Rotate`, `Share`, and `Open with`, plus a floating pause / resume button that appears only for animated GIFs
* `Added` Image details now open in a draggable bottom sheet with the file name, MIME type, size, resolution, decoded color information, and EXIF fields; swipe down, tap the image, or press back to close it
* `Improved` Edge-to-edge system bar and display cutout handling, so the layout stays fully visible on Android 15 and later instead of being covered by system bars
* `Improved` Every icon control carries an accessibility description matching its former text label
* `Improved` Build verification rejects accidental native dependencies and produces a JSON report

## v1.1.0

###### 2026/08/31

* `Hint` AutoJs6 host build 5276 or later is required for explorer-action v12 same-folder browsing and explicit multi-selection
* `Added` Browse supported images in the same folder by swiping in natural filename order, or open an explicit selection of up to 128 images while preserving the host selection order
* `Added` Enhanced viewer gestures with focal pinch zoom, 2.5x double-tap zoom, 90-degree view rotation, a transient zoom indicator and pause/resume controls for animated GIFs
* `Added` On-demand EXIF details with automatic correction of all 8 orientation variants and hidden GPS coordinates, plus decoded pixel depth and color space when available and printing or saving the full image as PDF
* `Added` HEIC / HEIF support on Android 9 or later and AVIF support on Android 12 or later, backed by real decoder capability probes and clear unsupported-format messages
* `Added` Tiled viewing for huge JPEG / PNG and static HEIC / HEIF images, using a bounded preview and high-resolution tiles for the visible region within a capped memory budget
* `Improved` Hardened every entry path with strict explorer-action v12 request, target, content, size and direct-child validation while retaining temporary read-only access and no storage or network permissions
* `Improved` Expanded the localized interface and user documentation in 10 languages, including a five-image gallery captured from the real Android UI
* `Dependency` Added AndroidX ExifInterface 1.4.2 for read-only EXIF metadata parsing

## v1.0.1

###### 2026/08/08

* `Fixed` Enabling the plugin in the AutoJs6 plugin center failed because the service returned an empty binding (onNullBinding)
* `Improved` Leaner plugin name and description with consistent wording across all language documents

## v1.0.0

###### 2026/08/02

* `Added` First release of Image Viewer: a `View image` primary action for the AutoJs6 file manager, opening supported image files in a dedicated viewer with a single tap
* `Added` Support for 8 extensions, BMP / GIF / JFIF / JPE / JPEG / JPG / PNG / WEBP, decoded by Android and Glide, with animated GIFs playing automatically
* `Added` Viewer with fit-to-screen display, focal pinch zoom up to 5x, one-finger panning, double-tap restore, and tap-to-hide controls
* `Added` File name in the title bar, MIME type, file size, and decoded resolution in the information bar, plus `Reset zoom`, `Share`, and `Open with another app` actions (excluding the plugin itself)
* `Added` Isolated file manager and external `ACTION_VIEW` entries, both gated by temporary read-only content URI grants and item-by-item validation, with an 8 TiB per-file cap and no storage or network permissions
* `Added` Plugin service registered on explorer-action protocol version 2, requiring host build 5269 or later
* `Added` Plugin metadata, UI, instructions, and documents in Simplified Chinese, Traditional Chinese (Hong Kong / Taiwan), English, French, Spanish, Japanese, Korean, Russian, and Arabic
* `Dependency` Introduced Glide 5.0.5 as the image decoding and rendering engine
