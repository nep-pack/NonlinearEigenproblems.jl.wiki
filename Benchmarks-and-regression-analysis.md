In its current form, benchmarking should be thought of as a way to find major regressions in performance and memory usage, such as bugs introduced during feature work or refactoring. The benchmarks are unlikely to detect minor regressions, especially in performance, due to two reasons:

- Since we're running the benchmark for every commit, and on Travis, we can't afford to run too extensive benchmarks. This means that the results are quite noisy.
- Travis uses several different CPU platforms, so the performance varies a bit. Unfortunately, some tests behave very differently depending on the CPU platform, and could for example need a lot more iterations to converge on one platform than another. This has to do with tiny rounding errors that grow over time.

To enable benchmarking for a given `@testset`, put a `@bench` macro in front of it. There is also an `@onlybench` macro that will run the test set only in benchmark mode, not during unit tests.

A suggested workflow is to benchmark the majority, if not all, `@testset`s, and use the results of the benchmark as an additional sanity check before merging a feature branch. If a suspected regression is seen in the Travis benchmark, it is recommended to rerun the benchmark for that specific test in a controlled environment (for example on `eight` or on your laptop).

There are a few difference scripts used for unit tests and benchmarking, described below.

#### `test/runtests.jl`
Runs unit tests for all tests, or a subset thereof (by specifying a test name / regex as a command line argument). Example to run the two "polygon" tests:

```
$ julia --color=yes -e 'using Pkg; Pkg.activate("."); include("test/runtests.jl")' polygon
```

#### `test/benchmark/run_benchmark.jl`
Runs the benchmark suite for all tests, or a subset thereof (by specifying a test name / regex). Below is an example to run all benchmarks and store the output to `benchmark.json`. The `-O3` flag is used to enable all optimizations.
```
$ julia -O3 --color=yes -e 'using Pkg; Pkg.activate("."); include("test/benchmark/run_benchmark.jl")' benchmark.json
```
By default, all `@testset`s are benchmarked for a minimum of 1 second. That can be increased to do a more accurate benchmark. Here's an example that benchmarks all NLEIGS tests for 10 seconds each:
```
$ julia -O3 --color=yes -e 'using Pkg; Pkg.activate("."); include("test/benchmark/run_benchmark.jl")' nleigs.json 10.0 nleigs
```

#### `test/benchmark/print_benchmarks.jl`
This script accepts one or two JSON file benchmarks as input, and either prints the result of a single run, or a comparison of two runs, to stdout. Example:
```
$ julia --color=yes -e 'using Pkg; Pkg.activate("."); include("test/benchmark/print_benchmarks.jl")' nleigs1.json nleigs2.json
```

#### `test/benchmark/benchmark_report.jl`
This script generates an HTML report from any number of JSON file benchmarks, either specified as input, or downloaded from the benchmarks that Travis uploads to GitHub. Example to create a report for all JSON files in the current directory:
```
$ julia -e 'using Pkg; Pkg.activate("."); include("test/benchmark/benchmark_report.jl")' *.json
```
Example to create a report for the `benchmarks` branch on GitHub:
```
$ julia -e 'using Pkg; Pkg.activate("."); include("test/benchmark/benchmark_report.jl")' -b benchmarks
```
