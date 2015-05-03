# Example CoffeeScript Configuration #

```
<plugin>
    <groupId>com.github.iron9light</groupId>
    <artifactId>coffeescript-maven-plugin</artifactId>
    <version>1.1.2</version>
    <configuration>
        <srcDir>${project.basedir}/src/main/webapp/resources</srcDir>
        <outputDir>${basedir}/target/${project.artifactId}/resources</outputDir>
        <bare>false</bare>
        <modifiedOnly>true</modifiedOnly>
        <allowedDelete>true</allowedDelete>
        <compilerUrl></compilerUrl>
    </configuration>
    <executions>
        <execution>
            <id>coffeescript</id>
            <phase>generate-resources</phase>
            <goals>
                <goal>compile</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```
