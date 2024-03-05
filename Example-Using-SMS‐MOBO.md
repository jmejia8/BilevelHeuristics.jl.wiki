This is an example solving Multi-Objective Bilevel Optimization problems.

**Note:** This module relies on [Metaheuristics.jl](https://github.com/jmejia8/Metaheuristics.jl), then problem definitions and options are similar to such package.

# Problem
This package solves the following bilevel problem.

Minimize:

$F(x,y), \ (x, y) \in X\times Y$

Subject to:

$y \in \arg\min \lbrace f(x,y) : g_i(x,y) \leq 0 \rbrace$

$G_j(x,y) \leq 0$

[See here](https://jmejia8.github.io/BilevelHeuristics.jl/dev/examples/) for further examples.

# Code for solving TP1

The package implements some test problems, inclusing TP and DS benchmark problems.

```julia
using BilevelHeuristics
using DelimitedFiles # to save front

# load objetives and bounds
F, f, bounds_ul, bounds_ll, _ = TestProblems.get_problem("TP1")

# set algorithm parameters
algorithm = SMS_MOBO(;
        ul = SMS_EMOA(;N = 100), # upper level optimizer
        ll = NSGA2(;N = 50), # lower level optimizer
        ul_offsprings = 10,
        options_ul = Options(iterations = 100, f_calls_limit=Inf),
        options_ll = Options(iterations = 50, f_calls_limit=Inf)
    )

# perform optimization
res = optimize(F, f, bounds_ul, bounds_ll, algorithm)
# get final archive
final_archive = algorithm.parameters.archive

println(final_archive[1][1]) # upper level (solution #1)
println(final_archive[1][2]) # lower level (solution #1)

# get UL function values
ul_front = fvals([sol[1] for sol in final_archive])
# save front in a CSV file
writedlm("data.csv", ul_front, ',')

```

**Note:** The function `TestProblems.get_problem` receives the name of the test problem, and returns the following:

- `F` is the upper-level objective function.
- `f` is the lower-level objective function.
- `bounds_ul` is the upper-level bounds.
- `bounds_ll` is the lower-level bounds. 
- `Ψ`-mapping that receives upper-level decision vector and return a Matrix containing lower-level optimal solutions.
- `o` contain a sampled optimal solutions.
