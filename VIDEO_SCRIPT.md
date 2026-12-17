# 3.19 video scripts — final mixed-synthetic version (prepared 17 Dec 2026, nothing submitted)

Official Day 3 format (Thu 17 Dec 2026): ~2-minute video (primary
script below), 1–2 page summary (Google Docs preferred;
SUMMARY_2PAGE.docx is ready to upload), code via GitHub link or shared
drive. Final submissions due 17 Dec 11:59 PM EST = 18 Dec 04:59 GMT.
Submission procedure to be updated by organisers; they are available on
Slack/Zoom 9 AM–5 PM EST = 14:00–22:00 GMT on 17 Dec. AI-disclosure
rule still to confirm.
Full recording pack (slides, timings, cues, checklist, Q&A) is prepared
separately; numbers below match ONE_PAGE_OVERVIEW.md exactly.

## 90-second script (simple words)
1. (0–12s) [Title + SE/BSE image] "Challenge 3.19: estimate how much of
   this microscope image is carbide — and know when you can stop taking
   more images."
2. (12–32s) [Progression chart, first two bars] "The starter method
   errors by 15.7 points. The problem wasn't image quality — the material
   has more than two phases, so a two-way threshold is the wrong tool. A
   three-class split on the cheap view halves the error to 7.5."
3. (32–62s) [Full progression chart + synthetic panels] "Then AI, always
   tested on a specimen it had never seen, using only the two cheap
   views: U-Net 6.2, fine-tuned microscopy Segment Anything 5.4, a
   hybrid of the two 5.11, synthetic pretraining 5.07 — and our final
   run, mixing synthetic and real training with four seeds, reached
   4.58 points. One specimen, AsCast, is still hard at 9.6 points, and
   we show that honestly."
4. (62–84s) [Stopping slide] "Knowing when to stop is still hard. The
   models can rank which answers are risky, but a stopping rule
   calibrated on other specimens doesn't transfer: our best rule accepts
   10 of 12 regions, but 40% of those stops are wrong. Our safe rule
   accepts only 1 of 12 — but it's correct. Ranking risk is not
   calibrated trust."
5. (84–90s) [Repo link] "Fix the estimator first; calibration across
   specimens is the next problem. Code and results are in the repo."

## 2-minute script
1. (0–15s) [Title + SE/BSE] Question as above, plus: "12 regions, three
   specimens, every test specimen unseen during training. Two cheap
   low-dwell views; buying all four views costs 26 times more and still
   errors 13 points."
2. (15–40s) [Classical] Binary threshold failure, three phases,
   3-class Otsu 15.67 → 7.54, no fitted parameters.
3. (40–80s) [Progression + synthetic panels] U-Net 6.18, µSAM 5.40 (no
   prompts), hybrid fusion 5.11, synthetic pretraining 5.07, final
   mixed synthetic+real, harder synthetic distribution, 4 seeds,
   rotation augmentation: 4.58 pp, 7 of 12 within 5 points.
4. (80–100s) [Per-specimen chart] "Per specimen: 9.57, 2.22 and 1.96.
   AsCast improved but remains the weakness — specimen shift, not
   average accuracy, is the bottleneck. Negative results are in the
   repo: simple averaging and bias correction both failed."
5. (100–115s) [Stopping] Ranking vs calibration, 10/12 at 40% wrong
   stops vs safe 1/12 correct.
6. (115–120s) [Repo] Close as above; disclose AI assistance and µSAM
   use per hackathon rule once confirmed.
