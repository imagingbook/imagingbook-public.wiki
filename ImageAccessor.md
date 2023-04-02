## Purpose

An **image accessor** is a wrapper around some `ImageProcessor` object that provides unified (read and write) access
to its pixels values. This abstract class defines unified access methods to all 4 types of images available in
ImageJ: 

* `ByteProcessor` (8-bit unsigned integer, scalar-valued), 
* `ShortProcessor` (16-bit signed integer, scalar-valued), 
* `FloatProcessor` (32-bit float, scalar-valued),
* `ColorProcessor` (3x8-bit unsigned integer, vector-valued). 

`ImageAccessor` transfers pixel data for *all* read and write operations as values of type `float[]`, either containing a
*single* element (on scalar-valued images) or multiple elements (for vector-valued pixels, e.g., on color images).
An `ImageAccessor` is always linked to a particular image and duplicates no pixel data.
Upon instantiation, each `ImageAccessor` is also assigned a specific [`OutOfBoundsStrategy`](OutOfBoundsStrategy)
and [`InterpolationMethod`](InterpolationMethod).

## Class Hierarchy

* `ImageAccessor` (abstract)
   * `ScalarAccessor` (abstract)
       * `ByteAccessor`
       * `ShortAccessor`
       * `Floatccessor`
   * `VectorAccessor` (abstract)
       * `RgbAccessor`

## Creation And Usage

A generic `ImageAccessor` is created, e.g., using the static method 
```java
ImageAccessor create(ImageProcessor ip)
```
which returns, depending upon the concrete type of `ip`, returns an instance of
`ByteAccessor`, `ShortAccessor`, `FloatAccessor` or `RgbAccessor`, respectively.
In this case, the default `OutOfBoundsStrategy` and `InterpolationMethod` are
used. Both can be specified explicitly using method
```java
ImageAccessor create(ImageProcessor ip,  OutOfBoundsStrategy obs, InterpolationMethod ipm)
```

### Reading Pixels

Independent of the underlying image type, `ImageAccessor` can read pixels using method
```java
float[] getPix(int u, int v)
```
The returned `float[]` contains a single element for scalar-valued images and multiple elements
for vector-valued images. There is no restriction on the coordinates `u` and `v`; pixels outside
the image are handled according to the specified [OutOfBoundsStrategy](OutOfBoundsStrategy).

Reading pixels is not constrained to integer coordinates. Method
```java
float[] getPix(double x, double y)
```
returns the **interpolated** pixel value for the continuous position `x` and `y`, using the
[InterpolationMethod](InterpolationMethod) specified at creation.


### Writing Pixels

Image pixels can be modified using method
```java
void setPix(int u, int v, float[] val)
```
The supplied `float` array `val` must contain a single element for scalar-valued images or 
3 elements for color images. Writing to coordinates outside the image has no effect and
does not raise an error.


In addition, the accessors for scalar-valued images ({@link ByteAccessor}, {@link ShortAccessor},
{@link FloatAccessor}) provide the methods {@link ScalarAccessor#getVal(int, int)},
{@link ScalarAccessor#getVal(double, double)} and {@link ScalarAccessor#setVal(int, int, float)} to read and write
scalar-valued pixels passed as single {@code float} values. <br> The methods {@link #getPix(double, double)} and
{@link ScalarAccessor#getVal(double, double)} perform interpolation at non-integer coordinates using the specified
{@link InterpolationMethod}.


## See Also

A related concept for providing unified access to images is {@link PixelPack}, which copies all pixel data to
internal {@code float} arrays. In contrast to {@link PixelPack}, {@link ImageAccessor} does not duplicate any data
but reads and writes the original {@link ImageProcessor} pixel data directly.
