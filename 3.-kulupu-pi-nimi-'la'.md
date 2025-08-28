# Conditionals
## la statements
If statements, or la statements in toki pi ilo sona, are probably the weirdest part I have thought of so far, as the normal if logic has to get moved around a bit or completely altered. But first, an example:

```
pali wawa li ni:
    1 li suli la 2 li lili la
        o toki e nimi "ni li ken ala lon".
    . taso ni li lon ala la
        o toki e nimi "ni li ken lon".
    .
    o pana e 0.
```
Output: "ni li ken lon"

This is a pretty simple comparison between two numbers. What the condition actually is is “if 1 > 2” which will always return false. After that we have the else statement `taso ni li lon ala la` and the previous statement will always be not true, so it goes and prints out it’s own statement.

## Conditional Expressions
Conditionals are the bizarre part I was talking about, as toki pona doesn’t have any way to compare two things directly. Instead, for greater/less than, I have opted for saying one value is big and one is small, always in that order, always right next to each other. For equality statements, you would write `[value 1] li sama [value 2]`. To combine multiple statements together either write them next to each other for an and or space them with `anu` for or. To negate the statements put an ala after the verb or `sama`.