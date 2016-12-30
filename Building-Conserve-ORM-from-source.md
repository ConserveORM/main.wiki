Conserve binaries are available from [Maven Central](https://repo1.maven.org/maven2/com/github/conserveorm/conserve/), so you don't have to build it yourself - unless you want to.

Building Conserve is simple:

1. Install [gradle 3.2 or better.](https://gradle.org/)   
2. Clone the [Conserve git repository.](https://github.com/ConserveORM/main.git)   
3. Go to the directory you cloned Conserve into.  
4. Type `gradle install` and hit enter to compile Conserve and install it to your local Maven repo.  
5. Optionally, type `gradle test` to run the test suite. NB: The tests will fail if they can't find database instances to test against. Adjust the files in `test/com/github/conserveorm` to suit your database instances.


You'll need Java SDK 1.7 or newer. Conserve has not been tested with Java SDK 1.9.