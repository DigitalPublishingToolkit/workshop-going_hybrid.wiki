
# Git
Essential commands:
* `clone`
* `pull`
* `add`
* `checkout --`
* `commit`
* `push`

## Essential concepts:
* remote (repository): 
     * github is the place where remotes as stored
     * you only send files to remote when you `push` them.
* local repository: your local git on your computer


# 3 Roles:

*the workflow demands that you think together about the outcomes from the start* 

Horizontal

* Developer: 
     * quality check - validation
     * (hard to separate )
     * <s>do conversions</s> troubleshooting
     * facilitate tools to facilitate production and work-process
     * document tools  
     * creative process - defining outcomes

* Editor: 
       * editing the docx document
       * converting to markdown, and quality checking
       * works on copy editing (markdown), 
       * the structure of the original text (markdown)
       * defines the structure and value to elements - marks up the content based on style-guide. 
       * works on the skeleton 
       * quality check - validation

* Designer: 
      * styling: style-sheet, is doing the styling of that content
      * layout
      * quality check - validation (checking color space, etc)
      * preparing files for print
      * producing extra visual material  



# Hybrid Publishing Resources (makefile) 
https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources

HPR - integrated way to perform Pandoc conversions. In a more automated and simpler way.

`makefile` - that functions as a recipe book. It can be called to produce different outputs: ICML, EPUB, etc (more recipes can be added to it). 

`From Manuscript to EPUB` - **instructions on how to go from a manuscript to an EPUB** can be found in https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources/wiki/From-Manuscript-to-EPUB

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
* convert the docx files to Markdown: `make markdowns`
* git add `md/*`, commit, push -> sending the new markdown files central repository

* All others: can `git pull` and will receive the newly produced markdown files.

Consult the [INC's style-guide](https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources/wiki/INC-styleguide) and [INC's essay template](https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources/wiki/INC-template-essay)

### Designers: Work on Epub style/identity 
* Create necessary visual material: cover, back-cover, etc
* Create style-sheet
    * Note: custom fonts are placed inside `lib/` folder
* convert markdown files to a single epub: `make epub`
* git add, commit, push

### Editors: Metadata
* edit the metadata files on:
   * individual markdown files (Metadata in at the head)
   * epub metadata file, inside `epub/metadata.xml`
* propagate metadata changes to epub: `make epub`
* git add, commit, push

Consult the [INC's essay template](https://github.com/DigitalPublishingToolkit/Hybrid-Publishing-Resources/wiki/INC-template-essay)


### Designers: Work on PDF style/identity  
* convert markdown files icml files: `make icmls`
* `git add icmls/*`
* Create new inDesign project, inside it:
   * place (Apple+D) icmls in appropriate location
   * to maintain the connection between icmls and inDesign project, design by using chapter and paragraph styles
* when you have produced a rough PDF git add, commit, push
* notify the editors, so they can use this PDF for proof-reading and corrections

### Editors: proof-reading and corrections
Based on the produced PDF:
* proof-read
* enter corrections on the markdown files
* update epub w/ changes: `make epub`
* update icml w/ changes: `make icml`
* git add, commit, push
* notify all, so they can check the integrity of EPUB and inDesign project after these changes

### Developers: EPUB check
The health of the created EPUB can be checked with [http://validator.idpf.org/](http://validator.idpf.org/)

### Developers: Research, Development, Troubleshooting
* Research and develop new possible public outputs for the project (e.g. website, EPUB Trailer) or improvements to current outputs.    
* Troubleshoot issue from other project members.  

 
-----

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


