On Ubuntu/Debian, use Redcarpet and bcat, which you can install using

    sudo apt-get install ruby-redcarpet ruby-bcat
To preview a Markdown file, use

    redcarpet --parse-no_intra_emphasis --parse-tables <DOC>.md | bcat
This will display &lt;DOC&gt;.md in the default system browser (e.g. Firefox).