### _class_ TEMpcPlot.SeqIm(_filenames_, _filesangle\=None_, _\*args_, _\*\*kwords_)[¶](#TEMpcPlot.SeqIm "Permalink to this definition") <a name="SeqIm"></a>

sequence of images

this class is supposed to use a sequence of image. each element of the class is an image

***Parameters***
*   **filenames** (_list_) – list string describing the exception.   
*   **filesangle** (_str_) – Human readable file with angles
    

***Attributes***
*   **EwP** ([_TEMpcPlot.EwaldPeaks_](#EwP)) – Ewald peaks 3D set of peaks   
*   **rot\_vect** (_list_) – list of Rotation vector for each image   
*   **scale** (_list_) – scale(magnification) of the images
*   **ima** (_TEMpcPlot.Mimage_) – current image of the sequence
    
___
#### `SeqIm.D3_peaks`(_tollerance\=15_)[¶](#TEMpcPlot.SeqIm.D3_peaks "Permalink to this definition")

sum and correct the peaks of all images :param tollerance () = pixel tollerance to determine if a peak: in two images is the same peak.
___
#### `SeqIm.find_peaks`(_rad\_c\=1.5_, _tr\_c\=0.02_, _dist\=None_, _symf\=None_)[¶](#TEMpcPlot.SeqIm.find_peaks "Permalink to this definition")

findf the peak allows to search again the peaks in all the image witht the same parameter

***Parameters***
*   **tr\_c** (_float_) – total range coefficent the minimal intensity of the peak should be at list tr\_c\*self.ima.max()  
*   **rad\_c** (_float_) – coefficent in respect of the center radious peaks should be separate from at list self.rad\*rad\_c
*   **dist** – (float): maximum distance in pixel  

***Examples***
> Exp1.find\_peaks()

___
#### `SeqIm.help`()[¶](#TEMpcPlot.SeqIm.help "Permalink to this definition")

print class help
___
####  `SeqIm.load`(_filename_)[¶](#TEMpcPlot.SeqIm.load "Permalink to this definition")

load a saved project it is necessary that images remain in the same relative position :param filename: filename to open :type filename: str

Examples

\>>> exp1 \= SeqIm.load('exp1.sqm')
___
####  `SeqIm.plot`(_log\=False_, _fig\=None_, _ax\=None_, _tool\_b\=None_, _\*args_, _\*\*kwds_)[¶](#TEMpcPlot.SeqIm.plot "Permalink to this definition")

plot the images of the sequences with peaks

Parameters

*   **log** (_Bool_) – plot logaritm of intyensity
    
*   **anf keyworg directly of matplotlib plot** (_aargs_) –
    

***Examples***
> Exp1.plot(log\=True)
> Exp1.plot(True)
> Exp1.plot(1)
> Exp1.plot(0)
> Exp1.plot(vmin \= 10, )
___
#### `SeqIm.plot_cal`(_axes_, _log\=False_, _\*args_, _\*\*kwds_)[¶](#TEMpcPlot.SeqIm.plot_cal "Permalink to this definition")

plot the images of the sequences with peaks

Parameters

*   **base for reciprocal space as** (_axes_) – one defined in EwP
    
*   **log** (_Bool_) – plot logaritm of intyensity
    
*   **anf keyworg directly of matplotlib plot** (_aargs_) –
    

Examples

\>>> Exp1.plot(Exp1.EwP.axes, log\=True)
\>>> Exp1.plot(Exp1.EwP.axes)
___
####  `SeqIm.save`(_filesave_)[¶](#TEMpcPlot.SeqIm.save "Permalink to this definition")

> save the project to open later formats available: None: pickel format good for python

***Parameters***
**filename** (_str_) – filename to save

***Examples***
> Exp1.save('exp1')

