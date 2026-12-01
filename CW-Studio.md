**CW Studio** teaches Morse code on the PortaPack. You can watch a letter flash, try tapping it yourself, and save a practice phrase as audio to hear later. All six tools work locally with the screen, controls and SD card. You can practise with the antenna disconnected.

[![CW Studio opening menu with Codebook, Timing lab, Copy drill, Fist coach, QSO phrases and WAV practice][menu]][menu]

*The opening menu on a HackRF One R9 with a 240 × 320 PortaPack. Select any screenshot on this page to open the full image.*

## Open CW Studio

On the Mayhem main menu, choose **Utilities → CW Studio**. If Utilities has several pages, use **NEXT >** to look through them. If you see the six tools pictured above, open **Codebook** to try your first letter.

**If the icon is missing**, add the app to your SD card.

1. On a computer, open the Mayhem SD-card ZIP for your device. Look in `APPS` for **`cw_studio.ppmp`**. If it is missing, look for a newer SD package built after CW Studio was merged on 1 December 2026. The original v2.4.0 package predates the app. You can keep v2.4.0 on the device and copy just the app file, as tested on the hardware pictured here. [Official Mayhem downloads](https://github.com/portapack-mayhem/mayhem-firmware/releases)
2. Turn off the PortaPack and put the card in a card reader. Alternatively, leave the card in the PortaPack, connect by USB and select **Utilities → SD Over USB → Run**. [SD Over USB guide](https://github.com/portapack-mayhem/mayhem-firmware/wiki/SD-Over-USB)
3. Copy `cw_studio.ppmp` into the card’s top-level `APPS` folder. For example, if Windows calls the card drive `F:`, the result is `F:\APPS\cw_studio.ppmp`.
4. Safely eject the drive on the computer. Reinsert the card if using a reader, restart the PortaPack and open **Utilities → CW Studio**.

| To do this | Touchscreen | Physical controls |
|---|---|---|
| Choose a button | Tap it. | Turn the dial or use the direction buttons to highlight it, then press the centre **SELECT** button. |
| Switch tools | Tap the **tool name with the small down arrow**, just below the top bar. | Highlight the tool name and press **SELECT** to reopen the six-tool menu. |
| Exit to Utilities | Tap the **back arrow at the very top left**. | Press **Up** past the tool name into the Mayhem status bar, move **Left** to the back arrow and press **SELECT**. **Down** returns focus to the app. |

## Your first letter — Codebook

In Morse, a short mark is a **dot** (or *dit*) and a long mark is a **dash** (or *dah*). A dash lasts three dots. The short dark gap between marks belongs to the same letter. A longer gap tells you a new letter is coming. **CW** is the radio term *continuous wave*, commonly used for Morse operation.

1. Open **Codebook**. On first launch the letter is **A**. The printed pattern `.-` means one dot followed by one dash.
2. Tap **Flash** once and watch the wide horizontal bar below the pattern. After about half a second it lights briefly, goes dark, then lights for longer. That whole rhythm is **one A**. The marks drawn above the bar stay on screen as a reference.
3. Tap **Next** to select **B**, then **Flash**. This time look for **one long flash and three short ones** (`-...`). If the short flashes run together to your eye, use the slow setting below and try B again.
4. **Prev** goes back one entry. **Group** jumps to the start of the next set of characters. The book has 26 letters, 10 digits and seven punctuation marks (`. , ? / = + @`).

[![Codebook showing B, one long mark and three short marks, with Flash below][book]][book]

## Set a comfortable speed — Timing lab

**WPM** means *words per minute*. **Character WPM** sets how quickly the marks in a letter flash. **Effective WPM** sets the overall pace of a phrase. Lowering just the effective speed gives you extra thinking time between letters and words. This is called **Farnsworth spacing**. The app shows durations in **ms**, or milliseconds (1,000 ms is one second).

| Try this | What to press | What to look for |
|---|---|---|
| Make a single letter easier to see or tap | Tap the tool name → **Timing lab**. Use **Char -** until Character WPM reads **10**. Set Effective WPM to **10** with **Eff +** or **Eff -**. | A dot lasts 120 ms and a dash 360 ms. Return to Codebook and flash B again. |
| Give yourself more time to recognise whole letters | Set Character WPM to **18** and Effective WPM to **18**, then press **Eff -** until it reads **12**. | The dot stays about 67 ms and the dash 200 ms. The letter gap grows from 200 to 463 ms. Try a whole phrase to feel the change. |

The starting setting is **18 / 12** (character / effective). Character speed ranges from 8 to 30 WPM. Effective speed ranges from 5 WPM up to the character speed. The same settings carry across tools while CW Studio is open.

[![Timing lab at 18 character WPM and 12 effective WPM, showing dot, dash, letter gap and word gap][timing]][timing]

## Read a mystery word — Copy drill

Here *copy* means recognising what someone sent. The app chooses from 16 short Morse words or abbreviations and offers three answers.

1. Open **Copy drill** and tap **Play/replay**. Watch the bar until the prompt changes to **Select your answer**. You can replay it before choosing.
2. Tap one of the three answers. For example, if you see `-..`, a letter gap, then `.`, that spells **DE**. Your round may show a different word.
3. **Correct** counts right answers and **Tried** counts answered rounds. If you miss one, read the answer shown, then replay it with the letters in mind. Tap **Next round** for a new question. Each round is scored once. Reopening Copy drill starts a fresh score.

[![A completed Copy drill round with DE selected, one correct answer and one attempt][drill]][drill]

## Tap your own letter — Fist coach

In Morse, your *fist* is your personal keying rhythm. Fist coach shows how long you actually held the key and how that compares with the goal. For a first attempt, set **10 / 10** in Timing lab.

1. Open **Fist coach**. Press and hold the on-screen **Hold key**, or highlight it and hold the physical **SELECT** button. Watch **Holding ms** and the bar grow. Release and read **Last hold ms**.
2. Try one short press of about **120 ms**, then leave the key up for at least **360 ms**. Look for a dot and **Decoded: E**. A single longer press of about **360 ms**, followed by a pause, gives a dash and **T**.
3. To make **A**, tap briefly, pause briefly (about one dot), then hold for about three dots. Release and wait for the letter gap. You should see `.-` and **Decoded: A**. If the first tap has already become E before you start the dash, shorten the pause *between* the two presses.
4. **Short**, **On time** and **Long** describe your last mark compared with its target. The screenshot shows a correctly decoded **T** marked **Long** because the hold lasted 367 ms at a 200 ms dash target. Tap **Clear** for a clean start.

Fist coach gives visual feedback. To hear a tone while you press the key, open **Games → Morse P**. To listen to a whole CW Studio phrase, use WAV practice below. [Morse Practice guide](https://github.com/portapack-mayhem/mayhem-firmware/wiki/Morse-P)

[![Fist coach showing a 367 ms hold, one dash, decoded T and the timing feedback Long][fist]][fist]

## Read a radio exchange — QSO phrases

A **QSO** is a radio contact. Open **QSO phrases**, use **Prev** or **Next** to choose one of eight short examples, and read the plain-language meaning underneath. Tap **Flash** and watch for the longer pauses between words. For a first exercise, choose **UR RST 579**. Try to spot three groups on the first play, then pick out the final digits on the second play.

| Phrase on screen | Meaning |
|---|---|
| `CQ CQ DE HL1ABC` | A general call. *DE* means “from”, followed by an example station call sign. |
| `UR RST 579` | Your signal report is 579. The three digits describe readability, signal strength and tone. |
| `QRS PSE` | Please send more slowly. |
| `QTH SEOUL` | My location is Seoul. |
| `RIG 5W` | My radio is using five watts. |
| `TNX FER QSO` | Thanks for the contact. |
| `73 ES GL` | Best regards and good luck. |
| `AGN PSE` | Please send that again. |

[![UR RST 579 and its meaning on the QSO phrases screen][qso]][qso]

## Hear the same phrase — WAV practice

1. With a phrase selected, tap the tool name and open **WAV practice**. Your phrase carries over from QSO phrases. **Prev** and **Next** let you change it here as well.
2. Tap **Write WAV** once and keep the tool open while **Writing** is displayed. At **Saved**, note the exact filename. `/CW00.WAV` means the file is at the top level of the SD card, beside the `APPS` folder. The number depends on which names are already in use.
3. Tap the status-bar back arrow. Open **Utilities → WAV Viewer → Open**, select your file from the card’s top level, then press **▶**. You can also play the file on a computer. The recording contains a 600 Hz Morse tone in an 8 kHz, 8-bit mono WAV file. [WAV Viewer guide](https://github.com/portapack-mayhem/mayhem-firmware/wiki/Wav-viewer)
4. For listening practice, look away, write down what you hear, then compare it with the original phrase. Try saving the same phrase at **18 / 18** and **18 / 12** to hear how much difference the gaps make.

| After writing | During playback |
|---|---|
| [![WAV practice shows Saved, 100 percent and the file CW00.WAV][saved]][saved] | [![WAV Viewer playing CW00.WAV with a waveform and advancing position][play]][play] |

### If something looks wrong

| What you see | What to do |
|---|---|
| Flashes seem silent or too fast | **Flash** uses the on-screen bar. Lower **Char** to slow the dots within a letter. **WAV practice** creates the audible version of a phrase. |
| Copy drill ignores an answer or **Next round** | Let playback finish, choose an answer, then select **Next round**. |
| You want to stop a save | Tap **Cancel** while the file is being written. Leaving the tool also cancels an active export. Wait for **Saved** when you want to keep the finished file. |
| **CW00..CW99 occupied** | The app skips numbers already used by a WAV or a temporary file. Back up files you want to keep and free a numbered slot on the card. An interrupted export can leave a `.TMP` file. |
| **SD short write** or **SD error** | Check that the card has free space and accepts writes. Retry with the card seated. Look for **Saved** and the filename before opening the result. |

[menu]: https://raw.githubusercontent.com/pkh31337/portapack-mayhem/7707abf8978a694c57ca67005a849fa9f9a34d0d/01-main.png
[book]: https://raw.githubusercontent.com/pkh31337/portapack-mayhem/7707abf8978a694c57ca67005a849fa9f9a34d0d/02-codebook-b.png
[timing]: https://raw.githubusercontent.com/pkh31337/portapack-mayhem/7707abf8978a694c57ca67005a849fa9f9a34d0d/03-timing-18-12.png
[drill]: https://raw.githubusercontent.com/pkh31337/portapack-mayhem/7707abf8978a694c57ca67005a849fa9f9a34d0d/05-copy-drill.png
[fist]: https://raw.githubusercontent.com/pkh31337/portapack-mayhem/7707abf8978a694c57ca67005a849fa9f9a34d0d/06-fist-coach.png
[qso]: https://raw.githubusercontent.com/pkh31337/portapack-mayhem/7707abf8978a694c57ca67005a849fa9f9a34d0d/07-qso-phrases.png
[saved]: https://raw.githubusercontent.com/pkh31337/portapack-mayhem/7707abf8978a694c57ca67005a849fa9f9a34d0d/09-wav-saved.png
[play]: https://raw.githubusercontent.com/pkh31337/portapack-mayhem/7707abf8978a694c57ca67005a849fa9f9a34d0d/10-wav-playback.png
