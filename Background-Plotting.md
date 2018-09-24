
This example demonstrates how to setup non-interactive plotting using pyansys.  Requires pyansys 0.32.1 or greater.

```python
import pyansys
from pyansys import examples

result = pyansys.ResultReader(examples.rstfile)

# setup the camera by plotting and storing the final camera position
# verify you like the plotting style.  The settings here make the plots
# like APDL
cpos = result.PlotNodalSolution(0, ncolors=10, lighting=True, showedges=False)
# see help(vtkInterface.Plot) for more plotting options.


# plot non-interactively in the background
result.PlotNodalSolution(0, ncolors=10, lighting=True, showedges=False,
                         cpos=cpos, interactive=False,
                         screenshot='/home/user/result_screenshot.png')
```