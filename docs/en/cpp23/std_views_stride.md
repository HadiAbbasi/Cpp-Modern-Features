<div align="center">

[🇺🇸 English](./std_views_stride.md) | [🇮🇷 فارسی](../../fa/cpp23/std_views_stride.md)

</div>

---

# **A Comprehensive Guide to std::views::stride in C++23**

`std::views::stride` is a C++23 standard Range Adaptor that allows you to iterate over a Range with a specified distance between elements.

This feature is useful when you want to process only elements at specific positions in a collection instead of iterating over every element. It eliminates the need to create a new Container or manually increment an Iterator by a fixed number of positions.

For example, suppose we have a collection of numbers:

```
std::vector<int> numbers = {
    10, 20, 30, 40, 50, 60, 70, 80, 90
};
```

If we want to select only one element out of every two elements, the desired output would be:

```
10 30 50 70 90
```

In older approaches, we would typically need a loop with an increment of two:

```
for (std::size_t i = 0; i < numbers.size(); i += 2) {
    std::cout << numbers[i] << ' ';
}
```

However, in C++23, we can implement the same behavior using `std::views::stride` in a declarative way that integrates naturally with Ranges:

```
for (int value : numbers | std::views::stride(2)) {
    std::cout << value << ' ';
}
```

Output:

```
10 30 50 70 90
```

The important point is that `stride` is not merely a shorter way to write a loop. It is a standard View that integrates with the Ranges architecture introduced in C++20 and extended in C++23.

In the following sections, we will first examine how this View behaves, then explore its implementation model, Iterator capabilities, composition with other Views, limitations, and professional use cases.

## **Introduction and Access**

`stride` is part of the standard Ranges library and is defined in the following header:

```
#include <ranges>
```

Its primary namespace is:

```
std::views::stride
```

The type that implements this View is defined in the `std::ranges` namespace:

```
std::ranges::stride_view
```

In fact, `std::views::stride` is a Range Adaptor Object that takes a Range and a numeric value and produces a `stride_view`.

There are two primary ways to use it:

**Directly with a Range:**

```
auto result = std::views::stride(numbers, 2);
```

**Using Pipeline syntax:**

```
auto result = numbers | std::views::stride(2);
```

Both forms are semantically equivalent.

### **What Does Stride Mean?**

The term *stride* refers to the distance traveled when moving through a collection.

Suppose we have a collection containing the numbers 1 through 12, and the Stride value is 3:

```
Index:  0  1  2  3  4  5  6  7  8  9  10  11
Value:  1  2  3  4  5  6  7  8  9  10  11  12
        ↑        ↑        ↑        ↑
```

In this case, the elements at the following indexes are selected:

```
0, 3, 6, 9
```

Therefore, the output will be:

```
1 4 7 10
```

The important point is that the Stride value represents the distance between positions, not the number of elements we want to select.

For example:

| Stride Value | Behavior                              |
| ------------ | ------------------------------------- |
| `1`          | Select every element                  |
| `2`          | Select every other element            |
| `3`          | Select one element out of every three |
| `4`          | Select one element out of every four  |
| `5`          | Select one element out of every five  |

Therefore, when the Stride value is 3, the next selected element is three positions away from the current selected element.

## **Basic Examples**

To better understand the behavior of `stride`, let's examine several practical examples.

### **Selecting Elements at a Specific Interval**

In the following example, we create a collection containing the numbers 1 through 10 and use `stride(2)` to select elements at every other position:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        1, 2, 3, 4, 5, 6, 7, 8, 9, 10
    };

    for (int value : numbers | std::views::stride(2)) {
        std::cout << value << ' ';
    }
}
```

Output:

```
1 3 5 7 9
```

Note that selecting elements at even positions in this example means selecting elements at even indexes, not selecting even numbers.

### **Selecting Elements with a Stride of Three**

In this example, we set the Stride value to 3:

```
std::vector<int> numbers{
    10, 20, 30, 40, 50, 60, 70, 80, 90
};

auto result = numbers | std::views::stride(3);

for (int value : result) {
    std::cout << value << ' ';
}
```

Output:

```
10 40 70
```

### **Using std::views::iota**

One interesting application of `stride` is combining it with `std::views::iota`.

Instead of creating a Container, we can directly generate a numeric sequence:

```
#include <iostream>
#include <ranges>

int main() {
    auto numbers = std::views::iota(0, 20);

    auto result = numbers | std::views::stride(4);

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
0 4 8 12 16
```

This approach is particularly useful when generating numeric sequences, performing simulations, and processing data that does not need to be stored in advance.

## **Behavior at the End of a Range**

One important aspect of using `stride` is its behavior when it reaches the end of a Range.

Suppose we have a collection containing 10 elements and the Stride value is 4:

```
std::vector<int> numbers{
    1, 2, 3, 4, 5, 6, 7, 8, 9, 10
};

auto result = numbers | std::views::stride(4);
```

The selected positions are:

```
Index:  0  1  2  3  4  5  6  7  8  9
Value:  1  2  3  4  5  6  7  8  9  10
        ↑           ↑           ↑
```

Output:

```
1 5 9
```

You might wonder why the tenth element is not selected.

This is because `stride` starts at the beginning of the Range and advances by the specified Stride value at each step. Therefore, the selected positions must maintain a constant distance from the initial position.

In other words, `stride` does not automatically select the last element.

If the final selected position does not reach the end of the Range, the remaining elements are ignored.

### **Behavior When the Range Is Smaller Than the Stride**

If the number of elements in the Range is smaller than the Stride value, only the first element is selected.

```
std::vector<int> numbers{10, 20, 30};

auto result = numbers | std::views::stride(5);
```

Output:

```
10
```

### **Behavior with an Empty Range**

If the Range is empty, the resulting View is also empty:

```
std::vector<int> numbers;

auto result = numbers | std::views::stride(3);

for (int value : result) {
    std::cout << value << ' ';
}
```

In this case, the loop never executes.

## **Stride Value Restrictions**

One of the most important restrictions of this View is that the Stride value must be positive.

The Stride value must be greater than zero:

```
auto valid1 = numbers | std::views::stride(1);
auto valid2 = numbers | std::views::stride(3);
```

However, the following values are invalid:

```
auto invalid1 = numbers | std::views::stride(0);
auto invalid2 = numbers | std::views::stride(-1);
```

According to the standard contract, the `stride_view` constructor has the precondition `stride > 0`. Violating this precondition results in undefined behavior.

Therefore, we should not expect zero to mean selecting no elements or a negative value to mean moving backward.

### **Can We Use a Negative Stride?**

No. `std::views::stride` is designed for forward movement with a positive distance.

If we want to iterate through a Range from the end toward the beginning, we can combine `std::views::reverse` and `std::views::stride`:

```
std::vector<int> numbers{
    1, 2, 3, 4, 5, 6, 7, 8, 9, 10
};

auto result = numbers
    | std::views::reverse
    | std::views::stride(2);
```

Output:

```
10 8 6 4 2
```

In this approach, the element order is reversed first, and then `stride` is applied to the new sequence.

Note that `reverse` requires a Range that supports bidirectional iteration.

## **Combining with Other Range Adaptors**

One of the most important advantages of `stride` is its ability to combine with other Range Adaptors.

Since the output of `stride` is a View, we can place it in a Pipeline and connect multiple processing stages.

Let's examine several useful combinations.

### **Combining with std::views::filter**

Suppose we first want to filter even numbers and then select every other element from the remaining elements.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        1, 2, 3, 4, 5, 6, 7, 8, 9, 10,
        11, 12, 13, 14, 15, 16
    };

    auto result = numbers
        | std::views::filter([](int value) {
            return value % 2 == 0;
        })
        | std::views::stride(2);

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
2 6 10 14
```

In this Pipeline, the even elements are selected first:

```
2 4 6 8 10 12 14 16
```

Then `stride(2)` is applied to the resulting Range:

```
2 6 10 14
```

The important point is that `stride` operates on the output of `filter`, not on the original Range.

### **Combining with std::views::transform**

Suppose we want to select one element out of every three elements and then square the selected values.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        1, 2, 3, 4, 5, 6, 7, 8, 9, 10
    };

    auto result = numbers
        | std::views::stride(3)
        | std::views::transform([](int value) {
            return value * value;
        });

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
1 16 49 100
```

First, the following elements are selected:

```
1 4 7 10
```

Then the transformation is applied:

```
1 16 49 100
```

### **Why the Order of Adaptors Matters**

One important design consideration in Ranges is that changing the order of Adaptors does not necessarily produce the same result.

Consider the following two Pipelines:

```
auto first = numbers
    | std::views::filter(predicate)
    | std::views::stride(2);
```

```
auto second = numbers
    | std::views::stride(2)
    | std::views::filter(predicate);
```

In the first Pipeline, the elements are filtered first, and then every other remaining element is selected.

In the second Pipeline, every other element from the original Range is selected first, and then the predicate is applied to the selected elements.

Therefore, these two Pipelines can produce completely different results.

This distinction becomes particularly important when designing complex Ranges Pipelines.

## **Understanding the Internal Structure of stride_view**

For professional use of `stride`, it is helpful to understand how this View works internally and which capabilities it inherits from its underlying Range.

The primary implementation type is:

```
std::ranges::stride_view<V>
```

This class derives from `std::ranges::view_interface` and creates a View over another Range.

### **Required Range Type**

One interesting aspect of the `stride_view` design is that it is not restricted to `forward_range`, unlike some other Views.

Its primary template requirement is:

```
template<std::ranges::input_range V>
    requires std::ranges::view<V>
class stride_view;
```

This means that the underlying Range must model at least `input_range`.

As a result, `stride` can also operate on Ranges that support only one-way iteration.

For example:

- `input_range`
- `forward_range`
- `bidirectional_range`
- `random_access_range`

All of these can be used as the basis for constructing a `stride_view`.

However, the capabilities of the resulting Iterator depend on the capabilities of the underlying Range, which we will examine later.

### **Conceptual Internal Structure**

To better understand this, we can represent the main members of this View in a simplified form:

```
template<std::ranges::input_range V>
    requires std::ranges::view<V>
class stride_view
    : public std::ranges::view_interface<stride_view<V>>
{
private:
    V base_;
    std::ranges::range_difference_t<V> stride_;
};
```

This code is only a conceptual representation of the class's main members, not its complete standard implementation.

Its two important members are:

**The&#x20;**`base_`**&#x20;member:**

This member stores the underlying View, which is the Range on which the Stride operation will be performed.

**The&#x20;**`stride_`**&#x20;member:**

This member stores the iteration distance.

Therefore, `stride_view` does not need to store all selected elements in a new Container. Instead, it maintains the underlying View and the Stride value to modify how iteration is performed.

### **Examining the stride() Member Function**

The `stride_view` class provides a member function named `stride` that returns the configured Stride value.

```
std::vector<int> numbers{
    10, 20, 30, 40, 50, 60
};

auto result = numbers | std::views::stride(3);

std::cout << result.stride();
```

Output:

```
3
```

This function returns the iteration distance, not the number of elements produced by the View.

### **Examining the base() Member Function**

The `base` function provides access to the underlying View stored inside `stride_view`.

```
std::vector<int> numbers{
    10, 20, 30, 40, 50, 60
};

auto result = numbers | std::views::stride(2);

auto originalRange = result.base();
```

In this example, `originalRange` contains the underlying View from which `stride_view` was constructed.

The important point is that `base()` does not necessarily produce an independent copy of the original data. Its behavior depends on the type of the underlying View.

For example, if the underlying View is a `ref_view`, the returned object still refers to the same original Container.

### **Examining the size() Member Function**

One important capability of `stride_view` is its `size` function, which is available only when the underlying Range models `sized_range`.

The number of output elements is calculated using the following formula:

\\[ \text{size} = \left\lceil \frac{N}{S} \right\rceil \\]

Where:

- \\(N\\): Number of elements in the underlying Range
- \\(S\\): Stride value
- \\(\lceil x \rceil\\): The Ceiling function, which rounds a value upward

For example, if the underlying Range contains 10 elements and the Stride value is 3:

\\[ \text{size} = \left\lceil \frac{10}{3} \right\rceil = 4 \\]

Therefore, the resulting View contains four elements.

Example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        10, 20, 30, 40, 50,
        60, 70, 80, 90, 100
    };

    auto result = numbers | std::views::stride(3);

    std::cout << result.size();
}
```

Output:

```
4
```

Note that `size()` returns the number of elements in the View, not the number of elements in the underlying Range.

Also, if the underlying Range does not model `sized_range`, the `size()` function will not be available for this View.

## **Understanding Iterator Behavior**

One of the most important parts of `stride_view` is how its Iterator is implemented.

The Iterator capabilities of the resulting View depend on the capabilities of the Iterator provided by the underlying Range.

This is particularly important when designing Generic Code.

### **The Iterator Concept in stride_view**

Suppose we have an Iterator pointing to the beginning of a Range.

In a regular Range, the Increment operation behaves as follows:

```
++it;
```

In this case, the Iterator moves forward by one position.

However, in the Iterator associated with `stride_view`, the Increment operation advances by the Stride value.

For example, if the Stride is 3:

```
Position 0
    |
    | ++it
    v
Position 3
    |
    | ++it
    v
Position 6
    |
    | ++it
    v
Position 9
```

Therefore, instead of moving one position at a time, the output Iterator performs multi-position movement.

### **Handling the End of a Range During Increment**

An important point is that the Iterator must not move beyond the end of the Range during increment.

For example, suppose the underlying Range contains 10 elements and the Stride value is 4.

The valid selected positions are:

```
0, 4, 8
```

When Increment is performed on the Iterator at position 8, there are not enough remaining elements to complete a movement of four positions.

In this case, the Iterator reaches the end of the Range.

The standard uses a mechanism that limits Iterator movement to the end of the Range.

Therefore, we do not need to write a separate condition to prevent the Iterator from advancing beyond the end of the collection.

### **Iterator Capabilities**

The capabilities of the `stride_view` Iterator are determined by the underlying Range:

| Underlying Range Capability | Resulting Iterator Capability |
| --------------------------- | ----------------------------- |
| `input_range`               | `input_iterator`              |
| `forward_range`             | `forward_iterator`            |
| `bidirectional_range`       | `bidirectional_iterator`      |
| `random_access_range`       | `random_access_iterator`      |

As a result, if the underlying Range supports Random Access, the resulting Iterator can also support Random Access.

For example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        10, 20, 30, 40, 50,
        60, 70, 80, 90, 100
    };

    auto result = numbers | std::views::stride(2);

    auto it = result.begin();

    std::cout << *it << '\n';

    std::cout << *(it + 2) << '\n';

    std::cout << it[3] << '\n';
}
```

Output:

```
10
50
70
```

In this example:

- `*it` returns the first element of the View.
- `it + 2` advances two positions in the View, which corresponds to four positions in the underlying Range.
- `it[3]` returns the fourth element of the View.

The important point is that movement of the output Iterator is calculated based on View positions, not consecutive positions in the underlying Range.

### **Bidirectional Capability**

If the underlying Range models `bidirectional_range`, the output Iterator can also move backward.

For example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        10, 20, 30, 40, 50, 60,
        70, 80, 90, 100
    };

    auto result = numbers | std::views::stride(3);

    auto it = result.begin();

    ++it;

    std::cout << *it << '\n';

    --it;

    std::cout << *it << '\n';
}
```

Output:

```
40
10
```

In this example, the Iterator first moves from the first element to the fourth element and then moves backward to the first element.

### **Random Access Capability**

If the underlying Range models `random_access_range`, the output Iterator supports operations such as:

```
it + n
it - n
it += n
it -= n
it[n]
```

These operations provide direct access to elements in the View.

However, it is important to understand that Random Access does not imply Contiguous storage.

### **Is the Iterator of stride_view a Contiguous Iterator?**

No.

Even if the underlying Range models `contiguous_range`, the Iterator produced by `stride_view` does not model `contiguous_iterator`.

The reason is straightforward.

Suppose the original elements are stored consecutively in memory:

```
10 20 30 40 50 60
```

However, the View produced by `stride(2)` exposes the following elements:

```
10 30 50
```

The memory distance between the selected elements is no longer the same as the distance between consecutive elements in the original Range.

Therefore, the output Iterator cannot be considered a contiguous Iterator.

This distinction is important when working with APIs that require contiguous memory.

### **Examining the Sized Range Capability**

If the underlying Range models `sized_range`, `stride_view` can also model `sized_range`.

For example:

```
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        1, 2, 3, 4, 5, 6, 7, 8
    };

    auto result = numbers | std::views::stride(3);

    static_assert(std::ranges::sized_range<decltype(result)>);
}
```

However, if the underlying Range cannot provide its element count in constant time through `ranges::size`, this capability is not guaranteed.

Note that `sized_range` and `random_access_range` are independent concepts. Modeling one does not necessarily imply modeling the other.

### **Understanding Common Range and Sentinel**

In Ranges, the end of a Range does not necessarily have the same type as its beginning Iterator.

Sometimes, `end()` returns a Sentinel.

Depending on the properties of the underlying Range, `stride_view` can also provide either an Iterator or a Sentinel as its end representation.

For example, under certain conditions where the underlying Range models `common_range`, the end of `stride_view` is also represented by an Iterator.

In other situations, `std::default_sentinel` may be used.

These details are generally not important for ordinary Range usage, but they should be considered when writing Generic Code and designing Iterator-based APIs.

## **Understanding Lazy Evaluation in stride**

One of the most important characteristics of Views in Ranges is their Lazy Evaluation behavior.

`std::views::stride` does not create a new Container or copy the selected elements when the View is constructed.

For example:

```
std::vector<int> numbers{
    10, 20, 30, 40, 50, 60
};

auto result = numbers | std::views::stride(2);
```

At this point, only the View has been constructed.

Elements are accessed from the underlying Container when the Range is traversed and the elements are needed.

For example:

```
for (int value : result) {
    std::cout << value << ' ';
}
```

This is when the Iterator moves through the Range and provides the selected elements.

### **Modifying Elements in the Underlying Range**

Since `stride_view` generally refers to the original elements, modifications to the underlying Container can also be observed through the View.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{
        10, 20, 30, 40, 50, 60
    };

    auto result = numbers | std::views::stride(2);

    numbers[2] = 300;

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
10 300 50
```

This behavior is one of the advantages of Views: we do not need to reconstruct the output Container to observe changes in the underlying data.

However, if modifications to the Container invalidate its existing Iterators or References, we must not expect the View to remain valid.

### **Does stride_view Copy the Underlying Data?**

No, this does not normally happen.

However, we should distinguish between the View itself and the underlying data.

`stride_view` stores an underlying View object. This underlying View might be:

- A `ref_view` that refers to an existing Container.
- An independent View such as `iota_view`.
- Another View created by combining multiple Range Adaptors.

Therefore, data ownership depends on the type of the underlying Range and how the View was constructed.

## **Practical Applications of std::views::stride**

Now that we understand the internal behavior and Iterator capabilities, let's examine several real-world applications.

### **Processing Image Pixels**

Suppose the data of an image is stored as a linear array of RGB values:

```
R G B R G B R G B R G B
```

Each group of three elements represents one Pixel.

If we want to select only the red component of each pixel, we can use `stride(3)`:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<unsigned char> pixels{
        255, 0, 0,
        0, 255, 0,
        0, 0, 255,
        255, 255, 0
    };

    auto redChannels = pixels | std::views::stride(3);

    for (unsigned char value : redChannels) {
        std::cout << static_cast<int>(value) << ' ';
    }
}
```

Output:

```
255 0 0 255
```

This approach is useful for accessing individual data channels in simple linear data structures.

However, in real-world image processing, you must also consider Pixel Format, Padding, and channel storage order.

### **Sampling Data**

Suppose we have a collection of measurements taken at short time intervals, but for an initial analysis, we only need one sample out of every five samples.

```
std::vector<double> measurements{
    10.2, 10.4, 10.5, 10.8, 11.0,
    11.2, 11.5, 11.7, 12.0, 12.2,
    12.5, 12.8, 13.0, 13.2, 13.5
};

auto samples = measurements | std::views::stride(5);
```

Output:

```
10.2 11.2 12.5
```

This approach is useful for simple data downsampling.

However, `stride` does not perform any statistical operation or interpolation. It simply selects existing samples at a specified interval.

### **Processing Matrices**

Another interesting application of `stride` is working with matrices stored as linear arrays.

Suppose we have a 4 × 4 matrix:

```
1  2  3  4
5  6  7  8
9  10 11 12
13 14 15 16
```

If the matrix elements are stored in a `std::vector` using Row-Major order, we can select the elements of the first column using a Stride of 4:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> matrix{
        1,  2,  3,  4,
        5,  6,  7,  8,
        9,  10, 11, 12,
        13, 14, 15, 16
    };

    auto firstColumn = matrix | std::views::stride(4);

    for (int value : firstColumn) {
        std::cout << value << ' ';
    }
}
```

Output:

```
1 5 9 13
```

This approach is useful for processing linear data structures that represent matrices.

Note that this example extracts only the first column. To extract other columns, we can also use `drop`.

```
auto secondColumn = matrix
    | std::views::drop(1)
    | std::views::stride(4);
```

Output:

```
2 6 10 14
```

### **Processing Elements at Even and Odd Positions**

Suppose we want to process elements at even and odd positions separately.

```
std::vector<int> numbers{
    10, 20, 30, 40, 50, 60, 70, 80
};

auto evenPositions = numbers | std::views::stride(2);

auto oddPositions = numbers
    | std::views::drop(1)
    | std::views::stride(2);
```

Output of the first View:

```
10 30 50 70
```

Output of the second View:

```
20 40 60 80
```

In this example, combining `drop` and `stride` allows us to create two sequences containing elements at different positions without copying the data into separate Containers.

## **Comparing std::views::stride with Other Approaches**

To choose the right tool, it is useful to compare `stride` with several related features.

### **Comparison with Traditional Loops**

In traditional code, we typically use a loop with a multi-position increment:

```
for (std::size_t i = 0; i < numbers.size(); i += 3) {
    process(numbers[i]);
}
```

With Ranges, we can write:

```
for (int value : numbers | std::views::stride(3)) {
    process(value);
}
```

Both approaches can provide equivalent behavior.

The main differences are composability and abstraction.

| Feature                             | Traditional Loop                   | `views::stride` |
| ----------------------------------- | ---------------------------------- | --------------- |
| Iteration with a specified interval | Yes                                | Yes             |
| Requires indexing                   | Usually                            | No              |
| Integration with Ranges             | More limited                       | Very suitable   |
| Lazy Evaluation                     | Depends on implementation          | Yes             |
| Requires creating a new Container   | No                                 | No              |
| Supports Input Ranges               | Depends on the loop implementation | Yes             |

Traditional loops are still a suitable choice for complex algorithms, state management, and processing that requires direct control over indexes.

### **Comparison with std::views::chunk**

These two features might appear similar at first glance, but they serve different purposes.

`std::views::stride` selects individual elements at a specified interval.

In contrast, `std::views::chunk` divides elements into groups of a specified size.

Suppose we have the following data:

```
1 2 3 4 5 6 7 8 9
```

Using `stride(3)`:

```
1 4 7
```

Using `chunk(3)`:

```
[1 2 3]
[4 5 6]
[7 8 9]
```

Example:

```
auto strided = numbers | std::views::stride(3);

auto chunked = numbers | std::views::chunk(3);
```

| Feature         | `stride`                     | `chunk`            |
| --------------- | ---------------------------- | ------------------ |
| Purpose         | Select elements at intervals | Group elements     |
| Output          | Individual elements          | Groups of elements |
| Standard        | C++23                        | C++23              |
| Input parameter | Iteration distance           | Group size         |

If the goal is to select scattered elements, `stride` is the appropriate choice.

If we want to divide data into smaller groups, `chunk` is more suitable.

### **Comparison with std::views::take**

The `take` feature selects a specified number of elements from the beginning of a Range.

For example:

```
auto result = numbers | std::views::take(3);
```

If the original data is:

```
10 20 30 40 50 60
```

The output is:

```
10 20 30
```

However, `stride(3)` produces:

```
10 40
```

Therefore, these two features serve different purposes.

Of course, we can combine them:

```
auto result = numbers
    | std::views::stride(2)
    | std::views::take(3);
```

In this case, elements are first selected at an interval of two, and then only the first three elements of the resulting View are retained.

## **Important Considerations and Common Mistakes**

There are several points to consider when using `std::views::stride` to avoid implementation and design problems.

### **Misunderstanding the Meaning of Stride**

One common mistake is assuming that the Stride value represents the number of elements to select.

For example:

```
auto result = numbers | std::views::stride(3);
```

This expression does not mean selecting three elements. It means moving forward with a distance of three positions.

### **Expecting the Last Element to Be Selected Automatically**

`stride` does not specially select the last element of a Range.

For example:

```
1 2 3 4 5 6 7 8 9 10
```

Using `stride(4)` produces:

```
1 5 9
```

The element 10 is not selected because it is not at one of the required positions.

### **Using a Zero Stride**

A zero value is invalid and violates the standard precondition.

Therefore, if the Stride value comes from user input, it is a good idea to validate it before constructing the View:

```
#include <iostream>
#include <ranges>
#include <stdexcept>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};

    int step = 0;

    if (step <= 0) {
        throw std::invalid_argument("Stride must be positive");
    }

    auto result = numbers | std::views::stride(step);
}
```

### **Ignoring the Order of Range Adaptors**

The order in which `filter` and `stride` are combined can change the result.

Always consider whether the intended interval applies to the original elements or to the filtered elements.

### **Ignoring Data Lifetime**

Views generally do not own the underlying data.

For example:

```
auto result = std::vector<int>{1, 2, 3, 4, 5}
    | std::views::stride(2);
```

In this example, the underlying Range is a Temporary.

This usage of Ranges is not inherently invalid because owning Views such as `owning_view` can maintain ownership of the underlying Range.

However, we must pay attention to the lifetime of the View itself.

In contrast, if a View refers to another local Container, we must not use the View after that Container's lifetime has ended.

### **Modifying the Structure of the Underlying Container**

If a View refers to a Container such as `std::vector`, operations such as reallocation can invalidate previously obtained Iterators and References.

Therefore, when holding Iterators associated with a `stride_view`, we must not modify the underlying Container's structure without considering its Iterator invalidation rules.

### **Assuming the Output Is Contiguous**

Even if the underlying Range is a `std::vector`, the elements exposed by `stride_view` are not necessarily stored consecutively in memory.

Therefore, we must not use the Iterator of this View as if it were a Contiguous Iterator.

## **Performance Considerations**

From a performance perspective, `std::views::stride` provides a lightweight abstraction for selective iteration.

### **Does stride Consume Additional Memory?**

Under normal circumstances, it does not need to allocate memory to store the output elements.

The View maintains the information required for iteration and accesses elements from the underlying Range when its Iterator is dereferenced.

Therefore, unlike approaches that store the output in a new `std::vector`, there is no need to copy all selected elements.

### **Time Complexity of Iteration**

If the underlying Range contains \\(N\\) elements and the Stride value is \\(S\\), the number of output elements is approximately:

\\[ K = \left\lceil \frac{N}{S} \right\rceil \\]

As a result, the number of elements processed by a loop over the View is \\(K\\).

However, the actual cost of Iterator movement depends on the type of the underlying Range.

For example:

- With a `random_access_range`, Iterator movement can use direct Random Access operations.
- With a `forward_range`, movement requires consecutive increments of the underlying Iterator.
- With an `input_range`, movement is also limited to forward-only iteration, according to the restrictions of the underlying Iterator.

Therefore, we should not assume that all Range types have the same iteration cost.

### **Does stride Improve Processing Speed?**

Not necessarily.

`stride` reduces the number of elements processed, but this does not automatically mean that the entire program will run faster.

For example, if processing each element is very inexpensive, the overhead associated with scattered memory access and Cache Misses may have a noticeable impact.

Also, if the goal is to process every element, using a larger Stride skips some of the data and naturally produces a different computational result.

Therefore, `stride` is primarily a tool for controlling element selection and iteration, not a general-purpose performance optimization tool.

## **Compiler and Standard Library Support**

`std::views::stride` is a C++23 standard library feature.

It is provided by the following header:

```
#include <ranges>
```

To use it, both the compiler and the standard library implementation must provide support for this feature.

Simply enabling C++23 mode in the compiler does not necessarily mean that every C++23 standard library feature is fully supported.

We can use the following Feature-Test Macro to check whether `stride` is available:

```
#include <version>

#ifdef __cpp_lib_ranges_stride
    // std::views::stride is available
#endif
```

The Feature-Test Macro value associated with this feature in its initial standardization is `202207L`.

```
#include <iostream>
#include <ranges>
#include <version>

int main() {
#ifdef __cpp_lib_ranges_stride
    std::cout << "std::views::stride is supported\n";
#else
    std::cout << "std::views::stride is not supported\n";
#endif
}
```

To check the support status in different compiler and standard library versions, it is best to consult the documentation for the specific implementation.

## **Summary**

`std::views::stride` is a useful Range Adaptor introduced in C++23 that allows iteration over a Range with a specified distance between elements.

Its most important characteristics include:

- Selecting elements at a specified interval without creating a new Container.
- Supporting Lazy Evaluation.
- Combining with other Range Adaptors such as `filter`, `transform`, `drop`, and `reverse`.
- Supporting Ranges that model at least `input_range`.
- Preserving Iterator capabilities according to the capabilities of the underlying Range.
- Supporting `size()` when the underlying Range is Sized.
- Not requiring the underlying data to be Contiguous.
- Not supporting zero or negative Stride values.

Overall, when the goal is to select and process scattered elements from a collection, `std::views::stride` is one of the appropriate standard tools available in the Ranges architecture.

## **References**

- [cppreference – std::views::stride](https://en.cppreference.com/w/cpp/ranges/stride_view?utm_source=chatgpt.com)
- [C++ Standard Draft – Stride View](https://eel.is/c++draft/range.stride?utm_source=chatgpt.com)
- [P1899R3 – stride_view Proposal](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p1899r3.html?utm_source=chatgpt.com)
- [C++ Standard Draft – Range Adaptors](https://eel.is/c++draft/range.adaptors?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>