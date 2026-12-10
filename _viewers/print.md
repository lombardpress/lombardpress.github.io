---
title: LombardPress Print
short_title: Print
order: 8
status: service
glyph: "¶"
tagline: Any SCTA text, typeset as a critical edition, on demand.
summary: A service that typesets SCTA texts as critical-edition PDFs, on demand, for other viewers to call.
card_line: On-demand PDFs of SCTA texts.
launch_url: https://print.lombardpress.org
launch_label: Visit the service
redirect_from:
  - /print/
facts:
  - { label: Address, value: "[print.lombardpress.org](https://print.lombardpress.org)" }
  - { label: Kind, value: Web service }
  - { label: Built with, value: "Python, XSLT, LaTeX" }
  - { label: Used by, value: "The PrintView component" }
features:
  - { title: On demand, text: "A viewer asks for a text and gets a typeset PDF back when it is ready." }
  - { title: Edition layout, text: "Critical text and apparatus, laid out the way a printed edition would be." }
  - { title: For other viewers, text: "Built to be called by applications rather than visited directly." }
---

## What it is for

LombardPress Print is a web service, not mainly a site for people to visit. Other applications use it to request PDF renderings of SCTA texts on demand.

The [PrintView component](https://components.lombardpress.org/?path=/docs/components-printview--docs) is an example: it sends a request to the print service, waits while the rendering is made, and then offers the PDF to the reader.
