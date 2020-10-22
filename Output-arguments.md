As the main purpose of triinvx.m is to estimate a slip distribution, the first output argument is that slip distribution: 

    u = triinvx(...);

returns slip components to `u` as either a column vector or, [if `outstruct` was set to true](/inputs#output-format), a structure with fields:

* `strike`: Strike slip (Sinistral is positive)
* `dip`: Dip slip (zero for vertical elements) (Reverse is positive)
* `tens`: Element-normal slip (zero for dipping elements) (Opening is positive)
