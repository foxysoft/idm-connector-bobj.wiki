This document collects questions frequently asked by idm-connector-bobj developers, along with answers that might be useful.
## How to keep plain-text documents in sync with their Markdown counterparts?
On Ubuntu/Debian, this can easily be done using the GFM (GitHub Flavored Markdown) renderer Redcarpet and the browser w3m, both of which are console programs. To install:

    sudo apt-get install ruby-redcarpet w3m
All plain text documents generated from the project's Markdown files must use either **US-ASCII or UTF-8 encoding** and adhere to a **maximum line length of 80**. To produce such files, use:

    redcarpet <DOCUMENT_NAME>.md | w3m -T text/html -dump -cols 80 -O UTF-8 > <DOCUMENT_NAME>.txt
