# Easypar - make parallel and sequential runs easy again

**Easypar** allows you to run R functions in a parallel fashion in a trivial way. 

More importantly, easypar allows to easily switch between parallel and serial executions of the same calls. The advantage is that, during code prototyping/ profiling, we can easily switch between monitor (or not) parallel calls. This is important because, otherwise, parallel calls in standard R runs in different processes, and it is difficult to debug them because their outputs are difficult to intercept. 

Besides, easypar allows to save (cache) results of each computation, which is sensitive when we run a task several times and we get to see errors only in later executions. In this way, we do not lose the results computed up in succesfull runs. 

# Example
A dummy function: sleeps for some random time and then print the output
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
Which runs as `f(3)`
```
> f(3)
[1] "Before sleep 3  - siesta for  2.31443520751782"
[1] "After sleep 3"
[1] 3
```

## Examples with easypar
Consider that we want to run `f` on 4 inputs, here random univariate numbers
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

We can run `f` in parallel, without any output and just collect the results
```
> easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE, outfile = NA)
[easypar] overriding parallel setup [TRUE] with global option :FALSE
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

# Run in parallel, no output but cacheing computations
easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE, outfile = NA, cache = "My_task.rds")

# check the cache
readRDS("My_task.rds")

# Run parallel, output to screen (asynchronous per thread)
easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE, outfile = '')

# Run sequentially, output to screen
easypar::run(FUN = f, PARAMS = inputs, parallel = FALSE, outfile = '')

# We have plugged in our tool a very complex function "f" which we call
# via easypar::run(FUN = f, PARAMS = inputs), but now we want to debug
# the runtime execution of f. The tool calls the execution with parallel
# set to TRUE, we just use the global option to force it to run without
# parallelism.
options(easypar.parallel = FALSE)
easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE)

