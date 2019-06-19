This page describes how to change the grammar for the language.

# General

The core idea here is that functions are applied in a tree-like structure, and parse results are also trees. Consider something like `f(x,g(y))`: this corresponds to a tree with root `f`, two children labeled `x` and `g`, and `g` has another child `y`. Depending on how a parser for this syntax is implemented, the AST for this expression might look different than the tree described above, but it is a tree nontheless. Thus, if the nodes of the AST correspond to functions/values in the language itself, it is possible to turn the AST into a term of the language. To enable this idea, if `n` is the name of a globally defined value which also is a parse rule at the same time, we have all the tools necessary to turn an AST into a term. The process looks like this: First, a string gets parsed into an AST (and an unparsed tail). Next, a function `eval` (which is also user-defined) is applied to the term produced from the AST, and this whole term gets typechecked, to ensure it is valid, and that this expression is of type `M T` for some `T` (where `M` is the meta monad). Finally, the resulting term is essentially being dissected into its constructors (this is not really what happens, but almost) which describe what statements should be executed, and how potential errors should be handled.

# Namespaces and evaluation

To give a grammar, it is necessary to define all names that should be part of it into a namespace (i.e. a common prefix for a name). Then, the `seteval` statement will find **all** names in the namespace that has been given to it, and use those names to generate a grammar. Note that types are irrelevant at this point: the `seteval` command does not check if parsing anything in this grammar will actually generate valid code. This is not unsafe, as after parsing has generated a term, that term will be typechecked. This means that every error thrown by this will be thrown right after parsing, and before anything gets done in the environment itself.

# Syntax for the grammar

The grammar described by the rules has to be a LL1 grammar, which is a special type of a context free grammar. There are currently not enough checks in place to guarantee that this is actually the case. With the syntax, arbitrary CFGs can be specified. A rule consists of three parts: the namespace, a non-terminal symbol and a rule. Those three parts are separated by a `$` character. Consider for example the following:
```nsp$test$rule```
This describes a rule that parses the string `rule` in the position of a non-terminal symbol which is called `test`. The rule is considered part of the grammar if the namespace `nsp` has been passed to the `seteval` command.

To introduce a non-terminal symbol in a rule, it has to be enclosed in `_` characters. There is no syntax for introducing a non-terminal symbol, but if it is used somewhere at the right hand side of a rule, there needs to be at least one rule for that symbol available. Note that it is possible to have the empty string as the right hand side of a rule.

To enable parsing of characters that are not allowed to be part of variable names, there is a special syntax for escaping. Escaped characters are described by their names, enclosed by `=` characters (syntax to specify arbitrary code points will be available later). To parse an underscore for example, use `=underscore=`. For a full list, see <https://github.com/WhatisRT/meta-cedille/blob/master/src/InitEnv.agda>. Thus, the following are valid parsing rules:

```
nsp$test$
nsp$test$=Xi=_test_
nsp$test$_other_
nsp$other$my=space=favourite=space=character=space=is=space==tau=
```

The restriction that the grammar is LL1 means that if a non-terminal symbol `T` has to be parsed, then the rule it should be replaced with has to be uniquely determined from the first character in the string that should be parsed. This means that the following is an invalid set of rules:

```
nsp$invalid$a
nsp$invalid$ab
```

While this is valid, as the parser can look arbitrarily forward on the non-terminal symbols it would introduce:

```
nsp$valid$_int1_
nsp$valid$_int2_
nsp$int1$a
nsp$int2$b
```

To make the previous invalid grammar valid, it can be transformed to this:

```
nsp$nowvalid$a_helper_
nsp$helper$
nsp$helper$b
```

The initial non-terminal symbol that should be used for parsing is an argument to the `seteval` statement.

# The evaluator

The evaluator is a function `eval`, such that `eval ast` (where `ast` is the in-language representation of the AST) is of type `M T` for some `T`. There are three ways to create a value of type `M T`: the two monad operations for `M`, which are bound to `ε` and `μ` (`pure` and `bind` respectively), and `ξ`, which is used to execute built-in statements. `ξ` takes a term of type `init$stmt`, and returns a term of type `M init$metaResult` (which is a pair of a list of terms and a list of strings, which contains things such as normalization results and error messages). Any code that can potentially be written by hand can also be executed with `ξ`.
