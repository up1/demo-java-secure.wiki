# Dependency Tracking
* https://dependencytrack.org/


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