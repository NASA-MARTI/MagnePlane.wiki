**Q: What's an IndepVarComp?**

**A: From Justin Gray, Project Manager of OpenMDAO:**

justingray [2:20 PM] every variable has to have an ultimate src, parameters are just there to declare dependencies. IndepVarComps just provide a src for variables that would not otherwise have them (the independent variables of a problem) but most variables get their source from the output of a specific component. For convenience, we allow one exception to the “everything has to have a src” rule: if you have a component, that has parameters, and they don’t end up with any src, we call these parameters hanging parameters. They end up being constant values that the user can set if they wish, but which the optimizer can’t vary; hence, they are a parameter. That's the basic variable philosophy.  

OpenMDAO is a modular framework, encouraging the combination of many disciplinary components. We assume that in most cases, these components are written by different people. If Bob writes a component to predict tube weight, he might declare a parameter for the density of the steel. He’ll give that a default value, so that if you take his component and use it in a model that doesn’t otherwise provide a density of steel from somewhere, his code can still run. Also, it provides him a way of telling the user of his component what he expects a reasonable value for that parameter to be. The assumption being that you can run with all the default values and get a reasonable answer out

