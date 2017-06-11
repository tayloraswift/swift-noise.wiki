###### Module 
# Noise 

Generate and compose commonly used procedural noise patterns and distributions.
***

## Symbols 

### Protocols 

#### `protocol` [`Noise`](_protocol_Noise.md)
> A procedural noise generator.

### Structures 

#### `struct` [`SimplexNoise2D`](_struct_SimplexNoise2D)
> A type of two-dimensional gradient noise (sometimes called [Perlin noise](https://en.wikipedia.org/wiki/Perlin_noise)), suitable for texturing two-dimensional planes. Simplex noise is supported in the library mainly because it has historical significance; it has since been superseded by the less popular, but more powerful and more efficient SuperSimplex noise.

#### `struct` [`SuperSimplexNoise2D`](_struct_SuperSimplexNoise2D)
> A type of two-dimensional gradient noise (sometimes called [Perlin noise](https://en.wikipedia.org/wiki/Perlin_noise)), suitable for texturing two-dimensional planes. Super-simplex noise is an improved version of simplex noise which runs faster and scales better to higher dimensions. 


#### `struct` [`SuperSimplexNoise3D`](_struct_SuperSimplexNoise3D)
> A type of three-dimensional gradient noise (sometimes called [Perlin noise](https://en.wikipedia.org/wiki/Perlin_noise)), suitable for texturing arbitrary three-dimensional objects.

#### `struct` [`CellNoise2D`](_struct_CellNoise2D)
> A type of two-dimensional cellular noise (sometimes called [Worley noise](https://en.wikipedia.org/wiki/Worley_noise), or Voronoi noise), suitable for texturing two-dimensional planes.

#### `struct` [`CellNoise3D`](_struct_CellNoise3D)
> A type of three-dimensional cellular noise (sometimes called [Worley noise](https://en.wikipedia.org/wiki/Worley_noise), or Voronoi noise), suitable for texturing arbitrary three-dimensional objects.

#### `struct` [`DiskSampler2D`](_struct_DiskSampler2D)
> A point noise generator capable of producing uniform and roughly-evenly spaced pseudo-random point distributions in the plane. Disk sampling is sometimes referred to as [Poisson sampling](https://en.wikipedia.org/wiki/Supersampling#Poisson_disc).

#### `struct` [`FBM`](_struct_FBM)
> A generic fractal noise generator, capable of overlaying multiple instances of procedural noise at increasing frequencies.

#### `struct` [`PermutationTable`](_struct_PermutationTable)
> An 8-bit permutation table useful for generating pseudo-random hash values.

#### `struct` [`RandomXorshift`](_struct_RandomXorshift)
> A cryptographically unsecure 128-bit [Xorshift](https://en.wikipedia.org/wiki/Xorshift) pseudo-random number generator.