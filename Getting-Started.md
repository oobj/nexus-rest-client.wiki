# Contents
1. [Building](#building)
1. [Importing](#importing)
1. [Setting your Nexus credentials](#setting-your-nexus-credentials)
1. [And finally, using the library](#and-finally-using-the-library)

## Building

Just run a `mvn install` command and it's done.

## Importing

To import the library to your project using Maven, you must add the following snippet to your `pom.xml` `<dependencies>`section:

```xml
<dependency>
    <groupId>br.com.oobj</groupId>
    <artifactId>nexus-rest-client</artifactId>
    <version>${nexus-rest-client.version}</version>
</dependency>
```

Where `nexus-rest-client.version` is the version chosen by you.

## Setting your Nexus credentials

First of all, you must have to set some informations about your Nexus target installation, like URL address, login and password.


To configure these information, you must define the following properties during your Maven build:

* `nexus.url`
* `nexus.username`
* `nexus.password`

Theses keys will be replaced in the [`nexus.properties` file](https://github.com/oobj/nexus-rest-client/blob/master/src/main/resources/nexus.properties).
To assure a high level of security, this user credentials can be read-only.

A fashioned way to describe this properties is via Maven profiles.
For more information about Maven properties during the build, please read the [Maven documentation](http://maven.apache.org/guides/introduction/introduction-to-profiles.html).

## And finally, using the library

The main interface on this library is the [`NexusService` interface](https://github.com/oobj/nexus-rest-client/blob/master/src/main/java/br/com/oobj/nexus/service/NexusService.java).

To use the service, you probally have to inject this in your code, like this:

```java
@Component
public MySpringComponent {
    
    private final NexusService nexusService;

    @Inject
    public MySpringComponent(NexusService nexusService) {
        this.nexusService = nexusService;
    }
}
```