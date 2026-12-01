# sofia.pde.jacobian

### *class* sofia.pde.jacobian.Jacobian(\*args)

Bases: `Function`

The symbolic Jacobian of a system of equations.

* **Parameters:**
  * **exprs** – The residual expressions of the system, or a single expression.
  * **variables** – The fields to differentiate exprs with respect to, or a single field.
* **Raises:**
  * **TypeError** – If variables isn’t one or more GridField.
  * **ValueError** – If the variables does not contain unique fields.

#### *property* entries *: dict[tuple[int, int, tuple[int, ...]], Expr]*

Compute the Jacobian entries of the system of equations.

#### to_block_tridiagonal(axis: int) → tuple[MutableDenseMatrix, MutableDenseMatrix, MutableDenseMatrix, tuple[Expr, ...]]

Return blocks of the Jacobian along axis as (D, A, C, b).

D is the diagonal, A is the lower diagonal, and C is the upper diagonal.
