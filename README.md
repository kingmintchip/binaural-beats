# Binaural Waves

A free, open-source binaural beats generator for focus, relaxation, and sleep. No signups, no ads — just you and your headphones.

**[▶️ Try it now](https://kingmintchip.github.io/binaural-beats/)**

## What are binaural beats?

Binaural beats are two slightly different frequencies played separately to each ear. Your brain perceives the difference as a rhythmic pulse, which can influence your brainwave state:

- **Delta (2 Hz)** — Deep sleep
- **Theta (6 Hz)** — Meditation & relaxation
- **Alpha (10 Hz)** — Focus & clarity
- **Beta (20 Hz)** — Alert & energized

Research suggests these frequencies can help with concentration, sleep quality, and meditation depth. This tool lets you experiment with them safely.

## Features

✨ **Free & open-source** — No paywalls, no tracking, no BS  
🎧 **Stereo panning** — Full left/right separation for the binaural effect  
📊 **Live waveform visualization** — See both channels in real time  
⏱️ **Smart timers** — Sleep (gradual fade) and Focus (quick cutoff)  
🎯 **Presets** — One-tap access to Sleep, Meditate, Focus, Alert modes  
🎚️ **Full control** — Adjust base frequency, beat frequency, and volume  
📱 **Mobile-friendly** — Works on phones, tablets, and desktops  
🔇 **Privacy-first** — No audio recorded or transmitted anywhere  

## How to use

1. **Open the app** at https://kingmintchip.github.io/binaural-beats/
2. **Put on headphones** (required for the stereo effect)
3. **Choose a preset** or manually adjust frequencies
4. **Hit "Start tones"** and set a timer if you want
5. **Relax** — adjust volume as needed

### Tips

- **Start low volume** — Let your ears adjust; you don't need it loud
- **Use consistently** — Effects are cumulative; try daily for a week
- **Experiment with frequencies** — What works varies by person; try different beat frequencies
- **Keep a log** — Note which frequencies help you focus or sleep best
- **Sleep timer** — Automatically fades out over 3 minutes so you don't wake to silence

## Technical details

Built with the Web Audio API. Runs entirely in your browser — no backend, no servers, no data collection.

- **Audio:** Pure sine wave oscillators with stereo panning
- **Visualization:** Real-time FFT analysis of left and right channels
- **Timer:** Background-safe interval timers with smooth gain ramping

## How is this free?

Good question. This is a passion project, not a business. I built it for myself and wanted to share it. If you find it valuable and want to support ongoing development:

- [GitHub Sponsors](https://github.com/kingmintchip) — Recurring support
- [Buy Me a Coffee](https://buymeacoffee.com) — One-time tip
- Star this repo — Helps others discover it

## FAQ

**Q: Is this safe?**  
A: Yes. Binaural beats at safe volumes are non-invasive. That said, consult a doctor if you have epilepsy, as audio stimulation can be a trigger for some people. Avoid driving while listening.

**Q: How long should sessions be?**  
A: Start with 15–20 minutes. Some people use 45–90 minute sessions for work blocks. Experiment and find what works for you.

**Q: Does it work scientifically?**  
A: There's peer-reviewed research supporting binaural beats for stress reduction, focus, and sleep, though effects vary by person. Think of it as a tool to experiment with, not a guarantee.

**Q: Can I use it offline?**  
A: Not yet, but service worker caching is planned. For now, it requires an internet connection on first load.

**Q: Will you add [feature]?**  
A: Maybe! Open an issue or pull request with your idea.

## Development

This is a single-file HTML app with vanilla JavaScript. No build step, no dependencies. Fork it, modify it, learn from it.

```bash
# Clone the repo
git clone https://github.com/kingmintchip/binaural-beats.git
cd binaural-beats

# Open in your browser
open index.html
```

Want to add a feature? Pull requests welcome.

## License

MIT — Do whatever you want with this code.

---

**Made with ❤️**  
Questions? [Open an issue](https://github.com/kingmintchip/binaural-beats/issues)
