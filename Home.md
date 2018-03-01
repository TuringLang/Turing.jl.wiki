## Welcome to the Turing.jl wiki!

Please use the **T**able **o**f **C**ontent in the sidebar on the right for navigation.

## Benchmark

Several models are benchmarked against Stan with HMC sampler for 2,000 iterations.

### Results

| Model | Turing | Stan | Ratio |
| ----- | ------ | ---- | ----- |
|Simple Gaussian Model|0.78|0.021|37.1|
|Bernoulli Model|0.55|0.021|26.2|
|School 8|1.2|0.05|24.0|
|Binormal (sampling from the prior)|0.83|0.03|27.7|
|Kid|6.9|2.1|3.29|
|LDA-vec|10.1|3.2|3.16|
|LDA|8.04|3.15|2.55|
|Mixture-of-Categorical|16.6|10.9|1.52|

#### NOTE 1

Numbers here are inference time in second - smaller number indicates better performance.

#### NOTE 2

Numbers are highly dependent on models and size of data. For different models, Turing.jl is generally 3 ~ 30 times slower than Stan. For the same model, when the size of data increases, the gap between Turing and Stan becomes very small.

#### NOTE 3

~~Turing.jl is currently using ForwardDiff.jl for automatic differentiation, which is believed to be the main reason of slowness of Turing.jl. This AD backend will be replaced by a reverse-mode AD implementation when Julia has a mature one.~~

New benchmark based on ReverseDiff.jl. Note when data or model is very small, the constant overhead of Turing.jl makes the ratio very large.

### Info

- **Commit**: f4ca7bfc8a63e5a6825ec272e7dffed7be623b31
- **Hardware**: MacBook Pro (Retina, 13-inch, Late 2013), 
  - **Processor**: 2.4 GHz Intel Core i5, 
  - **Memory**: 8 GB 1600 MHz DDR3
  - **Graphics**: Intel Iris 1536 MB (not used)