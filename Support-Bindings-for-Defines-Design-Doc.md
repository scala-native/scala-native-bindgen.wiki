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

One of the problems is that value type of a `#define` is not known at preprocessor time.
We can obtain only tokens.  
Examples:
* `#define MY_NUMBER 42.24` has `numeric_constant` token.
* value also may be meaningless without the context `#define SOME_DEFINE myVariable` (`identifier` token).

Some of the defines might not be aliases for objects or constants but simply templates for a code that is meaningful only inside a C function:
* Function-like macros: `#define min(X, Y)  ((X) < (Y) ? (X) : (Y))`.
* Object-like macros: `#define p print("Hello, World!")`.

These defines sometimes might be converted to Scala functions, but it will require translating C AST tree to Scala AST tree which is not a trivial task therefore such defines will be ignored by bindgen

#### Symbol Type
* Literal values might be converted directly to Scala code (similar to enums)
    ```c
    #define MY_NUMBER 42
    ```
    ```scala
    @native.extern
    object myheader {
      val MY_NUMBER = 42
      // ...
    }
    ```
* For data pointers it is possible to use `void *`.
* For function pointers and data types real type should be used.

At preprocessor time we may only get types of tokens.
One possible solution for this problem is to save literal representation of the define and obtain a type of it after construction of AST tree.

### Supported cases
* Numbers
    ```c
    #define INT 42
    #define NEG_INT -42
    #define FLOAT 0.42
    ````
* Variables
    ```c
    extern FILE *__stdinp;
    // ...
    #define stdin   __stdinp
    ```
### Compiling
