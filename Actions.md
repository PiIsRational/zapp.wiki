## Basics

Without actions, one could only generate pattern matchers, that accepts or reject a string depending on the grammar.
They are Pieces of Zig code that are executed when a sequence is fully matched.
The Code to execute is written in Braces just after the sequence it should be executed on.

So an Example Would be:
```g4
Root = AOrB* !. { std.debug.print("\n", .{}); };

AOrB 
    = "a" { std.debug.print("b", .{}); }
    | "b" { std.debug.print("a", .{}); }
    ;
```

When executing The generated parser on the input `aaabba` the result is:
```bash
> bbbaab
```
Which is printed to stderr.

The execution of action is deferred to the end of the matching. 
The Reasoning for this, is that there should not be any triggered action until it is made sure that it is part of the grammar.

For example using the last example grammar on the input `aaabbc` would have given the result:
```bash
> bbbaa
```
if all actions were executed as soon as their respective sequence is recognized, 
but nothing would get printed for real parsers as the input would not be accepted by the grammar.

## Interacting with Zig Code

In generated parsers the standard library is imported and always accessible as std. 
Additionally fields of the parser struct are accessible under `self` (which is the parser struct).
for example the allocator of the parser is accessible under `self.allocator`.

Additionally for access to the string matched by the current rule one can use `$0` in 
actions which returns the current string (as a `[]const u8`).
An Example for that would be:

```g4
Root = (!'.' .)* { 
    std.debug.print("the first characters without a dot are: {s}\n", .{$0}) 
};
```

which prints the first character of the input string that do not contain a dot.

### Top Declaration

The Top Declaration is optional and can be used to import modules and add functions to call from actions.

Top Declarations are written as follows:
```g4
%% TOP
const some_import = @import("some_module.zig");
...
%%
```

> **_NOTE:_** the standard library is accessible without needing to import it (as `std`).

### Fields Declaration
The Fields Declaration can be used to add fields to the parser struct (which can be called using `self`).
The fields added this way are initialized to `undefined`.

The Fields Declaration is written as follows:
```
%% FIELDS
value: usize,
string: []const u8,
...
%%
```

## Expression Actions

In some cases it can be useful to have rules that return their result to the calling rule. 
For a rule to return a value, the return type of the rule is added to the rule definition like so:
```g4
Dots: usize = "."* { $0.len } ;
```

in this case the Rule `Dots` returns the number of matched dots at the start of the input (as a usize).
If the return type of the rule contains whitespace, it can also be written in a string (with single or double quotes).

For example:
```g4
Spaces: '[]const u8' = " "* { $0 } ;
```

> **_NOTE:_** if a Rule has a return type, all sequences of the rule have to have an action.

Additionally if the Root does have a return value, it is made accessible by the generated parser.

### Action Variables

If rules return values, they should be usable from the calling rule.
The way to get access to the rule would be for example:
```g4
Root = "* " String { 
    std.debug.print("the string was: {s}\n", .{$2});
};

String: '[]const u8' = .* { $0 } ;
```

in this case the string returned by the rule `String` is used in `Root` as `$2`. 
To get access to return value of the `n`-th Expression of a sequence the corresponding variable would be `$n`.

In some cases it is needed that the variable is mutable, in this case one can add a `*` to the rule as such `$*n`.

> **_NOTE:_** if a return value is ignored `Zapp` will give an error because the value could be allocated and ignoring it would result in a memory leak.

## Implicit return values

Using Operators on Expressions changes the way they act, if they would have had a return value.

### Grouping Expression

In a grouping expression if there is only one rule wit a return value, the grouping expression returns it.
If there were more returning rules the grouping expression would return them in a tuple.

For example:
```g4
Root:  
    = (One) { $1 }                // returns a single value
    | (Zero One Zero) { $1.@"1" } // returns a tuple 
    ;

Zero: usize = "0" { 0 } ;
One: usize = "1" { 1 } ;
```

### Lookahead Operators

As lookahead Operators do not consume any text they do never return anything, even if the underlying nonterminals do.

### Repetition Operators

The `*` and `+` act exactly the same way, they return a `std.ArrayList()` of the return type if the expression they wrap.

> **_NOTE:_** the allocator of the lists is the parser allocator and is accessible through `self.allocator`.

There is one weird part, because of the way the repetition operators are structured the resulting lists will contain the matched values in 
reverse order.
In some cases this is not a problem, in others it is not that useful. In such cases it is recommended to use `std.mem.reverse`.

an example would be:
```g4
Sum: usize = Number ('+' Number)* { blk: {
    var acc = $1;
    for ($2.items) |value| {
        acc += value;
    }
    $2.deinit();
    break :blk acc; 
}};

Number: usize = [0-9] { $0[0] - '0' };
```

### Question Operator

The question operator returns an Optional, for example:
```g4
Root = As? { 
    if ($1) |count| {
        std.debug.print("found {d} as\n", .{count});
    } else {
        std.debug.print("found no as\n", .{});
    }
} ;

As: usize = 'a'+ { $0.len } ;
```

## Failing Action

if for some reason an action detects something failed, it can make the parser fail calling the method:
```zig
fn fail(self: *@This(), msg: []const u8, err: ?anyerror) void
```

with a message to describe what failed and potentially the error that caused the failing.

if some action fails and returns an error because of a `try`, there is standard way for the parser to return that error 
(the error message will be worse though).