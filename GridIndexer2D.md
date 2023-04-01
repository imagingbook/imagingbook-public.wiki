Two-dimensional Images in Java/ImageJ are typically stored as 1D arrays of pixels arranged in row-major order,
i.e., pixels in a horizontal line are stored next to each other. 
The purpose of `GridIndexer2D` is to perform the transformation between 2D image coordinates and indexes into the associated 1D
pixel array. 
This is trivial as long as the specified pixel coordinates are inside the underlying image: given
the width ($w$) and height ($h$) of the image, the 1D pixel index for some position $(u,v)$ is

$$i = w \cdot v + u$$


But what 

Instances of this class do not hold any image data themselves, they just perform the indexing task. 
This is used, for example, inside class `PixelPack`, which serves as a universal image container.



```java
ImageProcessor ip = ... // any image
GenericFilter filter = new TschumperleDericheFilter();
try (ProgressMonitor m = new ProgressBarMonitor(filter)) {
    filter.applyTo(ip);
}
```