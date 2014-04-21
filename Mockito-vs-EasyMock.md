Again, hats down before the _EasyMock_ gang (record-playback is one of the coolest ideas I came across) - **THANKS!!!** Mockito started off as an _EasyMock_ fork but we evolved too much and we don't share any code with _EasyMock_. Most of the logic was rewritten, some of the code was also inspired by _jMock_ (like the excellent `ClassImposterizer`).

## EasyMock

```java   
import static org.easymock.classextension.EasyMock.*;

List mock = createNiceMock(List.class);

expect(mock.get(0)).andStubReturn("one");
expect(mock.get(1)).andStubReturn("two");
mock.clear();

replay(mock);

someCodeThatInteractsWithMock();

verify(mock); 
```

## Mockito
 		
```java
import static org.mockito.Mockito.*;

List mock = mock(List.class);

when(mock.get(0)).thenReturn("one");
when(mock.get(1)).thenReturn("two");

someCodeThatInteractsWithMock();

verify(mock).clear();                       
```
  
## Similarities

* Allow the same level verification as _EasyMock_ (unexpected invocations, redundant invocations, verification in order) 
* Argument matchers (`anyInt()`, `anyObject()`, etc.)

## Differences
 
* No record/replay modes - no need for them. There only 2 things you can do with Mockito mocks - **verify** or **stub**. Stubbing goes before execution and verification afterwards.

* All mocks are _nice_ (even somehow nicer, because collection-returning methods return empty collections instead of nulls). Even though mocks are nice, you can verify them as strictly as you want and detect any unwanted interaction.

* Explicit language for better readability: `verify()` and `when()` VS the mixture of `expect(mock.foo())` and `mock.foo()` (plain method call without _expect_). I'm sure some of you will find this argument subjective :)

* Simplified stubbing model - stubbed methods replay all the time with stubbed value no matter how many times they are called. Works exactly like EasyMock's `andStubReturn()`, `andStubThrow()`. Also, you can stub with different return values for different arguments (like in EasyMock). 

* Verification of stubbed methods is optional because usually it's more important to test if the stubbed value is used correctly rather than where's it come from.

* Verification is explicit - verification errors point at line of code showing what interaction failed.

* Verification in order is flexible and doesn't require to verify every single interaction.

* Custom argument matchers use hamcrest matchers, so you can use your existing hamcrest matchers. (EasyMock can also integrate with Hamcrest though it is not a part of EasyMock but Hamcrest. See the [documentation of Hamcrest](https://code.google.com/p/hamcrest/wiki/Tutorial)).

## Verification in order  

### EasyMock
    
```java
Control control = createStrictControl();

List one = control.createMock(List.class);
List two = control.createMock(List.class);

expect(one.add("one")).andReturn(true);
expect(two.add("two")).andReturn(true);

control.replay();

someCodeThatInteractsWithMocks();

control.verify();	
```		
  
### Mockito
  
```java
List one = mock(List.class);
List two = mock(List.class);

someCodeThatInteractsWithMocks();

InOrder inOrder = inOrder(one, two);
                                                          
inOrder.verify(one).add("one");
inOrder.verify(two).add("two");
```
  
## Stubbing void methods

### EasyMock

```java
List mock = createNiceMock(List.class);

mock.clear();
expectLastCall().andThrow(new RuntimeException());

replay(mock);
```
  
### Mockito

```java
List mock = mock(List.class);

doThrow(new RuntimeException()).when(mock).clear();
```
  
## Exact number of times verification and argument matchers

### EasyMock

```java
List mock = createNiceMock(List.class);						

mock.clear();
expectLastCall().times(3);

expect(mock.add(anyObject())).andReturn(true).atLeastOnce();				

replay(mock);								

someCodeThatInteractsWithMock();							

verify(mock);	  
```  
  
### Mockito
                                                               
```java
List mock = mock(List.class);        

someCodeThatInteractsWithMock();                 

verify(mock, times(3)).clear();
verify(mock, atLeastOnce()).add(anyObject());      
```