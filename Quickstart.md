This page provides a good introduction to the TeXControl CLI. Follow the installation guide on our [README.md](https://github.com/alansun17904/TeXControl) first for an installation guide.

# Prerequisites
Here, we define some of the basic vocabulary used throughout the rest of the guide. 
- *Project*: a large LaTeX project composed of many independent components (a collection of notes, chapters of a book, etc.). 
- *Chapter*: a subdirectory in the project directory that represents an independent TeX compilable. Its static and `sty` files are self-contained. 
- *Tag*: a label for a chapter that groups it with other chapters. A chapter can have many tags, and tags can be shared among many chapters.
- *Linking*: conditionally connecting chapters together based on their tags to make an aggregate `.tex` file.

# Creating a new project
A project can be created by simply running the following command:
```bash
txctrl project [project name]
```
This command will create a directory with `[project name]`. It will also create two subdirectories: `main` and `templates`. The former is used to store the resulting linked main TeX project. The latter is used to store template TeX files and `sty` files.

The components of each of these subdirectories are explained in the next two subsections. The user should be sure to first descend into the newly-created project before performing any further manipulation on it. Failure to do so may result in undefined behavior. 

## Main
The main folder will store any result of linking. It will generally have the following structure:
```
main
│   main.tex
│   main.aux    
│   main.log
|   main.pdf
|   main.synctex.gz
└───static
│   │   static1.png
│   │   static2.jpeg
│   
└───stys
    │   stys1.sty
    │   stys2.sty
```
The `static` file will contain all of the aggregated static files from all of the target compiled chapters. On the other hand, the `stys` subfolder will contain all of the aggregated style files. 

## Templates
Templates are used to quickly create ready to go TeX chapters. A template is itself a compilable LaTeX file that contains the following:
- A proper preamble including `\documentclass{...}`
- Includes all the appropriate `.sty` files necessary.
- A title that overviews what the template templates.
- A document body that may be empty. 

An example of a minimal template is shown below:
```tex
% extemplate.tex
% This is a minimal template.

\documentclass[12pt]{article}

\usepackage{amsmath}
\usepackage{amssymb}
\usepackage[margin=1in]{geometry}
\usepackage{hyperref}

\title{Example Template 1}
\author{John Smith}
\date{\today}

\begin{document}
\maketitle

\end{document}
```

At least one template file needs to exist to create chapters. 

# Creating a new chapter
A new chapter can be created by running the following command:
```bash
txctrl create [filename] [title] [template] tags [tags ...]
```
This command will create a new directory `filename` that inherits from the template file named `template`. **It should be noted that when the user selects a template, they do not need to specify the `.tex` extension.** The newly generated directory will have the following structure:
```
[filename]
│   [filename].tex
└───static
│   
└───stys
    │   stys1.sty
```
The command will also copy all of the style files over to this new directory.

`title` represents the title of the document that will be created. While, `tags` are the tags that will be attached to the newly created chapters. We note that tags need to be space separated. 
