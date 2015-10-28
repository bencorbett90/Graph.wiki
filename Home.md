#Welcome to the Graph wiki!
![front image](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/front%20image.JPG)
This wiki will go over how to install and use Graph effectively. Graph presents a tabbed interface to data visualization. There are currently two types of tabs, one that displays 1D slices of a dataset and another that displays 2D slices. They both have a fair amount in common, and this page will explain features present in both. For a more detailed description of the unique features of the tabs see their respective Wiki pages.

##Installation
To run graph you must have the following installed:
* Anaconda Python 2.7     https://www.continuum.io/downloads
* PyQtGraph     http://www.pyqtgraph.org/

This should do it unless you want to run Graph as as a remote server in which case you'll also need PyLabRad which can be found at https://github.com/labrad/pylabrad, and the Twisted python library which can be obtained using pip.

Now simply clone the repository and execute the command `python graph/graph.py` to fire up the program.

##Opening a file
Graph is capable of opening HDF5 files, to do so use the 'File' menu bar. An OS file browser should pop up and select one or more properly formatted HDF5 files. After doing so a file will appear in the upper left corner. You can click on the file to reveal all of it's dependent variables, and you can click on each dependent variable to show it's independent variables and their dimensions.

![Dataset example](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/dataset%20example.JPG)

When you want to create a new plot you have two options. You can either right click on an dependent or independent parameter of a dataset and the program will create a plot for you, or you can click on either the 'Create New Trace' or 'Create New Image' button and fill in the parameters yourself. If you right click on a dependent parameter it will plot that parameter versus its first independent parameter.

##Menu bar and shortcuts
The are all options that can be accessed in the menu bar, but also have shortcuts.
* 'Ctr+O' - Open a new file
* 'Ctr+T' - Open a new Trace Tab
* 'Ctr+I' - Open a new Image Tab
* 'Alt+Z' - Zoom to the currently selected plot
* 'Ctr+X' - Cut the currently selected plot
* 'Ctr+C' - Copy the currently selected plot
* 'Ctr+V' - Paste the currently selected plot

You can also hide the sidebar and gutter via the view menu. If you wish to adjust their size instead of hide either completely you can grab their boundary and slide it.

You can also create a new tab by using the drop down list in the upper right corner.