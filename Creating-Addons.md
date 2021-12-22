Note: In order to make an addon, you should know how to setup a Fabric mod and have some knowledge on Java

# Adding the Dependency

In your `build.gradle` file:
```
repositories {
	maven {
		url 'https://jitpack.io'
	}
}
```
```
dependencies {
	        modImplementation 'com.github.Safrodev:HoverPets:VERSION'
	}
```
The latest version is: `0.1.0`