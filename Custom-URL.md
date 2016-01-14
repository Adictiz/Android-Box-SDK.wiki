## Add a custom URL scheme

To make your main activity handle a custom URL scheme, you have to edit your `AndroidManifest.xml` file and add the following lines inside the main activity block :

```
<intent-filter>
    <data android:scheme="mycustomscheme" />
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.BROWSABLE" />
    <category android:name="android.intent.category.DEFAULT" />
</intent-filter>
```