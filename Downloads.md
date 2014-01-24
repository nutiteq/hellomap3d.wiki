###  SDK Releases

* [nutiteq-3d-sdk-2.3.0.jar](https://repository-nutiteq.forge.cloudbees.com/release/com/nutiteq/nutiteq-3d-sdk/2.3.0/nutiteq-3d-sdk-2.3.0.jar) - SDK
* [nutiteq-3d-sdk-2.3.0-javadoc.jar](https://repository-nutiteq.forge.cloudbees.com/release/com/nutiteq/nutiteq-3d-sdk/2.3.0/nutiteq-3d-sdk-2.3.0-javadoc.jar) - API Javadoc
* [Browse javadoc](http://nutiteq.github.com/hellomap3d/javadoc/)
* **Maven**:

```xml
	<repositories>
		<repository>
			<id>cloudbees-nutiteq-release</id>
			<name>Nutiteq SDK release repository</name>
			<url>http://repository-nutiteq.forge.cloudbees.com/release/</url>
		</repository>
	</repositories>
	<dependencies>
		<dependency>
			<groupId>com.nutiteq</groupId>
			<artifactId>nutiteq-3d-sdk</artifactId>
			<version>2.3.0</version>
		</dependency>
            ...
	</dependencies>
```

### Dependencies
* For basic usage nutiteq-3d-sdk-2.3.0.jar is enough, no additional dependencies are needed
* Specific Layers may require additional dependencies. You can get ones from AdvancedMap3D extlibs (Java) and libs (NDK) folders, or just use Maven Eclipse plug-in to manage the dependencies automatically. 

### Development snapshots
* [nutiteq-3d-sdk-snapshot.jar](https://repository-nutiteq.forge.cloudbees.com/snapshot/com/nutiteq/nutiteq-3d-sdk/snapshot/nutiteq-3d-sdk-snapshot.jar) - latest development snapshot. [javadoc](https://repository-nutiteq.forge.cloudbees.com/snapshot/com/nutiteq/nutiteq-3d-sdk/snapshot/nutiteq-3d-sdk-snapshot-javadoc.jar)
* Maven repo URL: http://repository-nutiteq.forge.cloudbees.com/snapshot/

### Sample app APK
* AdvancedMap3D sample app, pre-built - [AdvancedMap3D-23rc.apk](https://dl.dropboxusercontent.com/u/3573333/public_web/sdk_preview/AdvancedMap3D-23rc.apk)