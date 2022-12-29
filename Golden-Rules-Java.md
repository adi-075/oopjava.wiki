# Golden Rules
1) A class in java can inherit any other class using the keyword extends(Simple Inheritance).

2) All members of the superclass are inherited in the subclass.

3) All non-private members(fields, methods, constructors) are accessible in the subclass (within the package).

4) Protected Members are accessible in all subclass.

5) Java does not support multiple inheritances of classes - ( A Class can extend at most 1 class).

6) In a class, where no constructors are defined, a default constructor is implicitly provided(by the compiler).

7) Every subclass constructor before starting executions, first invokes the constructor of its immediate superclass. The default constructor of the user class is invoked implicitly unless specified otherwise.

8) We can use the keyword "super" to explicitly invoke a super class constructor. It has to be invoked as the first statement of the constructor.

9) Any non-final method in a super-class can be overridden in the subclass as long as you do not assign a weaker privilege/access.

10) When final is used with a data member, it cannot change it's value.

11) An <u>abstract class</u> (define using the keyword 'abstract') cannot be instantiated. However, they can be inherited.

12) <u>Abstract Method</u> - An <u>abstract method</u> is a method without a body.

13) An Abstract method can be only be written in an abstract class.

14) The subclass of an Abstract Class must override ALL Abstract Methods (if any)
                                      
 <b>OR</b>  the subclass must be declared 'abstract'

15) An interface is a <u> special type of an abstract class</u> where all the methods are by <u>default public and abstract.</u>

16) When a <u>class inherits an interface</u>, we use the keyword 'implements' (instead of extends).

17) A class when inherits an interface must override(implement) all the inherited methods or else, the subclass must become abstract.

18) A class can simultaneously extend another class and implement  multiple interfaces (multiple inheritance).

19) When an interface inherits another interface, we use the keyword 'extends'.

20) A subclass which inherits a sub-interface, it must implement all methods which are inherited by sub-interface.