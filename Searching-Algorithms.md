# On the search of those algorithms
Searching algorithms are used to find a specific element in a collection of elements. The key is what is inputted to find the element. For  example, if you may want find a Dog object with the breed "Golden retriever", the String "Golden retriever" would be the key.

In Java, there is no element of an array with an index of -1. That's why it's common to return -1 when no element is found. When calling searching algorithms, remember to check if what is returned is -1, because you will get an error for accessing an element at an invalid index!

# Linear search
Linear search is a simple algorithm to implement. It iterates through the elements in a for loop, determining if the element matches with the key. By convention, the index of first element that was found to match the key is returned.

    // Example of linear search
    public int findPlayerByName (String key) {
      for (int i = 0; i < this.players.length; i++) {
         if (this.players[i].getName().equals(key)) {
            return i;
         }
      }
      return -1; // if no player was found, return -1
    }

    // Remember that there is no need to create a variable to save the index
    // This works the same way, but there's unnecessary code
    public int findPlayerByName (String key) {
      int index = -1;
      for (int i = 0; i < this.players.length; i++) {
         if (this.players[i].getName().equals(key)) {
            index = i;
            break;
         }
      }
      return index;
    }

# Binary search