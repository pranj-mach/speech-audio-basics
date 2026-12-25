# Speech audio basics: waveform, mel spectrogram and noise

Part of my work on the UB audio team (speech / audio ML).

`audio_project.ipynb`:

1. Downloads a 15-second speech clip (no background music) with `yt-dlp` and converts it to 16 kHz mono with `ffmpeg`.
2. Plots the waveform and an 80-band mel spectrogram (`n_fft=1024`, `hop_length=256`).
3. Adds white Gaussian noise at a target SNR (signal power / 10^(SNR/10)) and checks the measured SNR.
4. Compares clean audio with 20, 10 and 0 dB SNR on one shared dB colour scale, so the rising noise floor is visible.

`TTS_VC_Cloning.pptx`: a short deck on how text-to-speech, voice conversion and voice cloning differ, with examples.

## Run it on a Mac

```bash
brew install ffmpeg
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook audio_project.ipynb
```

Run the cells in order.
The audio files are not in the repo; the first cell downloads and makes them.
