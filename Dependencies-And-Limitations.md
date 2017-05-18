# Contents

1. [Dependencies](#dependencies)
   1. [Test dependencies](#test-dependencies)
   2. [Maven plugins](#maven-plugins)
2. [Limitations](#limitations)
   1. [You'll need Spring](#youll-need-spring)
   2. [i18n](#i18n)


## Dependencies
This library depends on:

* [Java 8](http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html) (compile)
* [Spring Boot v1.5.2.RELEASE](http://docs.spring.io/spring-boot/docs/1.5.2.RELEASE/reference/htmlsingle/)
* [Spring Framework (Core, Context, Web, OXM) v4.3.7.RELEASE](http://docs.spring.io/spring/docs/4.3.7.RELEASE/spring-framework-reference/htmlsingle/)
* [Jersey Client v2.23.1](https://github.com/jersey/jersey)
* [sl4j-api and slf4j-log4j12, both v1.7.24](https://www.slf4j.org/)

### Test dependencies
* [junit v4.12](http://junit.org/junit4/)
* [Spring Boot Starter Test v1.5.2.RELEASE](http://docs.spring.io/spring-boot/docs/1.5.2.RELEASE/reference/htmlsingle/#boot-features-testing)

### Maven plugins:

| Plugin name | Version | Purpose |
| ------| ---- | -----|
| [jaxb2-maven-plugin](http://www.mojohaus.org/jaxb2-maven-plugin/Documentation/v2.2/example_xjc_basic.html) | 2.2 | Generate JAXB source from Apache Maven and Sonatype Nexus .xsd files |
| [maven-resources-plugin](https://maven.apache.org/plugins/maven-resources-plugin/index.html) | 3.0.2 | Apply the UTF-8 encoding|
| [maven-compiler-plugin](https://maven.apache.org/plugins/maven-compiler-plugin/) | 3.6.1 | Compile the Java source-code |


***


## Limitations

### You'll need Spring
(Un)Fortunately, this is a Java-Spring-based-library.

So, to use it your project must be Spring-based.

## i18n
Since the beginning, we take care about internationalized messages.

Nowadays, the library supports both English and Portuguese-BR languages.

If you already adopted i18n in your project, then you must have add the `classpath:i18n/messages` as a basename for your Spring `ResourceBundleMessageSource`.

```java
@Bean
public ReloadableResourceBundleMessageSource messageSource() {
	ReloadableResourceBundleMessageSource messageSource = new ReloadableResourceBundleMessageSource();
	messageSource.setBasenames("classpath:locale/messages", "classpath:i18n/messages");
	messageSource.setDefaultEncoding("UTF-8");
	messageSource.setFallbackToSystemLocale(false);
	return messageSource;
}
```
Notice that`classpath:locale/messages` is supposed to be your default basename and `classpath:i18n/messages` it's from Nexus Rest Client.