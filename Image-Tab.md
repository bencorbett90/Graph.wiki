![Image Tab](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/Image%20tab.JPG)

##Image Table
![Image Table](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/image%20table.JPG)

The image table is almost identical to the trace table except that since only one image can be shown at once there is no 'show' button or appearance button.

##Image Data
![Image Data](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/image%20data.JPG)

The image data table is where you can edit the slice that the current image displays. It is almost identical to the trace data table. Using the drop down lists at the top you select the dataset and dependent variable that you want to plot. Then you must select at least two independent variables to plot on the x and y axis. If you want you can select a third independent variable to use as the time or t axis. If have a variable assigned to the t axis then you can turn the 2D slice into a 3D slice displayed as a video. There is also the c or color axis, this is hardly ever useful. It is used if you have data that is stored as a RGB values and you want to color the data using these values instead of a gradient.

Once you've selected the dependent variable and the independent variables that you want to plot it against you can fine tune the slice by using the table much like for the trace data table.

##Isocurves
![Isocurves](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/isocurves.JPG)

If you so desire you can have Graph draw isocurves or level curves on the current image. These are surfaces of constant height. You adjust the height that each level curve is drawn at as well as it's color and width. Furthermore if you want to can use the gradient to set the color for all isocurves based on their relative heights. Isocurves can be very informative, but they are also very computationally expensive. If you want to be able to vary the currently displayed data in a responsive manner it is recommended to turn off isocurves, this includes when you animate the image along the t axis. Luckily it is very easy to turn isocurves on and off by simply clicking the button in the top left. Below is an image before isocurves, the same image with a blue curve at z=5, a black curve at z=10, and a yellow curve at z=15.
![before isocurves](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/before%20isocurves.JPG)

![with isocurves](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/with%20isocurves.JPG)

![isocurve zoom](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/isocurve%20zoom.JPG)

##Gutter
![Image Gutter](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/image%20gutter.JPG)

The image gutter is almost identical to the trace gutter, except that it also includes a spin boxes for the t axis as well as the range of the color gradient. Additionally it has two buttons for x and y slices of the image.

##Image slices
![Image slice](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/image%20slicing.JPG)

By clicking on either of the slice buttons on the gutter bar you can immediately view a 1D slice through the displayed image. If you choose x-slice then a horizontal bar will appear over the image that you can drag to change the y coordinate of the slice. A plot will then pop up below the image that will display the 1D slice. If you choose a y-slice then it would be a vertical bar and the plot would appear to the right of the image. The plot will update as the bar is moved or as the image changes. Furthermore the axis of the plot are linked to the axis of the image, so the slice plot will always perfectly match up with the image plot. In addition any plotted isocurves will show up as horizontal bars in the slice plot. You can resize the slice plot by dragging on its borders.

##Gradient
![Image gradient](https://github.com/bencorbett90/Graph/blob/master/graph/Pictures/image%20gradient.JPG)

The gradient is the heart of the image tab. It allows you to change the color map that determines how each point gets assigned a color. The left part of the gradient displays a histogram of the number of points at each z-value. The blue region represents the range of the color map, which you can change by dragging the bars or with the spin boxes in the gutter. You can right click on the color bar itself to select from a range of preset color maps, or you can define your own by clicking just left of the bar to add a pointer. Double click on a pointer to select its color and drag it to change its position. The menu button allows you to either export the image or to open an image manipulation menu. The ROI button generates a region of interest that is used with the image manipulation menu.

##Animation

As mentioned earlier you can animate the image over some t axis if want. If you do so, then a slider will pop up below the image that specifies your position along the t axis. You can move the slider to move along the t axis. Furthermore you can press spacebar to move along the t axis at a constant rate. You can also do this using the arrow keys. Using the t axis to animate the image will be substantially faster than using the spin box in the Image Data table.

##Copying and Pasting

Pasting an image into an image tab is pretty straight forward, but it's slightly more complicated if you're pasting a trace into an image tab. If the trace's dependent parameter doesn't have at least two independent parameters nothing happens since you can't create an image from 1D data. Otherwise the independent parameter of the trace is put on the x axis of the image and the y axis is chosen arbitrarily.