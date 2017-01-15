It is basically a pattern to decompose a problem in smaller parts which can be easily solved. Here the size of decomposition is equal to sqrt(n), where n is the size of the input. 

Let us understand this with the help of an example: 
input = [1, 2, 3, 4, 5, 6, 7]

And we have a list of functions like: Max, Min, etc,. Let's denote the functions by f(x, y) where x and y are the indices of the input array.

	y = f(x, y)

##Naive Method: 

Query: f(i, j)

We can iterate from index i to j to find the value. 
	
	// We should initialize the value of the result with some good sentinel value.
	int result = input[i];
	for(int a = i; a <= j; a ++){
		result = f(input[a], result);
	}

Time Complexity: O(n)

There are many ways we can improve the query time. The fundamental idea behind is to percompute the results of the different segments of the input array. The size of the segment and overlap between different segments ultimately contributes to the final space and time complextiy.

##Square Root Decomposition:

Here we divide the input into segments equal to sqrt(n) and there are sqrt(n) segments where n is the size of the input.

Applying Square Root Decomposition to the above input example: 
	n = 7
	d = sqrt(n) = 2 (floor)

After dividing the input into d segments of size d we have the following result: 
	
	lookup[i] = the value of the function for indices i to i + d
	lookup[1] = Min(input[1], input[2], input[3])
	lookup[2] = Min(input[4], input[5], input[6])
	.
	.
	lookup[n] = Min(input[n - 2], input[n - 1], input[n])

Generally we can say: 
	
	Min(i, j) = Min(lookup[i], lookup[i + 1], lookup[i + 2], ..., lookup[i + k]])
	where i + k + d < j

If j - i < d, then we can go through all the elements in the range to find the Min value, O(d).
If (j - i) == n, then we have to go through at most d segments. 

There is a caveat for the boundary segments. 

For example: 
	Query = Min(3, 7)

In this case the first segment, lookup[1], contains two extra elements, input[1] and input[2], and therefore cannot be used. To counter this problem we ignore the first segment and go thourgh all the elements in the input from i to (floor(i / d) * d + d). The same can be said about the end segment when j does not align completely with the ending segments.

	Query = Min(i, j)
	
	Starting Segment = (floor(i / d) * d)  == i ? floor(i / d) : floor(i / d) + 1
	He we have ignored the segment, lookup[floor(i / d)], if if contains elements less than i.


	Last Segment = (floor(j / d) * d + d) == j ? floor(j / d) : floor(j / d) - 1
	Ignore the last segment if it contains greater than j.


Space Complexity: O(sqrt n)
Query Time Complexity: O(sqrt n) + 2 * O(sqrt n) = O(sqrt n)
