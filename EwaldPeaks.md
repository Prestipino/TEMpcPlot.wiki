## _class_ `TEMpcPlot.EwaldPeaks`(_positions_, _intensity_, _rot\_vect\=None_, _angles\=None_, _r0\=None_, _z0\=None_, _pos0\=None_, _scale\=None_, _axes\=None_, _set\_cell\=True_)<a name="EwP"></a>[¶]

Set of peaks position and intensity this class manages peaks position and intensity and the methods related to lattice indexing and refinement could be created as an attribute EwP of a SeqIm class by using methods D3\_peaks or by sum with an another EwaldPeaks class with the same first image

*Parameters*
*   **positions** (_list_) – list containing the coordonates of peaks
*   **intensity** (_list_) – list containing the intensity of peaks
    

*Variables*
*   **pos** (_list_) – Ewald peaks 3D set of peaks
*   **int** (_list_) – list of Rotation vector for each image    
*   **pos\_cal** (_np.array_) – array witht he position in the new basis    
*   **rMT** (_np.array_) – reciprocal metric tensor   
*   **axis** (_np.array_) – reciprocal basis set, 3 coloums   
*   **cell** (_dict_) – a dictionary witht the value of real space cell   
*   **graph** (_D3plot.D3plot_) – graph Ewald peaks 3D set of peaks used to index

*Examples*:
> Exp1.D3\_peaks(tollerance=5)\
> Exp1.EwP is defined\
> EWT= Exp1.EwP + Exp2.EwP\



___
#### `EwaldPeaks.create_layer`(_hkl_, _n_, _size\=0.25_, _toll\=0.15_, _mir\=0_, _spg\=None_)[¶](#TEMpcPlot.EwaldPeaks.create_layer "Permalink to this definition")

create a specific layer create a reciprocal space layer

Parameters
*   **hkl** (_str_) – constant index for the hkl plane to plot, format(‘k’)
*   **n** (_float__,_ _int_) – value of hkl
*   **size** (_float_) – intensity scaling \* if positive, scale intensity of each peaks respect the max \* if negative, scale a common value for all peaks
*   **mir** (_bool_) – mirror in respect of n meaning =/-n    
*   **tollerance** (_float_) – exclude from the plot peaks at higher distance    
*   **spg** (_str_) – allows to index the peaks, and check if they are extinted
    
___
#### `EwaldPeaks.load`(_filename_)[¶](#TEMpcPlot.EwaldPeaks.load "Permalink to this definition")

load EwP in python format Example: >>>cr1 = EwaldPeaks.load(‘cr1.ewp’)
___
#### `EwaldPeaks.plot`()[¶](#TEMpcPlot.EwaldPeaks.plot "Permalink to this definition")

open a D3plot graph :ivar ~EwaldPeaks.plot.graph: graph Ewald peaks 3D set of peaks used to index
___
#### `EwaldPeaks.plot_int`()[¶](#TEMpcPlot.EwaldPeaks.plot_int "Permalink to this definition")

Plot instogramm of intensity of the peaks
___
#### `plot_proj_int`(_cell\=True_)[¶](#TEMpcPlot.EwaldPeaks.plot_proj_int "Permalink to this definition")

plot peak presence instogramm as a function of the cell
___
#### `EwaldPeaks.plot_reduce`(_tollerance\=0.1_, _condition\=None_)[¶](#TEMpcPlot.EwaldPeaks.plot_reduce "Permalink to this definition")

plot collapsed reciprocal space plot the position of the peaks in cell coordinatete and all reduced to a single cell. it create a self.reduce attribute containingt he graph
___
#### `EwaldPeaks.refine_angles`(_axes\=None_, _tollerance\=0.1_, _zero\_tol\=0.1_)[¶](#TEMpcPlot.EwaldPeaks.refine_angles "Permalink to this definition")

refine reciprocal cell basis refine the reciprocal cell basis in respect to data that are indexed in the tollerance range.
___
#### `EwaldPeaks.refine_axang`(_axes\=None_, _tollerance\=0.1_, _zero\_tol\=0.1_)[¶](#TEMpcPlot.EwaldPeaks.refine_axang "Permalink to this definition")

refine reciprocal cell basis refine the reciprocal cell basis in respect to data that are indexed in the tollerance range.
___
#### `EwaldPeaks.refine_axes`(_axes\=None_, _tollerance\=0.1_)[¶](#TEMpcPlot.EwaldPeaks.refine_axes "Permalink to this definition")

refine reciprocal cell basis refine the reciprocal cell basis in respect to data that are indexed in the tollerance range.
___
#### `EwaldPeaks.save`(_filename_, _dictionary\=False_)[¶](#TEMpcPlot.EwaldPeaks.save "Permalink to this definition")

save EwP
___
#### `EwaldPeaks.set_cell`(_axes\=None_, _axes\_std\=None_, _tollerance\=0.1_, _cond\=None_)[¶](#TEMpcPlot.EwaldPeaks.set_cell "Permalink to this definition")

calculation of the cell effect the calculation to obtain the cell

Parameters

**axis** (_np.array 3__,__3_) – the new reciprocal basis to be used in the format if axis is not inoput the programm seach if a new basis has been defined graphically
axes format: np.array(\[\
\[a1, b1, c1\],\
\[a2, b2, c2\],\
\[a3, b3, c3\]\])



Variables

*   **self.rMT** (_np.array_) – reciprocal metric tensor  
*   **self.cell** (_dict_) – a dictionary witht the value of real space cell
*   **self.rMT** – reciprocal metric tensor
*   **self.cell** – a dictionary witht the value of real space cell
    
* * *