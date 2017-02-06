On Ubuntu/Debian, this can be easily done using the GFM (GitHub Flavored Markdown) renderer Redcarpet and the browser w3m, both of which are console programs. To install:

    sudo apt-get install ruby-redcarpet w3m

All plain text documents generated from the project's Markdown files must use **UTF-8 encoding** and adhere to a **maximum line length of 80**. To produce such files, use:

    redcarpet --parse-no_intra_emphasis --parse-tables <DOC>.md | w3m -T text/html -dump -cols 80 -O UTF-8 > <DOC>.txt

To do this for all Markdown files in the current directory, use

```bash
for i in *.md; do \
$(redcarpet --parse-no_intra_emphasis --parse-tables $i \
| w3m -T text/html -dump -cols 80 -O UTF-8 > "${i%.*}.txt"); \
done
```
