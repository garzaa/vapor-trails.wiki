# xNode scene graphs
They inherit from some graph and do NOT work in prefab mode, which is fine.
```c#
public class MySceneGraph : SceneGraph<MyGraph> { }
```
Use these to link Activatables, since it sucks to do it manually in the scene.

## Control Flow
1. graph starts - try to load state from disk
2. if no state, fetch and evaluate root node (re-use combat graph stuff?)
3. on node enter, evaluate it
4. call any activatables - how often? on enter? on update? some little checkbox there, perhaps?
5. evaluate the next node

## Considerations
- [ ] nodes with activatables should be dead ends (enforce this with ports)
- [ ] forks: yes/no, game states, all or none? be careful with boolean logic there. maybe just not/and/or nodes
- [ ] persistence: it can potentially branch, so keep track of the current node(s) and their activation polling
- [ ] nodes should just be able to reference scene activation criteria
- [ ] graph, or nodes, should maybe re-activate past nodes when loading state from disk (recurse backwards)
- [ ] how much should each node know, versus how much should the graph know (answer is always top-level should know more)

## Naming
- the graph itself should be named something not Scene Graph, Activatable Graph maybe? behaviorgraph? ~assetgraph?~ Action Graph is nice and generic