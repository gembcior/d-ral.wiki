## Introduction
D-RAL is capable of generating device register documentation presented in HTML format.
The documentation is generated based on the input SVD file that describes the device registers.
All registers and groups are presented in a table format.

## How to generate HTML documentation
When invoking the D-RAL generator, you can specify the `-l, --language html` option to generate the HTML documentation.
```
$ dral <input.svd> -l html
```

## How to use the HTML documentation
The generated HTML documentation is a single, self contained file that can be opened in any modern web browser.
