It's important to test code so that you know that it works. Unit testing is a way of testing code that splits the code into many different code segments. Each code segment is a unit and each unit is tested separately. A unit can be a single method of a class for example. Unit testing is a great way to identify the locations of bugs.

In Java, you can import JUnit to start unit testing. However, you may need to install JUnit into your IDE first. JUnit creates a Test File for a single class. For instance, a Planet class will have a PlanetTest class. In the PlanetTest class is the following imports.

      import org.junit.Assert;
      import static org.junit.Assert.*;
      import org.junit.Before;
      import org.junit.Test;

Here are the steps to test a method.
* You must write a standard public void method and add _**@Test**_ at the beginning. You may create a public void method with _**@Before**_ to initialize objects/variables first.
* Use Assert to test if specific values are reached.
  * Assert.assertEquals(), 1st parameter is a method that returns a value, 2nd parameter is the value you'd expect if the program worked correctly. The test passes when the 1st is equal to the 2nd.
  * You may add a 3rd parameter to assertEquals() for the amount of precision for decimal values, eg. 0.1, 0.01
  * Assert.assertTrue(), 1st parameter is a method that returns a BOOLEAN (true/false), the test passes if what is returned is TRUE
  * Assert.assertNotEquals(), same as assertEquals() except the test passes when the 1st parameter is NOT equal to the 2nd
  * Assert.assertFalse(), same as assertTrue() except the test passes if what is returned is FALSE
* When you run the file (no need for main method) you will see which tests failed and which tests passed.

      import org.junit.Assert;
      import static org.junit.Assert.*;
      import org.junit.Before;
      import org.junit.Test;
      public class PlanetTest {
            Planet p;
            @Before public void setUp() {
               p = new Planet();
            }
            
            @Test public void testAddBlock() { // test the method addBlock()
               p.addBlock(new WaterBlock("Water", 300));
               Assert.assertEquals(p.getBlocks.get(1).getVolume(), 300); // check if volume of water is 300
               p.addBlock(new WaterBlock("Water", 500));
               Assert.assertEquals(p.getBlocks.get(1).getVolume(), 800); // check if volume of water is 800
            }
      }