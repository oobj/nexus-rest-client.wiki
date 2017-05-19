# Contents

1. [First things first](#first-things-first)
1. Examples of usage
   * [Getting a Maven artifact content]()
   * [Querying a Maven Artifact 'POM Model']()
   * [Querying a Maven Artifact Metadata]()
   * [Querying a Maven Artifact Details]()

## First things first
If you don't read [Getting started](https://github.com/oobj/nexus-rest-client/wiki/Getting-Started) and [Features](https://github.com/oobj/nexus-rest-client/wiki/Features) Wiki pages yet, probably you are missing something.

Please, calm down and read it before we move on.

## Examples of usage
Further, we assume that you import the library and setup everything.

We gonna use the following artifact as example:

* `groupId`: `org.sonatype.nexus` 
* `artifactId`: `nexus-oss`
* Nexus repository URL: https://repository.sonatype.org

### Getting a Maven artifact content

### Querying a Maven Artifact 'POM Model'

### Querying a Maven Artifact Metadata
Sometimes you wanna know some artifact metadata information, like:

* how many versions are available? who are them?
* what is the latest release?
* when the latest release was... released?

For answering these question, you can do something like this:

```java
MavenMetadata mavenMetadata;
try {
	mavenMetadata = nexusService.queryMavenArtifactMetaData("org.sonatype.nexus", "nexus-oss");
} catch (AuthenticationException | ArtifactNotFoundException e) {
	LOGGER.error("Ops... Nexus integration gonna wild!", e);
	throw e;
}
```
The following XML will be returned by Nexus:

```xml
<metadata>
	<groupId>org.sonatype.nexus</groupId>
	<artifactId>nexus-oss</artifactId>
	<versioning>
		<latest>3.0.0.UBER-SNAPSHOT</latest>
		<release>3.0.0-b2015061001</release>
		<versions>
			<version>2.5.0-SNAPSHOT</version>
			<version>2.6.0-SNAPSHOT</version>
			<version>2.6.0-01</version>
			<version>2.6.0-05</version>
			<version>2.6.1-SNAPSHOT</version>
			<version>2.6.1-01</version>
			<version>2.6.1-02-SNAPSHOT</version>
			<version>2.6.1-02</version>
			<version>2.6.1-03-SNAPSHOT</version>
			<version>2.6.2-01</version>
			<version>2.6.3-SNAPSHOT</version>
			<version>2.6.3-01</version>
			<version>2.6.3-02-SNAPSHOT</version>
			<version>2.6.4-02-SNAPSHOT</version>
			<version>2.6.4-02</version>
			<version>2.6.4-03-SNAPSHOT</version>
			<version>2.6.4-03</version>
			<version>2.6.4-04-SNAPSHOT</version>
			<version>2.7.0-m1</version>
			<version>2.7.0-m2</version>
			<version>2.7.0-m3</version>
			<version>2.7.0-m4</version>
			<version>2.7.0-SNAPSHOT</version>
			<version>2.7.0-01</version>
			<version>2.7.0-02</version>
			<version>2.7.0-03</version>
			<version>2.7.0-04</version>
			<version>2.7.0-05</version>
			<version>2.7.0-06</version>
			<version>2.7.1-SNAPSHOT</version>
			<version>2.7.1-01</version>
			<version>2.7.2-SNAPSHOT</version>
			<version>2.7.2-01</version>
			<version>2.7.2-02</version>
			<version>2.7.2-03</version>
			<version>2.8.0-SNAPSHOT</version>
			<version>2.8.0-01</version>
			<version>2.8.0-05</version>
			<version>2.8.1-SNAPSHOT</version>
			<version>2.8.1-01</version>
			<version>2.9.0-SNAPSHOT</version>
			<version>2.9.0-01</version>
			<version>2.9.0-04</version>
			<version>2.9.1-SNAPSHOT</version>
			<version>2.9.1-01</version>
			<version>2.9.1-02</version>
			<version>2.9.2-SNAPSHOT</version>
			<version>2.9.2-01</version>
			<version>2.10.0-SNAPSHOT</version>
			<version>2.10.0-01</version>
			<version>2.10.0-02</version>
			<version>2.11.0-SNAPSHOT</version>
			<version>2.11.0-01</version>
			<version>2.11.0-02</version>
			<version>2.11.1-SNAPSHOT</version>
			<version>2.11.1-01</version>
			<version>2.11.2-SNAPSHOT</version>
			<version>2.11.2-01</version>
			<version>2.11.2-03</version>
			<version>2.11.2-04</version>
			<version>2.11.2-06</version>
			<version>2.11.3-SNAPSHOT</version>
			<version>2.11.3-01</version>
			<version>2.11.4-SNAPSHOT</version>
			<version>2.11.4-01</version>
			<version>3.0.0-b2014101001</version>
			<version>3.0.0-b2015020701</version>
			<version>3.0.0-b2015061001</version>
			<version>3.0.0-SNAPSHOT</version>
			<version>3.0.0.UBER-SNAPSHOT</version>
		</versions>
		<lastUpdated>20150731190450</lastUpdated>
	</versioning>
</metadata>
```
And it will be unmarshalled as a `MavenMetadata` object.

With `MavenMetadata` object in hands, you can do the following:

```java
String latest = mavenMetadata.getVersioning().getLatest();

// latest value now is "3.0.0.UBER-SNAPSHOT"
```

### Querying a Maven Artifact Details