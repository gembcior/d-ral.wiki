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
dral stm32f411.svd
```
We get the following directory structure
```
📂 ./dralOutput
┗━━ 📂 cpp
    ┗━━ 📂 stm32f411
        ┗━━ 📄 tim2.h
```

`tim2.h`
```C++
#ifndef DRAL_STM32F411_TIM2_H
#define DRAL_STM32F411_TIM2_H

#include "dral/access_type.h"
#include "dral/field_model.h"
#include "dral/group_address_policy.h"
#include "dral/layer_offset_policy.h"
#include "dral/mask_policy.h"
#include "dral/register_model.h"
#include "dral/register_value.h"

#include <array>
#include <cstdint>
#include <tuple>

namespace dral::stm32f411 {

class Tim2Group final
{
private:
  static constexpr uintptr_t BaseAddress{ 0x4000'0000 };

  template<std::uintptr_t Address>
  using AddressPolicy = GroupAddressPolicy<BaseAddress + Address>;

public:
private:
  enum class Cr1Fields
  {
    ckd,
    arpe,
    cms,
    dir,
    opm,
    urs,
    udis,
    cen
  };

  using Cr1AllMasks = std::tuple<MaskPolicy<uint32_t, 8, 2>,
                                 MaskPolicy<uint32_t, 7, 1>,
                                 MaskPolicy<uint32_t, 5, 2>,
                                 MaskPolicy<uint32_t, 4, 1>,
                                 MaskPolicy<uint32_t, 3, 1>,
                                 MaskPolicy<uint32_t, 2, 1>,
                                 MaskPolicy<uint32_t, 1, 1>,
                                 MaskPolicy<uint32_t, 0, 1>>;

public:
  /**
   * REGISTER CR1
   */
  class Cr1Type : public RegisterValue<uint32_t, Cr1Fields, Cr1AllMasks>
  {
  public:
    using RegisterValue<uint32_t, Cr1Fields, Cr1AllMasks>::RegisterValue;
    using enum Cr1Fields;
  };

  class Cr1Register final : public RegisterModel<Cr1Type, AddressPolicy<0x0000'0000>, AccessType::ReadWrite>
  {
  public:
    using reg = RegisterModel<Cr1Type, AddressPolicy<0x0000'0000>, AccessType::ReadWrite>;
    using ckdField = FieldModel<reg, 8, 2>;
    using arpeField = FieldModel<reg, 7, 1>;
    using cmsField = FieldModel<reg, 5, 2>;
    using dirField = FieldModel<reg, 4, 1>;
    using opmField = FieldModel<reg, 3, 1>;
    using ursField = FieldModel<reg, 2, 1>;
    using udisField = FieldModel<reg, 1, 1>;
    using cenField = FieldModel<reg, 0, 1>;

    using AllFields = std::tuple<ckdField, arpeField, cmsField, dirField, opmField, ursField, udisField, cenField>;
  };
};

}

#endif /* DRAL_STM32F411_TIM2_H */
```

# Register Model
To use the D-RAL generated files, you need to include the Register Model to your project.
It is a set of common files that define the common part of the generated code.
It is developed on the separate repository [d-ral-model-cpp](https://github.com/gembcior/d-ral-model-cpp).

# Use Cases
## Direct Access
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gembcior/d-ral/main/doc/mcu_use_case_dark.svg">
    <img alt="Direct Access Use Case Diagram" src="https://raw.githubusercontent.com/gembcior/d-ral/main/doc/mcu_use_case.svg">
  </picture>
</p>

The basic use case for the D-RAL is when we want to access internal peripheral registers.
The diagram above shows this situation when we have a microcontroller and we want to access the TIM2 peripheral.
There may be a scenario where we want to:

- Access one of the register directly:
```C++
using namespace dral::stm32f411;

Tim2Group::Cr1Register::write(0xA1B2);
auto cr1 = Tim2Group::Cr1Register::read();
```
- Access one of the specific field:
```C++
using namespace dral::stm32f411;

Tim2Group::Cr1Register::dirField::write(1);
uint32_t dir = Tim2Group::Cr1Register::dirField::read();
```
- Write multiple fields at once
```C++
using namespace dral::stm32f411;

auto cr1 = Tim2Group::Cr1Register::ValueType{};
cr1.set<cr1.dir> = 1;
cr1.set<cr1.cen> = 1;
cr1.set<cr1.ckd> = 2;
Tim2Group::Cr1Register::write(cr1);
```
- Read and use value from the stack
```C++
using namespace dral::stm32f411;

auto cr1 = Tim2Group::Cr1Register::read()
if (cr1.get<cr1.dir> == 1) {
  // Do something
}
```
- Do read-modify-write:
```C++
using namespace dral::stm32f411;

auto cr1 = Tim2Group::Cr1Register::read()
cr1.set<cr1.dir> = 1;
Tim2Group::Cr1Register::write(cr1);
```

## Indirect Access
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gembcior/d-ral/main/doc/serial_use_case_dark.svg">
    <img alt="Indirect Access Use Case Diagram" src="https://raw.githubusercontent.com/gembcior/d-ral/main/doc/serial_use_case.svg">
  </picture>
</p>

Another use case is when we want to access external chip peripherals through serial interface.
Serial interface can be e.g. SPI, I2C, UART.
The diagram above shows this situation when we have an external chip connected to a microcontroller and we want to access the TIM2 peripheral.
In this case you have to provide read and write functions for your serial interface.
The D-RAL is only used to easily manipulate and store register values.

To generate D-RAL files for this use case, you need to pass an additional option when invoking D-RAL `-t, --access-type [direct|indirect]`.
```
$ dral -t indirect <input.svd>
```

In this case it is possible to:

- Write multiple fields at once
```C++
using namespace dral::stm32f411;

auto cr1 = Tim2Group::Cr1Register{};
cr1.set<cr1.dir> = 1;
cr1.set<cr1.cen> = 1;
cr1.set<cr1.ckd> = 2;
serialInterface.write(cr1.getAddress(), cr1.value());
```
- Read and store value on the stack
```C++
using namespace dral::stm32f411;

auto cr1 = Tim2Group::Cr1Register{};
cr1 = serialInterface.read(cr1.getAddress());
if (cr1.get<cr1.dir> == 1) {
  // Do something
}
```
- Do read-modify-write:
```C++
using namespace dral::stm32f411;

auto cr1 = Tim2Group::Cr1Register{};
cr1 = serialInterface.read(cr1.getAddress());
cr1.set<cr1.dir> = 1;
serialInterface.write(cr1.getAddress(), cr1.value());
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
  using namespace dral::stm32f411;
  Tim2Group::Cr1Register::dirField::write(1);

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
