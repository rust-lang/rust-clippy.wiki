Welcome to the rust-clippy wiki!

Here we aim to collect further explanations on the lints clippy provides. So without further ado:

* [`bad_bit_mask`](#bad_bit_mask)
* [`ineffective_bit_mask`](#ineffective_bit_mask)
* [`linked_list`](#linked_list)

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

# `linked_list`

The message of this lint is clear. But why do we warn on using linked lists?

Gankro says:

>The TL;DR of LinkedList is that it's built on a massive amount of pointers and indirection. It wastes memory, it has terrible cache locality, and is all-around slow. RingBuf, while "only" amortized for push/pop, should be faster in the general case for almost every possible workload, and isn't even amortized at all if you can predict the capacity you need.
>
> LinkedLists are only really good if you're doing a lot of merging or splitting of lists. This is because they can just mangle some pointers instead of actually copying the data. Even if you're doing a lot of insertion in the middle of the list, RingBuf can still be better because of how expensive it is to seek to the middle of a LinkedList.
