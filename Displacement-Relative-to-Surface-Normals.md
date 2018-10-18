This example script computes the displacement of several nodes relative to their surface normals.  This example assumes you have access to a static result file and have several nodes of interest.

```python
import numpy as np
import vtkInterface as vtki
import pyansys

result = pyansys.ResultReader('./static.rst')

# extract all triangular surface
surface = result.grid.ExtractSurface()
trisurf = surface.TriFilter()

# compute normals and store internally
trisurf.GenerateNormals()

# Normals and node numbers corresponding to each normal vector
normals = trisurf.point_arrays['Normals']
surf_node_num = trisurf.point_arrays['ANSYSnodenum']

# visualize this (if you have access to an X11 server)
plotter = vtki.PlotClass()
plotter.AddArrows(trisurf.points, normals, mag=0.02)
plotter.AddMesh(surface)
plotter.Plot()

# grab static displacement of the first result
rst_node_num, disp = result.NodalSolution(0)

# for a few node numbers
nodes_of_interest = [37228, 37236, 49254]

for node in nodes_of_interest:
    print('Node %d' % node)

    surf_idx = np.where(surf_node_num == node)[0]
    if not surf_idx.size:
        raise Exception('Node %d is not a surface node' % node)

    normal = normals[surf_idx[0]]
    print('Normal: (%.4f, %.4f, %.4f)' % tuple(normal))

    rst_idx = np.where(rst_node_num == node)[0][0]
    node_disp = disp[rst_idx]
    print('Displacement: (%.5f, %.5f, %.5f)' % tuple(node_disp))

    # compute displacement in the direction of the surface normal
    surf_disp = normal.dot(node_disp)
    print('Displacement normal to surface: %.5f' % surf_disp)
    print()
```