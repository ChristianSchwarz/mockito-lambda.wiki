# Latest in maven central

You can browse to see what's the latest version:

 * mockito-core http://repo2.maven.org/maven2/org/mockito/mockito-core
 * mockito-all http://repo2.maven.org/maven2/org/mockito/mockito-all

The artifacts appear in maven central shortly after the release date.

# Example

*For the sake of the example* I will use mockito 1.9.5. *Please note* that the current latest version can be higher. Just update the number accordingly.

*Mockito core* should be preferred for JUnit 4.11+ users and for all devs that use declarative dependency management.

## Gradle

mockito-core
```groovy
//needs extra dependencies: objenesis & hamcrest
dependencies {
  testCompile "org.mockito:mockito-core:1.9.5"
}
```

mockito-all
```groovy
dependencies {
  testCompile "org.mockito:mockito-all:1.9.5"
}
```

## Maven

mockito-core
```xml
<!-- needs extra dependencies: objenesis & hamcrest -->
<dependency>
  <groupId>org.mockito</groupId>
  <artifactId>mockito-core</artifactId>  
  <version>1.9.5</version> 
  <scope>test</scope>
</dependency>
```

mockito-all
```xml
<dependency>
  <groupId>org.mockito</groupId>
  <artifactId>mockito-all</artifactId>
  <version>1.9.5</version>
  <scope>test</scope>
</dependency>
```

# mockito-core VS mockito-all

Mockito-all is a single jar will all dependencies inlined inside (that is: hamcrest and objenesis libs as of June'11).
Mockito-core is just the mockito jar. Use mockito-core if you want to pull a specific version of hamcrest or objenesis.
Mockito-core gives finer control on what jars end up on your classpath. Since maven deals with transitive dependencies 
well maven users can use mockito-core without any extra hassle.