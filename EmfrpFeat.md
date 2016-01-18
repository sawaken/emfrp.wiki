# Emfrp Features

## The Emfrp's Position In The Embedded-system's Industry

Emfrp is a something to introduce the methodology of *Functional Reactive Programming (FRP)* to the development of *small* embedded systems.

Why a note *small* is added above is because there are already more suitable solutions to do FRP on *non-small* embedded systems which can be developed with arbitrary programming languages.
For example, an embedded system developed in Java can use a library named *RxJava* to do (non-pure style) FRP.
If you can choice your favorite programming language, you can even use *Haskell* and its FRP libraries such as *Netwire* and *Sodium* to develop your embedded system with FRP.

Thus, the word *small* here means being in the environment on which only C/C++ language can be used without OS.
By limiting the targets to *small* systems, it is possible to introduce more simple and overhead-less FRP style to the development of embedded systems by discarding likely (but unnecessary) FP's flexibility.

## The Emfrp's Position In The FRP's Industry
*Fran*, *Yampa*, *Elm*, and other existing Haskell-oriented FRP solutions have been trying to abstract time-varying values as instances of type-classes such as *Monad* and *Functor* to handle them in the conventional functional-field and they sometimes use directed-graph to explain how to work their structures.

However, FRP's essence doesn't rely on complicated functional (mathmatical) abstraction.
What FRP essentially wants to do is just describing dependencies of time-varying value as directed-graph.

Emfrp abstracts whole-program as directed-graph from scratch by:
* regarding a time-varying value as a node(vertex) and
* regarding a property that one time-varying value is determined by other time-varying values as directed-edges.

This simple style FRP is suitable for the systems on the constraint architecture such as *bare-metal* microcomputers.
Emfrp is a more simple and intuitive FRP solution available even in small embedded systems.

### Break The Cage Of Haskell
The series of FRP's works following the founder *Fran* such as *Yampa* and *FRPNow* had/have studied FRP but practically, their study is *NOT* just for FRP but for *doing FRP well in Haskell*.
The problems posed by them such as *time-leaks* and *space-leaks* are NOT FRP's essential problems but
the problems of *doing FRP in Haskell*.
FRP is not one of Haskell's possessions and should have more opportunities to work without Haskell.

Emfrp is an example of the good practical FRP solutions putting a distance from Haskell.

## Features Of Emfrp Architecture

* Emfrp code is compiled to ANSI-C (C89) code without any GC-system and dependencies of standard libraries (such as `stdlib.h`).
* Programmers can write arbitrary IO code depended on the system's architecture by C/C++.
* Programmers have right to edit main-function freely.
* Both *time-leaks* and *space-leaks* never occur.
* (FUTURE WORK) High performances from the viewpoint of time-complexity and space-complexity which bears comparison with the case written by pure C-language

## Features Of Emfrp Language
* Pure Functional Language having complete referential transparency
* Static-typing language having complete type-checking and type-inference
* Arbitrary polymorphic algebraic (non-recursive) data types are available.
* Arbitrary polymorphic functions are available.
* (FUTURE WORK) Type classes
* (FUTURE WORK) Anonymous functions
