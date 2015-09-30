# Introduction to Hybrid Publishing: at INC and WdKA
## Hybrid Publishing
![Hybrid Publishing](http://pzwiki.wdka.nl/mw-mediadesign/images/7/7e/Hybrid-workflow.png)
* Two or more outputs
* One workflow, that branches out
* Connection between source and outputs

## Hybrid Publishing at INC 
* focused on **Markup** as the "working" format
* distribute work files among the different people involved in a publication - editor, designer, developer - with **Git**
* **avoiding redundancy**: the same task should not be repeated, by more than 1 person.
* outputs: **print** and **ePub**

![A hybrid workflow](http://pzwiki.wdka.nl/mw-mediadesign/images/6/67/Idealworkflow.png)

![Miriam's proofreading notes](http://pzwiki.wdka.nl/mw-mediadesign/images/6/60/Corrections_INC-1WEB.jpg)


## Hybrid Publishing at WdKA
* focused on wikis as "working" format and platform
* outputs: **print** and **websites**
This approach is less fragmented, as it focus on the platform,
but the publishing processes are less visible and harder to interact with. Also requires a lot of planing and conventions that everyone follows.

* Beyond social:
   * wiki: http://beyond-social.org/wiki 
   * website: http://beyond-social.org/ 

* MMDC Graduation website
   * wiki pages (graduation works from 2015): http://pzwiki.wdka.nl/mediadesign/Category:2015
   * website: http://pzimediadesign.nl/

# Essential tools: Markup, Pandoc, Text editor, Calibre
* [Markup](https://daringfireball.net/projects/markdown/syntax) - why markup?
* [Pandoc](http://pandoc.org/) - way to convert .docx to markdown

# Turning a manuscript into Markdown, EPUB and ICML with Pandoc 


* Pandoc - convert markdown to EPUB and ICML

# Hybrid Publishing Resources (makefile) 
* HPR - a easier and more integrated way to perform all the previous steps
   * makefile - functions a recipe book that can be called to produce different outputs: ICML, EPUB, etc (more recipes can be added to it) 

# Assignment
Divide yourself according to the roles:
* **Editor** is responsible for: 
    * creating a correctly styled manuscript, by using styles and following [INC's style-guide](https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources/wiki/INC-styleguide) ; As well as converting the .docx manuscript to markdown
    * ensure the markdown files follow the [INC's essay template](https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources/wiki/INC-template-essay)
    * at a later stage proof-read the print or epub versions and make necessary corrections in Markdown file 
  
* **Designers**:
    * "digital" designer responsible for the EPUB and/or website
    * "print" designer responsible for the print pdf

* **Developer** responsible for:
    * creating new "recipes" or improving the current ones
    * improving the EPUBs
    * creating new output forms, e.g. EPUB Trailer.

