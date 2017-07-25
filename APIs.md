# Compiler

## `macro model(fexpr)`

Example:

```julia
@model gauss = begin
  # model function body
end
```

## `macro ~(left, right)`

Example:

```julia
x ~ Normal(0, 1)
```

# Sampler

## ``IS(n_particles::Int)``

Importance sampling algorithm.

- `n_particles` is the number of particles used for importance sampling.

Example:

```julia
IS(100)
```

## ``SMC(n_particles::Int)``

Sequential Monte Carlo sampling algorithm.

- `n_particles` is the number of particles used for importance sampling.

Example:

```julia
SMC(1000)
```

# TArray

# Chain