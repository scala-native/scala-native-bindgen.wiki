Contents:
1. [Abstract](#abstract)
2. [Rationale](#rationale)
3. [Specification](#specification)

## Abstract
[Scala Native](http://www.scala-native.org/en/latest/) provides bindings for several [C](http://www.scala-native.org/en/latest/lib/libc.html) and [POSIX](http://www.scala-native.org/en/latest/lib/posixlib.html) APIs out of the box. To help complete and maintain [the list](https://github.com/scala-native/scala-native/issues/104) of supported APIs as well as seamlessly use 3rd party native libraries support for automatically generating bindings is needed. The goal is to create a Scala Native program that parses C header files using [LibTooling](https://clang.llvm.org/docs/LibTooling.html) and generates a Scala Native API as well as an sbt plugin to use the binding generator in a project.

## Rationale
It would require a lot of time to implement bindings manually, especially if there are dependencies on many other libraries. To make this process automatic binding generator should be implemented.

Also binding generator may provide lots of helpful methods that make usage of Scala Native API easier.

## Specification
Scala Native has multiple limitations that should be addressed for bindgen development. For example, it is not possible to pass a struct by value.

Also it is important to decide how to handle platform specific members and what to do about differences between platforms. Windows is not fully supported in Scala Native, but there are use cases and bindgen may also be used for Windows [scala-native/scala-native#691](https://github.com/scala-native/scala-native/pull/691)

### Platform specific members
Bindgen should provide a way to filter platform specific members.

Also it should provide a way to generate bindings for a specific platform. Probably that can be done by passing certain defines.

### Integration of multiple bindings for different libraries
Libraries depend on each other. One way of supporting such cases is to generate a Scala file that will contain bindings for all used libraries. But there will be issues when a project has more complex dependencies.

Clearly there should be a way to reuse already generated bindings.

### Support for defines
Scala Native does not support binding for defines. There are two ways of solving this issue.

First way is to bind actual value of a define which is known at compile time.
But it is unclear what to do if there is a complex chain of defines that may also contain private or platform specific members.

The second way is to generate C code that will return the value of define.  
This approach will also allow us to overcome limitation on structs that are passed by value if bindgen generates corresponding C code.

What is the way of providing C sources to Scala Native rather than compiling them and installing the library?

### Structs that are passed by value


### Tooling
