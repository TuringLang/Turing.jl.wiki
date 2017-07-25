## Compiler

### `macro model(fexpr)`

Example:

```julia
@model gauss = begin
  # model function body
end
```

### `macro ~(left, right)`

Example:

```julia
x ~ Normal(0, 1)
```

## Sampler

### `IS(n_particles::Int)`

Importance sampling algorithm.

- `n_particles` is the number of particles to use

Example:

```julia
IS(100)
```

### `SMC(n_particles::Int)`

Sequential Monte Carlo sampling algorithm.

- `n_particles` is the number of particles to use

Example:

```julia
SMC(1000)
```

### `PG(n_particles::Int, n_iters::Int)`

Particle Gibbs sampling algorithm.

- `n_particles` is the number of particles to use
- `n_iters` is the number of MCMC iterations to run, i.e. samples to generate

Example:

```julia
PG(50, 100)
```

### `HMC(n_iters::Int, epsilon::Float64, tau::Int)`

Hamiltonian Monte Carlo sampling algorithm.

- `n_iters` is the number of MCMC iterations to run, i.e. samples to generate
- `epsilon` is the leapfrog step size
- `tau` is the leapfrog step number

Example:

```julia
HMC(1000, 0.2, 3)
```

### `HMCDA(n_iters::Int, n_adapt::Int, delta::Float64, lambda::Float64)`

Hamiltonian Monte Carlo sampling algorithm with dual averaging for leapfrog step size adaptation.

- `n_iters` is the number of MCMC iterations to run, i.e. samples to generate
- `n_adapt` is the number of step used to adapt leapfrog step size
  - It is set to half of the number of iterations by default, with a maximum threshold of 1,000
- `delta` is the target accept ratio
- `lambda` is the total leapfrog length

Example:

```julia
HMCDA(1000, 500, 0.65, 3.0)
```

### `NUTS(n_iters::Int, n_adapt::Int, delta::Float64)`

No-U-Turn sampling algorithm. 

- `n_iters` is the number of MCMC iterations to run, i.e. samples to generate
- `n_adapt` is the number of step used to adapt leapfrog step size
  - It is set to half of the number of iterations by default, with a maximum threshold of 1,000
- `delta` is the target accept ratio

Example:

```julia
NUTS(1000, 500, 0.65)
```

### `Gibbs(n_iters::Int, alg_1, alg_2, ...)`

Gibbs compositional MCMC interface.

- `n_iters` is the number of MCMC iterations to run, i.e. samples to generate
- `alg_1`, `alg_2`, ... are individual sampling algorithms to be used as Gibbs components.

Example:

```julia
Giibs(1000, HMC(10, 0.2, 3, :a),
            NUTS(10, 500, 0.65, :b),
            PG(50, 10, :c))
```

## TArray

### `TArray{T}(dims, ...)`

Implementation of data structures that automatically perform copy-on-write after task copying.

If current_task is an existing key in `s`, then return `s[current_task]`. Otherwise, return `s[current_task] = s[last_task]`.

Example:

```julia
ta = TArray(4)              # init
for i in 1:4 ta[i] = i end  # assign
Array(ta)                   # convert to 4-element Array{Int64,1}: [1, 2, 3, 4]
```

### `tzeros(dims, ...)`

Construct a distributed array of zeros. Trailing arguments are the same as those accepted by TArray.

Example:

```julia
tz = tzeros(4)              # construct
Array(tz)                   # convert to 4-element Array{Int64,1}: [0, 0, 0, 0]
Next  Previous
```