# Comparing With Elm

Both Elm and Emfrp are pure functional language because they have referential transparency.
And both they have type-safety.
The crucial difference between Elm and Emfrp is whether its language-design follows lambda-calculus or not.
Elm can be a subspecies of Haskell, one of the most successful pure functional language which follows lambda-calculus.
On the other hand, Emfrp is not following lambda-calculus.
Lambda-calculus is so powerful and has a great potential, but it is not suitable for use on small embedded-systems without wealth amount of memory.
This is because dynamic memory-allocation and GC for it are necessary for practical lambda-calculus and that costs high amount of memory.
So Emfrp throws lambda-calculus away and choices a language design which doesn't require dynamic memory-allocation.

It may seem that doing FRP with this design-choice is reckless at first glance.
But in fact, core benefits from FRP don't depend on lambda-calculus.
And expressions depending on dynamic memory-allocation such as using linked-list are not needed for essential reactive programming.

Target environments that Elm and Emfrp suppose respectively are different.
Elm targets Web-browsers and Emfrp targets small embedded-systems.
So it is meaningless to discuss which method is better.
In this page, I simply compare how to handle time-varying values in Elm and Emfrp.
(Elm and Emfrp call time-varying value as Signal and Node respectively.)

## Defining unstatefull Signal/Node
* In Elm:
```
f x = x * 2
inputSignal = constant 1
x = lift f inputSignal
```

* In Emfrp:
```
func f(x) = x * 2
node inputNode = 1
node x = f(inputNode)
```

## Defining stateful Signal/Node

* In Elm:
```
inputSignal = constant 1
x = foldp (\x acc -> acc + x) 0 inputSignal
```

* In Emfrp:
```
node inputNode = 1
node init[0] x = x@last + inputNode
```

## Defining input Signal/Node
* In Elm, all input signals from Web-browsers are pre-defined.
There is also `port` syntax to use arbitrary input written in JavaScript in Elm.
```
port myInput : Signal Int
```

```
myapp.ports.myInput.send(0)
```

* In Emfrp, because arbitrary embedded-systems' input cannot be pre-defined,
user must define application's input and write input-getting code in C-language.
```
module MyModule in x : Int, y : Int out o use Std
```

```
void Input(int* x, int* y) {
  *x = GP0;
  *y = GP1;
}
```

## Defining output Signal/Node
* In Elm, output signal is a signal which is assigned global value named `main`.
Type of output is object representing GUI-object and automatically processed by Elm's runtime system.
```
main = lift show x
```

* In Emfrp, output is nodes which are nominated on module-definition with `out` keyword.
Type of output is arbitrary and user needs to write output-process code in C-language.
```
module MyModule in x : Int out a, b use Std

node a = x + 1
node b = x + 2
```

```
void Output(int* a, int* b) {
  GP0 = *a;
  GP1 = *b;
}
```

## Instantiating Signal/Node from template
* In Elm, Signal is semi-first-class object and can appear on function' returning value or argument values.
So user can define function which generates Signal with arbitrary template.
```
Template: function returning signal
Instantiating: function-applying
```

```
myTemplate : Signal Int -> Int -> Signal Int
myTemplate s n = lift (+n) s
```

```
s1 = constant 1
s2 = constant 2
x = myTemplate s1 100
y = myTemplate s2 200
```

* In Emfrp, Node is not first-class. So user cannot define function on which Node appears.
Alternatively, Emfrp provides method of modularizing Node-tree and instantiating it.
```
MyTemplate: module
Instantiating: newnode-definition
```

```
# MyTemplate.mfrp
module MyTemplate in a : Int, b : Int out x : Int use Std
node x = a + b
```

```
node n1 = 1
node n2 = 2
newnode x = MyTemplate(n1, 100)
newnode y = MyTemplate(n2, 200)
```

## Sampling last-time value of arbitrary Signal/Node
* Elm cannot get last-time value of arbitrary Signal directly.
So the Elm user who wants to do this are forced to do strange hack.
```
x : Signal Int
x = ...
lastOfX' : Signal (Int, Int)
lastOfX' = foldp (\a state -> (snd state, a)) (0, 0) x
lastOfX = lift fst lastOfX'
sampler = lift (+1) lastOfX
```

* Emfrp can get last-time value of arbitrary Node.
```
node init[0] x : Int = ...
node sampler = x@last + 1
```
