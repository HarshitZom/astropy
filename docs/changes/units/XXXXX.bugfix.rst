``Quantity.__array_ufunc__()`` now returns ``NotImplemented`` instead of raising
``ValueError`` when it encounters input types it cannot handle. This allows
duck-typed array classes that implement ``__array_ufunc__`` to work correctly
with ``Quantity`` through Python's reflected operator protocol (e.g., ``__radd__``,
``__rmul__``), even when the duck array and ``Quantity`` have equivalent but
different units.
