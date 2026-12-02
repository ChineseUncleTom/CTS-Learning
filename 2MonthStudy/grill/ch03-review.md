# Chapter 3 grill: review (Dec 2026)

**Score: 12 ✅ · 7 🟡 · 3 ❌ (out of 22)**

| Q | Mark | Fix |
| :-: | :-: | --- |
| 1 | 🟡 | Analog = continuous ✅. Digital = **discrete**: a *small, fixed* number of states (binary: just two), not "a lot of states". "Many varying states" describes **analog**. |
| 2 | ✅ | 1 = on (high), 0 = off (low). |
| 3 | ❌ | The waveform is **analogous to the physical phenomenon** it represents: the mic's voltage rises and falls exactly like the sound pressure (or the light brightness). |
| 4 | 🟡 | Container = structure ✅. Codec = the encode/decode **method** ✅. But metadata lives in the **container**, not the codec. |
| 5 | ❌ | Swapped. **Sampling rate → accuracy** (how *often*; gets the frequency right). **Bit depth → precision** (how *finely* each level is measured). Neither is about playback speed. |
| 6 | ✅ | Note it applies to *any* signal, not just audio. |
| 7 | ✅ | Strictly *more than* 40 kHz; CD = 44.1 kHz. |
| 8 | ✅ | 8 · 256 · 65,536; CD = 16-bit. |
| 9 | ❌ | **Sample rate × bit depth × channels** = 44,100 × 16 × 2 = **1,411,200 bps ≈ 1.411 Mbps**. 44.1 is k**Hz**, not kbps. |
| 10 | ✅ | 800 Mbps; b = bit, B = byte = 8 bits. |
| 11 | ✅ | 4 kHz max; voices lose their upper harmonics, so they sound thin. |
| 12 | ✅ | 48,000 × 24 × 6 = 6,912,000 bps = 6.912 Mbps. |
| 13 | 🟡 | 256 more ✅. Rule: each extra bit **doubles** the number of states. |
| 14 | ✅ | ≈ 300:1; you lose fine detail (and encoding adds latency). |
| 15 | ✅ | Excellent reasoning on all three. |
| 16 | 🟡 | Missed **PNG**, which is lossless. Everything else is right. |
| 17 | 🟡 | Most likely the **codec** inside isn't installed. The AVI cup is fine, the recipe is missing. Fix: install the codec or use a player with many codecs (e.g. VLC). Checking the metadata to see which codec it needs is a good first step. |
| 18 | ✅ | The amplifier can't tell noise from signal, so it boosts both. |
| 19 | ✅ | Regenerated at each repeater. Bit flips from extreme noise, or physical damage, can still ruin it. |
| 20 | 🟡 | MP3 ✅. Analog: each copy **adds noise** on top of the previous copy's noise, not only physical damage. The effect is **generation loss**. |
| 21 | ✅ | All four right; (b) was explained especially well. |
| 22 | 🟡 | Wagon wheel ✅. The effect is **aliasing**: the samples rebuild a *false, lower* frequency that wasn't there. |

## Round 2 follow-up

**Score: 6 ✅ · 2 🟡 · 1 ❌ (out of 9)**

| # | Mark | Fix |
| :-: | :-: | --- |
| 1 | ✅ | Two states; "many varying states" = analog. |
| 2 | 🟡 | Point the arrow the other way: the voltage is analogous to the **sound pressure** (the air-pressure wave of the voice). |
| 3 | ❌ | Swapped. **MP4 = container** (the cup), **H.264 = codec** (the recipe). Metadata in the container ✅. |
| 4 | 🟡 | Bit depth ✅, but the reason was wrong: bit depth is **how many levels each sample can have**, not how many samples you take (that's sample rate). |
| 5 | ✅ | 44,100 × 16 × 1 = 705,600 bps ≈ 0.7056 Mbps. |
| 6 | ✅ | 16 → 32; each bit doubles the states. |
| 7 | ✅ | PNG lossless; JPEG2000 and MPEG-2 are the numbered names (check the book for MPEG-2). |
| 8 | ✅ | Missing video codec → install it or use VLC. |
| 9 | ✅ | Generation loss; aliasing. |

**Still shaky:** container vs codec, and what sample rate vs bit depth each measure.

## Round 3

**Score: 1 ✅ · 1 🟡 · 1 ❌ (out of 3)**

| # | Mark | Fix |
| :-: | :-: | --- |
| 1 | ✅ | Containers: .mov .mkv .avi · Codecs: HEVC FLAC MP3. **Container vs codec: fixed.** |
| 2 | 🟡 | Rate = how **often** → **accuracy** (right *frequency*). Depth = how **finely** → **precision** (right *level*). |
| 3 | ❌ | **Raise the sampling rate.** 8 kHz can only capture up to 4 kHz (Nyquist), so high notes are lost. High notes = high frequency = a sampling-rate problem. |

**Rule to remember:** pitch / high notes / frequency → **sampling rate**. Loudness / quiet detail / grainy steps → **bit depth**.

## Round 4

**Score: 5 ✅ (out of 5)** — rate vs depth: **fixed.**

1. Dull cymbal at 22 kHz → rate · 2. Stair-step fade → depth · 3. 4-bit hiss → depth · 4. Whistling tones at 16 kHz → rate (aliasing) · 5. Rate = how often, depth = how finely.

## ✅ Chapter 3 complete

Revisit on the Day 7 review day: Q3 (analog is analogous to the physical phenomenon), Q9 (CD bit rate, 1.411 Mbps), and the rate-vs-depth rule.
