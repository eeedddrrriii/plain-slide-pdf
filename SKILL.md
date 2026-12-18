---
name: "plain-slide-pdf"
description: "Use when the user wants presentation slides as a plain PDF: white background, black text, Arial, centered titles, no footer. For class or group presentations."
---

# Plain slide PDF

Build a slide deck as a PDF (16:9, 960x540 pt) in a plain, print-friendly style. Use this when the user asks for "slides", "ppt" or a presentation as a PDF, especially for class or group work. If they ask for an editable deck, make a .pptx instead and say the PDF can't be edited.

## Look
- White page, black text only. No colors, no icons, no decorative shapes.
- Font: Arial. If real Arial isn't installed, embed Liberation Sans (/usr/share/fonts/truetype/liberation/LiberationSans-*.ttf), register it under the names Arial, Arial-Bold, Arial-Italic, Arial-BoldItalic, and register the font family so <b> works. Tell the user it is the Arial-equivalent.
- All slide titles and subtitles centered (32 pt bold). Slide 1 title much larger (about 58 pt), centered, on one line.
- Body text left-aligned, 25 pt bullets with real bullet markers. Keep each slide to a few short lines; aim for text that can be read aloud.
- Tables: thin black grid, header row centered and bold with a heavier line under it, body cells left-aligned, 16-19 pt.
- No footer, no bottom line, no page numbers, unless the user asks.
- Write a space on both sides of colons in slide text ("KPI 1 : Inventory accuracy", "Group 3") when the user asks for that style; keep it consistent on every slide.

## Slide 1 (title slide) format
Centered: big title, then "Group N" (if it is group work), then a numbered list, one person per line, format `1. Name : StudentID`. Do not add course or session lines unless asked.

## Content
- Take content from the user's source (attached file, photos, worksheet). Do not invent numbers; if a baseline or figure isn't in the source, say so on the slide.
- Short sentences, plain words, no filler. Cite the source in small text on the last slide.
- Ask only for missing hard facts (names, IDs, group number) and put them in the prompt-provided places; leave nothing blank if the user gave it.

## Build recipe (reportlab)
- BaseDocTemplate with pagesize (960, 540), one PageTemplate whose onPage callback fills the page white. Frame about 50 pt margins.
- One slide per PageBreak. Use Paragraph, Table (colWidths summing to about 860) and Spacer.
- Build with Python, not by hand-writing PDF.

## Check before sending
1. Render pages to PNG (pdftoppm -r 40) and view a contact sheet; confirm nothing overflows or spills onto an extra page.
2. Confirm the page count matches the planned slides.
3. Send the PDF with the file tool, then state in one or two lines what is on the slides and any assumption made (e.g. which topic the slides cover, fonts used).