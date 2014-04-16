# std::reduce
###### Defined in header <experimental/numeric>

```
#!c++

template<class InputIterator>
typename iterator_traits<InputIterator>::value_type
reduce(InputIterator first, InputIterator last);
```

```
#!c++

template<class ExecutionPolicy, class InputIterator>
typename iterator_traits<InputIterator>::value_type
reduce(ExecutionPolicy &&exec, InputIterator first, InputIterator last);
```
Computes the sum of T{0} and the elements in the range [first,last) using the `operator+`.
***

```
#!c++

template<class InputIterator, class T>
T reduce(InputIterator first, InputIterator last, T init);
```

```
#!c++

template<class ExecutionPolicy, class InputIterator, class T>
T reduce(ExecutionPolicy &&exec,InputIterator first, InputIterator last, T init);
```

```
#!c++

template<class InputIterator, class T, class BinaryOperation>
T reduce(InputIterator first, InputIterator last, T init, BinaryOperation binary_op);
```

```
#!c++

template<class ExecutionPolicy, class InputIterator, class T, class BinaryOperation>
T reduce(ExecutionPolicy &&exec,InputIterator first, InputIterator last, T init,
         BinaryOperation binary_op);
```
Computes the reduction of init and the elements in the range [first,last) using the `operator+` or the binary operator provided.

## Parameters
|  |  | 
|||-
| **exec** | the Execution Policy 
| **first**, **last** | the range for which the value is set
| **init** | the initial value 
| **binary_op** | the reduction operator.

## Return value
The result of the sum of T(0) or init and the elements in the range [first,last).
Sums of elements are evaluated with `operator+` or binary_op.
The order of operands of the sum is unspecified.

## Complexity
O(last - first).

## Example

```
#!c++

#include <parallel>
#include <vector>
#include <iostream>
 
int main()
{
    std::vector<int> v1{1,2,3,4,5,6};
    std::cerr << std::reduce(std::execution_policy::par, v1.begin(), v1.end()) << std::endl;
}
```

Output:
```
21
```
