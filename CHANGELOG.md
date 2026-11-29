# Changelog

## 1.0.6 (2026-11-29)

- The screen dim and the time readout on a floating player now wait for a click
  as well. Hovering alone no longer brings them up before the other controls.

## 1.0.5 (2026-11-29)

- A floating player now shows just the video until you click it. The playback
  controls and the tuck arrow stay out of the way while you hover, and one
  click brings them back. Move the pointer off and they go away again.
- When you peek at a tucked player, the frosted strip and its arrow step aside
  while the video is out, then come back when the player tucks in again.
- Dragging a tucked player back onto the screen no longer leaves the controls
  stuck on the video.

## 1.0.4 (2026-11-19)

- A fullscreen player no longer carries the dim that comes with the controls. The
  control layer is where that dim lives, so fullscreen switches the layer off and
  gives the picture the screen. A press brings the controls, and their dim, back
  for a few seconds, and leaving fullscreen restores the layer.

## 1.0.3 (2026-11-19)

- A tucked player that goes fullscreen is no longer frosted. The frost is a blur
  on the video itself, so double-clicking a strip used to fill the whole screen
  with a blurred picture. Fullscreen now clears it and shows the video as it is,
  and the strip's own chrome stays out of the way until you come back.

## 1.0.2 (2026-10-31)

- Double-click the video in the sidebar media controls to go to the tab it plays
  in. A single click still plays or pauses, and now waits a moment to see whether
  a second click is coming.
- Tabs that are still called New Tab are left alone: their video is not shown in
  the sidebar and no player window opens for them. The same goes for an
  `about:newtab`, `about:home` or `about:blank` address.
- A new **Ignored domains** field takes a comma separated list of domains. Videos
  from those domains, subdomains included, are left out of the sidebar preview and
  no player opens for them. The list applies as soon as it is changed.
- The video in the sidebar is fitted to its own shape. A tall clip, like the ones
  Grok renders, gets a shorter, narrower box instead of the sidebar's whole width
  and every pixel of height it is allowed to lend, which used to leave a black band
  around a much smaller picture. The box follows the picture in hand when a page
  reports its video size late.

## 1.0.1 (2026-10-22)

- Default sidebar previews to 30 fps, with 15 and 60 fps choices. Limit copying
  to one frame awaiting display and keep previews moving in background tabs.
- Measure sidebar layout when it changes, with frame tracking during card
  transitions. Fall back to a floating player when the sidebar stays unavailable.
- Make diagnostic logs opt-in and queue writes across browser windows, with a
  system-module queue that keeps running after a window closes.
- Keep sidebar previews and keyboard controls working across multiple Zen
  windows, including when one window closes.
- Clean up timers, tab listeners, and native resize hooks when the mod unloads,
  so it can be enabled again without restarting Zen.
- Keep preview fallback requests tied to the correct tab, and stop preview
  callbacks after a failed copy or when the video leaves the page.
- Apply sidebar and tracing settings immediately. Sidebar playback buttons now
  support keyboard focus and activation.
- Ignore malformed player size, location, and strip-width preferences.
- When YouTube goes to the next video, the player keeps its place instead of
  jumping to the bottom right.

## 1.0.0 (2026-10-22)

First public release for Zen Browser. Tuck a floating video into a screen edge
when it covers your work, then bring it back without interrupting playback.

- Tuck and restore the player with a right-click, the arrow button, or
  `Ctrl+Alt+T` while a Zen window has focus. Drag past an edge to tuck it there.
- Enable hover peeking to reveal the video temporarily, then tuck it again when
  the pointer leaves. This is off by default.
- Choose how much of the tucked player stays visible, and set a preferred player
  size and opening location. The default is to remember the last size and location.
- Watch a video in Zen's sidebar while browsing other tabs, with play/pause and
  a pop-out button. This experimental preview is enabled by default; it runs at a
  lower frame rate and uses the regular player for protected video.
- Optionally open a floating player when you switch to another application with
  the video's tab selected.

Zia is optional. When installed, its tuck button is replaced, its own tucking is
disabled, and its minimize button is removed from the player.

See the [README](README.md#install) for installation and the
[settings guide](docs/settings.md) for options.
