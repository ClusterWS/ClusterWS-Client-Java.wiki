# Installation
There are two ways to install ClusterWS Client Java library

## Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.github.ClusterWS</groupId>
    <artifactId>ClusterWS-Client-Java</artifactId>
    <version>1.5.0</version>
</dependency>
```

## Gradle
```Gradle
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
	
dependencies {
    compile 'com.github.ClusterWS:ClusterWS-Client-Java:1.5.0'
}
```