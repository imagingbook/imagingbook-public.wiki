Two-dimensional Images in Java/ImageJ are typically stored as 1D arrays of pixels arranged in row-major order,
i.e., pixels in a horizontal line are stored next to each other. 
The purpose of `GridIndexer2D` is to perform efficient transformation between 2D image coordinates and indexes
into the associated 1D pixel array, taking care of out-of-bounds pixel coordinates.

## Creating a `GridIndexer2D`

Given an image in the form of an ImageJ `ImageProcessor` object `ip` and some 
`OutOfBoundsStrategy` `obs`, the associated indexer can be created by
```java
GridIndexer2D indexer = GridIndexer2D.create(ip, obs);
```
Possible values for `obs` are `ZeroValues`, `NearestBorder`, `MirrorImage` and `ThrowException`.

Its key method is
```
int getIndex(int u, int v)
```
This is a simple task if the specified pixel coordinates are *inside* the underlying image: for
an image of size $w \times h$, the 1D pixel index for some position $u,v$ is
$i = w \cdot v + u$,
given $0 \leq u < w$ and $0 \leq v < h$.

For positions *outside* the image the result depends on the specified `OutOfBoundsStrategy`,
implemented by the concrete subclasses of `GridIndexer2D`. For coordinates ($u,v$) outside the image bounds,

* `ZeroValueIndexer`: returns index $-1$, indicating that a (predefined) default pixel value should be used;
* `NearestBorderIndexer`: returns the index of the closest pixel on an image border;
* `MirrorImageIndexer`: returns the index of the pixel mirrored at the image border;
* `ExceptionIndexer`: throws an exception.
 

Instances of `GridIndexer2D` do not hold any image data themselves, they just perform the indexing task. 
This is used, for example, inside class `PixelPack`, which serves as a universal image container.



```java
ImageProcessor ip = ... // any image
GenericFilter filter = new TschumperleDericheFilter();
try (ProgressMonitor m = new ProgressBarMonitor(filter)) {
    filter.applyTo(ip);
}
```