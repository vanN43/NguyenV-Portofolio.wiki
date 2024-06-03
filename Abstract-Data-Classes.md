The concept of abstraction in Java is storing data in ways that are hidden to users of the program. You may be aware of the primitive data types: int, char, long, double, etc. You can create a variable out of any one of these types. However, String is not considered a primitive data type but an abstract data type (ADT). When you make a String variable, Java creates a hidden object out of the String class. You can call methods from your String variable but you cannot from an int, char, or any primitive variable.

      int num = 9; // primitive data type
      String s = "Hi world"; // abstract data type
      int length = s.length(); // calling a method and it equals 8 

Because the inner workings of String is hidden to users of the program, the String class is an abstract data class. Whenever you create a variable that is not of a primitive data type, you are using an abstract data class. That variable you created is considered an object of that class. Here are some terms you should know:

* A field is a variable inside of an object. It can be primitive (int, char...) or not (String, Food, Book)

      class Example {
         // field variables
         private String name;
         private int num;
      }

  * Fields are almost always private so that they are hidden from the user of the program
* A constructor is a pseudo-method that creates an object. You input parameters to a constructor

      class Example {
         // field variables
         private String name;
         private int num;
         
         public Example(String name, int n) { // takes two parameters and sets the field variables to them
            this.name = name;
            num = n;
         }
      }

* getter/setter methods are used to get or modify private variables of an object

      class Example {
         private String name;
         
         public String getName() {
            return name;
         }
         
         public void setName(String newName) {
            name = newName;
         }
      }

