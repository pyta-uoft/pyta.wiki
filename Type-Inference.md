Type Inference is done by a group of functions and classes in `typecheck/base.py` and `transforms/type_inference_visitor.py`

A string representing the text of a source program is passed to `astroid.parse()`, which returns an astroid `Module`, the root node of an Abstract Syntax Tree.

A `TypeInferer` object registers various functions to a `TransformVisitor` object. This `TransformVisitor` object is instantiated by calling `environment_transformer()` or `type_inference_transformer()`, which each return a `TransformVisitor`.

Each `TransformVisitor` has a `visit()` attribute function. When the `visit()` function is called with `Module` as an argument, the `TransformVisitor` traverses the tree, performing the functions that have been registered to it.

The `TypeInferer` object also contains as attributes a `TypeConstraints` instance and a `TypeStore` instance. 
`TypeConstraints` is an object that contains all of the type constraints in the source program, mainly compromised of a disjoint set data structure. The nodes of this disjoint set data structure are `_TNodes`. `TypeConstraints` also contains most of the functions for creating and checking type inferences.

As `type_inference_transformer().visit()` traverses the astroid tree, it uses various functions from `TypeConstraints` to augment each astroid node with the attribute `inf_type`, where our primary efforts are focused. `inf_type` is of type TypeInfo or TypeFail, which are further described below. 

### Example
![](https://github.com/justinpark715/pyta/blob/diagrams/diagrams/TypeFail-with-AST-TNodes2.png)
```
a = 1
a = 'abc'
```
Type Inference on the example code above would result in the following:

The code as a whole is parsed and represented as an astroid `Module`. A `TypeInferer` object creates `TransformVisitor` objects, and calls `visit()` on the astroid `Module`.

Most of the significant Type Inference operations are performed on the two `astroid.Assign` nodes. When visiting the `a = 1` node, the variable `a` is unified with the integer `1`. In the process of unification, two `_TNode`s are created, with `~T0` representing the type of `a`. The parent of the `~T0` node is set to `int` node.

When visiting the `a = 'abc'` node, there is an attempted unification of `a` and `'abc'`. The type of `a` is looked up, and found to be `~T0`, which is resolved to be an integer. As an integer and a string cannot be unified, this results in a `TypeFail`. The `TypeFail` stores the information of the two `_TNodes` of the types that could not be unified, as well as the astroid node `a = 'abc'`, as the source of the `TypeFail` error. 

## TypeInfo
Represents the result of a successful type check operation

Attributes:
- type: The inferred type of the associated astroid node

## TypeFail
Represents the result of a failed type check operation

Attributes:
- msg: A string message explaining the cause of the unification error. Will be phased out after full support for new TypeFail attributes is finished.
- src_node: The astroid node that represents the point in the code at which the error occurs
- tnode1: The _TNode representing the first of the two types that failed to unify
- tnode2: The _TNode representing the second of the two types that failed to unify

## _TNode
A node in the TypeConstraints disjoint set data structure

Attributes:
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
    * ie., in the program `x = 1`, there is an edge (TNode(x), TNode(int), NodeNG('x = 1')
* ast_node: Optional[NodeNG]
  * The astroid Node that uses this type
  * Necessary for TypeVar nodes
  * ie. in the program `x = 1`, one TNode exists with type = ~T0, ast_node = 'x', and another TNode exists with type = int, ast_node = None

## Unification

More details about the functionality of TypeConstraints can be found in [TypeConstraints](https://github.com/pyta-uoft/pyta/wiki/TypeConstraints)

## Expected Behavior

### Example 1

```
a = 1
b = 'two'
a = b
```
Calling `unify` on `a = 1` should result in a TypeInfo, where type = int
Calling `unify` on `b = 'two'` should result in a TypeInfo, where type = str
Calling `unify` on `a = b` should result in a TypeFail, where:
- tnode1 = a
- tnode2 = b
- src_node = the Assign node representing `a = b`

![](https://github.com/justinpark715/pyta/blob/diagrams/diagrams/TypeFail-two-vars.png)

### Example 2

```
def f(x):
    return x + 1

a = 'hello'

f(a)
```
Calling `unify` on `f(a)` should result in a TypeFail, where:
- tnode1 = x
- tnode2 = a
- src_node = the Call node representing `f(a)`
![](https://github.com/justinpark715/pyta/blob/diagrams/diagrams/TypeFail-func.png)
### Example 3

```
def f(x):
    return x + 1

f()
f(2, 3)
```
Calling `unify` on `f()` should result in a TypeFail, where:
- tnode1 = Callable[[x], int]
- tnode2 = Callable[[], int]
- src_node = the Call node representing `f()`
![](https://github.com/justinpark715/pyta/blob/diagrams/diagrams/TypeFail-func-args.png)

Calling `unify` on `f(2, 3)` should result in a TypeFail, where:
- tnode1 = Callable[[x], int]
- tnode2 = Callable[[int, int], int]
- src_node = the Call node representing `f(2, 3)`
![](https://github.com/justinpark715/pyta/blob/diagrams/diagrams/TypeFail-func-args2.png)

### Example 4

```
a = (1, 2)
a = ('one', 'two')
```
Calling `unify` on `a = (1, 'two')` should result in a TypeFail, where:
- tnode1 = Tuple[int, int]
- tnode2 = Tuple[str, str]
- src_node = the Assign node representing `a = (1, 'two')`

## Expected Behavior: Illustrations

Shown below are illustrations of the anticipated disjoint-set structure for several scenarios. A directed arrow signifies the `parent` attribute of a `_TNode`. Where applicable, the resulting `TypeFail` is also shown, with dashed edges pointing to the `tnode1` and `tnode2` attributes.

### Example 1

```
x = 3
x = 'abc'
```

![](https://github.com/simeonkr/pyta/blob/typecheck-doc/python_ta/typecheck/doc-img/g1.png)

### Example 2

```
def f(a, b):
    return a == b

f('abc', True)
```

![](https://github.com/simeonkr/pyta/blob/typecheck-doc/python_ta/typecheck/doc-img/g2.png)

### Example 3

```
x = 3
y = x

def f(a):
    return a == 'abc'

f(y)
```

![](https://github.com/simeonkr/pyta/blob/typecheck-doc/python_ta/typecheck/doc-img/g3.png)


### Example 4

```
x = 0

def f(a):
    return a + x

def g(b):
    return b + 'abc'

g(f(x))
```

![](https://github.com/simeonkr/pyta/blob/typecheck-doc/python_ta/typecheck/doc-img/g4.png)

### Example 5

```
def f(a, b):
    if a > 0 and b:
        a = b
```

![](https://github.com/simeonkr/pyta/blob/typecheck-doc/python_ta/typecheck/doc-img/g5.png)

### Example 6

```
def f(a, b):
    c = a
    return b + c

def g(x, y):
    return f(x, y) + 'abc'
```

![](https://github.com/simeonkr/pyta/blob/typecheck-doc/python_ta/typecheck/doc-img/g6.png)