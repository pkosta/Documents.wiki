1. **ArrayList vs LinkedList:** ArrayList stores the element in the contiguous memory location. Whereas LinkedList can store the elements in non-contiguous locations of memory. 

2. **When to use ArrayList or LinkedList:** They are very similar to use. Their main difference is their implementation which causes different performance for different operations.  ArrayList is implemented as a resizable array. As more elements are added to ArrayList, its size is increased dynamically. **Its elements can be accessed directly by using the get and set methods since ArrayList is essentially an array.** **LinkedList is implemented as a double linked list. Its performance on add and remove is better than ArrayList but worse on get and set methods.**

3. LinkedList provides good performance for **add** and **remove** but bad for random access to the element.

4. **Vector vs ArrayList:** Vector is similar with ArrayList, but it is synchronized. ArrayList is a better choice if your program is thread-safe.
