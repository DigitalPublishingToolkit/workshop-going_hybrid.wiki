# 3 Roles:
* Editor
* Designer
* Developer

# Git
Essential commands:
* `pull`
* `add`
* `checkout --`
* `commit`
* `push`

Essential concepts:
* remote (repository): 
     * github is the place where remotes as stored
     * you only send files to remote when you `push` them.
* local repository: your local git on your computer

# Hybrid Publishing Resources (makefile) 
https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources

HPR - a easier and more integrated way to perform all the necessary Pandoc conversions in more automated, simpler way.

At the core of HPR is a `makefile` that functions a recipe book that can be called to produce different outputs: ICML, EPUB, etc (more recipes can be added to it) 

`From Manuscript to EPUB` - a set of **instructions on how to go from a manuscript to an EPUB** can be found in https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources/wiki/From-Manuscript-to-EPUB

# Work-session
Using:
* Gray Zones reader - [download original files](http://publicationstation.wdka.hro.nl/andre/Gray_Zones/Gray_Zones.zip)
* 3 work groups: editors, designers, developers
* [Hybrid publishing resources](https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources)
* Git and [Github](https://github.com/DigitalPublishingToolkit)

**Work towards creating at least 2 outputs from this publication: an epub and a pdf.**

## Steps:
### Developers: Prepare the work environment
* clone [Hybrid publishing resources](https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources)
* remove the `.git` folder - by doing that this **will stop being a git repository**
* `make folder` - create folder structure of publication development project
* include the manuscript files onto this project's `docx/` folder

* ensure that **manuscript files** are: 
* **store in docx format** 
* **are numbered**, starting from 01, 02, ... according to their order
* **have no spaces, commas, or dots, except for the file extension**
* **include only ASCII characters**, no Á,À,õ, etc..
     
* create a new git repository on this folder 
* add to git all files and folders
* create a new github repository for the project
* push your local git repository to github remote repository

### All: Clone project
* clone the project (git repository)  to you local computer

### Editors: Prepare docx and create Markdown files
* Correctly mark the docx manuscript files.

### Designers: Work on Epub style/identity 

Create necessary visual material: cover, back-cover, etc

Goal: epub

### Editors: Metadata
on both each essay and epub


### Designers: Work on PDF style/identity  

Goal: PDF

### Developers: Research, Development, Troubleshooting
Research and develop new possible public outputs for the project (e.g. website) or improvements to current outputs.

Troubleshoot issue from other project members.  

 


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

