---
name: youtube-visual-summarizer
description: "Turns any YouTube video into a beautiful visual HTML summary. Combines frontend-slides animation engine, Kami design system, Defuddle-style content extraction, and Dankoe's comprehensive summarization framework. Use when the user shares a YouTube URL or asks for a video summary. Trigger phrases: 'summarize this video', 'make me a summary', 'youtube summary', 'visual summary'."
user-invokable: true
disable-model-invocation: false
---

# youtube-visual-summarizer

Transforms YouTube videos into stunning, self-contained HTML visual summaries. Each output combines four proven resources into one deliverable:

- **frontend-slides** (zarazhangrui/frontend-slides) — 16:9 slide engine with animations, stage scaling, keyboard/touch navigation
- **Kami** (tw93/Kami) — Design constraint system: parchment canvas, ink-blue accent, serif typography, whisper shadows
- **Defuddle** (kepano/defuddle) — Philosophy of extracting only the meaningful content, stripping noise
- **Dankoe Summarizer** — Comprehensive multi-layered summary structure: thesis, context, breakdown, nuance, assumptions, connections

## Usage

```
/youtube-visual-summarizer <youtube_url>
```

**Examples:**
```
/youtube-visual-summarizer https://www.youtube.com/watch?v=dQw4w9WgXcQ
/youtube-visual-summarizer https://youtu.be/abc123
```

---

## Prerequisites

Requires `yt-dlp`:

```bash
pip install yt-dlp
# or
brew install yt-dlp
```

---

## Workflow

### Step 1 — Extract video metadata

```bash
yt-dlp --print "%(title)s|||%(upload_date)s|||%(duration)s|||%(channel)s" --no-download "<youtube_url>"
```

### Step 2 — Fetch transcript

```bash
yt-dlp --write-auto-subs --write-sub --sub-lang en,vi --convert-subs vtt --skip-download --output "/tmp/yt_summary" "<youtube_url>"
```

If no subtitles available, note this and skip summarization.

### Step 3 — Clean transcript

Use the following Python pipeline to extract clean text from VTT:

```python
import re

with open(vtt_path, 'r') as f:
    content = f.read()

content = re.sub(r'^WEBVTT.*?\n\n', '', content, flags=re.DOTALL)
content = re.sub(r'Kind:.*?\n|Language:.*?\n', '', content)
content = re.sub(r'^\d{2}:\d{2}:\d{2}\.\d{3} --> \d{2}:\d{2}:\d{2}\.\d{3}.*?\n', '', content, flags=re.MULTILINE)
content = re.sub(r'align:start position:\d+%', '', content)
content = re.sub(r'<[^>]+>', '', content)
content = re.sub(r'\n\s*\n+', '\n', content)

lines = content.strip().split('\n')
deduped = []
for line in lines:
    line = line.strip()
    if line and (not deduped or line != deduped[-1]):
        deduped.append(line)

clean_text = ' '.join(deduped)
```

### Step 4 — Summarize using Dankoe framework

Apply the comprehensive summarization framework from Dan Koe's tweet. Produce a structured summary with these layers:

1. **Core Thesis** — 1-2 sentences of the central argument
2. **Key Points** — Bulleted list of crucial facts, arguments, conclusions
3. **Contextual Framework** — Philosophical, theoretical, historical, or cultural context
4. **Detailed Breakdown** — Section-by-section summary capturing all significant content
5. **Nuanced Perspectives** — Competing viewpoints, counterarguments, qualifiers
6. **Underlying Assumptions** — Unstated premises, worldviews, biases
7. **Connections & Implications** — Broader connections and practical applications

Guidelines:
- Prioritize comprehensiveness over brevity
- Do not simplify complex ideas to distortion
- Do not introduce external information
- Maintain neutrality toward the content's positions
- Note ambiguities explicitly

### Step 5 — Generate HTML visual summary

Create a self-contained HTML file using the combined design system:

#### Design System (Kami)

| Property | Value |
|----------|-------|
| Background | `#f5f4ed` (warm parchment), never pure white |
| Accent | `#1B365D` (ink-blue), used on ≤5% of surface |
| Text | Warm black/gray (`#2b2b2b`, `#4a4a4a`, `#666`) |
| Font | Serif stack: `Charter, Georgia, serif` |
| Shadows | Whisper only: `0 4pt 24pt rgba(0,0,0,0.05)` |
| Cards | White `#ffffff` with whisper shadow |
| Tags | Solid hex backgrounds, never rgba |
| Spacing | 4pt base unit, generous whitespace |

Never use: purple gradients, Inter/Roboto, neon on white, drop shadows, rounded buttons.

#### Slide Engine (frontend-slides)

- 16:9 stage (1920×1080), scaled via JS `transform` to fit viewport
- Single `.html` file, all CSS/JS inline
- `viewport-base.css` — locks viewport, fullscreen stage
- Slide navigation: keyboard arrows, touch swipe, click dots
- Scroll snap on `.slide` elements

#### Animation Patterns (frontend-slides)

Entrance animations per slide:
- Title slide: fade + subtle scale (0.95 → 1)
- Content slides: fade + slide-up 24px
- Key point slides: staggered child fade-in (100ms delay per item)

```css
@keyframes fadeSlideUp {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}
@keyframes fadeScaleIn {
  from { opacity: 0; transform: scale(0.96); }
  to   { opacity: 1; transform: scale(1); }
}
```

#### HTML Template Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Summary: [Video Title]</title>
  <style>
    /* viewport-base.css — lock viewport */
    html, body { margin: 0; padding: 0; overflow: hidden; width: 100%; height: 100%; }
    .deck-viewport { width: 100vw; height: 100vh; overflow: hidden; position: relative; background: #111; }
    .deck-stage { position: absolute; width: 1920px; height: 1080px; transform-origin: 0 0; left: 0; top: 0; }
    .slide { position: absolute; top: 0; left: 0; width: 1920px; height: 1080px; display: flex; flex-direction: column; justify-content: center; padding: 100px 120px; box-sizing: border-box; background: #f5f4ed; color: #2b2b2b; font-family: Charter, Georgia, 'Times New Roman', serif; opacity: 0; transition: opacity 0.5s ease; }
    .slide.active { opacity: 1; z-index: 1; }
    .slide--center { align-items: center; text-align: center; }
    .slide--center .accent-line { margin-left: auto; margin-right: auto; }

    /* Dark variant — lighter navy for readability, high-contrast text */
    .slide--dark { background: #243f63; color: #f0ece3; }
    .slide--dark .section-label { color: #d4cfc0; }
    .slide--dark .accent-line { background: #f5f4ed; }
    .slide--dark .card { background: rgba(255,255,255,0.07); color: #f0ece3; box-shadow: none; border: 1px solid rgba(255,255,255,0.1); }
    .slide--dark .tag { background: rgba(255,255,255,0.12); color: #d4cfc0; }
    .slide--dark .body-text { color: #e8e4da; }
    .slide--dark .body-text strong { color: #f5f4ed; font-weight: 600; }
    .slide--dark .slide-title { color: #f5f4ed; }
    .slide--dark .slide-subtitle { color: #d4cfc0; }
    .slide--dark .blockquote { border-left-color: rgba(245,244,237,0.5); color: #d4cfc0; }
    .slide--dark code { background: rgba(255,255,255,0.12); color: #f5f4ed; }

    /* Light/neutral slides — highlighted text uses ink-blue */
    .body-text strong { color: #1B365D; font-weight: 600; }

    /* Kami-style components */
    .accent-line { width: 60px; height: 3px; background: #1B365D; margin-bottom: 24px; flex-shrink: 0; }
    .tag { display: inline-block; background: #e8e6dc; color: #1B365D; padding: 6px 16px; border-radius: 2px; font-size: 13px; letter-spacing: 0.04em; text-transform: uppercase; margin-bottom: 24px; }
    .card { background: #ffffff; border-radius: 4px; padding: 40px; box-shadow: 0 4px 24px rgba(0,0,0,0.05); }
    .slide-title { font-size: 52px; font-weight: 500; color: #1B365D; line-height: 1.15; margin: 0 0 20px 0; }
    .slide-subtitle { font-size: 24px; color: #666; font-weight: 400; line-height: 1.5; }
    .section-label { font-size: 14px; color: #1B365D; letter-spacing: 0.06em; text-transform: uppercase; margin-bottom: 16px; font-weight: 500; }
    .body-text { font-size: 22px; line-height: 1.6; color: #2b2b2b; }
    .body-text.small { font-size: 18px; line-height: 1.55; }
    .blockquote { border-left: 3px solid #1B365D; padding-left: 24px; margin: 12px 0; color: #4a4a4a; font-style: italic; font-size: 20px; line-height: 1.5; }
    .code-block { background: #f0eee6; border: 1px solid #e0ddd3; padding: 16px 20px; border-radius: 2px; font-family: 'SF Mono', 'Fira Code', monospace; font-size: 16px; line-height: 1.7; color: #1B365D; margin: 12px 0; white-space: pre-wrap; }
    .dot-nav { position: fixed; right: 24px; top: 50%; transform: translateY(-50%); z-index: 10; display: flex; flex-direction: column; gap: 12px; }
    .dot-nav .dot { width: 10px; height: 10px; border-radius: 50%; background: rgba(255,255,255,0.25); cursor: pointer; transition: background 0.3s; border: 1px solid rgba(255,255,255,0.1); padding: 0; }
    .dot-nav .dot.active { background: #f5f4ed; }
    .slide-counter { position: fixed; bottom: 24px; right: 24px; color: rgba(255,255,255,0.4); font-size: 14px; z-index: 10; }

    /* Animations */
    @keyframes fadeSlideUp {
      from { opacity: 0; transform: translateY(24px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeScaleIn {
      from { opacity: 0; transform: scale(0.96); }
      to   { opacity: 1; transform: scale(1); }
    }
    .animate-in { animation: fadeSlideUp 0.6s ease forwards; }
    .animate-scale { animation: fadeScaleIn 0.6s ease forwards; }
    .stagger > * { opacity: 0; }
    .stagger.visible > *:nth-child(1) { animation: fadeSlideUp 0.5s ease 0.1s forwards; }
    .stagger.visible > *:nth-child(2) { animation: fadeSlideUp 0.5s ease 0.2s forwards; }
    .stagger.visible > *:nth-child(3) { animation: fadeSlideUp 0.5s ease 0.3s forwards; }
    .stagger.visible > *:nth-child(4) { animation: fadeSlideUp 0.5s ease 0.4s forwards; }
    .stagger.visible > *:nth-child(5) { animation: fadeSlideUp 0.5s ease 0.5s forwards; }
    .stagger.visible > *:nth-child(6) { animation: fadeSlideUp 0.5s ease 0.6s forwards; }

    @media (prefers-reduced-motion: reduce) {
      .animate-in, .animate-scale, .stagger.visible > * { animation: none; opacity: 1; }
    }
  </style>
</head>
<body>
  <div class="deck-viewport">
    <div class="deck-stage">
      <!-- Slides go here -->
    </div>
  </div>
  <div class="dot-nav" id="dots"></div>
  <div class="slide-counter" id="counter"></div>

  <script>
    // Slide navigation engine
    (function() {
      const stage = document.querySelector('.deck-stage');
      const slides = document.querySelectorAll('.slide');
      const dotsContainer = document.getElementById('dots');
      const counter = document.getElementById('counter');
      let current = 0;

      function scale() {
        const vw = window.innerWidth, vh = window.innerHeight;
        const s = Math.min(vw / 1920, vh / 1080);
        const ox = (vw - 1920 * s) / 2;
        const oy = (vh - 1080 * s) / 2;
        stage.style.transform = `translate(${ox}px, ${oy}px) scale(${s})`;
      }

      function goTo(i) {
        slides[current].classList.remove('active');
        current = Math.max(0, Math.min(i, slides.length - 1));
        slides[current].classList.add('active');
        slides[current].querySelectorAll('.stagger').forEach(s => s.classList.add('visible'));
        document.querySelectorAll('.dot').forEach((d, j) => d.classList.toggle('active', j === current));
        counter.textContent = `${current + 1} / ${slides.length}`;
      }

      for (let i = 0; i < slides.length; i++) {
        const dot = document.createElement('button');
        dot.className = 'dot';
        dot.onclick = () => goTo(i);
        dotsContainer.appendChild(dot);
      }

      window.addEventListener('keydown', e => {
        if (e.key === 'ArrowRight' || e.key === 'ArrowDown') goTo(current + 1);
        if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') goTo(current - 1);
      });

      let touchY = 0;
      window.addEventListener('touchstart', e => { touchY = e.touches[0].clientY; });
      window.addEventListener('touchend', e => {
        const dy = touchY - e.changedTouches[0].clientY;
        if (Math.abs(dy) > 50) goTo(dy > 0 ? current + 1 : current - 1);
      });

      window.addEventListener('resize', scale);
      scale();
      goTo(0);
    })();
  </script>
</body>
</html>
```

#### Slide Structure Rules

1. **Slide 1 — Title**: Video title, channel name, date, duration. Full parchment background, large serif title, accent line.
2. **Slide 2 — Core Thesis**: 1-2 sentence thesis statement, centered, large type.
3. **Slide 3 — Key Points**: Bulleted key takeaways in staggered animation cards.
4. **Slide 4 — Contextual Framework**: Philosophical/historical context.
5. **Slide 5+ — Detailed Breakdown**: Section-by-section, each major topic gets its own slide.
6. **Penultimate Slide — Nuanced Perspectives & Assumptions**: Two-column layout.
7. **Final Slide — Connections & Implications**: Actionable takeaways, broader picture.

---

## Output

The HTML file is saved to `~/Downloads/` and automatically opened in the browser.

File naming: `summary-[video_id].html`
