# Easypar  

_"Make parallel and sequential runs interchangeable again"_

**Easypar** allows you to:

* run R functions in a parallel fashion in a trivial way. 
* easily switch between parallel and serial executions of the same calls (at runtime).
* save (i.e., cache) results of each computation as far as they are produced (real-time).

## Motivation

Often I have to run several different independent computations on different parameters (for instance bootstrap estimates or multiple local-optimisations). Whenever reasonable, I want these to be parallel to exploit multi-core architectures, which is quite easy to obtain with `doParallel`.

In R, I often use a parameter ruling what the execution will be; the general code skeleton looks like this

```
if(parallel)
{
   R = foreach(i = 1:N) %dopar% { ....fun....  }
}
else
{
   for(i in 1:N) { ....fun... }
}
```
where `fun` is the actual computation. The tricky bit is that, inside `%dopar%`, tasks run in different memory spaces, and thus outputs (i.e., prints etc) are not easy to intercept and forward to screen in a simple and organized way. Thus, I often use `parallel = FALSE` when I have to debug `fun`, and eventually, when the computation seems stable, I start using `parallel = TRUE` to speed up computations.

Unfortunately, this creates an overhead of repeated code which is tedious  when one iterates between testing and debugging extensively. Easypar makes the creation of the above kind of parallel skeleton easy, and fast to switch between parallel/ serial executions.

# How does this work
Consider a dummy function, which is the `fun` we need to use. The dummy example sleeps for some random time and then print the output
```
f = function(x)
{
  clock = 5 * runif(1)

  print(paste("Before sleep", x, " - siesta for ", clock))

  Sys.sleep(clock)

  print(paste("After sleep", x))

  return(x)
}
```
This runs as `f(3)`
```
> f(3)
[1] "Before sleep 3  - siesta for  2.31443520751782"
[1] "After sleep 3"
[1] 3
```
### The task
We want to run  `f` on 4 inputs, here random univariate numbers. We store them in a list where each position is a full set of parameters that we want to pass to each calls to `f` (list of lists). 
```
inputs = lapply(runif(4), list)
> print(inputs)
[[1]]
[[1]][[1]]
[1] 0.02671738

[[2]]
[[2]][[1]]
[1] 0.537843

[[3]]
[[3]][[1]]
[1] 0.5209433

[[4]]
[[4]][[1]]
[1] 0.7105866
```

### How does easypar makes this work

Essentially easypar provides a single function that takes as input `f`, the set of inputs for  `f` (e.g., a list of bootstrap resamples), and then some execution parameters. Here we show some simple modes of execution.

* run `f` in serially 
```
> easypar::run(FUN = f, PARAMS = inputs, parallel = FALSE)

[1] "Before sleep 0.0267173750326037  - siesta for  4.93335378239863"
[1] "After sleep 0.0267173750326037"
[1] "Before sleep 0.537842991994694  - siesta for  1.38021157472394"
[1] "After sleep 0.537842991994694"
[1] "Before sleep 0.520943319890648  - siesta for  0.368165045510978"
[1] "After sleep 0.520943319890648"
[1] "Before sleep 0.71058664447628  - siesta for  0.810104178963229"
[1] "After sleep 0.71058664447628"
[1] 0.02671738 0.53784299 0.52094332 0.71058664
```

* run `f` in parallel, without intercepting the outputs of the tasks, but cacheing computations
```
easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE, outfile = NA, cache = "My_task.rds")
```
In this particular case, `cache = "My_task.rds"` makes each parallel process append his output to a serialized RDS object. This caching mechanism allows to 1) inspect the outputs as far as they are produced (in another R session via `readRDS("My_task.rds")`) and 2) to save results if a parallel run makes the overall parallel execution stop or deadlock.

* run `f` in parallel, collecting the output to screen (asynchronous per task)
```
easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE, outfile = '')
```

* run `f` in parallel, collecting the output to file (asynchronous per task)
```
easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE, outfile = 'myLog.txt')
```

## A simple setup

I find this setup very useful.

* I first define my complex function `f` which I call with the default parallel parameters as I want that to be the default case when I release the code
```
myFun = function(....)
{
  f = function(....) {....}
  inputs = sample(....) # Generate inputs for f

  # Actual computation
  easypar::run(FUN = f, PARAMS = inputs)
}
```
Then, if I want to debug or inspect the runtime outputs of `f`, I can use easypar's global option to force it to run without
parallelism, even if that is the default execution mode in `myFun`.

```
> options(easypar.parallel = FALSE)
> myFun(....)

[easypar] overriding parallel setup [TRUE] with global option :FALSE
....
```
