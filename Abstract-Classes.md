The concept of abstraction in Java is storing data in ways that are hidden to users of the program. You may be aware of the primitive data types: int, char, long, double, etc. However, String is not a primitive data type, because whenever you make a String, Java creates a hidden object out of the String class. You can call methods from your String variable. Because the inner workings of String is hidden to you and users of the program, String is an abstract data class.

Whenever you create a variable that is not of a primitive data type, you are using an abstract data class. 

***

Abstract classes are basically template classes that a programmer can design. You cannot make an object from this class. However, you can make subclasses that extend this class. This is beneficial for classes that share many methods but override each method.

The **_abstract_** keyword is used to make abstract classes and methods in those classes. Methods that are abstract must be implemented in subclasses that extend the class. 

    abstract class Example {
        protected int num;
        public Example (int n) {
            num = n;
        }
        public abstract void aMethod(); // empty, to be implemented in subclasses
        public void aMethod2() {
            // normal methods can be implemented in this class
            // you may choose to override them in subclasses or not
        }
    }
    class ScholarlyExample extends Example {
        protected String intellectualSentence;
        public ScholarlyExample(int n, String iS) {
            super(n); // do the same operations as the constructor of superclass, Example
            intellectualSentence = iS;
        }
        public void aMethod() {
            System.out.println("This Example is very intellectual because "+intellectualSentence);
        }
    }