**Code Duplicates**

org.mockito.internal.configuration.SpyAnnotationEngine.assertNoIncompatibleAnnotations(Class, Field, Class...)
org.mockito.internal.configuration.injection.scanner.InjectMocksScanner.assertNoAnnotations(Field, Class...)


**Simplification**

* use Arrays.equals(Object[],Object[]) here -> [InvocationMatcher.hasSameMethod(..)](https://github.com/mockito/mockito/blob/master/src/main/java/org/mockito/internal/invocation/InvocationMatcher.java#L107)

* replace [MockUtil.isMockitoMock()](https://github.com/mockito/mockito/blob/master/src/main/java/org/mockito/internal/util/MockUtil.java#L75) with MockUtil.isMock()
 
* JUnitFailureHacker.isEmtpy() shozuld use String.isEmpty()

** Mockito IDE PlugIn **

Should find common errors while coding.

create an error marker at line when...
* a class annotated with `@Mock` is final
* a when clausle contains only the mock but no method call -> `when(mock).then(..)` instead of `when(mock.call()).then(..)`

 

