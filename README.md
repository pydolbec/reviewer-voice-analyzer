# Reviewer voice analyzer

A browser tool that codes online reviews by reviewing orientation: **communal sharing**, **systemic evaluation** or **competitive punditry**. It is based on:

> de Kerviler, Gwarlann, Catherine Demangeot, and Pierre-Yann Dolbec (2025), "Why and How Consumers Perform Online Reviewing Differently," *Journal of Consumer Research*, 51 (6), 1209–1226. https://doi.org/10.1093/jcr/ucae040

**Use it:** https://pydolbec.com/reviewer-voice-analyzer/

## What it does
- Codes each review from linguistic cues (instant, runs in your browser).
- Optional deep read with Claude, using your own Anthropic API key. The key stays in your browser and is sent only to api.anthropic.com.
- Shows the mix of voices and what each voice says about the product.
- Builds an action plan for marketers from the article's managerial implications: which reviews to answer first and how to answer each voice, a fix list and campaign material from the reviews, and how to draw more of a missing voice.
- Drafts a reply to any review in the register that suits its voice (with Claude).
- Imports pasted text, CSV or Excel files, and reviews collected from Amazon with the built-in bookmark. Exports results as CSV.

## Privacy
Everything runs in your browser. The site stores nothing and receives nothing.

## Caveats
The cue scorer is a heuristic based on the surface wording of English reviews; it has not been validated against the authors' coding. Treat all output as a first pass for a human coder.
