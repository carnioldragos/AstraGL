# Changelog

All notable changes to AstraGL Player are documented here.

## [1.3.0] — 2026-12-14

### License
- **The player is now free**: every feature, with no watermark and no playback
  limit. Only **AI Interpolation (RIFE)** needs a license. It is fully unlocked for
  the first 3 days, then runs 5 minutes per session (counted only while a film plays
  with interpolation on); a notice comes one minute before, and afterwards the film
  continues at its original frame rate until activation.

### Motion
- **AI Interpolation.** In-between frames are now created by a neural network
  (RIFE 4.6) running on your graphics card, fine-tuned for film. Pans, faces and
  fast action move far smoother and cleaner than before. It works whenever
  interpolation is on (the Interpolation button turns both on and off).
- A film opened right after starting the player now waits a moment until AI
  Interpolation is ready, instead of starting with standard interpolation. A
  passing decoding error no longer moves the whole film to the slower standard
  decoder (where AI Interpolation cannot run): the player retries first.
- **AI resolution: Auto, 832×352 or 640×288.** A new list in the settings panel
  sets the size the AI works at. Auto (the default) starts at 832×352 and steps
  down to 640×288 by itself if the graphics card cannot keep up, instead of
  dropping to standard interpolation; the panel shows what is running. Auto
  remembers its choice separately for 4K films and for the rest, so one demanding
  4K film no longer lowers the resolution for a 1080p one.
- **AI first, real frames otherwise.** The older block-motion interpolation is now
  off by default: while the AI model loads or switches resolution, the film plays
  its own real frames instead of a lower-quality guess.
- **Interp Strength** slider (default 80%) sets how smooth motion looks, from film
  to fully fluid, over its whole range, and fast action keeps that same strength
  instead of being held back.
- **Sharper fast pans.** The AI model now estimates large camera movements at a
  coarser scale first, so fast panning shots come out clearer, with fine text
  (credits, signs) kept as clean as before.
- **RIFE Confidence** (on by default): when people or objects sweep in front of the
  camera, uncertain areas get a soft motion blur instead of tearing. Scenery seen
  through car windows, with reflections on the glass, is no longer doubled.
  The subject the camera follows stays sharp. Ordinary scenes are not affected.
  Interpolation itself is never reduced, so fast scenes stay fully smooth; only
  the soft motion blur is added where tearing would show.
  The blur follows the camera movement, so it covers doubled background next to
  the subject the camera follows. It fades in gradually instead of switching on
  at once, and starts fresh after every scene cut, so entering a busy scene or
  cutting to a new shot no longer causes a small stutter.
- **Fast pans without fragments.** On very fast camera pans the per-pixel check
  of AI interpolation used to leave small pieces of the previous frame behind;
  it now eases off gradually as the pan speeds up and comes back gradually after
  it, so fast pans stay clean and smooth, with no stutter from switching.
- **Static text over pans** (credits, burned-in titles, channel logos) no longer
  flickers, with AI or standard interpolation: it stays on the real frames while
  the picture behind it moves smoothly.
- **Even motion on every monitor.** The player picks the drawing rhythm that gives
  each image the same time on screen: 3+3 refreshes at 144 Hz, 5+5 at 240 Hz, and
  likewise from 100 Hz up to 600 Hz. On 60 Hz monitors every refresh now shows its
  own position, in equal steps.
- **Scene Cuts** (on by default, for AI and standard interpolation): shows the real
  frame on hard scene cuts instead of a faint blend of the two scenes. Flashes and
  explosions are no longer taken for scene cuts. With the option off, standard
  interpolation keeps moving through flashes instead of pausing.
- Scene cuts, flashes, lightning and explosions keep moving smoothly, and smooth
  motion resumes right after a cut.
- Films start and resume without the stutter of the first seconds, including 4K
  HDR films opened right after starting the player.
- No more one-second stumble right after a film starts: compiled picture
  shaders are now all kept ready between launches (the cache was too small).
- **TV broadcasts converted to 30 fps** (a 24 or 25 fps film with one frame
  repeated in every 5 or 6) are detected when the film opens and played at their
  real frame rate, so motion no longer hitches several times a second.
- **Burned-in subtitles and text over moving pictures** are detected and kept on
  the real frames: no broken letters, no motion blur over the text, and the
  subtitle band at the bottom stays clean while the scene behind it pans.
- Objects that move only a little (a face, a hand) next to fast motion are no
  longer smeared; fire and chaotic action no longer leave torn patches; thin
  fixed lines over a moving picture (a rifle scope cross) stay steady.
- Smoother 4K playback with AI Interpolation: the heavy checks run once per frame
  pair instead of on every drawn image, and AI work is scheduled between screen
  refreshes, so fewer refreshes are missed on native 4K films.
- **AI resolution Auto** now really steps down to 640×288 on 4K films when the
  graphics card cannot keep up, and switching resolution during playback no
  longer crashes.
- Interpolation is on again for small videos (below 480p).
- TV broadcast detection (one repeated frame in every 5 or 6) now looks only at
  30 fps films: 24 fps animation was sometimes mistaken for it and stuttered until
  the player was restarted.
- Films start with picture and sound together: the image no longer runs ahead of
  the sound or stands still for 2 seconds at the start.
- The fast decoder is retried twice when it fails to start, before the player
  falls back to the slower one.
- No more stutter in the first minute of HDR films with many chapters: their
  chapter preview images are now made from a single key frame, at low priority,
  and are kept on disk (each one costs 0.4 s of processor time instead of up to 8 s).

### Picture
- **Details Auto is on by default**: Fine, Medium and Large Details are set by
  the player for each film.
- **Source De-halo** (on by default, 720p and lower): many 720p releases were
  sharpened before encoding and carry a thin dark or bright line along strong edges.
  The player now evens out that line before its own detail filters, so they no
  longer make it stronger. Highlights, reflections and hair are left alone.
- **Smoother diagonal edges when enlarging** (SD, 720p and 1080p on a larger
  screen): on clear edges the enlargement now follows the direction of the edge,
  so stair-stepped diagonals come out as continuous lines, closer to the 4K
  original. Textures and grain are enlarged as before.
- **Edge AA** is gentler by default (0.30 up to 720p, 0.20 up to 1080p) and now
  leaves fine textures alone: it was smoothing detail such as sparkle on fabric,
  while the new enlargement already smooths diagonal edges.
- **Micro Contrast** is stronger by default (0.70, was 0.50), for SDR and HDR films
  alike, and Reset returns to it.
- **Smaller films are enlarged like mpv** (high-quality EWA Lanczos with
  sharpening), so SD and 720p look cleaner on large screens.
- **Fit Processing to Screen**: filters run at your screen's resolution, with the
  actual processing resolution shown under the option. Replaces 4K GPU Downscale.
- Sharpen is now **Thin Edges** (default) or **RCAS**; the other modes were removed.
- Detail Enhance and Temporal Detail were removed: measured on real films, they did
  not add detail.
- Super Upscale 8K pauses while Display Sync is on and comes back on its own.
- **8K films** play without dropped frames: they are converted on the graphics card
  to 4K while playing. Very large files are scaled down on input. On AMD graphics
  cards the conversion now runs fully on the graphics card (AMD AMF), about five
  times faster than before, so 8K films that froze or did not start now play; if
  it is not available, the player falls back by itself. HLG films keep their
  colors.
- **Dolby Vision Profile 5** films now get AI Interpolation: they are converted on
  the graphics card to HDR10 with the same colors, instead of playing at the
  film's own frame rate.
- **Interlaced films and old codecs** (MPEG-2, VC-1/WMV and others) are converted on
  the graphics card for hardware decoding, so they get the full picture pipeline.
  Deinterlacing is decided frame by frame: TV transfers that mix progressive film
  and interlaced scenes keep the film parts untouched, and interlaced files that
  are labeled progressive (common on 1080i HDTV recordings) are detected and
  deinterlaced.
- **Aspect ratio** (key **R**): Auto, 4:3, 16:9 or 2.35:1, remembered per film,
  for files whose aspect ratio is labeled wrong (a 4:3 film shown stretched).

### Audio
- **Lossless sound after processing.** When the player processes the sound
  (loudness normalization, Dialog Compressor, 5.1 to stereo downmix, or converting
  AC3/DTS and other formats), it passes it on as lossless FLAC instead of
  compressing it again to AAC.
- **Loudnorm is on by default**, together with the Dialog Compressor, so quiet
  dialogue and loud action are evened out from the first film.
- **Headphone Surround** (optional): 5.1/7.1 soundtracks on headphones as virtual
  speakers around you.
- **Dialog Compressor** (on by default): quieter action, clearer dialogue, before
  loudness normalization. Its switch is greyed out while Loudnorm is off or Night
  mode is on, where it has no effect.
- Dialogue stays more in front when 5.1 is mixed down to stereo; Voice Clarity 50%
  and 3D Enhance 110% by default.

### Playback
- The center play/pause button gets a soft glow on its ring and a slightly larger
  icon when the mouse is over it, fading in over 0.3 s.
- **Continue watching**: the start screen lists your unfinished films, with time
  left; click one to resume it. If a film was moved or renamed, a window offers to
  search your drives for it (same or similar name) or to locate it yourself; the
  saved position and track choices follow it to the new location.
- **Close video** button returns to the start screen.
- **Drag & drop**: drop a film on the window to open it, or a subtitle file to load
  it on the current film.
- A film that was moved, renamed or is on a drive whose letter changed now shows
  "File not found" instead of a codec error, and the film that was playing keeps
  going. While you pick another film, the current one pauses and resumes if you
  cancel.
- **Mini player**: a small, always-on-top window with only the film, resizable
  from its edges and corners, with play/pause, seek and a vertical volume slider.
  Double-click for fullscreen; leaving fullscreen returns to the mini player.
- **Chapters**: marks on the seek bar, preview images, PageUp / PageDown to jump.
  On films with very many chapters, the bar shows only the ones far enough apart
  to tell them apart; PageUp / PageDown still go through all of them.
- **Next / previous file** in the same folder (`N` / `P`), and **Auto-play next
  file** at the end of a video.
- **Cast to a TV**: besides the VLC link, AstraGL Cast now finds Chromecast and
  DLNA TVs on your network and plays the film on them, starting where you are,
  with pause / play from the player. The TV plays the file itself, so it must
  support the film's format.
- **Screenshot** (`S`), saved next to the video file.
- Hovering the seek bar shows the time under the mouse, with a thin vertical
  marker on the bar at that point (it snaps to chapter marks).
- The settings panel scrolls smoothly with the mouse wheel, in smaller steps.
- **Your audio and subtitle choice is remembered per film**, including "No
  subtitles" and subtitle files, and comes back when you open the film again.
- The centre play / pause button fades in gradually as the mouse gets closer.
- `Esc` leaves the mini player.
- The Open dialog remembers the last folder.
- **Taskbar**: previous / play-pause / next buttons on the window preview, and the
  film's progress on the taskbar icon.
- The screen no longer goes to sleep or starts the screensaver while a film plays.
- **Vertical and narrow films** open in a window wide enough for the controls,
  with the film centred.
- On narrow windows the control bar hides less important buttons and keeps them in
  a **⋯** menu (volume, Cast, Mini player, previous / next file, Screenshot).

### Subtitles
- **Blu-ray (PGS) subtitles** are now shown, with their original look and position.
  They load from where you are in the film, also after a jump. Text Size and
  Ctrl + drag apply to them too.
- **Auto load subtitle** (on by default, Subtitle Settings): opening a film loads
  the subtitle in your language (the new **Subtitle language** list, or the
  Default Audio Language when set to Same as Audio), from the film itself (forced-only
  tracks are skipped) or from a subtitle file next to the film. With **Load English
  Subtitle** on, an English subtitle is loaded when none is found in your language.
- `,` and `.` shift subtitles by 0.1 s for the current film.
- Subtitle Settings: text colour, shadow, and a background box behind each line
  (colour and opacity), remembered between sessions.

### Music and visualizers
- **Music playback**: MP3, FLAC, M4A, AAC, WAV, OGG, Opus, WMA, ALAC, APE, WavPack
  and MKA open like films (Open, drag & drop, or double-click once the player is
  registered). Title and artist come from the song's tags, the cover is shown
  when there is one (a vinyl record when there is not), and songs appear in
  Continue watching with a vinyl icon.
- **Five visualizers**, chosen in the new visualizer panel (equalizer button in the
  bottom bar). The player reads the notes and drums of the song in advance, so
  the picture lands on the beat:
  - **Sonic Disk**: a disc of spectrum bars with the cover in the middle, neon
    hexagon shockwaves on bass hits (stronger hits, bigger waves) and particles.
  - **Note Highway**: the song comes down a five-lane road toward a strike line,
    one lane per instrument group (kick, snare & toms, bass, melody, cymbals),
    from an analysis of the instrument attacks. The buttons at the bottom mute a
    frequency range of the sound (they work on frequencies, not on separate
    instruments).
  - **Canyon Run**: a ship flies through a valley carved into the spectrum, with
    ridges on the beats and a hyperspace jump at the start and end.
  - **Ocean Waves**: bass rolls as big slow swells, treble ripples near the shore,
    foam on the hits and the sun shining on the water.
  - **Neon City**: a sports car drives through a synthwave city. Buildings are the
    frequencies, their windows light up with the music and signs flash on the
    drums; traffic overtakes with turn signals and cars come the other way.
- **Reverse** button: plays the song backwards (prepared in memory, no files
  written) and every visualizer runs backwards with it; the synthwave sun becomes
  the moon. Switching back is instant.
- Per-style options: colors (remembered per song), speed, height, beat ridges,
  rainbow, Sun/Moon, and the song title that can be moved with Ctrl + drag.
- **Repeat**, volume remembered between sessions, and the player follows the
  Windows mute of your output device.
- The song title sits on the sun (or the moon) in Note Highway, Canyon Run, Ocean
  Waves and Neon City; for the first three songs a small hint under it says it can
  be moved with Ctrl + drag.
- A photosensitivity note is in the visualizer panel; Shockwaves and hit flashes
  can be turned off.

### Other
- **New version notice**: once at start-up the player checks for a new version and
  offers a download link to the official GitHub releases page, or to skip that
  version. Nothing about you or your files is sent.
- **Night mode** (moon button): quieter explosions, clearer dialogue and a
  dimmer picture for late viewing.
- **Animated clips** (`Shift+S`): saves the next 5 seconds, with interpolation
  and filters, as an animated WebP next to the film.
- **Keyboard shortcuts**: a new ⌨ button next to About lists every shortcut.
- **Welcome tour**: five short screens on first start show what the player does,
  including the music visualizers and how Cast works; it can be opened again from
  About.
- The window appears only once its contents are drawn, without an empty frame
  while the player starts.
- No more short stutter the first time the settings panel, a menu or the centre
  play button is used during a film.
- **A/B compare** (`A`): with interpolation on, the split view now shows the film's
  original frames on the left and the processed, interpolated picture on the right,
  with a divider line that stays visible in the mini player.
  The original view shows the film's own frame rate (for example 24 FPS) in its
  label, since the `F` counter keeps counting the screen's redraws.
- Closing the player during playback no longer leaves a hidden process running.
- **8K on AMD graphics with an Intel processor**: conversion now runs on the AMD card
  instead of the processor's built-in graphics, which played sound without picture.
  If a conversion ever stalls, the player switches to the original stream after 20 s.
- **FFmpeg added by hand is found right away**: if you copy `ffmpeg.exe` and
  `ffprobe.exe` into the `resources` folder while the "FFmpeg Required" window is
  open, the player continues by itself, without a restart.
- **Diagnostic report** for support (Settings): saves a text file with your system
  and player settings, without file names.
- The `C` overlay counts brief audio dropouts during playback.
- The `G` view for RIFE Confidence is easier to read: the picture stays in colour,
  blue marks where motion blur is added, and a live line explains why Confidence
  is active or idle at that moment.

## [1.2.5] — 2026-09-24

### Motion
- **Interpolation has been massively improved.** Display Sync motion is smoother,
  cleaner and more stable across pans, action, animation and every kind of source.

- **Display Sync now combines two kinds of motion.** On camera pans and slow, steady
  movement it creates in-between frames for the smoothest motion. In busy, fast or
  chaotic action it keeps creating in-between frames, but moves them only part of
  the way, so the action still flows instead of stuttering while stray specks stay
  small. The switch between the two is gradual, and the player no longer flips back
  and forth between them several times a second in hectic scenes.

- **A sharper motion estimator for pans and steady movement.** While in-between frames
  are being created, motion is now traced with a patch-based estimator that follows
  plain surfaces, large lettering and walls far better, so pans no longer show doubled
  text or patches of the picture standing still.

- Objects moving in front of a still camera now move smoothly even on a plain
  background. Anything that moves too fast to follow while the camera is still or
  slow, such as a head popping in from the side or someone bursting through a
  door, is shown whole from the real frames instead of breaking up into blocks or
  smears.

- **Hand-drawn animation looks right.** Classic cartoons drawn "on twos" (each drawing
  held for two frames) are recognised automatically: slow movement now flows evenly
  from drawing to drawing instead of stopping and starting, and fast movement shows
  each drawing whole instead of smearing or doubling it. In animated films motion
  stays smooth across every scene, dissolves no longer make the picture shake, and
  Object Blur pauses so hand-drawn lines stay crisp (a note under its slider shows
  when).

- Films converted from 24 fps for television or video (25 or 29.97 fps, with a
  repeated frame every second or every fifth frame) are recognised automatically:
  the repeated frames are skipped, so pans no longer hitch at a regular beat.

- Videos with a variable frame rate, such as phone recordings, now move evenly:
  in-between frames follow the real timing of each frame instead of the nominal
  rate, so sections at 30 or 20 fps no longer stall and jump.

- Right after a scene cut, real frames are shown for up to one second while the
  motion of the new scene settles, so cuts no longer start with stray specks; when
  the new shot is clean, smooth motion returns sooner. Cuts are now detected
  reliably, while fast camera moves through colourful scenery are no longer
  mistaken for cuts. Flashes, explosions and laser blasts are still handled like
  cuts, so they never break up into fragments.

- End credits and titles over a nearly black picture are shown as clean real frames
  with an even hand-over, instead of being interpolated, so thin lettering never
  doubles or breaks.

- **No more dark patches at the edges of moving objects.** The film restoration
  filters no longer pull colour from the next frame onto the one being shown.

- **Much smoother Display Sync.** In-between frames now travel the full distance
  between the real frames, so motion flows evenly instead of sticking to each real
  frame and then jumping halfway through.

- **No more ghosting on fast motion.** Grey or coloured double images around fast
  objects are gone. Where motion is too fast to reconstruct, the affected area
  shows a whole real frame instead of a blend of two, so it never doubles.

- In chaotic action scenes, interpolation fades in gradually rather than cutting
  in abruptly, and keeps more of its smoothness than before.

- **Object Blur** has been rebuilt and is now on by default (0.50). It adds
  camera-style motion blur to objects moving on their own, so fine detail on fast
  action no longer shimmers, while slow motion and camera pans are left to stay
  sharp and to Pan Shutter. On shots where the camera circles a character or is
  handheld, it automatically blurs a little more to keep the background from
  shimmering.

- In chaotic action, areas that cannot be interpolated now ease from one real
  frame to the next over part of the interval, instead of jumping at once, so fast
  action judders much less.

- The motion safeguards never reduce interpolation below 20% of its range.

- Dark areas and black bars burned into the film no longer count as motion the
  player could not follow, so dark scenes are no longer softened by extra Object
  Blur, and the `C` overlay reports interpolation more accurately.

- **Pan Shutter** has been redesigned. It now stretches a single real moment along
  the camera movement instead of blending two frames, which removes vibrating
  edges and double images on pans. The default is raised to 1.50.

- Burned-in subtitles and on-screen logos stay sharp during fast pans instead of
  smearing or doubling.

- **Muzzle flashes, lightning and explosions** no longer break up into a mosaic
  with patches of the background showing through. Sudden bursts of light are
  shown as real frames instead of being interpolated.

- Thin, bright details such as neon signs stay clean during camera pans, without
  pixel doubles next to them.

- Rare small specks during interpolation are much less frequent: small patches of
  motion that disagree with everything around them are now replaced by the
  surrounding motion.

- No more stray specks on handheld camera moves, such as a camera circling around a
  character. The detail filters now ease off on moving areas, where the film is
  already motion-blurred.

- Characters followed by the camera keep clean outlines against detailed
  backgrounds, without jagged edges, double images or outline halos from Pan
  Shutter. On very fast pans, interpolation eases off gradually so that foliage
  and other fine backgrounds do not tear.

- No more speckles at scene cuts, and pausing always shows the real frame.

- **Display Sync** picks its own cadence for your monitor. The separate ½ Rate
  button is gone; Display Sync handles it automatically.

- A frame-budget watchdog keeps playback smooth. With Super Upscale 8K it halves
  the frame rate first and only gives up upscaling if that is still not enough; on
  systems that still cannot keep up, interpolation switches off with a notice
  rather than dropping frames.

- The analysis of each new film frame is now spread over two refreshes instead of
  one, so 4K films with Super Upscale 8K on high-refresh monitors no longer drop
  frames or fall back to half rate, and missed refreshes are much rarer. On WebCodecs SDR films the motion analysis for the
  next frame is also prepared in advance, from the frame already decoded, so the
  refresh where a new frame appears costs about as much as any other.

- **The picture no longer freezes while the sound carries on** on systems whose
  video decoder cannot keep up with a demanding film. The player now frees the
  graphics card for decoding — first lowering the Display Sync cadence, then
  pausing Super Upscale 8K, then Display Sync, then
  switching 4K films to 4K GPU Downscale — and resynchronises the picture with the
  sound. These changes apply to the current film only; your settings are kept.

### Picture
- **Detail controls** — **Fine Detail** (the finest, one-pixel detail), **Medium
  Details** (4 pixel shapes) and **Large Details** (8 pixel shapes) restore shape
  and texture rather than only sharpening edges, with halo control. Fine Detail
  tells real structure from grain, so grain is left alone. Negative values soften
  a scale instead of enhancing it.

- **Details Auto** — sets all three detail controls by itself, measuring how soft
  the source is and adapting slowly over the film.

- **Color Stability** — steadies the slow colour drift typical of old TV masters.

- **White Balance** — removes a colour cast measured across the whole film. Off by
  default and intended for old or faded films.

- Sharpening, Detail Enhance and Micro Contrast now have a clearly visible effect.

- New defaults: Sharpen in Thin Edges mode at 1.50, Detail Enhance 0.30, Spatial Smooth off, and Film
  Grain 0.50 below 1080p.

- **Temporal Detail** now also works on 1080p films (previously up to 720p and
  1080i), with a gentler setting suited to already sharp sources. It works
  together with Super Upscale 8K.

- **Ambient Fill** — fills the black bars around the film with a soft, dimmed glow
  that continues the edges of the picture, like a light behind the screen. It also
  detects black bars burned into the file itself. Off by default; the film itself
  is not changed.

- **Edge AA** now uses FXAA-style edge reconstruction: it follows each stair-step along an
  edge at any angle, so jagged nearly flat lines and curves below 1080p come out smooth
  instead of only being softened. The slider now scales the effect linearly up to 1.00,
  and the default follows the source: 0.80 up to 720p, 0.50 between 720p and 1080p.
- **Chroma Fix** has been removed.

### Performance
- With Super Upscale 8K, missed frames are now rare: video decoding is scheduled
  into the gap between frames instead of landing right when a frame is due.

- No more brief stutter a few seconds after a film starts. The optimised picture
  processing is now prepared while the player opens and switched in at a scene cut,
  a pause or a seek, where the short pause it needs cannot be seen.

- While the player opens and prepares its picture processing, a green
  "Loading shaders, please stand by" message is shown, so the short wait no longer
  looks like a freeze.

- Picture processing during interpolation needs noticeably less graphics time,
  and filters that are switched off no longer cost any frame time. Both leave
  more headroom on modest graphics cards.

### Diagnostics
- A frame-cost bar in the `C` overlay, from green through orange to red, shows how
  much of the frame budget each frame uses.

- A **Display Sync** section in the `C` overlay shows how much interpolation is
  actually applied, what is reducing it, and the current Object Blur strength.

- The `C` overlay shows how long the last seek took and whether any seek failed.

### Fixed
- HDR Passthrough made the picture look washed out and grey, because the current
  graphics engine cannot output HDR. It is now unavailable until the engine
  supports HDR, and HDR films use tone mapping instead. SDR films also kept
  Brightness and Contrast locked while it was on.

- Object Blur showed 1.00 in Settings while its real value was 0.

- Object Blur no longer leaves dark specks inside bright muzzle flashes.

- After a seek, the picture could stay frozen and the Play button stop responding
  if the video stream failed to restart. The player now retries by itself, and
  Play restarts the stream.

- After a long pause, the picture could freeze a few seconds into playback until
  you skipped back. If the video stream stops arriving during playback, the player
  now restarts it from the current position by itself. Reaching the end of a film is
  no longer mistaken for a stalled stream.

## [1.2.0] — 2026-09-05


### Playback
- Hardware decoding via WebCodecs (HEVC, AV1, VP9), with an FFmpeg fallback for
  legacy and incompatible formats.

- **Display Sync** — refresh-rate-aware frame interpolation, with a ½ Rate option
  for high-refresh monitors. Motion is compensated with optical flow, so the
  in-between frames follow the movement instead of cross-fading through it.

- **Resume playback** — a film reopens exactly where you left it. The position is
  saved every five seconds, so an unexpected shutdown costs a few seconds rather
  than the whole film. Films under 30 seconds in are not remembered, and one
  watched to the end never resumes in the credits.

- **File associations** — AstraGL can register itself for 16 video formats and open
  a film on double-click, with a switch in the interface to register or unregister.
  Registration is per-user, needs no administrator rights, and repairs itself if
  the portable kit is moved to another folder.

### Picture
- GPU-accelerated real-time processing: adaptive sharpening, deband, detail
  enhance, film grain, deblock, micro contrast for older standard-definition
  sources. Filters are compiled specialised to the options actually switched on,
  so unused work costs nothing.

- **HDR10, HLG and Dolby Vision** — detection, tone mapping and passthrough, with
  a shadow gamma control for dark scenes.

- **GPU Upscale** for lower-resolution sources on larger displays, an optional
  **Super Upscale 8K** pass, and a **4K downscale** mode for conversion work.

- **Motion-Compensated TAA** stabilises grain and noise without leaving trails on
  movement, and **Pan Shutter** removes judder from 24fps camera pans.

- **A/B comparison on the `A` key** — splits the screen between the unprocessed
  source and the processed picture, so every setting can be judged directly.

- **Diagnostics overlay on the `C` key** — shows what each stage is actually doing.

### Sound
- Audio output as Auto, Stereo or Surround. Auto keeps 5.1 and 7.1 when the
  Windows device reports enough channels, and downmixes safely when it does not.

- Loudness normalisation to EBU R128, voice clarity boost, bass shelf, stereo
  widening, and audio-track selection.

### Subtitles and streaming
- Embedded and external subtitles, loaded quickly even deep into large 4K files.

- **AstraGL Cast** — LAN streaming to any device through VLC or any player that
  supports "Open Network Stream".

### Licensing
- 14-day trial, fully functional, with no watermark and no session limit.
  Afterwards the player continues as a demo — 5 minutes of playback per launch,
  with a watermark — so your files never become unplayable. A one-time purchase
  removes every limit permanently.
