# TypeResult Documentation

## TypeInfo
Represents the result of a successful type check operation

Attributes:
- type: Set to the inferred type of the associated astroid node

## TypeFail
Represents the result of a failed type check operation

Attributes:
- msg: Set to a string message explaining the cause of the unification error. Will be phased out after full support for new TypeFail attributes is finished
- src_node: The astroid node that represents the point in the code at which the error occurs
- tnode1: The _TNode representing the first of the two types being unified
- tnode2: The _TNode representing the second of the two types being unified 

## _TNode
A node in the TypeConstraints disjoint set data structure

Attributes:
- type: The type represented by the current _TNode
- origin: 
- parent: A _TNode representing this _TNode's parent in the disjoint set data structure
- **new** reason: An astroid node representing the line of code on which this _TNode is associated with its parent _TNode

## Unification


## Type Inference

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

Calling `unify` on `f(2, 3)` should result in a TypeFail, where:
- tnode1 = Callable[[x], int]
- tnode2 = Callable[[int, int], int]
- src_node = the Call node representing `f(2, 3)`

### Example 4

```
a = (1, 2)
a = ('one', 'two')
```
Calling `unify` on `a = (1, 'two')` should result in a TypeFail, where:
- tnode1 = Tuple[int, int]
- tnode2 = Tuple[str, str]
- src_node = the Assign node representing `a = (1, 'two')`

### Example 5

```
x = 3
y = x
```

![](https://github.com/simeonkr/pyta/blob/typecheck-doc/python_ta/typecheck/doc-img/g1.png)
