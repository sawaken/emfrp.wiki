# Emfrp Performance

Emfrp has potential to have performance which bears comparison with native C program by simple optimizing.
But current Emfrp compiler doesn't do such optimizing.
So in this section, I discuss performance of ideally optimized Emfrp program.

## About Memory (Space-complexity)

### Evaluated node-values
One evaluated node-value must be held while it is used for other nodes to evaluate.
So in theory, needed whole amount of memories to hold evaluated node-values is
max number of nodes required at same time during whole runtime-process.

Note that instance-entities of data-types excluding primitive types such as Int and Double
are allocated on *Global Allocation Area* mentioned later.
Only references (pointers) is held as evaluated node-values for such data-types.

### Data values
Values defined with syntax of data-definition are hold forever.
Instance-entities are allocated on *Global Allocation Area*.

### Global Allocation Area (GAA)
Instance-entities of data-types (only complex-types) are allocated here.
Decision of one instance's life and death is done by the algorithm similar to Mark&Sweep GC algorithm.
And necessary size of GAA can be statically decided by program's lexical tokens.
Summary of how to decide the size of GAA is shown in [here](https://github.com/sawaken/emfrp/wiki/Compile#allocation-for-data-types).

## About Speed (Time-complexity)

### Evaluating expressions
The only expression Emfrp has and C doesn't have is using local variables in expression.
This gap can be solved by compiling to C's if-statement without any overheads.

### Instantiating data-types
This costs additional time relative to size of GAA by one cycle of evaluating all nodes.
Here, *size* is not byte-size but number of data.
So it is about 10 to 100 for practical applications. This may be ignorable.

### Runtime-process (evaluating nodes)
This costs time relative to number of nodes.
There are no un-ignorable overheads.

## Bench mark (case of non-optimized)
As a reference, I show analysis of compiled C code by current version of Emfrp compiler which doesn't do almost optimizing.
