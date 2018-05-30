Here we explain the structure and functionality of the `TypeConstraints` class in `base.py`

An instance of TypeConstraints represents the type constraints of a program as a graph whose nodes are the types and whose edges mark 'bound' types. Types can be concrete types like int or str, Callable[[int], int], type variables of the form TypeVar(str), or a mix of the two as in Callable[[TypeVar('~T0')], int]`. All nodes within a given graph component are constrained to have the same type (thus there can be at most one concrete type in a component).

## TNodes
* type: type
  * Type associated with the current _TNode
  * e.g., int, str, TypeVar('~T0'), Callable[[int], int]
* parent: Optional[_TNode]
  * The TNode that represents the component of the current node (usually has a concrete type, but could also have a GenericMeta type like Callable[[TypeVar('~T0')], int]). Used to quickly resolve types. This attribute is not set automatically, but rather updated after the first time a `find` call is done on this done. 
* adj_list: List[Tuple(_TNode, NodeNG)]
  * List of tuples where each tuple is of the form (_TNode, NodeNG)
    * The first value in the pair is another TNode whose type has been unified with the type of the current TNode.
    * The second value is an astroid node that provides the 'reason' why the two types were unified.
    * For example, running type inference for the program `x = 1`, results in two TNodes being created. The TNode corresponding to `x` has an adjacency list containing (TNode(int), NodeNG('x = 1')) and the TNode corresponding to int has an adjacency list containing (TNode(TypeVar('~T0')), NodeNG('x = 1')).
* ast_node: Optional[NodeNG]
  * The astroid Node associated with this type
  * Necessary for TypeVar nodes.
  * e.g., in the program `x = 1`, one TNode exists with type = TypeVar(~T0), ast_node = 'x', and another TNode exists with type = int, ast_node = None

## TypeConstraints
* _nodes: List[_TNode]
  * List of all TNodes
* type_to_tnode: Dict[type, _TNode]
  * Dictionary to look up the TNode associated with any given type. This marks a significant change from the currently existing `_tvar_to_tnode` which only contains lookups for TypeVars. This also means that there will only be one TNode associated with each concrete type, another significant change.

### make_set(t: type, a: NodeNG = None) -> _TNode
* Check if TNode of type t already exists, by looking up in `type_to_tnode`, return if it exists.
* Create TNode with type = t, adj_list = None, concrete_type = None, self.ast_node = a
* Set concrete_type if applicable.
* Add entry to `type_to_tnode`.

### find_parent(tn: _TNode) -> type:
* If the tn has a parent node, return the type of the parent node.
* If not, then this TNode has not been visited by find before, or does not have a concrete (or GenericMeta) type. Begin searching through adjacency lists until a node with either a parent attribute, a concrete type or a GenericMeta type is found.
* Keep track of TNodes explored up until that point, and update all of their parent values when a concrete type (or GenericMeta type) node is found.
* Return the found node if it has a concrete type.
* If it is a GenericMeta type, recursively call find_parent on all the arguments of the type, and return a TNode for the resulting type.
* If the search fails, return None.

### unify(t1: type, t2: type, ast_node: NodeNG) -> TypeResult:
* Lookup or create a TNode associated with each of t1 and t2.
* Call find_parent on both, and see if either can be resolved to a concrete type.
* If they both resolve to the same concrete type, return a TypeInfo object containing that type.
* If they resolve to incompatible concrete types, return a TypeFail object containing the two nodes and the ast_node (as the src_node).
* If at least one of the types resolves to a TypeVar (find did not succeed for that TNode), create an edge between the two TNodes (by updating the adjacency lists of both TNodes).
  * If find succeeded on one of the TNodes, update the parent attribute of the other TNode.
* If both resolve to GenericMeta types, first make sure the two types are compatible (e.g., both are Callable types) and have the same number of arguments. Then recursively call unify on the arguments of both types.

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