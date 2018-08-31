### Revise
Revise is used to not have to restart Julia every time code changes are made. To install Revise, hit `]` in the Julia REPL to enter Pkg REPL-mode, then type:
```
(v0.7) pkg> add Revise
```
Then add the following to `~/.julia/config/startup.jl` (which you may have to create if it doesn't exist already) to enable Revise on startup, and restart Julia:
```
try
    @eval using Revise
    # Turn on Revise's automatic-evaluation behavior
    Revise.async_steal_repl_backend()
catch err
    @warn "Could not load Revise."
end
```
For more details, [read about Revise here](https://timholy.github.io/Revise.jl/stable/).

### Setting up the project
Start/navigate Julia to the `NonlinearEigenproblems` directory. Then hit `]` in the Julia REPL to enter Pkg REPL-mode, then type:
```
(v0.7) pkg> activate .
```
Hit backspace to return to the REPL, then type:
```
julia> using NonlinearEigenproblems
```
### Fixing `ArgumentError: Package...`
The error 
```
ERROR: LoadError: ArgumentError: Package Arpack [7d9fca2a-8960-54d3-9f78-7d1dccf2cb97] is required but does not seem to be installed:                                                     
 - Run `Pkg.instantiate()` to install all recorded dependencies.
...
```
Run this command
```
julia> Pkg.update("Arpack")
```
(I know it's deprecated, so maybe there is an better way.)


### Add new dependency
Start/navigate Julia to the `NonlinearEigenproblems` directory. Then hit `]` in the Julia REPL to enter Pkg REPL-mode, then type:
```
(v0.7) pkg> activate .

(NonlinearEigenproblems) pkg> add NAME-OF-PACKAGE
```
This will update the file `Project.toml`, and may also update `Manifest.toml`.

### Running all unit tests from command line
Go to the `NonlinearEigenproblems` directory. Then run:
```
julia --check-bounds=yes --color=yes -e 'using Pkg; Pkg.activate("."); Pkg.test()'
```
