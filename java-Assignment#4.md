Abstract methods and classes:

Abstract classes:

If a class contains any abstract method then the c lass is declared as abstract class.An abstract class  is never instantiated.It is used to provide abstraction.Although it does not provide 100% abstraction because it can also have concrete method.

Syntax:

 abstract class class_name{}

Abstract method:

Method that are declared without anybody within an abstract class is known as abstract method.
The method body will be defined by its subclass.Abstract method can never be final and static.Any class that extends an abstract class must implement all the abstract methods declared by the super class.

Syntax:	

Abstract return_type function_name();

Interfaces:

In the java programming language, an interface is a reference type, similar to class that can contain only constants, method signatures, default methods, static methods, and nested types. Method bodies
exist only for default methods and static methods. Interfaces cannot be instantiated they can only be implemented by classes or extended by other interfaces. 

Defining an interface is similar to creating a new class:

public interface OperateCar {

   // constant declarations, if any

   // method signatures
   
   // An enum with values RIGHT, LEFT

   int turn(Direction direction,

            double radius,

            double startSpeed,

            double endSpeed);

   int changeLanes(Direction direction,

                   double startSpeed,

                   double endSpeed);

   int signalTurn(Direction direction,

                  boolean signalOn);

   int getRadarFront(double distanceToCar,

                     double speedOfCar);

   int getRadarRear(double distanceToCar,

                    double speedOfCar);

         ......
   // more method signatures
}

Note that the method signatures have no braces and are terminated with a semicolon.
To use an interface, you write a class that implements the interface. When an instantiable class implements an interface, it provides a method body for each of the methods declared in the interface. For Example:
public class OperateBMW760i implements OperateCar {

    // the OperateCar method signatures, with implementation --

    // for example:

    int signalTurn(Direction direction, boolean signalOn) {

       // code to turn BMW's LEFT turn indicator lights on

       // code to turn BMW's LEFT turn indicator lights off

       // code to turn BMW's RIGHT turn indicator lights on

       // code to turn BMW's RIGHT turn indicator lights off
    }

    // other members, as needed -- for example, helper classes not 

    // visible to clients of the interface
}
