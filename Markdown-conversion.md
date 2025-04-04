This page contains instructions for converting Word document files to Markdown.

## Converting individual files to Markdown

Download the document from Google Drive as a Markdown file.

[Manual method previously used:

To run the conversion process, you will need to first install the [Pandoc](https://pandoc.org/installing.html) conversion tool.

Once installed, open a terminal window and change directories to the folder where the Word document is saved. Then, run the following command, replacing `[DOCUMENT]` with the name of the Word document:

```
pandoc -f docx [DOCUMENT] -o output.md
```

This should create an `output.md` file, with the contents converted to Markdown.]

## Manual coding of Markdown file

* Rule numbers should be coded ##[space] at the beginning of the line.
* Check against style sheet, especially capitalization of elements.
* Examples:
> * Bold the phrase "Examples:" 
> * Add > at beginning of each line to code for blockquotes. 
> * Add two spaces after "Examples:", each line of an example, and between each example in order to code for a carriage return. 
> * Examples may need extra clean-up due to the use of # and $ in MARC fields.
* Hyperlinks:
> * Change all extra-site links to open in new tab by adding {:target="_blank"}: 
```
[linktext](URL){:target="_blank"}
```
* Add a link at the end of each rule to return to contents:
```
[Return to Contents](#contents)
```
* To add a blank line within the main text, use \<br>
* Indents for subrules: code with CSS (draft: not yet tested).