## Face Portrait Generation
Requires 3 layers as input: 
![image1](https://github.com/kritiksoman/tmp/blob/master/facegen.png)<br>
[1] Image Layer containing only the portrait. <br>
[2] Original Mask Layer obtained by using faceparse on the image layer. <br>
[3] Modified Mask Layer obtained by duplicating the original mask layer and modifying it using paintbrush tool. <br>

## Image Super-resolution
Requires the factor by which the image is to be enlarged as input.<br>
![image1](https://github.com/kritiksoman/tmp/blob/master/super-resolution.png)<br>

## K-means Clustering
Requires 3 inputs:<br>
![image1](https://github.com/kritiksoman/tmp/blob/master/kmeans.png)<br>
[1] Image Layer. <br>
[2] Number of clusters/colors in output. <br>
[3] Use position: if (x,y) coordinates should be used as features for clustering. <br>

## Deep Image Matting
Requires 2 layers as input: 
![image1](https://github.com/kritiksoman/tmp/blob/master/deepmatting.png)<br>
[1] Image Layer <br>
[2] Trimap Layer: Use RGB as [128,128,128] for boundaries, [255,255,255] for object and [0,0,0] for background. <br>
Example: <br>
![image1](https://github.com/kritiksoman/tmp/blob/master/trimap.png)<br>

## Deep Image Coloring
The image should be greyscale but the image mode should be RGB. This can be done from Image->Mode->RGB... <br>
Requires 2 layers as input:
![image1](https://github.com/kritiksoman/tmp/blob/master/deepcolor.png)<br>
[1] Image Layer <br>
[2] Color Mask Layer: A transparent RGB layer (with alpha channel) that contains (local points) dots of size 6 pixels specifying which color should be present at which location.<br>
Example: <br>
![image1](https://github.com/kritiksoman/tmp/blob/master/colormask.png)<br>
If the image and color mask layers are set to the same layer containing the image, the local points network will still give prediction. So the color mask layer is optional.