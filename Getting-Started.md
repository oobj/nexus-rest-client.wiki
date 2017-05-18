# Contents
1. [Building](#building)
1. [Importing](#importing)
1. [Using](#and-finally-using-the-library)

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



## And finally, using the library

The main interface on this library is the `NexusService` interface.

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