# Notebooks

This folder starts empty. Your notebooks go here, and you import from `src/` rather than
defining transformation logic in a cell:

```python
from src.transform import clean_country_code, extended_price, fiscal_quarter
```

The tests import the same functions, so the logic your notebook calls is the logic CI
checks on every push. No test imports a cell, so logic written in one goes unchecked,
and a cell that has been edited since it last ran shows nothing about whether its code
works.

Notebooks do the reading and the writing: you mount the volume, read the source, call
the functions, and write the table. The runner never executes them: they need the data and
the credentials that a runner does not have, and the logic they call is already tested
through `src/`.
