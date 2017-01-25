This tutorial presents some of the commonly used algorithms and techniques for solving string problems.

###Hashing
The most basic problem encountered to any coder is the string search problem. Here we are supposed to find the occurrence of a pattern in big text document. In this section we will discuss the technique of hashing to solve this problem.

The underlying principle behind this approach is to compare hash values, hash values are integers, of the pattern with all the substrings of the text rather than comparing the substring with the pattern character by character. If the hash of the both the pattern and substring are equal we can actually compare them. If the hash function is good, less collision and even distribution, we can avoid a lot useless comparisons. But this involves calculating hash for every substring of the text.

Suppose the length of the pattern is m and length of text is n. For calculating hash of every substring of length m we need to calculate hash of (n - m) substrings. To avoid this we can make use of a special hash function called rolling hash function. The hash function helps in getting the hash value of the new string from the previous substring using only O(1), constant, operation.

Let's see how this can be done: If the total number of characters in a character-set is 9, we can use integers to uniquely determine each string. Each character can be given values from 1 to 9 and position can then be determined by the 10th factor. 

For example: 
	
	[b = 1, c = 2, d = 3, e = 4, f = 5, g = 6, h = 7, i = 8, j = 9] 
	str = "bdfg" 
	hash(str) = 1356

But in reality the numbers of characters in not limited to 10. In such case to make the hash value fit in the integer range we can take mod of the hash value with a big prime number.

	d = number of characters in the character-set
	p = a large prime number

For calculating the hash value of the string str
	
	int hash_pattern = 0; 
	for(int i = 0; i < m; i ++){
		hash_pattern *= d; 
		hash_pattern += str[i]
		hash_pattern %= p;
	}

In the above code we calculated hash value for a string of length m. 
	
	hash(str(l, r)) = V
	hash(str(l + 1, r + 1)) = (d * (V - str[l] * pow(d, m - 1)) + str[r + 1]) % p
	
	we can pre-calculate pow(d, m - 1)
	h = pow(d, m - 1)

	hash(str(l + 1, r + 1)) = (d * (V - str[l] * h) + str[r + 1]) % p

The reason we call it rolling hash is because we are calculating the hash value of the new string, str(l + 1, r + 1), from str(l, r). It is almost like we shifted a window of size r - l + 1  by l. Therefore we can see that we can calculate the value of hash of all the substrings of a particular length in O(n). 

So in essence we calculate hash of each substring of length m and compare it with the hash value of the pattern. If the hash values are equal we compare the actual string otherwise there is no need to compare.

	TODO: Sample Code;


###Z Function
