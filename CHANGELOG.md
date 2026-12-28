# Changelog

What people using the app will notice, newest first. Versions before 0.8 aren't listed.

## 0.12

- New **Stream History** panel, with how much is loaded ahead, how evenly packets arrive, what got lost, and the bit rates of the stream, the picture and the sound on one time line. A change of size or channels is marked. The new **Stream Health** layout shows it above the **Event Log**.
- New **Captions** panel, which shows closed captions (CEA-608 and CEA-708), teletext and subtitles, with a list of everything that was said. **Captions** on the picture lays them over the video. A new lamp and the **Event Log** tell when captions stop.
- Opens subtitle files: SRT, WebVTT, ASS, SMI and SCC. One with the video’s name opens by itself. For others, choose **File > Open Subtitles…** or drop them on the window.
- New **Ancillary Data** panel, which shows what travels beside a studio picture, from ST 2110-40, MXF files and transport streams: picture format, payload ID, timecode, SCTE-104 cues, HDR metadata and captions, with every byte. Mark what has to be there, and a lamp and the **Event Log** tell when it’s missing.
- New **Arrival Gaps** panel, which counts how many packets came after which wait. One late packet among thousands still shows.
- **Stream History** and **Transport Stream** say whether a fixed bit rate really stays fixed, how far it was off, and when it first missed.
- Opens DASH streams: addresses and files that end in `.mpd`, recorded or live. Choose their quality below the scopes, as with HLS.
- Opens SRT streams, also encrypted ones. The app can call the sender, or wait for the sender to call. OBS can stream straight to it.
- Receives NDI®, at up to 16 bits and with HDR. **Open Stream** lists the sources on your network once NDI's free library is installed.
- A copy-protected file or stream says so. Its picture used to be noise.
- ST 2110 video at 50 and 60 frames a second with sound shows every picture. A quarter of them or more used to be left out.
- Standard-definition ProRes and other QuickTime video has its right shape. It used to be about 10% too wide.
- In a small window, the lamps below the scopes keep words for the gravest fault, and a number stands for the others. They used to shrink to marks that all looked alike. The **Event Log** shows what happened in full, also in a narrow panel.
- Times in the **Event Log** and **Transport Stream** stay right when the clock of a transport stream starts over, every 26.5 hours.
- **Bit Rate** and **Packet List** also work for a transport stream inside a packet capture. They used to say **No packets yet**.
- A live stream keeps its pace while the display sleeps. It used to fall further and further behind.
- A broken sample in a file with floating-point sound counts as silence. It used to stop the loudness, or leave a meter at **inf**.
- Sound with fewer than 3,364 samples a second has a loudness. It used to be infinite.
- **Audio Levels** stays readable with 24 channels and more in a narrow panel: one line gives the highest peak and its channel. The **Stereo Field** also shows sound far over full level, which fell outside the panel.
- The smallest panels leave out numbers and names that would lie on each other.
- **Saved. Show in Finder** goes away when you open another source.

## 0.11

- New **Timeline** panel, which shows light in nits, the waveform in brightness or RGB, black edges, sound, loudness and small pictures along the whole program. It fills as the program plays. Choose its rows, and click a place to go there. **Timeline** in the **Layout** window opens it below the picture.
- **Focus** on the picture paints the sharp edges green, so you can see what's in focus.
- **Frame Guides** on the picture: a frame such as 2.39:1 or 9:16 with the rest dimmed or black, safe areas, thirds and the center.
- **Outline of the trace** draws a line along the top and bottom of a waveform or parade, from left to right. The **YCbCr Parade** has it too.
- Right-click anywhere on a panel for its own settings, such as zoom, tilt, **Freeze** or the loudness standard, then **Change Panel To**, add and remove. It works in narrow panels too, where the title row has no room for them.
- Drag over the **Histogram** to see how much of the picture lies within a range of levels, in nits for PQ.
- The **Color Space** chart can compare the picture with DCI-P3, Adobe RGB, ACEScg or a color space of your own, and read a video as another color space than it states.
- New **Channel Plot** panel, which sets two channels against each other: red, green, blue, Cb, Cr, brightness, hue or saturation. A box shows what stays valid.
- A program that is too quiet for its loudness standard is blue everywhere. Its number used to be orange, the color of too loud beside it.
- **Transport Stream** states the rule of each check, so a passed one no longer reads like a fault.
- New **Timecode** panel, with the running timecode of a file, a stream or ST 2110-40 in large digits.
- Keys for an Elgato Stream Deck: switch views, layouts and feeds, show Premiere Pro's picture, record, play, mute, and read the loudness on a key that turns red when it's too high. On models with dials, turn one to go frame by frame, change the volume or choose a view, layout or feed. Choose **Waveparade > Set Up Stream Deck…**.
- New **Surround** panel, which shows each channel at the place of its speaker, with a second circle for ceiling speakers. A dot shows where most of the sound comes from.
- **Frame Guides** can lay an image over the picture, such as a framing chart or a caption.
- Your own views at the top of the window take the place of **Picture**, **Color**, **Sound** and **Network**. **+** adds one, up to nine, and a right-click renames, copies or removes one. Any panel goes in any view. ⌘1 to ⌘9 switch between them. A layout opens in the view on screen and no longer jumps to another. ⌃1 to ⌃9 are the first nine ready layouts everywhere.
- Smooth edges in place of small stairs in the **Histogram**, the outline of a trace, a zoomed **Vectorscope**, the **Color Space** chart and the **Channel Plot**. The measured numbers are the same.
- The playhead looks the same in the **Timeline**, in **Bit Rate** and below the scopes. While you drag it, it shows its time. You can drag it in **Bit Rate** too.
- VoiceOver reads the panels that draw themselves: sound meters, loudness, spectrum, timeline, and the levels of the picture, waveforms and histogram.
- The scopes take much less of the graphics processor, most of all with large pictures. On an M4 Pro, six panels now follow every picture of 8K video at 60 frames a second. Every pixel still counts.
- A picture over 16,384 pixels wide or high shows a message. It used to close the app.
- New layout **YouTube Video**, which shows the size, codec, bit rate and HDR details of what YouTube sends to your browser, with its picture and sound.
- Very fast live streams, such as 8K at 60 frames a second, open every time and with their sound. Some used to fail with **There is no video or sound in this source**.
- Open up to eight windows beside the main one, each with its own panels. Right-click a panel and choose **Move to New Window**, or press ⌘N. They open again where you left them, also on another display. The second display window moves to the display that is left when you unplug its own, and goes back later.
- Lamps below the scopes show whether the stream is fine: whether it arrives, lost packets, stream checks, damaged pictures and the PTP clock. A yellow ring stays after a fault until you clear it.
- New **Event Log** panel, which lists lost and late packets, stalls, failed checks, damaged pictures and changes of format, each with its time. Click one in a file to go there, and export the list as CSV or text.
- Transport streams over UDP and RTP are also checked while playing is paused.
- Workspaces keep every view and window under one name, with its panels, place and display. Save and open them in **Window > Workspace**, or press ⌥1 to ⌥9.
- **Window > Add Panel** (⌘G) divides the largest panel, and there are arrangements with 12 and 16 panels.
- Simpler shortcuts that one hand can press. Second display is ⌘D, **Feeds** ⌘F, **Keep on Top** ⌘T, **Capture Screen Area…** ⌘J, **Mute** ⌘U, **PTP Clock** ⌘Y, **Pause Packet Log** ⌘0 and **Remove Still** ⌘⌫. Your first nine feeds are ⇧⌥1 to ⇧⌥9. Their old shortcuts no longer work.
- **+** and **×** show beside the panel’s name, so the slider and buttons at the right no longer move when you point at a panel. The hand shows only over a slider’s marker.
- Remove a panel you added, and the panel beside it gets its old size back.
- Videos filmed with an upright phone stand upright, mirrored ones too. They used to lie on their side.
- Files from Sony cameras in MXF, such as XAVC, show their real levels. Black and white used to be off, because the video inside says full range and the file around it doesn’t.
- When the app can’t read a file’s picture format, such as most camera raw, the picture panel says so. It used to stay black.
- Opens **ProRes RAW** and ProRes RAW HQ, with the camera’s own white balance and colors, in Rec. 2020 and PQ.
- Zoom the picture, the **Vectorscope** and the **Color Space** chart where you point: hold ⌘ and scroll, or pinch. Drag to move around, and click the label to go back.
- Closing a source, or opening the next one, could end the app in rare cases. That is fixed.
- New traces: single lines show better, and full areas keep their detail where they used to run into one flat tone. Brightness is a neutral gray, and in **RGB Overlay** three full channels no longer burn out to white. The measured levels are the same.
- Scales have ticks like a ruler, brighter numbers and their unit.
- **Range bars** beside waveforms and parades and below the histogram show the lowest, highest and average level of each channel at a glance.
- The **Vectorscope** shows the limit of RGB as an outline with six corners, and the share of it that the most saturated color uses. The boxes for color bars leave their middle free, and the skin line has its name.
- The **Histogram** draws red, green and blue as lines over a gray shape, so none hides another.
- The sound meters have one color, and keep red for what is too loud. **Audio Levels** marks the peak limit of your loudness standard, and shows two channels on either side of their scale.
- **Loudness** shows the loudness range as a bar, also without a standard.
- **Stereo Field** has an outline that says which level it stands for.
- Panels lie edge to edge on black, with a thin line between them, so graphs have more room. Beside its name, a panel says what it measures, such as **Rec. 709**.
- **Bit Rate** shows its numbers in full. Those above 100 Mb/s were cut off.
- **False Color** keeps shapes visible inside each color, and says how much of the picture has it.
- **Zebra** draws fine amber lines, or teal ones around one level, with red across them over 100%. It says how much of the picture that is. The black stripes hid more of the picture.
- The name of a file or video has a row of its own, so long ones fit. One that is too long is cut in the middle, so the version or date at its end stays. Your views stay visible in narrower windows.

## 0.10

- An audio plugin (AUv3) with levels, loudness and true peak for music and editing apps. **Show in Waveparade** sends its sound to the app for the other scopes.
- The **Loudness** panel can hold a program against 21 standards, or your own numbers. They cover TV in Europe, the US, Korea, Japan and Australia, streaming services such as Netflix, Spotify, SoundCloud and Apple Podcasts, and games. Apple Music, YouTube, Amazon Music, TIDAL and Deezer are marked as unofficial. The panel shows how far off you are and marks peaks over the limit. Point at a standard in the menu to see how it’s measured.
- **Loudness** also shows the highest momentary and short-term values.
- **Picture**, **Color**, **Sound** and **Network** at the top of the window replace **Scopes** and **Packets**. Each opens with ready panels and remembers yours. ⌘1 to ⌘4 switch between them, so the packets moved from ⌘2 to ⌘4.
- **Bit Rate**, **Packet List**, **Transport Stream** and **Streams**, which was **Network**, are panels now. Show them beside the picture and the sound, or on the second display.
- New **Clock** panel, which shows at a glance whether a studio network's clock is healthy.
- One list of layouts, sorted by job. New ones set a loudness standard too, for work such as TV delivery, Atmos music or a podcast. Yours can keep the standard and the second window. The number shortcuts changed: ⌃1 to ⌃9 for the ready layouts of the job on screen, ⌥⌘1 to ⌥⌘9 for yours.
- **Sound** also shows the loudness history and the spectrogram.
- The **Layout** menu, **Loudness Standard** and the second display moved to the **Window** menu. **Keep on Top** there holds the window above other apps.
- New **Spectrogram** panel. Set its time span, frequencies, detail, levels, colors and channel, freeze it, and point at it to read a value.
- New **Loudness History** panel, which shows where a program is louder or quieter than its target.
- The loudness now and of the whole program always shows in the row below the scopes. In the **Loudness** panel the numbers grow with the panel.
- **Audio Spectrum** is four times finer in the bass, adds average and highest curves and an optional tilt, and shows frequency, note and level under the pointer. Sound that is opposite in left and right no longer disappears from it.
- **Stereo Field** shows the phase as a number and which side is louder.
- Arrange panels right in the window: drag a title row to move one, drag a gap to resize, and use **+** and **×** to add and remove. ⌘Z takes it back.
- The **Layout** button shows every layout as a small picture, says how it measures when you point at it, and saves yours as soon as you type a name.
- Point at the picture to read a pixel’s brightness, red, green and blue. The scopes mark the same pixel.
- **False Color** and **Zebra** on the picture, for SDR, HLG and PQ, with the levels shown.
- **File > From Premiere Pro…** shows the finished picture of your sequence, straight from Premiere Pro. Levels are exact, with room above white and below black, and HDR stays HDR. Install the plugin from the same window.
- **Window > Feeds** watches several live streams at once: UDP and RTP addresses, and ST 2110 from SDP files. It shows the rate, lost packets, errors and gaps of each, and the level of uncompressed sound. It decodes no pictures, so many feeds stay light. Double-click a feed, or press ⌃⌘1 to ⌃⌘9, to show it in the main window.
- **Out of Range** paints the parts of the picture outside the levels that EBU R 103 recommends, and shows how much of the picture that is.
- New **Color Space** chart, which shows the colors of the picture against Rec. 709, P3 and Rec. 2020, and the share that Rec. 709 and P3 can't show.
- Waveforms and the vectorscope can show only the shadows, midtones or highlights. The **Waveform** can take the colors of the picture. Waveforms, except the YCbCr Parade, can mark the highest and lowest level, now and so far.
- The **Vectorscope** has colored targets, and an optional color wheel with saturation rings.
- **Playback > Keep Still** (⌘S) keeps a picture to match other shots with. Wipe it over the live one or show it beside, and see its trace in violet on the scopes. It stays when you open another file.
- Choose which stream of a packet capture plays, if it holds several. Transport streams in a capture, such as IPTV, now play too.
- Jumping to a place in a transport stream file (`.ts`) or an `.mpg` file now shows that picture, not the next key frame a few seconds later.
- **Window > PTP Clock** follows the clock of a studio or audio network: ST 2110, AES67, Ravenna, Dante and, with limits, AVB. It shows the grandmaster and when it changes, checks the settings against ST 2059-2, AES67 and others, and counts missing messages. It also reads the PTP messages in a packet capture. A Mac can't measure how exact the clock is.
- The row below the scopes says **Ended** once a live source has ended. It used to go on saying **Live**.
- Video plays on when the Mac's sound service is overloaded or stuck, and the sound comes back by itself. The picture used to stop too.

## 0.9

- The app is now called Waveparade and has a new icon. macOS asks again for permissions such as screen recording, and new recordings go to the **Waveparade** folder in **Movies**. Layouts and recent streams start fresh. In Chrome and similar browsers, remove the old extension and add the new one.
- You can download the app, instead of building it yourself.
- 8-bit ST 2110 video shows its real levels. Every other column used to read zero.
- Live H.264 streams use less processor time. Joining one midway, or losing a packet now and then, no longer moves decoding off the Mac's video hardware.
- Analyze and record video from Chrome, Edge, Brave and other Chromium browsers, not only Safari. **From Safari…** is now **From Browser…**.
- Loudness of surround sound from ST 2110 streams and captures leaves out the subwoofer and weights the surround channels. The app takes the channel names from the SDP or assumes 5.1, and you can choose the layout yourself.
- **Reset** no longer makes the app quit when the **Audio Spectrum** panel is showing.
- Momentary loudness no longer reads up to 0.45 LU low on very short sounds.

## 0.8.1

- The app no longer says it can open DASH addresses. Opening one now explains why it fails.

## 0.8

- Dolby Atmos heights in the audio meters, for local files with E-AC-3 Atmos.
