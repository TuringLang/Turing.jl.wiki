## Welcome to the Turing.jl wiki!

Please use the **T**able **o**f **C**ontent in the sidebar on the right for navigation.

## Benchmark

Several models are benchmarked against Stan with HMC sampler for 2,000 iterations.

### Results

**WARNING**: These numbers are very outdated. We will update our new benchmark results soon.

| Model | Turing | Stan | Ratio |
| ----- | ------ | ---- | ----- |
|[Bernoulli Model](https://github.com/TuringLang/Turing-Examples/blob/master/stan-models/bernoulli.model.jl)|0.55|0.021|26.2|
|[School 8](https://github.com/TuringLang/Turing-Examples/blob/master/stan-models/school8.model.jl)|1.2|0.05|24.0|
|[100,000D Gaussian](https://github.com/TuringLang/Turing-Examples/blob/master/aistats2018/high-dim-gauss.model.jl)|351.4|80.31|4.38|
|[Kid](https://github.com/TuringLang/Turing-Examples/blob/master/benchmarks/kid.run.jl)|6.9|2.1|3.29|
|[Latent Dirichlet Allocation](https://github.com/TuringLang/Turing-Examples/blob/master/stan-models/lda.model.jl)|156.8|205.3|0.76|
|[Mixture of Categorical](https://github.com/TuringLang/Turing-Examples/blob/master/stan-models/MoC.model.jl)|16.6|10.9|1.52|
|[Naive Bayes](https://github.com/TuringLang/Turing-Examples/blob/master/aistats2018/naive-bayes.model.jl)|630.4|37.27|16.91|
|[Hidden Markov Model](https://github.com/TuringLang/Turing-Examples/blob/master/nips-2017/hmm.model.jl)|274.97|21.85|12.58|
|[Stochastic Volatility](https://github.com/TuringLang/Turing-Examples/blob/master/nuts-paper/sv_nuts.jl)|12.04|0.5769|20.87|

#### NOTE 1

Numbers here are inference time in second - smaller number indicates better performance.

#### NOTE 2

Numbers are highly dependent on models and size of data. For different models, Turing.jl is generally 3 ~ 30 times slower than Stan. For the same model, when the size of data increases, the gap between Turing and Stan becomes very small.

#### NOTE 3

~~Turing.jl is currently using ForwardDiff.jl for automatic differentiation, which is believed to be the main reason of slowness of Turing.jl. This AD backend will be replaced by a reverse-mode AD implementation when Julia has a mature one.~~

#### NOTE 4

New benchmark based on ReverseDiff.jl. Note when data or model is very small, the constant overhead of Turing.jl makes the ratio very large.

### Info

- **Commit**: f4ca7bfc8a63e5a6825ec272e7dffed7be623b31
- **Hardware**: MacBook Pro (Retina, 13-inch, Late 2013), 
  - **Processor**: 2.4 GHz Intel Core i5, 
  - **Memory**: 8 GB 1600 MHz DDR3
  - **Graphics**: Intel Iris 1536 MB (not used)