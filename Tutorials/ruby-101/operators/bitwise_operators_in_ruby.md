# Bitwise Operators in Ruby

Bitwise operators perform operations on the **binary (0s and 1s) representation of numbers**.

For example:
- `5` in binary is `0101`.
- `3` in binary is `0011`.

Ruby has six main bitwise operators.

## 1. AND (`&`)

Returns `1` only when **both bits are `1`**.

```ruby
puts 5 & 3
# Output: 1
```

## 2. OR (`|`)

Returns `1` when **at least one bit is `1`**.

```ruby
puts 5 | 3
# Output: 7
```

## 3. XOR (`^`)

Returns `1` when the two bits are **different**.

```ruby
puts 5 ^ 3
# Output: 6
```

## 4. NOT (`~`)

Flips the bits: `0` becomes `1`, and `1` becomes `0`.

```ruby
puts ~5
# Output: -6
```

In Ruby, `~n` is equivalent to `-(n + 1)`.

## 5. Left Shift (`<<`)

Moves bits to the left. Each shift effectively multiplies a non-negative number by `2`.

```ruby
puts 5 << 1
# Output: 10

puts 5 << 2
# Output: 20
```

## 6. Right Shift (`>>`)

Moves bits to the right. For a non-negative number, each shift divides by `2`, rounding down.

```ruby
puts 8 >> 1
# Output: 4

puts 8 >> 2
# Output: 2
```

## Quick Summary

| Operator | Meaning | Example | Result |
|---|---|---:|---:|
| `&` | AND | `5 & 3` | `1` |
| `|` | OR | `5 | 3` | `7` |
| `^` | XOR | `5 ^ 3` | `6` |
| `~` | NOT | `~5` | `-6` |
| `<<` | Left shift | `5 << 1` | `10` |
| `>>` | Right shift | `8 >> 1` | `4` |

## Where Are Bitwise Operators Used?

- Managing user permissions.
- Working with IP addresses and networking.
- Security and cryptography.
- Controlling individual bits in hardware.

## Practice Questions

Try answering these before running the code.

**1.**
```ruby
puts 4 & 2
```

**2.**
```ruby
puts 4 | 2
```

**3.**
```ruby
puts 4 ^ 2
```

**4.**
```ruby
puts 3 << 1
```

**5.**
```ruby
puts 12 >> 2
```

**Tip:** Try converting the numbers to binary to understand how each operator works.
