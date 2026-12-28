# Changelog

What people using the app will notice, newest first. Versions before 0.8 aren't listed.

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
