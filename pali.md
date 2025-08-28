# Functions
## Defining a function
To define a function in toki pi ilo sona, you must start by stating that it is a function, using the keyword pali. Then you assign a name, however unlike in most conventions, like camelCase, you start capitalized. This is to match proper verbs in toki pona. To signify that a function is the main function, instead of defining a name, use wawa. After that just use `li ni:` and end the function with a period, this colon and period format is how brackets work in toki pi ilo sona. However, if the function needs inputs, then before the `li ni:` you need to write `li jo e [variable 1] e [variable 2]... li ni:` You can, of course, specify as many variables as you want.
For an example, here is a little multifunction program.

```
pali Printer li jo e nanpa ToPrint li ni:
    o toki e nanpa ToPrint.
    o pana.
.

pali wawa li ni:
    o pali Printer e nimi "mi lon insa pali".
    o pana e nanpa 0.
.
```

## Calling a function
As you probably figured from the example, to call a function, type “o pali [Function Name] e [Input].” If a function does not have any input, the “e [Input]” will cause an error.
If you look back at the hello world program, you can see the two functions there did not use “pali” beforehand. This is because only user defined functions use pali, all pre-defined functions use other toki pona words.