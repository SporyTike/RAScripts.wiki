# Intro
The Nintendo Wii runs with 32-bit PowerPC assembly and this guide explains how to interpret instructions as they appear in a Nintendo Wii debugger, such as the one included in the Dolphin emulator. Note that the explanations do not describe each instruction in full technical detail, nor is it meant to be a perfectly accurate representation of everything happening internally. Instead, the goal is to provide simple, approachable explanations of what each instruction does so developers can better understand how to read them.

The debugger in the Dolphin emulator can be accessed by using the following path: `Options > Configuration > Interface > Enable Debugging UI`

## addis (Add Immediate Shifted)
<ins>**Instruction:**</ins>
```
addis RT, RA, SI
```
The instruction loads the value in SI and multiplies it with 0x10000. The results is then added to the value in RA with the sum being stored in RT.

<ins>**Example:**</ins>
> r3 = 0x81532C40
```
addis r4, r3, 2
```
The value of 2 (`SI`) is multiplied with 0x10000, resulting in a value of 0x20000. This result then gets added to 0x81532C40 (`r3`) resulting in a value of 0x81552C40, which gets stored into `r4`.

<ins>**Info:**</ins>

This instruction seems to be often followed with another instruction which uses `RT` to access an address using a small or negative offset. This is done to avoid large offsets for pointers. If such a pointer is accessed, it is recommended to just calculate the full offset together right away by doing `SI * 0x10000 + offset` and using the result as offset for the pointer.

## lwz (Load Word and Zero)
<ins>**Instruction:**</ins>
```
lwz RT, D (RA)
```
The instruction loads the value found at the address target calculated with `RA` + `D` and stores it into `RT`. The instruction can be interpreted similar to an AddAddress call where `RA` is the value of a pointer address and `D` being the offset.

<ins>**Example:**</ins>
> r24 = 0x8155ef68
```
lwz r0, 0x0040 (r24)
```
An address target is calculated by adding 0x8155ef68 (`r24`) and an offset of 0x0040 (`D`), resulting into 0x8155efa8. Then the value at 32-bit 0x8155efa8 is stored into `r0`.

## stb (Store Byte)
<ins>**Instruction:**</ins>
```
stb RS, D (RA)
```
The instruction writes the value stored in `RS` to the 8-bit of the address target calculated with `RA` + `D`. The instruction can be interpreted similar to an AddAddress call where `RA` is the value of a pointer address and `D` being the offset.

<ins>**Example:**</ins>
> r3 = 0x81543340
```
stb r4, 0x14 (r3)
```
The instruction create a memory reference by adding 0x81543340 (`r3`) and an offset of 0x14 (`D`), resulting into 0x81543354. Then the value stored in `r4` is written into the 8-bit of 0x81543354.

## stw (Store Word)
<ins>**Instruction:**</ins>
```
stw RS, D (RA)
```
The instruction writes the value stored in `RS` to the 16-bit of the address target calculated with `RA` + `D`. The instruction can be interpreted similar to an AddAddress call where `RA` is the value of a pointer address and `D` being the offset.

<ins>**Example:**</ins>
> r3 = 0x81543340
```
stw r4, 0x14 (r3)
```
The instruction creates a memory reference by adding 0x81543340 (`r3`) and an offset of 0x14 (`D`), resulting into 0x81543354. Then the value stored in `r4` is written into the 16-bit of 0x81543354.