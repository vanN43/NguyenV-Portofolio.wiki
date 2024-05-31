# Abstraction is an art, and a full-fledged Java procedure, too
There exists abstract classes in Java. You cannot make an object from this class. However, you can make subclasses that extend this class. An abstract class can be used as a template class in this way.

The **_abstract_** keyword is used to make abstract classes and methods in those classes. Methods that are abstract must be defined in subclasses that extend from the class. 

    abstract class Example {
        protected int num;
        public abstract void aMethod(); // empty, to be defined in subclasses
        public void aMethod2() {
            // normal methods can be defined in this class
        }
    }