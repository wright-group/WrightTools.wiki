`Data` is the center-most workhorse class in `WrightTools`. Data objects contain data of arbitrary dimensionality. Methods of data are used for data workup and processing.

# Creating Data objects

Data objects are typically not initialized directly. Use the 'from_' methods of data to turn arrays and files originating from different sources into data objects.

```python
#from a JASCO .txt file
filepath = r'your_path\file.txt'
data = wt.data.from_JASCO(filepath)

#from a COLORS .dat file
filepath = r'your_path\file.dat'
data = wt.data.from_COLORS(filepath, xvar = 'w1', yvar = 'w2')

#from many COLORS files 
filepaths = wt.kit.glob_handler('.dat', identifier = 'movie')
data = wt.data.from_COLORS(filepaths, xvar = 'w1', yvar = 'd2', zvar = 'w2')
```

# Data object contents

Data is contained inside of data objects in the `zis` numpy array. This array has indices of `[channel, dimensions...]`. The channel index is always first. If the data only has one channel the first dimension has a length of one. Dimensions come in reverse order, so data with a dimensionality of 3 will have a `zis` with indicies `[channel, zi, yi, xi]`.

Data objects contain their own axes. Axes are instances of the `data.Axis` class. Axes can be accessed in two ways. As a list: `data.axes`, or by name `data.w1`. Consider a data object containing 2D delay data.

```python
filepath = r'my_path\2D delay.dat'
data = wt.data.from_COLORS(filepath, xvar = 'd1', yvar = 'd2')
```

Let's get the axes.

```python
>>> data.axes
[<WrightTools.data.Axis instance at __________>, <WrightTools.data.Axis instance at __________>]

>>> data.axis_names 
['d2', 'd1']

>>> data.axes[0].name, data.axes[0].points
('d1', [-200., -150., -100., -50., 0., 50., 100., 150., 200.])

>>> data.d1.name, data.d1.points
('d1', [-200., -150., -100., -50., 0., 50., 100., 150., 200.])


```



# Data manipulation routines