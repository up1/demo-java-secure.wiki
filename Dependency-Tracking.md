# Dependency Tracking
* https://dependencytrack.org/

## Config Spring Boot project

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