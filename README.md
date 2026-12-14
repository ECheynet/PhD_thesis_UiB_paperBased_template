# LaTeX template for an article-based PhD thesis at UiB

**Developed by Etienne Cheynet and Shokoufeh Malekmohammadi**

[Preview the complete thesis (PDF)](PhD_thesis_UiB_paperBased_template.pdf) · [Open the main LaTeX file](MAIN.tex) · [Citation information](CITATION.cff)

This template helps PhD candidates at the University of Bergen (UiB) write a synopsis (*kappe*) that connects their papers. By default, it typesets the thesis directly at **170 × 240 mm**, so you can check figure labels, tables and equations at their final printed size as you write.

This is an independent template. Check your faculty’s requirements and [Avhandlingsportalen](https://avhandling.uib.no/en/) before submitting or ordering printed copies.

## Get started

1. Download the repository using **Code → Download ZIP**.
2. In Overleaf, choose **New Project → Upload Project** and upload the ZIP. Set `MAIN.tex` as the main document and select **pdfLaTeX**. Compile once before editing.
3. In [MAIN.tex](MAIN.tex), enter your name, thesis title, optional subtitle and year. Leave `\ThesisSubtitle` empty if you have no subtitle.
4. Start with [the introduction](texFiles/1-introduction.tex). Replace the grey prompts, including the surrounding `\placeholder{...}` commands, with your own text.

For a local build, extract the ZIP and run the following command in the directory containing `MAIN.tex`. Use a recent TeX distribution with pdfLaTeX, BibTeX and Norwegian language support.

```sh
latexmk -pdf MAIN.tex
```

The local build creates `MAIN.pdf`. The [sample PDF](PhD_thesis_UiB_paperBased_template.pdf) stays separate.

## Write the synopsis

**Part I** develops the argument of the thesis. The example links three papers to one overarching research question. Adapt the number of papers and the relationship between them to your own work. **Part II** presents each paper with a title page followed by its PDF.

| Task | Where to start |
| --- | --- |
| Prepare the front matter | [English abstract](texFiles/00-abstract.tex), [Norwegian abstract](texFiles/01-abstrakt.tex), [abbreviations and symbols](texFiles/listAbbrevSymbols.tex) and [list of papers](texFiles/listPapers.tex) |
| Connect research questions to papers | [Introduction and editable TikZ diagram](texFiles/1-introduction.tex) |
| Format figures, tables, equations, units and citations | [Scientific background](texFiles/2-background.tex) and [methods](texFiles/3-methods.tex) |
| Describe an experimental setup | [Field measurements](texFiles/4-field_campaigns.tex), an optional chapter |
| Explain your contribution and discuss findings across papers | [Summary and discussion](texFiles/5-paperSummary.tex) |
| Answer the research questions and document reproducibility | [Conclusions](texFiles/6-conclusions.tex) and [appendices](texFiles/7-appendix.tex) |

The worked examples contain sample prose as well as grey prompts. Replace both. The sample papers and [bibliography](references.bib) are fictional.

## Add a paper

To add a fourth paper, save it as `papers/paper4.pdf` and copy [paper3_pdf.tex](texFiles/paper3_pdf.tex) to `texFiles/paper4_pdf.tex`. Update its title, authors, affiliations, publication status, label and PDF path. Use a unique label such as `\label{ch:paper4}`.

Add this line after the third paper in `MAIN.tex`.

```latex
\include{texFiles/paper4_pdf}
```

Update the list of papers, research questions, diagram and discussion. Refer to the paper with `\cref{ch:paper4}` so the number follows the order in the thesis.

## Page size and printing

Select the page size by editing the active `\documentclass` line at the top of [MAIN.tex](MAIN.tex). Use one of these three settings and recompile from scratch.

| Format | Page size | Document class |
| --- | --- | --- |
| UiB book (default) | 170 × 240 mm | `\documentclass[12pt,openright]{book}` |
| ISO B5 | 176 × 250 mm | `\documentclass[12pt,openright,b5paper]{book}` |
| A4 | 210 × 297 mm | `\documentclass[12pt,openright,a4paper]{book}` |

Both book formats keep the same 120 × 190 mm text area. UiB uses 25 mm margins on all sides. ISO B5 uses 28 mm at the sides and 30 mm at the top and bottom. The cover artwork stays centred at its original size on both. A4 uses 40 mm margins and automatically disables the outer covers.

Choose the size requested by your printer. If you intend to print at 170 × 240 mm, keep the default throughout writing and submission.

Choose the pages to include using the two switches in `MAIN.tex`. The colophon is the copyright and publication information on the reverse of the title page.

| Output | Front and back covers | Title page and colophon |
| --- | --- | --- |
| Complete reading copy | `\ShowCoverstrue` | `\ShowTitlePagestrue` |
| Interior with title page and colophon | `\ShowCoversfalse` | `\ShowTitlePagestrue` |
| Interior when the printer supplies all four pages | `\ShowCoversfalse` | `\ShowTitlePagesfalse` |

Chapters start on right-hand pages, so some blank pages are intentional. Before printing, confirm which pages the printer supplies, replace the ISBN placeholders and check the legibility of the included articles at actual size.

The TikZ covers follow [UiB’s cover example](https://ka.uib.no/Linker/Maler/doktorgrader/UiB_PHD_Thesis_Cover_170x240mm_2024_ENG.pdf). Install `ebgaramond` and `sourcesans` to reproduce the preview with **EB Garamond** and **Source Sans 3 Light**. Older installations can use Source Sans Pro Light. Times and Helvetica equivalents are the fallbacks. Search the compilation log for `UiB cover` to see which fonts were selected.

## Credits

Etienne Cheynet and Shokoufeh Malekmohammadi jointly developed this template. To cite it, use **Cite this repository** or [CITATION.cff](CITATION.cff).

The seal and logos belong to the University of Bergen. The [example photograph](figures/dragonSpaceship.jpg) is by ESA/A. Gerst, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:SpaceX_Dragon_16_-_3.jpg), licensed under [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) and resized for this template.
