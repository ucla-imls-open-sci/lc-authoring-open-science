---
title: "Open Authoring Tools"
teaching: 30
exercises: 25
---

::: questions
- What open authoring tools are available for writing scholarly articles?
- What are Markdown, LaTeX, and R Markdown used for in manuscript authoring?
- How can open documents be converted to publisher-required formats like DOCX or PDF?
:::

::: objectives
- Describe collaborative, open authoring tools that can be used to write scholarly articles.
- Locate templates in Markdown and LaTeX that can be used to write a scholarly article.
- Identify tools that can convert open document formats into the DOCX or PDF files that publishers require.
:::

In the previous episode you saw how an article moves through the scholarly publishing process and why you need to check a publisher's requirements. This episode moves from that process to the tools you use to write the manuscript in the first place. It shows how those tools fit with open science values, and how to still meet a publisher's requirements.

There are many collaborative authoring tools available today. A publisher may request a manuscript in DOC, DOCX, or PDF format. The software you use to write a manuscript, the format you submit, and the access readers have to the published article are separate choices. So how do we work within the confines of the scholarly publishing landscape while still adhering to our open science values? By considering how we author manuscripts, of course! You can browse alternatives at <https://alternativeto.net/>.

::::: callout

## What does "open source" mean?

Open source software is software whose source code anyone can read, use, change, and share under a license that permits it. The Open Source Initiative's [Open Source Definition](https://opensource.org/osd) lists the criteria, and begins: "Open source doesn't just mean access to the source code."

Open source is not the same as open access. Open source describes software. Open access describes research articles and other outputs that are free to read, and often free to reuse. A tool can also be free of charge without being open source. Google Docs is an example.

:::::

## Alternative authoring tools

### WYSIWYG

If you prefer a *What-You-See-Is-What-You-Get* (WYSIWYG) editor, here are some common options:

- **Google Docs**: free but not open source.
- **LibreOffice**: free and open source — [feature comparison with Microsoft Office](https://wiki.documentfoundation.org/Feature_Comparison:_LibreOffice_-_Microsoft_Office)
- **Apache OpenOffice**: free and open source, though not regularly updated.

Most journals have manuscript templates in DOCX format, which can be opened using these programs.

When choosing an editor, check how it supports collaboration, version history, and the file formats you need. Another approach is *what-you-see-is-what-you-mean* (WYSIWYM) authoring, which focuses on the document's structure rather than its visual appearance. We will look at Markdown, R Markdown, and LaTeX as examples.

## WYSIWYM authoring approaches

The following authoring approaches use plain text to describe a document's structure:

### Markdown

Markdown is a plain-text format that uses syntax for elements such as headings, links, and lists. You write it in a text editor.

You can use any text editor to create a Markdown file, change the extension from .txt to .md. 
You can also try an online editor such as [hackmd.io](https://hackmd.io).

However, there is a new syntax you have to learn to do things like creating headings, 
links, bold, italic, lists, etc. It’s easier to learn those things using a tutorial or an online web editor.

Let’s try the 10 minute CommonMark tutorial together:

::::: challenge 

## Getting Started with Markdown 

1. Open the CommonMark tutorial: https://commonmark.org/help/tutorial/

2. Complete as many of the exercises as you can in 10 minutes. Try to explore:

* Headings
* Lists
* Links
* Code blocks

::::: 

Now you can create a Markdown file, but how do you get it to the publisher?
Check which submission formats your chosen publisher accepts. While out of scope of this lesson, 
there are many tutorials and open source software for converting Markdown into other formats 
that publishers may accept:

- [PoisotLab manuscript template](https://github.com/PoisotLab/manuscript-template)
- [Markdown for Manuscripts](https://github.com/djhocking/Markdown-for-Manuscripts)
- [Sustainable authorship with Pandoc](https://programminghistorian.org/en/lessons/sustainable-authorship-in-plain-text-using-pandoc-and-markdown)
- [The Carpentries Markdown lesson](https://swcarpentry.github.io/modern-scientific-authoring/02-markdown/)

### R Markdown

R Markdown is Markdown that integrates with R to create the formats required by a publisher. If you’re already using R in your work, this integration would be the best for 
keeping your project files together. Tutorials on using R Markdown are available through Data Carpentry: 

- [R Markdown in Data Carpentry](https://datacarpentry.org/r-socialsci/instructor/06-rmarkdown.html)

And researchers have a tutorial on how to produce a manuscript for submission to Journal of Mass Spectrometry & Advances in the Clinical Lab (JMSACL)

- [Reproducible submission to JMSACL](https://github.com/drdanholmes/jmsacl_reproducible_research)

### LaTeX

What’s different? Instructions to the ‘compiler’ on what each section should be, the .tex file is not the product, 
the PDF that is produced is.
[Lesson 2 of Learn LaTeX](https://www.learnlatex.org/en/lesson-02) explains how LaTeX works by 
combining multiple tools, rather than functioning as a single application. Unlike many computer programs, LaTeX is not a single application containing ‘everything’ in one. 
Instead, there are separate programs that work together. We can divide those up into two things 
you actually need:

- A TeX system
- A text editor (often a LaTeX-specific one)

::::::: challenge 

## Getting Started with LaTeX

Let’s do this structure exercise together: https://www.learnlatex.org/en/lesson-04 

:::

Other tutorials:

- [LaTeX: Document Structure Exercise](https://www.learnlatex.org/en/lesson-04)
- [LaTeX Novice Typesetting (Carpentries Incubator)](https://carpentries-incubator.github.io/latex-novice-typesetting/)
- [LaTeX Course (Parts 1 & 2)](https://jdlm.info/latex-course/en/)

## How to meet submission requirements

If a publisher asks for DOCX or PDF files, how can you use
open-source or alternative authoring tools to prepare your submission?

There are options:

1. Most WYSIWYG editors allow export to DOCX or PDF.
   - **Caveat**: These may not be digitally accessible or semantically rich.

2. Depending on the language you use to author your document, you may be able to use 
open source programs like Pandoc to transform your file into one of the required file formats.

3. Some publishers may accept LaTeX or Markdown source files.
   a. Many publishers will ask for your LaTeX files for final formatting if your article is accepted, but they will have their own requirements for the structure  
   b. Publishers are starting to use their own online collaborative authoring platforms that use Markdown and LaTeX   
      1. Authorea [https://authorservices.wiley.com/author-resources/Journal-Authors/Prepare/authorea.html](https://authorservices.wiley.com/author-resources/Journal-Authors/Prepare/authorea.html)  
      2. [https://www.knowledgefutures.org/pubpub/](https://www.knowledgefutures.org/pubpub/)   
      3. Overleaf (see the note below)   
   c. Check the submission formats accepted by journals such as those listed below:  
      1. [https://www.theoj.org/](https://www.theoj.org/)  
      2. https://programminghistorian.org/en/author-guidelines

::::::: challenge

## Choose a Route

A team of three is writing a paper. One member writes in R, one wants plain text with version history, and one prefers a word processor. The journal asks for a DOCX file.

1. Choose one authoring approach from this episode for the team, and say why it fits.
2. Describe how the team would get from their draft to the DOCX file the journal asks for.
3. Pick one Markdown manuscript template from the links in this episode. Say what the template gives the team.
4. Name one thing the team should check with the journal before they start writing.

::::: solution

Answers will vary. Two reasonable routes:

- **R Markdown.** The team already uses R, the files are plain text, and version history works. They knit the document to DOCX, or convert it with Pandoc.
- **Markdown with Pandoc.** The files are plain text, anyone can edit them, and Pandoc converts them to DOCX or PDF.

Any of the Markdown templates in the links above is an acceptable pick. Look for an answer that says what the template provides, such as a ready-made structure or a conversion setup.

The team should check which submission formats the journal accepts, and whether it offers a template. If the journal accepts LaTeX or Markdown source files, the conversion step may not be needed.

:::::

:::::::

::::: callout

## A note on Overleaf

Overleaf is an online, collaborative LaTeX editor. Its status is easy to misread. The software behind it is released under an open source license (AGPLv3) and its code is [public on GitHub](https://github.com/overleaf/overleaf). The hosted service at overleaf.com is a commercial product that runs a proprietary version of that software. Using Overleaf means using a hosted service, which is a different thing from using open source software. Check which one you are using, and which one your institution supports.

:::::

Writing tools help a team prepare a manuscript. After the break, we will consider how to describe each person's contribution and disclose relevant interests.

::: instructor

Break point: pause for 10 minutes here, before the next episode.

:::

::::: callout

## Take a 10-minute break

Stand up, stretch, and refresh before the next episode.

:::::

::: keypoints
- Authoring tools differ in how they support collaboration, document structure, and submission formats. Check these features against your needs.
- Manuscript templates and tutorials exist for Markdown and LaTeX.
- Tools such as Pandoc, and the export options in editors, can help prepare the DOCX or PDF files a publisher requests.
- Some journals and publishers accept Markdown or LaTeX directly, or provide their own online authoring platforms.
:::
