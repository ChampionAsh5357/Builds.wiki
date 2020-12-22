The repository supports two types of builds: releases and snapshots. Releases are fully fledged builds of my current projects that are signed and uploaded to this repository. Snapshots are similar in nature; however, they are not signed and are known to have bugs or incomplete features. These are both accessible for use as needed.

The repository can be accessed using:
```
http://github.com/ChampionAsh5357/Builds/raw/main
```
From there, you can either append `releases` or `snapshots` to get the current distribution type. The jar can then be obtained like any other maven repository.

## Gradle Script
```gradle
repositories {
    maven {
        name = 'AshMaven'
        url = 'http://github.com/ChampionAsh5357/Builds/raw/main/<dist_type>'
    }
}
```

## POM Framework
```xml
<repositories>
    <repository>
        <name>AshMaven</name>
        <url>http://github.com/ChampionAsh5357/Builds/raw/main/<dist_type></url>
    </repository>
</repositories>
```