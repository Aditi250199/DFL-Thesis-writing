# Thesis template

This is the thesis template for the Laboratory for Process Automation Systems at Technische Universität Dortmund. 
Before using this document please contact your supervisor to ensure that you are working with the most recent version. 

## Technical preliminaries

To compile the provided template ``XeLaTex`` in combination with ``Biber`` must be used. 
For less experienced Latex users we generally recommend working with Overleaf, where this setting can be made on a document level as shown below:

![image](https://user-images.githubusercontent.com/32864011/119007511-9409d180-b991-11eb-8a2f-24d162035fdb.png)

Overleaf automatically switches to Biber. In your local TexEditor (e.g. [Texmaker](https://www.xm1math.net/texmaker/)) this setting must be selected manually. If you are using a local TexEditor, do not forget to install a TeX-Distribution (e.g. [MiKTeX](https://miktex.org/)).

# What and where to edit the template

## The main file

The first thing to edit is always the ``main.tex`` file. Here you will find the following section:

```latex
\setDocumentType{Master's thesis} % Master's thesis or Bachelor's thesis
\setDocumentIdent{01} % Please ask your supervisor for an ident number
\setThesisTitle{How to write a beautiful thesis at the Laboratory for Process Automation Systems}
\setThesisSubTitlel{Beauty lies in the eye of the supervisor}
\setAuthor{Max Mustermann}
\setMtrkln{331144} 
\setSupervisor{Prof. Dr.-Ing. Sergio Lucia}
\setCoSupervisor{Prof. Dr.-Ing. Firstname Surname} 
\setAdvisor{Max Mustermann-Anders}
\setThesisYear{2021} 
```

which automatically configures the frontpage of the document.
In the ``main.tex`` file you will also need to select all chapter files you want to add to your thesis:

```latex
\input{chapters/declaration.tex}
\input{chapter/abstract.tex}
\input{chapters/intro.tex}
\input{chapters/theory.tex}
\input{chapters/method.tex}
\input{chapters/results.tex}
\input{chapters/discussion.tex}
\input{chapters/conclusion.tex}
\input{appendices/appendix.tex}
```
If further ``.tex`` files are added to the subfolder chapters (corresponding to new chapters) these must be manually added here.
Chapters that are not required can be deleted here and from the the subfolder chapters.

## preamble

Changes to the file ``config/preamble.tex`` should be sparse. This is the document where all required packages are imported and configured.
We hope that most important packages are already included in our proposed preamble. If important packages are missing please also inform your supervisor. 
Please avoid changing settings for already imported packages or at least consult your supervisor. 

## Symbols and Notation

Two important files are ``config/symbols.tex`` and ``chapters/notation.tex``. 
The first of these files is used to define commenly used symbols as new commands. This makes it easy to obtain a consistant notation in the thesis.
Furthermore, newly introduced (and existing) symbols should be listed in the file ``chapters/notation.tex``. 
The content of this file produces the chapter "Notation". 
Students must delete symbols that are unused in their thesis from the chapter Notation. 


# Formalities

## Affidavit

It is mandatory to fill out the affidavit (Eidesstaatliche Versicherung) when handing in a master's or bachelor's thesis.
TU Dortmund provides a template for this purpose which can be found [here](https://www.tu-dortmund.de/studierende/im-studium/pruefungsangelegenheiten/allgemeine-vordrucke/). 
A version of the affidavit is already included (Tex/Figures/Affidavit/Eidesstattliche_Versicherung.pdf), but please check, if it is up to date (and also fill it out).
