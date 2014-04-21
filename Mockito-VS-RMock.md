I was asked to provide some comparison with [RMock](http://rmock.sourceforge.net/documentation/xdoc.html) library. I was never an _RMock_ user so the comparison may not be perfect. Don't hesitate to give feedback.

Also, bear in mind that this is just a syntax-wise comparison. Mockito is actually a spying framework disguised into a mocking framework. This means that there is a big difference in the style of testing. You can read more about it on Mockito pages or on [Szczepan's blog](http://monkeyisland.pl/category/mockito).

## Verifying the method was called

```java
//RMock:
Runnable runnable = (Runnable)mock(Runnable.class);
runnable.run();
startVerification();
//run
```

```java
//Mockito:
Runnable runnable = mock(Runnable.class);
//run
verify(runnable).run();
```

* RMock seems to be very similar to EasyMock, it also uses Record/Playback pattern
* RMock has additional testing features that can be used for state testing. E.g: `assertThat` syntax similar to [Hamcrest](http://code.google.com/p/hamcrest). Mockito uses hamcrest.

## Setting return value

```java
//RMock:
mock.getStuff();
modify().returnValue(stuff);
startVerification();
//run
```

```java
//Mockito:
when(mock.getStuff()).thenReturn(stuff);
//run
```

## Called at least once

```java
//RMock
runnable.run()
modify().multiplicity(expect.atLeastOnce());
startVerification();
//run
```

```java
//Mockito:
//run
verify(runnable, atLeastOnce()).run();
```

## Flexible argument matching

```java
//RMock:
mock.twoArguments("anything", someObj);
modify().args(is.ANYTHING, is.AS_RECORDED);
startVerification();
//run
```

```java
//Mockito:
//run
verify(mock).twoArguments(anyString(), eq(someObj));
```

## Void method to throw

```java
//RMock:
runnable.run();
modify().throwException(exc);
startVerification();
//run
```

```java
//Mockito:
doThrow(exc).when(runnable).run();
//run
```