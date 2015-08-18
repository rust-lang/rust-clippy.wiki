# `bad_bit_mask`

This lint checks for incompatible bit masks in comparisons, e.g. 
`x & 1 == 2`.

This cannot work because the bit that makes up the value *two* was zeroed out by the bit-and with *1*. So the formula for detecting if an expression of the type  `_ <bit_op> m <cmp_op> c` (where `<bit_op>`
is one of {`&`, '|'} and `<cmp_op>` is one of {`!=`, `>=`, `>`, `!=`, `>=`, `>`}) can be determined from the following table:

|Comparison  |Bit-Op|Example     |is always|Formula               |
|------------|------|------------|---------|----------------------|
|`==` or `!=`| `&`  |`x & 2 == 3`|`false`  |`c & m != c`          |
|`<`  or `>=`| `&`  |`x & 2 < 3` |`true`   |`m < c`               |
|`>`  or `<=`| `&`  |`x & 1 > 1` |`false`  |`m <= c`              |
|`==` or `!=`| `|`  |`x | 1 == 0`|`false`  |`c | m != c`          |
|`<`  or `>=`| `|`  |`x | 1 < 1` |`false`  |`m >= c`              |
|`<=` or `>` | `|`  |`x | 1 > 0` |`true`   |`m > c`               |

This code certainly does not do what it seems it should do. The only reason someone would write this intentionally is to win an underhanded Rust contest or create a test-case for this lint. Therefore this lint is `Deny` by default.

# `ineffective_bit_mask`

Not equally evil, but still a bit misleading is a variant of the above where the bit mask is ineffective. For example, `x | 1 > 2` is equal to `x > 2` for all `x`. This is only relevant with a bitwise or.

This lint is `Warn` by default.
