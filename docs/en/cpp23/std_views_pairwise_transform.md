<div align="center">

[🇺🇸 English](./std_views_pairwise_transform.md) | [🇮🇷 فارسی](../../fa/cpp23/std_views_pairwise_transform.md)

</div>

---

# **A Comprehensive Guide to&#x20;**`std::views::pairwise_transform`**&#x20;in C++23**

## **Introduction**

The Ranges library, introduced in C++20 and further extended in C++23, provides powerful capabilities for processing collections of data in a declarative manner through Composition. One of the useful features in this library is Views, which allow operations to be performed on elements of a Range without requiring the creation of an intermediate Container.

The `std::views::pairwise_transform` feature, introduced in C++23, makes it possible to apply a binary function (Binary Callable) to every pair of consecutive elements in a Range.

This feature is particularly useful when processing an element depends on its neighboring element. For example:

- Calculating differences between consecutive elements of an array.
- Calculating price changes over consecutive time intervals.
- Examining relationships between consecutive points along a path.
- Computing approximate derivatives from discrete data.
- Processing consecutive pairs in statistical and numerical algorithms.

The main advantage of this feature is that such operations can be expressed as a Lazy View. This means results are calculated only when they are accessed during iteration, without requiring an intermediate Container.

## **Introduction to the Feature and Its Place in the Standard**

The `std::views::pairwise_transform` feature is part of the standard library's `<ranges>` header and is available starting with C++23.

It is actually an alias for `std::views::adjacent_transform<2>`. Therefore, both have identical behavior, limitations, and usage characteristics.

To use this feature, include the following header:

```
#include <ranges>
```

The `std::views` namespace is also an alias for `std::ranges::views`. Consequently, both of the following access paths are available:

```
std::views::pairwise_transform
std::ranges::views::pairwise_transform
```

Using `std::views` is generally more common and readable.

### **The Difference Between Pairwise and Pairwise Transform**

To better understand the design of this feature, it is useful to examine it alongside `std::views::pairwise`.

- `std::views::pairwise` exposes two consecutive elements as a pair.
- `std::views::pairwise_transform` passes two consecutive elements to a function and produces the result of that function as an element of the output View.

For example, suppose the input is:

```
10, 20, 35, 50
```

The conceptual output of `pairwise` is:

```
(10, 20), (20, 35), (35, 50)
```

However, if we use `pairwise_transform` with a subtraction function, the output is:

```
10, 15, 15
```

In this example, the function is applied to each consecutive pair:

```
20 - 10 = 10
35 - 20 = 15
50 - 35 = 15
```

Therefore, this feature is particularly suitable when we need to calculate a new value from pairs of consecutive elements rather than simply access the pairs themselves.

## **Understanding How It Works and Processes Elements**

### **The Consecutive Element Processing Model**

Suppose we have a Range containing `N` elements:

```
[a0, a1, a2, a3, ..., aN-1]
```

The `pairwise_transform` feature moves a Sliding Window of fixed size 2 across these elements.

At each step, two consecutive elements are passed to the transformation function:

```
F(a0, a1)
F(a1, a2)
F(a2, a3)
...
F(aN-2, aN-1)
```

Therefore, the number of output elements is:

\\[ \text{OutputSize} = \begin{cases} N-1 & N \geq 2 \\\ 0 & N < 2 \end{cases} \\]

For example, if a Range contains six elements, exactly five results will be produced.

The important point is that the last input element is not processed independently because a complete pair requires a subsequent element.

### **Understanding Sliding Window**

One of the fundamental concepts behind this feature is Sliding Window.

In this approach, a window of a fixed size moves across the data, exposing a subset of consecutive elements at each step for processing.

In `pairwise_transform`, the window size is always 2.

These windows overlap, meaning that the second element of each pair becomes the first element of the next pair.

### **Understanding Lazy Evaluation**

One of the most important characteristics of `pairwise_transform` is its use of Lazy Evaluation.

Under this model, output elements are not calculated when the View is created. Instead, the transformation operation is performed when the corresponding element is accessed through an Iterator.

For example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 35, 50};

    auto differences = numbers
        | std::views::pairwise_transform(
            [](int a, int b) {
                std::cout << "Transforming: "
                          << a << ", " << b << '\n';

                return b - a;
            }
        );

    std::cout << "View created\n";

    for (int value : differences) {
        std::cout << "Result: " << value << '\n';
    }
}
```

Output:

```
View created
Transforming: 10, 20
Result: 10
Transforming: 20, 35
Result: 15
Transforming: 35, 50
Result: 15
```

As demonstrated, creating the View does not execute the transformation function. The function is called when the Iterator is dereferenced and an output value is requested.

This behavior provides several important advantages:

- It avoids calculating results that are never consumed.
- It allows multiple Range Adaptors to be combined without creating intermediate Containers.
- It is suitable for processing large collections and data streams.
- It makes it possible to restrict processing to a specific number of results.

However, Lazy Evaluation does not mean that results are cached. If an output element is dereferenced multiple times, the transformation function may be executed multiple times.

## **Syntax and Usage**

### **Basic Construction Syntax**

The basic syntax for using this feature is:

```
std::views::pairwise_transform(function)
```

This form is designed for use in a Pipeline:

```
auto result = range
    | std::views::pairwise_transform(function);
```

Alternatively, the Range and function can be passed directly to the Adaptor:

```
auto result = std::views::pairwise_transform(
    range,
    function
);
```

Both approaches are semantically equivalent.

### **Transformation Function Requirements**

The supplied function must be capable of accepting two arguments because two consecutive elements from the Range are passed to it at each step.

For example:

```
auto subtract = [](int a, int b) {
    return b - a;
};
```

This function can be used as follows:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{5, 12, 20, 31};

    auto result = values
        | std::views::pairwise_transform(
            [](int first, int second) {
                return second - first;
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
7 8 11
```

The function parameter types must be compatible with the Reference Type of the Range elements.

For better reusability, Generic parameters can be used:

```
auto operation = [](const auto& first, const auto& second) {
    return second - first;
};
```

This approach is useful when the function is intended to work with multiple data types.

### **Using a Function Object**

A Lambda is not the only way to define a transformation function. A Function Object, or Functor, can also be used.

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
    std::vector<int> values{10, 15, 25, 40};

    auto differences = values
        | std::views::pairwise_transform(Difference{});

    for (int value : differences) {
        std::cout << value << ' ';
    }
}
```

Output:

```
5 10 15
```

Using a Functor is useful when the transformation logic is complex, when internal State needs to be maintained, or when an operation is intended to be reused in multiple parts of a program.

### **Using a Function Pointer**

A Function Pointer can also be passed to this Adaptor:

```
#include <iostream>
#include <ranges>
#include <vector>

int add(int first, int second) {
    return first + second;
}

int main() {
    std::vector<int> values{1, 2, 3, 4};

    auto result = values
        | std::views::pairwise_transform(&add);

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
3 5 7
```

## **Practical Examples and Applications**

### **Calculating Differences Between Consecutive Elements**

One of the most common applications of this feature is calculating differences between consecutive elements.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> temperatures{
        18, 20, 19, 23, 27, 25
    };

    auto changes = temperatures
        | std::views::pairwise_transform(
            [](int previous, int current) {
                return current - previous;
            }
        );

    for (int change : changes) {
        std::cout << change << ' ';
    }
}
```

Output:

```
2 -1 4 4 -2
```

In this example, each output represents the temperature change relative to the previous measurement.

This approach is useful in time-series analysis, sensor data processing, and financial data analysis.

### **Checking Whether Values Increase or Decrease**

Sometimes the goal of comparing consecutive elements is not to calculate a numerical value. Instead, we may want to determine whether the current value is greater than the previous one.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> prices{
        100, 110, 105, 120, 130
    };

    auto increased = prices
        | std::views::pairwise_transform(
            [](int previous, int current) {
                return current > previous;
            }
        );

    for (bool value : increased) {
        std::cout << std::boolalpha << value << ' ';
    }
}
```

Output:

```
true false true true
```

In this example, the output is a Range of Boolean values indicating whether the price increased between consecutive elements.

### **Calculating Distances Between Consecutive Points**

In geometry and path processing applications, we may need to calculate the distance between consecutive points.

```
#include <cmath>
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
        {3.0, 4.0},
        {6.0, 8.0},
        {6.0, 14.0}
    };

    auto distances = points
        | std::views::pairwise_transform(
            [](const Point& first, const Point& second) {
                const double dx = second.x - first.x;
                const double dy = second.y - first.y;

                return std::hypot(dx, dy);
            }
        );

    for (double distance : distances) {
        std::cout << distance << '\n';
    }
}
```

Output:

```
5
5
6
```

In this example, each pair of consecutive points is passed to the function, which calculates the Euclidean distance between them.

### **Calculating the Rate of Change**

In many scientific and engineering applications, calculating the difference between two values is not sufficient. We also need the rate of change.

For example, if we have timestamps and measured values, we can calculate the rate of change by dividing the difference between the values by the difference between their timestamps.

```
#include <iostream>
#include <ranges>
#include <vector>

struct Measurement {
    double time;
    double value;
};

int main() {
    std::vector<Measurement> measurements{
        {0.0, 10.0},
        {2.0, 18.0},
        {5.0, 30.0},
        {9.0, 42.0}
    };

    auto rates = measurements
        | std::views::pairwise_transform(
            [](const Measurement& previous,
               const Measurement& current) {
                const double deltaTime =
                    current.time - previous.time;

                return (current.value - previous.value)
                       / deltaTime;
            }
        );

    for (double rate : rates) {
        std::cout << rate << '\n';
    }
}
```

Output:

```
4
4
3
```

This example calculates an approximate derivative using the Finite Difference method for each consecutive interval.

An important consideration in real-world applications is ensuring that `deltaTime` is not zero.

### **Combining with Filter**

One of the main advantages of Range Adaptors is their ability to be composed.

For example, we can first calculate the differences between consecutive elements and then keep only positive values.

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        10, 15, 12, 20, 18, 30
    };

    auto positiveChanges = values
        | std::views::pairwise_transform(
            [](int previous, int current) {
                return current - previous;
            }
        )
        | std::views::filter(
            [](int change) {
                return change > 0;
            }
        );

    for (int value : positiveChanges) {
        std::cout << value << ' ';
    }
}
```

Output:

```
5 8 12
```

In this Pipeline, the differences are calculated first, after which negative and zero values are removed.

The order of Adaptors matters because Filter is applied to the transformed results, not to the original elements.

### **Limiting the Number of Results with Take**

Sometimes we only need a specific number of results.

We can use `std::views::take` for this purpose:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        10, 20, 30, 40, 50, 60
    };

    auto result = values
        | std::views::pairwise_transform(
            [](int first, int second) {
                return second - first;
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
10 10 10
```

In this example, only the first three results are consumed, so calculating subsequent results is unnecessary for this iteration.

### **Converting the Result into a Container**

Since the output of `pairwise_transform` is a View, we can convert it into a Container when persistent storage of the results is required.

In C++23, `std::ranges::to` can be used:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        10, 20, 35, 50
    };

    auto differences = values
        | std::views::pairwise_transform(
            [](int first, int second) {
                return second - first;
            }
        )
        | std::ranges::to<std::vector>();

    for (int value : differences) {
        std::cout << value << ' ';
    }
}
```

Output:

```
10 15 15
```

In this case, the results are actually stored in a `std::vector` and are no longer dependent on the original Range for their computation.

This approach is appropriate when the results need to be reused multiple times or when an independent Container is required.

## **Technical Details and Standard Requirements**

### **Input Range Requirements**

One important consideration when using this feature is the type of the input Range.

Unlike some simpler Range Adaptors that can work with an `input_range`, `pairwise_transform` requires a `forward_range`.

The reason for this requirement is that accessing two consecutive elements requires the implementation to advance an Iterator by one position and read the next element without losing the ability to iterate again.

Consequently, the input Range must model at least `std::ranges::forward_range`.

Some examples of compatible Ranges include:

- `std::vector`
- `std::array`
- `std::list`
- `std::forward_list`
- `std::views::iota`

However, exact compatibility also depends on whether the resulting View satisfies the relevant requirements.

### **Output Iterator Category**

An important characteristic of `adjacent_transform_view` is that it always models at least a `forward_range`.

When the original Range provides additional capabilities, the resulting View can preserve those capabilities as well.

| Input Range capability | Output View capability             |
| ---------------------- | ---------------------------------- |
| `forward_range`        | Always supported                   |
| `bidirectional_range`  | Supported if the input supports it |
| `random_access_range`  | Supported if the input supports it |
| `sized_range`          | Supported if the input supports it |

For example, if the input is a `std::vector`, the output can also provide Random Access capabilities.

Example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30, 40, 50};

    auto result = values
        | std::views::pairwise_transform(
            [](int first, int second) {
                return first + second;
            }
        );

    std::cout << result[0] << '\n';
    std::cout << result[1] << '\n';
    std::cout << result[2] << '\n';
}
```

Output:

```
30
50
70
```

In this example, direct access to output elements through `operator[]` is available.

However, we should not assume that every View produced by `pairwise_transform` is necessarily Random Access.

### **Handling Small and Empty Ranges**

An important Edge Case occurs when the input Range contains fewer than two elements.

If the Range is empty:

```
std::vector<int> values{};

auto result = values
    | std::views::pairwise_transform(
        [](int a, int b) {
            return a + b;
        }
    );
```

The output will be an empty View.

The same behavior applies when the Range contains only one element:

```
std::vector<int> values{10};

auto result = values
    | std::views::pairwise_transform(
        [](int a, int b) {
            return a + b;
        }
    );
```

In this case, there is also no complete pair available to pass to the function.

In general, when the input contains fewer than two elements, the transformation function is never invoked during a normal iteration.

### **Callable Requirements**

The transformation function must satisfy the requirements associated with `regular_invocable`.

In summary, this concept describes a Callable that can be invoked with the required arguments and whose behavior is consistent with the semantic requirements of `regular_invocable`.

For this feature, the function must be invocable with two values of type `std::ranges::range_reference_t<V>`.

Additionally, the function type must:

- Be an Object Type.
- Be Move Constructible.
- Be invocable through a non-constant Reference to the function object.
- Produce a valid referenceable result type.

These requirements are evaluated by the Compiler during Constraint checking and template instantiation.

### **An Important Note About Const-Callable Functions**

It is preferable to design the transformation function so that it can be invoked through a non-constant object and, when necessary, through a constant object.

For example:

```
auto operation = [](int first, int second) {
    return first + second;
};
```

By default, this Lambda has a `const` call operator and is suitable for normal use with this Adaptor.

In contrast, Lambdas that use `mutable` require more careful design:

```
auto operation = [counter = 0](int first, int second) mutable {
    ++counter;
    return first + second;
};
```

This Lambda satisfies the non-constant invocation requirement, but it maintains internal State.

Using such a function can make the processing result depend on the order and number of times an Iterator is dereferenced.

For this reason, transformation Callables are generally best designed to be Stateless and free of Side Effects whenever possible.

## **Reference and Lifetime Management**

### **How Input Elements Are Accessed**

One important consideration when using `pairwise_transform` professionally is how input elements are passed to the function.

Elements are read directly from the original Range and are not necessarily copied.

For example:

```
#include <iostream>
#include <ranges>
#include <string>
#include <vector>

int main() {
    std::vector<std::string> words{
        "Modern", "C++", "Ranges"
    };

    auto result = words
        | std::views::pairwise_transform(
            [](const std::string& first,
               const std::string& second) {
                return first + " " + second;
            }
        );

    for (const auto& value : result) {
        std::cout << value << '\n';
    }
}
```

Output:

```
Modern C++
C++ Ranges
```

In this example, the input elements are received through constant References, so copying the input strings is unnecessary.

However, a new output string is created because string concatenation produces a new result.

### **The Difference Between Input References and Output Values**

It is important to distinguish between the types of the function's input parameters and its return type.

The function parameters can be References, while the function result can be an independent value, a Reference, or another type that satisfies the standard's requirements.

For example, the following code returns a new numerical value:

```
auto result = values
    | std::views::pairwise_transform(
        [](const auto& first, const auto& second) {
            return first + second;
        }
    );
```

However, if the function returns a Reference, the View's result may remain dependent on the lifetime of the original Range.

Therefore, the lifetime of data exposed through References must be handled carefully.

### **Lifetime Management with Temporary Ranges**

One of the advantages of Ranges is the ability to work with temporary Ranges.

For example:

```
#include <iostream>
#include <ranges>

int main() {
    auto result = std::views::iota(1, 6)
        | std::views::pairwise_transform(
            [](int first, int second) {
                return first + second;
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
3 5 7 9
```

In this example, `iota_view` is used as a temporary Range in the Pipeline.

The Ranges library manages the ownership of input Ranges through mechanisms such as `views::all` and `owning_view`, depending on the input type.

However, if a Lambda or Function Object captures external variables by Reference, the lifetime of those variables is still the programmer's responsibility.

For example, the following View depends on external variables:

```
#include <ranges>
#include <vector>

auto createView() {
    int offset = 10;

    std::vector<int> values{1, 2, 3, 4};

    return values
        | std::views::pairwise_transform(
            [&offset](int first, int second) {
                return first + second + offset;
            }
        );
}
```

There are two problems in this example:

- The `values` variable is destroyed when the function returns, so the View cannot continue to depend on it.
- The `offset` variable is also destroyed when the function returns, leaving the Lambda with an invalid Reference.

Therefore, this function returns an invalid View.

To solve this problem, independent values or appropriate ownership mechanisms should be used.

## **Differences from Similar Ranges Features**

### **Comparison with std::views::pairwise**

The `std::views::pairwise` feature is designed to create pairs of consecutive elements, whereas `pairwise_transform` directly produces the result of applying a function to those pairs.

Example using `pairwise`:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30, 40};

    auto pairs = values | std::views::pairwise;

    for (auto [first, second] : pairs) {
        std::cout << first << ", " << second << '\n';
    }
}
```

Output:

```
10, 20
20, 30
30, 40
```

The same operation can be performed with `pairwise_transform` as follows:

```
auto sums = values
    | std::views::pairwise_transform(
        [](int first, int second) {
            return first + second;
        }
    );
```

When choosing between these two features, consider the required output:

- If you need the pairs themselves, `pairwise` is a suitable choice.
- If you need the result of processing the pairs, `pairwise_transform` is generally more appropriate.

### **Comparison with std::views::adjacent_transform**

The `std::views::adjacent_transform` feature is a more general version of `pairwise_transform`.

The main difference is the size of the processing window.

With `adjacent_transform`, the number of consecutive elements can be specified through a Template parameter:

```
std::views::adjacent_transform<N>(function)
```

However, the window size in `pairwise_transform` is always 2.

For example, if we want to pass three consecutive elements to a function:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{
        1, 2, 3, 4, 5
    };

    auto result = values
        | std::views::adjacent_transform<3>(
            [](int first, int second, int third) {
                return first + second + third;
            }
        );

    for (int value : result) {
        std::cout << value << ' ';
    }
}
```

Output:

```
6 9 12
```

In this example, the processing windows are:

```
(1, 2, 3)
(2, 3, 4)
(3, 4, 5)
```

Therefore, if the window size needs to be configurable, `adjacent_transform` is the more appropriate choice.

### **Comparison with std::views::transform**

The `std::views::transform` feature processes each element independently.

In contrast, `pairwise_transform` requires two consecutive elements.

For example:

```
auto result = values
    | std::views::transform(
        [](int value) {
            return value * 2;
        }
    );
```

In this case, each element is independently multiplied by two.

However, in the following example, each result depends on two consecutive elements:

```
auto result = values
    | std::views::pairwise_transform(
        [](int first, int second) {
            return second - first;
        }
    );
```

Therefore, choosing between these two features depends on whether the operation requires access to neighboring elements.

### **Comparison with std::views::zip_transform**

The `std::views::zip_transform` feature is designed to process corresponding elements from multiple Ranges.

For example, if we have two separate collections and want to combine their corresponding elements using a function, this feature is appropriate.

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

The main difference between these two features is how elements are selected:

- `pairwise_transform` selects two adjacent elements from a single Range.
- `zip_transform` selects corresponding elements from multiple Ranges.

## **Time and Performance Complexity**

### **Time Complexity**

Creating a `pairwise_transform` View generally has constant cost because input elements are not processed at this stage.

During iteration, the transformation function is invoked once for each output element.

If the input contains `N` elements, the number of results is at most `N - 1`.

Therefore, if the cost of executing the transformation function is `F`, the overall cost of a complete iteration is approximately:

\\[ O(N \times F) \\]

If the transformation function has constant cost, the overall time complexity is:

\\[ O(N) \\]

### **Space Complexity**

This feature does not require separate memory to store all output results.

The View only maintains the information required to access the original Range and the transformation function.

Therefore, the additional space required by the View itself is constant:

\\[ O(1) \\]

However, this does not include memory used by the Range or by the transformation function itself.

If the output is converted into a Container using `std::ranges::to`, the memory required to store the results must also be considered.

### **Comparison with Manual Implementation**

Before C++23, this type of operation was commonly implemented using Iterators or manual loops.

For example:

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> values{
        10, 20, 35, 50
    };

    for (auto it = values.begin();
         it != values.end() && std::next(it) != values.end();
         ++it) {

        auto next = std::next(it);

        std::cout << (*next - *it) << ' ';
    }
}
```

This approach is perfectly valid and can still be appropriate in certain situations.

However, using `pairwise_transform` provides several advantages:

- The code is shorter and more expressive.
- Processing logic is separated from iteration mechanics.
- Composition with other Range Adaptors is supported.
- Manual Iterator management is unnecessary.
- Pipelines can be reused more easily.

Nevertheless, using a View does not necessarily make a program faster. Benchmarking should be performed in performance-sensitive applications.

## **Important Considerations and Common Mistakes**

### **Reversing the Argument Order**

One common mistake is assuming an incorrect order for the transformation function's arguments.

At each step, the previous element is passed first, followed by the next element.

Therefore:

```
[](int previous, int current) {
    return current - previous;
}
```

Produces different results from:

```
[](int previous, int current) {
    return previous - current;
}
```

Argument order is particularly important in calculations such as differences, approximate derivatives, and rates of change.

### **Incorrectly Assuming the Number of Output Elements**

The number of output elements is not equal to the number of input elements.

For an input Range containing `N` elements, the number of results is `N - 1`, provided that `N` is at least 2.

This matters when accessing elements by Index or allocating memory for the output.

### **Using an Input Range**

You should not assume that every iterable Range can be passed to this Adaptor.

For example, a typical `std::ranges::istream_view` is only an `input_range` and does not satisfy the `forward_range` requirements.

Therefore, using it directly with `pairwise_transform` is invalid.

If the data comes from a Stream, an appropriate approach is to first store it in a structure that supports Forward Iteration, such as a suitable Container.

### **Assuming Results Are Cached**

Creating a View does not mean that the calculated results are stored.

For example:

```
auto result = values
    | std::views::pairwise_transform(
        [](int first, int second) {
            return first + second;
        }
    );
```

If an output element is read multiple times, the transformation function may be executed multiple times for the same pair.

Therefore, if the transformation function is computationally expensive or has Side Effects, this behavior must be considered during program design.

### **Modifying the Original Range While Using the View**

Since the View depends on the original Range, modifying the original data can affect subsequent results.

For example:

```
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values{10, 20, 30};

    auto result = values
        | std::views::pairwise_transform(
            [](int first, int second) {
                return first + second;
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

In this example, the View is iterated after the original data has been modified, so it observes the updated values.

Keep in mind that modifying the size of Containers such as `std::vector` may invalidate existing Iterators and References. Consequently, operations that invalidate the Iterators of the original Range should not be performed while the View is being used.

### **Using Operations with Side Effects**

The transformation function should ideally be responsible only for calculating the result.

For example, operations such as printing information, modifying external State, or incrementing an external counter inside the transformation function can make program behavior dependent on the iteration pattern and the number of times elements are accessed.

Since the View uses Lazy Evaluation, the execution time of the function depends on when its results are consumed.

Therefore, for operations that must execute exactly once, it is preferable to Materialize the View into an independent Container and then perform the desired operations on that Container.

## **Limitations and Design Considerations**

### **No Support for Arbitrary Window Sizes**

The `pairwise_transform` feature is designed exclusively for two-element windows.

If three, four, or more consecutive elements are required, use `std::views::adjacent_transform<N>`.

### **No Independent Output Storage**

The output of this feature is a View, not a Container.

Consequently, results are calculated during iteration and are not stored by default.

If independent output storage is required, use a Container or Range Conversion.

### **Dependency on the Original Range**

If the original Range is a Container and the View retains References to it, the View must not outlive the Container.

Additionally, the validity of Iterators and References associated with the Container must be maintained.

### **Forward Iteration Requirement**

This Adaptor is not suitable for Ranges that only support Input Iteration.

Therefore, the Iterator Category of the input should be considered when designing Stream-based Pipelines.

### **Potential Repeated Execution of the Transformation Function**

Since results are not cached, repeated dereferencing can cause calculations to be repeated.

This is particularly important for functions with Side Effects or computationally expensive operations.

## **Compiler Support**

The `std::views::pairwise_transform` feature belongs to the C++23 standard. Therefore, using it requires a Compiler and Standard Library with appropriate support for C++23 Ranges.

Simply enabling the C++23 language mode in a Compiler does not guarantee that every standard library feature will be available.

The following Feature-test Macro can be used to check for the availability of the relevant functionality:

```
#include <ranges>

#ifndef __cpp_lib_ranges_zip
#error "C++23 ranges zip facilities are not supported"
#endif

#if __cpp_lib_ranges_zip < 202110L
#error "Insufficient ranges zip support"
#endif
```

The value `202110L` is associated with a collection of features that includes:

- `std::ranges::zip_view`
- `std::ranges::zip_transform_view`
- `std::ranges::adjacent_view`
- `std::ranges::adjacent_transform_view`

Since `pairwise_transform` belongs to this feature set, this Macro is useful for checking related library support.

An important distinction is that language support and Standard Library support are separate matters. Different versions of the same Compiler may also provide different levels of support depending on the version of the accompanying Standard Library.

To determine the exact support status, consult the documentation for the Compiler and Standard Library being used.

## **Choosing the Appropriate Feature**

The following table can help when selecting the appropriate Range Adaptor:

| Programming requirement                                | Recommended feature            |
| ------------------------------------------------------ | ------------------------------ |
| Processing each element independently                  | `views::transform`             |
| Accessing pairs of consecutive elements                | `views::pairwise`              |
| Processing two consecutive elements                    | `views::pairwise_transform`    |
| Processing N consecutive elements                      | `views::adjacent_transform<N>` |
| Obtaining consecutive windows                          | `views::adjacent<N>`           |
| Processing corresponding elements from multiple Ranges | `views::zip_transform`         |
| Obtaining sliding windows                              | `views::slide`                 |
| Dividing data into non-overlapping groups              | `views::chunk`                 |

## **Conclusion**

The `std::views::pairwise_transform` feature is a useful component of the Ranges library introduced in C++23. It provides a direct way to process two consecutive elements of a Range.

It is essentially a specialized version of `std::views::adjacent_transform<2>` and is designed for operations whose results depend on two neighboring elements.

Its most important characteristics include:

- Using a Sliding Window with a fixed size of 2.
- Supporting Lazy Evaluation.
- Eliminating the need to create intermediate Containers.
- Supporting Composition with other Range Adaptors.
- Supporting Forward, Bidirectional, and Random Access Iteration according to the capabilities of the input Range.
- Producing exactly one fewer result than the number of input elements, provided that the input contains at least two elements.
- Supporting Lambdas, Functors, and Function Pointers.

On the other hand, limitations such as the requirement for a `forward_range`, the absence of result caching, and the dependency on the lifetime of the input data must be considered during software design.

Overall, whenever two consecutive elements of a collection need to be compared or processed together, `std::views::pairwise_transform` can provide a readable and modern alternative to manual loops and direct Iterator management.

## **References and Further Reading**

The following resources are recommended for further study and for examining the formal specification:

- [cppreference – std::ranges::adjacent_transform_view and std::views::pairwise_transform](https://en.cppreference.com/w/cpp/ranges/adjacent_transform_view?utm_source=chatgpt.com)
- [cppreference – std::ranges::adjacent_view and std::views::pairwise](https://en.cppreference.com/w/cpp/ranges/adjacent_view?utm_source=chatgpt.com)
- [cppreference – Ranges Library](https://en.cppreference.com/w/cpp/ranges?utm_source=chatgpt.com)
- [ISO C++ – C++23 Standard](https://www.iso.org/standard/83626.html?utm_source=chatgpt.com)
- [C++ Standard Draft – Working Draft](https://eel.is/c++draft/range.adjacent.transform?utm_source=chatgpt.com)

For a detailed understanding of the formal behavior of this feature, section `[range.adjacent.transform]` of the C++23 standard is the primary reference.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>