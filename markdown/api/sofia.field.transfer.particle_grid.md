# sofia.field.transfer.particle_grid

### *class* sofia.field.transfer.particle_grid.TransferGridParticle(expr: Expr, to: [ParticleLocus](sofia.field.particle_field.md#sofia.field.particle_field.ParticleLocus) | Tuple | None, pos: [VectorField](sofia.field.field.md#sofia.field.field.VectorField) | Tuple | None = None, kernel: Literal['linear', 'quadratic'] | Symbol = 'quadratic', deriv: tuple[int, ...] | Tuple | None = None)

Bases: [`Transfer`](sofia.field.transfer.base.md#sofia.field.transfer.base.Transfer)

Grid-to-particle transfer (G2P) of expr.

Interpolates the grid fields in expr at pos with a specified interpolation
kernel. lower expands it into the weighted sum over the stencil nodes around
pos.

* **Parameters:**
  * **expr** – Expression of grid fields on one locus.
  * **to** – Target particle locus.
  * **pos** – Particle positions, one per grid axis. If `None`, the transfer pass uses
    the positions of the target domain.
  * **kernel** – Interpolation kernel, “linear” or “quadratic”.
  * **deriv** – Derivative order per axis of the kernel weights with respect to the particle
    position.

### *class* sofia.field.transfer.particle_grid.TransferParticleGrid(expr: Expr, to: [GridFieldLocus](sofia.field.grid_field.md#sofia.field.grid_field.GridFieldLocus) | Tuple | None, pos: [VectorField](sofia.field.field.md#sofia.field.field.VectorField) | Tuple, kernel: Literal['linear', 'quadratic'] | Symbol = 'quadratic', deriv: tuple[int, ...] | Tuple | None = None)

Bases: [`Transfer`](sofia.field.transfer.base.md#sofia.field.transfer.base.Transfer)

Particle-to-grid transfer (P2G) of expr.

Spreads expr from each particle onto the grid nodes around pos with a
specified interpolation kernel. lower gives a GridScatter holding the node
indices and weighted values.

* **Parameters:**
  * **expr** – Expression of particle fields on the domain of pos.
  * **to** – Target grid locus.
  * **pos** – Particle positions, one per grid axis.
  * **kernel** – Interpolation kernel, “linear” or “quadratic”.
  * **deriv** – Derivative order per axis of the kernel weights with respect to the particle
    position.

### *class* sofia.field.transfer.particle_grid.GridScatter(indices: Tuple, values: Tuple)

Bases: `Basic`

Adds values[k] at node indices[k] to the grid field is assigned to.
