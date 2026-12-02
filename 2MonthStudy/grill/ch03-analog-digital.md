# Grill me — Chapter 3: Analog & digital signals

**How this works**
1. Answer every question **from memory**: no book, no café page.
2. Write your answer under each `✏️ Answer:` line. Short is fine, but explain *why*, not just *what*.
3. Not sure? Write your best guess and add `(guess)`. A wrong guess teaches me more than a blank.
4. Tell me when you're done. I'll mark each answer, then follow up on anything shaky until it sticks.

Score key: ✅ solid · 🟡 partly there · ❌ needs another pass

---

## Round 1 — Explain it in your own words

**Q1.** What is the difference between an analog signal and a digital signal? Give one real-world example of each.

✏️ Answer: Analog signal is continue signal (smooth transit), digital signal has a lot of states (like steps). Analog example: light dimmer. Digital signal example: Fan speed level switch.

**Q2.** In a binary digital signal, what do 1 and 0 represent?

✏️ Answer: 1 means on, getting voltage. 0 means off, no voltage.

**Q3.** Why is an analog signal called "analog"? What is it analogous *to*?

✏️ Answer: Because analog is describing the signal change.

**Q4.** Explain the difference between a **container** and a **codec**. Where does the metadata live?

✏️ Answer: "container" is the frame where content stored. "codec" is the area write the method how to get encoded or decoded. Metadata live in the codec.

**Q5.** Sampling rate and bit depth both affect quality. Which one controls *accuracy* and which controls *precision*? What does each mean for an audio signal?

✏️ Answer: Sample rate controls precision. Bit depth controls accuracy. Sample rate means how fast audio data getting play. And bit depth means how well it is close to the original audio.

---

## Round 2 — Numbers you must own

**Q6.** State the Nyquist–Shannon theorem in one sentence.

✏️ Answer: The captured audio has to be captured in more than double of the audio highest frequency.

**Q7.** Humans hear up to about 20 kHz. What is the minimum sampling rate needed, and what rate does an audio CD actually use?

✏️ Answer: minimun in 40kHz. usually is 44.1kHz for audio CD.

**Q8.** How many states can a 3-bit, an 8-bit and a 16-bit sample represent? Which of these is CD audio?

✏️ Answer: 3-bit: 8 states. 8-bit: 256 states. 16-bit: 65536 states. CD is 16 bit.

**Q9.** Write the bit-rate formula, then calculate the bit rate of CD audio. Show your working.

✏️ Answer: bit-rate = bit dept*channels*. 44.1Kbps = (I don't know)

**Q10.** A link is rated at 100 MBps. How much is that in Mbps? And what is the difference between `b` and `B`?

✏️ Answer: 100 MBps*8 = 800 Mbps. b means bit, B means Byte. 1 Byte has 8 bits.

---

## Round 3 — Work it out

**Q11.** A telephone system samples at 8 kHz. What is the highest frequency it can reproduce correctly, and why do voices on old phones sound thin?

✏️ Answer: highest frequency it reqroduce is 4kHz. It sounds thin because it can not capture the full range of audio freqency.

**Q12.** Calculate the bit rate of a **6-channel** surround mix at **48 kHz, 24-bit**. Give the answer in Mbps.

✏️ Answer: 48 * 24 * 6 / 1000 = 6.912Mbps

**Q13.** Going from 8-bit to 9-bit, how many more states do you get? What happens to the number of states every time you add one bit?

✏️ Answer: 2^9 - 2^8 = 256  Adding one more bit will add the same amout of bits as before.

**Q14.** An uncompressed HD stream is about 1.5 Gbps. H.264 squeezes it down to about 5 Mbps. Roughly what compression ratio is that, and what do you lose to get it?

✏️ Answer: Roughly 300:1. We lose the details of the video.

---

## Round 4 — Scenarios (the exam's favourite style)

**Q15.** A client wants to compress (a) a year of accounting spreadsheets, (b) a training video and (c) background music for a lobby. Lossless or lossy for each? Why?

✏️ Answer: (a) Lossless, we have to keep all spreadsheets data as same as before. (b) lossy, human eyes can not distinguesh the uncompressed video and compress video most of the time. (c) lossy, human ears can not distinguesh the uncompressed audio and compress video most of the time, and people mostly won't pay attention to the background music most of the time.

**Q16.** Sort these into lossless or lossy: MP3, ZIP, JPEG, FLAC, H.264, PNG, JPEG2000, HEVC.

✏️ Answer: lossless: ZIP, FLAC, JPEG2000 lossy: MP3, JPEG, H.264, HEVC

**Q17.** A colleague receives a `.avi` file that won't play on their laptop, although other `.avi` files play fine. What is the most likely cause, and how do they fix it?

✏️ Answer: The .avi file probrobly has the wrong file suffix. They should open up the file and check the matadata to see what is the actual decode method.

**Q18.** An analog audio signal runs 300 m through several amplifiers and arrives full of hiss. Why can't you just add one more amplifier at the far end to fix it?

✏️ Answer: Because the amplifier will amplify the noise already got introduced to the analog audio, which making the noise even stronger than the original audio.

**Q19.** The same 300 m run carries a digital signal through several repeaters. Why does it arrive clean? What *can* still ruin it?

✏️ Answer:The digital signal got recovered in every repeaters. If the noise is too strong that cause the voltage changed, it will flip the 1 to 0 or 0 to 1, which will damage the data.

**Q20.** You copy an analog cassette 10 times in a row (a copy of a copy of a copy). Then you copy an MP3 file 10 times the same way. Describe the quality of copy #10 in each case, and name the effect.

✏️ Answer: The #10 cassette will have audio quality loss, due to the physical tape can be damaged. MP3 file will still have to same data and quality, because they are excat same bit and have no physical affect.

---

## Round 5 — Trap check

**Q21.** True or false? Explain each.
- a) Bit depth is the number of samples taken per second. false, Bit depth means how many data captured each time.
- b) Sampling at exactly 2× the highest frequency is enough. false, exact 2x will get nothing, because it happens capture the moment when the voltage back to 0. which is half of the cycle.
- c) A container compresses the audio and video inside it. false, container just stores the data, never does anything.
- d) Lossy compression is never acceptable in professional AV. false, lossy compression helps the media tranmit efficiency, and network banwidth management.

✏️ Answer:

**Q22.** What happens if you sample below the Nyquist rate? What is the effect called? Give a visual example from film.

✏️ Answer: It will produce undishgunable data. I forgot what it called. Example is the car wheel display on old film, some how it is spinning reverse.

---

## Your reflection (fill in last)

- The question I was least sure about: Q1, Q2, Q3, Q4, Q6, Q7, Q8, Q10, Q11, Q12, Q13, Q15, Q18, Q19, Q20, 
- The idea I'd most likely forget in a month: Q16, Q9, Q22, Q5
