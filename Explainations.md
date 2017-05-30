Even if the concept of fractals may seem at first kind of complicated, this is indeed quite simple in this case.
Let's first introduce some notations :
- F : going forward
- l : turning left
- r : turning left
- alpha : angle of rotation (fixed)
- n : number of iterations
- L : length of the line

For example, if we have alpha = 60° and the chain instruction being "FrrFrrF", it would be a triangle.

Then, the code simply replaces all the 'F' in the string by another fixed string like "FlFrrFlF". Repeating this operation will lead to making the Von Koch snowflake.

Easy right ?

Now, the user just have to change the variables alpha, n, and the input strings to create a new fractal.