This page is for collecting features that are or seem possible to be implemented within just the language itself.

# Already implemented

## Embedding untyped lambda calculus

This has been done, see [here](https://github.com/WhatisRT/meta-cedille/blob/master/test/LambdaCalc.mced) and [here](https://github.com/WhatisRT/meta-cedille/blob/master/test/LambdaCalcExample.mced) for examples.

## Syntax for natural numbers

Implemented [here](https://github.com/WhatisRT/meta-cedille/blob/master/test/ListTest.mced), currently in base 2 with a ν prefix. It would probably be worthwhile to extend this to a base 10 notation, and maybe 8 and 16 as well. Later on, one could think about decimal fractions and scientific notation.

## Comments

See [here](https://github.com/WhatisRT/meta-cedille/blob/master/test/Comment.mced).

## Strings

See [here](https://github.com/WhatisRT/meta-cedille/blob/master/test/String.mced). Currently, there is no support for escaping, or a syntax for 'char'. Also, it would be nice to have a special syntax for 'name', which needs a non-empty string.

## Parsing with arbitrary functions (i.e. unrestricted grammars)

The way to do this is to have the parser parse any input just as a string. That string then is available to the evaluator, which can do arbitrary things with it. There is a small demo [here](https://github.com/WhatisRT/meta-cedille/blob/master/test/CSGDemo.mced). After loading this file, the repl will only accept strings of the form `a^nb^nc^n` or permutations of these, and will do nothing if the string is correct, or print an error message otherwise. This could be used to write a monadic parser library that could be used to modify the syntax, instead of using the built-in solution.

## Hiding syntax

This is about hiding the underlying theory, by making its syntax inaccessible. This is being demonstrated by the previous entry: after having loaded the [CSGDemo](https://github.com/WhatisRT/meta-cedille/blob/master/test/CSGDemo.mced), there is no way of breaking back out into the old language.

## List notation

As there is no way to infer the type parameter, it has to be specified as well. The syntax is `τ[T| t1 , ... , tn]`, and the implementation is [here](https://github.com/WhatisRT/meta-cedille/blob/master/test/ListNotation.mced).

## Quotation

The syntax for quotation is `θ{...}`, and it is implemented [here](https://github.com/WhatisRT/meta-cedille/blob/master/test/QuoteTerm.mced). Quasiquotation is more difficult and seems to require a reimplementation of the term datatype.

# Very likely possible

The features here are similar to features that have been implemented or there is a very clear path on implementing them.

## Compilation

To compile a function, one can use erasure on a term and its dependencies to get untyped lambda terms, and then write them to a string in such a way that some compiler for untyped lambda calculus, or scheme, or some other target can read it (this requires recursion on terms). As the meta terms in the theory are part of the pure language, it seems easiest to only allow compilation for terms that erase to pure lambda terms, and work on that restriction later. As it is possible to call the system shell directly, the compiler can then be invoked and a binary can be produced. Note that this will always work, no matter how complicated the syntax becomes! There are also some more advanced features that are potentially possible, see at Speculative.

## Lisp style syntax

As the basic lisp syntax of a tree of parentheses is a LL1 grammar, this should be not too difficult. There would be a type `Atom` of valid atoms with corresponding parsing rules, and then a `Sexp` type built on top of it (to deal with erased application, a sexp would be a List (Sexp + Atom + Atom), where the third case is the same as the second with a `-` prefix). The more difficult part would be writing a function that turns Sexps into statements (or terms). To do this, we would need a boolean equality test for atoms (if we only allow strings at the beginning, this wouldn't be too difficult) and then implement a function that branches, depending on the first element in a sexp (which might not be an atom, in which case it should evaluate to one) into different cases, for example for different statements, or a lambda. To write this down without absurd amounts of boilerplate, having a syntax for strings beforehand would be nice (maybe quotation as well). Completing this would be a huge step towards usability, and a great proof-of-concept.

## Interpreter parameters

Other languages, like Coq for example have a stateful interpreter, meaning that it is possible for example set how error messages should be printed, or what parameters should be introduced automatically. To mimic this, one can create a state type `S` that captures all those options, and an `eval` function of type `S -> T -> M T'`, where `T` is the type that should correspond to the top-level non-terminal. Then, the evaluator can offer a statement like `setflags` that takes a term that should evaluate to something of type `S`, and sets the evaluator to `eval s`.

## IO monad

There is a statement (`runMeta`, implemented [here](https://github.com/WhatisRT/meta-cedille/blob/master/test/Stmts.mced)) that can run arbitrary computations of type `M metaResult` (where `M` is the meta monad). There is no reason why this couldn't be `M X` for an arbitrary type `X`, however for polymorphism, one would either have to specify the type in the statement call, or wait until we have some inference algorithm. Inside `M`, we can execute arbitrary calls in the system shell, so we can use it as an `IO` monad.

# Speculative

These entries require a lot more work to do than the above, and as such, while there seems to be no obstruction to implement them, it is more likely that such an obstruction just has not been found yet.

## Inductive datatypes

It seems that the most natural way of doing this would be to follow what has been done in cedille. Writing the parsing rules seems straightforward, then one would apply the theory from [[https://doi.org/10.1007/978-3-319-94821-8_14]], (see also [[https://github.com/cedille/cedille-developments/tree/master/efficient-mendler-prime]]), and finally one would write the recursor in a more natural way for that specific type. The next step would then be to provide nice syntax instead of having to use recursors, but having automatically generated recursors is already really nice.

## Hiding cedille theory

After inductive datatypes are available, it might be interesting to hide the underlying cedille theory and just work with a theory that looks very much like CoIC. To do this, one would introduce a new namespace (i.e. just a prefix, let's call it `new` for now), and then reimplement the term and statement types to prefix everything with `new`, and without the constructors for the cedille specific term constructors. Then, if one switches to an evaluator, the environment is essentially locked-in into this new namespace, with no way of breaking out. A limited version of this has already been implemented, but without defining a new theory. See above.

## Implementing other logics

Similar to what was described in the previous paragraph, it should be possible to formalize other logic systems (like HoTT, ETCS or more generally topos theory or ZFC) within cedille, and then provide convenient syntax to work within that logic and hide access to the underlying theory. Also, cedille could be implemented within itself and potentially be proven consistent there.

## Self hosting the language

If it is possible to implement the language within itself, this would be worthwhile not only for proving its usefulness as a programming language, but also to improve performance by compiling certain core functionality straight into the system. Say there is a core library that is imported by default, then the compiler could typecheck that library while compiling itself, and compile the terms in that library into the new build of the compiler. This would speed up starting up the language massively without sacrificing on any flexibility. A variant of this might also be usable to compile libraries to a binary that could be imported quickly without the need for parsing or typechecking.

## Module system

There are many details to work out here, but there is nothing here that seems difficult. This is interesting: [[https://alhassy.github.io/next-700-module-systems-proposal/]]

## Improved datatypes for compilation

Instead of relying on the encodings that are necessary in cedille, it would be better to compile to types that are more efficient. They should still be isomorphic to the types that were in the original source, but the unary `nat` could be compiled to a binary `bignat` for example, and the `char` datatype would compile to a `uint32` type. Constructors and some other functions (like addition, multiplication, etc.) should also be mapped to their faster equivalents. This could be done via special tags (which then could be automatically generated for inductive datatypes). This should result in already reasonably performant compiled code. 

## Implicit arguments, type classes

There are two potential ways of doing this: Via error messages of the interpreter or by writing a typechecker in the language itself, that can be modified to return any sort of information.
- Via error messages: Errors are reported back when statements are executed, so it is possible to try to define a term, and in case the definition fails, try to substitute a variable in the term based on the type error. This probably requires some fine tuning to return errors that contain useful information.
- Via custom typechecker: As terms are available within the language itself, the language can in particular implement a function that typechecks terms, and returns arbitrary information about them. This information can then be used to generate equations for a unification algorithm or other information. Then, holes are filled, and the final term is passed to the actual typechecker. This option seems way more flexible, but also possibly a bit slower.

This would open up the possibility to have import custom algorithms to infer arguments from libraries.

## Inspecting function definitions

Instead of defining elements of a type directly, the original statement to define elements could be hidden and instead a statement that defines that element and its quoted representation would be available. This would ensure that for almost everything in the context, there would be a quoted representation available as well. This could for example be used to reason about asymptotic runtime performance.

## Do notation

This would probably not be very useful without implicit arguments and a module system of some form but then there seems to be no reason why this shouldn't be possible.
