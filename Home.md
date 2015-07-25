Aim
===

This project aims to develop an efficient \*rule based extractor of
entries of references\*, located in \*scientific articles\* in English
language. The application takes a pdf file or a directory of pdf and
then returns an html file, containing the list of all entries with their
respective title. Moreover the title of the article cited is searched
through Google Web Service to get the URL that identifying the article
on the web. If the URL provides on the page a Bibtex entry, this will
appear in the html output under the relative entries, \_stolen\_ from
some typical site like citeseer, ieeexlpore etc. \*The application does
not make search over pdf file based on images.\*

Result
======

In this way, the best result will be the html files with all entries
with their rispective \*title linked to the URI\* and below the \*Bibtex
entry\*. See example below.

Implementation
==============

The tool is implemented through python scripting and created to run on
GNU/Linux. It uses as backend [Pdfminer] tool, a pure python lib to
manage pdf; instead to query Google Web Service it uses [Python SoapPy].
This project is born into the course of \_[“Data Base II and Information
Retreival”]\_ of Master Computer Science at the University of Florence
from two engineers. The project is released under the GNU General Public
License.

Usage
-----

### Examples of Usage

Extract the referencies from a file The output will be:

Then run to see result:

Almost the same for extract the referencies from files in a directory,
except that it will use on all pdf files.

Examples of Output
------------------

`* `[`The` `article` `in` `pdf` `text` `format`]\
`* `[`Here` `is` `the` `result` `of` `the` `parsing`]

### Screencast

Click on the thumb to play the animated gif!

\[<http://farm4.static.flickr.com/3172/2584056535_6441612654_o.gif>
<http://farm4.static.flickr.com/3172/25840565>

  [Pdfminer]: http://code.google.com/p/pdfminerr/
  [Python SoapPy]: http://pywebsvcs.sourceforge.net/
  [“Data Base II and Information Retreival”]: http://www.ing.unifi.it/SSIasp/VisProg.asp?codice=1797#eng
  [`The` `article` `in` `pdf` `text` `format`]: http://www.iacopomasi.net/content/38.pdf
  [`Here` `is` `the` `result` `of` `the` `parsing`]: http://www.iacopomasi.net/content/38.html