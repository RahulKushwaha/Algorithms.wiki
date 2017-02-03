##Line

###Equation of a line
    
    Ax + By + c = 0

Given: (x1, y1), (x2, y2)
    
    A = y2 - y1
    B = x1 - x2
    C = A * x1 + B * y1


###Intersection of Lines

    A1x + B1y + C1 = 0
    A2X + B2y + C2 = 0

Quick Insight: 
We know that the above equations can also be treated as Vector Equations, C being the intercept which measures the perpendicular distance from the origin. If we take the determinant of the equations, it will tell us number of independent dimensions in the system. Determinant of 0 will mean the systems of equations at hand have only one independent diemension which means one vector is parallel to the other. Parallel vectors will mean lines are parallel or collinear(which is just another way of stating if the lines are parallel).

    det = A1 * B2 - B1 * A2
    Point of intersection: 
    x = (C2 * B1 - C1 * B1) / det
    y = (C1 * A2 - A1 * C2) / det

With real numbers we need to be careful about float division and equality.

###Intersection of Line Segments
We can find the equations of the lines corresponding to the line segments. Find the point of intersection of lines and test whether that points lies on both the lines or not.


###Check if Line Segments Intersect (Method 2)
Orientation: Let us define three points on a plane, (A, B, C), and connect them. Now if we take out right hand, point our fingers towards the line AB(line segment from A to B) and curl our fingers towards BC, then the direction in which you curl your fingers gives the Orientation. It can be clockwise or counter clockwise. Another point to note is that the direction of the thumb can also be used just like it is used in Vector Cross Product.

    long inline orientation(pair<long, long>& a, pair<long, long>& b, pair<long, long>& c) {
        // Positive: Clockwise
        // Negative: Counter Clockwise
        // Zero: Collinear Points
        return (b.second - a.second) * (c.first - b.first) -
               (c.second - b.second) * (b.first - a.first);
    }


###Check if a point is inside a Triangle
It should be noted that the Orientation of the triangle can be positive or negative(if we treat the sides of the triangle as vectors). Take the three points that define the Triangle and use the above formula to calculate it. If the Orientation of a triangle is negative we can make it positive by swapping the order of the last two vertices or vice versa.

Therefore to check where a point lies inside a triangle or not we can first make the Orientation of the triangle to be positive and then the given point will lie inside the triangle if the Orientation of that point is positive with the all the edges. 

    Points A, B, C define the triangle and D is the given point
    if Orientation(A, B, D) >= 0 && Orientation(B, C, D) >=0 && 
       Orientation(C, A, D) >= 0
       then the given point D lies inside the triangle.

If we remove the equality above then we will be dealing with the points which are strictly inside the triangle(points on the edge will not be considered as inside the triangle).
##Convex Polygon:
A convex polygon is a polygon in which the orientation of any three consecutive points clockwise or counter-clockwise will be non-negative or non-positive respectively(negative if thumb points down and positive if thumb points up).

###Convex Set:
A set of points is a Convex set if taken two points in the set, all the points on the line segment are in the set itself.

###Area

###Convex Hull
Given a set of points X, a convex hull is the smallest convex set that contains X.

####Graham Scan
Before going straight in the algorithm it is important to note that points on the extreme left, right, top and bottom will be the part of Convex Hull. 

	Take a point at extreme left-bottom
	Swap this point with the first point.
	Sort all the points except the first one. 
		Compare function calculates the orientation of two points
		wrt first point. The first point is also called the pivot.

		For points which are collinear sort them in non-increasing
		order.

	Make an empty output vector. Store the first two points in the 
	output vector. 

	Iterate through all the points calculating the orientation of 
	the current point with the last two points in the output. 
		Orientation < 0
			Add the current point at the end of the output.
		Orientation >= 0
			While Orientation >=0 keep removing the last
			point from the output(keep a check if the 
			number of points in the output > 2).

			Add the current point at the end of the output.
