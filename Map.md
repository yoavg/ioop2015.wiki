A `Mapping` or a `Dictionary` is a very common and useful abstraction when designing and writing programs.

The Mapping allows you to create a mapping from keys to values, and efficient retrieval of values based on their keys.  Maps are usually implemented using data-structures like binary search trees or hash-maps (which you will learn about in the data-structures course) but can also be implemented using linked lists -- they will just be less efficient.

The interface for a Map allows you to:
* associate a key with a value
* check if a key exists in the map
* get the value associated with a specific key.

In the Java collections library, the `[Map](http://docs.oracle.com/javase/7/docs/api/java/util/Map.html)` interface represents a mapping, and it has several implementations, among them "HashMap" and "TreeMap" (the first is implemented using a hash-based data structure, and the second is implemented using a tree-based data structure).

You create and use a mapping as follows:
```java
import java.util.Map;
import java.util.TreeMap;
// ...

Map<String, Point> m = new TreeMap<String, Point>();
m.put("p1", new Point(1, 1));
m.put("p2", new Point(2, 3));

