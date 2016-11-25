You can either add the compiled AAR file (which is under the aar folder), or import the source code as a library module to your android app.

For details regarding how to add android library as a dependency, please refer to [AddDependency](https://developer.android.com/studio/projects/android-library.html#AddDependency).

Following activities need to be declared in Manifest.xml of the app:

```xml        
        <activity
            android:name="net.passgo.passgo3d.AuthenticateActivity" />
        <activity
            android:name="net.passgo.passgo3d.SelectGridSizeActivity" />
        <activity
            android:name="net.passgo.passgo3d.ChangePassGoActivity" />
        <activity
            android:name="net.passgo.passgo3d.PassGoStyleActivity" />
        <activity
            android:name="net.passgo.passgo3d.PassGoFAQActivity" />

```

and import net.passgo.passgo3d in the calling activity.

`import net.passgo.passgo3d.*;`