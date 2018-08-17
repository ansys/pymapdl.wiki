This example shows two methods to print out node numbers and locations using the ``Result`` object. 

```python
import pyansys

# load example result file
from pyansys import examples
result = pyansys.Result(examples.rstfile)

# obtain locations and numbers from geometry dictionary
nnum = result.geometry['nnum']
points = result.geometry['nodes']  # contains node angles

# prefered method as it works well with cyclic models
nnum = result.grid.GetPointScalars('ANSYSnodenum')
points = result.grid.points

for num, node in zip(nnum, points):
    print('%4d %.3f %.3f %.3f' % (num, node[0], node[1], node[2]))
```

```
   1 0.000 0.000 0.000
   2 1.000 0.000 0.000
   3 0.250 0.000 0.000
   4 0.500 0.000 0.000
   5 0.750 0.000 0.000
   6 1.000 1.000 0.000
   7 1.000 0.250 0.000
   8 1.000 0.500 0.000
   9 1.000 0.750 0.000
  10 0.000 1.000 0.000
  11 0.750 1.000 0.000
  12 0.500 1.000 0.000
  13 0.250 1.000 0.000
  14 0.000 0.750 0.000
  15 0.000 0.500 0.000
  16 0.000 0.250 0.000
  17 0.250 0.500 0.000
  18 0.500 0.250 0.000
```