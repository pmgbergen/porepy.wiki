PorePy is designed to split mixed-dimensional problems into 

* parts that are as close as possible to standard fixed-dimensional (that is, a single spatial dimension which need not be 1) 
* the genuinely mixed-dimensional parts. 

This division allows for maximum reuse of existing software, thus the PorePy approach can be seen as a prototype for how to extend other legacy codes mixed-dimensional problems. The challenge in formulation and implementation of methods is to design good abstractions for the mixed-dimensional parts of the code, in a way that puts reasonable requirements on the existing, fixed-dimensional code.

Below we give a high-level outline of how the above goals are achieved in PorePy, as well as links to pages with more detailed information.

## Modeling and discrete representation of mixed-dimensional geometries
Fractures in PorePy are considered objects of codimension 1 (one dimension lower than the amibent dimension), that are embedded in the simulation domain. Intersections between fractures define objects of co-dimension 2 and (in 3d domains with intersection of intersections) 3. The intersection line (or point) between two fractures are embedded in the fracture surface, just the same way as the fracture is embedded in the host medium. The transition between grids of different dimensions take place on interfaces that are of the same dimension as the lower-dimensional object. 

In the continuous formulation, the geometry is specified as a set of subdomains of different dimensions, together with interfaces between them.
In discretization, objects of all dimensions are represented by separate grids, and the grid data structure is shared between all grids. On the interface between geometric objects, mortar grids are defined, and projection operators are defined to map between the mortar grid and the two neighboring grids (note: projection directly between the neighboring grids is not permissible).

The mixed-dimensional grid is now specified as the union between all fixed-dimensional grids (of different dimensions), and all mortar grids. This is implemented as a graph, with geometric objcets (identified by their grids) as nodes, and interfaces as edges. Operations on the discrete mixed-dimensional geometry is achieved by traversing this graph.

[Read more](https://github.com/pmgbergen/porepy/wiki/Fracture-networks-and-mesh-generation) about geometry and mesh construction in PorePy.

## Mixed-dimensional modeling
With the above geometry framework, two kinds of variables can be specified, on the subdomains and interfaces. In the discrete setting, this gives rise to standard and mortar variables. Equations can be formulated on both subdomains and interfaces, but three rules apply for the modeling of subdomain interaction:

1. There is only coupling between subdomains that are exactly one dimension apart.
2. Interaction between subdomains is formulated as a model on the interface between the subdomains. 
3. A model on an interface can depend on variables on the interface and the immediate subdomain neighbors, but not on variables associated with other subdomains or interfaces.

## Discretization
The geometry model, together with the rules for subdomain interaction, allows for the following approach to discretization:
* Discretizations on subdomains are the same as for a fixed-dimensional problems, although the interface problems may put extra requirements on the handling of boundary conditinos and source terms.
* The mixed-dimensional parts of the problem is left to the discretization on the interfaces.
* There is also a need for a degree of freedom manager to keep track of the local (to subdomain and interfaces) degrees of freedom and discretization.

More on discretization approaches will come [here](https://github.com/pmgbergen/porepy/wiki/Mixed-dimensional-discretizations).



