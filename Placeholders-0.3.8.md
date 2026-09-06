# Placeholders (0.3.8+)

You can find all the placeholders in the wiki https://fishonextras.github.io/FishonMC-Extras-R-Wiki/

# FAQ
### Hiding lines
- The full text line will be hidden if one of the valid placeholders inside the text returns no information.
- You can also hide a full text line by using the `hide.line.()` function and passing a boolean as parameter.

### Formatting codes
- You can use vanilla formatting codes (Prefix is `&` not `§`) to color text. Formatting codes do not work _inside_ placeholders.
- `&#RRGGBB` also works for better customizability.

### Strings as parameters
- Place strings between `""` to notate it as a string. `e.g. "Hello World". The space between Hello and World would have been lost if it wasnt quoted.`

### Condition/Expression
- Make sure there is only 2 parameters for each condition/expression. So A is left side and B is right side, e.g. `A+B`, `A/B`, `A<B`, `A>B`