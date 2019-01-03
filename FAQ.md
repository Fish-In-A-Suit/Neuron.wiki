### How to structure your Android Studio project?

### What are dependencies?
In Android Studio, dependencies allow us to **include external library or local jar files or other library modules in our Android project**.

For example: Suppose I want to show some images in ImageView. But I'm using Glide Library to enhance the smoothness of application. So I have to add a dependency in the build.gradle(Module App) as: `compile 'com.github.bumptech.glide:glide:3.7.0'`. So Now I can use Glide library :) and show my images.

### Why are modules useful?
Modules provide a container for your app's source code, resource files, and app level settings, such as the module-level build file and Android manifest file. Each module can be independently built, tested, and debugged.

Furthermore, modules enable you to **add new device types to your application**, such as Wear OS or Android TV.
