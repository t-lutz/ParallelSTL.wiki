# std::experimental::parallel::par Implementation

## Parallelism types

We categorize algorithms according to their ease of parallelization. We will start implementing the easiest ones first, which are the embarrassingly parallel algorithms, and then detail the algorithms which need to be re-written from scratch.

## Parallel helper functions

### Overview

We try to decouple as much as possible the interface of the algorithms and the actual distribution of work. The parallelism is exposed though a set of helper functions. These functions are for now implemented as a very simple dispatcher which divides a range to sub-ranges and spawns a thread for each sub-range. This is obviously far from optimal (recursive algos are basically fork bombs...), but that will do for now. Once we want to implement a thread pool or something more advanced, we only need to modify those functions, not each algorithm.

These functions are located in [`diffract.h`](https://github.com/t-lutz/ParallelSTL/blob/master/include/experimental/bits/parallel/algos/par/diffract.h).

### Diffract

Diffract is an operator for embarrassingly parallel algorithms without any output. It splits a range into chunks, then spawn a thread per chunk and executes a function on each element of the sub-ranges.

Diffract `algorithms`:

* `std::for_each`
* `std::for_each_n`
* `std::fill`
* `std::fill_n`
* `std::generate`
* `std::generate_n`
* `std::replace`
* `std::replace_if`

### Diffract Gather

Diffract-Gather applies a function to a divided range, same as Diffract. However the function returns a value for each sub-ranges, which it then combined to a unique value using a collapse function. When an algorithm takes a binary function as one of its arguments, the same binary function is also used as a collapse function.

Diffract-Gather `algorithms` (and their default `collapse function`):

* `std::all_of` (`std::bit_and<bool>`)
* `std::any_of`* (`std::bit_or<bool>`)
* `std::count` (`std::plus<typename iterator_traits<InputIterator>::difference_type>`)
* `std::count_if` (`std::plus<typename iterator_traits<InputIterator>::difference_type>()`)
* `std::find`* (`std::min<InputIterator>`)
* `std::find_if`* (`std::min<InputIterator>`)
* `std::find_if_not`* (`std::min<InputIterator>`)
* `std::is_heap` (`std::bit_and<bool>`)
* `std::is_heap_until` (`std::bit_and<bool>`)
* `std::max_element` (`std::max<ForwardIterator>`)
* `std::min_element` (`std::min<ForwardIterator>`)
* `std::none_of`* (`std::bit_and<bool>`)
* `std::reduce` (`std::plus<T>`)

_\* Note: these algorithms have the same asymptotic complexity as their sequential counterparts but the parallel version is likely to perform more work overall._

### Diffract Weave

Diffract-Weave divides a range into sub-ranges, applies a function on each sub-ranges and then applies a binary (weave) function between the boundaries of each sub-range. The weaving is not guaranteed to be sequential folding, so the weave function must be associative and commutative.

Diffract-Weave `algorithms` (and their default `weave function`):

* `std::sort` (`std::merge<RandomAccessIterator>`)
* `std::inplace_sort` (`std::inplace_merge<RandomAccessIterator>`)

### Diffract Gather Weave

Diffract-Gather-Weave is a combination of Diffract-Gather and Diffract-Weave. The ordering is diffract, gather then weave. If the output type of the collapse function and the weave functions are the same, the result of the weave is combined to the output of the collapse function.

Diffract-Gather-Weave `algorithms` (and their default `collapse function`, `weave function`):

* `std::is_sorted` (`std::bit_and<bool>`, `std::less<typename iterator_traits<InputIterator>::value_type>`)
* `std::is_sorted_until` (`std::bit_and<bool>`, `std::less<typename iterator_traits<InputIterator>::value_type>`)