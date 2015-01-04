Recommended way of getting Mockito is declaring a dependency
on "mockito-core" library using your favorite build system.
With [Gradle](http://gradle.org) one can do:

    repositories { jcenter() }
    dependencies { testCompile "org.mockito:mockito-core:1.+" }

Maven users can declare a [dependency on mockito-core](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.mockito%22%2C%20a%3A%22mockito-core%22).
Mockito is automatically published to [Bintray's jcenter](http://jcenter.bintray.com/org/mockito/mockito-core)
and synced to the Maven Central Repository.

Legacy builds with manual dependency management can use 1.* "mockito-all" distribution.
It can be downloaded from Mockito's Bintray repository or Bintray's jcenter. 
"mockito-all" distribution has been discontinued in Mockito 2.0.