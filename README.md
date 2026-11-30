# Confidence-language checker

A small browser tool that reads a project or programme status update and shows how it talks about certainty.

**Live demo:** https://github.com/ananyarajawat2801-dot/confidence-language-checker

## What it does

- Marks confident, controlled-sounding wording ("on track", "fully mitigated", "robust") in amber
- Marks wording that admits uncertainty ("depends on", "may", "not yet") in teal
- Flags confident sentences that have no number, date or named dependency beside them
- Shows four counts: confident claims, unsupported claims, uncertainty statements, and claims per 100 words

## Where the idea comes from

My MSc dissertation (University of Southampton) examined how experienced decision-makers frame uncertainty in FTSE 350 disclosures. It found controlled-sounding language was more common in scripted remarks than in unscripted Q&A. This tool applies the same question, in a much simpler form, to project updates.

## What it does not do

- It does not tell you whether a programme is actually on track. A flagged sentence can be true, and an unflagged one can be wrong.
- It does not infer intent.
- It is a keyword and pattern match on a short phrase list, not the instrument from my dissertation.

## Privacy

Everything runs in your browser. Nothing you paste is stored or sent anywhere. The two samples are invented for illustration.

## Running it locally

Download `index.html` and open it in a browser. There is nothing to install.

## Limitations and next steps

The phrase lists are short and English-only, and the "support" test is crude. A better version would use a validated lexicon and sentence-level co-occurrence rather than single phrases.

Built by Ananya Rajawat.
