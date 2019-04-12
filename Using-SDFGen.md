Usage: `./bin/SDFGen filename dx padding`

_filename_ specifies a Wavefront OBJ (text) file representing a *triangle* mesh (no quad or poly meshes allowed). File must use the suffix .obj

_dx_ specifies the length of grid cell in the resulting distance field

_padding_ specifies the number of cells worth of padding between the object bounding box and the boundary of the distance field grid. Minimum is 1