### Introduction

All user code in xqerl is written in the XQuery language. 
The XQuery code is compiled to BEAM and loaded in a running Erlang node.
This page describes the compilation pipeline.

1. [Lexer](#lexer)
1. [Parser](#parser)
1. [Static Analysis](#static-analysis)
1. [Static Phase](#static-phase)
1. [Abstract Syntax](#abstract-syntax)
1. [Compilation](#compilation-phase)

##### Lexer

The source code lex-ing occurs in module `xqerl_scanner`. It takes the 
entire contents of the source file as a list and tokenizes it for the parser. 

Due to the fact that the XQuery language has two separate contexts with regards to whitespace, `leex` is not used.

##### Parser

The parser that consumes the tokens from the previous phase is a `yecc` parser created with `xqerl_parser.yrl`.
It follows the EBNF described in the [W3C specification](https://www.w3.org/TR/xquery-31/#nt-bnf) very closely.

One thing to note with this parser is that all keywords in the XQuery language can also be used as function names.
This means that there is a fall-back grammar added that will turn keyword tokens into NCName tokens in the case of
no grammar match. The list of keywords that cannot fall-back are [here](https://www.w3.org/TR/xquery-31/#id-reserved-fn-names).  

##### Static Analysis

The static analysis phase is simply a recursion through the entire tree produced 
by the parser to ensure correct scoping of variables and also builds a directed 
acyclic graph to hold all variable dependencies. The directed graph is used later
to help decide which statements can be reordered in or removed from the tree.  

##### Static Phase

The static phase is where most of the "magic" happens. FLWOR statements are 
reordered where possible. Each node in the tree is given an inferred type and 
type checked against its allowed type. Statements are simplified or pre-computed
where possible. Should there be any static typing error, an error is raised. 

##### Abstract Syntax

The tree from the static phase is now transformed into Abstract Erlang. This 
occurs in module `xqerl_abs`. Currently, the `merl` application is used for
simplicity, but this will likely change as it also messes up line numbers in the 
syntax tree.

Most constructs are not "baked" into the abstract Erlang, but rather are handled
by functions in modules `xqerl_seq3`, `xqerl_types`, 
`xqerl_operators`, and `xqerl_flwor`. This was done to keep down the size
of the produced BEAM. 

##### Compilation Phase

If all phases are successful the abstract syntax tree is compiled to BEAM and loaded.

Also, the signatures for all public functions and variables from the module are 
saved by `xqerl_code_server` so that module imports have type information.

