# Contents
1. Nexus Rest Client Data types
   * [GAV](#gav)
   * [GAVR](#gavr)
   * [ArtifactMavenResolveParameters](#artifactmavenresolveparameters)
2. Features
   * [Get Maven Artifact Content]()
   * [Get Maven Artifact Content Asynchronously]()
   * [Query Maven Artifact 'POM Model']()
   * [Query Maven Artifact Metadata]()
   * [Query Maven Artifact Details]()

***

## Nexus Rest Client Data types

### GAV
GAV stands for `groupId`:`artifactId`:`version`. It's a concept [inherited from Apache Maven](https://maven.apache.org/pom.html#Maven_Coordinates), used to identify artifacts (projects).

The GAV is mandatory for any Maven project.

In this library, the GAV information is represented by [`GAV` class](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/model/maven/GAV.java).

An example of how represent the following artifact `com.mycompany`:`my-artifact`:`1.0.0-SNAPSHOT`:

```java
GAV myArtifact = new GAV();

myArtifact.setGroupId("com.mycompany");
myArtifact.setArtifactId("my-artifact");
myArtifact## .setVersion("1.0.0-SNAPSHOT");
```

### GAVR
GAVR stands for `groupId`:`artifactId`:`version`:`repository`. It's basically `GAV`+repository.

Sonatype Nexus is a repository manager. The `repository` additional information comes from the concept that components (artifacts) lives in repositories. In other words, a repository it's a collection of artifacts.

There are many examples of repositories on internet, like:

* [Central Repository](https://search.maven.org/) (also known as Maven Central), for Maven artifacts
* [Maven Repository.com](http://mvnrepository.com/), for Maven artifacts
* [NuGet Gallery](https://www.nuget.org/), for .NET packages
* [RubyGems.org](http://rubygems.org), for Ruby gems
* [npmjs.org](https://www.npmjs.com/), for Javascript components

In this library, the GAVR information is represented by [`GAVR` class](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/model/nexus/GAVR.java).
Actually, `GAVR extends GAV`.

### ArtifactMavenResolveParameters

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