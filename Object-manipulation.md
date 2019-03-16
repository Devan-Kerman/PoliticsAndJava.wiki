This is mostly for internal use in the API, but of course, you can also use it.
A Map<String, Object> can represent an object, the string key being the variable's name, and the object being it's value.
The api revolves around the API, so it currently only has 2 date formats, the ones specified in the api, I may change it later to allow users to add what they want. Also, this requires that the object has a public, no-arg constructor, either java default, or user made, in the future, I may replace class.newInstance(), with Unsafe.allocateInstance() to bypass this, or use reflection to use the no-arg constructor, even if overriden, still debating what to use.
```java
class TestClass {
   @DataName("derp")
   int test;
   float hello;
   @DataName("yesno")
   boolean woot;
}
ObjectBuilder<TestClass> objbuilder = new ObjectBuilder<>(TestClass.class);
objbuilder.add("derp", 65L); // becomes 65 (integer downcast)
objbuilder.add("hello", "67.43"); //becomes 67.43 (Float.parseFloat())
objbuilder.add("yesno", 0); // becomes false (0 = false, 1 = true)
objbuilder.add("test", 4.9); // becomes 4 (integer downcast)
TestClass instance = objbuilder.build();
```
