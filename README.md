# NeuroPath

A free web app that teaches high school students how prosthetic hands read muscle signals (EMG), then helps them write a specific, personal email to a research lab.

**Open the app:** https://paulacecilia0489.github.io/NeuroPath/

![The Signal Lab: a noisy simulated muscle signal and its power spectrum](docs/screenshot.png)

> **Educational project.** The signal-processing code is real, but the built-in muscle signals are simulated. The lab directory lists real labs from public university pages; they are not partners and have not endorsed NeuroPath.

Built by Paula Cecilia Pabon Ruiz, with AI assistance.

## Why I built it
I built NeuroPath after noticing a lack of resources for high schoolers with no experience in neuroengineering, and the systemic bottleneck that comes with not being able to get university-level research as a high schooler with no experience. Thus, I wanted to bridge the gap between curiosity for neuroengineering and actually being able to learn the basics and apply these newfound skills in meaningful research labs, tailored to the user's prior extracurriculars and research interests.

Earlier this year, I went on a massive cold emailing sprint. I sent 40 emails per week, got a ton of rejections, sent a ton of follow-up emails, and spent hours researching the labs I reached out to, to decide if their research and current papers actually aligned with my academic interests. I curated a system for this sprint, and out of the nearly 150 emails I sent, I landed 2 research positions: one as a coding research assistant, and another as an independent IRB-approved project I am leading under the guidance of a university professor.

I think this process would have been much more successful and less time-consuming if someone had simply explained it to me. NeuroPath is the tool I wish I had earlier this year. It explains the exact cold emailing formula that worked for me and landed me those 2 positions, and even when I didn't get a position, it helped me start connections at labs that interested me.

## Run it
Use the [live app](https://paulacecilia0489.github.io/NeuroPath/), or run it on your own computer:

```bash
git clone https://github.com/paulacecilia0489/NeuroPath.git
cd NeuroPath
python -m http.server 8000
```

Then open http://localhost:8000. There is nothing to install or build, and no data leaves your device.

## Testing and validation
Four layers, all runnable on your own computer. Numbers below are from the packaged version.

```
node tests/unit.test.js               # 54 checks of the math, edge cases, CSV safety and outreach rules
python3 tests/validate_scipy.py       # cross-checks dsp.js against SciPy/NumPy (pip install numpy scipy)
python3 tests/browser_test.py         # clicks through the whole app in real Chromium (pip install playwright)
python3 tests/browser_features_test.py  # presets, badges, sound, lab bridge, checklist, downloads, routing, speed
```

**How the signal processing was validated.** Besides unit tests on known signals (a 100 Hz sine must pass, a 60 Hz sine must be removed, an FFT must find a 120 Hz tone), `validate_scipy.py` runs the same 6-second test signal through `dsp.js` and through SciPy/NumPy and compares:

| Stage | Difference from SciPy/NumPy |
|---|---|
| Band-pass 20-450 Hz (4th-order Butterworth, zero-phase) | 0.002 % relative RMS error |
| 60 Hz notch (zero-phase) | 0.11 % |
| Envelope low-pass 5 Hz | 0.09 % |
| Welch power spectrum | 0.03 dB maximum |

**Edge cases covered:** all-zero signal, constant (flat) signal, DC offsets from -4000 to 1,000,000, tiny (1e-6) and huge (1e6) amplitudes, out-of-range cutoffs (negative, zero, above Nyquist), NaN parameters (rejected with an error), empty and one-sample arrays, infinite thresholds, 100 Hz and 20 kHz sample rates, and malformed CSVs.

**Speed (headless Chromium, no GPU):** about 10-20 ms for a full recompute (varies by run) and redraw of the 12-second signal after a slider change (budget for 60 fps is 16.7 ms), and about 60 frames per second during gripper playback. Slider events are coalesced with `requestAnimationFrame`, so dragging never queues up work. Real phones and laptops will differ.

## Files
| File | What it does |
|---|---|
| `index.html` | Page structure |
| `style.css` | Look and layout, light and dark mode, phone layout |
| `dsp.js` | **Signal processing**: filters, FFT, envelope, detection, scoring, simulated muscle, CSV import |
| `labs.js` | Lab matching and the outreach-email rules |
| `labs-data.js` | The lab list (real labs, with sources) and settings. **You edit this.** |
| `app.js` | Connects everything to the page: plots, sliders, challenge, gripper, quiz, lab finder |
| `tests/` | Unit tests, SciPy cross-check, two browser test suites |
| `CODE_GUIDE.md` | **Read this.** Explains the code so you can answer questions about it |

## Features at a glance
- **Signal Lab:** five-step EMG pipeline, scored challenge (Easy / Medium / Hard), three one-click example signals (resting muscle, moderate contraction, max flex with artifact noise), live status badges, optional sound (off by default), virtual gripper, upload your own CSV.
- **Find a lab:** matching on topics and skills, topic tags (EMG, EEG, signal processing...), a bridge from the Signal Lab to related labs, and a guided outreach draft: a question of your own, a specificity check, an optional self-reported practice sentence, a four-point checklist that unlocks copy / download / open-in-email, an optional "one task you could take on" line, a live draft check for spam-style patterns, and a **Schedule send** reminder with the next Tuesday-Thursday 8 AM slot.
- **Sending guide:** best days, hours and months (with a note for today's date), how to avoid the spam folder, and how to follow up on the same thread. These are common rules of thumb, and the page says so.
- **Routing:** `#lab`, `#find`, `#about` (plus aliases such as `#matcher`); any unknown hash falls back to the Signal Lab.



## Limitations
- The simulated muscle is a model, not a recording. It includes realistic problems but is simpler than real EMG.
- The lab directory is small and was checked against public pages on the date shown in each entry. Addresses and policies change, and most labs do not say whether they take high school students.
- The gripper uses one on/off threshold. Real prosthetics add graded force and pattern recognition.

## License
[MIT](LICENSE)
