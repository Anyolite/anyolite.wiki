Anyolite is designed to take work out of binding Crystal functions to Ruby. However, the way Ruby and Crystal work are more different than their language similarities might show. Therefore, it is necessary to provide certain information to Anyolite in order for it to generate correct bindings which are compliant with the rest of the code.

Anyolite tries to get as many information as possible and provides annotations and options, where the automatic information collection fails. Nonetheless, certain coding guidelines can help in minimizing the amount of annotations needed.

## General code guidelines

### Unsupported types

Anyolite does not support every Crystal time as a return value or argument value for bindings. Therefore, it is necessary to avoid using the following types:
* `Symbol` (will be casted to `String` if not possible otherwise)
* `Slice`
* `Proc`
* `Class` and `Module`

Other types are possible to use, but do not have their full functionality:
* `Pointer` (passed as weak references without type checks)
* `Array` (passed as copy)
* `Hash` (passed as copy)
* `String` (passed as copy)
* `Char` (will be casted to `String` and back)

Some specific types like `Time` are also not directly supported (yet), but could technically be wrapped. 

Safe types with full functionality are:
* `Int` and subtypes
* `Float` and subtypes
* `Bool`
* `Nil`
* User-defined instances of wrapped structs and enums
* User-defined instances of wrapped classes
* Unions of supported types

### Function arguments

Anyolite can cast the return type of a Crystal function to Ruby at runtime, so it does not need to be specified. However, argument types given to Crystal need full specification.

For example, the function
```crystal
def print(something)
  # ...
end
```
could not be wrapped to Anyolite in this state. Providing all possible arguments helps:
```crystal
def print(something : String | Int | Float)
  # ...
end
```

Default values are possible, but still need full type specification:
```crystal
def print(something : String | Int | Float = "Default string")
  # ...
end
```

Another limitation of Anyolite is that default arguments (and also argument types in more nested types) need their full module/class path written out, even if the definition is in the same context:
```crystal
class Dummy
  SOME_CONSTANT = "Hello World"

  def greeter(text : String = SOME_CONSTANT)
    # Anyolite will trigger an error here!
  end

  def greeter(text : String = Dummy::SOME_CONSTANT)
    # This is okay.
  end
end
```
This limitation is due to the fact that Anyolite uses macros for most of its methods, so the definition context is not known at the point where the macro function is called. For the argument types, the context and therefore full path can be determined in many cases, but for default arguments, this is not possible anymore (imagine a default argument like `some_func(other_func(2 * weird_constant + 3))`).

It is possible that future versions of Anyolite will do a better job of determining the full path of types and default arguments, but for now, the safest way is to specify the full path, if in doubt.

### Generic types

Generic types are possible to bind with Anyolite, but not out of the box. You need to specify each single specified generic type at compiletime. For example:
```crystal
module MyModule
  struct Vector(T)
    @x : T
    @y : T
    def initialize(@x : T, @y : T)
    end
  end
end
```
Then, there are two thing to do: Anyolite needs to know that `Vector` is a generic struct with the generic type `T`. Secondly, Anyolite needs to be informed of each used generic type. If we want to have vectors of `Float32`, `Int32` and `String`, the following code will give Anyolite all needed information:
```crystal
module MyModule
  @[Anyolite::SpecifyGenericTypes([T])]
  struct Vector(T)
    @x : T
    @y : T
    def initialize(@x : T, @y : T)
    end
  end

  alias VectorFloat32 = Vector(Float32)
  alias VectorInt32 = Vector(Int32)
  alias VectorString = Vector(String)
end
```
The obvious tradeoff here is that an alias needs to be created for each specified generic type, but these can be added to existing modules without problems. Each specified generic type will then represent a single class in Ruby with all methods.

## Workarounds

### Argument specification

### Non-keyword arguments

### Exclusions

### Renaming

### Simulating overloading

### Handling illegal return types