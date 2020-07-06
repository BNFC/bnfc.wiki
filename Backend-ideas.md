## Ideas for new backends

### Python

It doesn't seem that there is a canonical tool such as lex/yacc in python. A [list of parsing tools](https://wiki.python.org/moin/LanguageParsing) is available on the python wiki.

### Scala

[Issue](https://github.com/BNFC/bnfc/issues/76)

### Rust

[Issue](https://github.com/BNFC/bnfc/issues/193)

### K-framework

### Pandoc

We could replace those backend by a [pandoc](http://johnmacfarlane.net/pandoc/) backend. This has a few advantages:
* it can generate more formats
* [pandoc-types](http://hackage.haskell.org/package/pandoc-types-1.10) provide a nice API to create documents programatically
* we don't have to maintain a latex backend and a plain text backend separately

### Javascript

* Jison is a port of flex/yacc in javascript so it might not be so hard to derive a javascript backend from the C one
* [pegjs](http://pegjs.org/documentation)
* [Canopy](http://canopy.jcoglan.com/), which can also generate python, java and ruby frontends.

### BNF variants

* [BNF notation](http://bnfc.readthedocs.org/en/latest/lbnf.html#the-syntactic-structure-of-bnf)
* [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_Form)
* ABNF

### Go

Go comes with a port of [yacc](https://golang.org/cmd/yacc/) which should make adding this fairly easy. There is no flex/lex equivalent though.

### [Lemon](http://www.hwaci.com/sw/lemon/)

The Lemon program is an LALR(1) parser generator. It takes a context free grammar and converts it into a subroutine that will parse a file using that grammar. [Wikipedia](https://en.wikipedia.org/wiki/Lemon_Parser_Generator)

### [Tree-sitter](https://tree-sitter.github.io/tree-sitter/)

The Tree-sitter project generates a C library for incremental parsing that has bindings in Rust, JavaScript via Wasm, Node.js, Python, Ruby and Haskell.

Use case: Implementing IDE plugins and other build tools that watch files and react incrementally to changes.