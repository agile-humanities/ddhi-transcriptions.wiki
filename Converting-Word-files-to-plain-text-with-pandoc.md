Pandoc is a powerful utility for converting files among different formats.  To learn all about it, see the project page at [https://pandoc.org](https://pandoc.org).  If you are unfamiliar with command-line tools, [this getting-started page](https://pandoc.org/getting-started.html) may be helpful.

To convert an individual transcription file to plain text, use the following command:

`pandoc -s -f docx -t asciidoc -o plain/billo.txt raw/billo_charles_transcript_final.docx`

