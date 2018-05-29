Here we explain the structure and functionality of the `TypeConstraints` class in `base.py`

An instance of TypeConstraints represents the type constraints of a program as a graph whose nodes are the types and whose edges mark 'bound' types. Types can be concrete types like int or str, Callable[[int], int], type variables of the form TypeVar(str), or a mix of the two as in Callable[[TypeVar('~T0')], int]`. All nodes within a given graph component are constrained to have the same type (thus there can be at most one concrete type in a component).

## TNodes
* type: type
  * Type associated with TNode
  * ie. int, str, TypeVar('~T0'), Callable[[int], int]
* parent: Optional[_TNode]
  * TNode associated with the type that this type resolves too. Used to quickly resolve concrete types. This attribute is not set automatically, but rather updated after the first time a `find` call is done on this done. 
  * Necessary if type is not concrete
  * ie. if type is ~T0, then concrete_type might be a TNode with type = int
* adj_list: List[Tuple(_TNode, NodeNG)]
  * List of edges that contain this TNode
  * Tuple(_TNode, NodeNG)
    * First is the other TNode that this TNode connects to the _TNodes that are being connected
    * Last parameter is the astroid node that gives us reason to believe these two TNodes are connected
    * ie., in the program `x = 1`, there is a TNode(x) with an edge (TNode(int), NodeNG('x = 1')) and a TNode(int) with an edge (TNode(x), NodeNG('x = 1'))
* ast_node: Optional[NodeNG]
  * The astroid Node that uses this type
  * Necessary for TypeVar nodes
  * ie. in the program `x = 1`, one TNode exists with type = ~T0, ast_node = 'x', and another TNode exists with type = int, ast_node = None

## TypeConstraints
* _nodes: List[_TNode]
  * List of all TNodes
* type_to_tnode: Dict[type, _TNode]
  * Dictionary to look up the TNode associated with any given type. This marks a significant change from the currently existing `_tvar_to_tnode` which only contains lookups for TypeVars. This also means that there will only be one TNode associated with each concrete type, another significant change.

### make_set(t: type, a: NodeNG = None) -> _TNode
* Check if TNode of type t already exists, by looking up in `type_to_tnode`, return if it exists
* Create TNode with type = t, adj_list = None, concrete_type = None, self.ast_node = a
* Set concrete_type if applicable
* Add entry to `type_to_tnode`

### find(tn: _TNode) -> type:
* If the tn has a parent node, return the type of the parent node
* If not, then this TNode has not been visited by find before, or has not concrete type. Begin searching through adjacency lists until a node with a parent, or a concrete node is found
* Keep track of TNodes explored up until that point, and update all of their parent values when a concrete type node is found
* Return concrete type or None

### unify(t1: type, t2: type, ast_node: NodeNG) -> TypeResult:
* Lookup or create a TNode associated with each t1 and t2
* Call find on both to see if either an be resolved to a concrete type
* If they both resolve to the concrete type, create an edge between the nodes, and return a TypeInfo
* If they resolve to incompatible concrete types, return a TypeFail
* If one of the two does not resolve to a concrete type, create an edge between the two TNodes
  * If performance is not affected significantly, update the TNode without a concrete type to have the same concrete type as the other
* If both do not resolve to concrete types, create an edge between the two TNodes
* If a new edge is created, update the adjacency list of each TNode, as well as the list of edges in TypeConstraints

## Examples
```
a = 1
b = a
c = b
```
![](https://github.com/justinpark715/pyta/blob/diagrams/diagrams/TNodes.png)

```
def f(a):
    b = a
    c = b
    return c
```
![](https://github.com/justinpark715/pyta/blob/diagrams/diagrams/TNodes-func.png)

```
def f(a):
    b = a
    c = b
    c = 1
    return c
```
![](https://github.com/justinpark715/pyta/blob/diagrams/diagrams/TNodes-func-concrete.png)