An explanation of the structure and functionality of the `TypeConstraints` class in `base.py`

TypeConstraints is an object that contains all of the type constraints in the source program, stored in the form of nodes and edges

## TNodes
* type: type
* concrete_type: Optional[_TNode]
* adj_list: List[Tuple(_TNode, _TNode, NodeNG)]
* ast_node: Optional[NodeNG]
* is_concrete: bool

## Edges
* Tuple(_TNode, _TNode, NodeNG)

## TypeConstraints
* _nodes: List[_TNode]
* _edges: List[Tuple(_TNode, _TNode, NodeNG)]
* type_to_tnode: Dict[type, _TNode]
* _concrete_nodes: List[_TNode]
* is_adjacent(tn1: TNode, tn2: TNode) -> Tuple(_TNode, _TNode, NodeNG): 

### make_set(t: type, a: NodeNG = None) -> _TNode
* Check if TNode of type t already exists, by looking up in `type_to_tnode`, return if it exists
* Create TNode with type = t, adj_list = None, resolved_type = None, self.ast_node = a
* Add entry to `type_to_tnode`

### find(t: type) -> type:
* Lookup t in type_to_tnode
* If t is a TypeVar, or the TNode has no concrete_type, begin searching through adjacency lists until a concrete node is found
* Keep track of TNodes explored up until that point, and update with new concrete_type when a concrete_type is found
* Return concrete type or None

### unify(t1: type, t2: type, ast_node: NodeNG) -> TypeResult:
* Lookup or create a TNode associated with each t1 and t2
* Call find on both to see if either an be resolved to a concrete type
* If they both resolve to the concrete type, create an edge between the nodes, and return a TypeInfo
* If they resolve to incompatible concrete types, return a TypeFail
* If one of the two does not resolve to a concrete type, create an edge between the two TNodes
  * If performance is not affected significantly, update the TNode without a concrete type to have the same concrete type as the other
* If both do not resolve to concrete types, create an edge between the two TNodes