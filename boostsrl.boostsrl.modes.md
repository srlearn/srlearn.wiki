# boostsrl.boostsrl.modes

```python
boostsrl.boostsrl.modes(background, target, bridgers=None, precomputes=None, loadAllLibraries=False,
useStdLogicVariables=False, usePrologVariables=False, recursion=False, lineSearch=False, resampleNegs=False, 
treeDepth=None, maxTreeDepth=None, nodeSize=None, numOfClauses=None, numOfCycles=None, minLCTrees=None, 
incrLCTrees=None)
```

Specify background knowledge for a target domain, which will be passed to boostsrl during learning.

### Parameters

* `background`: a list of strings in predicate logic notation defining how to search over the hypothesis space.
* `target`: a list of strings representing the target predicate(s).
* `bridgers`: list of strings, or None. Optional.
* `precomputes`: dictionary where keys are predicates and values are definitions, or None. Optional.
* `loadAllLibraries`: boolean. Optional.
* `useStdLogicVariables`: boolean. Optional.
* `usePrologVariables`: boolean. Optional.
* `recursion`: boolean. Optional.
* `lineSearch`: boolean. Optional.
* `resampleNegs`: boolean. Optional.
* `treeDepth`: int. Optional.
* `maxTreeDepth`: int. Optional.
* `nodeSize`: int. Optional.
* `numOfClauses`: int. Optional.
* `numOfCycles`: int. Optional.
* `minLCTrees`: int. Optional.
* `incrLCTrees`: int. Optional.