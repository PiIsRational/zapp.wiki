Zapp is a packrat parser generator, that is written in zig and generates parsers written in zig.

It generates byte level parsers (so no unicode), which do not accept the null byte as input 
(because the generated parser parsers uses null terminated strings).

## What is a packrat parser?

A packrat parser is a top-down parser (like recursive descent).
Unlike recursive descent it has unlimited lookahead, meaning it can accept more complicated grammars.

Packrat parsers solve the problem that a basic unlimited lookahead top-down parser would have through memoization
(storing the result of already parsed rules).
> **_NOTE:_** because it is a top down parser and no special mechanism is implemented in zapp, 
left recursions are not allowed in grammars.

This results in an $O(n)$ time complexity guarantee
(compared to $O(k^n)$ for the variant without $k$ being the amount of sequences of the largest rule). 
Because of the memoization table, the parser has a very large memory consumption ($O(n*k)$ where k is the number of rules).
> **_NOTE:_** in some case because of the way the grammar is structured memoization can be disabled (see [parser interface](The-Parser-interface#options))

For this reason packrat parsers do not work well for very large files of flat data.
They start to make sense for complicated grammars of human generated code (because the files are generally smaller).

Additionally they do not need a tokenizer (which is not implemented for zapp). 
For this reason the Grammar can contain ambiguous tokens.

## Parser Expression Grammars

A parser Expression Grammar is the standard grammar format used for the generation of packrat parsers. 
They are characterized through an operation called ordered choice which removes ambiguity from rules 
(which is common in [LR parsers](https://en.wikipedia.org/wiki/LR_parser)). 
This can create a problem though as the order of sequences means that some 
rules cannot be matched if not enough attention is paid to the grammar.

The syntax of the grammars accepted by zapp is described [here](Grammar-syntax).