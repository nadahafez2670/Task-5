# Audio Noise Reduction & Hidden Word Recovery

> **أنا مش عارفة الكلمة عربي ولا انجلش بس انا سمعاها "مع السلامة"😭**

## Project Overview

The goal of this task was to recover a hidden spoken word/phrase from an audio signal heavily corrupted by loud buzzing noise and clipping.

Instead of applying random filters, the analysis was built **incrementally**: each result was inspected in the frequency/time-frequency domain, then used to decide what to test next. Listening was also used after each major experiment to determine whether a frequency-domain improvement actually translated into better speech intelligibility.

---

# 1. Initial Signal Inspection

The first step was to understand what we were dealing with before filtering.

### Signal properties

- Sampling Rate: **48,000 Hz**
- Number of Samples: **53,625**
- Duration: **1.1171875 seconds**
- Data Type: **int16**
- Shape: **(53625,)**
- Minimum amplitude: **-32767**
- Maximum amplitude: **32767**

The signal contained very strong noise and severe clipping.

Because the objective was not simply to make the waveform look cleaner, the main criterion throughout the process was:

> **Can we reduce the interference while making the hidden speech more understandable?**

---

# 2. First Attempt: Low-pass Filtering

The first processing stage was a low-pass filter.

The reason for starting here was to reduce high-frequency noise and make the remaining low-frequency structure easier to analyze.

After low-pass filtering, the buzzing was still clearly present, but the resulting signal was more suitable for spectral analysis.

This gave us a cleaner starting point for identifying the dominant interference rather than immediately applying multiple filters.

---

# 3. Spectrum Analysis → Finding the Main Interference

After low-pass filtering, the spectrum was analyzed to determine which frequency components were dominating the signal.

The strongest detected component was:

**320.45 Hz → -21.43 dB**

Other detected components included:

| Frequency | Magnitude |
|---:|---:|
| 320.45 Hz | -21.43 dB |
| 959.55 Hz | -45.25 dB |
| 293.59 Hz | -45.39 dB |
| 169.17 Hz | -51.53 dB |
| 68.92 Hz | -55.48 dB |
| 470.83 Hz | -55.61 dB |
| 267.64 Hz | -55.91 dB |
| 921.06 Hz | -56.27 dB |
| 132.48 Hz | -56.91 dB |
| 722.35 Hz | -57.40 dB |

The large difference between the 320.45 Hz component and the other components made **320.45 Hz the first frequency worth testing as the main buzzing component**.

This led directly to the next step: checking whether the component was persistent over time.

---

# 4. Spectrogram → Checking the 320 Hz Component Over Time

A spectrogram was generated around the low-frequency region to see how the 320 Hz component behaved over time.

The analysis showed that there was a strong region of energy around 320 Hz across the recording.

However, it was not simply an isolated razor-thin line. There was also a broader region of energy below approximately 400 Hz.

This observation became important later:

> We could not safely remove the entire 300–400 Hz region because some of that energy could belong to the speech itself.

So instead of immediately using a wide band-stop filter, we first targeted the strongest component specifically.

---

# 5. First Main Experiment: 320.45 Hz Notch

Based on the spectrum and spectrogram, a notch filter was applied specifically around **320.45 Hz**.

The initial quality factor was:

\[
Q=30
\]

This produced a narrow notch centered on the dominant interference.

### Frequency-domain result

Before notch:

**-21.43 dB**

After notch:

**-52.45 dB**

Attenuation:

**31.01 dB**

So the dominant spectral component was reduced by approximately **31 dB**.

### Listening result

This was the first experiment that produced a clearly noticeable improvement:

- The buzzing became weaker.
- The speaker's voice started to emerge.
- The signal became more promising for speech recovery.
- The word was still not clearly understandable.

At this point, the 320 Hz component was confirmed as an important part of the interference.

This result became our first useful **baseline** for all later experiments.

---

# 6. Building on the 320 Hz Result: Possible Harmonic at 959.55 Hz

Since the dominant component was around 320.45 Hz, we investigated whether the peak around 959.55 Hz could be a harmonic.

The expected third harmonic is:

\[
3 \times 320.45 = 961.35\ Hz
\]

The observed component:

\[
959.55\ Hz
\]

is close enough to investigate, but not identical.

So rather than assuming it was a harmonic, we tested it experimentally.

A notch filter was applied around:

**959.55 Hz**

### Result

The frequency-domain component was attenuated, but listening revealed **almost no additional improvement** compared with the 320 Hz notch alone.

### Decision

We therefore did not treat the 959.55 Hz component as an important contributor to speech intelligibility.

This is why later experiments were compared against the 320 Hz result instead of continuously stacking more harmonic notches.

---

# 7. Returning to the 320 Hz Component: Wider Notch Experiment

The spectrogram had shown that the energy around 320 Hz was broader than a single narrow spectral line.

So the next question was:

> Would a slightly wider notch remove more of the buzzing without destroying the speech?

The quality factor was changed from:

\[
Q=30
\]

to:

\[
Q=15
\]

A lower Q produces a wider notch.

### Listening result

The wider notch:

- Reduced the buzzing slightly more.
- Made the speech somewhat more noticeable.
- Still did **not** make the hidden word clearly understandable.

We therefore did not continue widening the notch aggressively, because the broad region below 400 Hz could contain useful speech information.

---

# 8. Combined Experiment: Q=15 + 959.55 Hz

We then tested whether the wider 320 Hz notch would benefit from the previously tested harmonic notch.

The chain was:

```text
Low-pass
   ↓
320.45 Hz notch (Q=15)
   ↓
959.55 Hz notch
```

### Result

The listening result was essentially the same as the Q=15 result without the 959.55 Hz notch.

Therefore:

> Adding the 959.55 Hz notch did not provide a meaningful audible improvement.

This helped narrow down the problem instead of simply adding more filters.

---

# 9. Amplitude Normalization Check

At this stage, the recovered voice sounded relatively low.

Before assuming that the filtering itself was the problem, amplitude normalization was tested for listening purposes.

Normalization increased the playback level, but it did **not** make the word sufficiently understandable.

Therefore, the main limitation was not simply the output volume.

---

# 10. Changing the Strategy: Direct Sinusoidal Noise Subtraction

Since notch filtering could reduce the 320 Hz peak but could not fully recover the speech, a different hypothesis was tested.

Instead of saying:

> "Remove everything around 320 Hz."

we tried:

> "Model the buzzing itself and subtract only that estimated signal."

The interference was modeled as:

\[
n(t)=A\sin(2\pi ft+\phi)
\]

with:

- Frequency = **320.45 Hz**
- Estimated amplitude = **0.17**
- Estimated phase = **-1.5782 rad**

The amplitude and phase were estimated using least squares.

### Result

The resulting audio became **worse**.

The subtraction appeared to remove or distort useful speech information.

This suggested that the real interference was not behaving like one perfectly fixed sinusoid over the entire recording.

So the global subtraction approach was rejected.

---

# 11. Adaptive / Frame-based Subtraction

The next idea was to make the noise model change over time.

Instead of estimating one amplitude and phase for the whole recording:

```text
Whole recording
      ↓
One sine wave
      ↓
Subtract
```

we attempted:

```text
Recording
   ↓
Short frames
   ↓
Estimate local amplitude + phase
   ↓
Reconstruct local 320 Hz interference
   ↓
Subtract
```

The goal was to account for possible changes in the buzzing over time.

### Result

The first adaptive implementation produced an unusable signal with little or no audible speech.

A more controlled version was then tested using **partial subtraction** rather than removing the estimated component completely.

Even the partial subtraction result was still worse than the low-pass + 320 Hz notch baseline.

### Decision

The subtraction family of approaches was therefore abandoned.

This experiment was useful because it showed that, for this particular recording, **preserving the speech with a notch filter was better than explicitly reconstructing and subtracting a sinusoidal noise model**.

---

# 12. Another Strategy: Speech-oriented Band-pass

At this point, another possibility was considered:

Maybe the low-pass filter itself was removing speech information that was necessary to understand the word.

So instead of:

```text
Original
   ↓
Low-pass
   ↓
320 Hz notch
```

we tested:

```text
Original
   ↓
Speech-oriented band-pass
   ↓
320 Hz notch
```

The band-pass range was:

- Lower cutoff: **80 Hz**
- Upper cutoff: **4000 Hz**
- Filter order: **6**

The 320.45 Hz notch was then applied to the band-pass output.

### Result

The band-pass + notch version sounded worse than the low-pass + 320 Hz notch version.

The low-pass result preserved the speech better from a listening perspective.

Therefore, the low-pass approach was kept as the preferred preprocessing stage.

---

# 13. What the Experiments Tell Us

At this point, the experiments form a clear progression rather than a collection of unrelated filters.

### Observation 1

The original signal contained severe noise and clipping.

↓

### Observation 2

Low-pass filtering made the low-frequency interference easier to analyze.

↓

### Observation 3

The spectrum revealed a dominant **320.45 Hz** component.

↓

### Observation 4

The spectrogram showed that the 320 Hz region persisted over time, but also that there was broader energy around/below 400 Hz.

↓

### Experiment 1

A narrow 320.45 Hz notch reduced the dominant component by approximately **31 dB** and noticeably reduced the buzzing.

↓

### Experiment 2

The 959.55 Hz component was tested as a possible harmonic, but listening showed little benefit.

↓

### Experiment 3

The 320 Hz notch was widened from Q=30 to Q=15. This gave a small additional improvement but still did not fully recover the word.

↓

### Experiment 4

Direct sinusoidal subtraction was attempted. It damaged the audio instead of improving it.

↓

### Experiment 5

Adaptive subtraction was attempted to allow the noise to vary over time. It also performed worse than the notch baseline.

↓

### Experiment 6

A speech-oriented 80–4000 Hz band-pass was tested. It performed worse than the low-pass approach.

↓

### Final selection

The best practical result remained:

```text
Original Audio
      ↓
Low-pass Filtering
      ↓
320.45 Hz Notch
      ↓
Q = 15
      ↓
Best listening result obtained
```

---

# 14. Final Result

The final selected result was the **low-pass + 320.45 Hz notch (Q=15)** version.

It provided the best balance observed between:

- reducing the dominant buzzing,
- preserving the remaining speech,
- and avoiding excessive removal of the low-frequency speech information.

The 959.55 Hz notch did not provide a meaningful additional audible improvement.

The subtraction approaches were rejected because they produced more speech distortion.

The wider speech-oriented band-pass was also rejected because it sounded worse than the low-pass baseline.

---

# 15. Current Interpretation of the Hidden Word

The recovered speech is still not clear enough for a confident transcription.

During listening, the sound seemed to resemble:

> **"مع السلامة"**

However, this is only a subjective listening impression.

It is **not confirmed** whether the original word/phrase is Arabic or English, and the current result should not be presented as a certain transcription.

---

# 16. Final Experimental Conclusion

The processing successfully identified and strongly attenuated the dominant buzzing component around **320.45 Hz**.

The most successful approach was not the most complicated one. The simple combination of:

**Low-pass filtering + targeted 320.45 Hz notch filtering**

gave the best speech preservation among the tested methods.

Further aggressive frequency removal was avoided because the remaining low-frequency energy may contain useful speech information.

The final recovered audio contains partially audible speech, but the word remains uncertain.

The current best interpretation from listening is:

> **"مع السلامة"** — uncertain.
