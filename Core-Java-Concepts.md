1. Object-Oriented Language vs Object-based Language: 
   Object-based is same as object-oriented language except for inheritance. e.g. Js, VBs

2. Not Inheritable:
* Constructor
* Final Class

3. A derived class can access the static methods of Base class using the class name. Derived.baseStaticFunction().
4. static blocks are executed before main method.
5. Can we execute a program w/o main method? Yes, one of the ways is static blocks.
6. "Object" is super of all classes.
7. No multiple inheritance.
8. No Pointer Supported.
9. this() -- same class constructor. super() -- base class constructor. this() and super() must be first statement.

10. You cannot override the **static** or **final** methods ...if you define the same methods in the derived class...it will be called as the duplicate method.
11. Yes, all functions in Java are virtual by default.
12. final variable --- constant in Java.
13. We can initialize blank final variable only in the constructor if it is non-static. If it is static blank variable, it can be initialized only in the static block.

14. Method of an interface is abstract by-default.
15. static and abstract can't be used together.
16. Checked Exception  --- IO / SQL / Throwable.
    Unchecked Exception --- Arithmetic Exception.
17. Throwable --- 1. Error 2. Exception --- 2.1 Checked 2.2 Unchecked
17. String -- immutable. -- string literal -- string pool / constant pool. 
18. String s = new String("Welcome"); ==> Create 2 Objects 1. Constant Pool 2. Heap
19. **StringBuffer vs StringBuilder:** StringBuffer - synchronized and StringBuilder - not synchronized
20. **Daemon Thread:** Garbage Collector Thread
21. String s1="Welcome"; String s2="Welcome"; String s3="Welcome";; will create only one "Welcome" in the string pool.