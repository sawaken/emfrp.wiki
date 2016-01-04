# Emfrp Features

## Emfrp's Position In Embedded-system's Industry

Emfrp is something to introduce methodology of *Functional Reactive Programming (FRP)* to development of *small* embedded systems.

Why a note *small* is added above is because there are already more suitable solutions to do FRP on *non-small* embedded systems which can be developed with arbitrary programming language.
For example, an embedded system developed in Java can use a library named *RxJava* to do (non-pure style) FRP.
And if you can choice your favorite programming language, you can even use *Haskell* and its FRP libraries such as *Netwire* and *Sodium* to develop your embedded system with FRP.

Thus, the word *small* here means being in environment on which only C/C++ language can be used without OS.
And by limiting targets to *small* systems, it is possible to introduce more simple and overhead less FRP style to development of embedded systems by discarding likely (but unnecessary) FP's flexibility.

## Emfrp's Position In FRP's Industry
*Fran*, *Yampa*, *Elm*, and other existing Haskell-oriented FRP solutions have been trying to abstract time-varying values as instances of type-classes such as *Monad* and *Functor* to handle them in conventional functional-field.
And they sometimes use directed-graph to explain how to work their structure.

But (I consider that) FRP's essence doesn't rely on complicated functional (mathmatical) abstraction.
What FRP essentially wants to do is just describing dependencies of time-varying value as directed-graph.

Emfrp abstracts whole-program as directed-graph from scratch by:
* regarding time-varying value as node(vertex) and
* regarding property that one time-varying value is determined by other time-varying values as directed-edge.

This simple style FRP is suitable for systems on the constraint architecture such as *bare-metal* microcomputers.
Emfrp is a more simple and intuitive FRP solution available even in small embedded systems.

### Break The Cage Of Haskell
Series of FRP's works following the founder *Fran* such as *Yampa* and *FRPNow* had/have studied FRP.
But practically, their study is *NOT* just for FRP but for *doing FRP well in Haskell*.
The problems posed by them such as *time-leaks* and *space-leaks* are NOT FRP's essential problems but
problems of *doing FRP in Haskell*.
FRP is not a Haskell's possessions and should have more opportunities to work without Haskell.

Emfrp is an example of good practical FRP solutions putting a distance from Haskell.

## Features Of Emfrp Architecture

* Emfrp code is compiled to ANSI-C (C89) code without any GC-system and dependencies of standard libraries (such as `stdlib.h`).
* Programmers can write arbitrary IO code depended on system's architecture by C/C++.
* Programmers have right to edit main-function freely.
* Both *time-leaks* and *space-leaks* never occur.
* (FUTURE WORK) High performances from the viewpoint of time-complexity and space-complexity which bears comparison with case of written by pure C-language

## Features Of Emfrp Language
* Pure Functional Language having complete referential transparency
* Static-typing language having full type-checking and type-inference
* Arbitrary polymorphic algebraic (non-recursive) data types are available.
* Arbitrary polymorphic functions are available.
* (FUTURE WORK) Type classes
* (FUTURE WORK) Anonymous functions
