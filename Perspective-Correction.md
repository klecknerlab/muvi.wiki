# Definitions

* `x`, `y`, `z`: coordinates in world space.  Note that `+x` is right, `+y` is down (using the normal computer image convention), and `+z` is into the screen, or out from the camera (to ensure a right handed coordinate system).  In general, 0 will be the center of the imaged volume.  These coordinates should be regarded as having real space physical units of length (determined by the `units` string in the metadata).
* `mx`, `my`, `mz`: coordinates in "slope space" (see below).  Unit-less.
* `Dz`: the displacement from the camera lens nodal point to the center of the volume.  Should always be negative.  Has units of length.
* `Dx`, `Dy`: the displacement from the scanner pivot to the center of the volume.  Only one should be specified (`Dx` if the scanner is to the left/right, `Dy` if it is above/below.)
* `Hz`: the displacement of the scanner pivot to the center of the volume.  Usually zero (and assumed to be if not specified).
* `Lz`, `Ly`, `Lz`: the size of the volume in world space coordinates.  Has units of length.  Measured _at the center of the volume_ for each axis.
* `u`, `v`, `w`: texture coordinates, always mapped from 0 to 1.  Unit-less.


Todo: insert picture from PDF


# Mapping from physical to slope space
The pixel coordinates in the gathered volume correspond to angles, not positions.
For example, the coordinates of some object in an image tell us the _angle_ of the object relative to the camera, not its absolute position.
It is only if the object can be assumed to be at a specific depth that we can convert this to a position.
For 3D scanning the objects are at a variety of depths: as a result near objects are magnified more than far objects.
Similarly, as the laser sheet scans across the sample it changes angle slightly, complicating determination of the true depth from a position in the image stack.
We need to correct for these effects if we wish to obtain quantitative data.

For simplicity, we can express the coordinates in the raw volume data in terms of a `slope space', `m`, which is equivalent to an angle relative to the scanner/camera (as appropriate for each axis).

In the figure above the pink area corresponds to imaged volume, and the dashed lines show the closest rectangular approximation to the volume (this is the default shown in the 3D viewer).
Under real-world circumstances the distortion should be far less than shown here, and so the difference between the pink and dashed areas would be small.

The slope  are related to the physical position in the following manner:
* `mx = x / (z - Dz)`
* `my = y / (z - Dz)`
* `mz = (z - Hz) / (x - Dx)` (for x-scanning)
* `mz = (z - Hz) / (x - Dy)` (for y-scanning)

Under normal circumstances the laser sheet is normal to the volumes and so `Hz = 0`.
The figure illustrates the case `Hz != 0`, as it would be if the scanner sheet was not perpendicular to the camera axis at center (there are some situations where this specific arrangement is useful).
Note that in the figure `Dx` and `Dz` are negative, since the scanner/camera are located in the negative `x`/`z` direction relative to the volume center.

# Determining Parameters

Under normal circumstances, the user needs to specify at least four parameters: `Lx`, `Lz`, `Dz` (camera distance) and `Dx` or `Dy` (scanner distance, parameter chosen depends on scanner location).
Note that `Ly` can be inferred from the aspect ratio of the image, and by assuming the pixels are square (if for some reason they are not, you can manually specify `Ly`).

## Index of refraction and effective distances

The scanner/camera distances are used to map between position and angle; as such they are not necessarily the real physical distances, but the effective distances needed to compute this mapped.
If the volume being imaged is in a fluid, it's index of refraction is different than air/vacuum and the rays of light are bent as they enter the medium.
In this case the `distance' becomes an effective distance at which the rays would converge if the imaging medium extended out to the camera/scanner (see figure below).

Assuming our incident angles are relatively small, we can use the small angle approximation to obtain:
* `mi = m0 n0 / ni`

Where `mi` is the slope in the medium (index `i`), `ni` is it's index of refraction, and the `0` subscript refers to the initial slope and index (presumably in air/vacuum).
In practice, this approximation is sufficient for total scan angles of 30 degrees of less.
(For example, the fractional error for an air-water interface is approximately `0.16 m^2`, or about 1% at 14 degrees.)


The usual situation is imaging a fluid, index $n_2$, in a tank with walls of index $n_1$.
From this we can obtain:
 * `mf = h * Deff = m0 n0 / nf`
 * `h = sum(mi * Di)`
 * Therefore: `Deff = sum(nf * Di / ni) = (n2 / n0) * D0 + (n2 / n1) * D1 + D2`
Where `nf` is the slope in the final imaging medium (here, `n2`).

Note that these distances are valid either for the camera or scanner displacement.
