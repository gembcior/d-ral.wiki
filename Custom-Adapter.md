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
from pathlib import Path
from typing import Any, Dict, List

import dral
import yaml


class MyAdapter(dral.adapter.BaseAdapter):
    def __init__(self, input: Path):
        self._input = input

    def _get_fields(self, my_fields: List[Dict[str, Any]]) -> List[dral.Field]:
        fields_list = []
        for field in my_fields:
            new_field = dral.Field(
                name=field["name"],
                description=field["description"],
                position=field["position"],
                width=field["width"],
            )
            fields_list.append(new_field)
        return fields_list

    def _get_registers(self, my_registers: List[Dict[str, Any]]) -> List[dral.Register]:
        registers_list = []
        for register in my_registers:
            new_register = dral.Register(
                name=register["name"],
                description=register["description"],
                offset=register["offset"],
                fields=self._get_fields(register["fields"]),
            )
            registers_list.append(new_register)
        return registers_list

    def _get_peripherals(self, my_peripherals: List[Dict[str, Any]]) -> List[dral.Peripheral]:
        peripherals_list = []
        for peripheral in my_peripherals:
            new_peripheral = dral.Peripheral(
                name=peripheral["name"],
                description=peripheral["description"],
                address=peripheral["address"],
                registers=self._get_registers(peripheral["registers"]),
            )
            peripherals_list.append(new_peripheral)
        return peripherals_list

    def _my_format_to_dral(self, my_format_content: Dict[str, Any]) -> dral.Device:
        my_device = my_format_content["device"]
        device = dral.Device(
            name=my_device["name"],
            description=my_device["description"],
            peripherals=self._get_peripherals(my_device["peripherals"]),
        )
        return device

    def convert(self) -> dral.Device:
        with open(self._input, "r", encoding="UTF-8") as input_file:
            my_format_content = yaml.load(input_file, Loader=yaml.FullLoader)
        return self._my_format_to_dral(my_format_content)


def main():
    dral.override_adapter(MyAdapter)
    dral.cli()


if __name__ == "__main__":
    main()
```

Run your new D-RAL with custom adapter:
```
python my_dral.py my_format.yaml .
```
