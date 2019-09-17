#Object Prototypes
Objects are built on a prototype chain which goes back until the object.prototype is set to null. That is the end of the prototype chain.

Inheritance allows an object to have methods and properties not defined specifically in that object, but rather defined on its prototype. For instance, if the first object doesn't have a method, the code will check the object's prototype to see if it has a method and so on and so forth until the method is found, or the object.prototype = null.

#Eric Elliot 3 different kinds of prototypical inheritance
Eric Elliot argues that classes are a poor way to deal with inheritance, since it is trying to use methods that other languages need inside of a much more dynamic and flexible language of javascript. He argues that using prototypical inheritance, composition, and Stamp (from stampit library) is a much more dynamic and simple and powerful way to work with inheritance. 

Being able to create a private scope inside an object is a way that we keep users from accessing data we do not want shared. We do that by wrapping the private data inside a function.

# Functional Programming
Fu-Tzu, the wise master is worth reading. Apparently this eloquent javascript book is indeed worth reading.