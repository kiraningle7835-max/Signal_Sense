# Week 2: Fourier Transform and Filtering

**Estimated time:** 8 to 10 hours (about 1.5 hours per day, or two long sessions).

Last week you generated and plotted signals. This week you learn to look **inside** a signal with the Fourier Transform, and to **clean it** with filters. These are the two skills the rest of the project builds on (Week 3 turns what you see in the spectrum into machine-learning features).

## Goals
By the end of this week you should be able to:
1. Explain the time domain vs the frequency domain in your own words
2. Compute a correctly scaled amplitude spectrum with `np.fft.rfft`
3. Explain frequency resolution, the Nyquist frequency and spectral leakage
4. Choose and design low-pass, high-pass, band-pass and band-stop Butterworth filters with `scipy.signal`
5. Remove 50 Hz mains hum and high-frequency noise from a real-looking recording, and measure the improvement with SNR
6. Compute Total Harmonic Distortion (THD) of a power-supply voltage from its spectrum

## Suggested schedule

| Day | Do this | Time |
|-----|---------|------|
| 1 | Watch the Fourier videos (Core resources 1 and 2) | 1.5 h |
| 2 | Read the SciPy/NumPy docs listed below, skim DSPguide Ch. 12 | 1 h |
| 3 | Work through `02_tutorial_fourier_and_filtering.ipynb` (run every cell and change the numbers) | 2 h |
| 4 to 6 | Do `02_assignment.ipynb` parts A to F | 3 to 4 h |
| 7 | Reflection (part G), Run All, push to GitHub, share the link | 0.5 h |

## Resources

### Core (do these first)
1. **3Blue1Brown, "But what is the Fourier Transform? A visual introduction"** (YouTube). The best visual intuition for what the transform does. Watch it again even if you saw it in Week 1: https://www.youtube.com/watch?v=spUNpyF58BY
2. **Steve Brunton, "Fourier Analysis" playlist** (YouTube). Watch the episodes on *The Discrete Fourier Transform (DFT)*, *The Fast Fourier Transform (FFT)* and *Denoising Data with FFT*. Episode list: https://www.classcentral.com/classroom/youtube-fourier-analysis-80314
3. **SciPy documentation for `scipy.signal.butter`**. Read the parameters and the high-pass example at the bottom: https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.butter.html
4. **NumPy FFT reference** (`rfft`, `rfftfreq`): https://numpy.org/doc/stable/reference/routines.fft.html

### Read for depth
5. **The Scientist and Engineer's Guide to Digital Signal Processing** by Steven W. Smith. Free, practical and written without heavy maths. Read **Chapter 12 (The Fast Fourier Transform)**, **Chapter 14 (Introduction to Digital Filters)** and **Chapter 15 (Moving Average Filters)**; Chapter 19 (Recursive Filters) is a good optional extra: https://www.dspguide.com/pdfbook.htm
6. **MIT OpenCourseWare, Signals and Systems (Prof. Alan Oppenheim)**. Lecture 7 (*Continuous-Time Fourier Series*) and the following lecture on the Fourier Transform. Course page: https://ocw.mit.edu/resources/res-6-007-signals-and-systems-spring-2011/
7. **Python Numerical Methods, Chapter 24 (Fourier Transform)**, from UC Berkeley, with runnable Python code. Start at section 24.3: https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter24.03-Fast-Fourier-Transform.html
8. **SciPy signal processing tutorial**: https://docs.scipy.org/doc/scipy/tutorial/signal.html

### Reference book
**Signals and Systems**, A. V. Oppenheim and A. S. Willsky (with S. H. Nawab), 2nd Edition, Prentice Hall. Read **Chapter 3** (Fourier Series), **Chapter 4** (Continuous-Time Fourier Transform), **Chapter 5** (Discrete-Time Fourier Transform) and the filtering sections of **Chapter 6**. These are 2nd-edition chapter numbers; the 1st edition used in the MIT lectures numbers them slightly differently.

### Go deeper (optional)
9. **Jake VanderPlas, "Understanding the FFT Algorithm"** shows *how* the FFT is fast, by coding it from scratch: https://nbviewer.jupyter.org/url/jakevdp.github.io/downloads/notebooks/UnderstandingTheFFT.ipynb

## What is in this folder

| File | Purpose |
|------|---------|
| `02_tutorial_fourier_and_filtering.ipynb` | Worked examples of everything you need. Read and run it first. |
| `02_assignment.ipynb` | The graded assignment with self-check cells. |
| `data/mystery_signal.csv` | The recording for the assignment (2000 Hz, 2 s). |

## Assignment: "The Mystery Signal" (100 points + 10 bonus)

A sensor recorded a signal that hides two useful tones, 50 Hz mains hum, a high-frequency buzz and random noise. You will find what is inside and clean it.

| Part | Task | Points |
|------|------|--------|
| A | Write a correctly scaled amplitude-spectrum function | 10 |
| B | Identify every component of the mystery signal from its spectrum | 15 |
| C | Show spectral leakage and fix it with a Hann window | 10 |
| D | Design a notch and a low-pass filter, reach SNR of at least 12 dB | 25 |
| E | Compare causal (`sosfilt`) and zero-phase (`sosfiltfilt`) filtering | 10 |
| F | Compute the THD of a distorted mains voltage (Electrical application) | 20 |
| G | Short written reflection | 10 |
| Bonus | Spectrogram of a frequency sweep (like a motor starting) | +10 |

Each part has a **check cell** that tells you immediately if your answer is correct, so you always know where you stand.

### Rules
- Use only NumPy, SciPy, pandas and Matplotlib.
- Do not use the `clean_reference` column to design filters; it is only for measuring your final result.
- Write your own explanations. Discussing ideas in the group is encouraged, copying code or answers is not.

### How to run it
- **Locally:** `pip install -r ../requirements.txt`, then `jupyter notebook` in this folder.
- **Google Colab:** upload the notebook and `data/mystery_signal.csv`, then change the file path in the first code cell to `'mystery_signal.csv'`.

## Deliverable
Your completed `02_assignment.ipynb`, with all check cells passing, all answers written, and run top to bottom with **Restart kernel and Run All**. Push it to your own GitHub repo and share the link in the group.

## Common mistakes (read before you start)
- Forgetting `fs=fs` in `butter(...)`, so your cutoffs are interpreted as fractions of Nyquist instead of Hz
- Reading amplitudes straight from `abs(fft)` without the `2/N` scaling
- Choosing a low-pass cutoff so low that it also removes a wanted tone
- Using `output='ba'` with high orders (use `output='sos'`)
- Judging a filter only by looking at the waveform. Always check the spectrum and compute the SNR.

## Looking ahead
**Week 3:** you will turn the things you measured this week (peak frequencies, band energy, RMS, THD-like ratios) into **features** and train machine-learning classifiers on them.
