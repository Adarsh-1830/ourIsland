# Riya's Birthday Island 🎂

A little 3D island for Riya's 25th birthday.

## Make it yours
Everything you'd want to change is in the `CONFIG` block near the top of `index.html`:
names, every message, the 12 reasons, the KPI board, the pet's name and the colours.

### Photos
Put these in the `img/` folder (or change the `src` paths in `CONFIG`):
- `memory1.jpg` … `memory6.jpg`: the memory lane frames
- `sea1.jpg` … `sea5.jpg`: the photos the jellyfish carry in the underwater cave

Any size works; around 1200 px wide is ideal. A missing photo shows a placeholder, so nothing breaks.

### What's where
- Main island: balloon arch, gift, cake and lanterns, confetti potli, KPI board, memory lane, message bottles,
  hidden stars, hot-air balloon, photo booth, the big tree (rain comes about 1.5 minutes in), hidden treat, dock (dive in)
- Bridge to **Our Future** island: cottage letters, swing for two, lighthouse, her new Amazon office, time capsule
- After the lanterns and night finale, a Night sky / Sunset button appears and is remembered on her next visit

### Photo booth
The camera works on GitHub Pages (https). She'll be asked for permission; if she declines,
she can pick a selfie from her gallery instead. Photos never leave her phone.

Optional: `img/preview.jpg` (1200×630) becomes the preview image when you send the link on WhatsApp.

### Things to set in CONFIG before sending
- `birthday:{day, month}`: her real birthday (the time capsule opens on her 26th)
- `metDate`: the day you met, shown on her sign as "Day N of us"
- `friends`: messages (and optional voice clips) from friends and family for the balloons
- `coupons`, `timeCapsule`, `futureLetters`, `reasons`, `memories`: all yours to rewrite

### Sound (optional)
- `audio/our-song.mp3`: your song, played by the radio near the start
- `CONFIG.music = 'audio/song.mp3'` uses your own song instead of the built-in music box.
- `CONFIG.voiceNote = 'audio/voice.mp3'` plays your voice when she opens the gift. Highly recommended.

## Test it on your computer
Double-clicking `index.html` won't load photos (browser security). Run a tiny server instead:

```
cd riya-birthday
python -m http.server 8000
```
then open http://localhost:8000

## Put it on GitHub Pages
1. Create a new repo, e.g. `happy-birthday-riya`, and upload `index.html`, `img/` and `audio/`.
2. Repo → Settings → Pages → Source: "Deploy from a branch" → `main` / root → Save.
3. After a minute it's live at `https://<your-username>.github.io/happy-birthday-riya/`.

Tip: make the repo name something she won't guess if she follows your GitHub.
