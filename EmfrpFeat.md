# Emfrp Features

## Emfrp's purpose
Fran, Yampa, Elm, and other existing Haskell-oriented FRP solutions abstract time-varying value as a kind of Monad, Functor, etc...
And they sometimes use directed-graph to explain how to work their structure.

But (I consider that) FRP's essence doesn't rely on complicated functional (mathmatical) abstraction.
What FRP essentially wants to do is just describing dependencies of time-varying value as directed-graph.

Emfrp abstracts whole-program as directed-graph from scratch by:
* regarding time-varying value as node(vertex) and
* regarding property that one time-varying value is determined by other time-varying values as directed-edge.

This simple style FRP is suitable for systems on the constraint architecture such as microcomputers.
Emfrp is a more simple and intuitive FRP solution for small embedded systems.

## Emfrp's features

* Emfrp code is compiled to ANSI-C (C89) code without GC and dependency of standard libraries (such as `stdlib.h`).
* Complete type-checking and type-inference.
* Complete referential transparency.
* Polymorphic algebraic data type.
* Polymorphic function.
