Hi everyone.
In this page I'm gonna show you how to quickly plot static and dynamic data using a PieChart.
A few definitions:
- *static data*: data that do not change over time. This kind of data are represented by generic data files, .CSV files, and hard coded constant data structures  
- *dynamic data*: data that change their values or structure over time, depending on different conditions. This kind of data are represented by arrays, pools, vectors that change their values or structures.

Let's go straight to the point and let's begin with our instructions.
_Let's assume that the plugins has already been installed and activated properly..._

## Setup the scene
We are going to work with a `PieChart`, which is a Control type of Chart. So we are going to need a Control scene setup.  
1. Set a Control node (or whatever inheriting Control node you like) as the root
![1](https://github.com/fenix-hub/godot-engine.easy-charts/blob/dev/imgs/tutorial_piechart_1/godot.windows.opt.tools.64_6zHfYsdxVr.png)
2. Instance a PieChart using the "link" button in the top left
![](https://github.com/fenix-hub/godot-engine.easy-charts/blob/dev/imgs/tutorial_piechart_1/.png)
![](https://github.com/fenix-hub/godot-engine.easy-charts/blob/dev/imgs/tutorial_piechart_1/.png)
3. Click on the PieChart node you just added and inspect each property on the right
![](https://github.com/fenix-hub/godot-engine.easy-charts/blob/dev/imgs/tutorial_piechart_1/.png)

## Static Data plotting  
To plot a static chart, we will fetch our data from a .csv file
1. Click on the "folder" button on the right of the field "source"
![](https://github.com/fenix-hub/godot-engine.easy-charts/blob/dev/imgs/tutorial_piechart_1/.png)
2. Look for the "pie.csv" file inside the addon folder (you can copy the path you see in the image)
![](https://github.com/fenix-hub/godot-engine.easy-charts/blob/dev/imgs/tutorial_piechart_1/.png)
3. **change the delimiter to a single comma**, and add change some other values as you like (colors, name, etc.)
![](https://github.com/fenix-hub/godot-engine.easy-charts/blob/dev/imgs/tutorial_piechart_1/.png)
