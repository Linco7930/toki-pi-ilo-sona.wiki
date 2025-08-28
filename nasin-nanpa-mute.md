# Types
All values are written using standard Arabic numerals, not any of the toki pona number systems as there are too many different systems. Also as said before this is dynamically typed. Important note: literals don't need a `nanpa` preceding it, though it is an option depending on how toki pona-y you want your program to be.

## Integers
An integer is the standard 32-bit non-decimal value.

## Floats
A float is a 32-bit floating point value.

## Booleans
A Boolean is a 1-bit `lon`/`ala` value, or a 1/0 value. Defining is a bit different than the other types. It can either be defined with `nanpa 1/0`, or `lon` and `ala`, or you can define it with conditionals:

`nanpa Bool ni: 1 li sama 1 la ni li lon.`

To sum that up in english, basically instead of a value you can write `ni`, followed by your expression and `ni li lon`, or `ni li ala` if you want.

## Strings
A string is any amount of characters preceded by a `nimi`. It would look like this:

`nanpa String li nimi "ni li lon insa nimi".`