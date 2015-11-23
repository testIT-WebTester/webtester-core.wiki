# Dependencies

Until we are on Maven Central you can download WebTester's artifacts from NovaTec's public repository.

## Maven
```xml
<repository>
    <id>novatec</id>
    <name>NovaTec Public Repository</name>
    <url>http://repository.novatec-gmbh.de/content/repositories/novatec/</url>
</repository>

<dependency>
    <groupId>info.novatec.testit</groupId>
    <artifactId>webtester-core</artifactId>
    <version>1.0.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>info.novatec.testit</groupId>
    <artifactId>webtester-support-assertj</artifactId>
    <version>1.0.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>info.novatec.testit</groupId>
    <artifactId>webtester-support-chrome</artifactId>
    <version>1.0.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>info.novatec.testit</groupId>
    <artifactId>webtester-support-firefox</artifactId>
    <version>1.0.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>info.novatec.testit</groupId>
    <artifactId>webtester-support-hamcrest</artifactId>
    <version>1.0.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>info.novatec.testit</groupId>
    <artifactId>webtester-support-ie</artifactId>
    <version>1.0.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>info.novatec.testit</groupId>
    <artifactId>webtester-support-junit</artifactId>
    <version>1.0.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>info.novatec.testit</groupId>
    <artifactId>webtester-support-spring4</artifactId>
    <version>1.0.0</version>
    <scope>test</scope>
</dependency>
```

## Gradle

```groovy
repositories {
    maven {
        url "http://repository.novatec-gmbh.de/content/repositories/novatec/"
    }
}

dependencies {
    testCompile group: 'info.novatec.testit', name: 'webtester-core', version: '1.0.0'
    testCompile group: 'info.novatec.testit', name: 'webtester-support-assertj', version: '1.0.0'
    testCompile group: 'info.novatec.testit', name: 'webtester-support-chrome', version: '1.0.0'
    testCompile group: 'info.novatec.testit', name: 'webtester-support-firefox', version: '1.0.0'  
    testCompile group: 'info.novatec.testit', name: 'webtester-support-hamcrest', version: '1.0.0'
    testCompile group: 'info.novatec.testit', name: 'webtester-support-ie', version: '1.0.0'
    testCompile group: 'info.novatec.testit', name: 'webtester-support-junit', version: '1.0.0'
    testCompile group: 'info.novatec.testit', name: 'webtester-support-spring4', version: '1.0.0'
}
```