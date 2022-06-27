Q1: Assume your assembly language includes ONLY the following instructions: 

'inc REG': increments a given register by one. 
'dec REG': decrement a given register by one. 
'jnz LABEL': jumps to a given LABEL if the previous instruction's result was not zero. 
'HALT': stops running. 

Task: A and B registers hold non-negative values. The program should calculate the value of |A-B| and locate the result in C.
 In addition, the language holds registers C,D,...,Z, which you can assume are initialized at program start to zero.

```
answer:  
// save the A B first

SaveA:
  int D
  int E
  dec A
  jnz SaveA
Save_B:
  inc F
  int G
  dec B
  jnz Save_B

D: // set A
  inc C
  dec D
  jnz D
DECB:
  dec C
  jnz T2

B:
  inc C
  dec G
  jnz G
DECA:
  dec D
  jnz DECA
  halt   
T2:
  dec G
  jnz DECB
 ```

Q2 :The performance of a program is slower than the same program before the backend of the compiler has changed. What direction would you look into this issue and solve it?
