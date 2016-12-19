# Adapton.Rust
A general-purpose **incremental computation** (I.C.) library for Rust.
---
See [here](https://github.com/cuplv/adapton.rust) for the latest changes upstream.
- `dev` contains latest development
- `master` contains "stable" features

Paper: [Incremental Computation with Names](https://arxiv.org/pdf/1503.07792v5.pdf)

# Building and Testing
Install the nightly release of `rustc` and `cargo`, build and run the tests/benchmarks following the instructions below.

```bash
$ curl https://sh.rustup.rs -sSf | sh -s -- --default-toolchain nightly
# Make sure you are on the dev branch
$ git clone https://github.com/baxtersa/adapton.rust
$ cd adapton.rust/
# Build the source
$ cargo build
# Build and run tests
$ cargo test
# Remove a benchmark file that breaks the benchmark build (I should fix this)
$ rm benches/benches.rs
# Build and run benchmarks
$ cargo bench tries_bench
```

# Named Computation
Adapton and previous works on incremental computation aim to reuse as much computation as possible after changes to input, improving upon naive memoization. We attempt to reuse sub-computations, such as results from similar tails of different input lists. So, mapping `f` over `[2;3;4;5]` first and then over `[1;2;3;4;5]`, Adapton will reuse the entire result on the common tail `[2;3;4;5]`, rather than failing a memo lookup on the original input and performing a full recomputation.

Nominal Adapton take this a step further. Though original Adapton was able to reuse the common tail above, incremental computations on lists are limited to only reusing computations over similar tails. This is because structurally, all prefix cons cells "depend" on the entire tail (Figure 1.a in the [paper](https://arxiv.org/pdf/1503.07792v5.pdf) has a great depiction of how an insertion into the middle of a list "dirties" the entire prefix, triggering the need for recomputation of those values shown in Figure 1.b). This behavior is a product of _structural matching_ to determine whether values can be reused, or must be recomputed. We introduce _nominal matching_ to avoid situations such as these, enabling reuse of more computations.

In nominal Adapton, we associate external "names" with computations. If a future call dirties a node in the _demanded computation graph_, we can match on the _name_ rather than _structure_ to determine reusability. This results in a constant-time equality check, and greater opportunity for reuse!

# Probablistic Tries
Probablistic Tries are incremental data structures inspired by probablistically balanced trees. In Adapton, we can use tries to represent sets and finite maps.

Intuitively, tries are binary trees whose nodes are "named" and whose leaves hold data. Tries use bitstrings (see [bitstring.rs](https://github.com/baxtersa/adapton.rust/blob/dev/src/bitstring.rs) for implementation) to represent both the data element (via its hash), and the path to traverse a trie in order to retrieve it (if the element is present).

# Benchmarks
Some common list-computations perform better over tree-like structures in Adapton. `fold` is an example of this, as the accumulator carries dependencies on all previous computations, i.e. the accumulator at step `i` depends on the entire list prefix `0..i-1`, demanding recomputation of each step on changes to the input. Tree-like structures improve upon this by expressing independence of sub-problems, so changing a leaf only dirties the path up to the root, rather than all leaves traversed prior.

In this benchmark, we build an input out of the sequence `1..100`. At each iteration of building the input, we fold `sum` over the current iteration of the structure. `benchmark_dcg_*` uses _nominal matching_ and the _demanded computation graph_ to yeild large performance speedups over `benchmark_naive_*` tests, that perform recomputation.

With _nominal_ Adapton, we wrap each iteration of the input in a "name"
```rust
    fn push_input(i: usize, t: Trie<usize>) -> Trie<usize> {
        let t = Trie::art(cell(name_of_usize(i), t));
        let t = Trie::name(name_of_usize(i), t);
        Trie::extend(name_unit(), t, i)
    }
...
    fn push_list(i: usize, l: List<usize>) -> List<usize> {
        let l = List::art(cell(name_of_usize(i), l));
        let l = List::name(name_of_usize(i), l);
        List::cons(i, l)
    }
```

Running `cargo bench` should show some comparisons of this behavior:
```bash
running 4 tests
test tree_benchmarks::benchmark_dcg_tree   ... bench:       2,160 ns/iter (+/- 322)
test tree_benchmarks::benchmark_naive_tree ... bench:      66,686 ns/iter (+/- 201)
test trie_input::benchmark_dcg_trie        ... bench:       1,968 ns/iter (+/- 97)
test trie_input::benchmark_naive_trie      ... bench:      16,378 ns/iter (+/- 3,020)
```
For comparison, run `ADAPTON_STRUCTURAL=1 cargo bench` to show the performance of _structural matching_:
```bash
running 4 tests
test tree_benchmarks::benchmark_dcg_tree   ... bench:       1,604 ns/iter (+/- 91)
test tree_benchmarks::benchmark_naive_tree ... bench:      66,219 ns/iter (+/- 1,465)
test trie_input::benchmark_dcg_trie        ... bench:       9,717 ns/iter (+/- 95)
test trie_input::benchmark_naive_trie      ... bench:      16,479 ns/iter (+/- 2,906)
```

See [here](https://github.com/cuplv/adapton.rust/pull/4) for the discussion on my PR merging tries upstream.
