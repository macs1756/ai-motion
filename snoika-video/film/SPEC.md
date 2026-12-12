# SPEC: Snoika, "Питання до ШІ" (storyline A), English version

GOAL:    the viewer understands what Snoika does, sees proof from real clients, and taps for a free AI visibility audit.
OUTPUT:  HyperFrames, 1080×1920 (9:16), 30 fps, 39 s = 1170 frames.
TIME:    no music bed yet (waiting on HeyGen sign-in). No voiceover; on-screen text carries the words.

LOOK:
- ground dark #0E0B24 (site hero), ground light #FCFCFC (site sections). Flat colour, no gradients, no grain.
- ink on dark #F2F1F8, ink on light #1A1528, grey #6D6A81, grey on dark #B9B5CC.
- accent on dark #A78BFA (one word per scene). accent on light #7047EB (one line or one number per scene).
- display: Poppins 700 (hook 72 px, verbs 120 px, stat 180 px); quotes Poppins 600 54 px.
- body: Inter 400/600, 28–34 px. Reading floor 28 px.
- card: white, border #E5E3ED 2 px, radius 16 px, shadow rgba(26,21,40,0.06) 0 1px 3px. Marked "example, for illustration".

OBJECTS:
- Logo: assets/logo.svg (copied from snoika.com), shown once, at the end.
- Testimonial text is paraphrased from the team's notes. It must be approved as verbatim quotes before publishing with quotation marks.

MOTION:
- Text reveal: clip-path wipe left to right, 0.35–0.5 s, power3.out. Stagger 0.15–0.3 s between lines.
- Verb exit: wipe right to left, 0.3 s, power2.in.
- Card (scene 2): x 80 → 0 over 0.6 s (hero move). Rows wipe with 0.15 s stagger.
- Scene cuts are hard cuts (background colour changes). No fades, no slide-up, no floating elements.

SHOTS (seconds; frames = s × 30):
1. 0.0–3.2 dark. Hook: "When ChatGPT / gets asked about / your niche, / who does it name?" (last line accent). Line 1 is visible at frame 0.
2. 3.2–7.8 light. "Your brand in AI answers". Card: ChatGPT answer, Competitor A/B/C, Your brand: not mentioned.
3. 7.8–11.4 dark. "Snoika" (accent) / "measures, plans and publishes."
4. 11.4–16.8 light. "One platform." then Audit → Plan → Publishing → Tracking, one word each.
5. 16.8–22.4 dark. Proof: 1StopVAT in ChatGPT, 16 weeks: 2.7% → 28.3%, "share of buyer prompts naming the brand". Then 3DPrinterOS: 3–4, "leads a day from AI search".
6. 22.4–35.2 testimonials, 3.2 s each, alternating light/dark:
   - Toomas Pihl, CEO, Agrello: professional, passionate, close communication.
   - Thomas Andersson, Founder & CEO, Invest Viable: articles ready to publish right away.
   - Aleksandar Delic, Global Indirect Tax Lead, 1stopVAT: accurate, valid articles, visible progress in reports.
   - Irina Baghdyan, Director of Business Development, ABS Technologies: satisfied with the service, already recommending Snoika.
7. 35.2–39.0 light. "See how AI talks about your brand." Logo at 35.9. "Free AI visibility audit" button and snoika.com at 36.6.

BANNED:
- dark void with small floating elements; glow; purple gradients; glass cards;
- three cards in a row, KPI grids, title over a dimmed screenshot;
- logo docked in a corner; all-centred text; every element fading in together;
- text that moves after it lands; pill buttons; HUD or corner decoration.

LAYOUT (Instagram UI):
- Key text in the safe area x 120–888, y 288–1248. Below y 840 the right edge is 780.
- Bottom 280 px (y 1640–1920) is left for the platform's captions and buttons.

QA (checked with snapshot):
- 0.5 s hook readable; 5 s card with "not mentioned"; 9.5 s three lines; 13.5 s verb; 19 s 28.3%; 23 s first testimonial; 26 s second; 30 s third; 33 s fourth; 36 s logo and button; 38.5 s end frame.
- check: 0 errors, 0 layout warnings. Only remaining warning: film_silent (music bed pending).
