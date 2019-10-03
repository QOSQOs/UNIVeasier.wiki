The intention of this page is to provide some tips and suggestions to get all the necessary technical knowledge. Feel free to include anything that you consider could help future new colleagues.
## GoLang Tips
The tips written here are taken from the official documentation of GoLang. Click on [reference](https://tour.golang.org) to more details.

### Package and Import
* Every Go program is made up of packages.
* Programs start running in package main.
* By convention, the package name is the same as the last element of the import path.
```
package main

import (
	"fmt"
	"math/rand"
)
```
* Write multiple import statements _is not a good style._
```
import "fmt"
import "math"
```

### Function
* A function can take zero or more arguments and the type come after the name.
* When two or more consecutive named function parameters share a type, you can omit the type from all but the last.
* A function can return any number of results and they are treated as variables defined at the top of the function.

```
func sumAndDiff(x, y int) (sum, diff int) {
        sum = x + y
        diff = x - y
	return sum, diff
}
```
* _Naked_ return is not recomendable. They can harm readability in longer functions.

### Variables and Types
#### Variable Declaration
* The `var` statement declares a list of variables.
* If the type is omitted, the variable will take the type of the initializer.
* Inside a function, the `:=` short assignment statement can be used in place of a `var` declaration with implicit type.
* Variable declarations may be "factored" into blocks, as with import statements.
* Variables declared without an explicit initial value are given their _zero_ value.

```
var c, python, java bool                   // vars of type bool
var i, j int = 1, 2                        // vars of type int initialized 
var c, python, java = true, false, "no!"   // vars without a defined type initialized
var (
	ToBe   bool       = false
	MaxInt uint64     = 1<<64 - 1
	z      complex128 = cmplx.Sqrt(-5 + 12i)
)                                          // vars declaration like import statements
```
#### Type Conversion
* The expression `T(v)` converts the value `v` to the type `T`.
* Unlike in C, in Go assignment between items of different type requires an explicit conversion.
```
i := 42           // int
f := 3.142        // float64
g := 0.867 + 0.5i // complex128
```
#### Constants
* Constants are declared like variables, but with the `const` keyword.
* Constants cannot be declared using the `:=` syntax.
```
const Pi = 3.14
const World = "世界"
```