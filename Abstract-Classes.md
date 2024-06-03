Abstract classes are basically template classes that a programmer can design. You cannot make an object from this class. However, you can make subclasses that extend this class. This is beneficial for classes that share many methods but override each method.

The **_abstract_** keyword is used to make abstract classes and methods in those classes. Methods that are abstract must be implemented in subclasses that extend the class. 

    abstract class Animal {
        protected String species;
        public Animal (String s) {
            species = s;
        }
        public abstract void eat();
        // you dont know what an animal eats, because different animals have different diets
        // so leave eat() abstract
    }
    class Dog extends Animal {
        String breed;
        public Dog(String s, String b) {
            super(s); // do the same actions as the constructor of superclass, Example
            breed = b;
        }
        public void eat() {
            // the dog eats meat
        }
    }