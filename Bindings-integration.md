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

### Config file format
I suppose we may assume that include directives with angle brackets are unique.  
Situation when bindings object reuses types from two different header files with the same name is not possible because compiler cannot distinguish between identical includes and therefor such header will be invalid.

So config file should contain header names in the same form as if they are used in include directive `#include <...>`.

The question is whether we can check if a parsed `LiteralSupport.h` header is `clang/Lex/LiteralSupport.h` or it belongs to other library. Note that directive that included this header may have relative path `#include "../LiteralSupport.h"`. 

Config file should contain list of libraries for which bindings already exist.  
Each library should contain fully qualified name of Scala object that contains bindings and list of header files that belong to this library.
```json
{

}
```
 [scala.scalanative.native]: https://github.com/scala-native/scala-native/tree/b9733553f2a84cbb145702829bbf3d13c15ec3b9/nativelib/src/main/scala/scala/scalanative/native