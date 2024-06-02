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