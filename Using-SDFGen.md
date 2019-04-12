Usage: `./bin/SDFGen filename dx padding`

`filename` specifies a Wavefront OBJ (text) file representing a *triangle* mesh (no quad or poly meshes allowed). File must use the suffix .obj

`dx` specifies the length of grid cell in the resulting distance field

`padding` specifies the number of cells worth of padding between the object bounding box and the boundary of the distance field grid. Minimum is 1

Euler's formula for watertight triangular meshes will be tested on the provided shape model. If the number of facets Nf does not equal 2*Nv - 4 (with Nv the number of vertices), a warning message will be displayed. SDFGen will proceed regardless, but no guarantee about its performance or the resulting SDF is made... If you see this error, you should inspect the shape model (for example, in the free mesh editing software MeshLab http://www.meshlab.net/) and remove unreferenced vertices, close holes, etc.