# Cedille terms

Note that parentheses around terms are never necessary, but they might help readability. Wherever a space is allowed or necessary, it is allowed to write an arbitrary amount of spaces.

Names start with letters or an underscore, and can contain any digit or the characters `$='-/` in the rest. This holds only for the parsing rule! The data structure for terms accepts any string as a name!

This is the term syntax in the initial grammar, which is also used in the `init$stmt` datatype. To find the name of the constructor of the term datatype that generates a specific term (i.e. the quoted version of that term constructor), see `src/InitEnv.agda`.

- (`term`)
- `var` (Name or DB index)
- □
- ∗
- π `term` (First projection)
- ψ `term` (Second projection)
- β `term` `term`
- δ `term` `term`
- σ `term`
- [`term` `term`] (Application)
- <`term` `term`> (Erased application)
- ρ `term` `name` . `term` `term`
- ∀ `name` : `term` `term`
- Π `name` : `term` `term`
- ι `name` : `term` `term`
- λ `name` : `term` `term`
- Λ `name` : `term` `term`
- {`term` , `term` `name` . `term`} (Pair)
- φ `term` `term` `term`
- = `term` `term`
- ω `term` (This is M t in the theory)
- μ `term` `term`
- ε `term`
- ζ `term` (This is ev t in the theory)