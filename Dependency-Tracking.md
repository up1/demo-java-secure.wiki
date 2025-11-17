# Dependency Tracking
* https://dependencytrack.org/
* [SBOM](https://en.wikipedia.org/wiki/Software_supply_chain)
  * Code and dependencies
  * Development tools and processes
  * Third-party components
  * Build and assembly
  * Distribution and delivery
  * Operations

## Config Spring Boot project
* https://spring.io/blog/2024/05/24/sbom-support-in-spring-boot-3-3

File pom.xml
```
<!-- add sbom -->
<plugin>
    <groupId>org.cyclonedx</groupId>
    <artifactId>cyclonedx-maven-plugin</artifactId>
</plugin>
```

## Build
```
$mvnw clean package
```

Result in `target/classes/META-INF/sbom/application.cdx.json`