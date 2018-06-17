Related issue [#4](https://github.com/kornilova-l/scala-native-bindgen/issues/4)
## Rationale
Certain symbols in the standard C library is exposed under the expected names using a `#define` rather than an `extern` global variable.  
Examples:
* `stdin` from `stdio.h`
    
    ```c
    extern FILE *__stdinp;
    // ...
    #define stdin   __stdinp
    ```
* `DBL_MAX` from `float.h`
    
    ```c
    #define DBL_MAX __DBL_MAX__
    ````
    Actual value of `__DBL_MAX__` can be obtained by `$ gcc -dM -E - < /dev/null`

Programmers need to use some of `#defines` from a library.

## Specification
Scala Native does not support bindings for `defines`.  
To get value of a `#define` corresponding C function should be generated
Library file `myheader.h`:
```c
#define MY_NUMBER 42
```
Generated file `myheaderBindings.c`:
```c
#include <myheader.h>

int scalanative_MY_NUMBER() { return MY_NUMBER; }
```
which is then bound using
```scala
@native.extern
object myheader {
  @name("scalanative_MY_NUMBER")
  def MY_NUMBER: native.CInt = extern
  // ...
}
```

We also may obtain the original value of a `define` and generate direct binding for it but it is not always possible because some values are platform specific.
### Generating the code

One of the problems is that a type of a `#define` is not known at preprocessor time.
We can obtain only tokens.  
Examples:
* `#define MY_NUMBER 42.24` has `numeric_constant` token.
* `#define lang_init() c_init()` has `identifier l_paren r_paren` tokens.
* value also may be meaningless without the context `#define SOME_DEFINE HELLO` (`identifier` token).

#### Symbol Type
* For data pointers it is possible to use `void *`.
* For function pointers and data types real type should be used.

At preprocessor time we may only get types of tokens.
One possible solution for this problem is to save literal representation of the define and obtain a type of it after construction of AST tree.

### Compiling
