The Ivy XML provider sources versions from the dependencies section of an Ivy module descriptor.

As noted in the [file-based providers](https://github.com/nebula-plugins/nebula-dependency-recommender/wiki/File-Based-Providers) documentation, Ivy XML providers can be loaded from local files, URIs, URLs, dependency artifacts, and the plain `InputStream`.

```groovy
apply plugin: 'java'
apply plugin: 'nebula-dependency-recommender'

repositories { ivy { ... } }

dependencyRecommendations {
   mavenBom module: 'sample:sample:1.0'
}

dependencies {
   compile 'commons-logging:commons-logging'
   compile 'commons-configuration:commons-configuration'
}
```