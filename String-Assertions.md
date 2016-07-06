The following assertions are provided for strings:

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

## IsNull
* IsNullAssertion

## DoesntStartWith
* StartsNotWithAssertion

## StartsWith
* StartsWithAssertion