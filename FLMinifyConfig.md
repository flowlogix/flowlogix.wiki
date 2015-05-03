# Sample Configuration of minify plugin to minify resources #

```
<plugin>
    <groupId>com.samaxes.maven</groupId>
    <artifactId>minify-maven-plugin</artifactId>
    <version>1.7.2</version>
    <executions>
        <execution>
            <id>default-minify</id>
            <phase>prepare-package</phase><!-- When omitted defaults to <phase>process-resources</phase> -->
            <configuration>
                <charset>UTF-8</charset>
                <webappSourceDir>${basedir}/target/${project.artifactId}</webappSourceDir>
                <cssSourceDir>resources</cssSourceDir>
                <jsSourceDir>resources</jsSourceDir>
                <cssSourceIncludes>
                    <cssSourceInclude>**/*.css</cssSourceInclude>
                </cssSourceIncludes>
                <cssSourceExcludes>
                    <cssSourceExclude>**/*.min.css</cssSourceExclude>
                </cssSourceExcludes>
                <jsSourceIncludes>
                    <jsSourceInclude>**/*.js</jsSourceInclude>
                </jsSourceIncludes>
                <jsSourceExcludes>
                    <jsSourceInclude>**/*.min.js</jsSourceInclude>
                </jsSourceExcludes>
                <jsEngine>CLOSURE</jsEngine>
                <skipMerge>true</skipMerge>
            </configuration>
            <goals>
                <goal>minify</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```
