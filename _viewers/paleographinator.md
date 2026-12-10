---
title: Paleographinator
order: 7
status: experiment
glyph: "q̄"
screenshot: /assets/img/viewers/paleographinator.jpg
thumbnail: /assets/img/viewers/paleographinator-thumb.jpg
screenshot_alt: The Paleographinator showing opus and omnipotens in Reims, Bibliothèque municipale, ms. 506 (1412), each line image softly marked where the word falls, with its transcription spread beneath it
tagline: How scribes wrote a word, codex by codex, century by century.
summary: Search a Latin word and see it in the hand of every manuscript and early printed book that has it, in date order.
card_line: Latin abbreviations across manuscripts.
launch_url: https://lombardpress.org/paleographinator
launch_label: Open Paleographinator
source_url: https://github.com/lombardpress/paleographinator
facts:
  - { label: Address, value: "[lombardpress.org/paleographinator](https://lombardpress.org/paleographinator)" }
  - { label: Reads, value: "The SCTA lines API: each transcribed line with its place on the page image" }
  - { label: Built with, value: "React, TypeScript and LombardPress Components" }
---

## What it is for

The Paleographinator is a small Cappelli or Derolez for the SCTA's codices. Search for a Latin word and see how it
was written in each manuscript and early printed book that has it: a row of five lines per codex, the line image
above its transcription, with the word softly marked where it falls on the line. Codices are ordered by date, a
section per century, and can be filtered by date, region and whether they are manuscripts or printed books.

Several words at once are searched as alternatives, which helps with an ambiguous abbreviation: *opus omnipotens*
shows both words side by side. Any line opens its full page.

It is also the worked example of how LombardPress viewers are built: the data comes from the SCTA, the line
display and search from LombardPress Components, and only the layout is the app's own. The dates and places of
many manuscripts are still being filled in, so for now undated codices are gathered at the end.
