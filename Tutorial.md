#A tutorial on using Conserve.

##Introduction

This page is intended to give a walk-through of some of the features of Conserve.
The intended audience is a Java programmer of at least some experience, although the material should be accessible to near-complete novices.  



##What you need: 
  * An SQL database compatible with Conserve. The [list of compatible databases can be found here](//github.com/ConserveORM/main/wiki/Compability-List). 
  * Read/Write permission to the database.
  * If your database requires a login/password, you'll need that too.
  * The JDBC driver for your particular database. This should be available from the database vendor's website. If not, try googling "JDBC" + the name of your database engine.
  * The Conserve .jar file. [You can download the latest version here.](https://repo1.maven.org/maven2/com/github/conserveorm/conserve/)

For this tutorial we will be using SQLite.

##Getting started:
As mentioned above, we will be using SQLite. This is because its installation is so simple, which lets us concentrate on the important aspects of Conserve instead of how to install and configure the database engine.

Follow these steps:
 * Download the Conserve .jar file and the SQLite JDBC driver jar file.
 * Add both jar files to the classpath. There are several ways of doing this, the simplest is to copy the files to the `$JRE_HOME/lib/ext/` folder.

That's it, you've now installed Conserve and SQLite.

If you're using a build system, installing Conserve is even easier. 
Just add the relevant coordinates to your build file. If you're using Maven, it looks like this:  
```xml
    <dependency>
      <groupId>com.github.conserveorm</groupId>
      <artifactId>conserve</artifactId>
      <version>0.7.3</version>
    </dependency>
```
You can find [configuration snippets for your build system here.](https://search.maven.org/#artifactdetails%7Ccom.github.conserveorm%7Cconserve%7C0.7.3%7Cjar)

##Create a `PersistenceManager`: 
Now that everything is installed, we're ready to start programming with Conserve.
Just fire up your favourite code editor and create a new Java class.

Then, import the Conserve library:  
```java
    import com.github.conserveorm.PersistenceManager;
```


Inside a method body, create an instance of the `PersistenceManager`:  
```java
    PersistenceManager pm = new PersistenceManager("org.sqlite.JDBC",
                                                   "jdbc:sqlite:tutorial.db", 
                                                   "myuser", "mypassword");
```
That's it! The "org.sqlite.JDBC" string is the class name of the JDBC driver. If you are using a JDBC version 4.0 or better driver, you can omit this. We've only included it here because SQLite does not have a version 4.0 driver. If you want to, you can pass a properties file with the relevant entries instead. 

The string "jdbc:sqlite:tutorial.db" is the connection string. It contains the name of the database you wish to use. Connection strings are database dependent, so we won't go into detail about them here. You can find your connection string in the documentation for your JDBC driver.

The "myuser" and "mypassword" strings are the user name and password, respectively, that you use to authenticate to the database.

Important! When you are done with the `PersistenceManager`, make sure to close it. This cleans up any resources allocated to by the manager and ensures there are no uncommitted changes. This is done easily like this:

```java
    pm.close();`
```

The whole class looks like this:
```java
    import java.sql.SQLException;
    import com.github.conserveorm.PersistenceManager;
    /**
     * @author Your Name
     *
     */
    public class ConserveTutorial
    {
        /**
         * @param args
         * @throws SQLException 
         */
        public static void main(String[] args) throws SQLException
        {
            PersistenceManager pm = 
                          new PersistenceManager("org.sqlite.JDBC",
                                                 "jdbc:sqlite:tutorial.db", 
                                                 "myuser", "mypassword");
    
            //normally you would do stuff here
    
            pm.close();
        }
    }
```

If you paste this code into a .java file, compile and run it you should find a file named "tutorial.db" in the current directory.
That's the file SQLite uses for permanent storage of your database.
If you open the file you'll see the tables Conserve has created for its internal book-keeping.

Note that the `main()` method throws `SQLException`. Normally you'd want to catch and handle this exception in your application.

In the rest of the tutorial we will omit complete code listings and instead focus on just the parts of the code we're interested in.

## Save an object:
Now that you have a `PersistenceManager` object, you can save objects. Let's create an instance of a simple data class and store it. At this point it's probably a good idea to take a quick [glance at the requirements for objects you want to store with Conserve](https://github.com/ConserveORM/main/wiki/Making-your-objects-work-with-Conserve). We'll use an object of a class we've created and called [`TextObject`](https://github.com/ConserveORM/main/blob/master/conserve/test/org/conserve/objects/demo/TextObject.java), which will look something like this:
```java
    class TextObject
    {
        private String text;
        private Set<String> keyWords;
        public TextObject(){}
        // ... getters and setters here ...
    }
```
All we have to do is create the object, fill in some data and save it:
```java
    TextObject a = new TextObject();
    a.setText("The quick brown fox");
    a.setKeyWords(a.getText().split(" "));
    pm.saveObject(a);
```
That's all there is to it, really. Conserve handles creating a connection, checking if the table exists, creating a transaction and committing the transaction when you're done. If you want to handle transactions yourself, you can do that also:
```java
    ConnectionWrapper cw = pm.getConnectionWrapper();
    TextObject a = new TextObject();
    a.setText("The quick brown fox");
    a.setKeyWords(a.getText().split(" "));
    pm.saveObject(cw,a);
    cw.commitAndDiscard();
```

Here, we request a `ConnectionWrapper` object from the `PersistenceManager`. This lets us tell Conserve that we do not want any changes to be committed until we call `commit()` or, as in this example, `commitAndDiscard()`.
This is sometimes faster, especially if you are doing several similar insert operations in a row.

After a `ConnectionWrapper` is discarded, it returns to the 
`PersistenceManager`'s connection pool and should not be used again.

Note that we are here calling a different version of the `saveObject` method, one that accepts a `ConnectionWrapper` as the first parameter.
You'll find that most of the `PersistenceManager` methods follows this pattern: One version that takes a `ConnectionWrapper` as an argument and lets you handle committing, and another version that does not take a `ConnectionWrapper` argument because it handles committing for you.

## Search for objects:
Conserve uses a technique called search-by-example. This means that instead of manipulating strings, you work with objects.
If you want to find, for example, all objects of a given class that share one particular property, all you have to do is create an object of this class, set the desired property, and ask Conserve to find all similar objects.
Conserve will match all non-null properties of the example object.

It might be unfamiliar at first (especially if you're used to concatenating string literals to get the object you want), so it might be simpler to show an example.
Let's say that we want to retrieve the object we saved earlier. All we do is create an 'example' object and compose an `Equal` clause with it  
```java
    TextObject example = new TextObject();
    example.setText("The quick brown fox");
    List<TextObject>res  = pm.getObjects(TextObject.class, new Equal(example));
    System.out.println(res.get(0).getKeyWords());
```

The above code will print out the string "[The, fox, quick, brown]", which was retrieved from the database.
Note that Conserve did not match up the keywords when selecting, as the example's keywords were empty.

Speaking of keywords: The `getKeyWords()` method returns a `Set`, and `Set`s are unordered. This means that Conserve will return any object that has all the keywords that the example has, no matter what order they are given in:  
```java
    example.setText(null);
    example.setKeyWords(new String[]{"brown"});
    res  = pm.getObjects(TextObject.class, new Equal(example));
    System.out.println(res.get(0).getText());
```
This will print out the string "The quick brown fox".

There are several clause classes besides `Equal`, and they all pretty much do what they say on the tin. `Different`, for example, finds all objects that do not match the given example object:  
```java
    res = pm.getObjects(TextObject.class, new Different(a));
    if(res.size()==0)
    {
    	System.out.println("No matches found.");
    }
```
You can combine several clauses using the `And` and `Or` classes. There is a special clause called `All`, which simply returns all objects of a given class.

Using the search-by-example approach makes it very simple to create complex queries - Conserve will generate the appropriate joins and sub-queries for you. Here is how you find all books by authors that have written about crime (The `Author` and `Book` classes [can be found in the Conserve test suite](https://github.com/ConserveORM/main/tree/master/conserve/test/org/conserve/objects)):  
```java
    Author crimeAuthor = new Author();
    Book crimeBook = new Book();
    crimeBook.addKeyWord("crime");
    crimeAuthor.addBook(crimeBook);
    Book seekBook = new Book();
    seekBook.addAuthor(crimeAuthor);
    List<Book> crimeAuthorBooks = 
               persist.getObjects(Book.class, new Equal(seekBook));
```
Conserve also lets you search class hierarchies.

Let's say we have two classes, [`FooTextObject`](https://github.com/ConserveORM/main/blob/master/conserve/test/org/conserve/objects/demo/FooTextObject.java) and [`BarTextObject`](https://github.com/ConserveORM/main/blob/master/conserve/test/org/conserve/objects/demo/BarTextObject.java), who are both direct subclasses of our class `TextObject`.
We insert one object each of `FooTextObject`, `BarTextObject` and `TextObject` into the database:
```java
    TextObject a = new TextObject();
    a.setText("The quick brown fox");
    a.setKeyWords(a.getText().split(" "));
    pm.saveObject(a);
    FooTextObject foo = new FooTextObject();
    foo.setKeyWords(new String[] { "The", "quick", "brown", "dog" });
    pm.saveObject(foo);
    BarTextObject bar = new BarTextObject();
    bar.setKeyWords(new String[] { "The", "quick", "brown", "rabbit" });
    pm.saveObject(bar);
```    

Now we can find all instances of `TextObject` or any of its subclasses that contain the keyword "brown":
```java
    TextObject example = new TextObject();
    example.setKeyWords(new String[] { "brown" });
    List<TextObject> list = 
               pm.getObjects(TextObject.class, new Equal(example));
    System.out.println(list.size());
```
This code should output "3".

We can find all instances of `FooTextObject` that contain the keyword "brown":  
```java
    List<FooTextObject> fooList = 
               pm.getObjects(FooTextObject.class, new Equal(example));
    System.out.println(fooList.size());
```
This code should output "1".

We can also find all instances of `TextObject` that contain the keyword "rabbit":  
```java
    example.setKeyWords(new String[] { "rabbit" });
    List<TextObject> rabbitList = 
               pm.getObjects(TextObject.class, new Equal(example));
    System.out.println(rabbitList.size());
```
This code should output "1".

We've barely scratched the surface of what Conserve can achieve with searches. For example, the inheritance-based search demonstrated above also works with interfaces.
There are also relational classes for relations besides `Equal`: `All`, `Different`, `Greater`, `GreaterOrEqual`, `Less`, `LessOrEqual`, `Null`, and `NotNull`. They can be combined in anyway you like with the `And` and `Or` classes.
Instead of boring you with lots of examples, we'll leave you to experiment. Have fun!

## Sorting and limits:
Sorting is done by passing objects of the type `Order` to the `getObjects` method. There are two to choose from: `Ascending` (which sorts ascending) and `Descending` (which -- surprise -- sorts descending).  These objects sort based on the non-null properties of the example object you pass to them, just like the relational classes discussed in the previous section.
This example shows you how to sort [`Person`](https://github.com/ConserveORM/main/blob/master/conserve/test/org/conserve/objects/demo/Person.java) objects descending by last name:
```java
    // create the sorting object
    Person lastNameSort = new Person();
    
    // the value of LastName does not matter, only that it is not null
    lastNameSort.setLastName("foo");
    
    // sort descending by last name
    List<Person> res = 
          pm.getObjects(Person.class, new All(), new Descending(lastNameSort));
    
    // print the results
    for (Person p : res)
    	System.out.println(p.getLastName() + ", " + p.getFirstName());
```
Any number of `Ascending` or `Descending` objects can be grouped in an `Order` object. This snippet shows you how to sort `Person` objects descending according to lastname, then ascending according to firstname:  
```java
    //create the sorting objects
    Person lastNameSort = new Person();
    Person firstNameSort = new Person();
    
    //the values of LastName and FirstName do not matter, 
    //only that they are not null
    lastNameSort.setLastName("foo");
    firstNameSort.setFirstName("bar");
    
    //sort descending by last name, then ascending by first name
    List<Person> res = pm.getObjects(Person.class, new All(), 
    	new Order(new Descending(lastNameSort),new Ascending(firstNameSort)));
```

An `Order` object can also impose limit and offset constraints. Limit means that you only get a limited number of results. This is how you get only the first three results:  
```java
    List<Person> res = pm.getObjects(Person.class, new All(), 
    	new Order( 3, new Ascending(firstNameSort), 
                      new Ascending(lastNameSort)));
```

Offset means that you skip a number of results at the beginning. This is how you skip the first 3 results and get the next 2:  
```java
    List<Person> res = pm.getObjects(Person.class, new All(), 
    	new Order(2, 3, new Ascending(firstNameSort), 
                        new Ascending(lastNameSort)));
```

## Delete objects:
Deleting works exactly like searching, but instead of returning a list of found objects, the `deleteObjects` family of methods return an integer indicating how many records were deleted:  
```java
    int deleted = pm.deleteObjects(TextObject.class, new All());
    System.out.println("Deleted " + deleted + " record(s)");
```

The above example will output "Deleted 1 record(s)", provided there was one `TextObject` stored in your database.

## Update objects:
Updating an object simply consists of changing its attribute(s) and saving it again. Conserve will detect that the object already exists and update the database accordingly.

Please note that this only works if the `PersistenceManager` you re-save the object with is the same that you originally loaded it with. If you re-save the object with a different `PersistenceManager`, a new object will be created in the database.

## Advanced: 
Now that you have completed the basic tutorial, maybe you want [to look at the tutorial for advanced topics](//github.com/ConserveORM/main/wiki/Advanced-Topics). There you can learn about optimisation, BLOBS, customisation, and more.