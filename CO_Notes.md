# Computer Organization and Design

## Fundamentals 
- **Instruction Set Architechture (ISA)** is a limited set of actions that a computer could do. Examples of instructions are like `add`, `lw`, `and`.
- Many hardware follows the same architecture. The details of how they implement the instructions could be different, but as long as they do the same thing and output the same results its fine.

## Assembly to Machine Code
Each assembly language has a strict rule for how to encode each line of instructions into binaries. 

Take `add` in MIPS language for example:
```
add $t0, $s1, $s2
```
We first represent this line of assembly with 6 numbers (in decimal)

0 17 18 8 0 32

- First field (_op_): Category of operation. There are operations other than `add` that are also encoded by 0 in this field. e.g., `sub`.
- Second ~ Fourth Fields: Registers. The 2nd and 3rd fields for `$s1, $s2`, and 4th for `$t0`.
- Fifth Field: Not used for this type of operation.
- Sixth Field: Variation of operation. If `32 -> 34`, `add` becomes `sub`.

Then, we represent these numbers in binary:

```
000000 10001 10010 01000 00000 10000
```
This is the machine code. Some fields use 5 and some fields use 6 bits. 32 bits in total, characteristic of MIPS architecture. 
We could also tell from this that there are only 32 registers in computers with MIPS architecture. 

## Assembly syntaxes

### First example: `add`, `lw`, and `sw`.

Let's say there's a line in C++:

```
A[12] = h + A[8];
```

and we somehow already put `h` in `$s2` and base address of `A` in `$s3`. 

Then, this line translates to:

```
lw $t0, 32($s3) # Remember 8th entry is stored in 8*4 offset of the base address!
add $t0, $s2, $t0
sw $t0, 48($s3)
```

### Second Example: The use of `$sp` and Static vs. Dynamic Memory Allocation
- Of course, in previous example, it takes some effort to really put the address and the value of `h` into the corresponding registers. 
- When value of h is declared, it is actually stored in the memory. And for local functions, it's specifically in the stack part of the memory.
- We use a stack pointer `$sp` to refer to the base address of the stack.
- Therefore, during declaration we usually need to save the value into the corresponding slot for the variable, and then load it again when using it. 

Arrays are **NOT** pointers, unless one use dynamic allocation. Compare the following two examples:
```
void myFunction_1(){
    int A = 1;
    int array[3] = {1,2,3};
    array[2] += A;
}

void myFunction_2() {
    int A = 1;
    int* array = new int[3]{1, 2, 3}; // Pointer on stack, data on heap
    array[2] += A;
}
```

In the first example, we will allocate 16 bytes in stack, while in the dynamic allocation case we will only need 8 bytes (one word for A and another for the pointer)
```
myFunction_1:
    # 1. Allocate 16 bytes on stack ($sp to $sp+12)
    # Stack layout:
    # 12($sp): Variable A
    #  8($sp): array[2]
    #  4($sp): array[1]
    #  0($sp): array[0]
    addi $sp, $sp, -16

    # 2. Initialize A = 1
    addi $t0, $zero, 1
    sw   $t0, 12($sp)

    # 3. Initialize array[3] = {1, 2, 3} on the stack
    addi $t1, $zero, 1
    sw   $t1, 0($sp)       # array[0] = 1
    addi $t1, $zero, 2
    sw   $t1, 4($sp)       # array[1] = 2
    addi $t1, $zero, 3
    sw   $t1, 8($sp)       # array[2] = 3

    # 4. Perform array[2] += A
    lw   $t0, 12($sp)      # Load A into $t0
    lw   $t2, 8($sp)       # Load array[2] into $t2
    add  $t0, $t0, $t2     # $t0 = A + array[2]
    sw   $t0, 8($sp)       # Store result back to array[2]

    # 5. Deallocate stack space and exit
    addi $sp, $sp, 16
    jr   $ra               # Hardware return instruction, we will explain later
```

```
myFunction_2:
    # 1. Allocate 8 bytes on stack: 4($sp) = A, 0($sp) = array pointer
    addi $sp, $sp, -8

    # 2. Store A = 1
    addi $t0, $zero, 1
    sw   $t0, 4($sp)

    # 3. Request 12 bytes on heap (assuming malloc/sbrk address in $v0)
    # [System call or malloc code omitted: returns heap address in $v0]

    # 4. Save heap address pointer onto stack
    sw   $v0, 0($sp)

    # 5. Initialize heap array {1, 2, 3} using base pointer in $v0
    addi $t1, $zero, 1
    sw   $t1, 0($v0)       # heap_address + 0
    addi $t1, $zero, 2
    sw   $t1, 4($v0)       # heap_address + 4
    addi $t1, $zero, 3
    sw   $t1, 8($v0)       # heap_address + 8

    # 6. Perform array[2] += A
    lw   $t0, 4($sp)       # Load A
    lw   $t1, 0($sp)       # Load pointer (heap address) from stack
    lw   $t2, 8($t1)       # Load value at heap_address + 8
    add  $t0, $t0, $t2
    sw   $t0, 8($t1)       # Store back to heap_address + 8

    # 7. Clean up stack
    addi $sp, $sp, 8
    jr   $ra # explain later
```

### Third Example: Conditioning
Assembly only has the concept of "go to". If condition met, jump to a certain part of the assembly script, else it will just keep moving downward in the script. 

The "labels" like `Else` doesn't mean anything in specific at all. It's just label, and it could be any other English word.

For example, in C:
```
if (i == j) f = g + h; else f = g - h;
```
assuming f~j stored in `$s0` ~ `$s4`, respectively. 

The assembly code is probably going to look like:
```
bne $s3 $s4 Else # Go to Else if condition met, therefore skipping the following part
add $s0, s1, s2
j Exit # Jump to exit, skip the Else part
Else:
    sub $s0, $s1, $s2
Exit:
```

To implement conditioning like larger than or less than, MIPS use `slt` and `slti` along with beq and bne. 
For example, if we want `i < j` in the if statement instead of `i == j` in the example above, we do:

```
slt $t0, $s3, $s4 # t0 = 1 if $s3 < $s4
beq $zero $t0 Else # if $t0 = 0 go to Else, meaning don't go to else if $s3 < $s4 (i < j)
```


### Fourth Example: Loop

#### Preliminary: Shifts and Bitwise logic:
- `sll` and `slr`: Shift all the bits in the register to the left/right by a number of bits, and fill the emptied with 0. e.g., `sll $t2, $s0, 4` (the result saved in `$t2`)
- `and`, `or`, and `nor`: Bitwise logic. e.g., `and $t0, $t1, $t2` (result saved in `$t0`).

Consider
```
while (save[i] != k)
    i += 1;
```
assuming that i and k correspond to registers $s3 and $s5 and the base of the array save is in $s6. 

The assembly:
```
Loop: # Starting point for each fallback
    sll $t1, $s3, 2 # Multiply i by 4
    add $t1, $t1, $s6 # The address of save[i].
     lw $t0, 0($t1) # Load value of save[i]. The reason of adding in previous line is because we can only put constant (here 0) in the offset.

    beq $t0, $s5, Exit
    addi $s3, $s3, 1 # i+=1
    j Loop
Exit: 
```

### Fifth Example: Function calls - Leaf example (no other function calls below it) and an example of register spilling
- `jal`: Saves the address of the next instruction in $ra, and then jump to a label
- `jr` : Jump back to the address of an instruction, usually `$ra`.

Consider a program in C++:
```
int leaf_example(int g, int h, int i, int j){
    int f;
    f = (g+h) - (i+j);
    return f;
}

int main(){
    A = leaf_example(1, 2, 3, 4);
    printf("Output: %d\n", A);
    return 0;
}
```

If we put `f` in the s registers instead of temp ones, then we need to preserve the values in registers. For example:
```
leaf_example:
    add $sp, $sp, -4
    sw $s1, 0($sp)
    add $t0, $a0, $a1
    add $t1, $a2, $a3
    sub $s1, $t0, $t1
    add $v0 $s1, $zero # save f into return register
    lw $s1, 0($sp) 
    add $sp, $sp, 4
    jr $ra

jal leaf_example
add $t0, $v0, $zero # Save $v0 into a temp register
[Some calls related to $t0 that I haven't learned]
# Return 0 part is depending on system/compiler
```

We allocated 4 bytes to store the old contents in `$s1`. Technically we might need to allocate memory for `F` to but I think in this case, directly putting it in the register would do? 

### Sixth Example: Nested Procedure
Consider function that calculates factorial:
```
int fact (int n) 
{ 
if (n < 1) return (1); 
else return (n * fact(n – 1)); 
}
```
translates to: 
```
fact: 
    addi $sp, $sp, –8 # adjust stack for 2 items
    sw $ra, 4($sp) # save the return address
    sw $a0, 0($sp) # save the argument

    # If n>=1:
    slti $t0,$a0,1 # test for n < 1
    beq $t0,$zero,L1 # if n >= 1, go to L1

    # Return 1:
    addi $v0,$zero,1 # return 1
    addi $sp,$sp,8 # pop 2 items off stack
    jr $ra # return to caller

L1:
    addi $a0,$a0,–1   
    jal  fact
    lw $a0, 0($sp) # return from jal: restore argument n 
    lw $ra, 4($sp) # restore the return address 
    addi $sp, $sp, 8 # adjust stack pointer to pop 2 items

    mul $v0,$a0,$v0 # This command is psuedo
    jr $ra
```

### Seventh Example: Strings
Strings are usually encoded with ASCII, so we only need a byte instead of a word to represent a character. MIPS provides the instruction `lb` and `sb` for loading and saving a byte at once. 

However, the register is still 32-bit, so loading only fills the 8 lowest bits, while the 24 bits are populated with zeros or the 8th bit (topmost bit of the byte), depending on whether `lb` or `lbu` is used. 

The purpose of having two instructions for byte loading is because this instruction can also be used for short integers. Use `lbu` for unsigned short and `lb` for signed short. 

```
void strcpy (char x[], char y[]) 
{ 
int i; 
i = 0; 
while ((x[i] = y[i]) != ‘\0’) /* copy & test byte */ 
i += 1; 
}
```
Implementation:
```
strcpy: 
    addi $sp,$sp,–4 # adjust stack for 1 more item 
    sw $s0, 0($sp) # save $s0
    add $s0,$zero,$zero
L1:
    add $t1,$s0,$a1 # address of y[i] in $t1
    lbu $t2, 0($t1) # $t2 = y[i]
    add $t3,$s0,$a0 # address of x[i] in $t3 
    sb $t2, 0($t3) # x[i] = y[i]
    beq $t2,$zero,L2
    addi $s0, $s0,1 # i = i + 1
    j L1  

L2:
    lw $s0, 0($sp) 
    addi $sp,$sp,4 # pop 1 word off stack 
    jr $ra 
```
