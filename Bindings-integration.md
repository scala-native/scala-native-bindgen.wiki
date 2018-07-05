## Abstract

A library bindings may use types from other libraries.  
There should be a way to reuse already generated types.

## Rationale
* It will help to avoid casting object if it is used by functions from two or more libraries.
* It will make output shorter and less messy.

## Issues
* There should be a convenient way for a programmer to specify what bindings will be reused.
* Types do not have annotations that help to map C types to binding types.  
    Consider for following struct:
    ```c
    struct point {
        int x;
        int y;
    };
    ```
    Bindgen will generate type with name `struct_point`:
    ```scala
    type struct_point = native.CStruct2[native.CInt, native.CInt]
    ```
    But there is no naming rule and name may be any.
* A library may have multiple header files, so there should be a way to specify which header
    file belongs to which library.  
    It is not clear if bindgen should generate one object for whole library or separate object for each header.  

## Decisions
### One Scala file for each header file
Some libraries may contain lots of headers and it will be not convenient to have only one scala object for all of them.  
For example, Scala Native has separate file for each header from libc (see [scala.scalanative.native] package).  
Also separate headers usually contain different functionalities so it will be correct to keep them separate.

I suggest generating separate file for each header.

It would be good if all headers of a library are located in one package, but it may not always be the case and bindgen should provide a way to specify package for each header file.

### How to match headers
I suppose we may assume that include directives with angle brackets are unique.  
Situation when bindings object reuses types from two different header files with the same name is not possible because compiler cannot distinguish between identical includes and therefor such header will be invalid.

So config file should contain header names in the same form as if they are used in include directive `#include <...>`.

The question is whether we can check if a parsed `LiteralSupport.h` header is `clang/Lex/LiteralSupport.h` or it belongs to other library. Note that directive that included this header may have relative path `#include "../LiteralSupport.h"`.

### Config file format

Assuming the above thoughts it is okay if a config file contains mapping from header files to scala objects:
```
complex.h=scala.scalanative.native.complex
ctype.h=scala.scalanative.native.ctype
clang/Frontend/CompilerInstance.h=org.scalanative.bindings.clang.frontend.CompilerInstance
```
But this format might be inconvenient if it contains lots of entries, so we may use more complex format that contains excessive information about library name:
```json
{
  "bzip2": {
    "package": "org.scalanative.bindings.bzip2",
    "headers": [
      "bzlib.h"
    ]
  },
  "libc": {
    "package": "scala.scalanative.native",
    "headers": [
      "math.h",
      "stdio.h",
      {
        "header": "stdlib.h",
        "name": "otherName"
      },
      {
        "header": "string.h",
        "package": "other.package"
      }
    ]
  }
}
```

Library entry contains list of headers and default library package (the package may be overridden in header entry).

Header entry may be of two types:
 * string  
    Package name is set to library default package and Scala object name is set to header name
 * object  
    `header` property is mandatory, `name` and `package` properties may override default values

But this format may be too complicated for out needs.

### Usage

A programmer runs bindgen with specified config file.

Bindgen checks if an imported type is located in one of the headers from config file, if so it does not generate type alias.

There also might be a strict mode in which bindgen stops if it find external type from unknown header.
This will help to make sure that bindings does not contain any extra declarations.

 [scala.scalanative.native]: https://github.com/scala-native/scala-native/tree/b9733553f2a84cbb145702829bbf3d13c15ec3b9/nativelib/src/main/scala/scala/scalanative/native