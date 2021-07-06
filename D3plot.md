### _class_ `TEMpcPlot.TEM.d3plot.D3plot`(_EwPePos_, _size\='o'_)[¶](#TEMpcPlot.TEM.d3plot.D3plot "Permalink to this definition")<a name="D3plot"></a>

Class used to plot a set of 3D peaks
___
#### `D3plot.allign_a`()[¶](#TEMpcPlot.TEM.d3plot.D3plot.allign_a "Permalink to this definition")

rotate the peaks in order to allign to a\* axis to z same command for b\* and c\*

Example
> Exp1.EwP.graph.allign\_a()
___
####  `D3plot.define_axis`(_abc_, _m_)[¶](#TEMpcPlot.TEM.d3plot.D3plot.define_axis "Permalink to this definition")

define axis define axis graphically tracing a line

Parameters
*   **abc** (_str_) – name of the axis
*   **m** (_int_) – multiple that will be traCED
    

Example
> Exp1.EwP.graph.define\_axis(‘a’, 4)
___
#### `D3plot.filter_int`(_operator\=None_, _lim\=None_)[¶](#TEMpcPlot.TEM.d3plot.D3plot.filter_int "Permalink to this definition")

conserve only peaks respecting an intensity condition conserve only peaks respecting an intensity condition, to determine the most usefull values use Exp1.EwP.plot\_int()  

Example
> Exp1.EwP.graph.filter\_int('>', 1000)
> Exp1.EwP.graph.filter\_int('<', 1000)
___
#### `D3plot.filter_layer`(_listn_)[¶](#TEMpcPlot.TEM.d3plot.D3plot.filter_layer "Permalink to this definition")

conserve only the layers in list

Examples
> Exp1.EwP.graph.filter\_layer(\[0,1,2\])
___
#### `D3plot.rotate_0`()[¶](#TEMpcPlot.TEM.d3plot.D3plot.rotate_0 "Permalink to this definition")

rotate to first orientation

Example
> Exp1.EwP.graph.rotate\_0()
___
#### `D3plot.rotatex`(_deg\=90_)[¶](#TEMpcPlot.TEM.d3plot.D3plot.rotatex "Permalink to this definition")

rotate along the x axis default value 90 same command for y and z

Parameters
**deg** (_float_) – angle in degree to rotate

Examples
> Exp1.EwP.graph.rotatex(30)\
> Exp1.EwP.graph.rotatex(\-30)