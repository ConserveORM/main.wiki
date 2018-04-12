Lazy loading is not supported by Conserve - when an object is returned by Conserve it is complete and fully initialised. 

### Workarounds
One of the advantages of lazy loading - reduced memory usage - can be achieved by using a _search listener_.
A search listener is an object that implements the `SearchListener` interface.   
This interface has one method `objectFound(...)` which is called once for every object in the search result.

This means that instead of loading all objects into memory, as with the `getObjects(...)` methods, only one object is kept in memory at a time. This also means processing a large set of search results can start immediately, without waiting for all objects in the result set to be initialised.

To create a search listener for objects of the `MyObject` class, implement the interface  like this:  
```java
    public class MySearchListener implements SearchListener<MyObject>
    {
        @Override
        public void objectFound(MyObject result)
        {
            //process the result here
        }
    }
```
Then pass an instance of the `MySearchListener` class as a parameter to the `getObjects(...)` method.

The listener can, of course, also be implemented as an anonymous class:
```java
    // find all objects of class MyObject
    persistenceMgr.getObjects(MyObject.class, new SearchListener<MyObject>()
    {
        @Override
        public void objectFound(MyObject result)
        {
            //process the result here
        }
    }, new All());
```