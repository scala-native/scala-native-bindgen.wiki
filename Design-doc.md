Contents:
1. [Abstract](#abstract)
2. [Rationale](#rationale)
3. [Specification](#specification)

## Abstract
[Scala Native](http://www.scala-native.org/en/latest/) provides bindings for several [C](http://www.scala-native.org/en/latest/lib/libc.html) and [POSIX](http://www.scala-native.org/en/latest/lib/posixlib.html) APIs out of the box. To help complete and maintain [the list](https://github.com/scala-native/scala-native/issues/104) of supported APIs as well as seamlessly use 3rd party native libraries support for automatically generating bindings is needed. The goal is to create a Scala Native program that parses C header files using [LibTooling](https://clang.llvm.org/docs/LibTooling.html) and generates a Scala Native API as well as an sbt plugin to use the binding generator in a project.

## Rationale
It would require a lot of time to implement bindings manually, especially if there are dependencies on other libraries. To make this process automatic binding generator should be implemented.

Also binding generator may provide lots of helpful methods that make usage of Scala Native API easier.

## Specification
Scala Native has multiple limitations that should be addressed. For example, it is not possible to pass a struct by value.

Also it is important to decide how to handle platform specific members and what to do about differences between platforms. Windows is not fully supported in Scala Native, but there are use cases and bindgen may also be used for Windows [scala-native/scala-native#691](https://github.com/scala-native/scala-native/pull/691)

### Platform specific members
Bindgen should provide a way to filter platform specific members.

Also it should provide a way to generate bindings for a specific platform. Probably that can be done by passing certain defines.

### Integration of multiple bindings for different libraries
Library may depend on other libraries. One way of supporting such cases is to generate a Scala file that will contain bindings for all used libraries. But there will be an issues when a project has more complex dependencies.

Clearly there should be a way to reuse already generated bindings.

The list of possible members that may be used by other library:
* typedefs
* structs
* unions
* enums

There is an issue related to it: these members may have names that are different from names in a header.
And it might be difficult (or sometimes impossible) to match members from Scala file with corresponding members in a header.

There are two ways to fix that:
* There should be only one consistent way of translating name from C to Scala. For example: `struct MyStruct` -> `struct_MyStruct`.
  This will disallow renaming members according to Scala naming conventions.
  Also it may be impossible to reuse binding that were implemented by human or other bindgen. 
* There should be a way to say to bindgen how bindings should be matched with header file members.
  This variant is more flexible but it requires additional work from developers therefore they may tend not to reuse existing bindings.

### Support for defines
Scala Native does not support binding for defines. There are two ways of solving this issue.

First way is to bind actual value of a define which is known at compile time.
But it is unclear what to do if there is a complex chain of defines that may also contain private or platform specific members.

The second way is to generate C code that will return the value of define.  
This approach will also allow us to overcome limitation on structs that are passed by value if bindgen generates corresponding C code.

Here is [the example](https://github.com/nadavwr/scala-native-sbt-jni-example) of how to build C code as part of a Scala Native project. It requires [sbt-jni](https://github.com/jodersky/sbt-jni) plugin.

Below is the scheme of whole process:
![](https://github.com/kornilova-l/scala-native-bindgen/blob/master/images/bindgen-scheme.png)
### Structs that are passed by value
Scala native does not support passing structs by value, but it is possible to generate C code that will do this.

Consider the example:
```c
struct MyStruct {
    int a;
};

void handleStruct(struct MyStruct myStruct);
```
Bindgen will generate following C code that converts pointer to value and calls `handleStruct` function:
```c
void scalanative_handleStruct(struct MyStruct *myStruct) {
    handleStruct(*myStruct);
}
```
And following Scala bindings:
```scala
...
  type struct_MyStruct = native.CStruct1[native.CInt]

  @native.link("scalanative_handleStruct")
  def handleStruct(myStruct: native.Ptr[struct_MyStruct]): Unit = native.extern
...
```

### Tooling
There should be an easy way to generate bindings and use them in a project.

Currently I do not know if it is possible to compile a standalone executable without the dependency on LLVM (see [#46](https://github.com/kornilova-l/scala-native-bindgen/pull/46)). Even if it is not possible, it should not be a problem because LLVM is required by Scala Native so it is likely installed on a user machine.

It is a good idea to implement an sbt plugin that will take a path to a header file, path to output directory and optional parameters such as:
* list of existing bindings
* package name of resulting scala file
* prefixes of members that will be excluded
* additional arguments to the compiler command line

The plugin also may wrap [sbt-jni](https://github.com/jodersky/sbt-jni) plugin, so there will be a task to compile generated C code to a library.