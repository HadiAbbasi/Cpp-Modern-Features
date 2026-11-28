<div align="center">

[🇺🇸 English](./std_views_adjacent_transform.md) | [🇮🇷 فارسی](../../fa/cpp23/std_views_adjacent_transform.md)

</div>

---

# **A Comprehensive Guide to&#x20;**`std::views::adjacent_transform`**&#x20;in C++23**

## **Introduction**

The Ranges library in C++20 and C++23 provides powerful facilities for processing sequences of data using a declarative programming style. One useful feature of this library is the ability to process multiple adjacent elements of a Range simultaneously and produce a new result from them.

In C++23, `std::views::adjacent_transform` was added to the collection of Standard Views. It makes it possible to perform operations that require multiple consecutive elements without writing manual loops or managing Iterators directly.

For example, suppose we have a sequence of numbers and want to calculate the difference between every pair of consecutive elements:

```
Input:  10, 15, 21, 30, 42
Output:  5,  6,  9, 12
```

With traditional approaches, we would typically need to manage two Iterators or two indices simultaneously. With `adjacent_transform`, however, we can define this operation directly as a View.

This feature is particularly useful for processing sequential data, numerical computations, change analysis, signal processing, sliding windows, and algorithms that depend on the relationships between neighboring elements.

## **Introducing adjacent_transform**

`std::views::adjacent_transform` is part of the standard Ranges library in C++23.

It creates a View that moves across a Range in groups of consecutive, adjacent elements and invokes a Callable for each group.

Its main difference from algorithms such as `std::ranges::transform` is that the Transformation function receives a group of elements rather than a single element.

For example, if the window size is 3, the input elements are processed as follows:

```
Input:
A, B, C, D, E

Windows:
(A, B, C)
(B, C, D)
(C, D, E)
```

At each step, three consecutive elements are passed to the specified function.

Therefore, the number of output elements for a Range of size `N` and a window of size `K` is:

\\[ \max(N-K+1, 0) \\]

Conceptually, this feature combines two operations:

- Extracting consecutive groups of a fixed size.
- Applying a function to each group and producing a result.

## **Where It Fits in the Standard**

`std::views::adjacent_transform` was introduced in the C++23 standard.

It is designed using the newer Ranges mechanisms and belongs to the `std::views` family.

To use it, include the following Header:

```
#include <ranges>
```

You should also include any other Headers required by your program, such as `<vector>`, `<array>`, and `<iostream>`.

An important point is that `adjacent_transform` is a standard library feature, not a new C++ language Keyword or a Compiler Extension.

Having C++23 support in a Compiler does not, by itself, guarantee that every component of this feature has been implemented in the version being used.

## **How to Use adjacent_transform**

The general syntax for using this feature is:

```
std::views::adjacent_transform<N>(function)
```

In this syntax:

- The `N` parameter specifies the size of each window, or the number of adjacent elements to process.
- The `function` parameter is the function invoked for each window.
- The result is an `adjacent_transform_view` that lazily produces the output elements.

For example, if `N` is 2, the function receives two consecutive elements at each step.

If `N` is 3, the function receives three consecutive elements at each step.

An important point is that `N` is a compile-time integer Template Argument. The window size cannot be changed dynamically at runtime.

### **A Simple Example with Two Adjacent Elements**

The following example calculates the difference between two consecutive elements:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{10, 15, 21, 30, 42};

    auto differences = std::views::adjacent_transform<2>(
        [](int first, int second) {
            return second - first;
        }
    )(numbers);

    for (int value : differences) {
        std::cout << value << ' ';
    }
}
```

Output:

```
5 6 9 12
```

In this example, the Lambda function receives two parameters and returns the difference between the second and first elements.

The most important point is that the function is invoked for each pair of adjacent elements, not for every possible combination of two elements.

### **An Example with Three Adjacent Elements**

In the next example, the average of three consecutive elements is calculated:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40, 50};

    auto averages = std::views::adjacent_transform<3>(
        [](int first, int second, int third) {
            return (first + second + third) / 3.0;
        }
    )(numbers);

    for (double value : averages) {
        std::cout << value << ' ';
    }
}
```

Output:

```
20 30 40
```

In this example, the processing windows are:

```
(10, 20, 30)
(20, 30, 40)
(30, 40, 50)
```

Each window is passed independently to the Lambda function.

## **Using It in a Pipeline**

One of the main advantages of Ranges is the ability to combine Views using the Pipe Operator.

With this approach, `adjacent_transform` can be placed directly in a Pipeline:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{2, 4, 6, 8, 10};

    auto result = numbers
        | std::views::adjacent_transform<2>(
            [](int a, int b) {
                return a * b;
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
8 24 48 80
```

In this example, the input Range is first passed to `adjacent_transform`, and the Lambda function is then invoked on each pair of adjacent elements.

### **Two Ways to Invoke a Range Adaptor**

This feature supports two main invocation styles.

**Method 1: Pass the Range and Function Directly**

```
auto result = std::views::adjacent_transform<2>(
    numbers,
    [](int a, int b) {
        return a + b;
    }
);
```

**Method 2: Create a Range Adaptor Closure and Use the Pipe Operator**

```
auto addAdjacent = std::views::adjacent_transform<2>(
    [](int a, int b) {
        return a + b;
    }
);

auto result = numbers | addAdjacent;
```

The second method is useful when we want to define a Transformation once and apply it to several different Ranges.

## **Introducing pairwise_transform**

The standard library provides a convenient alias for processing two adjacent elements:

```
std::views::pairwise_transform
```

This alias is equivalent to:

```
std::views::adjacent_transform<2>
```

Therefore, when the goal is to process consecutive pairs, we can use `pairwise_transform` instead of specifying the number 2.

For example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{3, 5, 8, 12, 17};

    auto result = values
        | std::views::pairwise_transform(
            [](int current, int next) {
                return next - current;
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
2 3 4 5
```

Using `pairwise_transform` improves code readability because it directly expresses the intention to process adjacent pairs.

## **The Sliding Window Concept**

One of the most important concepts for understanding the behavior of `adjacent_transform` is the Sliding Window.

With this approach, a window of fixed size moves across the elements of a Range. At each step, the window advances by one element and includes a new set of elements.

For example, suppose the input contains the following elements:

```
10, 20, 30, 40, 50, 60
```

If the window size is 3, the windows are created as follows:

```
Step 1: 10, 20, 30
Step 2:     20, 30, 40
Step 3:         30, 40, 50
Step 4:             40, 50, 60
```

At each step, only one element advances to the next position, while the other two elements are shared with the previous window.

As a result, intermediate elements can appear in several different windows.

### **The Difference Between Sliding Window and Chunking**

The Sliding Window concept should not be confused with dividing a Range into independent sections, or Chunking.

For comparison, suppose we have a Range containing six elements and the size of each group is 3.

With Sliding Window:

```
(10, 20, 30)
(20, 30, 40)
(30, 40, 50)
(40, 50, 60)
```

With Chunking:

```
(10, 20, 30)
(40, 50, 60)
```

Therefore:

- With Sliding Window, the windows overlap.
- With Chunking, each element belongs to only one group.
- `adjacent_transform` processes elements using overlapping windows.

If the goal is to process independent groups without overlap, `std::views::chunk` is a more suitable choice.

## **Examining the Size of the Output Range**

One important characteristic of `adjacent_transform` is the size of its output.

If the input Range has a size of `N` and the window size is `K`, the output Range size is calculated as follows:

\\[ S\_{\text{output}} = \begin{cases} S\_{\text{input}}-K+1 & S\_{\text{input}}\geq K\\\ 0 & S\_{\text{input}}\<K \end{cases} \\]

For example:

| Input Size | Window Size | Output Size |
| ---------- | ----------- | ----------- |
| 5          | 2           | 4           |
| 5          | 3           | 3           |
| 5          | 4           | 2           |
| 5          | 5           | 1           |
| 5          | 6           | 0           |
| 2          | 3           | 0           |

Therefore, if the number of input elements is smaller than the window size, no output is produced.

### **An Example Where the Range Is Smaller Than the Window**

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{10, 20};

    auto result = values
        | std::views::adjacent_transform<3>(
            [](int a, int b, int c) {
                return a + b + c;
            }
        );

    std::cout << std::ranges::distance(result);
}
```

Output:

```
0
```

In this example, there are only two elements, while the window requires three. Therefore, the resulting View is empty.

An important point is that the Lambda function is not invoked in this situation.

## **The Concept of Lazy Evaluation**

One of the most important characteristics of `adjacent_transform` is its use of Lazy Evaluation.

This means that all results are not calculated when the View is created.

For example:

```
auto result = values
    | std::views::adjacent_transform<2>(
        [](int a, int b) {
            return a + b;
        }
    );
```

At this point, only a View has been created. There is no need to calculate all the output values yet.

Each value is calculated when the corresponding Iterator of the View is Dereferenced.

For example:

```
for (int value : result) {
    std::cout << value << '\n';
}
```

At this stage, the required values are calculated incrementally.

### **Advantages of Lazy Evaluation**

This approach offers several advantages:

- Avoids allocating memory for an output Container.
- Allows multiple Transformations to be combined without creating intermediate results.
- Processes data incrementally.
- Makes it possible to use Views in complex Pipelines.
- Calculates only the values that are actually needed.

### **An Important Note About Repeated Computation**

Because `adjacent_transform` is a lazy View, we should not assume that the result for each window is necessarily calculated only once.

If an Iterator is Dereferenced multiple times, the Transformation function may be invoked multiple times for the same window.

Therefore, it is preferable for the function being used to be a Pure Function whenever possible. In other words, it should produce the same result for the same input and should not depend on Side Effects.

For example, the following function is a suitable choice:

```
[](int a, int b) {
    return a + b;
}
```

However, a function that modifies an external counter each time it is invoked may produce unexpected behavior.

## **Type System Requirements and Limitations**

`adjacent_transform` imposes specific requirements on its input Range and Callable.

Understanding these requirements is essential for using it effectively.

### **The Forward Range Requirement**

One of the most important requirements is that the input Range must satisfy the `std::ranges::forward_range` concept.

In simple terms, the Range must support repeated traversal and allow Iterators to be retained in accordance with the requirements of Forward Iterators.

For this reason, not every Range that implements only the `input_range` concept is necessarily suitable for `adjacent_transform`.

For example, a Stream based on `std::istream_view` is generally only an Input Range and cannot be used directly as the input to this View.

```
#include <ranges>
#include <sstream>

int main() {
    std::istringstream stream{"10 20 30 40"};

    auto values = std::ranges::istream_view<int>(stream);

    // This does not satisfy the forward_range requirement.
    // auto result = values
    //     | std::views::adjacent_transform<2>(
    //         [](int a, int b) { return a + b; }
    //     );
}
```

To use data from such Streams, we can first store the data in a Container:

```
#include <iostream>
#include <ranges>
#include <sstream>
#include <vector>

int main() {
    std::istringstream stream{"10 20 30 40"};

    std::vector<int> values;

    for (int value : std::ranges::istream_view<int>(stream)) {
        values.push_back(value);
    }

    auto result = values
        | std::views::adjacent_transform<2>(
            [](int a, int b) {
                return b - a;
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
10 10 10
```

This approach incurs the cost of storing the data in a Container, but it provides a Range that can be traversed repeatedly.

### **The Requirement That N Be Greater Than Zero**

The window-size parameter must generally be greater than zero when using `adjacent_transform_view`.

Conceptually:

```
std::views::adjacent_transform<1>
std::views::adjacent_transform<2>
std::views::adjacent_transform<3>
```

are all valid cases.

However, the value zero is defined by the Standard with special restrictions and should not be treated as an ordinary window.

According to the standard specification, for a Forward Range, the zero case is equivalent to `views::zip_transform`. The restrictions associated with the relevant revised standard specification should also be taken into account.

In typical application design, if the goal is to transform individual elements, `std::views::transform` is a clearer and more appropriate choice.

### **Callable Requirements**

The input function must be able to receive exactly `N` arguments.

For example, in the following case:

```
std::views::adjacent_transform<3>(
    [](int a, int b, int c) {
        return a + b + c;
    }
);
```

the function must be invocable with three References corresponding to the input elements.

Conceptually, the Standard uses the `std::regular_invocable` constraints to check the Callable.

The function's return type must also not be `void`, and it must be usable as a Reference or Value.

An important point is that the function parameters do not have to be of type `int`. The function can use other suitable types, such as References, `const` References, or Generic Parameters.

For example:

```
auto result = values
    | std::views::adjacent_transform<2>(
        [](const auto& first, const auto& second) {
            return first < second;
        }
    );
```

This approach is particularly useful for Ranges whose elements are made up of complex types.

## **Examining the Implementation and Internal Structure**

To better understand the behavior of this feature, it is useful to examine the internal structure of `std::ranges::adjacent_transform_view`.

This Class Template is defined in the following Namespace:

```
std::ranges::adjacent_transform_view
```

Its general structure is as follows:

```
namespace std::ranges {

    template<
        forward_range V,
        std::move_constructible F,
        std::size_t N
    >
    requires
        view<V> &&
        (N > 0) &&
        std::is_object_v<F> &&
        std::regular_invocable<
            F&,
            std::ranges::range_reference_t<V>
        > &&
        std::invocable<F&>
    class adjacent_transform_view;

}
```

The code above is only an illustrative representation of the Template structure, not the complete standard Declaration. For `N` arguments, the corresponding Reference type must be repeated in the Constraint.

The main Template restrictions are:

- `V` must be a `view` and also a `forward_range`.
- Type `F` must be Move Constructible.
- The value of `N` must be greater than zero.
- Type `F` must be an Object Type.
- The function must be invocable with `N` arguments of the Reference type corresponding to the Range elements.
- The function's return type must be usable and must not be `void`.

### **Relationship with adjacent_view**

One interesting aspect of this feature's implementation is its internal use of `std::ranges::adjacent_view`.

In fact, `adjacent_transform_view` uses an internal View to manage adjacent windows.

Conceptually, the processing structure looks like this:

```
Original Range
      |
      v
adjacent_view<N>
      |
      v
Adjacent Elements
      |
      v
Transformation Function
      |
      v
Result View
```

For example, if the input contains five elements and the window size is 3, the adjacent windows are first created, and the Transformation function is then applied to each window.

An important point is that this conceptual structure should not be confused with creating a Container that stores all the windows. Views are designed to provide lazy access to data.

## **How Callable Objects Are Managed**

The input function is stored as part of the View's state in `adjacent_transform`.

This has several important implications.

### **Using a Lambda**

One of the most common ways to use this feature is with a Lambda Expression:

```
auto result = values
    | std::views::adjacent_transform<2>(
        [](int a, int b) {
            return a * b;
        }
    );
```

### **Using a Function Object**

In larger programs, the Transformation logic can be placed in a Function Object:

```
#include <iostream>
#include <ranges>
#include <vector>

struct Difference {
    int operator()(int first, int second) const {
        return second - first;
    }
};

int main() {
    std::vector<int> values{10, 15, 25, 40, 60};

    auto result = values
        | std::views::adjacent_transform<2>(Difference{});

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
5 10 15 20
```

Using a Function Object is appropriate when the processing logic is complex or is intended to be reused in several parts of a program.

### **Using a Generic Lambda**

When support for different data types is required, a Generic Lambda can be used:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<double> values{
        1.5, 2.5, 4.0, 7.0, 11.5
    };

    auto result = values
        | std::views::adjacent_transform<2>(
            [](const auto& a, const auto& b) {
                return b - a;
            }
        );

    for (auto value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
1 1.5 3 4.5
```

This approach provides greater flexibility when designing Generic Code.

## **Practical Applications of adjacent_transform**

This feature is useful in many algorithms that require comparing or processing adjacent elements.

### **Calculating Differences Between Consecutive Elements**

One common application is calculating changes between consecutive values.

Suppose we have temperature measurements for an environment:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<double> temperatures{
        18.5, 19.0, 20.5, 20.0, 22.5
    };

    auto changes = temperatures
        | std::views::pairwise_transform(
            [](double previous, double current) {
                return current - previous;
            }
        );

    for (double change : changes) {
        std::cout << change << '\n';
    }
}
```

Output:

```
0.5
1.5
-0.5
2.5
```

This approach is useful for analyzing changes over time, examining data trends, and calculating rates of change between consecutive measurements.

### **Calculating a Moving Average**

Another important application is calculating a Moving Average using a fixed-size window.

In the following example, the average of three consecutive elements is calculated:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<double> values{
        10, 20, 30, 40, 50, 60
    };

    auto movingAverage = values
        | std::views::adjacent_transform<3>(
            [](double a, double b, double c) {
                return (a + b + c) / 3.0;
            }
        );

    for (double value : movingAverage) {
        std::cout << value << ' ';
    }
}
```

Output:

```
20 30 40 50
```

In this example, each output represents the average of three consecutive values.

However, if the window size changes at runtime or we want to calculate a Moving Average over very large and variable windows, a dedicated algorithm that maintains a sliding sum may be more efficient.

### **Checking Whether Consecutive Elements Are Increasing**

This feature can also be used to examine the relationship between adjacent elements.

For example, we can check whether the next element is greater than the previous one:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        2, 5, 8, 4, 9
    };

    auto comparisons = values
        | std::views::pairwise_transform(
            [](int previous, int current) {
                return previous < current;
            }
        );

    for (bool result : comparisons) {
        std::cout << std::boolalpha << result << ' ';
    }
}
```

Output:

```
true true false true
```

This approach is useful for detecting changes in trend direction, identifying decreasing points, and checking the relative ordering of data.

### **Calculating an Approximate Derivative**

In numerical computations, differences between consecutive values can be used to approximate a derivative.

If we have two sets of values, `x` and `y`, we can calculate the rate of change of `y` with respect to `x` for consecutive points:

\\[ \frac{\Delta y}{\Delta x} = \frac{y\_{i+1}-y_i}{x\_{i+1}-x_i} \\]

For example:

```
#include <iostream>
#include <ranges>
#include <vector>

struct Point {
    double x;
    double y;
};

int main() {
    std::vector<Point> points{
        {0.0, 0.0},
        {1.0, 2.0},
        {2.0, 5.0},
        {4.0, 9.0}
    };

    auto slopes = points
        | std::views::pairwise_transform(
            [](const Point& first, const Point& second) {
                return (second.y - first.y)
                     / (second.x - first.x);
            }
        );

    for (double slope : slopes) {
        std::cout << slope << ' ';
    }
}
```

Output:

```
2 3 2
```

In this example, the slope between consecutive points is calculated.

Note that if the `x` coordinates of two points are equal, division by zero occurs. This case should be handled in real-world applications.

### **Calculating the Product of Several Consecutive Elements**

For numerical processing, larger windows can also be used:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        1, 2, 3, 4, 5
    };

    auto products = values
        | std::views::adjacent_transform<3>(
            [](int a, int b, int c) {
                return a * b * c;
            }
        );

    for (int value : products) {
        std::cout << value << ' ';
    }
}
```

Output:

```
6 24 60
```

This pattern is suitable for computations based on consecutive groups of a fixed size.

## **Combining adjacent_transform with Other Views**

One of the main advantages of Ranges is the ability to combine different Views in a single Pipeline.

`adjacent_transform` can also be combined with other Views.

### **Combining It with filter**

Suppose we only need positive differences between consecutive elements.

We can first calculate the differences and then keep only the positive values:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        10, 15, 12, 20, 18, 30
    };

    auto result = values
        | std::views::pairwise_transform(
            [](int a, int b) {
                return b - a;
            }
        )
        | std::views::filter(
            [](int difference) {
                return difference > 0;
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
5 8 12
```

In this Pipeline, the Transformation is performed first, and the results are then filtered according to the Predicate.

### **Combining It with transform**

The result of `adjacent_transform` can be processed again using `transform`.

For example, we can calculate the absolute difference between consecutive elements:

```
#include <cstdlib>
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        10, 15, 12, 20
    };

    auto result = values
        | std::views::pairwise_transform(
            [](int a, int b) {
                return b - a;
            }
        )
        | std::views::transform(
            [](int difference) {
                return std::abs(difference);
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
5 3 8
```

This approach makes it possible to separate different stages of processing.

### **Combining It with take**

If only the first few results are needed, we can use `std::views::take`:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        1, 3, 6, 10, 15, 21, 28
    };

    auto result = values
        | std::views::pairwise_transform(
            [](int a, int b) {
                return b - a;
            }
        )
        | std::views::take(3);

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
2 3 4
```

Because of Lazy Evaluation, only the results required for traversal are produced.

However, this does not guarantee that the function will not be invoked again if an Iterator is Dereferenced repeatedly.

### **Converting the Result into a Container**

If we need an actual Container instead of a View, we can Materialize the result.

In C++23, `std::ranges::to` is available for converting a Range into a Container:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        10, 20, 30, 40, 50
    };

    auto result = values
        | std::views::pairwise_transform(
            [](int a, int b) {
                return b - a;
            }
        );

    auto output = std::ranges::to<std::vector>(result);

    for (int value : output) {
        std::cout << value << ' ';
    }
}
```

Output:

```
10 10 10 10
```

In this case, the results are stored in a `std::vector` and are no longer dependent on lazy computation in the View.

This approach is suitable when the output will be used multiple times or when the results need to be stored independently.

## **Differences Between adjacent_transform and Similar Features**

The Ranges library contains several features that are similar to `adjacent_transform` in appearance or usage. However, each has a different purpose.

Understanding these differences helps us choose the most appropriate tool when designing an algorithm.

### **Comparison with std::views::transform**

`std::views::transform` is designed to apply a function to each individual element of a Range.

In contrast, `adjacent_transform` applies a function to multiple consecutive elements.

| Feature                      | `transform`    | `adjacent_transform` |
| ---------------------------- | -------------- | -------------------- |
| Number of function arguments | One element    | A fixed number, N    |
| Requires a Forward Range     | No             | Yes                  |
| Supports Lazy Evaluation     | Yes            | Yes                  |
| Processes adjacent elements  | No             | Yes                  |
| Overlapping windows          | Not applicable | Yes                  |

For example:

```
auto single = values
    | std::views::transform(
        [](int value) {
            return value * 2;
        }
    );

auto adjacent = values
    | std::views::adjacent_transform<2>(
        [](int first, int second) {
            return first + second;
        }
    );
```

In the first View, each element is processed independently. In the second View, two consecutive elements are passed to the function at each step.

### **Comparison with std::views::adjacent**

`std::views::adjacent` is also designed to extract consecutive groups of elements.

The main difference between these two features is their output.

- `adjacent` provides adjacent windows as Tuples of References.
- `adjacent_transform` invokes a function on each window and provides the result of that function.

For example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30, 40};

    auto windows = values | std::views::adjacent<2>;

    for (auto [first, second] : windows) {
        std::cout << first + second << ' ';
    }
}
```

Output:

```
30 50 70
```

The same operation can be performed more directly with `adjacent_transform`:

```
auto result = values
    | std::views::adjacent_transform<2>(
        [](int first, int second) {
            return first + second;
        }
    );
```

Therefore, if we need the windows themselves and the elements they contain, `adjacent` is a more suitable choice.

However, if we only need the result of a computation on each window, `adjacent_transform` is the more natural choice.

### **Comparison with std::views::slide**

`std::views::slide` also produces overlapping windows.

The important difference is that `slide` provides the windows themselves as output, whereas `adjacent_transform` produces the result of applying a function to those windows.

For example:

```
auto windows = values | std::views::slide(3);
```

In this case, each output element is a View of three consecutive elements.

In the following example, however, the average of each window is calculated:

```
auto averages = values
    | std::views::adjacent_transform<3>(
        [](int a, int b, int c) {
            return (a + b + c) / 3.0;
        }
    );
```

In summary:

| Feature              | Operation                                |
| -------------------- | ---------------------------------------- |
| `adjacent`           | Produces a Tuple of adjacent elements    |
| `slide`              | Produces adjacent windows as Subranges   |
| `adjacent_transform` | Computes a result from adjacent elements |

If you need to perform custom processing on a window of a specified size, `slide` can also be used together with `transform`.

### **Comparison with std::views::zip_transform**

`std::views::zip_transform` is designed to process corresponding elements from multiple different Ranges.

For example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> first{1, 2, 3};
    std::vector<int> second{10, 20, 30};

    auto result = std::views::zip_transform(
        [](int a, int b) {
            return a + b;
        },
        first,
        second
    );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
11 22 33
```

In this example, two different Ranges are traversed simultaneously.

In contrast, `adjacent_transform` receives multiple consecutive elements from a single Range.

This distinction is important when designing algorithms:

- Use `zip_transform` to process corresponding elements from multiple Ranges.
- Use `adjacent_transform` to process consecutive elements from a single Range.

## **Examining Iterator Properties**

To use this View effectively, we should also consider the properties of its Iterators.

### **Iterator Type**

The Iterators of `adjacent_transform_view` provide access to the results computed by the Callable.

These Iterators are designed for lazy traversal of the results, and their behavior is influenced by the Iterators of the internal View and the requirements of the Transformation.

An important point is that we should not assume, without examining the Constraints and Iterator properties, that every Iterator capability of the original Container is preserved identically in the output View.

For example, the fact that the input is a Forward Range does not mean that the output necessarily preserves all the Iterator categories supported by the input.

### **Accessing the Size with size**

If the underlying Range is a `sized_range`, the output View also provides access to its size.

For example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        10, 20, 30, 40, 50
    };

    auto result = values
        | std::views::adjacent_transform<3>(
            [](int a, int b, int c) {
                return a + b + c;
            }
        );

    std::cout << result.size();
}
```

Output:

```
3
```

In this example, the output size can be calculated without traversing all the elements.

However, the availability of the `size()` function is not guaranteed in every situation. It depends on whether the underlying Range is a `sized_range`.

### **Accessing the Original Range with base**

The `adjacent_transform_view` class provides a member function named `base` for accessing the original View.

This function can be used in two cases:

- When called on a `const` object or an Lvalue, it returns a copy of the original View if that View is Copy Constructible.
- When called on an Rvalue, it extracts the original View using Move semantics.

For example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{1, 2, 3, 4};

    auto result = values
        | std::views::pairwise_transform(
            [](int a, int b) {
                return a + b;
            }
        );

    auto originalView = result.base();

    for (int value : originalView) {
        std::cout << value << ' ';
    }
}
```

Output:

```
1 2 3 4
```

Note that `base()` does not necessarily return an independent Container. It provides the underlying View.

## **Lifetime and Memory Management Considerations**

One of the most important aspects of using Ranges is paying attention to the lifetime of the original Range.

In the following example:

```
std::vector<int> values{10, 20, 30, 40};

auto result = values
    | std::views::pairwise_transform(
        [](int a, int b) {
            return a + b;
        }
    );
```

The output View depends on the original Range and reads its elements from that Container.

Therefore, if the original Container is destroyed, using the View can result in Undefined Behavior.

For example, the following pattern is dangerous:

```
#include <ranges>
#include <vector>

auto createView() {
    std::vector<int> values{1, 2, 3, 4};

    return values
        | std::views::pairwise_transform(
            [](int a, int b) {
                return a + b;
            }
        );
}

int main() {
    auto result = createView();

    // The underlying vector has already been destroyed.
    // Iterating over result causes undefined behavior.
}
```

The reason for this problem is that a View generally does not own the data in the original Range.

In contrast, if the input Range is an Rvalue, the `views::all` mechanism can store it in an Owning View. As a result, the lifetime of the data becomes associated with the lifetime of the View.

However, it is important to remember that underlying Views and external References can still have their own lifetime restrictions.

### **An Important Note About Modifying the Original Data**

If the elements of the original Container are modified, the View may produce different results.

For example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30};

    auto result = values
        | std::views::pairwise_transform(
            [](int a, int b) {
                return a + b;
            }
        );

    values[1] = 100;

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
110 130
```

This behavior is a direct consequence of Lazy Evaluation.

The View has not copied the data independently. When calculating the results, it reads the current values of the elements in the original Range.

However, changing the size of the Container or performing an operation that invalidates its Iterators can make the View invalid.

## **Performance and Time Complexity**

In terms of performance, `adjacent_transform` is a suitable option for many operations involving overlapping windows.

If the number of input elements is `S` and the window size is `N`, the maximum number of windows that can be processed is `S - N + 1`.

Therefore, if the Transformation function has constant complexity, traversing the entire View has linear time complexity relative to the input size:

\\[ O(S) \\]

Of course, the actual complexity also depends on the Transformation function.

### **Is Additional Memory Allocated?**

`adjacent_transform` itself does not need a new Container to store all the output results.

This View typically stores the state associated with the Callable and the underlying View, and produces results when Dereferenced.

Therefore, compared with creating a new `std::vector`, it avoids allocating memory for the entire output.

However, if the Callable itself allocates memory or the result is converted into a Container, the costs associated with those operations still apply.

### **Are Adjacent Elements Read Again?**

In overlapping windows, some elements are used in multiple steps.

For example:

```
(A, B, C)
(B, C, D)
(C, D, E)
```

The elements `B` and `C` appear in multiple windows.

This does not mean that all input elements are copied at every step. The implementation uses Iterators and References corresponding to the elements of the Range.

However, the Transformation function can be invoked again on each Dereference, so its cost must be taken into account when analyzing performance.

### **The Importance of Callable Cost**

Suppose the Transformation function performs an expensive computation.

In such cases, if an Iterator is Dereferenced multiple times, the computation may be repeated.

To avoid unnecessary computations, we can store the results in a Container:

```
auto result = values
    | std::views::adjacent_transform<3>(
        [](int a, int b, int c) {
            return a + b + c;
        }
    );

auto cachedResults = std::ranges::to<std::vector>(result);
```

In this case, the Transformation is performed when the Container is created, and the results are stored for subsequent use.

## **Important Notes and Common Mistakes**

There are several common mistakes when using `adjacent_transform` that are worth considering from the beginning.

### **Using the Wrong Number of Lambda Parameters**

The number of function parameters must match the window size.

For example, the following code is invalid:

```
auto result = values
    | std::views::adjacent_transform<3>(
        [](int a, int b) {
            return a + b;
        }
    );
```

The window size is 3, but the function receives only two arguments.

To fix the problem:

```
auto result = values
    | std::views::adjacent_transform<3>(
        [](int a, int b, int c) {
            return a + b + c;
        }
    );
```

### **Using an Input Range**

As explained earlier, the input must be a `forward_range`.

Therefore, Ranges that support only Input Iterators cannot be used directly.

In such cases, the data must first be transferred to a suitable structure.

### **Assuming the Callable Is Invoked Only Once**

We should not assume that the Transformation function is invoked only once for each window.

Because of Lazy Evaluation, Dereferencing an Iterator again may cause the computation to be repeated.

Therefore, avoid unnecessary Side Effects in these functions.

### **Ignoring Lifetime**

A View generally does not own the original Container.

If the Container is destroyed or its Iterators become invalid, using the View may result in Undefined Behavior.

### **Using Large Windows Inappropriately**

If the window size is very large, writing a Lambda with many parameters may reduce code readability.

In such cases, we can use `std::views::slide` together with `std::views::transform` to pass the window to the function as a Range.

This approach provides greater flexibility for algorithms that need to work with the elements of a window using Iterators or Ranges.

### **Ignoring Return Type Requirements**

The Callable's return type must be usable.

For example, a function that returns `void` is not suitable for this View:

```
auto result = values
    | std::views::pairwise_transform(
        [](int a, int b) {
            std::cout << a + b;
        }
    );
```

Instead, return the required value:

```
auto result = values
    | std::views::pairwise_transform(
        [](int a, int b) {
            return a + b;
        }
    );
```

## **Advanced Design Considerations**

### **Choosing Between a View and a Container**

One important design decision is whether the output should remain a View or be converted into a Container.

Using a View is appropriate when:

- The data is needed only for traversal.
- We want to combine several Transformations.
- We do not need to store the results independently.
- We want to avoid allocating memory for the output.

Using a Container is appropriate when:

- The output will be used multiple times.
- The Transformation is expensive.
- The results must be independent of the original Range.
- The results need to be stored, modified, or moved.

### **Choosing the Window Size**

The window size should be selected according to the nature of the problem.

For example:

| Window Size | Typical Application                                                 |
| ----------- | ------------------------------------------------------------------- |
| 1           | Single-element Transformation; `transform` is usually more suitable |
| 2           | Comparing two consecutive elements and calculating differences      |
| 3           | Three-element Moving Average and local computations                 |
| 4 or more   | Processing consecutive patterns of a fixed size                     |

An important point is that the window size is determined at compile time.

If the algorithm requires a window whose size can vary at runtime, another approach, such as `slide` or a custom implementation, should be used.

### **Using a const View**

The `adjacent_transform_view` class also provides `begin()` and `end()` for the `const` case, but this capability depends on specific conditions.

These include:

- The underlying View must be usable as a Range in the `const` state.
- The Callable must be invocable with References to the elements in the `const` state.

Therefore, we should not assume that every View that can be traversed in a non-`const` state can necessarily be traversed in a `const` state as well.

When designing reusable Callables, it is preferable to consider `const` behavior too.

## **Compiler Support**

Since `std::views::adjacent_transform` is part of C++23, the Compiler and Standard Library being used must support this feature.

An important point is that C++23 support at the Compiler level and at the Library level are related but distinct matters.

For example, enabling the following Standard option does not, by itself, guarantee that all the required features have been implemented:

```
-std=c++23
```

In different projects, it is best to verify support for the required feature with a test program.

### **Checking Feature Support with a Simple Program**

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{1, 2, 3, 4};

    auto result = values
        | std::views::pairwise_transform(
            [](int a, int b) {
                return a + b;
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Expected output:

```
3 5 7
```

If a Compilation error occurs, first check the Compiler version, the Standard Library version, and their level of support for Ranges in C++23.

## **Conclusion**

`std::views::adjacent_transform` is a useful feature of Ranges in C++23 that simplifies the processing of consecutive, adjacent elements.

It allows developers to implement Sliding Window operations declaratively, without manually managing multiple Iterators.

Its most important characteristics include:

- Receiving a fixed number of adjacent elements at each step.
- Invoking a Callable on each window.
- Producing a Lazy View instead of a new Container.
- Supporting Ranges-based Pipelines.
- Allowing different window sizes to be specified at compile time.
- Providing the `std::views::pairwise_transform` alias for processing two adjacent elements.
- Requiring a `forward_range` as the input Range.
- Supporting composition with Views such as `filter`, `transform`, and `take`.

When choosing between similar features, it is also important to understand their differences:

- For independently transforming each element, `std::views::transform` is appropriate.
- To extract adjacent windows as Tuples, use `std::views::adjacent`.
- To obtain overlapping windows as Subranges, `std::views::slide` is a suitable choice.
- To process corresponding elements from multiple Ranges, use `std::views::zip_transform`.
- To calculate results directly from consecutive elements of a single Range, `std::views::adjacent_transform` is a suitable choice.

Overall, `adjacent_transform` is a useful tool for writing modern, readable, and composable algorithms in C++23, especially when the processing logic depends on relationships between consecutive elements.

## **References**

For more information about the standard, Constraints, Iterator structure, and additional examples, refer to the following resources:

- [cppreference – std::views::adjacent_transform](https://en.cppreference.com/w/cpp/ranges/adjacent_transform_view?utm_source=chatgpt.com)
- [C++ Working Draft – Adjacent Transform View](https://eel.is/c++draft/range.adjacent.transform?utm_source=chatgpt.com)
- [C++ Working Draft – Adjacent View](https://eel.is/c++draft/range.adjacent?utm_source=chatgpt.com)
- [C++ Working Draft – Slide View](https://eel.is/c++draft/range.slide?utm_source=chatgpt.com)
- [cppreference – C++ Ranges Library](https://en.cppreference.com/w/cpp/ranges?utm_source=chatgpt.com)

## **🤝 Contributions**

---

## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>