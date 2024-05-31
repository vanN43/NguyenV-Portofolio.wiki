# On the search of those algorithms
Searching algorithms are used to find a specific element in a collection of elements. The key is what is inputted to find the element. For  example, if you may want find a Dog object with the breed "Golden retriever", the String "Golden retriever" would be the key.

In Java, there is no element of an array with an index of -1. That's why it's common to return -1 when no element is found. When calling searching algorithms, remember to check if what is returned is -1, because you will get an error for accessing an element at an invalid index!

# Linear search
Linear search is a simple algorithm to implement. It iterates through the elements in a for loop, determining if the element matches with the key. By convention, the index of first element that was found to match the key is returned.

	// Example of linear search
	public int findInArr(int key) {
		for (int i = 0; i < arr.length; i++) {
			if (arr[i] == key) {
				return i;
			}
		}
		return -1; // if no element was found, return -1
	}

	// Remember that there is no need to create a variable to save the index
	// This works the same way, but there's unnecessary code
	public int findInArr(int key) {
		int index = -1;
		for (int i = 0; i < arr.length; i++) {
			if (arr[i] == key) {
				index = i;
				break;
			}
		}
		return index;
	}

# Binary search
Binary search does not iterate through every element in the array. Instead it divides the space inside the array that is searching in. An important thing about binary search is that it requires the list to be sorted.

For example, take a list of integers sorted in ascending order. It determines the element at the middle of the array, or around the middle. It compares the element with the key. If the element matches the key, we return its index. If the element is less than the key, that means all the elements to the left of that element are also less than the key and can be disregarded. We can disregarded the right half of the array if the element is more than the key. 

Then we find the element at the middle of the space in the array that is not ignored. Each time we do this, the lowest/minimum index and highest/maximum index of the space being searched is halved. When there is no elements left to compare, we return -1.

	public int findInArr (int key) {
		int left = 0; 
		int right = arr.length - 1;
                // the variables left and right are the same as the lowest and highest indexes respectively

		while (left <= right) { // while the remaining searching space is not zero
			int mid = left + (right - left) / 2;
			if (arr[mid] < key) {
				right = mid - 1; // discard upper half and mid
			} else if (arr[mid] > key) {
				left = mid + 1; // discard lower half and mid
			} else {
				return mid; // the element at mid matches the key, so return it
			}
		}
		return -1;
	}

A demonstration of binary search, courtesy of brilliant.org

![](https://d18l82el6cdm1i.cloudfront.net/uploads/bePceUMnSG-binary_search_gif.gif)