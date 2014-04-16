# std::generate, std::generate_n
###### Defined in header <experimental/algorithm>

```
#!c++

template<class ExecutionPolicy, class ForwardIterator, class Generator>
void generate(ExecutionPolicy &&exec, ForwardIterator first, ForwardIterator last, Generator gen);
```

```
#!c++

template<class ExecutionPolicy, class OutputIterator, class Size, class Generator>
OutputIterator generate_n(ExecutionPolicy &&exec, OutputIterator first, Size n, Generator gen);
```

The first algorithm invokes the function object gen and assigns the value of gen through
all the iterators in the range [first,last). The second algorithm invokes the function object gen
and assigns the return value of gen through all the iterators in the range [first,first + n) if n is
positive, otherwise it does nothing. The algorithms execution is parallelized as determined by exec.

## Parameters
|  |  | 
|||-
| **exec** | the Execution Policy 
| **first**, **last** | the range of elements to generate
| **n** | the number of elements to generate.
| **gen** | generator function object that will be called. 

## Return value
generate_n returns first + n for non-negative values of n and first for negative values.

## Complexity
O(last - first) or O(n).

## Example
```
#!c++

#include <vector>
#include <experimental/parallel>
#include <iostream>
#include <cstdlib>

int main(){
  std::vector<int> v(5);
  std::generate(std::execution_policy::par, v.begin(), v.end(), std::rand);

  std::cout << "v: ";
  for (auto i: v)
     std::cout << i << " ";
  std::cout << "\n";
}
```

Possible output:
```
v: 52894 15984720 41513563 41346135 51451456
```