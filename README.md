# Reviewer voice analyzer

A browser tool that codes the reviewer voice of online reviews: **communal sharing**, **systemic evaluation** or **competitive punditry**. It is based on:

> de Kerviler, Gwarlann, Catherine Demangeot, and Pierre-Yann Dolbec (2025), "Why and How Consumers Perform Online Reviewing Differently," *Journal of Consumer Research*, 51 (6), 1209–1226. https://doi.org/10.1093/jcr/ucae040

**Use it:** https://pydolbec.com/reviewer-voice-analyzer/

**What kind of reviewer are you?** https://pydolbec.com/reviewer-voice-analyzer/you/ : a self-assessment page. Paste one to three of your reviews and answer eleven questions drawn from Table 2. It shows how you see reviewing (your orientation, from the answers) beside how your reviews read (your voice, from the detector). A “My reviews” bookmark copies your own reviews from Amazon, Google Maps, Tripadvisor or another site: you click each review on the page that lists them.

## What it does
- Codes each review with a trained detector (instant, runs in your browser) that combines cue measures from the article's Table 2 with informative words and word pairs. Each label shows its probabilities and the strongest evidence.
- Optional deep read with Claude, using your own Anthropic API key. The key stays in your browser and is sent only to api.anthropic.com.
- Shows the mix of voices and what each voice says about the product.
- Builds an action plan for marketers from the article's managerial implications: which reviews to answer first and how to answer each voice, a fix list and campaign material from the reviews, and how to draw more of a missing voice.
- Drafts a reply to any review in the register that suits its voice (with Claude).
- Imports pasted text, CSV or Excel files, and reviews collected from Amazon with the built-in bookmark. Exports results as CSV.

## What is coded
The reviewer voice of a single review: its genre, function, form, focus and linguistic cues. In the article, a reviewing orientation is a cultural model held by a reviewer; one review shows its voice, not the orientation behind it.

## Validation
- Sample: 1,500 English Amazon reviews from 2020 to 2023 (Amazon Reviews 2023, McAuley Lab, UCSD), six product categories, 50 per category and star rating.
- Coders: Claude Sonnet (two independent passes) and GPT-6 (independent agents), blind to ratings and categories, using a written codebook based on Table 2.
- Agreement: Sonnet with itself, kappa 0.77; Sonnet with GPT-6, kappa 0.66. A boundary rule for first-person reviews that judge product attributes raised agreement on the disputed reviews from 25% to 64% and kept it at 87% on controls.
- Detector: trained on 1,332 reviews where the coders agree; kappa 0.57 in cross-validation and 0.59 on product categories left out of training (earlier hand-weighted scorer: 0.45). Probabilities are calibrated.

These figures measure agreement with LLM coders, not with expert human coding.

## Privacy
Everything runs in your browser. The site stores nothing and receives nothing.

## Files
- `index.html`: the tool.
- `detector-v1.json`: the trained detector's weights.
- `you/index.html`: the self-assessment page (v2; snapshots `you/index-v1.html` and `you/index-v2.html`). It reuses the detector code and weights.
