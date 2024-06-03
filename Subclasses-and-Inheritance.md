Java is an object-oriented programming (OOP) language, meaning most data is stored in objects that are derived from classes. Classes in Java can inherit variables and methods from other classes. This phenomenon is known as inheritance.

Here are the definitions of some terms:
* superclass - the class to be inherited from, basically the parent class
* subclass - the class that extends the superclass and inherits methods and variables

The diagram below is a [UML Diagram](https://github.com/vanN43/NguyenV-Portofolio/wiki/UML-Diagrams) of two subclasses extending a superclass.
***

![Untitled Diagram drawio (1)](https://github.com/vanN43/NguyenV-Portofolio/assets/159042436/fb8166de-e65f-4066-9c26-809157f8139a)

***

Here is an implementation of the diagram.

      class Food { // the superclass of Fries and Sandwich
         String name;
         int calories;
         public Food (String n, int c) {
            name = n;
            calories = c;
         }
         public void getEaten() {
         }
      }

      class Fries extends Food {
         // name and calories do not have to be mentioned here
         public Fries (String n, int c) {
            super(n, c); // use super to do the actions of the constructor of Food
         }
         // a Fries object can still call getEaten()
      }

      class Sandwich extends Food {
         Food[] ingredients;
         public Sandwich (String n, int c, Food[] i) {
            super(n, c);
            ingredients = i;
         }
         public void getEaten (int numParts) {
            // pretend that you can eat only some parts of a sandwich
            // if numParts == 2, you eat two ingredients or layers
         }
      }

You can do two things to a method of a superclass:
* override - implement a method with the SAME name and arguments as the method in superclass (ex. getEaten())
* overload - implement a method with the SAME name but DIFFERENT arguments (ex. getEaten(int))

You can also make an object of one class to be the type of another class, as long as the former extends the latter:

      Food fries = new Fries(); // works
      Fries sandwich = new Food(); // doesn't work