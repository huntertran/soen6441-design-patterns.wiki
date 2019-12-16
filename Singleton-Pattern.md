Singleton pattern ensure there is only 1 instance of the class in the whole life time of the program.

The `getInstance()` method use a technique known as lazy instantiation to create the instance on the first use.

The constructor is private to prevent developer accidentally initialize a new instance.

Should be use with caution, because it's a global static object.