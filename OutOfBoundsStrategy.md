## Purpose

The enum type `OutOfBoundsStrategy` defines the following options for handling 
pixel coordinates that are outside the image:

* `DefaultValue`: Replace out-of-bound image pixels by some default value.
* `NearestBorder`: Replace out-of-bound image pixels with the nearest border pixel.
* `MirrorImage`: Replicate the image by mirroring at its borders.
* `PeriodicImage`: Replicate the image by periodic repetition.
* `ThrowException`: Throw an exception when out-of-boundary coordinates are accessed.

## See Also

* [`GridIndexer2D`](GridIndexer2D)
* [`ImageAccessor`](ImageAccessor)