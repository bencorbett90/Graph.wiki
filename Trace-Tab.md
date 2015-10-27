![Trace Tab overview](https://github.com/bencorbett90/Pictures/blob/master/Graph%20Wiki%20Photos/Trace%20Tab%20overview.JPG)

##Trace Table
![Trace Table](https://github.com/bencorbett90/Pictures/blob/master/Graph%20Wiki%20Photos/trace%20table.JPG)

The trace table shows a list of the current traces, the currently selected trace is highlighted in teal. The selected trace whose data you are able to change in the 'Trace Data' table and whose appearance you are able to change in the 'Trace Appearance' table. Furthermore the selected trace is the trace that you zoom to upon the 'Zoom to' action under the 'Current Plot' menu bar. If you want to change the currently selected trace simply click on a new trace in the 'Trace Table' or click near the trace on the plot.

Each trace currently has five attributes displayed in the trace table. 
* It's name which you can click on to change, which shows up on the legend.
* A 'Show' button which either adds or removes the trace from the plot.
* An update button which updates the trace if the datastore server updates the trace's data.
* An appearance button that currently does nothing.
* A button to delete the trace.

##Trace Data
![Trace Data](https://github.com/bencorbett90/Pictures/blob/master/Graph%20Wiki%20Photos/trace%20data.JPG)

The trace data table allows you to edit the slice that the currently selected trace displays. The three drop down lists at the top allow you to specify the dataset, the independent variable and the dependent variable that you want to plot. The table below allows you to fine-tune the slice. The first column is the name of each independent variable, the second is the range over which the slice is taken, and the final column is the value of the parameter at the end points of the slice. The first row will always be the independent parameter being plotted and therefore you can select a range of values. All other parameters only allow a single index. The program is very responsive and you can slice through multiple gigabytes of data and the plot will update as you vary the slice.

##Trace Appearance
![Trace Appearance](https://github.com/bencorbett90/Pictures/blob/master/Graph%20Wiki%20Photos/trace%20appearance.JPG)

The trace appearance table allows you to edit the appearance of the currently selected trace. You can choose whether to display the current trace's points, curve between the points, fill below the curve, or any combination of the three. You can also edit the point's color and size, as well as outline and outline size. Furthermore you can change the shape of the points and even change whether they scale with the plot or are a constant size (px mode). You can also change the size and color of the curve, as well as the size and color of the shadow curve (the second curve behind the first). You can also choose the color of the fill as well as the vertical extent of the fill.

##Gutter
![Trace Gutter](https://github.com/bencorbett90/Pictures/blob/master/Graph%20Wiki%20Photos/trace%20gutter.JPG)

The gutter allows you to control the appearance of the entire plot. You can adjust the range manually or you can use the auto scale buttons to automatically scale either axis to show all traces. You can change the background color as well as the color of the grid. Furthermore you can switch to log axis though be careful with negative values. You can also toggle the legend on and off, as well as locking the view ratio which is a handy feature that locks the scale of the x and y axis at 1:1.

##Copying and Pasting
Pasting a trace into a trace tab does what you would expect it to do, but pasting an image into a trace tab is slightly more complicated. If you paste an image into a trace tab it will plot the dependent variable of the image versus the dependent variable on the x axis of the image.