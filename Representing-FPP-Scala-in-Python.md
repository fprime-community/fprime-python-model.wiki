## Scala Traits

In Python, use **abstract base classes**
- Abstract base classes can not be instantiated
- Can define both concrete/default implementations and abstract methods
  - Abstract methods must be implemented in the concrete subclass that inherits from the abstract base class
- Supports multiple inheritance - Python classes can be derived from one or more abstract base classes
- See Abstract Base Class docs for more information https://docs.python.org/3/library/abc.html

## Scala Objects
In Python, use the **Singleton** pattern
- Creates an instance only if there is no instance created so far, otherwise return the instance that has already been created

## Scala Case Classes
In Python, use the `dataclass` module with `frozen=True` for immutability (attributes can not be changed after the object has been initialized).
- Creates boilerplate code and is typically used for data-holding objects.
  - Module includes decorators and functions for generating special methods like `__init__` (used to initialize attributes).
- See docs for more information https://docs.python.org/3/library/dataclasses.html

## Generic Types and Classes
In Python, use the `TypeVar` type variable (part of the `typing` library) to define generic functions.

Example:
```python
from typing import TypeVar, Sequence

T = TypeVar('T')

# generic function
def some_generic_func(l: List[T]) -> T:
    pass
```

Can also define generic classes extending the `typing.Generic` class.

Example:
```python
from typing import TypeVar, Generic

T = TypeVar('T')

class Stack(Generic[T]):
    def __init__(self) -> None:
        # Create an empty list with items of type T
        self.items: list[T] = []

    def push(self, item: T) -> None:
        self.items.append(item)
```

https://docs.python.org/3/library/typing.html#typing.TypeVar

## Option
Use python's typing.Optional when using type hints. 
`typing.Optional[T]` can be used to indicate that a variable
or function parameter might be None or a value of type `T`

## Private Variables
Python does not have private variables, but a convention exists when naming a variable to mark it as private.
Prefix a variable with an underscore to denote that it should be treated as a non-public part of the class.

## Static Variables
Class variables are essentially Python's implementation of static variables.
- Attributes that belong to the class and are not tied to a specific instance of the class

## Static Members

Using module as a namespace is the most pythonic way to represent static members

```scala
class Circle(val radius: Double) {
  def area: Double = Circle.pi * radius * radius
}

object Circle {
  // Static-like member
  val pi: Double = 3.14159

  // Static-like method
  def fromDiameter(diameter: Double): Circle = new Circle(diameter / 2)
}
```

```python
# circle.py
pi = 3.14159

class Circle:
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return pi * self.radius ** 2

def from_diameter(diameter):
    return Circle(diameter / 2)
```

Static type checker options: [Pyre](https://pyre-check.org/), [mypy](http://mypy-lang.org/), [pyright](https://github.com/Microsoft/pyright),[pytype](https://github.com/google/pytype)

- Mypy type checks programs that have type annotations conforming to [PEP 484](https://www.python.org/dev/peps/pep-0484/). The aim is to support almost all Python language constructs in mypy.

Runtime type checkers: Pytypes, Typeguard, beartype

Typeguard
- Library provides run-time checking for functions with PEP 484 (syntax for function annotations) argument and return type type annotations
- https://typeguard.readthedocs.io/en/latest/userguide.html