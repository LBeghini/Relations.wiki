# Operation Strings

This program utilizes String inputs to get the solutions. The Operation Strings where design so you can make more diverse operations.

## Basic relations

This simple relates a Set to another.

### Example

Given Sets `A = {0, 1, 2, 3, 4}` and `B = {0, 1, 4, 9, 16}`, then
```
-----------------------------------------------
OPERATION STRING: A / B
-----------------------------------------------
R: A -> B
-----------------------------------------------
```

## Compound Relation

This operation relates three or more sets. The result is a relation of the first set with the last one.

### Example

Given Sets `A = {0, 1, 2, 3, 4}`, `B = {0, 1, 4, 9, 16}` and  `C = {9, 0, 10, 2, 3}`, then

```
------------------------------------------------
OPERATION STRING: A / B = C
------------------------------------------------
R: A -> C
-----------------------------------------------
```
> The result is equivalent to dividing the operation in:  
`R: A -> B`  
`S: B -> C`  
Resulting in:  
`RoS: A -> C` 


# Relations

When the program starts, it show the Sets founded in the file ```set.txt```.  
With these, you can choose one of the following operations to relate sets, that are represented by a special characther:  

|    RELATION    |   OPERATOR  |
| :------------  | :---------: |
| Greather than  |      >      |
| Less than      |      <      |
| Equals         |      =      |
| Square of      |      *      |
| Square root of |      /      |

> It's important to pay attention to the *syntax* of each operation.

## Greather than

Returns the elements in A that are Greather than (`>`) the elements in B.

### Example

Given Sets `A = {0, 1, 2, 3, 4}` and `B = {0, 1, 4, 9, 16}`, then
```
------------------------------------------------
OPERATION STRING: A > B
------------------------------------------------
R: A -> B
<1,0>,<2,0>,<2,1>,<3,0>,<3,1>,<4,0>,<4,1>
------------------------------------------------
```

## Less than

Returns the elements in A that are Less than (`<`) the elements in B.

### Example

Given Sets `A = {0, 1, 2, 3, 4}` and `B = {0, 1, 4, 9, 16}`, then
```
------------------------------------------------
OPERATION STRING: A < B
------------------------------------------------
R: A -> B
<0,1>,<0,4>,<0,9>,<0,16>,<1,4>,<1,9>,<1,16>,<2,4>,<2,9>,<2,16>,<3,4>,<3,9>,<3,16>,<4,9>,<4,16>
------------------------------------------------
```

## Equals

Returns the elements in A that are Equals (`=`) the elements in B.

### Example

Given Sets `A = {0, 1, 2, 3, 4}` and `B = {0, 1, 4, 9, 16}`, then
```
------------------------------------------------
OPERATION STRING: A = B
------------------------------------------------
R: A -> B
<0,0>,<1,1>,<4,4>
------------------------------------------------
```

## Square of

Returns the elements in A that are the Square of (`*`) the elements in B.

### Example

Given Sets `A = {0, 1, 2, 3, 4}` and `B = {0, 1, 4, 9, 16}`, then
```
------------------------------------------------
OPERATION STRING: A * B
------------------------------------------------
R: A -> B
<0,0>,<1,1>
------------------------------------------------
```

## Square root of

Returns the elements in A that are the Square root of (`/`) the elements in B.

### Example

Given Sets `A = {0, 1, 2, 3, 4}` and `B = {0, 1, 4, 9, 16}`, then
```
------------------------------------------------
OPERATION STRING: A / B
------------------------------------------------
R: A -> B
<0,0>,<1,1>,<2,4>,<3,9>,<4,16>
------------------------------------------------
```

# Concepts

Concepts that are important in order to classify the relation created.

## Ordered pairs
Ordered pair (denoted by `<x, y>`) is a pair of elements that relate to each other in a relation.

### Example:
```
R: A -> B
<a1,b1>,<a2,b2>
```
>This shows that in a Relation from A to B, the element `a1` in A relates to the element `b1` in B; the element `a2` in A relates to the elemment `b2` in B;

## Domain
Domain is the Set of every elements of the A that relates to a B element. It is each element of A in a relation.

### Example:
```
R: A -> B
<a1,b1>,<a2,b2>
Domain: {a1, a2}
```
## Image
Image is the Set of every element in B that receive a relation from A. It is each element of B in a Relation.

### Example:
```
R: A -> B
<a1,b1>,<a2,b2>
Image: {b1, b2}
```

# Classifications
Based on the relation, some classifications can be made.

## Functional
A relation is Functional if for every ordered pair `<x, y>` in the relation, there's only one `x`.

### Example:
 
Given Sets `A = {a1, a2, a3}` and `B = {b1, b2, b3}`
```
R: A -> B
<a1,b1>,<a1,b2>,<a2,b3>
Functional: false
```
>The `a1` element appears twice in the ordered pairs.

## Injective
A relation is Injective if for every ordered pair `<x, y>` in the relation, there's only one `y`.

### Example:
Given Sets `A = {a1, a2, a3}` and `B = {b1, b2, b3}`
```
R: A -> B
<a1,b1>,<a1,b2>,<a2,b3>
Injective: true
```
>Every element of B appears in the ordered pairs.

## Total
A relation is Total if the domain is equal to the A original set, if every element of A appears in the resulted `x` of `<x, y>` ordered pairs.

### Example:
Given Sets `A = {a1, a2, a3}` and `B = {b1, b2, b3}`
```
R: A -> B
<a1,b1>,<a1,b2>,<a2,b3>
Domain: {a1, a2}
Total: false
```
> The `a3` element of A does not appears in the domain of the relation.

## Surjective
A relation is Surjective if the image is equal to the B original set, if every element of B appears in the resulted `y` of `<x, y>` ordered pairs.

### Example:
Given Sets `A = {a1, a2, a3}` and `B = {b1, b2, b3}`
```
R: A -> B
<a1,b1>,<a1,b2>,<a2,b3>
Image: {b1, b2, b3}
Surjective: true
```
> Every element of B appears in the image of the relation.

## Monomorphism
A relation is a Monomorphism if it is Total and Surjective.

### Example:
Given Sets `A = {a1, a2, a3}` and `B = {b1, b2, b3}`
```
R: A -> B
<a1,b1>,<a1,b2>,<a2,b2>,<a2,b3>,<a3,b3>
Domain: {a1, a2, a3}
Image: {b1, b2, b3}
Functional: false
Injective: false
Total: true
Surjective: true
Monomorphism
```
## Epimorphism
A relation is a Epimorphism  if it is Functional and injective.

### Example:
Given Sets `A = {a1, a2, a3}` and `B = {b1, b2, b3}`
```
R: A -> B
<a1,b1>,<a2,b2>
Domain: {a1, a2}
Image: {b1, b2}
Functional: true
Injective: true
Total: false
Surjective: false
Epimorphism
```

## Isomorphism
A relation is an Isomorphism if it is Functional, Injective, Total and Surjective. In other words, a isomorphism is when a relation is a Monomorphism and Epimorphism.

### Example:
Given Sets `A = {a1, a2, a3}` and `B = {b1, b2, b3}`
```
R: A -> B
<a1,b1>,<a2,b2>,<a3,b3>
Domain: {a1, a2, a3}
Image: {b1, b2, b3}
Functional: true
Injective: true
Total: true
Surjective: true
Isomorphism
```