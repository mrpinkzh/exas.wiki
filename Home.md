# Extended Assertions (exas)
When writing unit tests, we often face the problem of verifying bigger object graphs. When in this situation we often tend to either do a poor verification of the object graph or to lose a serious amount of time on verifying it. Extended Assertion tries to ease up a complete verification of bigger objects and safe you time when writing and anylzing unit tests.

## The dojo case
Let's take a concrete case to see what Extended Assertions can do for you - the dojo case. Our productive code declares a service method `FindDojo(string)` returning the following object graph:
```
dojo { name = "Red Dragon Dojo",
       master = ninja { name = "Kakashi",
                        age = 26 } }
```
When we test the service method we basically can take three approaches:
* Writing a unit test for each property of a object graph.
```
[Test]
public void FindDojo_WithKakashi_ShouldReturnDojoWithNameRedDragonDojo()
{
   // act
   var result = service.FindDojo("Kakashi");
   // assert
   Assert.AreEqual("Red Dragon Dojo", result.Name);
}

[Test]
public void FindDojo_WithKakashi_ShouldReturnDojoWith26YearOldOwner()
{
   // act
   var result = service.FindDojo("Kakashi");
   // assert
   Assert.AreEqual(26, result.Master.Age);
}
```
I usually went this approach when testing bigger object graphs, because it provides the most information when failing. On the other hand, it's a whole load of work to implement all these tests.
