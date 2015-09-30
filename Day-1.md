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

# Essential tools: text processor, Markup, Pandoc, Text editor, Calibre
* Office like text processor
* [Markdown](https://daringfireball.net/projects/markdown/syntax) - why markdown?
* [Pandoc](http://pandoc.org/) - a markup convert
![Pandoc possible conversions](http://pandoc.org/diagram.jpg)


# Turning a manuscript into Markdown, EPUB and ICML with Pandoc 
## Styling the manuscript inside Word: introducing structural meaning to the text 
* Download one file from the Gray Zones manuscripts: http://publicationstation.wdka.hro.nl/andre/Gray_Zones/ 
* save it on a specific folder dedicated this workshop 
* open it in your text processors and style it according to [INC's style-guide](https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources/wiki/INC-styleguide)
* save it in ****.docx****


## Converting the .docx to a Markdown plain-text file
* open your computer's Terminal
* navigate to that specific folder by
typing: `cd ` (with a space at end) and dragging and dropping to the terminal the specific folder, and pressing enter.

Use Pandoc to convert a .docx to a markdown plain text file
`pandoc ...`

**Markdown will be the working document. The working format.** It will be here that the changes and corrections will occur. The .docx is what INC receive's usually from the author and needs to 

## Converting the Markdown to HTML
Use Pandoc to convert an HTML page

* simple 
* w/ CSS 

## converting the Markdown to EPUB.
`pandoc ...`
* simple 
* w/ CSS

## Use Pandoc to convert the markdown file to an ICML file.

* place in inDesing
* common errors
* work with the file untill 



# Assignment
Try go through the conversion processes we did: 
* create a docx document
* format it using styles,
* using Pandoc convert it to Markdown
* edit the Markdown file
* using Pandoc create an HTML page, EPUB or ICML for indesign
* if you work often with inDesign attempt to:
   * style your project without breaking the connection to its ICML source
   * introduce changes in the Markdown file; Convert that Markdown file to ICML (under the same filename you first place in the inDesign project); Observer if the changes you introduced in the Markdown propagate to the inDesign project. 






----
For next day:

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

