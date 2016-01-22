# Assertions
Extended Assertions comes with a set of built in assertions.

## Common assertions
The assertions `IsNotNull()`, `IsNull()` and `IsEqualTo(int)` are applicable to each reference type.
```
dojo.ExAssert(d => d.Member(x => x.Name)  .IsNotNull()
                   d.Member(x => x.Master).FullFills(n => n.Member(x => x.Name).IsNull()
                                                           .Member(x => x.Age) .IsEqualTo(109)));
```
```
Dojo: ( )Name   = 'Takahashis Dojo'            (expected: not null)
      (X)Master = Ninja: (X)Name = 'Takahashi' (expected: null)
                         (X)Age  = 26          (expected: 109)
```

## Boolean assertions
In addition to the built in `IsEqualTo(true)` and `IsEqualTo(false)` it is possible to use the more specific
assertions `IsTrue()` and `IsFalse()`.
```
naruto.ExAssert(n => n.Member(x => x.HasWeapon()).IsTrue()
                      .Member(x => x.IsFemale)   .IsFalse());
```
```
Ninja: ( )HasWeapon() = True  (expected: True)
       ( )IsFemale    = False (expected: False)
```

## Numbers assertions
Beside the already covered `IsEqualTo(IComparable)` assertion the following exist:
```
naruto.ExAssert(n => n.Member(x => x.Age)       .IsBiggerThan(25)
                      .Member(x => x.SkillValue).IsSmallerThan(137.5)
                      .Member(x => x.Age)       .IsInRange(25, 27));
```
```
Ninja: ( )Age        = 26   (expected: bigger than 25)
       ( )SkillValue = 65.4 (expected: smaller than 137.5)
       ( )Age        = 26   (expected: between 25 and 27)
```

## Timespan assertions
is-positive / is-negative
```
workdayNinja.ExAssert(n => n.Member(x => x.Name)  .Printout()
                            .Member(x => x.awake).IsPositive());

asleepNinja.ExAssert(n => n.Member(x => x.Name)  .Printout()
                           .Member(x => x.awake) .IsNegative());
```
```
SleepyNinja: ( )Name = 'Workday Ninja'
             ( )awake = 08:30:15       (expected: positive)

SleepyNinja: ( )Name = 'Asleep Ninja'
             ( )awake = -04:15:45      (expected: negative)
```
is-not-equal
```
workdayNinja.ExAssert(n => n.Member(x => x.awake).IsNotEqualTo(WorkDay());

=> SleepyNinja: (X)awake = 08:30:15 (expected: not 08:30:15)
```
is-close-to
```
workdayNinja.ExAssert(n => n.Member(x => x.awake).IsCloseTo(WorkDay(), 3.Hours());

=> SleepyNinja: ( )awake = 08:30:15 (expected: between 05:30:15 and 11:30:15)
```