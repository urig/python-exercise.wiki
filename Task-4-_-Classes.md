Time to freshen up our knowledge of Python classes.

In a module called `task4`, create a class called `House`. A `House` contains a `set` of objects representing rooms. 

There are 3 types of rooms:
* A `RectangleRoom` has a floor like a rectangle. It has a `length`, a `width` and a `height`. All in meters.
* A `CircleRoom` has a floor like a circle. It has a `radius` and a `height`.
* A `TriangleRoom` has a floor like an equilateral triangle. It has a `side-length` and a `height`.

In this exercise you are expected to calculate the metric volume of a `House` instance. You will need to implement a class method in `House`, called `get_volume()`. In the method you will need to:
1. Iterate over all the rooms in the `House`
2. Calculate each room's volume
3. Sum them up
4. and return the result.

To calculate the volume of a room you must multiply its `height` by the area of its floor:
* `RectangleRoom` - area = length times width
* `CircleRoom` - area = Π times `radius` squared (Πr^2^   ^(2))
* `RectangleRoom` - area = The root of 3, divided by 4 times the side-length squared:

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/b51ff1ef6bc656c9e7fc9cf18099371c30f32d1d)