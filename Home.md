Welcome to the tone-deaf wiki!

# Functions

Look at the [Function Documentation](https://github.com/kade-robertson/tone-deaf/wiki/Function-Documentation) page.

# Inline Data

As opposed to relying on user input for every value, numbers and strings can be written inline to make creating an initial state or embedding constants easier.

For numbers, as long as it can be casted to using Python 3's `int()` or `float()` methods, it can be read.
```
td> 1 2 3 Am Am
[6]
td> quit
```
For strings, because of how the tokens are read, the first part of your string must start with a `|` and the last part must end with a `|`. If there is no closing `|`, the string will be read until the end of "input" (end of line in REPL, end of file in regular files). If the token has a `|` in the middle it does not need to be escaped and will be included i n the final string. If the token has a `|` at the end, it can be escaped with a backslash, like `\|`.
```
td> |example|
["example"]
td> |will read till end of line
["example" "will read till end of line"]
td> |have it in mid|dle of string|
["example" "will read till end of line" "have it in mid|dle of string"]
td> |and end of token\| works|
["example" "will read till end of line" "have it in mid|dle of string" "and end of token| works"]
td> quit
```