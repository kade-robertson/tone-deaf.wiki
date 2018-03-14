Chords are denoted in a fairly standard format, but are shortened so that a single character represents a longer 'feature' of the name:

* `maj` is denoted as `M`
* `sus` is denoted as `s`
* `add` is denoted as `^`
* `dim` is denoted as `d`
* Everything else is standard.

## A Chords (Math Operations)

| Chord         | Function      |
| ------------- |:------------- |
| `A` | Pops two values `a, b` off the stack and pushes `b + a`. |
| `As` | Pops two values `a, b` off the stack and pushes `b - a`.<sup>1</sup> |
| `Am` | Pops two values `a, b` off the stack and pushes `b * a`. |
| `Ad` | Pops two values `a, b` off the stack and pushes `b / a`. |
| `Ab` | Pops two values `a, b` off the stack and pushes `b % a`. |
| `A+` | Pops one value `a` off the stack and pushes `a ** 2`. |
| `A#` | Pops one value `a` off the stack and pushes `a ** 3`. |
| `A4` | Pops one value `a` off the stack and pushes `a ** 1/2`. |
| `A6` | Pops one value `a` off the stack and pushes `a ** 1/3`. |
| `A7` | Pops two values `a, b` off the stack and pushes `b ** a`. |
| `A9` | Pops two values `a, b` off the stack and pushes `b *** a`. (tetration) |
| `A#4` | Pops two values `a, b` off the stack and pushes `b > a`. |
| `A#7` | Pops two values `a, b` off the stack and pushes `b >= a`. |
| `A#d` | Pops one value `a` off the stack and pushes `parity(a)`. 0 is even, 1 is odd. |
| `A#m` | Pops one value `a` off the stack and pushes `is_prime(a)`. |
| `A/D` | Pops one value `a` off the stack and pushes `prime_factors(a)`. |
| `A11` | Pops three values `a, b, c` off the stack and pushes `pow(c, b, a)`. (power w/ modulus) |
| `A13` | Pops three values `a, b, c` off the stack and pushes `tetr(c, b, a)`. (tetration w/ modulus) |
| `A7+` | Pops one value `a` off the stack and pushes `a * 2`. |
| `AM7` | Pops one value `a` off the stack and pushes `a / 2`. |
| `Ab+` | Pops one value `a` off the stack and pushes `round(a)`. |
| `Ab4` | Pops one value `a` off the stack and pushes `floor(a)`. |
| `Ab7` | Pops one value `a` off the stack and pushes `ceil(a)`. |
| `Abd` | Pops two values `a, b` off the stack and pushes `b // a`. |
| `Abm` | Pops two values `a, b` off the stack and pushes `[b // a, b % a]`. (divmod) |
| `Am6` | Pops two values `a, b` off the stack and pushes `gcd(b, a)`. |
| `Am7` | Pops two values `a, b` off the stack and pushes `lcm(b, a)`. |
| `Am9` | Pops one value `a` off the stack and pushes the `a`th triangular number. |
| `A#M7` | Pops two values `a, b` off the stack and pushes `P(b, a)`. |
| `A#m7` | Pops two values `a, b` off the stack and pushes `C(b, a)`. |

## D Chords (String and List Manipulation)
| Chord         | Function      |
| ------------- |:------------- |
| `D` | Pops a list/string `s` and pushes the reverse (`s[::-1]`). |
| `D#` | Pops a list/string `s` and pushes a shuffled version (`shuffle(s)`). |
| `D#4` | Pops two integers `a, b` and one string/list `s` and pushes a sliced string (`s[b:a]`).<sup>2</sup> |
| `D#7` | Pops three integers `a, b, c` and one string/list `s` and pushes a sliced string (`s[c:b:a]`)<sup>2</sup> |
| `D#m` | Pops a list/string `s` and pushes with every other element (`s[::2]`).<sup>3</sup> |
| `D#m7` | Pops a list/string `s` and pushes with every third element (`s[::3]`).<sup>3</sup> |
| `D#M7` | Pops a list/string `s` and pushes with every fifth element (`s[::5]`).<sup>3</sup> |
| `Dm7` | Pops a list/string `s` and appends values to create a palindrome (`s + s[::-1][1:]`). |
| `Dm9` | Pops a list/string `s` and checks if it is a palindrome or not. |

## E Chords (I/O and Stack Manipulation)

| Chord         | Function      |
| ------------- |:------------- |
| `E` | Takes user input and evaluates. |
| `Em` | Takes user input as a string. |
| `E5` | Reads all data from STDIN and splits by newlines. |
| `E6` | Reads all data from STDIN and splits by spaces. |
| `E7` | Pop 1, Reads all data from STDIN and splits by the delimiter that was popped. |
| `E9` | Reads all data from STDIN and splits by commas. |
| `Es` | Pop 2, and push in reverse order (swap). |
| `Em6` | Pop 1 and discard it. |
| `Em7` | Pop 1 and push twice (duplicate). |
| `EM7` | Pop 1 and push thrice (triplicate). |
| `E11` | Rotate the entire stack by one place right. |
| `Es4` | Rotate the entire stack by one place left. |
| `E7#9` | Reverse the entire stack. |
| `E75b` | Shuffle the entire stack. |
| `E7b9` | Pop 3, and push in reverse order (swap first and third). |
| `Eb^9` | Pop the item beneath the top stack item. |
| `Em^9` | Pop the two item beneath the top stack item. |
| `Ems4` | Sort the entire stack. |
| `Em/B` | Sort the stack in descending order. |
| `Em/D` | Pop 4, and push like 1, 3, 2, 4 (swap first and fourth). |

### Footnotes

<sup>1 - Note that due to Python overloading this also works for set differences.</sup>

<sup>2 - If the ending index is 0 then it is replaced with the length of the string. If the starting index is 0 no modifications are made. If the skip value is 0 it will be reset to 1.</sup>

<sup>3 - All of these will optionally allow an integer to be provided first. If the first thing popped is an integer, it will pop a list/string after and perform the described action, but the popped integer acts as the starting index.</sup>