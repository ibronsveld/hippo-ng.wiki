# Build and install the plugin
To install the plugin, first clone the project on your local system. 
After this, install the plugin in your local maven repo by using ```mvn install```.

# Add the plugin to your project
To add the plugin to your Hippo project, navigate to the CMS project and add the following lines to the pom.xml

```xml
<dependency>
   <groupId>org.onehippo.forge.angular</groupId>
    <artifactId>hippo-ng</artifactId>
   <version>${hippo-ng.version}</version>
</dependency>
```

Replace the hippo-ng.version with the correct number or add the right version to the main pom.xml as a property (this could be considered to be a best practice anyways).