## Bash
- [Comparison Operators](http://www.tldp.org/LDP/abs/html/comparison-ops.html)
- [AngularJS Performance in Large Applications](https://www.airpair.com/angularjs/posts/angularjs-performance-large-applications)

## Maven

### Maven Default Lifecycle Phases

- [Maven Default Lifecycle Phases](http://www.avajava.com/tutorials/lessons/what-are-the-phases-of-the-maven-default-lifecycle.html)

> You can't call the life-cycle-phase itself but you can call the goals of the plugins which are bound to the life-cycle-phases.

```bash
# You must specify a valid lifecycle phase or a goal in the format <plugin-prefix>:<goal> or <plugin-group-id>:<plugin-artifact-id>[:<plugin-version>]:<goal>

mvn compile:testCompile
mvn failsafe:integration-test
```

- [Specifying a Plugin's Prefix](https://maven.apache.org/guides/introduction/introduction-to-plugin-prefix-mapping.html) (If your plugin's artifactId fits this pattern, Maven will automatically map your plugin to the correct prefix in the metadata stored within your plugin's groupId path on the repository.)

**Example**

```xml
<plugin>
  <groupId>com.github.eirslett</groupId>
  <artifactId>frontend-maven-plugin</artifactId>
  <version>0.0.29</version>
  <configuration>
    <installDirectory>target</installDirectory>
  </configuration>
  <executions>
    <execution>
      <id>bower install</id>
      <goals>
        <goal>bower</goal>
      </goals>
      <phase>generate-resources</phase>
      <configuration>
        <arguments>install</arguments>
      </configuration>
    </execution>
  </executions>
</plugin>
```

`frontend-maven-plugin` follows the name convention `${prefix}-maven-plugin`, so we can execute the bower task with `mvn frontend:bower`.

1. validate
1. generate-sources
1. process-sources
1. generate-resources
1. process-resources
1. compile
1. process-classes
1. generate-test-sources
1. process-test-sources
1. generate-test-resources
1. process-test-resources
1. test-compile
1. test
1. prepare-package (Maven 2.1+)
1. package
1. pre-integration-test
1. integration-test
1. post-integration-test
1. verify
1. install
1. deploy

### Tomcat

- Definition of users: `C:\Users\Benny\AppData\Roaming\NetBeans\dev\apache-tomcat-8.0.20.0_base\conf\tomcat-users.xml`
- Admin users need the following roles: `manager-script,admin`

### Javadoc

- [Javadoc Guidelines](https://dev.liferay.com/participate/javadoc-guidelines)