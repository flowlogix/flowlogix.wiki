# Example LessCSS Configuration #

```
<plugin>
    <groupId>org.lesscss</groupId>
    <artifactId>lesscss-maven-plugin</artifactId>
    <version>1.7.0.1.1</version>
    <configuration>
        <sourceDirectory>${project.basedir}/src/main/webapp/resources</sourceDirectory>
        <outputDirectory>${basedir}/target/${project.artifactId}/resources</outputDirectory>
        <compress>${resources.compress}</compress>
    </configuration>
    <executions>
        <execution>
            <goals>
                <goal>compile</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```
