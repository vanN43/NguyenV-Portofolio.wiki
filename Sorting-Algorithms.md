A sorting algorithm rearranges a collection of elements so that the elements are in a specified order. For example, an array of integers can be sorted from lowest to highest (ascending order) with the smallest number being given the smallest index and the largest number being given the greatest index.

Sorting algorithms that are "in-place" sort arrays without making copies of them. They sort in the exact memory location of the array. For in-place algorithms, it is useful to have swap method that swaps two elements in an array.

      private void swap (int[] arr, int i, int j) {
         int temp = arr[j];
         arr[j] = arr[i];
         arr[i] = temp;
      }

Here are some sorting algorithms you can learn about. We will be teaching you two of them.
* Bubble sort
* Insertion sort
* Selection sort
* Gnome sort
* Merge sort

# Bubble Sort
This sorting algorithm works by comparing adjacent elements and swapping them if they are out of order. In the case of ascending order, bubble sort would shift the greatest integer by swapping it with elements to the right of it until the greatest integer is at the end of the array.  It then goes back to start to do the same thing again with the next greatest integer. It keeps swapping until every element is in the right order.

      public void bubbleSort(int arr[]) {
         int n = arr.length;
         boolean swapped = false;
         boolean sorted = false;
         while (!sorted) {
            for (int i = 1; i < n; i++) {
               if (arr[i - 1] > arr[i]) { // compare two adjacent elements
                  swap(arr, i - 1, i);
                  swapped = true;
               }
            }
            if (swapped)
               swapped = false;
            else
               sorted = true; // array is sorted if nothing was swapped one time around
         }
      }

A visual of the bubbling that occurs in bubble sort is down below. Courtesy of Wikimedia commons

***

![](https://upload.wikimedia.org/wikipedia/commons/5/54/Sorting_bubblesort_anim.gif)

# Selection Sort
This sorting algorithm separates the array into a sorted section and an unsorted section. It gets elements in the unsorted section and puts them where they should be in the sorted section. In the case of ascending order, it keeps finding the smallest element in the unsorted section and adds it to the end of the sorted section. Selection sort does less swapping than bubble sort as it does not swap adjacent elements.

      public void selectionSort(int arr[]) {
         int n = arr.length;
         for (int j = 0; j < n; j++) { // j is also the size of the sorted section, expanding
            int indexOfSmallest = j;
            // find the smallest in the unsorted section
            for (int i = j + 1; i < n; i++) {
               if (arr[i] < arr[indexOfSmallest]) {
                  indexOfSmallest = i;
               }
            }
            swap(arr, j, indexOfSmallest); // add the smallest to the sorted section
         }
      }

A visual of selection sort selecting down below, courtesy of Wikimedia commons.

***

![](https://upload.wikimedia.org/wikipedia/commons/3/3e/Sorting_selection_sort_anim.gif)
