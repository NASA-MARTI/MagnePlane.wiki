####Q: What's an IndepVarComp?

####A: From Justin Gray, Project Manager of OpenMDAO:

justingray [2:20 PM] every variable has to have an ultimate src, parameters are just there to declare dependencies. IndepVarComps just provide a src for variables that would not otherwise have them (the independent variables of a problem) but most variables get their source from the output of a specific component. For convenience, we allow one exception to the “everything has to have a src” rule: if you have a component, that has parameters, and they don’t end up with any src, we call these parameters hanging parameters. They end up being constant values that the user can set if they wish, but which the optimizer can’t vary; hence, they are a parameter. That's the basic variable philosophy.  

OpenMDAO is a modular framework, encouraging the combination of many disciplinary components. We assume that in most cases, these components are written by different people. If Bob writes a component to predict tube weight, he might declare a parameter for the density of the steel. He’ll give that a default value, so that if you take his component and use it in a model that doesn’t otherwise provide a density of steel from somewhere, his code can still run. Also, it provides him a way of telling the user of his component what he expects a reasonable value for that parameter to be. The assumption being that you can run with all the default values and get a reasonable answer out

####Q: What coding standards does this project have?

####A: From Colin, one of the maintainer devs:
We follow ([PEP8](https://www.python.org/dev/peps/pep-0008/)) for nearly everything! For those unfamiliar with PEP8, it is the most popular set of conventions by which to format code. It dictates things such as proper spacing, tabs vs spaces, naming conventions, and much more! I recommend you use the Yet Another Python Formatter ([YAPF] (https://github.com/google/yapf)) to help format your code. YAPF will handle most things, but here are some specific things to focus on:

**Naming:**  
1. File names should be all lowercase, separated by underscores  
Ex: `electric_motor.py`  
2. Class names should be CamelCase, no underscores  
Ex: `class ElectricMotor(Component)`  
3. Function names should be all lowercase, separated by underscores  
Ex: `define non_linear`  
4. Variables  
Locals should be all lowercase, separated by underscores  
Ex: `design_power`  
Constants should be all capitalized, separated by underscores  
Ex: `MAX_OVERFLOW`

**Layout:**  
1. Every logical break in code (for example, after a block of code for 1 equation), add a blank line and an inline comment         explaining what the chunk of code is doing:  
`# solves problem one by using the awesome method`  
`code code code`  
`code code code`  

`# solves another problem with an awesomer method`  
`code code code`  
`code code code`  
2. Keep your comments (both the long docstring class comments and inline comments) under 100 characters  


**OpenMDAO Specific:**  
1. Everything from openmdao imported through openmdao.api  
i.e. `from openmdao.api import Component`  
2. Don’t use integers, make everything a float (1.0 not 1). It messes with some OpenMDAO optimization techniques. If you REALLY need discrete integers, contact one of the dev maintainers and we'll help sort it out!  
3. If you have OpenMDAO objectives, make sure the parameters that you are minimizing have the same relative magnitude. You might have to normalize them.  

**Misc:**  
1. Don’t import things unnecessarily (for example, don’t import SqliteRecorder if you don’t use it)  
2. No need to create a local variable for every param, only used if we need to use it multiple times  
3. No need to create unnecessary functions, only need to create if called multiple times within the same file or if makes for much more readable code. In general it is a GOOD THING to break things up into methods   
4. Don't use e** or **0.5, use np.exp or np.sqrt. Expanding on this, if it exists in numpy, use it!    
5. Get rid of debugging print statements (delete or comment out if you REALLY want them to stay)   
6. Check that tests are passing locally before initiating a pull request. Your tests should be named to reflect what they are testing.  

**Documentation:**   
See then numpydoc guide for information on how to document: https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt. Note that we also generate custom documentation for Params and Ouputs using the following headers as well:   
`Params`   
`------`   

`Outputs`  
`-------`  

