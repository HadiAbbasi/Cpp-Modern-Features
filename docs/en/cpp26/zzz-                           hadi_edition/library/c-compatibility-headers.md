<div align="center">

[🇺🇸 English](./c-compatibility-headers.md) | [🇮🇷 فارسی](../../fa/cpp26/c-compatibility-headers.md)

</div>

---

# **C Compatibility in C++26: An Overview of `<stdbit.h>` and `<stdckdint.h>`**

## **Introduction**

The C++26 standard has incorporated two important headers from the C23 standard into the C++ standard library:

- `<stdbit.h>` for common bit operations and processing the binary representation of numbers.
- `<stdckdint.h>` for integer arithmetic operations with Integer Overflow detection.

The primary goal of this change is to improve compatibility between C and C++ code and provide standard APIs for operations that previously were commonly implemented using Compiler Intrinsics, compiler-specific functions, or custom implementations.

It is important to note that these two headers are not designed exclusively for C programmers; they also provide standard interfaces in C++26.

The standardization proposal for these features was presented in **P3370R1: Add new library headers from C23**.

This proposal has two key aspects:

- **Interoperability:** Improving the ability to reuse code shared between C and C++.
- **C++ Interface:** Using Function Templates instead of C's Type-generic Macros while preserving the function names and calling conventions.

The primary source for these changes is [P3370R1 – Add new library headers from C23](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3370r1.html).

## **Introducing the P3370R1 Standardization Proposal**

P3370R1 was authored by Jens Maurer and presented in October 2024.

The proposal adds two C23 standard headers to C++:

| Header | Purpose | Original Standard |
| --- | --- | --- |
| `<stdbit.h>` | Bit Manipulation operations | C23 |
| `<stdckdint.h>` | Checked Integer Arithmetic | C23 |

One important aspect of this proposal is that it does not introduce new headers with a `c` prefix.

For example, unlike many C headers that have corresponding C++ headers with names such as `<cstdint>`, no headers named as follows are provided for these two headers:

```cpp
<cstdbit>
<cstdckdint>
```

Instead, the original C header names are retained.

The reason for this decision is the compatibility-oriented nature of these features and the effort to improve interoperability between the two languages.

The proposal also makes it possible to use these declarations through the `std.compat` Named Module.

Another point is that this proposal does not intend to replace APIs designed specifically for the C++ style. Its goal is to provide a C-like interface that makes code sharing easier.

## **Introducing the Bit Operations Header: `<stdbit.h>`**

### **Why Was stdbit.h Introduced?**

Bit Manipulation is an important part of systems programming, low-level algorithms, data processing, and the design of efficient data structures.

For example, consider the following tasks:

- Counting the number of bits in a number whose value is `1`.
- Finding the number of leading zeros in a number.
- Counting the trailing zeros in a number.
- Finding the first zero or one bit from a specified side.
- Checking whether a number is an integer power of 2.
- Finding the greatest power of 2 less than or equal to a number.
- Calculating the smallest power of 2 greater than or equal to a number.

Before the standard C23 features were introduced, programmers commonly used manual techniques, Compiler Intrinsics, or compiler-specific features to perform these operations.

The new `<stdbit.h>` header provides a set of standard operations for this purpose.

### **Introducing the stdc Function Family**

The functions in this header can be divided into several main groups.

| Group | Functions |
| --- | --- |
| Counting consecutive zeros and ones | `stdc_leading_zeros`, `stdc_leading_ones`, `stdc_trailing_zeros`, `stdc_trailing_ones` |
| Finding the first bit | `stdc_first_leading_zero`, `stdc_first_leading_one`, `stdc_first_trailing_zero`, `stdc_first_trailing_one` |
| Counting all bits | `stdc_count_zeros`, `stdc_count_ones` |
| Checking for a power of 2 | `stdc_has_single_bit` |
| Calculating Bit Width | `stdc_bit_width` |
| Calculating the lower power of 2 | `stdc_bit_floor` |
| Calculating the upper power of 2 | `stdc_bit_ceil` |

This header also provides three macros for detecting Endianness, which will be discussed later.

### **Counting Leading and Trailing Zeros and Ones**

The four important functions in this group are:

| Function | Purpose |
| --- | --- |
| `stdc_leading_zeros` | Counts consecutive zeros from the Most Significant Bit side. |
| `stdc_leading_ones` | Counts consecutive ones from the Most Significant Bit side. |
| `stdc_trailing_zeros` | Counts consecutive zeros from the Least Significant Bit side. |
| `stdc_trailing_ones` | Counts consecutive ones from the Least Significant Bit side. |

For a better understanding, consider the following value as a 16-bit number:

```plaintext
00001111 00110000
```

The results are as follows:

- The number of Leading Zeros is 4.
- The number of Leading Ones is 0.
- The number of Trailing Zeros is 4.
- The number of Trailing Ones is 0.

Example:

```cpp
#include <iostream>
#include <stdbit.h>
#include <cstdint>

int main() {
    std::uint16_t value = 0b0000111100110000;

    std::cout << stdc_leading_zeros(value) << '\n';
    std::cout << stdc_leading_ones(value) << '\n';

    std::cout << stdc_trailing_zeros(value) << '\n';
    std::cout << stdc_trailing_ones(value) << '\n';
}
```

Output:

```plaintext
4
0
4
0
```

An important point is that the number of bits examined depends on the input Type.

For example, if the value above were of type `std::uint32_t` instead of `std::uint16_t`, the number of Leading Zeros would be 20.

Therefore, these functions do not simply examine the binary representation of the value; the width of the input Type also affects the result.

### **Finding the First Zero or One Bit**

Four other functions are available to find the position of the first bit with a specified value:

| Function | Purpose |
| --- | --- |
| `stdc_first_leading_zero` | Finds the first zero from the MSB side. |
| `stdc_first_leading_one` | Finds the first one from the MSB side. |
| `stdc_first_trailing_zero` | Finds the first zero from the LSB side. |
| `stdc_first_trailing_one` | Finds the first one from the LSB side. |

The difference between these functions and the previous ones is that they return the position of the first matching bit instead of counting consecutive bits.

For example, consider the following 8-bit value:

```plaintext
00101100
```

If we number the bits from left to right, starting at 1:

- The first zero is at position 1.
- The first one is at position 3.

From the right side:

- The first zero is at position 1.
- The first one is at position 3.

A very important point is that these functions use 1-based indexing.

Therefore:

- A return value of 1 means that the requested bit is at the first position.
- A return value of 2 means that the requested bit is at the second position.
- A return value of zero means that no matching bit was found.

This behavior differs from many common Bit Manipulation functions, which use zero-based indexing.

Example:

```cpp
#include <iostream>
#include <stdbit.h>
#include <cstdint>

int main() {
    std::uint8_t value = 0b00101100;

    std::cout << stdc_first_leading_zero(value) << '\n';
    std::cout << stdc_first_leading_one(value) << '\n';

    std::cout << stdc_first_trailing_zero(value) << '\n';
    std::cout << stdc_first_trailing_one(value) << '\n';
}
```

Output:

```plaintext
1
3
1
3
```

This family of functions is useful for Bitmap management, allocating free bits, resource management, and data structures based on Bit Fields.

### **Counting All Zeros and Ones**

Two other functions are provided to count all zero and one bits in the input value:

| Function | Purpose |
| --- | --- |
| `stdc_count_zeros` | Counts all zero bits. |
| `stdc_count_ones` | Counts all one bits. |

For example:

```cpp
#include <iostream>
#include <stdbit.h>
#include <cstdint>

int main() {
    std::uint8_t value = 0b10110100;

    std::cout << stdc_count_ones(value) << '\n';
    std::cout << stdc_count_zeros(value) << '\n';
}
```

Output:

```plaintext
4
4
```

This operation is useful in algorithms such as Population Count, Bitmask processing, binary data analysis, and Bitmap-related calculations.

### **Checking Whether a Number Is a Power of 2**

The `stdc_has_single_bit` function determines whether a number is an integer power of 2.

For example:

```plaintext
1  = 2^0
2  = 2^1
4  = 2^2
8  = 2^3
16 = 2^4
```

All these numbers have exactly one bit whose value is `1`.

In contrast:

```plaintext
6  = 00000110
10 = 00001010
12 = 00001100
```

These numbers have more than one bit whose value is `1`.

Example:

```cpp
#include <iostream>
#include <stdbit.h>

int main() {
    std::cout << stdc_has_single_bit(8u) << '\n';
    std::cout << stdc_has_single_bit(10u) << '\n';
    std::cout << stdc_has_single_bit(16u) << '\n';
    std::cout << stdc_has_single_bit(0u) << '\n';
}
```

Output:

```plaintext
1
0
1
0
```

Note that zero is not considered an integer power of 2.

This function is widely used when checking Buffer sizes, Hash Table capacities, memory management, and data structures that require power-of-2 sizes.

### **Calculating Bit Width**

The `stdc_bit_width` function calculates the minimum number of bits required to represent an unsigned number.

For example:

| Value | Binary Representation | Bit Width |
| --- | --- | --- |
| 0 | `00000000` | 0 |
| 1 | `00000001` | 1 |
| 2 | `00000010` | 2 |
| 7 | `00000111` | 3 |
| 8 | `00001000` | 4 |
| 15 | `00001111` | 4 |
| 16 | `00010000` | 5 |

Example:

```cpp
#include <iostream>
#include <stdbit.h>

int main() {
    std::cout << stdc_bit_width(0u) << '\n';
    std::cout << stdc_bit_width(1u) << '\n';
    std::cout << stdc_bit_width(8u) << '\n';
    std::cout << stdc_bit_width(255u) << '\n';
}
```

Output:

```plaintext
0
1
4
8
```

Mathematically, for positive values, this function can be expressed as:

\[ \operatorname{bit\_width}(x)=\lfloor \log_2(x)\rfloor+1 \]

For zero, the result is zero.

This function is useful in designing compression algorithms, calculating Bit Field sizes, and determining the number of bits required to store a value.

### **Calculating the Greatest Power of 2 Less Than or Equal to a Number**

The `stdc_bit_floor` function finds the greatest integer power of 2 that is not greater than the input value.

For example:

| Input | Output |
| --- | --- |
| 1 | 1 |
| 2 | 2 |
| 3 | 2 |
| 5 | 4 |
| 9 | 8 |
| 15 | 8 |
| 16 | 16 |
| 19 | 16 |

Example:

```cpp
#include <iostream>
#include <stdbit.h>

int main() {
    std::cout << stdc_bit_floor(19u) << '\n';
    std::cout << stdc_bit_floor(32u) << '\n';
    std::cout << stdc_bit_floor(100u) << '\n';
}
```

Output:

```plaintext
16
32
64
```

If the input value is zero, the output is also zero.

This function is useful for dividing resources into power-of-2 blocks and in some memory management algorithms.

### **Calculating the Smallest Power of 2 Greater Than or Equal to a Number**

The `stdc_bit_ceil` function finds the smallest integer power of 2 that is not less than the input value.

For example:

| Input | Output |
| --- | --- |
| 0 | 1 |
| 1 | 1 |
| 2 | 2 |
| 3 | 4 |
| 5 | 8 |
| 9 | 16 |
| 15 | 16 |
| 16 | 16 |
| 19 | 32 |

Example:

```cpp
#include <iostream>
#include <stdbit.h>

int main() {
    std::cout << stdc_bit_ceil(19u) << '\n';
    std::cout << stdc_bit_ceil(32u) << '\n';
    std::cout << stdc_bit_ceil(100u) << '\n';
}
```

Output:

```plaintext
32
32
128
```

This function is useful for determining the initial capacity of Containers, Buffer sizes, and data structures that require power-of-2 capacities.

**Important note about Overflow:** Unlike some arithmetic functions, the final C23 standard specifies that zero is returned if the smallest required power of 2 cannot be represented in the output Type.

Therefore, zero can have two different meanings:

- The input was zero, in which case the output is not zero; in fact, `stdc_bit_ceil(0)` equals 1.
- The calculation could not be represented, and the function returned zero.

As a result, if zero is an invalid result for your use case, you should handle this situation separately.

## **Understanding Type Behavior in stdbit.h**

### **Using Function Templates**

In C, the functions in this header are provided as Type-generic Function Macros.

This feature allows a single function name to work with different Types.

However, in C++26, the public interface consists of Function Templates that deduce the input Type from the argument.

For example:

```cpp
#include <stdbit.h>
#include <cstdint>

int main() {
    std::uint8_t a = 1;
    std::uint16_t b = 1;
    std::uint32_t c = 1;
    std::uint64_t d = 1;

    auto r1 = stdc_leading_zeros(a);
    auto r2 = stdc_leading_zeros(b);
    auto r3 = stdc_leading_zeros(c);
    auto r4 = stdc_leading_zeros(d);
}
```

Results:

```plaintext
uint8_t  -> 7
uint16_t -> 15
uint32_t -> 31
uint64_t -> 63
```

This behavior shows that the width of the input Type is preserved.

For example, the value one in an 8-bit variable has seven leading zeros, whereas the same value in a 64-bit variable has 63 leading zeros.

Another important point is that the Return Type of some Function Templates is an Unsigned Integer Type of an appropriate size, with the exact Type determined by the implementation.

In contrast, the suffixed versions have a specified Return Type.

### **Functions with Type Suffixes**

In addition to Function Templates, suffixed versions are also available.

For example:

| Suffix | Input Type |
| --- | --- |
| `_uc` | `unsigned char` |
| `_us` | `unsigned short` |
| `_ui` | `unsigned int` |
| `_ul` | `unsigned long int` |
| `_ull` | `unsigned long long int` |

Example:

```cpp
#include <iostream>
#include <stdbit.h>

int main() {
    std::cout << stdc_leading_zeros_uc(1) << '\n';
    std::cout << stdc_leading_zeros_ui(1) << '\n';
    std::cout << stdc_leading_zeros_ull(1) << '\n';
}
```

The output depends on the widths of the specified Types.

In this case, the function parameter Type is determined by the suffix, and the argument value is converted to that Type.

This is useful in code that requires a specific data width.

### **Restrictions on Input Types**

In the Template version of this header, the `T` parameter must be an Unsigned Integer Type.

Therefore, the following Types are not permitted for these Function Templates:

- Signed Integer Types such as `int`.
- The `bool` Type.
- Character Types such as `char` and `wchar_t`.
- Enum Types.

In contrast, standard Unsigned Integer Types and Extended Unsigned Integer Types can be used.

For example:

```cpp
#include <stdbit.h>

int main() {
    unsigned int value = 100;

    auto result = stdc_count_ones(value);
}
```

Using a Signed Type with this family of functions does not satisfy the standard's requirements.

Another point is that, for suffixed functions, the input Type is specified in advance and the argument is converted to that Type.

Therefore, the two approaches are not identical in terms of Type Deduction.

## **Checking Endianness in stdbit.h**

Another feature of this header is the provision of macros for identifying the byte order used to represent multibyte data.

The three main macros are:

```cpp
__STDC_ENDIAN_LITTLE__
__STDC_ENDIAN_BIG__
__STDC_ENDIAN_NATIVE__
```

These macros provide information about Endianness.

### **The Concept of Endianness**

Suppose we have a 32-bit number:

```plaintext
0x12345678
```

This number consists of four Bytes:

```plaintext
12 34 56 78
```

On a Little Endian architecture, the least significant Byte is stored at the lower memory address:

```plaintext
78 56 34 12
```

On a Big Endian architecture, the most significant Byte is stored at the lower address:

```plaintext
12 34 56 78
```

### **Using the Endianness Macros**

These macros are useful in programs that work with binary data, Network Protocols, binary files, and communication between different architectures.

Example:

```cpp
#include <iostream>
#include <stdbit.h>

int main() {
    if (__STDC_ENDIAN_NATIVE__ == __STDC_ENDIAN_LITTLE__) {
        std::cout << "Little Endian\n";
    }
    else if (__STDC_ENDIAN_NATIVE__ == __STDC_ENDIAN_BIG__) {
        std::cout << "Big Endian\n";
    }
}
```

An important point is that these macros detect Byte Ordering, not the order of bits within a Byte.

Also, this feature does not mean that data is automatically converted to the Endianness required by a protocol or file.

To convert Byte Order, you still need to use an appropriate method, such as the `std::byteswap` function provided in the `<bit>` header since C++23.

## **Rotation and Related Bit Operations**

One important point about `<stdbit.h>` is that, contrary to what one might expect, this header does not cover every possible operation on bits.

In particular, it does not define separate functions for Bit Rotation.

To perform Rotation in C++, you should use the standard `<bit>` header and the following functions:

- `std::rotl` for rotating bits to the left.
- `std::rotr` for rotating bits to the right.

These functions have been available since C++20.

Example:

```cpp
#include <iostream>
#include <bit>
#include <cstdint>

int main() {
    std::uint8_t value = 0b10000001;

    auto left = std::rotl(value, 1);
    auto right = std::rotr(value, 1);

    std::cout << static_cast<int>(left) << '\n';
    std::cout << static_cast<int>(right) << '\n';
}
```

Output:

```plaintext
3
192
```

In a Rotation operation, a bit that leaves one side re-enters from the other side.

For this reason, Rotation differs from an ordinary Shift.

For example:

```plaintext
Original:  10000001

Rotate Left:
           00000011

Rotate Right:
           11000000
```

### **The Difference Between Rotation and Shift**

In an ordinary Shift, bits that move outside the range are discarded, and new bits enter from the other side.

In Rotation, however, the bits that leave the range re-enter from the opposite side.

This operation is used in Cryptography algorithms, Hash Functions, binary data processing, and some compression algorithms.

Therefore, you do not need a manual implementation or Compiler Intrinsics to perform Rotation in C++.

## **Introducing the Safe Integer Arithmetic Header: `<stdckdint.h>`**

### **The Integer Overflow Problem**

One of the important problems in C++ programming is Integer Overflow.

Suppose we have an `int` variable and want to add two numbers:

```cpp
int a = 2147483647;
int b = 1;

int result = a + b;
```

On implementations where `int` has the common 32-bit range, the value `2147483647` is the largest value representable by this Type.

Therefore, adding one to this value causes Overflow.

In C++, Overflow in Signed Integer arithmetic results in Undefined Behavior.

For Unsigned Integer types, however, arithmetic is performed modulo the type's range.

This distinction is very important because Overflow in real-world programs can cause problems such as:

- Allocating an incorrect amount of memory.
- Calculating an incorrect Buffer size.
- Errors in numerical calculations.
- Security vulnerabilities.
- Accessing elements outside array bounds.
- Producing unexpected results in algorithms.

To prevent these problems, C23 introduced a new header named `<stdckdint.h>`, which is also available in C++26.

### **Introducing ckd_add, ckd_sub, and ckd_mul**

This header provides three main functions:

| Function | Operation |
| --- | --- |
| `ckd_add` | Addition with Overflow detection |
| `ckd_sub` | Subtraction with Overflow detection |
| `ckd_mul` | Multiplication with Overflow detection |

These functions store the operation's result in an output variable and use their return value to indicate whether the mathematical result was representable in the output Type.

### **How ckd_add Works**

The `ckd_add` function adds two values and stores the result in the variable whose address is passed to the function.

General form:

```cpp
ckd_add(&result, a, b);
```

Parameters:

- `result`: The address of the variable in which the result is stored.
- `a`: The first operand.
- `b`: The second operand.

Return value:

- `false`: The result is representable in the output Type without Overflow.
- `true`: The result is not representable in the output Type, and Overflow has occurred.

Example:

```cpp
#include <iostream>
#include <stdckdint.h>
#include <limits>

int main() {
    int a = 100;
    int b = 200;
    int result = 0;

    bool overflow = ckd_add(&result, a, b);

    std::cout << result << '\n';
    std::cout << overflow << '\n';

    int max = std::numeric_limits<int>::max();

    overflow = ckd_add(&result, max, 1);

    std::cout << result << '\n';
    std::cout << overflow << '\n';
}
```

Output:

```plaintext
300
0
-2147483648
1
```

An important point is that the output variable receives a defined value even when Overflow occurs.

This value is the result of the mathematical operation after conversion to the output Type and application of the Wraparound behavior defined for this operation.

Therefore, contrary to what one might expect, the function does not necessarily preserve the previous value of the output variable when Overflow occurs.

Also, a return value of `true` does not mean that the operation is invalid or that no result was produced. It indicates that the mathematical result could not be represented in the destination Type.

### **How ckd_sub Works**

The `ckd_sub` function is used to perform subtraction with Overflow detection.

General form:

```cpp
ckd_sub(&result, a, b);
```

The intended mathematical operation is:

```plaintext
result = a - b
```

Example:

```cpp
#include <iostream>
#include <stdckdint.h>
#include <limits>

int main() {
    int a = 100;
    int b = 50;
    int result = 0;

    bool overflow = ckd_sub(&result, a, b);

    std::cout << result << '\n';
    std::cout << overflow << '\n';

    int min = std::numeric_limits<int>::min();

    overflow = ckd_sub(&result, min, 1);

    std::cout << result << '\n';
    std::cout << overflow << '\n';
}
```

Output:

```plaintext
50
0
2147483647
1
```

In the second example, subtracting one from the smallest value representable by `int` causes Overflow.

### **How ckd_mul Works**

The `ckd_mul` function is designed to perform multiplication with Overflow detection.

General form:

```cpp
ckd_mul(&result, a, b);
```

Mathematical operation:

```plaintext
result = a * b
```

Example:

```cpp
#include <iostream>
#include <stdckdint.h>
#include <limits>

int main() {
    int a = 100;
    int b = 20;
    int result = 0;

    bool overflow = ckd_mul(&result, a, b);

    std::cout << result << '\n';
    std::cout << overflow << '\n';

    int max = std::numeric_limits<int>::max();

    overflow = ckd_mul(&result, max, 2);

    std::cout << result << '\n';
    std::cout << overflow << '\n';
}
```

Output:

```plaintext
2000
0
-2
1
```

In the second example, the mathematical result cannot be represented within the range of `int`, and the function reports the occurrence of Overflow.

## **Understanding the Internal Mechanism of Checked Arithmetic**

### **The Difference Between Ordinary Arithmetic and Checked Arithmetic**

One of the most important features of `<stdckdint.h>` is that its operations are defined so that Overflow in intermediate calculations does not cause Undefined Behavior.

In fact, the standard specifies that the operation is performed as if the operands were represented in a Signed Integer type with an unlimited range, and the mathematical result were then converted to the output Type.

In simpler terms, the actual mathematical result is considered first, and then it is checked whether that result can be represented in the destination Type.

For example:

```cpp
int a = 100000;
int b = 100000;
int result = 0;

bool overflow = ckd_mul(&result, a, b);
```

Mathematical result:

```plaintext
100000 * 100000 = 10000000000
```

However, this value cannot be represented by an ordinary 32-bit `int`.

The `ckd_mul` function detects this and returns `true`.

An important point is that Overflow detection is based on the range of the destination Type, not merely on the ranges of the operand Types.

### **The Difference Between the Stored Result and the Mathematical Result**

One important point to understand is how the function behaves when Overflow occurs.

Suppose we want to store the following two values in an 8-bit unsigned variable:

```plaintext
250 + 10 = 260
```

The value 260 cannot be represented by `std::uint8_t`.

Therefore, when `ckd_add` is called:

- The return value is `true`.
- The stored result is 4.

This is because 260 becomes 4 after Wraparound at an 8-bit width.

Example:

```cpp
#include <iostream>
#include <cstdint>
#include <stdckdint.h>

int main() {
    std::uint8_t a = 250;
    std::uint8_t b = 10;
    std::uint8_t result = 0;

    bool overflow = ckd_add(&result, a, b);

    std::cout << static_cast<int>(result) << '\n';
    std::cout << overflow << '\n';
}
```

Output:

```plaintext
4
1
```

This behavior is important for all three functions: `ckd_add`, `ckd_sub`, and `ckd_mul`.

Therefore, if Overflow occurs, you should not use the stored result without checking the return value.

### **Using Different Types**

One important feature of these functions is that different Types can be used for the three parameters.

For example, the two operands can have different Types, while the result is stored in a variable of another Type.

```cpp
#include <iostream>
#include <cstdint>
#include <stdckdint.h>

int main() {
    std::uint16_t a = 1000;
    std::uint32_t b = 2000;
    std::uint32_t result = 0;

    bool overflow = ckd_add(&result, a, b);

    std::cout << result << '\n';
    std::cout << overflow << '\n';
}
```

Output:

```plaintext
3000
0
```

In this example:

- The first operand is of type `std::uint16_t`.
- The second operand is of type `std::uint32_t`.
- The output variable is of type `std::uint32_t`.

This feature allows the programmer to choose the output Type independently of the operand Types.

An important point is that the final conversion to the output Type is part of the Checked Arithmetic logic. Therefore, we should not assume that the operands are first converted to a common Type according to the Usual Arithmetic Conversions and then processed using an ordinary arithmetic operation.

### **Restrictions on Supported Types**

In C++26, all three Types must be Signed or Unsigned Integer Types and must not be `const` or `volatile`.

Therefore:

- Using `int` is permitted.
- Using `unsigned int` is permitted.
- Using `long long` is permitted.
- Using fixed-width standard Integer Types such as `std::int64_t` is permitted, provided they are defined by the implementation.
- Using `float` and `double` is not permitted.
- Using `bool` is not permitted.
- Using an Enum is not permitted.

Also, the first parameter must be the address of a modifiable variable.

For example:

```cpp
const int result = 0;

// Invalid: result is const.
ckd_add(&result, 10, 20);
```

This code does not meet the standard's requirements.

### **A Note About the Output Parameter**

Unlike some C++ APIs that return a result through a Return Value or `std::optional`, Checked Arithmetic functions use an Output Parameter.

This design remains faithful to C23 and makes it possible to use a similar interface in both languages.

It also allows the programmer to choose the output Type independently of the operands.

## **Understanding the Difference Between Checked Arithmetic and Saturation Arithmetic**

One important topic in designing numerical systems is the difference between Checked Arithmetic and Saturation Arithmetic.

These two concepts may look similar at first, but they have different goals.

### **The Concept of Checked Arithmetic**

In Checked Arithmetic, the operation is performed and, if the result falls outside the range of the destination Type, the occurrence of Overflow is reported.

For example, suppose the largest value representable by a Type is 1000.

If the following operation is performed:

```plaintext
900 + 200 = 1100
```

The mathematical result is outside the destination range.

With Checked Arithmetic:

- Overflow is reported.
- The converted result is stored in the output variable.
- The programmer is responsible for deciding how to handle the Overflow.

### **The Concept of Saturation Arithmetic**

In Saturation Arithmetic, if the result falls outside the Type's range, it is limited to the nearest representable value.

For example, suppose a Type has the following range:

```plaintext
0 to 1000
```

The results of operations will be as follows:

| Operation | Mathematical Result | Saturated Result |
| --- | --- | --- |
| 100 + 200 | 300 | 300 |
| 900 + 200 | 1100 | 1000 |
| 100 - 200 | -100 | 0 |

In this approach, instead of reporting Overflow, the result is restricted to the permitted range.

### **Saturation Arithmetic Features in C++26**

The C++26 standard provides Saturation Arithmetic features in the `<numeric>` header.

An important point is that the final names of the functions in this family changed during the standardization process.

The final names are:

| Function | Purpose |
| --- | --- |
| `std::saturating_add` | Addition with Saturation |
| `std::saturating_sub` | Subtraction with Saturation |
| `std::saturating_mul` | Multiplication with Saturation |
| `std::saturating_div` | Division with Saturation |
| `std::saturating_cast` | Conversion with limiting to the destination range |

The original names of these functions were `add_sat`, `sub_sat`, `mul_sat`, `div_sat`, and `saturate_cast`; however, their names were changed according to proposal P4052R0.

For more information, you can read [P4052R0 – Renaming saturation arithmetic functions](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4052r0.html).

Example:

```cpp
#include <iostream>
#include <numeric>
#include <limits>

int main() {
    int max = std::numeric_limits<int>::max();

    int result = std::saturating_add(max, 100);

    std::cout << result << '\n';
}
```

In this example, instead of causing Overflow, the largest value representable by `int` is returned.

### **Checked vs. Saturation**

| Feature | Checked Arithmetic | Saturation Arithmetic |
| --- | --- | --- |
| Goal | Detect Overflow | Prevent the result from leaving the permitted range |
| Behavior on Overflow | Reports Overflow | Limits the result |
| Preserving the mathematical result | Reports that the result is outside the range | Limits the result to the nearest boundary |
| Error handling decision | Left to the programmer | Performed by the operation itself |
| Header | `<stdckdint.h>` | `<numeric>` |
| Use cases | Sensitive calculations, size management, and security | Signal processing, graphics, and calculations with fixed ranges |

Choosing between these two approaches depends on the needs of the program.

If detecting Overflow and deciding whether to continue the operation are important, Checked Arithmetic is a suitable choice.

However, if the goal is to prevent the result from leaving the permitted range and limiting the result is the expected behavior of the program, Saturation Arithmetic is more appropriate.

### **The Difference Between Saturation and Clamp**

Another point is that Saturation Arithmetic should not be considered equivalent to `std::clamp`.

The `std::clamp` function limits a value to a specified range, whereas Saturation Arithmetic performs an arithmetic operation while taking the destination Type's range into account.

For example:

```cpp
std::clamp(value, minimum, maximum);
```

In contrast:

```cpp
std::saturating_add(a, b);
```

The first limits an existing value, while the second performs an arithmetic operation and limits its result.

## **Comparing stdbit.h with the Standard Header `<bit>`**

In C++20, the standard `<bit>` header provides a collection of functions for working with bits. In C++26, `<stdbit.h>` has also been added to the standard library to improve compatibility with the features of the C23 standard.

These two headers have considerable overlap in their capabilities, but they are not identical. Their most important differences concern function naming, usage, unique features, and design goals.

### **Functions Shared by Both Headers**

The following table shows the main equivalents in the two headers:

| Operation | `<bit>` Header | `<stdbit.h>` Header |
| --- | --- | --- |
| Count leading zeros | `std::countl_zero` | `stdc_leading_zeros` |
| Count leading ones | `std::countl_one` | `stdc_leading_ones` |
| Count trailing zeros | `std::countr_zero` | `stdc_trailing_zeros` |
| Count trailing ones | `std::countr_one` | `stdc_trailing_ones` |
| Count one bits | `std::popcount` | `stdc_count_ones` |
| Check whether a value has a single bit set | `std::has_single_bit` | `stdc_has_single_bit` |
| Calculate bit width | `std::bit_width` | `stdc_bit_width` |
| Greatest power of two less than or equal to a value | `std::bit_floor` | `stdc_bit_floor` |
| Smallest power of two greater than or equal to a value | `std::bit_ceil` | `stdc_bit_ceil` |

For example, suppose we want to count the one bits in the following binary value:

```plaintext
0000 0000 0000 0000 0000 0000 0000 1011
```

We can use the corresponding function from either header:

```cpp
#include <bit>
#include <stdbit.h>
#include <cstdint>

int main()
{
    std::uint32_t value = 0b1011;

    auto count1 = std::popcount(value);
    auto count2 = stdc_count_ones(value);
}
```

Both functions return `3`, because the binary representation of the number `11` contains three one bits.

### **Differences in Bit-Counting Functions**

The zero- and one-counting functions in both headers behave similarly.

For example, `std::countl_zero` counts zero bits from the left side of the binary representation, whereas `std::countr_zero` starts from the right side.

```cpp
#include <bit>
#include <cstdint>
#include <iostream>

int main()
{
    std::uint8_t value = 0b00010000;

    std::cout << std::countl_zero(value) << '\n';
    std::cout << std::countr_zero(value) << '\n';
}
```

Output:

```plaintext
3
4
```

Note that the number of bits is calculated according to the width of the data Type. In this example, `std::uint8_t` has 8 bits.

The same logic applies to the corresponding functions in `<stdbit.h>`.

### **An Important Difference: First-Bit Search Functions**

One unique feature of `<stdbit.h>` is the availability of functions that find the position of the first zero or one bit.

These functions do not have direct equivalents in `<bit>`:

| Function | Behavior |
| --- | --- |
| `stdc_first_leading_zero` | Position of the first zero bit from the left |
| `stdc_first_leading_one` | Position of the first one bit from the left |
| `stdc_first_trailing_zero` | Position of the first zero bit from the right |
| `stdc_first_trailing_one` | Position of the first one bit from the right |

An important point is that bit positions in these functions start at `1`, not `0`.

For example:

```plaintext
Binary:  00101000
Index:   12345678
```

In this example:

- The first one bit from the left is at position `3`.
- The first one bit from the right is at position `4`.
- The first zero bit from the right is at position `1`.

If the requested bit does not exist anywhere in the value, the function returns zero.

These functions can be useful for tasks such as checking bit patterns, implementing Bitset-based data structures, and bit-processing algorithms.

### **An Important Difference: Bit Rotation Operations**

The `<bit>` header provides the following functions for rotating bits:

- `std::rotl`: Rotates bits to the left.
- `std::rotr`: Rotates bits to the right.

For example:

```cpp
#include <bit>
#include <cstdint>
#include <iostream>

int main()
{
    std::uint8_t value = 0b10000001;

    auto result = std::rotl(value, 2);

    std::cout << std::bitset<8>(result) << '\n';
}
```

However, an important point is that `<stdbit.h>` does not provide a direct function for rotating bits.

Therefore, if you need bit rotation, you should still use `<bit>`.

### **Differences in Endian Operations**

Another capability related to bit processing is detecting the order in which bytes are stored in memory.

In `<bit>`, the `std::endian` type was introduced in C++20 for this purpose:

```cpp
#include <bit>

if constexpr (std::endian::native == std::endian::little)
{
    // Little-endian system
}
else if constexpr (std::endian::native == std::endian::big)
{
    // Big-endian system
}
```

The following macros are also available in `<stdbit.h>` to identify byte order:

```cpp
__STDC_ENDIAN_BIG__
__STDC_ENDIAN_LITTLE__
__STDC_ENDIAN_NATIVE__
```

These macros make it possible to detect byte order, but they should not be confused with byte-order conversion operations.

For example, in C++23, the `std::byteswap` function was added to `<bit>` to reverse the byte order of a numeric value. This function is different from Endianness detection.

### **Differences in Data Types and Calling Conventions**

One important difference between these two headers is the way their APIs are designed.

The functions in `<bit>` are in the `std` namespace and use Function Templates.

In contrast, the public functions in `<stdbit.h>` are in the global namespace, and their names begin with the `stdc_` prefix.

For example:

```cpp
std::popcount(value);
```

In contrast:

```cpp
stdc_count_ones(value);
```

Also, the public functions in `<stdbit.h>` are designed for unsigned integer Types. In C++, this feature is implemented using Function Templates, whereas C23 uses Generic Macros.

As a result, a single function name can be used with different unsigned integer Types.

**Note:** It is better to call `<stdbit.h>` functions using their standard global names and not assume that a version such as `std::stdc_count_ones` also exists in the `std` namespace.

### **The Difference in bit_ceil Behavior on Overflow**

One subtle difference between these two headers concerns the `bit_ceil` function.

The purpose of this function is to find the smallest power of 2 that is greater than or equal to the input value.

For example:

```plaintext
Input:  10
Output: 16
```

However, if the input value is so large that the next power of 2 cannot be represented by the relevant data Type, the behavior of the two APIs differs:

- In `<bit>`, if the result of `std::bit_ceil` cannot be represented in the output Type, the behavior is Undefined Behavior.
- In `<stdbit.h>`, `stdc_bit_ceil` returns zero if the result cannot be represented.

This difference matters when working with small integer Types or calculating Buffer capacities.

### **Which Header Should You Choose?**

The choice between these two headers depends on the goal of the project.

**Using `<bit>` is more appropriate if:**

- Your project is a modern C++ project.
- You need standard, well-known C++ functions.
- You want to use features such as `std::rotl` and `std::rotr`.
- You value extensive `constexpr` support and an API consistent with the other components of the C++ standard library.

**Using `<stdbit.h>` is more appropriate if:**

- Some of your code is intended to be shared between C23 and C++26.
- You need an API compatible with the C standard.
- You need the unique `stdc_first_*` functions.
- You want to use the naming and API conventions of the C23 standard in a C++ project.

In C++ projects that do not need to share code with C, `<bit>` is generally the more natural choice. The existence of `<stdbit.h>` does not mean that it replaces `<bit>`; the two headers complement each other and make the standard library more complete.

## **The `<stdckdint.h>` Header and Integer Arithmetic with Overflow Detection**

One common problem in programming is Integer Overflow.

Suppose a program needs to calculate the amount of memory required to store a certain number of elements:

```cpp
std::size_t totalSize = count * sizeof(MyObject);
```

If the product exceeds the largest value representable by `std::size_t`, the calculation may produce an incorrect result.

This is especially important in programs that deal with memory allocation, file processing, networking, user input, and large amounts of data.

To address this problem, C23 introduced the `<stdckdint.h>` header, and standard support for it was also added in C++26.

### **Introducing ckd_add, ckd_sub, and ckd_mul**

This header provides three main functions for performing integer arithmetic with Overflow detection:

| Function | Operation |
| --- | --- |
| `ckd_add` | Addition with Overflow detection |
| `ckd_sub` | Subtraction with Overflow detection |
| `ckd_mul` | Multiplication with Overflow detection |

The general form of these functions is:

```cpp
ckd_add(&result, a, b);
ckd_sub(&result, a, b);
ckd_mul(&result, a, b);
```

The first parameter is a pointer to the output variable, and the next two parameters are the operands of the calculation.

A very important point is that the return value of these functions is of type `bool`:

- If the operation completes without Overflow, `false` is returned.
- If the operation results in Overflow, `true` is returned.

Therefore, contrary to what you might initially expect, `true` does not indicate that the operation succeeded; it indicates that Overflow occurred.

### **A Simple ckd_add Example**

```cpp
#include <stdckdint.h>
#include <cstdint>
#include <iostream>

int main()
{
    std::uint8_t a = 100;
    std::uint8_t b = 50;
    std::uint8_t result{};

    if (ckd_add(&result, a, b))
    {
        std::cout << "Overflow detected!\n";
    }
    else
    {
        std::cout << "Result: " << static_cast<int>(result) << '\n';
    }
}
```

In this example, the maximum value representable by `std::uint8_t` is 255.

Since the sum of 100 and 50 is 150, the operation completes without Overflow.

Output:

```plaintext
Result: 150
```

Now, let's change the value of `b` to 200:

```cpp
std::uint8_t a = 100;
std::uint8_t b = 200;
std::uint8_t result{};

if (ckd_add(&result, a, b))
{
    std::cout << "Overflow detected!\n";
}
```

The mathematical result of this addition is 300, but this value cannot be represented by an 8-bit unsigned variable.

Therefore, the `ckd_add` function returns `true`.

### **Important Note: The Output Value on Overflow**

There is an important point to understand when using these functions:

When Overflow occurs, the output variable still receives the calculated value, with Wraparound behavior corresponding to the width of the output Type.

For example:

```cpp
std::uint8_t a = 100;
std::uint8_t b = 200;
std::uint8_t result{};

bool overflow = ckd_add(&result, a, b);
```

The mathematical result is 300, but in an 8-bit unsigned Type, the stored value is 44:

```plaintext
300 % 256 = 44
```

In this situation:

```plaintext
overflow = true
result   = 44
```

Therefore, if Overflow occurs, you should not treat the output value as a valid result of the operation.

### **Important Note: Overflow Is Checked Against the Output Variable's Type**

One interesting feature of the `ckd_*` functions is that Overflow is checked based on whether the result can be represented by the output variable's Type, not merely on the Types of the two operands.

For example:

```cpp
#include <stdckdint.h>
#include <cstdint>
#include <iostream>

int main()
{
    std::uint8_t a = 100;
    std::uint8_t b = 200;

    std::uint16_t result16{};
    std::uint32_t result32{};

    bool overflow16 = ckd_add(&result16, a, b);
    bool overflow32 = ckd_add(&result32, a, b);

    std::cout << overflow16 << '\n';
    std::cout << overflow32 << '\n';
}
```

Result:

```plaintext
0
0
```

In both cases, the result of 300 is representable because both output Types have sufficient capacity.

However, if we choose `std::uint8_t` as the output Type, Overflow occurs.

Therefore, these functions are very useful in scenarios where the operand Types and the result Type are different.

### **Using ckd_mul to Calculate Memory Size**

One important application of these functions is preventing errors when calculating memory sizes.

Suppose memory needs to be allocated to store `count` integers:

```cpp
#include <stdckdint.h>
#include <cstddef>
#include <iostream>

int main()
{
    std::size_t count = 1000;
    std::size_t totalSize{};

    if (ckd_mul(&totalSize, count, sizeof(int)))
    {
        std::cout << "Memory size overflow!\n";
        return 1;
    }

    std::cout << "Required memory: " << totalSize << '\n';
}
```

In this example, if the product of the number of elements and the size of each element exceeds the capacity of `std::size_t`, Overflow is detected.

This approach is very useful for calculating Buffer sizes, dynamic array sizes, and the sizes of large data sets.

### **The Difference Between ckd_* and Ordinary Arithmetic**

In ordinary C++ arithmetic, Signed Integer Overflow results in Undefined Behavior.

For Unsigned Integer Types, arithmetic is performed modulo the type's range; in other words, the result wraps around within the data Type's range.

The `ckd_*` functions, however, provide a standard way to detect Overflow and can be used with both signed and unsigned Types.

For example:

```cpp
int a = 2'000'000'000;
int b = 1'000'000'000;

int result{};

bool overflow = ckd_add(&result, a, b);
```

In this example, the mathematical result is greater than the maximum value of `int`.

Using `ckd_add` makes it possible to detect Overflow without performing an ordinary addition that would have Undefined Behavior.

### **Limitations of stdckdint.h**

This header covers only three operations: addition, subtraction, and multiplication.

Therefore, for other operations such as division, changing a data Type, or checking whether a numeric conversion is valid, you need to use other language features.

For example:

- To check for division by zero, you must check the required condition yourself.
- To check whether a value falls within the range of the destination Type, you can use `std::in_range` in `<utility>`.
- For safe comparisons between signed and unsigned integers, facilities such as `std::cmp_less` and `std::cmp_greater` are also available in `<utility>`.

## **The Difference Between Checked Arithmetic and Saturating Arithmetic**

One concept you should understand when studying `<stdckdint.h>` is Saturating Arithmetic.

These two concepts may seem similar at first because both are designed to handle Overflow, but they behave differently.

### **Checked Arithmetic**

In Checked Arithmetic, the goal is to detect Overflow.

The `ckd_add`, `ckd_sub`, and `ckd_mul` functions store the result in the output variable and use their return value to indicate whether Overflow has occurred.

### **Saturating Arithmetic**

In Saturating Arithmetic, if the result falls outside the data Type's range, it is limited to the nearest representable value.

For example, in an 8-bit unsigned integer Type:

```plaintext
Maximum value = 255

200 + 100 = 300
```

In ordinary unsigned arithmetic, the result wraps around and becomes 44.

In Checked Arithmetic, Overflow is reported, and the output value is the Wraparound result according to the API's defined behavior.

In Saturating Arithmetic, however, the result is limited to the maximum representable value:

```plaintext
Result = 255
```

### **Saturating Arithmetic Functions in C++26**

C++26 introduces the following standard functions for Saturating Arithmetic in the `<numeric>` header:

| Function | Operation |
| --- | --- |
| `std::saturating_add` | Saturating addition |
| `std::saturating_sub` | Saturating subtraction |
| `std::saturating_mul` | Saturating multiplication |
| `std::saturating_div` | Saturating division |
| `std::saturating_cast` | Saturating conversion |

The names of these functions were different in earlier versions of the standardization proposal and were changed to their current names with the adoption of proposal P4052R0.

### **Practical Comparison**

```cpp
#include <cstdint>
#include <numeric>
#include <stdckdint.h>
#include <iostream>

int main()
{
    std::uint8_t a = 200;
    std::uint8_t b = 100;

    std::uint8_t checkedResult{};
    std::uint8_t saturatedResult{};

    bool overflow = ckd_add(&checkedResult, a, b);

    saturatedResult = std::saturating_add(a, b);

    std::cout << "Overflow: " << overflow << '\n';
    std::cout << "Checked result: "
              << static_cast<int>(checkedResult) << '\n';

    std::cout << "Saturated result: "
              << static_cast<int>(saturatedResult) << '\n';
}
```

Output:

```plaintext
Overflow: 1
Checked result: 44
Saturated result: 255
```

This example demonstrates the main difference between the two approaches.

In Checked Arithmetic, the goal is to detect Overflow. In Saturating Arithmetic, the goal is to prevent Wraparound and limit the result to the permitted range.

**When should you use each approach?**

- If you want to know when Overflow occurs and make a decision based on it, use Checked Arithmetic.
- If you want the result to always remain within the valid range and do not want Overflow to cause Wraparound, Saturating Arithmetic is a suitable choice.

Note that Saturating Arithmetic does not eliminate every arithmetic error. For example, division by zero still needs to be handled separately.

## **C23 Compatibility and Reuse in Shared C and C++ Projects**

One of the main goals of proposal P3370R1 was to improve code sharing between C and C++ programs.

Before this change, C23 programmers could use `<stdbit.h>` and `<stdckdint.h>`, but to use the same features in C++, they generally had to rely on different C++ standard library facilities or compiler-specific implementations.

With the addition of these two headers to C++26, it is now possible to use shared APIs in both languages.

However, an important difference should be noted:

In C23, the functions in these headers are provided using Generic Macros, whereas in C++26, the Generic versions are implemented using Function Templates.

Therefore, the internal implementation may differ between the two languages, but the goal is to provide a compatible interface that can be used in shared code.

### **Using the Headers in the Global Namespace**

Unlike many C++ standard headers, these two headers use global names.

For example:

```cpp
#include <stdbit.h>
#include <stdckdint.h>

auto bits = stdc_count_ones(0b101101u);

unsigned int result{};

bool overflow = ckd_add(&result, 100u, 200u);
```

In these examples, there is no need to write `std::` before the function names.

This design helps preserve the similarity of the API to the C standard.

### **Using std.compat in Standard Modules**

In proposal P3370R1, compatibility with the `std.compat` module is also considered, in addition to support for textual headers.

The `std.compat` module makes declarations from C compatibility headers available in the global namespace, in addition to the standard components in the `std` namespace.

This is important for projects that use standard C++ modules.

However, practical support for standard modules and these headers depends on the versions of the compiler and standard library being used.

## **Checking Compiler and Standard Library Compatibility**

The standardization of a feature does not mean that all compilers and standard libraries support it immediately.

To use `<stdbit.h>` and `<stdckdint.h>`, you should check three things:

- The compiler supports the C++26 standard mode.
- The standard library being used implements these two headers.
- The version of the standard library provides the required feature completely.

Feature-Test Macros can be used to detect standard library support.

### **Feature-Detection Macros**

For `<stdbit.h>`:

```cpp
__cpp_lib_stdbit_h
```

For `<stdckdint.h>`:

```cpp
__cpp_lib_stdckdint_h
```

The feature-test value introduced for both features is `202603L`.

Therefore, support can be checked as follows:

```cpp
#include <version>

#if defined(__cpp_lib_stdbit_h) && \
    __cpp_lib_stdbit_h >= 202603L

    // stdbit.h is supported

#endif

#if defined(__cpp_lib_stdckdint_h) && \
    __cpp_lib_stdckdint_h >= 202603L

    // stdckdint.h is supported

#endif
```

This method is more reliable than checking only the compiler version, because support for standard features may differ between compiler versions and standard library implementations.

### **The Difference Between Feature-Test Macros and Header-Defined Macros**

These two headers also define other macros for identifying the corresponding C standard header versions:

```cpp
__STDC_VERSION_STDBIT_H__
__STDC_VERSION_STDCKDINT_H__
```

These macros are not the same as the C++ standard library Feature-Test Macros.

In summary:

- `__cpp_lib_stdbit_h` and `__cpp_lib_stdckdint_h` are used to detect support for these features in the C++ standard library.
- `__STDC_VERSION_STDBIT_H__` and `__STDC_VERSION_STDCKDINT_H__` are defined to identify the versions of the corresponding C headers.

In cross-platform projects, it is better to check support using standard macros rather than relying only on the compiler's name or version number.

## **Final Summary**

With the addition of `<stdbit.h>` and `<stdckdint.h>` to C++26, important features from the C23 standard have also become available in the C++ world.

Each of these two headers has a specific purpose:

- `<stdbit.h>` is designed for common bit-processing operations, bit counting, calculating bit width, and finding the positions of specific bits.
- `<stdckdint.h>` is used to perform integer arithmetic with Overflow detection.

Alongside these headers, `<bit>` remains the primary C++ tool for bit operations and also provides features such as bit rotation and reversing byte order.

In addition, Saturating Arithmetic functions in `<numeric>` make it possible to perform calculations in which the result is limited to the range representable by the data Type.

Ultimately, the choice of these tools should be based on the needs of the project:

| Requirement | Recommended Tool |
| --- | --- |
| General-purpose, modern bit processing | `<bit>` |
| Sharing C23 and C++26 code for bit operations | `<stdbit.h>` |
| Detecting Overflow in addition, subtraction, and multiplication | `<stdckdint.h>` |
| Limiting a result to the data Type's range | Saturating Arithmetic in `<numeric>` |
| Checking a type conversion's range | `std::in_range` in `<utility>` |
| Bit rotation | `std::rotl` and `std::rotr` in `<bit>` |

## **References and Standardization Documents**

- **P3370R1 — C Compatibility Headers**: The main proposal for adding C compatibility headers to C++26.
- **P4052R0**: The proposal to rename Saturating Arithmetic functions to their current names.
- **cppreference — `<bit>`**: Documentation for bit operations in the C++ standard library.
- **cppreference — `<stdckdint.h>`**: Documentation for Checked Arithmetic functions.
- **C23 Draft — `<stdbit.h>`**: Documentation for the behavior of standard C bit-operation functions.


---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>