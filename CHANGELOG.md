# Changelog

## v1.3.0 (2026-12-07)

A polish release. The look is the same. The changes are fixes and finishing touches found by
running every layer on Jellyfin 12.0.0 in the desktop, TV and phone layouts.

Fixed:

- Section titles on the pages Jellyfin draws with React (Genres, Suggestions, the display
  settings) now use the pixel font, like every other section title.
- Desktop: the striped line under the header no longer disappears when the page is scrolled.
- Desktop: a long title on a detail page no longer touches the Play button.
- TV: detail pages no longer start underneath the header line.
- Phone: a long title on a detail page took most of the screen and could run off its right
  edge. It is smaller there now, and a word that is still too wide breaks.
- TV, banner: the slide picker was cut off below the banner but could still take focus, so
  the remote seemed to lose its place. The picker now sits beside the buttons.
- TV, Memphis palette: the Play button on detail pages had the same yellow fill as the focus
  cursor. It is now an outline until it has focus.
- Banner: in short windows and on 720p screens a two-line title could push the top of the
  text out of the banner.
- Banner: after a mouse click on one of its buttons the rotation stayed paused until
  something else on the page was clicked.

Changed:

- The banner has a phone layout: the text uses the full width and the slide picker is
  easier to tap.
- The banner loads its list again after something has been played, so the resume entry and
  its progress bar are current. It also fetches the next slide's artwork ahead of time, and
  no longer shows the previous slide's logo while a new one loads.
- Banner buttons only show the focus ring for keyboard and remote focus, not after a mouse
  click (in browsers that can tell the difference).
- Controls that kept Jellyfin's stock blue now follow the palette: the video player's seek
  bar and volume slider, the loading spinner, switches and list icons.
- Sort and filter menus, chips, tooltips and pop-up messages have square corners like
  everything else. Dialog titles and the headings inside dialogs use the pixel font at a
  readable size.
- Video player: the time, duration and "ends at" texts use the mono face.

Updating from v1.2.0: replace the files, restart the container, and change `?v=1.2.0` to
`?v=1.3.0` in Custom CSS. See "Updating" in the README.

## v1.2.0 (2026-11-15)

First public release.

- Base layer `retro.css`: VT323 titles, square corners, TV focus styles, Amber palette.
- Palettes: Memphis (`retro-memphis.css`) and Arcade (`retro-arcade.css`).
- Optional layers: Memphis shapes beside section titles, "Now Showing" banner on the home
  tab, CRT overlay (scanlines, vignette, rounded corners) that is removed during playback.
- Docker wrapper for the official Jellyfin image that serves the files from Jellyfin itself.
