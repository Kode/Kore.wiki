Kinc uses a javascript file called `kincfile.js` where you configure your project. A basic `kincfile.js` looks like this:
```js
var project = new Project('ProjectName');

project.addFile('Sources/**');
project.setDebugDir('Deployment');

resolve(project);
```
This set's the Source folders and the Deployment folder, and uses the default configuration for other options. The DebugDir specified will contain the compiled Shader files if ever you had any in the folder specified by addFile.


## Add a Custom Icon
Add the `icon.png` file to the root project directory to use it as a new icon. The desired resolution is 512x512 or 1024x1024 for high-dpi monitors. You can also set custom path:
```js
project.icon = 'path/icon.png';
```

## Add a Source folder
```js
project.addFile('Sources/**');
```
You can use multiple source folders, including external folders.

## Add a Include folder
```js
project.addIncludeDir('include');
```

## Add a Native Library 
```js
project.addLib('libv8_monolith.a');
```

## Add a Subproject
```js
await project.addProject(pathToProject);
```
kincmake can integrate other Kinc projects, it will parse their kincfiles and include all sources and shaders. Be aware that `addProject` is asynchronous - use await to synchronize execution.

## Add a Shader folder
```js
project.addFiles('Sources/Shaders/**');
```

## Add a Conditional Compilation Flag for Kinc builds
```js
project.addDefine('SOME_DEFINE=1');
```

alternatively flags for c or cpp can be added like so:

```js
project.addCFlag('SOME_DEFINE=1');
project.addCppFlag('KINCY_STUFF=1');
```

## Register callbacks for build events

kincfiles can react to specific events during the build process.

```js
callbacks.preAssetConversion = () => { };
callbacks.preShaderCompilation = () => { };
callbacks.preHaxeCompilation = () => { };
callbacks.postHaxeCompilation = () => { };
callbacks.postCppCompilation = () => { };
```

## Set specific options for the HTML5 target
```js
project.targetOptions.html5.disableContextMenu = true;
project.targetOptions.html5.canvasId = 'my-custom-canvas-id';
project.targetOptions.html5.scriptName = 'my-custom-script-name';
project.targetOptions.html5.webgl = false;
```

## Set the initial window size in html5
```js
project.windowOptions.width = 1366;
project.windowOptions.height = 768;
```

## Set specific options for the android-native target
```js
const android = project.targetOptions.android_native;
android.package = 'com.example.app';
android.versionCode = 1;
android.versionName = '1.0';
// https://developer.android.com/guide/topics/manifest/activity-element.html#screen
android.screenOrientation = 'portrait';
android.permissions = ['android.permission.VIBRATE'];
// https://developer.android.com/guide/topics/manifest/manifest-element#install
android.installLocation = "internalOnly";
// https://developer.android.com/guide/topics/manifest/meta-data-element
android.metadata = [];
// same as <meta-data android:name="disableStickyImmersiveMode" android:value="true"/>
android.disableStickyImmersiveMode = true;
android.globalBuildGradlePath = 'data/android/build.gradle';
android.buildGradlePath = 'data/android/app/build.gradle';
android.proguardRulesPath = 'data/android/app/proguard-rules.pro';
// for files in Android Studio project-level dir
android.customFilesPath = 'data/android/files';
```

## Set specific options for the android (Java) target
```js
project.targetOptions.android.package = 'com.example.app';
// https://developer.android.com/guide/topics/manifest/activity-element.html#screen
project.targetOptions.android.screenOrientation = 'portrait';
project.targetOptions.android.permissions = ['android.permission.INTERNET'];
// https://developer.android.com/guide/topics/manifest/manifest-element#install
project.targetOptions.android.installLocation = "auto";
```

## Set specific options for the iOS target
```js
project.targetOptions.ios.bundle = 'com.example.$(PRODUCT_NAME:rfc1034identifier)';
project.targetOptions.ios.organizationName = 'Your Awesome Organization';
project.targetOptions.ios.developmentTeam = 'XXXXXXXXXX';
project.targetOptions.ios.version = '1.0';
project.targetOptions.ios.build = '1';
```

(to find your development team ID, visit https://developer.apple.com/account/#/membership and use the alphanumeric code under **Team ID**)