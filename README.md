# Type Garden 🌸

Ek interactive **typography garden** — type karo, aur har character se phool/patte/bel uchhalte hain. Banaiye animated lyrics videos with audio, aur export kariye MP4 share karne ke liye.

## Features
- ⌨️ **Type mode** — type karo space bahelte hain, aur har letter ek unique plant ban jata hai
- 🎨 **10 palettes** — Rose noir, Paper, Midnight, Citrus, Orchid, Moss, Tomato, Butter, Blush, Mono
- 🖼️ **Poster mode** — 6 motions (Breathe, Grow & wither, Typed, Gust, Reach, Scatter)
- 📜 **Lyrics + full-song video export** — `.lrc`/`.txt` lyrics + audio upload karo, aur poori song + typography ka MP4 download karo
- ✏️ **Lyrics editor** — textarea me edits karo, timestamps shift karo, sort/even-split/clean karo
- 🔈 **Advanced player** — volume, mute, playback speed
- 📐 **Aspect ratios** — 1:1, 9:16, 16:9, 4:5

## Run
Sirf `type-garden.html` ko browser me kholo (file double-click). Better: local server chalao:

```bash
python -m http.server 8000
# then open http://localhost:8000/type-garden.html
```

> Best experience **Chrome/Edge** me — MP4 export ke liye MediaRecorder `video/mp4` support chahiye. Firefox me `webm` fallback hota hai.

## Export video (full song + typography)
1. **Poster** mode me jao
2. **1 · Song (audio)** upload karo
3. **2 · Lyrics (.lrc / .txt)** upload karo
4. **Export lyric video** dabao → playback khud chalega aur full-song MP4 auto-download hoga

Single-file app — koi build/dependency nahi. ✨
