## Welcome to the Turing.jl wiki!

Please use the **T**able **o**f **C**ontent in the sidebar on the right for navigation.

## Benchmark

Several models are benchmarked against Stan with HMC sampler for 2,000 iterations.

### Results

| Model | Turing | Stan | Ratio |
| ----- | ------ | ---- | ----- |
|Simple Gaussian Model|1.2|0.06|20.24|
|Bernoulli Model|1.53|0.05|32.73|
|School 8|2.34|0.1|24.41|
|Binormal (sampling from the prior)|0.88|0.11|8.37|
|Kid|32.66|4.72|6.92|
|LDA-vec|23.94|3.78|6.34|
|LDA|72.78|3.78|19.28|
|Mixture-of-Categorical|22.28|6.41|3.48|

#### NOTE 1

Numbers here are inference time in second - smaller number indicates better performance.

#### NOTE 2

Numbers are highly dependent on models and size of data. For different models, Turing.jl is generally 3 ~ 30 times slower than Stan. For the same model, when the size of data increases, the gap between Turing and Stan becomes very small.

#### NOTE 3

Turing.jl is currently using ForwardDiff.jl for automatic differentiation, which is believed to be the main reason of slowness of Turing.jl. This AD backend will be replaced by a reverse-mode AD implementation when Julia has a mature one.

### Info

- **Commit**: f4ca7bfc8a63e5a6825ec272e7dffed7be623b31
- **Hardware**: MacBook Pro (Retina, 13-inch, Late 2013), 
  - **Processor**: 2.4 GHz Intel Core i5, 
  - **Memory**: 8 GB 1600 MHz DDR3
  - **Graphics**: Intel Iris 1536 MB (not used)