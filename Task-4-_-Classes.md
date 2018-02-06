Time to freshen up our knowledge of Python classes and of class inheritance.

## Houses and Rooms
In a module called `task4`, create a class called `House`. A `House` contains a `set` of `Room` objects. 

There are 3 distinct types of `Room`s:
* A `RectangleRoom` has a floor like a rectangle. It has a `length`, a `width` and a `height`. All in meters.
* A `CircleRoom` has a floor like a circle. It has a `radius` and a `height`.
* A `TriangleRoom` has a floor like an [**equilateral** triangle](https://en.wikipedia.org/wiki/Equilateral_triangle) (Hebrew: משןלש שווה צלעות). It has a `side-length` and a `height`.

![Diagram of the 3 room types](https://raw.githubusercontent.com/wiki/urig/python-exercise/images/task4_rooms.png)

## Calculating House Volume
In this exercise you are expected to calculate the metric volume of a `House` instance. You will need to implement a class method in `House`, called `calculate_volume()`. In the method you will need to:
1. Iterate over all the rooms in `house`
2. Calculate each room's volume
3. Sum them up
4. and return the result.

To calculate the volume of a room you must multiply its `height` by the area of its floor.

Here is how to calculate the area of the floor for each type of `Room`:

* `RectangleRoom` Floor Area = length times width
* `CircleRoom` Floor Area = Π times `radius` squared ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/1fe8294643dfc9f5e4a26825446a26cf03e00348)
* `TriangleRoom` Floor Area = The root of 3, divided by 4 times the `side-length` squared: ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/b51ff1ef6bc656c9e7fc9cf18099371c30f32d1d)

## Submission
Your submission is a Python module called `task4`. The module must contain a class called `House`. The class must contain:

1. A constructor ([__init__ method](https://docs.python.org/3/reference/datamodel.html#object.__init__)) that accepts a `set` of `Room` objects.
2. The method `calculate_volume()` as described above.

*Tip:* You're encouraged to read through the [[Unit Tests]] for this task as they will give you a feel for how your method will be used. They will also be a powerful tool for verifying that your code work correctly.