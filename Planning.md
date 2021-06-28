## VectorN
- `u + v` = Σ (u<sub>*i*</sub> + v<sub>*i*</sub>)e<sub>*i*</sub>
- `u * v` = `u @ v + u ^ v`
- `u @ v` = Σ (u<sub>*i*</sub> + v<sub>*i*</sub>)
- `u ^ v` = `MultiVector(u, v)`
- `u.xyz` = swizzle first three components

## MultiVector
- VectorN components (must be of same dimension)

## Complex
- Float, `VectorN`, and `MultiVector` components
- `u * v` = `Complex(u @ v, MultiVector(u, v))`