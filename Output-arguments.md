## Output variables


### Slip distribution
As the main purpose of triinvx.m is to estimate a slip distribution, the first output argument is that slip distribution: 

    u = triinvx(...);

returns slip components to `u` as a column vector, with slip components for a single element arranged as `[strike; dip; tens]`, with sign conventions defined below. 

Or, [if `outstruct` was set to true](../wiki/input-arguments#output-format), `u` is returned as a structure with fields:

* `strike`: Strike slip (Sinistral is positive)
* `dip`: Dip slip (zero for vertical elements) (Reverse is positive)
* `tens`: Element-normal slip (zero for dipping elements) (Opening is positive)

### Predicted displacements and stresses
Predicted displacements and stress can also be output for comparison with the constraining data: 

    [u, pred] = triinvx(...);

also returns variable `pred` as a column vector combining displacement and stress components, ordered `[eastVel; northVel; upVel]` for all displacement coordinates, then vertically concatenated with `[sxx; syy; szz; sxy; sxz; syz]` for all stress coordinates. 

Or, [if `outstruct` was set to true](../wiki/input-arguments#output-format), `pred` is returned as a structure with fields:

* `eastVel`, `northVel`, `upVel` for displacement components
* `sxx`, `syy`, `szz`, `sxy`, `sxz`, `syz` for stress tensor components

### Matrix of partial derivatives
The matrix of partial derivatives relating unit slip on TDEs to displacement and stress at observation coordinates can be output as well, so that it can be [reused in a problem of the same geometry](../wiki/input-arguments#using-pre-calculated-partial-derivatives) (i.e. no changes to either TDE geometry or observation coordinates) but with different estimation conditions (such as regularization method/weight).

    [u, pred, gsave] = triinvx(...);

will output `gsave` as a matrix of size `(3*numDisp + 6*numStress)`-by-`(3*numTDE)`, where `numDisp` is the number of displacement observation coordinates, `numStress` is the number of stress observation coordinates, and `numTDE` is the total number of TDEs. 

## Visualizing results

The included function `meshview.m` allows for visualization of the estimated slip distribution:

    meshview(p.c, p.v, u(1:3:end));

or

    meshview(p.c, p.v, u.strike);

will draw the strike-slip component in a new figure. An optional fourth argument can be specified, giving a figure number or axis handle, to place the mesh in an existing figure. 