###  SDK Releases

* File downloads:
  * [nutiteq-3d-sdk-2.3.2.jar](https://repository-nutiteq.forge.cloudbees.com/release/com/nutiteq/nutiteq-3d-sdk/2.3.2/nutiteq-3d-sdk-2.3.2.jar) - SDK
  * [nutiteq-3d-sdk-2.3.2-javadoc.jar](https://repository-nutiteq.forge.cloudbees.com/release/com/nutiteq/nutiteq-3d-sdk/2.3.2/nutiteq-3d-sdk-2.3.2-javadoc.jar) - API Javadoc
  * [Browse javadoc](http://nutiteq.github.com/hellomap3d/javadoc/)

* Xamarin component
  * Download [Nutiteq Maps SDK for Xamarin](http://components.xamarin.com/view/NutiteqMapsSDK) directly to your Xamarin IDE

* **Maven** pom.xml:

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
			<version>2.3.2</version>
		</dependency>
            ...
	</dependencies>
```
* **build.gradle** (Android Studio):

```
    repositories {
        mavenCentral()
// Nutiteq open access repository
		maven {
		        url "http://repository-nutiteq.forge.cloudbees.com/release/"
		    }
    }
}

dependencies {
    // Nutiteq SDK itself, mandatory
    compile "com.nutiteq:nutiteq-3d-sdk:2.3.2"

    // additional dependencies for advanced layers
    compile "com.google.code.gson:gson:2.2.3"
    compile "com.jhlabs:javaproj-noawt:1.0.7"
    compile "com.google.protobuf:protobuf-java:2.4.1"
    compile "org.mapsforge.android:mapsforge-map:0.3.0"
    compile "com.samskivert:jmustache:1.5"
    compile "com.graphhopper:graphhopper:0.1.1"
    compile "com.vividsolutions:jts:1.13"
    compile "com.android.support:support-v4:18.0.+"
}
```

###  Preview version
* Preview version - 2.4.0 (updated 8.8.14)
  * Library: [nutiteq-3dsdk-2.4.0-preview-build362.jar](https://dl.dropboxusercontent.com/u/3573333/public_web/sdk_preview/nutiteq-3dsdk-2.4.0-preview-build362.jar)
  * Javadoc: [nutiteq-3dsdk-2.4.0-preview-javadoc.zip](https://dl.dropboxusercontent.com/u/3573333/public_web/sdk_preview/nutiteq-3dsdk-2.4.0-preview-javadoc.zip)
  * Compatible AdvancedLayers jar: [AdvancedLayers-1.0-SNAPSHOT-SDK2.4preview2.jar](https://dl.dropboxusercontent.com/u/3573333/public_web/sdk_preview/AdvancedLayers-1.0-SNAPSHOT-SDK2.4preview2.jar)

### Dependencies
* For basic usage nutiteq-3d-sdk-VER.jar is enough, no additional dependencies are needed
* Specific Layers may require additional dependencies. You can get ones from AdvancedMap3D extlibs (Java) and libs (NDK) folders, or just use Maven Eclipse plug-in to manage the dependencies automatically. 

### Development snapshots
* [nutiteq-3d-sdk-snapshot.jar](https://repository-nutiteq.forge.cloudbees.com/snapshot/com/nutiteq/nutiteq-3d-sdk/snapshot/nutiteq-3d-sdk-snapshot.jar) - latest development snapshot. [javadoc](https://repository-nutiteq.forge.cloudbees.com/snapshot/com/nutiteq/nutiteq-3d-sdk/snapshot/nutiteq-3d-sdk-snapshot-javadoc.jar)
* Maven repo URL: http://repository-nutiteq.forge.cloudbees.com/snapshot/ , version _snapshot_

### Sample app APK
* AdvancedMap3D sample app, pre-built - [AdvancedMap3D-SNAPSHOT.apk](https://dl.dropboxusercontent.com/u/3573333/public_web/sdk_preview/AdvancedMap3D-1.0-SNAPSHOT.apk)