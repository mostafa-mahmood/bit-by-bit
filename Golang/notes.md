# Golang

![Go Logo](./assets/Logo_Transparent.png)

**This contains all the important notes about everything I learn of the Go programming language *(in my own words)***.

## Introduction
Go is a **compiled**, **statically typed** and **garbage collected** programming language.  
- **compiled**: produces an executable that can be run on any machine without the need of the Go compiler
- **statically typed**: all variables/parameters/returns/...etc have a type which helps you find bugs at compile time
- **garbage collected**: so you don't have to manually manage memory yourself

**The Go Runtime**  
It's basically an additional extra code that is compined with the program you wrote.  
It contains the garbage collector, manages the go routines (concurrency), I/O operations ...etc.  

---

Generally speaking a program written in compiled languages is faster than the same one written in an interpreted language,  
so you would find that Go surpaces other interpreted languages like JavaScript or Python in most benchmarks. 

However Go programs don't run as fast as other languages like C or Rust. 

Also you might think because Go has a garbage collector it would have a big memory footprint which is not true,
compared to Java for example (which boots up an entire virtual machine to execute it's bytecode) the Go runtime is much smaller
and has a small memory footprint.

![memory usage comparison](./assets/idle_memory_usage.png)

## Initiation
Create a file with the extension *.go*  
The **entry point** of any Go program is:

```go
package main

func main() {

}
```

``package main``: tells the Go compiler that this is a standalone program and not a library for other programs to import.  
``func main()``: the entry point for the whole program (has no parameters and returns void).  

Compile that ``main.go`` file to a binary executable by typing ``go build main.go`` which will produce an executable called main
which you can run using ``./main``.  

## Declaration & Data Types
You can declare a variable using the keyword ``var``

```go
    // var variableName dataType
    var x int
    x = 42
```
***If you don't assign a value to it, a default value is assigned (numbers -> 0, booleans -> false, strings -> "", etc...)***

a better way for declaring variables is using the **warlus** operator ``:=``

```go
    x := 20
```
Go can infer the datatype of the variable from the value being assigned to it.

You can also do a **same line declaration**:
```go
mileage, company := 80276, "Toyota"
// this is the same as doing this:
mileage := 80276
company := "Toyota"
```

---

And speaking of datatypes, here are the primitive datatypes in Go:
- ``bool`` (true | false)
- ``int`` (signed integer: can store both positive and negative values)
- ``uint`` (unsigned integer: can only store positive values)
- ``float`` (floating point number)
- ``complex`` (a number that has a real and imaginary part)
- ``uintptr`` (a datatype that is large enough to hold any memory address | it also allow arithmetic operations on it)
- ``byte`` (8 bits)
- ``string`` (series of characters)

Go allows you to define the size of your int/uint/float/complex by typing n after it 
where n is the number of bits  
(the default int is 32 or 64 bits based on your CPU architecture)
- ``int``: ``int8``, ``int16``, ``int32``, ``int64``
- ``uint``: ``uint8``, ``uint16``, ``uint32``, ``uint64``
- ``float``: ``float32``, ``float64``
- ``complex``: ``complex64``, ``complex128``

**You should generally use the default types when coding except if you have a solid reason to do otherwise for memory optimization.**

To **typecast** you can simply write:
```go
    // dataType(variable)
    var PI float64
    PI = 3.14
    PI_AS_INT := int64(PI) //this converts the float -> int so PI_AS_INT == 3
```

---

To define a constant:
```go
    const PI = 3.14159
```
**Constants can only be primitive datatypes (int,float,bool,string...etc) but not a non-primitive datatype like (slices, maps or structs).**

Constants values needs to be known at compile time (you can't declare a constant without assigning a value to it).  

It can also be computed as long as the computation happens at compile time:
```go
    const firstName = "mo"
    const lastName = "kh"
    const fullName = firstName + " " + lastName
```
But if it's computed at runtime it will error out:
```go
    // the current time can only be known when the program is running
    const currentTime = time.Now()
```
## Printing & Formatting
First import the ``fmt`` package:
```go
package main
import "fmt" // imports formatting package

func main() {
    fmt.Print("Hello, World!") //prints the string to standard out
    fmt.Println("Hello, World!") //prints the argument + a new line (\n)
}
```