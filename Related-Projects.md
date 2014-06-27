## Springockito
A Spring framework extension that simplifies creation of the mocks in the spring xml context files, ex:

```xml
<mockito:mock class="java.util.Date" id="mockedDate" /> <mockito:spy id="beanToBeSpied" />
```

The project [homepage](https://bitbucket.org/kubek2k/springockito/wiki/Home)

## Springockito-annotations
An Spring framework extension that pushes former approach even further - all the configuration is annotations based - no need to create special mock overriding contexts. More info [here](https://bitbucket.org/kubek2k/springockito/wiki/springockito-annotations)

## Mockito-collections

Project to investigate the possibility of injecting objects into _Collections_ using generics to determine which objects and mock especially can be placed into the _Collections_. 

```java
@InjectMocks private MyDelegate delegate;
@Mock private MyListener listener1;
@Mock private MyListener listener2;

@Before public void setup() { MockitoCollectionAnnotations.inject(this);}
```

See [here](https://github.com/jameskennard/mockito-collections/) to read more about it.

### Spock Subjects-Collaborators Extension
Spock subject-collaborators extension is a port of the Mockito's @InjectMocks functionality for [Spock](http://code.google.com/p/spock/).

It allows you to annotate your objects (most preferably system under test) with @Subject annotation (In Mockito it would be @InjectMocks). Any object that you would like to have injected to your @Subject annotated object you have to annotate with @Collaborator. The main difference between the approaches is such that here in Spock you have to create mocks manually and in Mockito @Mock annotation does that for you. Below you have an example of how to use it (remember that Spock is a groovy based testing framework).

```groovy
package com.blogspot.toomuchcoding.spock.subjcollabs

import spock.lang.Specification
import com.blogspot.toomuchcoding.spock.subjcollabs.Collaborator
import com.blogspot.toomuchcoding.spock.subjcollabs.Subject

class ConstructorInjectionSpec extends Specification {

    public static final String TEST_METHOD_1 = "Test method 1"

    SomeOtherClass someOtherClassNotToBeInjected = Mock()

    @Collaborator
    SomeOtherClass someOtherClass = Mock()

    @Subject
    SomeClass systemUnderTest

    def "should inject collaborator into subject"() {
        given:
        someOtherClass.someMethod() >> TEST_METHOD_1

        when:
        String firstResult = systemUnderTest.someOtherClass.someMethod()

        then:
        firstResult == TEST_METHOD_1
        systemUnderTest.someOtherClass == someOtherClass
    }


    class SomeClass {
        SomeOtherClass someOtherClass

        SomeClass(SomeOtherClass someOtherClass) {
            this.someOtherClass = someOtherClass
        }
    }

    class SomeOtherClass {
        String someMethod() {
            "Some other class"
        }
    }

}
```

See [here](https://github.com/marcingrzejszczak/spock-subjects-collaborators-extension) to read more about it.