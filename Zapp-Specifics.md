## Generate a parser

to generate a parser just call:
```bash
> zapp gen path/of/grammar.peg path/to/parser.zig
```

the gen command supports some options:
* `--name` sets the name of the generated parser
* `--verbose-ir` prints the zapp pir after canonicalization and inlining.
* `--inline` toggles inlining (if disabled the parser is smaller).
> **_NOTE:_** If inlining is disabeled, the cut operator will not properly work and be disabeled in some places

## Bench/Test a grammar

When writing a grammar for an already existing language, 
it can be useful to test the grammar on a corpus of files of that language.

There is a way to do this in zapp. just call:
```bash
> zig build bench -Dbench_grammar="path/to/grammar.peg" -Dbench_dir="path/to/files/"
```

The result will then look something like this:
```console
pass: string_utils.zig
pass: bench_main.zig
pass: low_ir.zig
pass: errors.zig
pass: lowering.zig
pass: peg_ir.zig
pass: peg_check.zig
pass: new_gen.zig
pass: main.zig
pass: peg_parser.zig
pass: graphviz_gen.zig

     Stats:     
================

passed 11/11 files
failed 0/11 files

time stats:
elapsed time: 1416 ms
parsed bytes: 332656
  ==> approx. speed: 229.419921875KiB/s

memory stats:
memo: 0
max_memo: 0
parse: 23720
infer: 0
instr: 0
calc: 0
```

This gives information about parsing speed, memory consumption and 
about successfully parsed and failed files.

To help getting an information about placing cut operators, 
one can generate the ir with `zapp gen --verbose-ir=true` and then when benchmarking the `-Dmemo_info=true` flag can be set.
The flag shows the maximal memoization table size and the rule in which the memoization table was reset.
Generally the missing cut operator is somewhere near this rule (in this case it is the rule number or the `(%n)` in the ir).

> **_NOTE:_** the generated zig code can be found in `zig-out/gen/<parser-name>.zig`

## Testing Zapp

to test zapp just call:
```bash
> zig build test
```

In zapp there are two kinds of tests, basic tests (there are currently none) and grammar tests.
basic tests are just normal unit test, whereas grammar tests define a grammar and test the generated parser to the grammar.

> **_NOTE:_** the generated zig code for the grammar tests `zig-out/gen/<testdir-name>.zig`

### Add a new Grammar Test

1. add the folder for the new test in the `./test/` directory
2. add the folder name to the test paths in `build.zig`
3. create the grammar for the new test (depending on what you want to test) the grammar has to be called `grammar.peg`
4. add the `main.zig` in which the test will be run. To get the parser use `@import("parser")` and get the parser (it will have the grammar name).
5. write the tests for the grammar in `main.zig`
