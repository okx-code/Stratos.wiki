| Token | Type    | Description                                                                                                                                                         | Name    |
|-------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| `{`   | monad   | Takes an argument from the implicit argument stack, returns it, and adds it back to the implicit argument stack.                                                    | copy.   |
| `I`   | nilad   | Returns a line of input                                                                                                                                             | in.     |
| `⁰`   | nilad   | Returns the first element in the implicit argument stack, or a line of input if there is none.                                                                      | fin.    |
| `/`   | dyad    | Divide.                                                                                                                                                             | div.    |
| `+`   | dyad    | Add, or concatenate if not possible.                                                                                                                                | add.    |
| `=`   | dyad    | Check for equality                                                                                                                                                  | eq.     |
| `@`   | dyad    | Get the <right hand arg> element of the <left hand arg> array                                                                                                       | nth.    |
| `r`   | dyad    | Get the array named <right hand arg> in the <left hand arg> JSON object                                                                                             | arr.    |
| `f`   | monad   | Get the contents of the URL                                                                                                                                         | fetch.    |
| `>`   | monad   | Append the tail of the string to itself                                                                                                                             | ext.    |
| `s`   | dyad    | Get the string named <right hand arg> in the JSON object <left hand arg>                                                                                            | getstr. |
| `c`   | monad   | Encode the URL                                                                                                                                                      | enc.    |
| `i`   | control | If <left hand arg> is `true` or `1`, run <right hand arg>. If there is an `e` in <right hand arg>, and the previous test failed, run everything after that instead. | if.     |
| `"`   | special | Take everything until the next `"` and use that as a string. | str. |

Compression only works within strings (double quotes).

In strings, a `%` is replaced by a line of input.

| Short form | Long form               |
|------------|-------------------------|
| `⁰`        | `count`                 |
| `¹`        | `api.stackexchange.com/` |
| `²`        | `?site=codegolf`        |
| `³`        | `display`               |
| `⁴`        | `name`                  |
| `⁵`        | `question`              |
| `⁶`        | Literal `%`             |
| `⁷`        | `item`                  |
| `⁸`        | `user`                  |
| `⁹`        | `id`                    |