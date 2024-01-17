The meta-evaluation code requires that the meshes from all compared methods are brought to a common topology, otherwise computing the known geometric error is not possible.

The conversion in our code is done with the `convert_mesh.py` script. Currently this script supports only BFM-based topologies, and it is used to obtain a mesh with 23,470 points --- these points are the intersection of the meshes provided by all BFM-based methods used in our IJCB paper. 

## Formats
The input mesh must be a .txt file, which contains a matrix of size `Nx3`, where `N` is the number of points in the input mesh. The output is also written as a .txt file.

## Demo

The code below converts an example BFM mesh in the original BFM topology (i.e., 53,490 points) to our topology with 23,470 points
```
python convert_mesh.py test_data/test1_53490.txt test_data/test1_23470.txt
```

The code below converts an example BFM mesh in the commonly used topology of 53,215 points to our topology with 23,470 points
```
python convert_mesh.py test_data/test2_53215.txt test_data/test2_23470.txt --srcmesh_type=BFM-53215
```



