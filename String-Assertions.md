exas provides some specific assertions to check for string values.

## Overview
```csharp
dojo.ExAssert(d => d.Member(x => x.Name).IsEmpty()
                    .Member(x => x.Name).IsNotEmpty()
                    .Member(x => x.Name).HasLength(4)
                    .Member(x => x.Name).StartsWith("Red Dragon")
                    .Member(x => x.Name).EndsWith("Dojo")
                    .Member(x => x.Name).DoesntStartWith("Red Dragon")
                    .Member(x => x.Name).DoesntEndWith("Dojo")
                    .Member(x => x.Name).Contains("Dragon")
                    .Member(x => x.Name).DoesntContain("Dragon"));
```
```
Dojo: (X)Name = 'Red Dragon Dojo' (expected: empty string)
      ( )Name = 'Red Dragon Dojo' (expected: not empty)
      (X)Name = 'Red Dragon Dojo' (expected: length 4)
      ( )Name = 'Red Dragon Dojo' (expected: starts with 'Red Dragon')
      ( )Name = 'Red Dragon Dojo' (expected: ends with 'Dojo')
      (X)Name = 'Red Dragon Dojo' (expected: doesn't start with 'Red Dragon')
      (X)Name = 'Red Dragon Dojo' (expected: doesn't end with 'Dojo')
      ( )Name = 'Red Dragon Dojo' (expected: contains 'Dragon')
      (X)Name = 'Red Dragon Dojo' (expected: doesn't contain 'Dragon')
```
All of them should be quit intuitive to understand.