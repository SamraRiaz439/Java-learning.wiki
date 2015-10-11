Java access modifiers:
Java provides a number of access modifiers to set access levels for classes, variables, methods and constructors. The four access levels are:

•	Default access modifiers

•	Private access modifiers

•	Public access modifiers

•	Protected access modifiers
	
Default access modifiers:

  Default access modifiers means we do not explicitly declare an access modifier for a class, field, method, etc.
A variable or method declared without any class control modifier is available to any other class in the same package. The fields in an interface are implicitly public static final and the method is an interface is by default public.

Private access modifiers:
Methods, variables and constructors that are declared private can only be accessed within the declared class itself. Private access modifiers is the most restrictive class level. Class and interface cannot be private. Variables that are declared private can be accessed outside the class if public getters are present in the class.
Using the private modifier is the main way that an object encapsulates itself and hide data from the outside world.

Public access modifier:
  A class, method, constructor, interface etc declared public can be accessed from any other class. Therefore fields, methods, blocks declared inside a public class can be accessed from any class belonging to the java universe. However if the public class we are trying to access is in a different package, than the public class still need to be imported. Because of class inheritance, all public methods and variables of a class are inherited by its subclasses.

Protected access modifiers:
Variables, methods and constructors that are declared protected in a superclass can accessed only by the subclasses in other package or any class within the package of the protected members’ class.
The protected access modifier cannot be applied to class and interfaces. Methods, fields can be declared protected, however methods and fields in an interface cannot be declared protected.

Constructors:
    Constructor is a special type of method that is used to initialize the object. Java constructor invoked at the time of object creation. It constructs the values i.e. provides data for the object that is why it is known as constructor.

Types of Java constructors:
 There are two types of Java constructors:

•	Default constructor(no-arg constructor)

•	Parameterized constructor

Java default constructor:

You don’t have to define a constructor for a class, if you don’t define any constructor, the java compiler will insert a default, no arguments constructor. A default constructor has no parameter.

Parameterized constructor:

   Parameterized constructors are required to pass parameters on creation of objects. We can overload constructors with different data types as its parameters. It is used to provide different values to the distinct objects.  
