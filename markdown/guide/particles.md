<a id="particles"></a>

# Particles

Besides grids, Sofia has particle domains: sets of points that move, with fields
that hold one value per particle. Particles interact through *neighbour sums*, sums
over the particles within a cutoff radius. Using this machinery, you can write smoothed particle
hydrodynamics (SPH) and similar methods, and with grid–particle transfers, hybrid
methods such as the material point method.

Particle programs are written like grid programs, with assignments, loops,
[`build_simulation`](../api/sofia.pde.md#sofia.pde.build_simulation) and
`simulate` (see [Running a Simulation](build_solver.md#build-solver) and
[Writing IR](writing_ir.md#writing-ir)).

## Particle domains

A [`ParticleDomain`](../api/sofia.domain.particle_domain.md#sofia.domain.particle_domain.ParticleDomain) is a set of
particles in 1D, 2D or 3D Cartesian space:

```python
from sofia import Field, NeighbourSum, ParticleDomain, VectorField, ir

P = ParticleDomain(ndim=2)        # ndim defaults to 3
pos = P.pos                       # positions, a VectorField: (pos_x, pos_y)
vel = VectorField("vel", P)       # (vel_x, vel_y)
rho = Field("rho", P)             # one value per particle
```

The positions are `P.pos`, a vector field named by the `pos` argument
(`"pos"` by default). Neighbour sums also read the positions from there.

A field on a particle domain is a
[`ParticleField`](../api/sofia.field.particle_field.md#sofia.field.particle_field.ParticleField). Assignments
run for every particle in parallel:

```python
rho << 3                     # constant
pos << pos + dt * vel        # one assignment per component
b << pos_x - pos_x[0]        # pos_x[0] is the value of particle 0
acc << P.vec(0, -g)          # a vector from its components
```

The number of particles and the extent are symbols until build time, where they
come from the domain specs:

```python
specs = {P: dict(n_particles=800, extent=((0, 4), (0, 4)))}
```

- `n_particles` is fixed when the program is built. Every particle array passed in
  must have this length.
- `extent` is the box the neighbour search covers, `(0, 1)` per axis by
  default. Particles outside it are still found. It is also
  available in the program as `P.extent`, for example to keep particles in the
  box (see the example below).
- Particle inputs are passed per component, in the order of `ir.Inputs`:
  `ir.Inputs((pos, vel))` takes `pos_x, pos_y, vel_x, vel_y`.

## Neighbour sums

[`NeighbourSum(expr, h, neighbours=None, exclude_self=False)`](../api/sofia.field.neighbour_sum.md#sofia.field.neighbour_sum.NeighbourSum) sums `expr` over the neighbours of each
particle: for every particle `i`, all particles `j` with
`|x_j - x_i| < h`. Inside the sum, a field is its value at `i` and
`field.neighbour` its value at `j`:

```python
h = 0.1
x_ij = pos.neighbour - pos          # from particle i to neighbour j
r = x_ij.magnitude()

rho << NeighbourSum((h**2 - r**2) ** 3, h)
acc << NeighbourSum(-(x_ij / r) * (h - r) ** 2, h, exclude_self=True)
```

- `expr`: the summand, scalar or vector. A vector summand gives one sum per
  component.
- `h`: the cutoff radius. Only neighbours with `r < h` contribute, so `expr`
  needs no cutoff of its own.
- `neighbours`: the particles to sum over. By default these are the particles
  the sum is evaluated at, i.e. the particles of the field it is assigned to. See
  [Sums over another domain]() for sums over another domain.
- `exclude_self`: skip the particle itself. This is needed when `expr` divides
  by `r`. This does not help when two *different* particles are at the same
  point: `r` is then 0 and `1 / r` is infinite. In a long simulation this can
  happen, so guard the division, e.g. `x_ij / (r + 1e-6 * dx)`.

#### NOTE
- Sums in one assignment over the same particles share one loop over the

neighbours.

- Sums cannot be nested: compute the inner sum into a field first.

## Sums over another domain

With `neighbours=B`, the sum runs over the particles of another domain `B`. A
common use is wall particles: a second domain for the walls, whose values are
computed from the fluid around them. Here, each wall particle sums the fluid
pressure around it:

```python
F = ParticleDomain(ndim=2, name="F")                 # fluid, positions pos
B = ParticleDomain(ndim=2, name="B", pos="pos_b")    # walls, positions pos_b
p, p_b = Field("p", F), Field("p_b", B)

def W(r):
    return (h**2 - r**2) ** 3

p_b << NeighbourSum(p * W((F.pos - B.pos).magnitude()), h, neighbours=F)
```

- Fields of the assigned field’s domain (here `B`) are values at `i`. Fields of
  the `neighbours` domain (here `F`) are values at `j`, written without
  `.neighbour`.
- Each domain needs its own position name (`pos="pos_b"`).
- Both domains must have the same `ndim`, and `exclude_self` raises, since `i`
  and `j` are never the same particle.
- One assignment can sum over several domains, for example the fluid density from
  fluid and wall neighbours:
  ```python
  rho << NeighbourSum(W((F.pos.neighbour - F.pos).magnitude()), h) \
       + NeighbourSum(W((B.pos - F.pos).magnitude()), h, neighbours=B)
  ```

  Each extra domain costs one extra kernel.
- Each domain has its own entry in the specs, and the inputs of all domains go in one
  `ir.Inputs`:
  ```python
  specs = {
      F: dict(n_particles=n_fluid, extent=box),
      B: dict(n_particles=n_wall, extent=box),
  }
  ```

## SPH kernels

`sofia.pde.sph.kernels` has helpers that return the summand of an SPH sum
over the same domain, for use in a `NeighbourSum` with the same `h`:

```python
from sofia.pde.sph.kernels import density_kernel, diff_pressure_kernel

rho << density_norm * NeighbourSum(density_kernel(pos, h), h)
acc << pressure_norm * NeighbourSum(
    diff_pressure_kernel(pos, rho, stiffness, rho0, h), h, exclude_self=True
) / rho
```

- The weights are not normalised and contain no particle mass.
- Every helper takes a `W` argument, any function `W(r, h)`, to use another kernel
  such as a cubic spline or Wendland kernel.

## Grid–particle transfers

[`to_particles`](../api/sofia.md#sofia.to_particles) and
[`to_grid`](../api/sofia.md#sofia.to_grid) move values between a grid and
particles, as in particle-in-cell and material point methods. Both weight the grid
nodes around each particle with a B-spline, `kernel="quadratic"` (default) or
`"linear"`.

```python
from sofia import Field, Grid, GridField, ParticleDomain, to_grid, to_particles

G = Grid(ndim=2)
P = ParticleDomain(ndim=2)
u, m_g = GridField("u", G), GridField("m_g", G)
a, du_dx, m = Field("a", P), Field("du_dx", P), Field("m", P)

a << to_particles(u)                      # grid -> particles (G2P)
du_dx << to_particles(u, deriv=(1, 0))    # x-derivative of the interpolant
m_g << to_grid(m)                         # particles -> grid (P2G)
```

- `to_particles(expr)` interpolates grid fields at the particles of the field it is
  assigned to. The grid fields in `expr` must be on the same grid and staggering.
- `to_grid(expr)` adds the particle values to the grid nodes around each particle.
  It conserves the total: `to_grid(m)` sums to the total mass, `to_grid(m * v)`
  to the total momentum. It must be the whole right-hand side of the assignment.
- Both use the same weights, so `to_grid` is the transpose of `to_particles`.
- On a periodic grid axis the weights wrap around.
