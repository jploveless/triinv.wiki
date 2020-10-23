# Required input arguments

The three required input arguments to **triinvx.m** are:

    triinvx(p, s, beta);

where:

* `p`: Patch structure defining the geometry of triangular dislocation elements. `p` can be a structure or a string that specifies the path to a [Gmsh](http://gmsh.info//) `.msh` or Gocad `.ts` file(s). The required fields of `p` are:
  * `c`: _m_-by-3 array defining the [x, y, z] coordinates of each of the _m_ nodes of the mesh (network of triangular elements)
  * `v`: _n_-by-3 array defining connectivity of the nodes to construct _n_ elements. This array is as returned from Matlab's Delaunay triangulation routines.
  * `nc`: _q_-by-1 vector indicating number of coordinates in each of the _q_ distinct mesh entities.
  * `nEl`: _q_-by-1 vector indicating number of elements in each of the _q_ distinct mesh entities.
* `s`: Data structure comprising displacement and/or stress observations. `s` should contain fields:
  * `x`, `y`, `z`: Three-dimensional observation coordinates where displacements are measured
  * `eastVel`, `northVel`, `upVel`: Three-dimensional components of displacements/velocities (treat ENU names as XYZ, upward is +)
  * `eastSig`, `northSig`, `upSig`: Three-dimensional displacement/velocity uncertainties. 

    If stresses are available as constraining data, additional fields should be specified: 
  * `xs`, `ys`, `zs`: Three-dimensional observation coordinates where stresses are measured
  * `sxx`, `syy`, `szz`, `sxy`, `sxz`, `syz`: Stress tensor components
  * `sxxs`, `syys`, `szzs`, `sxys`, `sxzs`, `syzs`: Stress tensor component uncertainties. 

    Stress tensor component and uncertainty fields can be generated from a 6*nCoordinates-by-1 vector using the function ``makestressfields.m``. 
* `beta`: Scalar or _q_-by-1 vector specifying the weight of Laplacian to be applied in the slip estimation. `beta` can be applied uniformly to all mesh entities or uniquely for each entity. 

# Optional input arguments

Optional arguments are specified as parameter, value pairs in any order following the required arguments: 

### Edge locking
    triinvx(..., 'lock', edgelock);

The `lock` parameter forces slip to be zero on the elements lining the edges of mesh entities. Value `edgelock` is a _q_-by-3 binary array, with each row specifying edge locking constraints for the corresponding mesh entity. Each column of `edgelock` is ordered as [top, bottom, sides], and a 1 entry will force zero slip along that edge while a 0 places no constraint on that edge's slip. 

### Slip sense constraints
    triinvx(..., 'nneg', nonneg);

The `nneg` parameter forces slip in a given direction to be of a single sign. Value `nonneg` is a _q_-by-2 array, with each row specifying the sign of slip enforced for the corresponding mesh entity. Each column of `nonneg` is ordered as [strike-slip, dip-slip], and a -1 entry forces negative (dextral, normal) slip, a 1 forces positive (sinistral, reverse) slip, and a 0 imposes no constraint on the slip sense. 

### Total Variation Regularization
    triinvx(..., 'tvr', tvrflag);

The `tvr` parameter uses Total Variation Regularization (TVR) as the slip estimation method rather than the default linear least squares estimation subject to Laplacian smoothing. When value `tvrflag` is set to true, TVR will be used, and it can be used in conjunction with the `lock` and `nneg` parameters. This option requires [CVX Matlab package](http://cvxr.com/cvx/) to be installed and set up.

### Output format
    triinvx(..., 'outstruct', outflag);

The `outstruct` parameter specifies the format for output arguments. If value `outflag` is set to true, variables will be [output as structures](../wiki/output-arguments).

### Using pre-calculated partial derivatives
    triinvx(..., 'partials', g);

The `partials` parameter allows input of a pre-calculated matrix of partial derivatives. Value `g` is a matrix, potentially [output from a previous run of `triinvx`](../wiki/output-arguments#Matrix-of-partial-derivatives), of size `(3*numDisp + 6*numStress)`-by-`(3*numTDE)`, where `numDisp` is the number of displacement observation coordinates, `numStress` is the number of stress observation coordinates, and `numTDE` is the total number of TDEs. 
