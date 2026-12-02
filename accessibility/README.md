
Accessible PDF files using LaTeX
===========================
* The [MathFest '26 poster](https://teepeemm.github.io/accessibility/poster/poster.pdf), [its TeX source](https://teepeemm.github.io/accessibility/poster/poster.tex), and its [reading by NVDA in Foxit](https://teepeemm.github.io/accessibility/poster/poster.mp3) (and [the graphic](https://teepeemm.github.io/accessibility/poster/MathStats-CMYK_primary.jpg))
* Make sure you have the latest TeX version, and have [updated your packages](https://tex.stackexchange.com/q/55437/107497)
* As the first commands, use
``` latex
\DocumentMetadata{
    lang=en,
    tagging=on,
    pdfstandard=ua-2,
  %  check-tagging-status,
    tagging-setup={
  %    math/alt/use,  % <=> Formulas must have description/alt text
      math/setup=mathml-SE
    }
}
\documentclass{...}
\usepackage{unicode-math}
```
* Compile with LuaLaTeX
* To see if your TeX is up to date, compile
``` latex
\documentclass{article}
\begin{document}
\IfFormatAtLeastF{
 \the\numexpr\number\year-1\relax-\number\month-\number\day
}{not }up to date
\end{document}
```
* Any `\includegraphics`, `\tikz`, or `{tikzpicture}` or `{picture}` environments need `alt={...}` in the options (if the image is truly decorative, you can use the option `artifact` instead of `alt`; a different option is `actualtext={...}` if your image is really text in disguise).
[Other alt text guidelines](altText.html).
See `texdoc latex-lab-graphic` for more.
* Before tabular (or similar), use `\tagpdfsetup{table/header-rows={...},table/header-columns={...}}`.
Use `\tagpdfsetup{table/multirow={...}}` within such cells.
See `texdoc latex-lab-table` for more.
* The `check-tagging-status` key will report [general class and package status](https://latex3.github.io/tagging-project/tagging-status/).
* [For more information](https://latex3.github.io/tagging-project/documentation/usage-instructions.html).
* If you must, you can [make the title act as a header](https://tex.stackexchange.com/a/758805/107497), but using `\section*` is better.
* [Further guidelines for presentations](ltx-talk.html) (and [a UND template](ltx-talk-und/))


Package/class substitutions:
-----------
* `enumitem` and `enumerate` -> `enumext` or `texdoc blocks-doc` for many new options
* `titlesec` -> `\@startsection` (see `texdoc source2e`) or `texdoc latex-lab-sec-template` for many new options
* `beamer` -> `ltx-talk`

<!-- see also
 texdoc latex-lab-toc
 texdoc latex-lab-title
 texdoc documentmetadata-support-code
  -->

PDF Validators:
-----------
* [veraPDF](https://verapdf.org/software/) is used by the LaTeX team, has a command line interface, but reports the PDF address of any errors it finds
* [PDFix](https://pdfix.net/) uses the same algorithm as veraPDF, will show you where any errors are, but has no command line interface
* There are not many [other PDF validators](https://pdfa.org/accessible-math-in-pdf-finally/) that can handle math.
* [PDF validation false negatives](https://github.com/latex3/tagging-project/discussions/categories/issues-with-accessibility-checkers-and-other-at-software)
* FYI, [Ally's accessibility checklist](https://help.anthology.com/ally-lms/en/administrators/ally-accessibility-checklist.html).
<!-- Ally: Blackboard, Canvas, Brightspace, Moodle -->
<!-- UDOIT: Canvas checks for existence of tags and title -->
Note that Ally appears many times in the false negatives list, and also will readily award false positives.
It's judgement probably shouldn't be trusted, but if it's judging you, you have to jump through a hoop and uncomment the `math/alt/use` line.
* Similarly, Adobe and PAC appear in the false negatives list but are not &ldquo;other PDF validators that can handle math&rdquo; because they validate against PDF version 1.7 not 2.0.
If you must create an accessibility report showing that your document is compliant, use veraPDF.
If you must use Adobe or PAC, then try
``` latex
\DocumentMetadata{
    lang=en,
    tagging=on,
    pdfstandard=ua-1
}
\documentclass{...}
\usepackage{unicode-math}
```
but your document will be less accessible. 

PDF Screen readers:
-----------
* [NVDA](https://www.nvaccess.org/download/) or JAWS (both Windows only); Orca on Linux
* Adobe, [Foxit](https://www.foxit.com/pdf-reader/), or Firefox
* [There are no others at this time](https://tex.stackexchange.com/a/755945/107497)

Other links:
-----------
* An [article](https://tug.org/TUGboat/tb47-2/tb146prescott-book-accessibility.pdf) in [TUGboat](https://tug.org/TUGboat/) about my experience tagging the [Calculus](https://arts-sciences.und.edu/academics/math/calc-1-texts.html) textbook
and [a shorter version](https://pdfa.org/easily-making-an-accessible-pdf-textbook/) for [the PDF Association](https://pdfa.org/).
* An ltx-talk [template](ltx-talk-und) for UND themed presentations
* [Test PDF files](https://texlive.net/tests/MathML/)
* [Tagging increases various system requirements](https://tex.stackexchange.com/a/751610/107497), so you may need [to increase](https://tex.stackexchange.com/a/741777/107497) [some limits](https://tex.stackexchange.com/a/518522/107497)

<!-- 

* https://accessibility.umn.edu/gaad/virtual-swag
* https://iu.instructure.com/courses/2325746/pages/creating-fully-tagged-pdf-slash-ua-2-accessible-documents-with-latex?module_item_id=35514589
* https://pdfa.org/resource/best-practice-guide-math-in-pdf/
* https://www.linkedin.com/feed/update/urn:li:activity:7444461479694639104

-->
