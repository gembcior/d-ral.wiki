# Introduction
There may be a situation where your device does not have an SVD description file supported by D-RAL, but instead you have your own device description format and want to use it with D-RAL.
D-RAL makes this easy.
All you have to do is write your own adapter that translates your format to know the D-RAL form.
The example below shows how to do this.

# Example
Your device description file:

`my_format.yaml`
```yaml
device:
  name: STM32F411
  description: STM32F411
  peripherals:
    - name: TIM2
      description: "General purpose timers"
      address: 0x40000000
      registers:
        - name: CR1
          description: control register 1
          offset: 0x0
          size: 32
          fields:
            - name: CKD
              description: Clock division
              position: 8
              width: 2
            - name: ARPE
              description: Auto-reload preload enable
              position: 7
              width: 1
            - name: CMS
              description: Center-aligned mode selection
              position: 5
              width: 2
            - name: DIR
              description: Direction
              position: 4
              width: 1
            - name: OPM
              description: One-pulse mode
              position: 3
              width: 1
            - name: URS
              description: Update request source
              position: 2
              width: 1
            - name: UDIS
              description: Update disable
              position: 1
              width: 1
            - name: CEN
              description: Counter enable
              position: 0
              width: 1
```

Write custom adapter and override it in D-RAL:

`my_dral.py`
```python
from __future__ import annotations

from pathlib import Path
from typing import Any

import yaml

import dral


class MyAdapter(dral.BaseAdapter):
    def _get_fields(self, my_fields: list[dict[str, Any]]) -> list[dral.DralField]:
        fields_list = []
        for field in my_fields:
            new_field = dral.DralField(
                name=field["name"],
                description=field["description"],
                access=dral.DralAccessType.ReadWrite,
                value_type="uint32_t",
                position=field["position"],
                width=field["width"],
            )
            fields_list.append(new_field)
        return fields_list

    def _get_registers(self, my_registers: list[dict[str, Any]]) -> list[dral.DralRegister]:
        registers_list = []
        for register in my_registers:
            new_register = dral.DralRegister(
                name=register["name"],
                description=register["description"],
                access=dral.DralAccessType.ReadWrite,
                value_type="uint32_t",
                address=register["offset"],
                size=register["size"],
                fields=self._get_fields(register["fields"]),
            )
            registers_list.append(new_register)
        return registers_list

    def _get_peripherals(self, my_peripherals: list[dict[str, Any]]) -> list[dral.DralGroup]:
        peripherals_list = []
        for peripheral in my_peripherals:
            new_peripheral = dral.DralGroup(
                name=peripheral["name"],
                description=peripheral["description"],
                address=peripheral["address"],
                offset=0x0,
                registers=self._get_registers(peripheral["registers"]),
            )
            peripherals_list.append(new_peripheral)
        return peripherals_list

    def _my_format_to_dral(self, my_format_content: dict[str, Any]) -> dral.DralDevice:
        my_device = my_format_content["device"]
        device = dral.DralDevice(
            name=my_device["name"],
            description=my_device["description"],
            groups=self._get_peripherals(my_device["peripherals"]),
        )
        return device

    def convert(self, input_file: Path) -> dral.DralDevice:
        with open(input_file, "r", encoding="UTF-8") as f:
            my_format_content = yaml.load(f, Loader=yaml.FullLoader)
        return self._my_format_to_dral(my_format_content)


def main():
    dral.with_custom_adapter(MyAdapter)


if __name__ == "__main__":
    main()
```

Run your new D-RAL with custom adapter:
```
python my_dral.py my_format.yaml
```
