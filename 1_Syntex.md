This function provide flexibility for running optimization of Matlab optim tool solvers multiple times and obtaining absolute errors, residual errors and many other tables for optimization of problems. 

Syntex: `optimizer(@optim_function*, solver_name*, @approximator*, options)`
* \* is used for necessary argument must be passed at location

**Return**: 1x1 struct field with results obtained through optimizer and tables for weights,
function values aka fval (in case of function value exist) and _approximator_ calculated results, absolute errors, residual errors etc.

**Note**: It will run in command window and not in optimization tool box. Furthermore, this will not save results in a file by default, an option with save should be called in optimizer
to save results automatically. See **save **in [options](https://github.com/asdkazmi/Matlab-Multiple-Optimization-Run/wiki/2_Options).

* `optim_function: {type: function_handle or false}`

Optimizer function or solver which will be used for optimizing problem. Optimizer functions can be generated through Matlab optimtool or one can defined own. There are multiple optimization functions available in matlab e.g. Genetic Algorithm, SQP, Active Set etc.  optim_function can be set to _false_ to avoid optimization and using other options. 
Note: optim_function must contain only one argument where it is defined. In case of hybriding results, that argument should be starting point of solver otherwise it should be useless in _optim_function_.

**Note**: _optim_function_ must be passed in proper format as defined by Matlab optim tool solvers i.e. output of optim tool solver should must return all values for defined solver. 

* `solver_name: {type: string or false}`

_solver_name_ is name of optimization functions e.g. Genetic Algorithm is ‘ga’, SQP is ‘fmincon’. Solver must be passed as correct because it will be used to format optim results output e.g. fval, x, hessian etc. If wrong passed then you may seem unexpected format of optim results output. For further details of solvers, see [Optimization Toolbox Solvers](https://nl.mathworks.com/help/optim/ug/introduction-to-optimization-toolbox-solvers.html)

* `approximator: {type: function or false}`

_approximator_ will be a function which will be used to calculate approximated solution of problem optimized through _optim_function_. _approximator_ function must depend on three arguments i.e. first two arguments for input data and third argument depends on weights.

* `**options**: {type: struct, structer with fieldnames and values}`

_options_ is extra argument of Optimizer function which provide very flexibility to run optimization multiple times or to calculate absolute or residual errors etc and it is actual power and purpose for writing this function. There are many options available see [Options](https://github.com/asdkazmi/Matlab-Multiple-Optimization-Run/wiki/2_Options)
