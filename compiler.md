The compiler is an easier way to write code for the vm.  It also allows you to write hex numbers/ascii in decimal.
# usage
```bash
python3 chexcomp.py <file to compile>
```


# commands
## `pr <address in memory to print from>`
This command prints one character from the given address.  
Example:
```asm
; print ascii stored at address 0x00
pr 0
```
## `jmp <address to jump to>`
Jump to address given  
Example:
```asm
; jump to offset 2 (program start)
jmp 2
```
## `str <address to store at> <value to store>`
Stores a byte at the given address  
Example:
```asm
; store an ascii value of h at address 0
str 0 104
```