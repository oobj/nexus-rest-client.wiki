# Contents
1. [Library Internal Data types](#library-internal-data-types)
   * [GAV](#gav)
   * [GAVR](#gavr)
   * [ArtifactMavenResolveParameters](#artifactmavenresolveparameters)
2. [Features](#features)
   * [Get Maven Artifact Content]()
   * [Get Maven Artifact Content Asynchronously]()
   * [Query Maven Artifact 'POM Model']()
   * [Query Maven Artifact Metadata]()
   * [Query Maven Artifact Details]()
3. [Exceptions](#exceptions)


***

## Library Internal Data types
There are some library internal data types that deserves some attention.

All of them is used to represent an artifact and will be used as argument to `NexusService` interface

### GAV
GAV stands for `groupId`:`artifactId`:`version`. It's a concept [inherited from Apache Maven](https://maven.apache.org/pom.html#Maven_Coordinates), used to identify artifacts (projects).

The GAV is mandatory for any Maven project.

In this library, the GAV information is represented by [`GAV` class](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/model/maven/GAV.java).

An example of how represent the following artifact `com.mycompany`:`my-project`:`1.0.0`:

```java
GAV myArtifact = new GAV();

myArtifact.setGroupId("com.mycompany");
myArtifact.setArtifactId("my-project");
myArtifact.setVersion("1.0.0");
```

### GAVR
GAVR stands for `groupId`:`artifactId`:`version`:`repository`. It's basically [`GAV`](#gav) + repository.

Sonatype Nexus is a repository manager. The `repository` additional information comes from the concept that components (artifacts) lives in repositories. In other words, a repository it's a collection of artifacts.

There are many examples of repositories on internet, like:

* [Central Repository](https://search.maven.org/) (also known as Maven Central), for Maven artifacts
* [Maven Repository.com](http://mvnrepository.com/), for Maven artifacts
* [NuGet Gallery](https://www.nuget.org/), for .NET packages
* [RubyGems.org](http://rubygems.org), for Ruby gems
* [npmjs.org](https://www.npmjs.com/), for Javascript components

In this library, the GAVR information is represented by [`GAVR` class](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/model/nexus/GAVR.java).
Actually, `GAVR extends GAV`.

An example of how represent the following artifact `com.mycompany`:`my-project`:`1.0.0` in a given repository is quite bit different from `GAV`:

```java
// Now you have the option to set the repository
GAVR myArtifact = new GAVR("com.mycompany", "my-project", "1.0.0", "releases");
```
Notice that `GAVR` class doesn't have a public-no-args constructor.

### ArtifactMavenResolveParameters
This is an "extension" of [GAVR](#gavr). It's the information used to query at the [Nexus Core Rest API - Artifact Maven Resolve Endpoint](https://repository.sonatype.org//nexus-restlet1x-plugin/default/docs/path__artifact_maven_resolve.html)

Beyond GAVR, there is 3 more optional information:

* [Packaging](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/model/maven/Packaging.java)
* [Classifier](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/model/maven/Classifier.java)
* [Extension](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/model/nexus/Extension.java)

To create an instance of this class, you must use a specific builder: the [ArtifactMavenResolveParametersBuilder](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/model/nexus/ArtifactMavenResolveParametersBuilder.java). See how:

```java
ArtifactMavenResolveParameters amrp =
        new ArtifactMavenResolveParametersBuilder("com.mycompany", "my-project", "1.0.0", "release")
        .build();
```

You can also set packaging, classifier and/or extension information during the building process:
```java
ArtifactMavenResolveParameters amrp =
        new ArtifactMavenResolveParametersBuilder("com.mycompany", "my-project", "1.0.0", "release")
         .packaging(myPackaging)
         .classifier(classifier)
         .extension(extension)
         .build();
```

The `ArtifactMavenResolveParametersBuilder.build()` method invocation can produce an `IllegalArgumentException` ([see Javadoc for more details](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/model/nexus/ArtifactMavenResolveParametersBuilder.java)).

## Features
### Get Maven Artifact Content
This method will download a Maven artifact.

### Get Maven Artifact Content Asynchronously
This method will download a Maven artifact in a asynchronous request.

After invoke this method, you will receive a `Future<javax.ws.rs.core.Response>`

Recommended for large artifact files.

### Query Maven Artifact 'POM Model'

Return a POM Model

**CAUTION**: Actually, it isn't the real POM Model, [as explained here](https://repository.sonatype.org/nexus-restlet1x-plugin/default/docs/path__artifact_maven.html).

### Query Maven Artifact Metadata

Return the `maven-metadata.xml` file, marshalled in a `MavenMetadata` object.

### Query Maven Artifact Details

Return the artifact details, marshalled in an `ArtifactResolveResource` object.

## Exceptions

All methods on `NexusService` interface may throw only 2 checked-exceptions:

* [`AuthenticationException`](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/exception/AuthenticationException.java): when there is a failure during the Nexus authentication.
* [`ArtifactNotFoundException`](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/exception/ArtifactNotFoundException.java): when the requested artifact was not found on Nexus.