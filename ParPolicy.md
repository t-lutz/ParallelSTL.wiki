# std::experimental::parallel::par Implementation

## Parallelism types

We categorize algorithms according to their ease of parallelization. We will start implementing the easiest ones first, which are the embarrassingly parallel algorithms, and then detail the algorithms which need to be re-written from scratch.

## Parallel helper functions

### Diffract

Diffract is an operator for embarrassingly parallel algorithms. It splits a range into chunks, then spawn a thread per chunk and executes a function on the sub-ranges.

Diffract algorithms:

* std::for_each
* std::for_each_n
* std::fill
* std::fill_n
* std::generate
* std::generate_n
* std::replace
* std::replace_if