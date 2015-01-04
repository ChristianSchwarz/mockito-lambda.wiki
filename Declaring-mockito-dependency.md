Recommended way of getting Mockito is declaring a dependency
on "mockito-core" library using your favorite build system.
With [Gradle](http://gradle.org) one can do:

    repositories { jcenter() }
    dependencies { testCompile "org.mockito:mockito-core:1.+" }

Maven users can declare a [dependency on mockito-core](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.mockito%22%2C%20a%3A%22mockito-core%22).
Mockito is automatically published to [Bintray's jcenter](http://jcenter.bintray.com/org/mockito/mockito-core)
and synced to the Maven Central Repository.

Legacy builds that use Mockito 1.* can use might use mockito-all package that can be downloaded from [Mockito's Bintray repository](https://bintray.com/szczepiq/maven/mockito/_latestVersion)
or [Bintray's jcenter](http://jcenter.bintray.com/org/mockito/mockito-all).
"mockito-all" distribution has been [discontinued](https://github.com/mockito/mockito/issues/153) in Mockito 2.0.