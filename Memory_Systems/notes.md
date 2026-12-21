# Memory Systems

**This contains all the important notes about everything I learn of Memory Systems and related topics (in my own words)**

*Before we go into memory you should know number systems (decimal --> binary --> hexadecimal)*

## Number Systems
### Decimal
If you passed kindergarten you are familiar with the **decimal number system**
`0, 1, 2, 3, 4, 5, 6, 7, 8, 9` which is base10 (uses 10 unique digits)
and because its base10, each place value increases by a power of 10, so first is the ones place **(10<sup>0</sup>)**
then the tens place **(10<sup>1</sup>)** then the hundreds place **(10<sup>2</sup>)** etc...

### Binary
We take the same exact concept with the **binary number system** which consists of only two unique digits `0, 1`  
*(the only thing that computers understand)* so its base2 and in the same way each place value increases
by a power of 2, so first place value is **(2<sup>0</sup>)** then **(2<sup>1</sup>)**, **(2<sup>2</sup>)** etc...

and converting between the two systems is simple, you just multiply each binary digit to its place value: 

![from_binary_to_decimal](./assets/from_binary_to_decimal.png)  

### Hexadecimal
There is also the **hexadecimal number system** which is base16 `0, 1, 2, 3, 4, 5, 6, 7, 8, 9, a, b, c, d, e, f`  
where `a = 10, b = 11, c = 12, d = 13, e = 14, f = 15` in decimal.  

Each digit in hexadecimal takes 4 bits *(AKA nibble)* so a byte is always two hex digits, which makes it easy
to read and convert a hexadecimal to a binary faster (the main reason for creating this number system is to make
it easier to deal with binary, instead of reading 0s and 1s).

One of the most important uses for hexadecimal is addresses in memory (I will address this later)  
and also hex colors for representing **RGB** where each two hexadecimals represent one of these primary colors  
for example white is **#FFFFFF** (the hash tells you that this color is in hexcode) and to convert this to decimal:

![from_hexa_to_decimal](./assets/from_hexa_to_decimal.png)  

### Binary arithmetic
*Honestly my favorite method of doing any arithmetic operations on binaries is converting them first to decimal and then doing all the operations you need and then reconverting them back to binary :D*

But for learning sake i'll touch on addition and subtraction which are pretty simple.  
**Addition**: `0 + 0 = 0` , `1 + 0 = 1` , `0 + 1 = 1` , `1 + 1 = 0 and carry one` , `1 + 1 + 1 = 1 and carry one`  
**Subtraction**: `0 - 0 = 0` , `1 - 0 = 1` , `0 - 1 you would need to borrow` , `1 - 1 = 0`

![binary_addition_example](./assets/binary_addition_example.png)  

### Representing Negative In Binary

#### Sign-magnitude
The first solution to this problem was to simply treat the **most significant bit** *(MSB)* as a sign (if zero then its positive, if 1 then its
negative).  
But the issue with this approach that arithmetic operations will produce garbage results:

![sign_magnitude](./assets/sign_magnitude.png)  
***In this example 5 + (-5) resulted in +2 instead of 0, thats because the adder treats the sign bit as an ordinary value so the -5 is treated like 13 instead.***
This way also introduces two zeros (0000) and (1000).

#### One's Complement
Second was ones complement which is basically flipping each binary digit in a binary number to get its negative value
so 0101<sub>2</sub> (5 <sub>10</sub>) will be 1010<sub>2</sub> (-5 <sub>10</sub>).
which kinda fixed the issue we faced with sign-magnitude:
![ones_complement](./assets/ones_complement.png)   
Btw this 1111 is interpreted as -0 in ones complement (I know its some mad work LOL) so 5 + (-5) = -0.

| **One's complement binary** | **Decimal** |
| :--- | :--- |
| `0111` | **+7** |
| `0110` | **+6** |
| `0101` | **+5** |
| `0100` | **+4** |
| `0011` | **+3** |
| `0010` | **+2** |
| `0001` | **+1** |
| `0000` | **+0** |
| `1111` | **−0** |
| `1110` | **−1** |
| `1101` | **−2** |
| `1100` | **−3** |
| `1011` | **−4** |
| `1010` | **−5** |
| `1001` | **−6** |
| `1000` | **−7** |


But it still fails with other operations like 5 + (-2) which will result in 2:
![ones_complement_fail](./assets/ones_complement_fail.png)  
***notice if you +1 you will get your result (the rule is end-around carry: if the addition produces a carry out of the top bit, add that carry back into the lowest bit.)***

#### Two's complement
Two's complement is the way all modern systems use to represent negative numbers in binary.  
In order to get the twos complement of any binary number you first do the one's complement and then add one to it:
![twos_complement](./assets/twos_complement.png)  

So the table would be:

| **Two's complement binary** | **Decimal** |
| :--- | :--- |
| `0111` | **+7** |
| `0110` | **+6** |
| `0101` | **+5** |
| `0100` | **+4** |
| `0011` | **+3** |
| `0010` | **+2** |
| `0001` | **+1** |
| `0000` | **0** |
| `1111` | **-1** |
| `1110` | **-2** |
| `1101` | **-3** |
| `1100` | **-4** |
| `1011` | **-5** |
| `1010` | **-6** |
| `1001` | **-7** |
| `1000` | **-8** |

> an important note is that in twos complement the MSB (most significant bit) is not just a sign bit but it has a value of **-2<sup>n-1</sup>**

For example:
![twos_complement_value](./assets/twos_complement_value.png)  
**So when interpreting any twos complement you give the MSB its value but in negative and add it to the rest of the digits values.**

Example for how twos complement fixes the previous issues:
![twos_complement_success](./assets/twos_complements_success.png)  

#### Signed & Unsigned Integers
as we said all modern systems use the twos complement to represent negative values, so what happens when you define an integer as signed or unsigned:

`var x uint8` for example defines an unsigned integer of size 8, and unsigned means that its most significant bit is treated normally, not as a sign bit nor does it have a negative weight like in twos complement:
![unsigned_integer](./assets/unsigned_integer.png)  
so an unsigned 8-bit integer can represent from 0 to 255 but it cannot represent a negative value.

On the other hand `var y int8` defines a signed integer of size 8, and signed means that its most significant bit is a sign bit, or to be more accurate has a negative weight as we explained before so the same 8 bits will have a completely different value:
![signed_integer](./assets/signed_integer.png)  
And to get the biggest value of this 8 bits you would do `01111111` which is equal to 127 and the smallest value would be `10000000` which is -128, so both signed and unsigned can hold 256 different values, the difference is that signed splits them into positive and negative.

And now you might be wondering, ***"How does the computer know if these 8 bits (11111111 for example) are signed or unsigned"*** and the answer is it doesn't :D (kinda), the 8 bits themselves don't carry any info about whether if they are signed or not,
and for operations like addition, subtraction, multiplication(low n bits only) it would lead to the same result anyway so it doesn't matter, but for operations like comparison or division it needs to know whether its signed or not but it doesn't get that info from the 8 bits itself but from the instructions being sent from the program (AKA your language compiler or program tells it), the same goes for printing these values to the user, the program knows how you defined it and interpret it accordingly.  

Here is an example in Go:
```go
package main

import "fmt"

func main() {
    var u uint8 = 255
    s := int8(u) // same bits, reinterpreted

    fmt.Println(u, s)             // 255 -1
    fmt.Printf("%08b %08b\n", u, uint8(s)) // 11111111 11111111

    var a uint8 = 255
    var b uint8 = 1
    var c int8 = -1
    var d int8 = 1
    fmt.Println(a > b) // true  (unsigned compare)
    fmt.Println(c > d) // false (signed compare)
    //fmt.Println(a > c) // will error out as Go requires comparison between identical types
}
```

### Endianness
**Endianness is about the order in which a multi-byte value gets stored in memory.**  
*The name comes from a silly story about a place where people fight over silly things, one of which is how to crack an egg, if you crack it from the little end then you are little endian and if you crack it from the bigger end then you are big endian :D*  

In the context of computer systems if a multi-byte value is ordered from its **least significant byte** first -> to its **most significant byte** then that **little endian** ordering,  
if its ordered from its **most significant byte** first -> to its **least significant byte** then its **big endian** ordering.

Example:  
![endianness_big_small](./assets/endianness_little_big.png)

This only applies to multi-byte values btw, so something like a string "john" for example, each character of that string is considered a value and is stored in consecutive addresses normally `"j" -> "o" -> "h" -> "n"`.

Nearly all modern CPUs are little endian: x86, x86-64, and ARM in its default configuration (RISC-V too).  
Big endian survives mainly in network protocols (so it's called "network byte order") and some older architectures (SPARC, classic PowerPC, s390x).