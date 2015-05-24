## Maven Clean Plugin
 
`mvn clean:clean`

```xml
<!-- http://mvnrepository.com/artifact/org.apache.maven.plugins/maven-clean-plugin -->
<plugin>
  <groupId>maven</groupId>
  <artifactId>maven-clean-plugin</artifactId>
  <version>2.6.1</version>
  <executions>
    <execution>
      <id>auto-clean</id>
      <phase>initialize</phase>
      <goals>
        <goal>clean</goal>
      </goals>
      <configuration>
        <!-- Clean Bower components -->
        <!-- mvn clean -Popenshift -->
        <filesets>
          <fileset>
            <followSymlinks>false</followSymlinks>
            <directory>${basedir}/src/main/webapp/WEB-INF/resources/libs</directory>
            <includes>
              <include>**/*</include>
            </includes>
          </fileset>
        </filesets>
      </configuration>
    </execution>
  </executions>
</plugin>
```