1. **ArrayList vs LinkedList:** ArrayList stores the element in the contiguous memory location. Whereas LinkedList can store the elements in non-contiguous locations of memory. 

2. **When to use ArrayList or LinkedList:** They are very similar to use. Their main difference is their implementation which causes different performance for different operations.  ArrayList is implemented as a resizable array. As more elements are added to ArrayList, its size is increased dynamically. **Its elements can be accessed directly by using the get and set methods since ArrayList is essentially an array.** **LinkedList is implemented as a double linked list. Its performance on add and remove is better than ArrayList but worse on get and set methods.**

3. LinkedList provides good performance for **add** and **remove** but bad for random access to the element.

4. **Vector vs ArrayList:** Vector is similar with ArrayList, but it is synchronized. ArrayList is a better choice if your program is thread-safe.

5. **List vs Set vs Map:** 
* Duplicates: List allows duplicate values. Set does not allow duplicate values. Map does not allow duplicate keys but allows duplicate values.
* Null: List allows any number of null values. Set can have only one null value. Map - single null key and allow any number of null values.
* Order: 
i. List and all of its implementation classes maintain the insertion order.
ii. Set doesn’t maintain any order; still few of its classes sort the elements in an order such as LinkedHashSet maintains the elements in insertion order.
iii. Similar to Set Map also doesn’t store the elements in an order, however few of its classes do the same. For e.g. TreeMap sorts the map in the ascending order of keys and LinkedHashMap sorts the elements in the insertion order, the order in which the elements got added to the LinkedHashMap.

Take Away:
**TreeMap sorts the map in ascending order of keys.**
**LinkedHashMap sorts the map in the insertion order.**
**HashMap does not maintain the insertion order.**

6. **HashMap vs HashTable:**
HashMap is non-synchronized. This means if it’s used in the multithread environment then more than one thread can access and process the HashMap simultaneously.

     Hashtable is synchronized. It ensures that no more than one thread can access the Hashtable at a given moment in time. The thread which works on Hashtable acquires a lock on it to make the other threads wait till its work gets completed.

7. **Comparator vs Comparable:**