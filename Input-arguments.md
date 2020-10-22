# Required input arguments

The three required input arguments to **triinvx.m** are:

    triinvx(p, s, beta);

where:

* **p**: Patch structure defining the geometry of triangular dislocation elements. **p** can be a structure or a string that specifies the path to a [Gmsh](http://gmsh.info//) `.msh` or Gocad `.ts` file(s). The required fields of **p** are:
  * **c**: _m_-by-3 array defining the [x, y, z] coordinates of each of the _m_ nodes of the mesh (network of triangular elements)
  * **v**: _n_-by-3 array defining connectivity of the nodes to construct _n_ elements. This array is as returned from Matlab's Delaunay triangulation routines.
  * **nc**: _p_-by-1 vector indicating number of coordinates in each of the _p_ distinct mesh entities.
  * **nEl**: _p_-by-1 vector indicating number of elements in each of the _p_ distinct mesh entities.

# Optional input arguments

Optional arguments are specified as parameter, value pairs in any order following the required arguments: 

    triinvx(..., 'lock', edgelock);

The `lock` parameter forces slip to be zero on the elements lining the edges of mesh entities. Value `edgelock` is a _p_-by-3 binary array, with each row specifying edge locking constraints for the corresponding mesh entity. Each column of `edgelock` is ordered as [top, bottom, sides], and a 1 entry will force zero slip along that edge while a 0 places no constraint on that edge's slip. 

    triinvx(..., 'nneg', nonneg);

The `nneg` parameter forces slip in a given direction to be of a single sign. Value `nonneg` is a _p_-by-2 array, with each row specifying the sign of slip enforced for the corresponding mesh entity. Each column of `nonneg` is ordered as [strike-slip, dip-slip], and a -1 entry forces negative (dextral, normal) slip, a 1 forces positive (sinistral, reverse) slip, and a 0 imposes no constraint on the slip sense. 

    triinvx(..., 'tvr', tvrflag);

The `tvr` parameter uses Total Variation Regularization (TVR) as the slip estimation method rather than the default linear least squares estimation subject to Laplacian smoothing. When value `tvrflag` is set to true, TVR will be used, and it can be used in conjunction with the `lock` and `nneg` parameters. 