# Example
To better understand the D-RAL concept, let's go through an example.
We will use a snippet from the SVD file for the STM32F411 microcontroller from STMicroelectronics.

This snippet describes Control Register 1 (CR1) of the TIM2 peripheral. We will use this register in all examples in this documentation.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gembcior/d-ral/main/doc/stm32f411_tim2_control_register_dark.svg">
    <img alt="STM32F411 Tim2 Control Register" src="https://raw.githubusercontent.com/gembcior/d-ral/main/doc/stm32f411_tim2_control_register.svg">
  </picture>
</p>

`stm32f411.svd`
```
<?xml version="1.0" encoding="utf-8" standalone="no"?>
<device schemaVersion="1.1" xmlns:xs="http://www.w3.org/2001/XMLSchema-instance" xs:noNamespaceSchemaLocation="CMSIS-SVD_Schema_1_1.xsd">
  <name>STM32F411</name>
  <version>1.5</version>
  <description>STM32F411</description>
  <!--Bus Interface Properties-->
  <!--Cortex-M4 is byte addressable-->
  <addressUnitBits>8</addressUnitBits>
  <!--the maximum data bit width accessible within a single transfer-->
  <width>32</width>
  <!--Register Default Properties-->
  <size>0x20</size>
  <resetValue>0x0</resetValue>
  <resetMask>0xFFFFFFFF</resetMask>
  <peripherals>
    <peripheral>
      <name>TIM2</name>
      <description>General purpose timers</description>
      <groupName>TIM</groupName>
      <baseAddress>0x40000000</baseAddress>
      <addressBlock>
        <offset>0x0</offset>
        <size>0x400</size>
        <usage>registers</usage>
      </addressBlock>
      <interrupt>
        <name>TIM2</name>
        <description>TIM2 global interrupt</description>
        <value>28</value>
      </interrupt>
      <registers>
        <register>
          <name>CR1</name>
          <displayName>CR1</displayName>
          <description>control register 1</description>
          <addressOffset>0x0</addressOffset>
          <size>0x20</size>
          <access>read-write</access>
          <resetValue>0x0000</resetValue>
          <fields>
            <field>
              <name>CKD</name>
              <description>Clock division</description>
              <bitOffset>8</bitOffset>
              <bitWidth>2</bitWidth>
            </field>
            <field>
              <name>ARPE</name>
              <description>Auto-reload preload enable</description>
              <bitOffset>7</bitOffset>
              <bitWidth>1</bitWidth>
            </field>
            <field>
              <name>CMS</name>
              <description>Center-aligned mode
              selection</description>
              <bitOffset>5</bitOffset>
              <bitWidth>2</bitWidth>
            </field>
            <field>
              <name>DIR</name>
              <description>Direction</description>
              <bitOffset>4</bitOffset>
              <bitWidth>1</bitWidth>
            </field>
            <field>
              <name>OPM</name>
              <description>One-pulse mode</description>
              <bitOffset>3</bitOffset>
              <bitWidth>1</bitWidth>
            </field>
            <field>
              <name>URS</name>
              <description>Update request source</description>
              <bitOffset>2</bitOffset>
              <bitWidth>1</bitWidth>
            </field>
            <field>
              <name>UDIS</name>
              <description>Update disable</description>
              <bitOffset>1</bitOffset>
              <bitWidth>1</bitWidth>
            </field>
            <field>
              <name>CEN</name>
              <description>Counter enable</description>
              <bitOffset>0</bitOffset>
              <bitWidth>1</bitWidth>
            </field>
          </fields>
        </register>
      </registers>
    </peripheral>
  </peripherals>
</device>
```
If we run D-RAL with this SVD file
```
dral stm32f411.svd .
```
We get the following directory structure
```
📂 ./dralOutput
┗━━ 📂 cpp
    ┣━━ 📂 stm32f411
    ┃   ┗━━ 📄 tim2.h (2.3 kB)
    ┗━━ 📄 register_model.h (5.7 kB)
```
The `register_model.h` file is a common file for all devices with the same content. More on this later.

`tim2.h`
```C++
/*
 * D-RAL - Device Register Access Layer
 * https://github.com/gembcior/d-ral
 *
 * MIT License
 *
 * Copyright (c) 2023 Gembcior
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to deal
 * in the Software without restriction, including without limitation the rights
 * to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
 * copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in all
 * copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 * OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
 * SOFTWARE.
 *
 * This is an auto generated file. Do not modify!
 */

#ifndef DRAL_STM32F411_TIM2_H
#define DRAL_STM32F411_TIM2_H

#include "dral/register_model.h"

namespace dral::stm32f411 {

class tim2
{
public:
  static constexpr uint32_t BaseAddress = 0x40000000;

private:
  template<uint32_t address>
  class Cr1Reg : public RegisterModel<address>
  {
  public:
    using ckd = FieldModel<address, 8, 2>;
    using arpe = FieldModel<address, 7, 1>;
    using cms = FieldModel<address, 5, 2>;
    using dir = FieldModel<address, 4, 1>;
    using opm = FieldModel<address, 3, 1>;
    using urs = FieldModel<address, 2, 1>;
    using udis = FieldModel<address, 1, 1>;
    using cen = FieldModel<address, 0, 1>;

  public:
    union reg
    {
      uint32_t value;
      BitFieldModel<8, 2> ckd;
      BitFieldModel<7, 1> arpe;
      BitFieldModel<5, 2> cms;
      BitFieldModel<4, 1> dir;
      BitFieldModel<3, 1> opm;
      BitFieldModel<2, 1> urs;
      BitFieldModel<1, 1> udis;
      BitFieldModel<0, 1> cen;
    };
  };

public:
  using cr1 = Cr1Reg<BaseAddress + 0x0000>;

};

}

#endif /* DRAL_STM32F411_TIM2_H */
```

# Register Model
It is a common file that defines the common part of the generated code.
It consists of the definition for the:
- **Register** - template class that implements static read and write functions to access registers directly,
- **Field** - template class that implements static read and write functions with proper bit manipulation to access a specific field in the register,
- **BitField** - template class that models a bit field.

Currently only `32-bit` `little-endian` architecture is supported.

For reference, all common register model files are stored in the `model` directory in the D-RAL repository.

# Use Cases
## MCU
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gembcior/d-ral/main/doc/mcu_use_case_dark.svg">
    <img alt="MCU Use Case Diagram" src="https://raw.githubusercontent.com/gembcior/d-ral/main/doc/mcu_use_case.svg">
  </picture>
</p>

The basic use case for the D-RAL is when we want to access internal peripheral registers.
The diagram above shows this situation when we have a microcontroller and we want to access the TIM2 peripheral.
There may be a scenario where we want to:

- Access one of the register directly:
```C++
dral::stm32f411::tim2::cr1::write(0xA1B2);
uint32_t cr1 = dral::stm32f411::tim2::cr1::read();
```
- Access one of the specific field:
```C++
dral::stm32f411::tim2::cr1::dir::write(1);
uint32_t dir = dral::stm32f411::tim2::cr1::dir::read();
```
- Write multiple fields at once
```C++
dral::stm32f411::tim2::cr1::reg cr1 = { };
cr1.dir = 1;
cr1.cen = 1;
cr1.ckd = 2;
dral::stm32f411::tim2::cr1::write(cr1);
```
- Read and store value on the stack
```C++
dral::stm32f411::tim2::cr1::reg cr1 = { dral::stm32f411::tim2::cr1::read() };
if (cr1.dir == 1) {
  // Do something
}
```
- Do read-modify-write:
```C++
dral::stm32f411::tim2::cr1::reg cr1 = { dral::stm32f411::tim2::cr1::read() };
cr1.dir = 1;
dral::stm32f411::tim2::cr1::write(cr1);
```

## Serial
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gembcior/d-ral/main/doc/serial_use_case_dark.svg">
    <img alt="Serial Use Case Diagram" src="https://raw.githubusercontent.com/gembcior/d-ral/main/doc/serial_use_case.svg">
  </picture>
</p>

Another use case is when we want to access external chip peripherals through serial interface.
Serial interface can be e.g. SPI, I2C, UART.
The diagram above shows this situation when we have an external chip connected to a microcontroller and we want to access the TIM2 peripheral.
In this case you have to provide read and write functions for your serial interface.
The D-RAL is only used to easily manipulate and store register values.

To generate D-RAL files for this use case, you need to pass an additional option when invoking D-RAL.
```
dral -t serial stm32f411.svd .
```

In this case it is possible to:

- Write multiple fields at once
```C++
dral::stm32f411::tim2::cr1::reg cr1 = { };
cr1.dir = 1;
cr1.cen = 1;
cr1.ckd = 2;
serialInterface.write(cr1);
```
- Read and store value on the stack
```C++
dral::stm32f411::tim2::cr1::reg cr1;
cr1 = serialInterface.read();
if (cr1.dir == 1) {
  // Do something
}
```
- Do read-modify-write:
```C++
dral::stm32f411::tim2::cr1::reg cr1;
cr1 = serialInterface.read();
cr1.dir = 1;
serialInterface.write(cr1);
```

# Run-Time Overhead
To see if D-RAL is not generatin additional run-time overhead we can check the assembler code generated by the compiler.
Let's start with the case where we are utilize raw pointers:

`pointer.cpp`
```C++
#include <cstdint>

int main()
{
  constexpr uint32_t Tim2Cr1Address = 0x4000'0000;
  constexpr uint32_t Tim2Cr1DirPos = 4;
  constexpr uint32_t Tim2Cr1DirMask = 0x1;

  volatile uint32_t* Tim2Cr1Reg = reinterpret_cast<volatile uint32_t*>(Tim2Cr1Address);
  *Tim2Cr1Reg = (*Tim2Cr1Reg & ~(Tim2Cr1DirMask << Tim2Cr1DirPos)) | ((1 & Tim2Cr1DirMask) << Tim2Cr1DirPos);

  return 0;
}
```

Let's compile the example and generate a listing with assembler code:
```
arm-none-eabi-g++ -mcpu=cortex-m4 --specs=nosys.specs -nostdlib -O2 -o pointer.out pointer.cpp
arm-none-eabi-objdump -dC pointer.out
```

Output from the objdump:
```asm
00008000 <main>:
    8000:	f04f 4280 	mov.w	r2, #1073741824	; 0x40000000
    8004:	2000      	movs	r0, #0
    8006:	6813      	ldr	r3, [r2, #0]
    8008:	f043 0310 	orr.w	r3, r3, #16
    800c:	6013      	str	r3, [r2, #0]
    800e:	4770      	bx	lr
```

Let's repeat the same procedure for the D-RAL:

`dral.cpp`
```C++
#include <cstdint>
#include "dralOutput/cpp/stm32f411/tim2.h"

int main()
{
  dral::stm32f411::tim2::cr1::dir::write(1);

  return 0;
}
```

```
arm-none-eabi-g++ -mcpu=cortex-m4 --specs=nosys.specs -nostdlib -O2 -o dral.out dral.cpp
arm-none-eabi-objdump -dC dral.out
```

Output from the objdump:
```asm
00008000 <main>:
    8000:	f04f 4280 	mov.w	r2, #1073741824	; 0x40000000
    8004:	2000      	movs	r0, #0
    8006:	6813      	ldr	r3, [r2, #0]
    8008:	f043 0310 	orr.w	r3, r3, #16
    800c:	6013      	str	r3, [r2, #0]
    800e:	4770      	bx	lr
```

As you can see, the assembler code is identical.

> Toolchain used to compile examples: ARM Toolchain for AArch32 bare-metal target release 12.2.Rel1
