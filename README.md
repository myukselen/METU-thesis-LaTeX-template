METU-thesis-LaTeX-template
==========================

Thesis template files to get started. This template is especially suited for MS and PhD students of Middle East Technical University (METU) as Graduate School of Applied Science publishes and promotes usage of LaTeX.

Original template is provided under https://fbe.metu.edu.tr/en/thesis-writing-process . It is updated as of December 25th, 2026.

Sample folder contains an example that is ready to compile. You can find sample pdf output also. If everything is fine and you decided on using this template, you can start fresh with copying everything inside template folder.


Features
--------

- Turkish, English language support: It is easy to produce English and Turkish documents with a single option change. Suitable to keep original and custom translation in one place.
- Predefined department abbreviations
- Vita for PhD now removes Personally Identifiable Information to be aligned with KVKK guidance.


How to use
----------

The template have lots of inline documentation.


Changes
-------

- Format fixes following an FBE draft format check (headings, appendices); all in `metu.cls`:
  - All headings (CHAPTER n, REFERENCES, APPENDICES, CURRICULUM VITAE, the lists, ABSTRACT, ÖZ, ...) now start at the same
    height, 3.5 cm from the top of the page, set by one constant (`\@headtopskip`). Previously each heading carried its own
    hand-tuned `\vskip`, and headings without one (CURRICULUM VITAE, user-written lists) sat up to 8 pt too low.
  - Appendices follow the FBE example: after `\appendix`, the first appendix page is headed APPENDICES, each appendix is
    titled `A. TITLE` (also in the table of contents). Further appendices are further `\chapter` commands.
  - `\raggedbottom`: pages are no longer stretched to full height, which used to leave large gaps after subsection headings.
  - The Öz and Abstract table-of-contents entries are written after the heading (as in the FBE v5 template), so their PDF links
    point to the right page.
  - `thesis.tex` now documents how to write appendices.



Credits
-------
- Utku Erdoğdu
- Güneş Erkan
- @pdb5627
