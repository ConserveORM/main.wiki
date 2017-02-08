There are some prerequisites for making your objects Conserve-compatible. 
Don't worry, it's nothing complicated and mostly just good programming practice.
* No-argument constructor. The class must have a constructor that takes no arguments. It can have any access modifier (none, public, private, or protected) but it must exist.
* Any property you wish to store in the database must have an accessor and mutator. The accessor must start with "get", then the name of the property. If the property is a boolean or Boolean the accessor can start with "is", and then the name of the property. The accessor must take no arguments. The mutator must start with "set", followed by the name of the property. The mutator must take exactly one argument of the same type as the accessor's return type. The accessor and mutator, like the constructor, can have any access modifier (none, public, private, or protected). 

This is an example of a valid object:   
```java
    public class Foo  
    {  
      private int[] data;  

      public Foo(){}  

      public int [] getData()  
      {  
        return data;  
      }  

      public void setData(int [] data)  
      {  
        this.data = data;  
      }  
    }
```
As you can see, it's just plain, old Java. No mapping files, no mandatory annotations, no superclass to extend,  no interface to implement.    


If you have more than one way of setting a property, it might be a good idea to decorate one of the accessors with the [@Transient](https://github.com/ConserveORM/main/blob/master/conserve/src/com/github/conserveorm/annotations/Transient.java) annotation. That way, you don't risk your object overwriting its own data.

That's all there is to it! 
If you want more control over how Conserve stores your object, check out the different [annotations in the advanced topics tutorial](https://github.com/ConserveORM/main/wiki/Advanced-Topics#ignored-object-properties)