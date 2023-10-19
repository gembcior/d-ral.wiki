```python
from pathlib import Path

import dral


class MyAdapter(dral.adapter.BaseAdapter):
    def __init__(self, input: Path):
        self._input = input

    def convert(self) -> dral.Device:
        print("MyAdapter")
        return dral.Device("")


dral.override_adapter(MyAdapter)
dral.cli()
```
