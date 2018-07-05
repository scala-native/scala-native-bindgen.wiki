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
    But it is not a rule and name may be any.