Version `1.8` introduces the ability to remove `perf4j` library facilities (if not used) from CAS server by way of modifying CAS server Maven war overlay. These facilities include the perf4j library jar, perf4j log4j appenders includede by default in CAS server, and CAS' implementation of AspectJ aspect using perf4j library to time some internal CAS server side code execution paths. To remove those components, follow the following checklist:

### Remove perf4 library jar from final CAS war

In `pom.xml` of your overlay add the following exclude in the `maven-war-plugin` section:

```xml
...
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-war-plugin</artifactId>
                <version>2.3</version>
                <configuration>
                    ...
                    <overlays>
                        <overlay>
                            <groupId>org.jasig.cas</groupId>
                            <artifactId>cas-server-webapp</artifactId>
                            <excludes>
                                ...
                                <exclude>WEB-INF/lib/perf4j-0.9.14-log4jonly.jar</exclude>
                            </excludes>
                        </overlay>
                    </overlays>
                </configuration>
            </plugin>
...
```