## How to define a customized distribution

Turing.jl supports the use of distributions from the Distributions.jl package. Thus, it also supports the use of customized distributions, by defining them as sub-types of `Distribution` of the Distributions.jl package, as well as corresponding functions.

Below shows the workflow of how to define a customized distribution, using the flat prior as a simple example.

### 1. define the distribution type

The first thing to do is to define a type of the distribution, as a subtype of a corresponding distribution type in the Distributions.jl package.

```julia
immutable Flat <: ContinuousUnivariateDistribution
end
```

### 2. define functions for randomness

The second thing to do is to define `rand()` and `logpdf()`, which will be used to run the model.

```julia
Distributions.rand(d::Flat) = rand()
Distributions.logpdf{T<:Real}(d::Flat, x::T) = zero(x)
```

### 3. define helper functions

Also, it is necessary in most of the cases to define helper functions

#### 3.1 for domain transformation

Some helper functions will be used for domain transformation. For univariate distribution, the necessary ones are `minimum()` and `maximum()`.

```julia
Distributions.minimum(d::Flat) = -Inf
Distributions.maximum(d::Flat) = +Inf
```

Functions for domain transformation which could be required from multi-variate or matrix-variate distributions are `size(d)`, `link(d, x)` and `invlink(d, x)`. Please see `src/samplers/support/transform.jl` for examples.

#### 3.2 for vectorization support

Also, Turing.jl support a vectorization syntax `rv ~ [distribution]`, which will need `rand()` and `logpdf()` to be called on multiple data points. Those for `Flat` are shown below.

```julia
Distributions.rand(d::Flat, n::Int) = Vector([rand() for _ = 1:n])
Distributions.logpdf{T<:Real}(d::Flat, x::Vector{T}) = zero(x)
```

## Task copying

Turing [copies](https://github.com/JuliaLang/julia/issues/4085) Julia tasks to deliver efficient inference algorithms, but it also provides alternative slower implementation as a fallback. Task copying is enabled by default. Task copying requires building a small C program, which should be done automatically on Linux and Mac systems that have GCC and Make installed.