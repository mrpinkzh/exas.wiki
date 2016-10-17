The following assertions are provided for strings:

## IsNull
```
dojo.ExAssert(d => d.Member(x => x.Name).IsNull());
```
Asserts if the specified member is null.
```
Dojo: (X)Name = 'Red Dragon Dojo' (expected: null)
```
Uses [IsNullAssertion](https://github.com/mrpinkzh/exas/blob/master/src/ExAs/Assertions/MemberAssertions/Strings/IsNullAssertion.cs)

## Contains(string member)
... uses the ContainAssertions

### call example
 
```csharp
// assert
   result.ExAssert(r => r.Member(x => x.Name).Contains("Red Dragon"));
```
to verify that "ed D" is is part of the result.Name

## DoesntContain
... uses ContainsNotAssertion

### call example

```csharp
// assert
   result.ExAssert(r => r.Member(x => x.Name).DoesntContain("aro"));
```
to verify if the expected string does not contain "aro".

## DoesntEndWith  
... uses EndsNotWithAssertion

### call example

```csharp
// assert
   result.ExAssert(r => r.Member(x => x.Name).DoesntEndWith("ending"));
```
to verify if the expected has a the end the "ending".

## EndsWith
* EndsWithAssertion

## IsEqualTo
* EqualAssertion

## HasLength
* HasLengthAssertion

## IsEmpty
* IsEmptyAssertion

## IsNotEmpty
* IsNotEmptyAssertion

## DoesntStartWith
* StartsNotWithAssertion

## StartsWith
* StartsWithAssertion