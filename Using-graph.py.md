## Directions for using graph.py

graph.py file can be used in two ways - to plot 2-D graphs and to plot a heatmap

## graph.py

To visualise 2-D graph, simply type

`python graph.py <filename.h5> <fluid property> <time>`

For example, to plot pressure vs time graph, we write

`python.exe .\graph.py .\minc_15_cells_1500m.h5 pressure time`

Similarly, it can plot simple heatmap for the whole data in h5,

`python graph.py <filename.h5> <fluid property> <time> ShapeValue1 ShapeValue2`

Example, for a h5 file having 45 cells along one direction, we write

`python.exe .\graph.py .\minc_15_cells_1500m.h5 pressure time 1 45`